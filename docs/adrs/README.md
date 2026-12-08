# Decisões arquiteturais da Horalis (2019–2025)

Esta é a porta de entrada das ADRs reconstruídas a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`).

Convenções:

- formato MADR, em português;
- status em inglês, com os termos do curso;
- data no formato `AAAA-MM-DD`, que é a da decisão e está sustentada por um commit ou rastro citado na própria ADR;
- **Needs Input** marca o que as fontes não respondem.

Para o retrato do sistema hoje, veja o [HLD](../HLD.md) e os [diagramas C4](../c4/).

## Linha do tempo

| # | Título | Status | Data |
|---|--------|--------|------|
| [ADR-001](ADR-001-monolito-laravel-com-blade.md) | Monólito PHP/Laravel com telas Blade renderizadas no servidor | Accepted | 2019-04-02 |
| [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) | PostgreSQL como banco de dados | Accepted | 2019-04-02 |
| [ADR-003](ADR-003-um-schema-por-clinica.md) | Um schema do PostgreSQL por clínica | Superseded | 2019-04-02 |
| [ADR-004](ADR-004-hospedagem-em-vps-unica.md) | Hospedagem em uma VPS única | Superseded | 2019-04-02 |
| [ADR-005](ADR-005-lembretes-sincronos-por-comando-agendado.md) | Lembretes enviados de forma síncrona por um comando agendado | Superseded | 2019-06-03 |
| [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md) | Fila no Redis com worker dedicado para os lembretes | Accepted | 2020-02-12 |
| [ADR-007](ADR-007-lembrete-por-sms-com-interface-de-canal.md) | Lembrete por SMS (Twilio) atrás da interface `CanalLembrete` | Accepted | 2020-03-10 |
| [ADR-008](ADR-008-api-rest-versionada-na-url.md) | API REST versionada na URL (`/api/v1`), dentro do monólito | Accepted | 2021-02-17 |
| [ADR-009](ADR-009-autenticacao-do-app-com-sanctum.md) | Autenticação do app do paciente com Laravel Sanctum | Accepted | 2021-02-17 |
| [ADR-010](ADR-010-migracao-da-infraestrutura-para-a-aws.md) | Migração da infraestrutura da VPS para a AWS | Accepted | 2021-06-07 |
| [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md) | Anexos no S3 com download por URL pré-assinada | Accepted | 2021-08-10 |
| [ADR-012](ADR-012-sessao-no-redis.md) | Sessão do painel no Redis | Accepted | 2021-08-10 |
| [ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas.md) | Criptografia por campo do CPF e das notas clínicas, com hash HMAC | Accepted | 2022-05-04 |
| [ADR-014](ADR-014-schema-unico-com-tenant-id.md) | Schema único com `tenant_id` e escopo global na aplicação | Accepted | 2022-05-20 |
| [ADR-015](ADR-015-whatsapp-como-canal-principal-de-lembrete.md) | WhatsApp Cloud API como canal principal, com fallback para SMS | Accepted | 2023-09-12 |

### Os grandes movimentos

- **2019, MVP para três clínicas** ([001](ADR-001-monolito-laravel-com-blade.md)–[005](ADR-005-lembretes-sincronos-por-comando-agendado.md)): monólito Laravel/Blade, PostgreSQL, um schema por clínica, uma VPS e lembrete por e-mail síncrono.
- **2020, os lembretes não escalam e o e-mail não é lido** ([006](ADR-006-fila-redis-com-worker-dedicado.md), [007](ADR-007-lembrete-por-sms-com-interface-de-canal.md)): fila no Redis e SMS atrás de uma interface de canal.
- **2021, app do paciente e AWS** ([008](ADR-008-api-rest-versionada-na-url.md)–[012](ADR-012-sessao-no-redis.md)): API REST v1 com Sanctum, migração para a AWS e estado fora das instâncias (S3 e sessão no Redis).
- **2022, o deploy de 5h30 desfaz a decisão de tenancy de 2019** ([013](ADR-013-criptografia-de-cpf-e-notas-clinicas.md), [014](ADR-014-schema-unico-com-tenant-id.md)): primeiro a criptografia por campo recomendada pela DPO e posta como condição na ata, depois o schema único com `tenant_id`.
- **2023, canais** ([015](ADR-015-whatsapp-como-canal-principal-de-lembrete.md)): o WhatsApp vira o canal principal, com o SMS como fallback. No mesmo ano, um teste de busca com Meilisearch foi revertido antes de chegar ao HEAD e está entre os descartados abaixo.
- **2024–2025:** as fontes não registram nova decisão arquitetural. O período tem funcionalidades dentro do monólito (reagendamento pelo app em `09c6423`, relatório de faltas em `da7e7f6` e `c9c0c54`), correções, refatorações, testes, atualização de dependência (`4e03756`) e infraestrutura de desenvolvimento (veja os descartados abaixo).

## Relações entre as ADRs

Cada seta corresponde a uma relação declarada nos metadados das ADRs. Substituição e emenda aparecem nas duas pontas, mas no diagrama ficam com uma seta só.

```mermaid
flowchart LR
    A001["ADR-001 Monólito Laravel + Blade"]
    A002["ADR-002 PostgreSQL"]
    A003["ADR-003 Schema por clínica<br/>(Superseded)"]
    A004["ADR-004 VPS única<br/>(Superseded)"]
    A005["ADR-005 Lembrete síncrono<br/>(Superseded)"]
    A006["ADR-006 Fila Redis + worker"]
    A007["ADR-007 SMS + CanalLembrete"]
    A008["ADR-008 API REST /api/v1"]
    A009["ADR-009 Sanctum"]
    A010["ADR-010 AWS"]
    A011["ADR-011 Anexos no S3"]
    A012["ADR-012 Sessão no Redis"]
    A013["ADR-013 Criptografia por campo"]
    A014["ADR-014 Schema único com tenant_id"]
    A015["ADR-015 WhatsApp + fallback SMS"]

    A003 -->|depends on| A002
    A014 -->|supersedes| A003
    A014 -->|depends on| A013
    A010 -->|supersedes| A004
    A006 -->|supersedes| A005
    A007 -->|depends on| A006
    A015 -->|amends| A007
    A008 -.->|relates to| A001
    A009 -->|depends on| A008
    A011 -->|depends on| A010
    A012 -->|depends on| A006
    A012 -.->|relates to| A011

    classDef superseded fill:#eeeeee,stroke:#999999,color:#555555
    class A003,A004,A005 superseded
```

## Pontos de atenção para quem lê

- **Divergências registradas.** Cada ADR diz qual fonte adotou e por quê.
  - **Sobre o motivo de uma decisão.** Na [ADR-014](ADR-014-schema-unico-com-tenant-id.md), a ata de 2022 diz que a unificação foi por causa do deploy, enquanto o #geral de 2023 fala em economia de RDS. A ADR adota a ata.
  - **Entre o git e o Slack, sobre fatos e datas.**
    - Onde o worker rodava na VPS ([004](ADR-004-hospedagem-em-vps-unica.md), [006](ADR-006-fila-redis-com-worker-dedicado.md)).
    - Quem fez o primeiro lembrete e em que dia ([005](ADR-005-lembretes-sincronos-por-comando-agendado.md)).
    - A fila anunciada antes do commit que a cria ([006](ADR-006-fila-redis-com-worker-dedicado.md)).
    - O piloto de WhatsApp anterior ao primeiro código de WhatsApp ([015](ADR-015-whatsapp-como-canal-principal-de-lembrete.md)).
- **Needs Input.** As fontes não respondem o porquê do PostgreSQL ([002](ADR-002-postgresql-como-banco-de-dados.md)), da VPS ([004](ADR-004-hospedagem-em-vps-unica.md)) e da migração para a AWS ([010](ADR-010-migracao-da-infraestrutura-para-a-aws.md)). Também não registram as alternativas avaliadas em [005](ADR-005-lembretes-sincronos-por-comando-agendado.md), [011](ADR-011-anexos-no-s3-com-url-pre-assinada.md) e [012](ADR-012-sessao-no-redis.md), o abandono do GraphQL ([008](ADR-008-api-rest-versionada-na-url.md)), a remoção do canal de e-mail e o piloto de WhatsApp que não aparece no git ([015](ADR-015-whatsapp-como-canal-principal-de-lembrete.md)).
- **O `docs/ARQUITETURA.md` é de 2019.** Ele descreve o estado das ADRs 001–005, quase todo substituído depois. Não use como retrato atual.

## Candidatos avaliados que não viraram ADR

Critério usado, a regra dos 3 Es: a decisão precisa ser **estrutural** (muda componentes, dados, integrações ou implantação e é cara de reverter), **evidente** (uma escolha identificável nas fontes, e não um detalhe de implementação ou consequência de outra decisão) e **estável** (vale por um período significativo, e não é um ajuste de parâmetro que muda a cada incidente). Basta faltar um E para ficar de fora.

| Candidato | Evidência | Por que não pede ADR |
|-----------|-----------|----------------------|
| Busca de pacientes com Laravel Scout e Meilisearch (POC de 2023) | `a08461f`, `0494bd3`, `8629f57`, revertidos em `a9de541`, `307e564` e `c99efbb`; `contexto/slack/geral.md` (2023-05-09 a 2023-06-07) | **Não é estável, e nada dele ficou no sistema.** Foi um experimento aprovado como teste ("ok, mas é teste. duas semanas e a gente decide", Rafael), que ficou na `main` de 2023-05-16 a 2023-06-06. Em 2023-06-06, o Marcos relatou que "não compensou": era "mais um serviço pra manter", e "pro volume atual a diferença foi pequena". Os três commits foram revertidos no mesmo dia. O contêiner foi desligado em 2023-06-07. Nada do teste está no HEAD: não há Scout, `config/scout.php` nem Meilisearch no compose, e a busca por nome continua um `ilike` em `app/Http/Controllers/PacienteController.php`. O problema que motivou o teste continua e está no risco 10 do [HLD](../HLD.md). |
| Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf`; `contexto/slack/geral.md` (2023-01-10) | **Não é estrutural.** É ferramenta de formatação do desenvolvimento, sem efeito na arquitetura do sistema. A conversa no Slack é sobre rebase e blame, não sobre o sistema. |
| Timeout, tentativas e backoff dos jobs | `83763e2`; `contexto/slack/arquitetura.md` (2024-03-12) | **Não é estrutural nem estável.** É ajuste de parâmetros dentro da decisão da fila ([ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)), feito em reação a um incidente e que pode mudar no próximo. Está registrado como consequência na ADR-006. |
| Upgrades de Laravel/PHP e `composer.lock` versionado | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; `contexto/slack/arquitetura.md` (2023-07-05) | **Não é evidente como escolha.** É manutenção da stack decidida na [ADR-001](ADR-001-monolito-laravel-com-blade.md), sem alternativa em disputa. Sobre o upgrade para o Laravel 10, o Rafael registrou "nada, só dependência". |
| Versões do Postgres e do Redis no compose | `ea99585`, `3962b4f`, `c83bd4a` | **Não é evidente como escolha.** Atualização de versão de componentes já decididos ([ADR-002](ADR-002-postgresql-como-banco-de-dados.md), [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)). |
| "Agora" no fuso de cada clínica nos lembretes | `81c9949`; `contexto/slack/geral.md` (2022-11-08) | **Não é estrutural.** É correção de bug introduzido na reescrita da unificação. Fica registrado como consequência na [ADR-014](ADR-014-schema-unico-com-tenant-id.md). |
| Scheduler em contêiner próprio no compose | `d93c79b`, `cad4e26` | **Não é evidente como decisão autônoma.** O commit só acrescenta o serviço ao `docker-compose.yml` de desenvolvimento, uma semana depois de o crontab da VPS sair (`cad4e26`), sem discussão nas fontes. Está registrado na [ADR-010](ADR-010-migracao-da-infraestrutura-para-a-aws.md), com a forma de execução em produção como Needs Input. |
| Remoção do canal de e-mail dos lembretes | `16d93d2`, `5b4aca3` | **Não é evidente como decisão autônoma.** O e-mail saiu da cadeia de canais no mesmo commit que implementou a [ADR-015](ADR-015-whatsapp-como-canal-principal-de-lembrete.md) (`16d93d2`), e o `5b4aca3` só apagou a classe que sobrou. Nenhuma fonte discute a remoção. Está registrada como consequência na ADR-015, com o porquê como Needs Input. |
| Evento de mudança de status e listeners (log e lista de espera) | `8aad4ed`, `9c5c3ab`, `3f24942` | **Não é estrutural.** É padrão interno de código dentro do monólito, sem mudança de componente, integração ou dado compartilhado. É matéria de LLD, fora do escopo. |
| Extração do serviço de disponibilidade | `e3b2252`, `a09664a`, `8cd4f7d` | **Não é estrutural.** Refatoração interna do monólito, sem novo componente, integração ou dado: reúne num serviço a regra de horários que estava duplicada entre o painel e a API. A duplicação até 2025 está registrada como consequência negativa na [ADR-008](ADR-008-api-rest-versionada-na-url.md). |
| Regras de processo de deploy (sem deploy na sexta, congelamento de fim de ano, janela fora do horário comercial) | `contexto/slack/arquitetura.md` (2020-02-14, 2020-11-27, 2022-12-15); `contexto/slack/geral.md` (2024-12-13); `docs/postmortems/2022-04-12-deploy-travado.md` (Ações) | **Não é estrutural.** É processo do time, não arquitetura do sistema. |
| MinIO trocado pelo s3mock no ambiente de desenvolvimento | `72295a3`, `23ac85a` | **Não é estrutural para o sistema.** É ferramenta do ambiente local, que só simula o S3 decidido na [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md). |
