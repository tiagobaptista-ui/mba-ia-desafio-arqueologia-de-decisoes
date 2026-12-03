# ADR-003: Um schema do PostgreSQL por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Helena Duarte, Rafael Lima, Juliana Prado (orientados pelo advogado da empresa)
- **Relações:**
  - depends on [ADR-002](ADR-002-postgresql-como-banco-de-dados.md)
  - superseded by [ADR-014](ADR-014-schema-unico-com-tenant-id.md)

## Contexto e problema

O sistema guardaria dados de saúde de pacientes de várias clínicas, que a LGPD trata como dados sensíveis. O advogado da empresa (Dr. Otávio) recomendou isolar os dados de cada clínica "da forma mais forte que for viável", para que um erro de programação não expusesse pacientes de uma clínica para outra (`contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 3).

## Fatores de decisão

- Orientação jurídica: isolamento forte entre clínicas.
- Uma consulta esquecida sem filtro não poderia mostrar dados de outra clínica.

## Opções consideradas

1. **Um schema por clínica (`clinica_<slug>`) no mesmo banco, com as mesmas tabelas.**
2. **Banco único com uma coluna `clinica_id` em cada tabela, filtrando nas consultas.** Descartada pelo risco de vazamento: basta uma consulta sem o filtro para mostrar dados de outra clínica.

## Decisão

Opção 1. Como ficou implementado, segundo o `docs/ARQUITETURA.md`:

- O schema `public` guarda só `tenants` e `users`.
- Cada clínica tem um schema próprio com profissionais, serviços, disponibilidades, bloqueios, pacientes, agendamentos e anexos.
- O middleware `DefinirSchemaTenant` troca o `search_path` para `clinica_<slug>, public`.
- As migrations da clínica ficam em `database/migrations/tenant` e rodam com `php artisan tenants:migrate`.
- `php artisan tenants:criar` cria a clínica, o schema e o admin.

Commits da implementação: `3b304c1` (wip tenancy), `7a4da6a` (2019-05-08, migrations separadas e `search_path` no middleware), `797ec44` (`tenants:migrate`), `a9fcba1` (agenda ajustada ao schema) e `47031f4` (`tenants:criar`). A Juliana confirmou no Slack, em 2019-05-14, que o `search_path` funcionava com dois schemas.

## Consequências

### Positivas

- Uma consulta sem filtro não enxerga outra clínica, que era o objetivo declarado (`docs/ARQUITETURA.md`).

### Negativas

- **Toda migration da clínica precisa rodar em cada schema.**
  - O `docs/ARQUITETURA.md` avisa que uma migration na pasta errada quebra a tela.
  - O comando foi recebendo remendos: progresso (`6d40f5d`), seguir quando um schema falha (`827eee1`) e log do tempo por schema (`d2bbdab`).
- **O deploy de 12/04/2022 ficou 5h30 com erro 500.** O `tenants:migrate` passou por 380 schemas a cerca de 50 s cada, e as clínicas ainda não migradas ficaram fora do ar nesse intervalo (`docs/postmortems/2022-04-12-deploy-travado.md`).
- **Peças compartilhadas viram dúvida de onde ficam** ("em qual schema essa tabela ficaria", "fica em qual schema?").
  - A tabela de jobs da fila (Slack #arquitetura, 2020-02-12).
  - A `personal_access_tokens` do Sanctum, que obrigou o app a mandar o slug da clínica no login e no header `X-Clinica` (Slack #arquitetura, 2021-02-18).

## Substituição

Substituída pela [ADR-014](ADR-014-schema-unico-com-tenant-id.md) em 2022. O processo teve três marcos:

- `08fab1a` (2022-06-09): as migrations de `database/migrations/tenant` foram trazidas para o schema único.
- 2022-06-27: a janela de migração de sábado foi dada como concluída numa mensagem do Slack #arquitetura.
- `827b1b7` (2022-06-28): o middleware `DefinirSchemaTenant` e o `tenants:migrate` saíram do código.

No e-mail de 2022-05-03, a DPO escreveu que unificar "não é proibido, mas muda o nível de proteção" que vinha da separação. A criptografia de campos ([ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas.md)) é a orientação dela para esse cenário, e não uma condição legal.

## Evidências

- Commits: `7a4da6a`, `797ec44`, `47031f4`, `6d40f5d`, `827eee1`, `d2bbdab`, `08fab1a`, `827b1b7`.
- Arquivos (removidos, existem no histórico): `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Tenancy/GerenciadorSchemas.php`, `app/Console/Commands/TenantsMigrate.php`, `app/Console/Commands/CriarTenant.php`, `database/migrations/tenant`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md`, `docs/ARQUITETURA.md`, `docs/postmortems/2022-04-12-deploy-travado.md`, `contexto/slack/arquitetura.md`.
