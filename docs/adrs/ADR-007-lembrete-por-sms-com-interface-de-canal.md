# ADR-007: Lembrete por SMS (Twilio) atrás da interface `CanalLembrete`

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima, Helena Duarte, Juliana Prado, Marcos Teixeira
- **Relações:**
  - depends on [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)
  - amended by [ADR-015](ADR-015-whatsapp-como-canal-principal-de-lembrete.md)

## Contexto e problema

Em março de 2020, a Helena conversou com seis clínicas, e todas disseram que o paciente não lê e-mail. Na Odonto Vila Mariana, as faltas subiram para 22% em fevereiro. As clínicas pediam SMS, e muitas pediam WhatsApp (Slack #arquitetura, 2020-03-10).

## Fatores de decisão

- Reduzir as faltas: o problema é que o paciente não abre o e-mail, não o horário do envio.
- Usar um provedor externo ("não vou inventar nada").
- Deixar o sistema preparado para o WhatsApp no futuro (pedido da Helena).

## Opções consideradas

1. **Continuar só no e-mail, melhorando texto e horário** (por exemplo, 24 h e 2 h antes), proposta do Marcos. Descartada: "ficar só no e-mail não resolve as faltas" (Rafael, concordando com a Helena).
2. **WhatsApp oficial.** Considerado "bem burocrático" naquele momento (Juliana).
3. **SMS por um provedor externo.** O Rafael olhou o Twilio: API simples e número brasileiro.

## Decisão

SMS pelo Twilio. O job não chama o Twilio direto: foi criada a interface `CanalLembrete`, com `enviar($paciente, $mensagem)`, e o e-mail passou a ser só uma implementação dela. O SMS é outra, e o WhatsApp seria mais uma. O canal é um só para todas as clínicas, configurado no `.env`, e não por clínica, como a Juliana perguntou (Slack #arquitetura, 2020-03-10).

Implementação:

- `850b301`: interface e `EmailCanal`.
- `8aad430`: `SmsTwilio` e `config/lembretes.php`.
- `ecca671`: configuração no env.
- Produção nas três parceiras em 2020-03-16.
- Depois vieram o canal de log para desenvolvimento (`8e6ba6a`) e a correção de telefone sem DDD (`13eb367`).

## Consequências

### Positivas

- A interface permitiu somar canais quase sem mexer no job. Em 2023, o WhatsApp entrou "como mais uma implementação do `CanalLembrete`" ("quase não mexemos no job", Marcos), e a Juliana resumiu: "a interface de 2020 se pagou" (`contexto/slack/geral.md`, 2023-09-12). O próprio `850b301`, que criou a interface, já alterou o job para usá-la.

### Negativas

- **Custo por mensagem** ("uns centavos", Slack #arquitetura, 2020-03-11). Em 2023, o Rafael registrou que o SMS "é caro por mensagem e paciente lê muito menos que whatsapp" (`contexto/slack/geral.md`, 2023-09-12).
- **Dependência de um provedor externo.** Na mensagem de 2024-03-12, o Thiago relatou que "ontem à tarde" o Twilio ficou "estourando timeout direto", com job de lembrete preso e alguns repetidos (Slack #arquitetura).

## Emenda

Emendada pela [ADR-015](ADR-015-whatsapp-como-canal-principal-de-lembrete.md). Desde 2023-09-12, o WhatsApp é o canal principal e o SMS virou fallback. A interface `CanalLembrete` e o `SmsTwilio` continuam no HEAD.

## Evidências

- Commits: `850b301`, `8aad430`, `ecca671`, `8e6ba6a`, `13eb367`.
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`, `app/Lembretes/Canais/EmailCanal.php` (removido).
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16), `contexto/slack/geral.md` (2023-09-12).
