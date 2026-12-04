# ADR-005: Lembretes enviados de forma síncrona por um comando agendado

- **Status:** Superseded
- **Data:** 2019-06-03
- **Decisores:** Rafael Lima, Juliana Prado
- **Relações:** superseded by [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)

## Contexto e problema

O escopo do MVP incluía o "lembrete do atendimento para o paciente por e-mail". Na stack do kickoff, ficou registrado "Lembretes: comando agendado no cron (detalhes com a Juliana)" e "Envio de e-mail: SMTP do provedor da VPS por enquanto" (`contexto/atas/2019-04-02-kickoff-tecnico.md`). Faltava decidir como o envio aconteceria dentro desse comando.

## Fatores de decisão

- Volume pequeno. O Rafael respondeu "por enquanto síncrono mesmo, são 3 clínicas" (Slack #arquitetura, 2019-06-03).

## Opções consideradas

1. **Enviar os e-mails de forma síncrona dentro do próprio comando agendado.**
2. **Needs Input:** o "por enquanto" mostra que a escolha era vista como provisória, mas as fontes de 2019 não dizem qual alternativa foi cogitada, nem se alguma foi.

## Decisão

Opção 1. O comando `php artisan lembretes:enviar` rodava a cada 10 minutos pelo scheduler (`app/Console/Kernel.php`), disparado pelo cron do servidor a cada minuto. Ele percorria as clínicas, buscava os agendamentos das próximas 24 horas sem lembrete, enviava o e-mail com `Mail::to(...)->send(...)` pelo SMTP configurado e gravava `lembrete_enviado_em` (`2187466`, 2019-06-04, e `docs/ARQUITETURA.md`, seção Lembretes).

## Divergências entre fontes

As fontes não batem sobre quem fez o lembrete e quando:

- No Slack #arquitetura, a Juliana anunciou "lembrete por e-mail pronto" em 2019-06-03, às 15:40.
- O commit que cria o comando (`2187466`) é do Rafael Lima e é de 2019-06-04, às 15:10.

Esta ADR usa 2019-06-03 como data da decisão, porque é o dia em que a abordagem síncrona foi discutida e fechada no Slack ("por enquanto síncrono mesmo, são 3 clínicas"). Para o que entrou no código, adota o commit. As fontes não explicam a diferença de autor e de dia.

## Consequências

### Positivas

- Nenhuma infraestrutura extra. Com três clínicas, o comando rodava em cerca de 20 segundos (Juliana, Slack #arquitetura, 2020-02-11).

### Negativas

- **O tempo do comando crescia com o número de clínicas e com a lentidão do SMTP.** Na mensagem de 2020-02-11, o Marcos relatou que o comando "ontem às 18h levou 14 min pra rodar". Como o cron chama a cada 10 minutos, a execução seguinte começava antes da anterior acabar, e as duas pegavam os mesmos agendamentos: pacientes receberam o lembrete duas ou três vezes (Slack #arquitetura, 2020-02-11).
- **Uma conexão SMTP por e-mail**, num servidor de envio que ficava lento à tarde (mesma conversa).

## Substituição

Substituída pela [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md). O envio saiu do comando, que virou `lembretes:enfileirar` (`d79772d`, 2020-02-17).

## Evidências

- Commits: `2187466` (lembrete de consulta por e-mail), `4115d91` (não enviar para cancelado), `136dc02` (testes do comando), `d79772d` (substituição).
- Arquivos: `app/Console/Commands/EnviarLembretes.php` (removido), `app/Mail/LembreteConsulta.php` (removido), `app/Console/Kernel.php`.
- Rastros: `contexto/slack/arquitetura.md` (2019-06-03 e 2020-02-11), `contexto/atas/2019-04-02-kickoff-tecnico.md`, `docs/ARQUITETURA.md`.
