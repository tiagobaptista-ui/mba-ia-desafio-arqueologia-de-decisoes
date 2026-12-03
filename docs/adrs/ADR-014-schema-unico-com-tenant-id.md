# ADR-014: Schema único com `tenant_id` e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira, Thiago Fonseca, Beatriz Nogueira
- **Relações:**
  - supersedes [ADR-003](ADR-003-um-schema-por-clinica.md)
  - depends on [ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas.md)

## Contexto e problema

No deploy de 12/04/2022, o `tenants:migrate` levou 5h30 para passar pelos 380 schemas, e as clínicas ficaram com erro 500 até o schema delas ser migrado (`docs/postmortems/2022-04-12-deploy-travado.md`). A primeira ação do postmortem foi "Avaliar o modelo de multi-tenancy".

Na reunião de 2022-05-20, o Rafael listou os dois problemas que qualquer opção precisava resolver (`contexto/atas/2022-05-20-reuniao-tenancy.md`):

1. o tempo de migration cresce com o número de clínicas, que eram 380 e tinham previsão de passar de 600 até o fim de 2023;
2. durante o deploy existe um estado misto.

## Fatores de decisão

- A migration deve rodar uma vez só, qualquer que seja o número de clínicas.
- O deploy não pode ter estado misto.
- O risco de uma clínica ver dados de outra precisa ser controlado.
- Os limites de conexão do RDS.
- A experiência do time com a tecnologia.

## Opções consideradas

1. **(a) Manter um schema por clínica, com as migrations rodando em paralelo.** A Juliana prototipou: 8 processos reduziriam o tempo para cerca de 50 minutos. Descartada porque não muda a natureza do problema: o tempo continua crescendo, o estado misto continua existindo, e criar índices em paralelo pode derrubar o desempenho de todos.
2. **(b) Um banco por clínica.** Descartada porque piora a migração e complica custo e conexões, num cenário em que o limite de conexões do RDS já preocupava.
3. **(c) Schema único com Row Level Security do Postgres.** Descartada por dois motivos. Primeiro, conflita com o pool de conexões: uma requisição pode herdar a variável de sessão da anterior. Segundo, ninguém do time domina RLS. O Rafael registrou que a ideia pode ser revisitada no futuro.
4. **(d) Schema único com a coluna `tenant_id` e escopo global na aplicação.** Proposta do Rafael e do Marcos.

## Decisão

Opção (d):

- todas as tabelas da clínica passam a ter `tenant_id`;
- a trait `BelongsToTenant` aplica um escopo global que filtra por `tenant_id` e preenche o campo na criação;
- um middleware identifica a clínica do usuário logado, ou do token na API;
- o `tenants:migrate` deixa de existir, e volta o `php artisan migrate` normal.

A unificação só começaria depois da criptografia por campo em produção ([ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas.md)).

Implementação:

- `396964c` (2022-06-07): `BelongsToTenant`, `TenantScope` e `TenantContext`.
- `e75b0d0`: middleware `IdentificarTenant`.
- `08fab1a`: tabelas no `public` com `tenant_id`.
- `f60eb60`: comando de cópia dos schemas.
- `f61f605`: testes de isolamento entre clínicas.
- A migração rodou numa janela de sábado, dada como concluída na mensagem do Thiago de 2022-06-27: "contagens batendo em todas as tabelas" (Slack #arquitetura).
- `827b1b7` (2022-06-28): remoção do schema por clínica.
- `9356b12` (2022-07-12): na API, o tenant passa a vir do dono do token.
- `d7a7363`: remoção dos comandos de migração já executados.

## Consequências

### Positivas

- As migrations voltam a rodar uma vez para todas as clínicas, sem estado misto no deploy, que era o motivo da mudança.
- Com um schema só, caem o número de conexões e o volume de metadados. Na ata, o Thiago citou isso como efeito colateral bem-vindo, que provavelmente permitiria uma instância de RDS menor.

### Negativas

- **Uma consulta que fuja do escopo global** (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica. A mitigação combinada foi ter testes de isolamento e revisar obrigatoriamente esses usos (ata). No HEAD, o `TenantScope` só filtra quando há tenant no contexto, e comandos, jobs e listeners rodam sem contexto. Nesses lugares, a proteção depende de cada um:
  - `EnfileirarLembretes`, `RelatorioFaltas` e o listener `AvisarListaEspera` filtram `tenant_id` explicitamente.
  - O job `EnviarLembreteAgendamento` recarrega o agendamento com `find($this->agendamentoId)`, sem filtro de tenant.
  - O `CriptografarDadosPacientes` percorre os pacientes de todas as clínicas.
- **A reescrita do `lembretes:enfileirar` na unificação introduziu um bug de fuso.** A comparação de horário passou a ser feita em UTC, e os lembretes saíram 3 h adiantados até o hotfix `81c9949` (2022-11-08), que calcula o "agora" no fuso de cada clínica (`contexto/slack/geral.md`, 2022-11-08).
- **A separação física deixou de existir**, o que aumentou o peso dos dados sensíveis em texto claro e exigiu a [ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas.md) como condição.

## Divergências entre fontes

- **Sobre o motivo da mudança.**
  - **A ata de 2022-05-20 diz que foi o deploy.** O Rafael "pediu para não vender a mudança internamente como economia, porque o motivo é o deploy". O efeito sobre o RDS "**Não foi motivo da escolha**".
  - **No #geral, em 2023-10-17, a Helena escreveu outra coisa.** Montando a apresentação para o conselho, ela disse que "a unificação do banco foi pra economizar no RDS", e o Thiago respondeu "sim, a conta caiu bastante depois disso" (`contexto/slack/geral.md`).
  - **Fonte adotada: a ata.**
    - Ela é o registro contemporâneo e formal da reunião em que a decisão foi tomada, redigido por um participante.
    - O próprio decisor diz nela, de forma explícita, que a economia não foi motivo.
    - A fala de 2023 é informal, 17 meses depois, e foi feita para montar um slide. A Helena não estava na reunião.
    - A resposta do Thiago confirma um efeito (a conta caiu), não o motivo, e é compatível com o que ele mesmo previu na ata como efeito colateral.
- **Sobre o tenant dos jobs.** A ata previa que "os jobs carregam o `tenant_id` no payload". No HEAD, o `EnviarLembreteAgendamento` recebe só o id do agendamento: o `tenantId` saiu do job em `827b1b7`. O registro aqui segue o código.

## Evidências

- Commits: `396964c`, `e75b0d0`, `08fab1a`, `f60eb60`, `f61f605`, `827b1b7`, `9356b12`, `d7a7363`, `81c9949`.
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `app/Console/Commands/UnificarSchemas.php` (removido).
- Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md`, `docs/postmortems/2022-04-12-deploy-travado.md`, `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/slack/arquitetura.md` (2022-06-27), `contexto/slack/geral.md` (2022-11-08 e 2023-10-17).
