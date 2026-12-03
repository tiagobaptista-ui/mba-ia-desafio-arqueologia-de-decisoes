# ADR-009: Autenticação do app do paciente com Laravel Sanctum (token opaco por dispositivo)

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, Juliana Prado
- **Relações:** depends on [ADR-008](ADR-008-api-rest-versionada-na-url.md)

## Contexto e problema

A API do app ([ADR-008](ADR-008-api-rest-versionada-na-url.md)) precisava autenticar pacientes, que até então não tinham login. Era preciso poder derrubar o acesso de um paciente, por exemplo quando ele perde o celular ou quando a clínica o bloqueia (Slack #arquitetura, 2021-02-17).

## Fatores de decisão

- Revogar um token individual de forma simples.
- Não reinventar sessão em cima do mecanismo escolhido.
- Preferir componente oficial do Laravel a dependência de terceiro.

## Opções consideradas

1. **JWT com `tymon/jwt-auth`.** Proposta da Beatriz, que usava no emprego anterior. Descartada porque o JWT stateless é difícil de revogar (Juliana). À proposta de blacklist no cache ou token curto com refresh, o Rafael respondeu: "aí a gente reinventa sessão em cima de jwt".
2. **Laravel Sanctum.** Token opaco guardado no banco: revogar é apagar a linha. É oficial do Laravel, "menos uma dependência de terceiro" (Beatriz).

## Decisão

Opção 2: "REST, /api/v1, Sanctum com um token por dispositivo" (Rafael, 2021-02-17).

Implementação:

- `4381c6b`: instala o Sanctum (`config/sanctum.php` e migration da `personal_access_tokens`).
- `e75f608`: login do paciente por token (`app/Http/Controllers/Api/V1/AuthController.php` e senha no `Paciente`).
- `7e10085`: a recepção define a senha do app na ficha do paciente.

No HEAD, o `POST /api/v1/auth/token` recebe e-mail, senha, slug da clínica e o nome opcional do dispositivo, e o token criado leva esse nome.

## Consequências

### Positivas

- Revogação por linha no banco, como foi pedido.
- Uma dependência oficial a menos de terceiros.

### Negativas

- **Com o schema por clínica ([ADR-003](ADR-003-um-schema-por-clinica.md)), a `personal_access_tokens` teve que morar no schema da clínica.** O app mandava o slug no login e no header `X-Clinica`, e o middleware ajustava o `search_path` antes do Sanctum (Rafael, Slack #arquitetura, 2021-02-18). O arranjo saiu em duas etapas:
  - `827b1b7` (2022-06-28): com o schema único, o `search_path` deixou de existir, e o header `X-Clinica` passou a ser lido pelo novo middleware `IdentificarTenantPorCabecalho`.
  - `9356b12` (2022-07-12): o tenant passou a ser identificado pelo dono do token, e o `IdentificarTenantPorCabecalho` foi removido.
- **O token não expira por tempo.** No HEAD, `expiration` é `null` em `config/sanctum.php`, e o `createToken` do `AuthController` não passa data de expiração. A coluna `expires_at` existe desde a migration do upgrade para o Laravel 10 (`40d1dc9`, `database/migrations/2023_07_11_140500_add_expires_at_to_personal_access_tokens_table.php`), mas nada a preenche. O token vale até a linha ser apagada.

## Evidências

- Commits: `4381c6b`, `e75f608`, `7e10085`, `827b1b7`, `9356b12`, `40d1dc9`.
- Arquivos: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `app/Models/Paciente.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17 e 2021-02-18).
