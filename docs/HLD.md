# HLD: Horalis (estado atual)

Este documento é o retrato da Horalis no HEAD do repositório (novembro de 2025), conferido no código. Onde a informação vem de fora do código, como a infraestrutura de produção, ele diz de que rastro saiu e de quando.

Cada escolha que tem ADR vigente aponta para ela. O índice das decisões está em [docs/adrs/README.md](adrs/README.md), e os diagramas em [docs/c4/](c4/).

> O `docs/ARQUITETURA.md` descreve o sistema de 2019. Schema por clínica, lembrete por e-mail síncrono, anexos em disco local, sessão em arquivo e VPS **não existem mais**.

## 1. Objetivo técnico

Oferecer a clínicas de vários tamanhos, num SaaS multi-clínica, três coisas:

- **Painel web**, onde a equipe gerencia agenda, pacientes, profissionais, anexos e lista de espera.
- **API versionada**, usada pelo app do paciente para consultar horários livres, marcar, reagendar e cancelar.
- **Lembretes automáticos**, enviados pelo WhatsApp com fallback para SMS, para reduzir faltas.

Requisitos não funcionais que moldam o desenho, segundo as fontes:

- **Isolamento entre clínicas** de dados de saúde (LGPD), feito na aplicação e reforçado por criptografia de campos sensíveis.
- **Deploy sem estado misto entre clínicas**, que motivou a [ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md).
- **Várias instâncias da aplicação atrás de balanceador**, o que exige uma aplicação sem estado local.
- **Contrato estável para apps que não se atualizam**, com a `/api/v1` mantida.

## 2. Arquitetura geral

Um **monólito Laravel 10 (PHP 8.2)** atende o painel (Blade) e a API REST. O processamento assíncrono roda em processos separados da mesma base de código ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)).

```
Equipe da clínica ──HTTPS──> nginx ──FastCGI──> app (PHP-FPM, Laravel) ──> PostgreSQL (dados, schema único com tenant_id)
App do paciente  ──HTTPS/JSON /api/v1──┘                │      │
                                                         │      ├──> Redis (sessão, cache, fila "notificacoes")
                                                         │      └──> S3 (anexos; download por URL pré-assinada)
scheduler (schedule:work) ── lembretes:enfileirar ──> Redis (fila) ──> worker (queue:work) ──> WhatsApp Cloud API / Twilio SMS
app, worker, scheduler ──> Sentry (exceções)
```

### Implantação

- **Desenvolvimento (`docker-compose.yml`):** sete contêineres.
  - `nginx` (`nginx:1.27.5-alpine`, porta 8080).
  - `app`: imagem `horalis-app:dev` de `docker/Dockerfile`, PHP 8.2 FPM. O entrypoint espera o banco e roda `migrate` e `db:seed`.
  - `worker`: `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60`.
  - `scheduler`: `php artisan schedule:work`.
  - `postgres` (`postgres:16.15-alpine`).
  - `redis` (`redis:7.2.16-alpine`).
  - `s3` (`adobe/s3mock:4.7.0`, bucket `horalis-anexos`).

  Nos contêineres PHP (`app`, `worker` e `scheduler`, que usam a mesma imagem), o código entra na imagem no build e só o `.env` é montado. O `nginx` monta `public/` e `docker/nginx/default.conf` do host.
- **Produção:** não há infraestrutura como código no repositório. Pelos rastros mais recentes que a descrevem:
  - AWS ([ADR-010](adrs/ADR-010-migracao-da-infraestrutura-para-a-aws.md));
  - PostgreSQL gerenciado (RDS) com uma instância, segundo o postmortem de 2022. A mensagem de 2024-02-07 agenda uma atualização do RDS;
  - Redis gerenciado (ElastiCache) para fila e sessões;
  - duas instâncias da aplicação atrás de um balanceador;
  - um contêiner de worker;
  - bucket S3 com bloqueio de acesso público e criptografia;
  - deploy por pipeline.

  Fontes: `docs/postmortems/2022-04-12-deploy-travado.md` e `contexto/slack/arquitetura.md` (2021-08-10, 2021-08-18 e 2024-02-07). Como o scheduler roda em produção hoje não está nas fontes. Desde `d93c79b` (2021), ele tem contêiner próprio no compose.

## 3. Componentes

**Containers** (detalhes no C2):

| Container | Tecnologia | Responsabilidade |
|-----------|-----------|------------------|
| Servidor web | nginx 1.27 | Serve `public/`, repassa PHP para o `app` via FastCGI, gzip, limite de upload de 20 MB (`docker/nginx/default.conf`) |
| Aplicação | PHP 8.2 FPM + Laravel 10 | Painel Blade, API `/api/v1`, health check |
| Worker | `queue:work` (mesma imagem) | Processa a fila `notificacoes` (lembretes) e a `default` ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado.md)) |
| Scheduler | `schedule:work` (mesma imagem) | Dispara `lembretes:enfileirar` a cada 10 minutos, sem sobreposição (`app/Console/Kernel.php`) |
| Banco | PostgreSQL 16 | Todos os dados num schema único, com `tenant_id` ([ADR-002](adrs/ADR-002-postgresql-como-banco-de-dados.md), [ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md)) |
| Redis | Redis 7.2 | Fila ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado.md)), sessão ([ADR-012](adrs/ADR-012-sessao-no-redis.md)) e cache, incluindo a trava contra despacho duplicado de lembrete |
| Armazenamento de objetos | Amazon S3 (s3mock no dev) | Anexos dos agendamentos ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)) |

**Componentes da aplicação** (detalhes no C3):

| Componente | Onde | Papel |
|------------|------|-------|
| Rotas e middleware | `routes/web.php`, `routes/api.php`, `app/Http/Kernel.php` | Grupos `web` (sessão, CSRF) e `api` (throttle de 60 req/min por usuário ou IP); alias `tenant` |
| Identificação do tenant | `app/Http/Middleware/IdentificarTenant.php`, `app/Tenancy/TenantContext.php` | Lê o `tenant_id` do usuário ou paciente autenticado e guarda a clínica do request |
| Isolamento por clínica | `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php` | Escopo global por `tenant_id` e preenchimento na criação ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md)) |
| Controllers do painel | `app/Http/Controllers/*Controller.php` | Login, agenda do dia, agendamento, status, anexos, pacientes, profissionais, lista de espera |
| Controllers da API v1 | `app/Http/Controllers/Api/V1/` | Token, horários livres, agendamentos (listar, marcar ou reagendar, cancelar) ([ADR-008](adrs/ADR-008-api-rest-versionada-na-url.md), [ADR-009](adrs/ADR-009-autenticacao-do-app-com-sanctum.md)) |
| Disponibilidade | `app/Agenda/Disponibilidade.php` | Horários livres e conflito, a partir de faixas por dia da semana, bloqueios, feriados (`config/feriados.php`) e agendamentos não cancelados. Usado pelo painel e pela API |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php` | Grava no S3 e gera a URL temporária de 10 minutos |
| Lembretes | `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/` | Seleção, enfileiramento e envio pela cadeia de canais ([ADR-007](adrs/ADR-007-lembrete-por-sms-com-interface-de-canal.md), [ADR-015](adrs/ADR-015-whatsapp-como-canal-principal-de-lembrete.md)) |
| Eventos de status | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/` | Log da mudança de status e marcação da lista de espera quando há cancelamento |
| Criptografia | `app/Criptografia/HashCpf.php`, casts `encrypted` em `app/Models/Paciente.php` e `app/Models/Agendamento.php` | CPF e notas clínicas cifrados, e busca por HMAC ([ADR-013](adrs/ADR-013-criptografia-de-cpf-e-notas-clinicas.md)) |
| Comandos de operação | `app/Console/Commands/` | `lembretes:enfileirar`, `relatorios:faltas`, `pacientes:criptografar` |
| Tratamento de erros | `app/Exceptions/Handler.php` | Envia exceções ao Sentry |

## 4. Fluxo de requisição

### Painel (por exemplo, `GET /agenda`)

1. O navegador chama o nginx, que repassa para o PHP-FPM.
2. O grupo `web` inicia a sessão (Redis) e confere o CSRF.
3. O `auth` valida o login da equipe (guard de sessão, model `User`).
4. O `tenant` (`IdentificarTenant`) busca a clínica do usuário. Sem usuário, responde 401; sem clínica, 403.
5. Com o contexto definido, toda consulta Eloquent em models com `BelongsToTenant` recebe `where tenant_id = ?`. Um registro de outra clínica resulta em 404 via `findOrFail` (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`).
6. O controller renderiza a view Blade.

### App do paciente

1. `POST /api/v1/auth/token` com e-mail, senha, slug da `clinica` e o nome do dispositivo. O controller define o contexto pela clínica do slug, confere a senha do `Paciente` e cria um token Sanctum ([ADR-009](adrs/ADR-009-autenticacao-do-app-com-sanctum.md)).
2. Nas chamadas seguintes, `Authorization: Bearer`. O `auth:sanctum` identifica o paciente, e o `tenant` usa o `tenant_id` dele.
3. `POST /api/v1/agendamentos`:
   1. abre uma transação com `lockForUpdate` no profissional;
   2. verifica conflito (409) e se o horário está na agenda (422);
   3. cria o agendamento;
   4. se houver `reagendar_de`, cancela o anterior com `alterarStatus`, que dispara o evento de status.

### Lembrete (assíncrono)

1. O `scheduler` roda `lembretes:enfileirar` a cada 10 minutos (`withoutOverlapping`).
2. Para cada clínica, o comando calcula o "agora" no fuso da clínica. Ele busca os agendamentos `agendado`/`confirmado` sem `lembrete_enviado_em` nas próximas 24 h (`config/lembretes.php`), filtrando `tenant_id` explicitamente.
3. O `Cache::add("lembretes:enfileirado:{id}")` impede despacho duplicado por 1 hora, e cada agendamento vira um job `EnviarLembreteAgendamento` na fila `notificacoes`.
4. O worker executa o job (`$tries = 3`, `$timeout = 30`, backoff de 30/120/300 s). O job:
   1. recarrega o agendamento e ignora se ele não estiver mais ativo ou se já tiver lembrete;
   2. monta a mensagem, com o link de teleconsulta se houver;
   3. chama o `CanalLembrete`, que é um `CanalComFallback` sobre `['whatsapp', 'sms']`.
5. O WhatsApp só é usado com `aceita_whatsapp` e telefone. Se falhar, ou não for aceito, vai SMS. Se nenhum canal enviar, sai `FalhaNoEnvioDoLembrete` e o job é reprocessado. Com sucesso, grava `lembrete_enviado_em`.

### Anexo

1. Upload: `POST /agendamentos/{id}/anexos` aceita pdf, jpg, png ou txt até 10 MB e grava em `tenants/{tenant}/agendamentos/{id}/{uuid}.{ext}` no S3.
2. Download: `GET /anexos/{id}` redireciona para uma URL pré-assinada de 10 minutos ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)).

## 5. Modelo de dados

Banco PostgreSQL, schema único `public`. As tabelas da clínica têm `tenant_id` com FK para `tenants` (`database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`).

| Tabela | Conteúdo principal |
|--------|--------------------|
| `tenants` | `nome`, `slug` (único) e `timezone` |
| `users` | Equipe da clínica: `tenant_id`, `email` (único), `password`, `papel` (`admin`, `recepcao` ou `profissional`) |
| `profissionais` | `nome`, `especialidade`, `registro`, `ativo` |
| `servicos` | `nome`, `duracao_minutos` |
| `disponibilidades` | Faixas por `dia_semana` com `hora_inicio` e `hora_fim`, por profissional |
| `bloqueios` | `data` e `data_fim`. `profissional_id` nulo significa a clínica inteira |
| `pacientes` | `nome`, `cpf` (cifrado), `cpf_hash` (HMAC, indexado), `telefone`, `email` (único por `tenant_id`), `senha` (hash, para o app), `aceita_whatsapp` |
| `agendamentos` | paciente, profissional, serviço, `inicio`, `fim`, `status` (`agendado`, `confirmado`, `cancelado`, `faltou` ou `realizado`), `notas_clinicas` (cifradas), `link_teleconsulta`, `convenio`, `lembrete_enviado_em` |
| `anexos` | `agendamento_id`, `caminho` (chave no S3), `nome_original`, `tipo`, `tamanho` |
| `lista_espera` | Paciente, profissional e serviço opcionais, `data_desejada`, `observacao`, `avisado_em` |
| `personal_access_tokens` | Tokens Sanctum dos pacientes (polimórfico `tokenable`), com `expires_at` |
| `failed_jobs`, `password_resets` | Infraestrutura do Laravel |

Regras de dados importantes:

- O fim do agendamento é calculado pela duração do serviço.
- Não há sobreposição de agendamentos não cancelados do mesmo profissional (`Disponibilidade::conflita`).
- Os horários são gravados no fuso da clínica, e o "agora" é calculado com `Tenant::agora()`.

## 6. Interfaces públicas

### API REST `/api/v1`

JSON, limitada a 60 req/min. Exceto o login, toda rota exige token Sanctum Bearer e passa pelo middleware `tenant` ([ADR-008](adrs/ADR-008-api-rest-versionada-na-url.md)).

| Método e rota | Uso |
|---------------|-----|
| `POST /api/v1/auth/token` | Login do paciente: `email`, `senha`, `clinica` (slug) e `dispositivo`. Responde 201 com o token, ou 422 |
| `GET /api/v1/horarios?profissional_id&servico_id&data` | Horários livres do dia. Rejeita data no passado |
| `GET /api/v1/agendamentos` | Agendamentos do paciente, paginados (20) |
| `POST /api/v1/agendamentos` | Marca, ou reagenda com `reagendar_de`. Responde 201, 409 (ocupado) ou 422 (fora da agenda) |
| `DELETE /api/v1/agendamentos/{id}` | Cancela. Responde 204, ou 404 se o agendamento for de outro paciente |

### Painel web

Sessão e CSRF:

- `GET/POST /login` e `POST /logout`;
- `/agenda`;
- `/agendamentos/novo`, `POST /agendamentos` e `PATCH /agendamentos/{id}/status`;
- `POST /agendamentos/{id}/anexos` e `GET /anexos/{id}`;
- `GET /pacientes`, `POST /pacientes` (cadastro), `/pacientes/busca` (por CPF) e `/pacientes/{id}`;
- `/profissionais`;
- `/lista-espera`.

`GET /health` responde `{"status":"ok"}` sem autenticação.

### Integrações de saída

- **WhatsApp Cloud API (Meta):** `graph.facebook.com/{versão}/{phone_number_id}/messages`, com template `lembrete_consulta`.
- **Twilio:** `api.twilio.com/2010-04-01/Accounts/{sid}/Messages.json`.
- **Amazon S3:** SDK do Flysystem.
- **Sentry:** SDK `sentry-laravel` 4.

Em desenvolvimento e nos testes, os canais usam o driver `log` (`app/Lembretes/Canais/LogCanal.php`) e não chamam as APIs externas.

### Comandos de operação

- `php artisan lembretes:enfileirar`
- `php artisan relatorios:faltas {slug} --mes=AAAA-MM`
- `php artisan pacientes:criptografar`

## 7. Escalabilidade

- **A aplicação não guarda estado local**: anexos no S3 e sessão no Redis ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md), [ADR-012](adrs/ADR-012-sessao-no-redis.md)). Isso permite várias instâncias atrás de balanceador, e eram duas segundo os rastros.
- **Envio de lembretes desacoplado do agendador** pela fila ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado.md)). O comando só seleciona e despacha, e mais workers podem consumir a fila `notificacoes`.
- **Migrations com custo constante**, independente do número de clínicas (900 ativas em 2025-02-03, segundo `contexto/slack/geral.md`) ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md)).
- **Limites conhecidos:**
  - uma única instância de PostgreSQL;
  - o enfileiramento percorre todas as clínicas em sequência a cada 10 minutos;
  - a busca de pacientes por nome é um `ilike` no banco. Um teste com buscador dedicado (Scout e Meilisearch) foi revertido em 2023 e não chegou ao HEAD. Ele está entre os [candidatos descartados](adrs/README.md#candidatos-avaliados-que-não-viraram-adr) do índice de ADRs.

## 8. Segurança

- **Isolamento entre clínicas na aplicação.** O escopo global por `tenant_id` vale sempre que há contexto ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md)), e há testes de isolamento em `tests/Feature/Tenancy/`. Comandos, jobs e listeners rodam sem contexto, e a proteção ali depende de cada um. `EnfileirarLembretes`, `RelatorioFaltas` e `AvisarListaEspera` filtram `tenant_id` explicitamente. O job `EnviarLembreteAgendamento` recarrega o agendamento pelo id, sem filtro de tenant, e o `pacientes:criptografar` percorre os pacientes de todas as clínicas.
- **Criptografia por campo.** `pacientes.cpf` e `agendamentos.notas_clinicas` usam o cast `encrypted` (`APP_KEY`). A busca por CPF compara o `cpf_hash` (HMAC-SHA256 com `CPF_HASH_KEY`), e o CPF e o hash ficam ocultos na serialização ([ADR-013](adrs/ADR-013-criptografia-de-cpf-e-notas-clinicas.md)).
- **Autenticação:**
  - a equipe usa sessão no Redis, com `session()->regenerate()` no login;
  - o paciente usa token Sanctum opaco, revogável apagando a linha ([ADR-009](adrs/ADR-009-autenticacao-do-app-com-sanctum.md));
  - as senhas usam o cast `hashed`.
- **Anexos.** Nunca são públicos: o download é uma URL pré-assinada de 10 minutos, emitida só depois do login e do escopo da clínica. O tipo e o tamanho são validados no upload.
- **Proteções do Laravel:** CSRF no grupo `web`, throttle na API, e o nginx nega arquivos ocultos (`/.`).

## 9. Observabilidade

- **Erros:** toda exceção reportável vai ao Sentry (`Integration::captureUnhandledException` em `app/Exceptions/Handler.php`, `config/sentry.php`). O tracing está desligado por padrão (`SENTRY_TRACES_SAMPLE_RATE=0` no `.env.example`).
- **Logs:** vão para `stderr` (`LOG_CHANNEL=stderr`), coletados pelo runtime de contêiner. Eventos de negócio registrados:
  - mudança de status de agendamento (com usuário, de e para);
  - falha de canal de lembrete (warning por canal);
  - aviso da lista de espera;
  - envio pelo driver `log`.
- **Health check:** `GET /health`. No compose, o contêiner `app` só é considerado pronto depois das migrations (`/tmp/horalis-pronto`).
- **Fila:** os jobs que esgotam as tentativas vão para `failed_jobs` e podem ser reprocessados com `queue:retry`, como no incidente de 2022 (postmortem).

## 10. Riscos

Riscos observados no HEAD. Não são decisões: são pontos de atenção para quem mantém o sistema.

1. **Vazamento entre clínicas por consulta fora do escopo.** O `TenantScope` só filtra com contexto ativo. Qualquer `DB::table`, SQL cru, `withoutGlobalScopes`, ou código novo em comando, job ou listener que esqueça o `tenant_id`, enxerga todas as clínicas. Hoje o job de lembrete já busca o agendamento só pelo id. A mitigação depende de revisão e dos testes de isolamento. Os de `tests/Feature/Tenancy/` exercitam rotas do painel e da API e o middleware.
2. **Os papéis da equipe não são aplicados.** O `User` tem `papel` (`admin`, `recepcao`, `profissional`), mas nenhuma rota, controller ou policy verifica o papel (`app/Providers/AuthServiceProvider.php` não tem policies). Qualquer usuário logado da clínica faz tudo, inclusive ver notas clínicas e anexos.
3. **Login do painel sem limite de tentativas.** A rota `POST /login` não tem `throttle`.
4. **Tokens do app não expiram por tempo** (`expiration => null` em `config/sanctum.php`). A coluna `expires_at` existe, mas o login não a preenche. Celular perdido depende de revogação manual.
5. **O Redis é ponto único** de fila, sessão e cache. Se cair, o painel perde as sessões e os lembretes param, e a trava de duplicidade (`Cache::add`) também depende dele.
6. **Paciente sem telefone não recebe lembrete.** Desde `16d93d2` (2023-09-12), a cadeia é só WhatsApp e SMS, e o e-mail não pode mais ser escolhido (a classe foi apagada depois, em `5b4aca3`). O job falha com `FalhaNoEnvioDoLembrete` e termina em `failed_jobs` depois de 3 tentativas.
7. **A lista de espera só marca e registra em log.** O `AvisarListaEspera` grava `avisado_em` e escreve no log, mas não envia mensagem ao paciente. O painel só lista as entradas (`/lista-espera`, sem rota de inclusão).
8. **Feriados móveis só até 2020.** `config/feriados.php` lista feriados móveis de 2019 e 2020. Carnaval, Sexta-feira Santa e Corpus Christi de anos seguintes não bloqueiam a agenda.
9. **Dependência de chaves fora do banco.** Perder ou trocar a `APP_KEY` ou a `CPF_HASH_KEY` torna CPF e notas ilegíveis ou impossíveis de buscar. O `.env.example` traz valores fixos de desenvolvimento, que não podem ir para produção.
10. **Busca por nome sem tolerância a erro** (`ilike`). O problema relatado pelas clínicas grandes em 2023 continua. O teste com Meilisearch daquele ano foi revertido (veja os [candidatos descartados](adrs/README.md#candidatos-avaliados-que-não-viraram-adr)).
11. **Banco único com uma instância.** O rastro mais recente sobre redundância é o postmortem de 2022 ("uma instância"). Manutenção do RDS significa indisponibilidade: em 2024-02-07, uma atualização foi agendada para "quinta 22h, uns 10 min de indisponibilidade" (`contexto/slack/arquitetura.md`). As fontes não confirmam que ela aconteceu.
12. **Documentação de 2019 desatualizada.** O `docs/ARQUITETURA.md` descreve mecanismos que não existem mais e pode induzir pessoas e agentes de IA ao erro. Este HLD e as ADRs são a referência atual.
