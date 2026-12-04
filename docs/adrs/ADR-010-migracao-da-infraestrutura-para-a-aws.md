# ADR-010: Migração da infraestrutura da VPS para a AWS

- **Status:** Accepted
- **Data:** 2021-06-07
- **Decisores:** Rafael Lima (Needs Input: quem mais participou)
- **Relações:** supersedes [ADR-004](ADR-004-hospedagem-em-vps-unica.md)

## Contexto e problema

Até 2021, a produção rodava numa VPS única ([ADR-004](ADR-004-hospedagem-em-vps-unica.md)). A migração aparece nas fontes só depois de concluída. Em 2021-06-07, o Rafael registrou no Slack: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30". No mesmo dia, ele apresentou o Thiago Fonseca, que "começou hoje e vai cuidar de infra" (`contexto/slack/arquitetura.md`).

## Fatores de decisão

- **Needs Input:** as fontes não dizem por que a empresa saiu da VPS, nem por que escolheu a AWS.

## Opções consideradas

1. **AWS com serviços gerenciados:** RDS para o PostgreSQL, ElastiCache para o Redis, aplicação e worker na AWS.
2. **Needs Input:** não há registro de alternativas avaliadas (outro provedor, VPS maior, PaaS). Em 2020, o Rafael tinha dito que reveria o SQS "se um dia a gente for pra lá", e as fontes não registram essa revisão. O HEAD continua com a fila no Redis ([ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)).

## Decisão

Infraestrutura na AWS com Postgres gerenciado (RDS), Redis gerenciado (ElastiCache), aplicação e worker, atrás de um balanceador. Os commits acompanham a mudança:

- `69b2887` (2021-05-11): configuração para rodar atrás do load balancer (`app/Http/Middleware/TrustProxies.php`).
- `cad4e26` (2021-06-08): remoção do script de deploy, do crontab e do supervisor da VPS.
- `d93c79b` (2021-06-15): serviço `scheduler` (`schedule:work`) no `docker-compose.yml` de desenvolvimento, uma semana depois de o crontab da VPS sair. As fontes não dizem como o scheduler passou a rodar em produção.

Em 2022, o postmortem descreve a infraestrutura como RDS com uma instância, duas instâncias da aplicação atrás de um balanceador, um contêiner de worker, ElastiCache para fila e sessões, e deploy por pipeline (`docs/postmortems/2022-04-12-deploy-travado.md`).

## Consequências

### Positivas

- O banco gerenciado tem criptografia de disco ativa (e-mail da DPO, `contexto/emails/2022-05-03-dpo-criptografia.md`).
- A aplicação pôde rodar com mais de uma instância atrás do balanceador. Na mensagem de 2021-08-10, o Thiago avisou que tinha subido "ontem no fim do dia" a segunda instância (Slack #arquitetura).

### Negativas

- **O limite de conexões do RDS virou preocupação.** Em 2022, ele pesou na escolha do modelo de tenancy (`contexto/atas/2022-05-20-reuniao-tenancy.md`, opção b).
- **Manutenção do RDS gera indisponibilidade agendada.** Em 2024-02-07, o Thiago avisou: "atualização do RDS agendada pra quinta 22h, uns 10 min de indisponibilidade" (Slack #arquitetura). As fontes não confirmam que ela aconteceu.
- **A segunda instância expôs o estado guardado no disco de cada servidor.** Quando ela subiu, anexos sumiram e usuários foram deslogados, porque anexos e sessões ficavam no disco local (Juliana, Slack #arquitetura, 2021-08-10). A instância teve que sair do balanceador até esse estado ir para fora delas. O problema vem de rodar mais de uma instância com estado local, não da AWS em si, e foi tratado na [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md) e na [ADR-012](ADR-012-sessao-no-redis.md).

## Needs Input

- Por que migrar da VPS e por que para a AWS? Que problema da VPS motivou a mudança?
- Quando a decisão foi tomada? O primeiro rastro é o commit de load balancer de 2021-05-11, e o registro no Slack só aparece depois da migração concluída.
- Quais alternativas foram avaliadas? O SQS foi reconsiderado na chegada à AWS?
- Como o scheduler roda em produção desde a saída da VPS? O `d93c79b` só mexe no compose de desenvolvimento.

## Evidências

- Commits: `69b2887`, `cad4e26`, `d93c79b`.
- Arquivos: `app/Http/Middleware/TrustProxies.php`, `docker-compose.yml`, `scripts/deploy.sh` (removido).
- Rastros: `contexto/slack/arquitetura.md` (2021-06-07 e 2021-08-10), `docs/postmortems/2022-04-12-deploy-travado.md`, `contexto/atas/2022-05-20-reuniao-tenancy.md`.
