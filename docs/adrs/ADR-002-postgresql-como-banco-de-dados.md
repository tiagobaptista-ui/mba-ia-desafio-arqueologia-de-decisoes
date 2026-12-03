# ADR-002: PostgreSQL como banco de dados

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO)
- **Relações:** nenhuma declarada aqui; a [ADR-003](ADR-003-um-schema-por-clinica.md) depends on esta

## Contexto e problema

O MVP precisava de um banco relacional para agenda, pacientes e agendamentos. Na ata do kickoff, o banco aparece só como item de "outros pontos de stack": "Banco: Postgres (o Rafael já deixou configurado)" (`contexto/atas/2019-04-02-kickoff-tecnico.md`). O projeto inicial, de um dia antes (`c5c258b`), já vinha com `DB_CONNECTION=pgsql` no `.env.example` e `pgsql` como conexão padrão em `config/database.php`.

## Fatores de decisão

- **Needs Input:** as fontes não registram nenhum critério da escolha. A única informação é que o Rafael já tinha deixado o Postgres configurado.

## Opções consideradas

1. **PostgreSQL.**
2. **Needs Input:** não há registro de outro banco avaliado. Falta saber se alguma alternativa foi considerada e por que foi descartada.

## Decisão

PostgreSQL, configurado pelo Rafael no projeto inicial (`c5c258b`). Segue vigente: o `docker-compose.yml` do HEAD usa `postgres:16.15-alpine`, e a produção usa Postgres gerenciado na AWS (RDS), segundo o postmortem de 2022 (`docs/postmortems/2022-04-12-deploy-travado.md`).

## Consequências

### Positivas

- O isolamento por clínica de 2019 se apoiou em recursos do PostgreSQL: schemas e `search_path` ([ADR-003](ADR-003-um-schema-por-clinica.md), `docs/ARQUITETURA.md`).
- **Needs Input:** as fontes não registram outro benefício atribuído à escolha do banco.

### Negativas

- **Needs Input:** as fontes não registram consequência negativa atribuída à escolha do PostgreSQL. As versões foram atualizadas no compose ao longo do tempo (`ea99585`, `3962b4f`, `c83bd4a`), mas isso é manutenção, não efeito da escolha.

## Needs Input

- Por que PostgreSQL? O que motivou o Rafael a configurá-lo antes do kickoff?
- Outro banco foi considerado? Se sim, qual e por que ficou de fora?

## Evidências

- Commits: `c5c258b` (projeto inicial com `pgsql`), `c83bd4a` (Postgres 16 no compose).
- Arquivos: `.env.example`, `config/database.php`, `docker-compose.yml`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2, "Outros pontos de stack"), `docs/postmortems/2022-04-12-deploy-travado.md` (Contexto da infraestrutura).
