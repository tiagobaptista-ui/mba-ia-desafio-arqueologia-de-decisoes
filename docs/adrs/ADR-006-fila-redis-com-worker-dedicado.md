# ADR-006: Fila no Redis com worker dedicado para os lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira
- **Relações:** supersedes [ADR-005](ADR-005-lembretes-sincronos-por-comando-agendado.md)

## Contexto e problema

Em fevereiro de 2020, a Clínica Movimento reclamou de pacientes que recebiam o mesmo lembrete duas ou três vezes. O `lembretes:enviar` levou 14 minutos, e as execuções a cada 10 minutos se sobrepunham ([ADR-005](ADR-005-lembretes-sincronos-por-comando-agendado.md)).

Colocar `withoutOverlapping` no schedule resolveria a duplicação, mas não o tempo: a execução seguinte só pularia, e os lembretes atrasariam. O Rafael decidiu "tirar o envio de dentro do comando", com o `withoutOverlapping` entrando junto (Slack #arquitetura, 2020-02-11).

## Fatores de decisão

- O envio síncrono e lento não podia mais rodar dentro do comando agendado.
- Não pesar no Postgres, que já ficava apertado na VPS à tarde.
- Não abrir conta na AWS só para ter fila.
- Não despachar o mesmo lembrete duas vezes se o worker atrasasse.

## Opções consideradas

1. **Só `withoutOverlapping` no schedule.** Resolve a duplicação, não o atraso. Ficou como complemento, não como solução.
2. **Fila com o driver `database`.** É a mais fácil e não exige serviço novo. Descartada pelo Rafael: o worker faria polling e lock na tabela `jobs` o tempo todo, pesando no Postgres. Havia ainda a dúvida de em qual schema essa tabela ficaria.
3. **Amazon SQS.** Descartada porque a empresa nem estava na AWS ("se um dia a gente for pra lá a gente revê").
4. **Redis com um worker em contêiner separado.** É leve.

## Decisão

Opção 4, fechada pelo Rafael em 2020-02-12 (Slack #arquitetura):

- Redis e um worker dedicado.
- O comando vira `lembretes:enfileirar`. Ele só seleciona o que tem que sair e despacha um job `EnviarLembreteAgendamento` por lembrete, na fila `notificacoes`, separada da `default` "pq vai ter outras coisas lá".
- Uma trava no cache por agendamento evita despacho duplicado.

Implementação:

- `e4cf1d5` (2020-02-12): Redis e worker no `docker-compose.yml`, e o `scripts/supervisor/horalis-worker.conf` do supervisor para a VPS.
- `2fb26b9` (2020-02-13): o job e `QUEUE_CONNECTION=redis`.
- `d79772d` (2020-02-17, 16:10): `lembretes:enfileirar` com `withoutOverlapping`.
- `6252025`: tabela de failed jobs.
- `8142e75` (2020-02-27): `Cache::add` por agendamento, a trava pedida pela Juliana.

O Marcos anunciou "fila no ar" em 2020-02-17, às 09:40 (Slack #arquitetura).

## Consequências

### Positivas

- A Juliana relatou "o enfileirar tá rodando em 3 segundos agora" (2020-02-17, 11:20), e o Marcos, "nenhuma reclamação de duplicado desde ontem" (2020-02-18).
- No incidente de 12/04/2022, os jobs de lembrete ficaram no Redis e puderam ser reprocessados com `queue:retry` (`docs/postmortems/2022-04-12-deploy-travado.md`, "O que funcionou").
- Os canais de SMS e WhatsApp entraram depois atrás do job, sem mudar esse desenho ([ADR-007](ADR-007-lembrete-por-sms-com-interface-de-canal.md), [ADR-015](ADR-015-whatsapp-como-canal-principal-de-lembrete.md)).

### Negativas

- **Dois componentes novos para operar:** o Redis e o worker. O postmortem registra que não há procedimento para pausar o worker durante deploys com migration.
- **Os timeouts do job e do worker precisam andar juntos.**
  - Na mensagem de 2024-03-12, o Thiago relatou que "ontem à tarde" o Twilio ficou instável. O job tinha timeout de 120 s e 5 tentativas, e o worker tinha o timeout default de 60 s.
  - O worker matava o job antes, o job voltava para a fila e às vezes o SMS já tinha saído.
  - O ajuste em `83763e2` deixou o job com `$timeout = 30`, `$tries = 3` e backoff de 30/120/300 s, e o worker com `--tries=3 --timeout=60`.
  - Fonte: Slack #arquitetura, 2024-03-12.

## Divergências entre fontes

- **A ordem dos fatos não fecha.** O Slack dá a fila no ar às 09:40 e o `enfileirar` rodando em 3 segundos às 11:20 de 2020-02-17. Mas o commit que cria o `lembretes:enfileirar` (`d79772d`) é das 16:10 do mesmo dia, e a trava `Cache::add` (`8142e75`) só entrou em 2020-02-27, nove dias depois do "nenhuma reclamação de duplicado". Esta ADR adota o git para o que entrou no código e quando, e o Slack para o que o time relatou. As fontes não dizem se o que rodava de manhã era código ainda não commitado.
- **Onde o worker rodava na produção.** O `e4cf1d5` configura o worker sob supervisor direto na VPS, e o Slack fala em "container `worker`". A divergência está registrada na [ADR-004](ADR-004-hospedagem-em-vps-unica.md), que adota o commit para o que estava configurado e deixa como Needs Input o que rodava em produção.

## Needs Input

- O que estava em produção entre o anúncio da fila (2020-02-17, 09:40) e o commit do `enfileirar` (16:10 do mesmo dia)?
- Sem a trava `Cache::add` até 2020-02-27, o que impedia o despacho duplicado nesse intervalo? Só o `withoutOverlapping`?

## Evidências

- Commits: `e4cf1d5`, `2fb26b9`, `d79772d`, `6252025`, `8142e75`, `83763e2`.
- Arquivos: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `config/queue.php`, `docker-compose.yml`.
- Rastros: `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18 e 2024-03-12), `docs/postmortems/2022-04-12-deploy-travado.md`.
