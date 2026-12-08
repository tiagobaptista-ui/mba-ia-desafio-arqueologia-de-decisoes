# ADR-015: WhatsApp Cloud API como canal principal dos lembretes, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira
- **Relações:** amends [ADR-007](ADR-007-lembrete-por-sms-com-interface-de-canal.md)

## Contexto e problema

Desde 2020, as clínicas pediam WhatsApp ([ADR-007](ADR-007-lembrete-por-sms-com-interface-de-canal.md)), e a Helena escreveu "eu peço isso desde 2020". Segundo o Rafael, um piloto com 40 clínicas, em julho e agosto de 2023, mediu a queda das faltas de 18% para 11% (`contexto/slack/geral.md`, 2023-09-12). Até então, o canal configurado era o SMS: desde `ecca671` (2020-03-16), o `config/lembretes.php` usava `env('LEMBRETES_CANAL', 'sms')`.

## Fatores de decisão

- Reduzir as faltas.
- O custo por mensagem e a taxa de leitura do SMS.
- Não colocar mais um intermediário guardando dados de paciente.
- O consentimento do paciente (`aceita_whatsapp`).

## Opções consideradas

1. **Continuar só no SMS.** Descartada porque o SMS "é o 18% do piloto. é caro por mensagem e paciente lê muito menos que whatsapp" (Rafael).
2. **WhatsApp por um BSP (intermediário).** Olharam dois. Ambos cobram por mensagem em cima do que a Meta já cobra e seriam "mais um intermediário guardando dado de paciente" (Juliana).
3. **WhatsApp pela Cloud API da Meta, direto.** Basta um template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete (Rafael).

## Decisão

Opção 3. A partir de 2023-09-12, o WhatsApp é o canal principal em todas as clínicas, só para pacientes com `aceita_whatsapp` marcado. Sem o aceite, ou se a mensagem falhar, sai SMS como antes. Entrou como mais uma implementação de `CanalLembrete`, com uma cadeia que tenta o WhatsApp e cai para o SMS (Marcos).

Implementação:

- `174d1ba` (2023-09-05): `WhatsAppCloud`.
- `e1dc55f` (2023-09-06): opt-in no cadastro do paciente no painel.
- `16d93d2` (2023-09-12, 16:00): `CanalComFallback`, `FabricaDeCanais` e `config('lembretes.canais') = ['whatsapp', 'sms']`. A `FabricaDeCanais` só reconhece `whatsapp` e `sms`, e o ramo do `AppServiceProvider` que devolvia o `EmailCanal` foi removido. A partir daqui, o e-mail não pode mais ser escolhido como canal.
- `0e38e8f`: testes do fallback.
- `5b4aca3` (2023-12-05): apaga a classe `EmailCanal`, que já não era usada.

## Consequências

### Positivas

- As faltas caíram no piloto (de 18% para 11%), e houve demanda comercial logo depois (`contexto/slack/geral.md`, 2023-09-13).
- O job quase não mudou, graças à interface da [ADR-007](ADR-007-lembrete-por-sms-com-interface-de-canal.md).

### Negativas

- **O envio depende da aprovação do template na Meta** e de mais uma API externa.
- **O aceite de WhatsApp só existia no painel.** No app, "entra na próxima versão" (Beatriz, 2023-09-12).
- **O e-mail ficou fora da cadeia.** Desde `16d93d2`, a cadeia é só WhatsApp e SMS. Um paciente sem telefone não é aceito por nenhum canal, e o `CanalComFallback` lança `FalhaNoEnvioDoLembrete`.

## Emenda

Esta ADR emenda a [ADR-007](ADR-007-lembrete-por-sms-com-interface-de-canal.md). A interface `CanalLembrete` e o SMS pelo Twilio continuam, mas o SMS deixa de ser o canal único e vira fallback do WhatsApp.

## Divergências entre fontes

O piloto não aparece no git. O Rafael fala em 40 clínicas em julho e agosto de 2023. Mas o primeiro código de WhatsApp do repositório é o `174d1ba`, de 2023-09-05, e a cadeia com fallback (`16d93d2`) foi commitada às 16:00 de 2023-09-12, seis horas depois do anúncio das 10:00 ("a partir de hoje o WhatsApp é o canal principal"). Esta ADR adota o Slack para o motivo e os números do piloto, e o git para o que entrou no código e quando. As fontes não explicam como o piloto rodou.

## Needs Input

- Como o piloto de julho e agosto rodou, se o código de WhatsApp só entra no repositório em setembro? Houve outra base de código, um provedor externo ou um envio manual?
- Por que o e-mail ficou fora da cadeia em `16d93d2`? O commit não tem descrição, e nenhum rastro trata disso. As fontes também não dizem se alguma clínica ainda usava o e-mail em 2023, já que o padrão era SMS desde 2020.
- Onde estão os dados completos do piloto (critério das 40 clínicas, período exato)?

## Evidências

- Commits: `ecca671`, `174d1ba`, `e1dc55f`, `16d93d2`, `0e38e8f`, `5b4aca3`.
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Providers/AppServiceProvider.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.
- Rastros: `contexto/slack/geral.md` (2023-09-12 e 2023-09-13), `contexto/slack/arquitetura.md` (2020-03-10).
