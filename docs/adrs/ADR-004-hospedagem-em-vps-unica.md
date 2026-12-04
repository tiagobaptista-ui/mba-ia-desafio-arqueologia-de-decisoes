# ADR-004: Hospedagem em uma VPS única

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO)
- **Relações:** superseded by [ADR-010](ADR-010-migracao-da-infraestrutura-para-a-aws.md)

## Contexto e problema

O MVP precisava de um ambiente de produção para julho de 2019. A ata do kickoff registra apenas: "Hospedagem: uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups", e "Envio de e-mail: SMTP do provedor da VPS por enquanto" (`contexto/atas/2019-04-02-kickoff-tecnico.md`).

## Fatores de decisão

- **Needs Input:** as fontes não registram o critério da escolha (custo, simplicidade, experiência do Rafael ou outro).

## Opções consideradas

1. **Uma VPS com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor.**
2. **Needs Input:** não há registro de alternativa avaliada, como provedor de nuvem com serviços gerenciados ou PaaS.

## Decisão

Produção numa única VPS, com tudo no mesmo servidor e backup diário do banco feito pelo provedor (`docs/ARQUITETURA.md`, seção Infraestrutura). O deploy era feito por `scripts/deploy.sh`, e o crontab do usuário `deploy` chamava `php artisan schedule:run` a cada minuto (`48fa4b5`, 2019-06-25). Em 2020, a fila ganhou um worker ([ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)), e as fontes divergem sobre onde ele rodava na VPS (ver abaixo).

## Consequências

### Positivas

- Um ambiente só, com deploy por script, suficiente para o MVP entrar no ar em 2019-07-01 (Slack #arquitetura).

### Negativas

- **O SMTP do provedor da VPS ficava lento à tarde**, o que contribuiu para o comando de lembretes levar 14 minutos em fevereiro de 2020 (Slack #arquitetura, 2020-02-11).
- **O Postgres ficava apertado na VPS à tarde.** Isso pesou contra usar o driver `database` na fila (Slack #arquitetura, 2020-02-12; [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)).
- **O disco da VPS chegou a 85% em 2020-05-06.** O Marcos perguntou quem cuidava dos backups, e o Rafael respondeu: "eu. tem dump velho lá, limpo hoje" (Slack #arquitetura). A ata do kickoff já registrava que ele cuidava "do servidor e dos backups".

## Divergências entre fontes

Onde o worker da fila rodava na VPS:

- O commit `e4cf1d5` (2020-02-12) cria o arquivo `scripts/supervisor/horalis-worker.conf`, comentado como "worker da fila de lembretes na VPS (/etc/supervisor/conf.d/horalis-worker.conf)". Ele roda `php /var/www/horalis/artisan queue:work` direto no servidor, como o usuário `deploy`. O mesmo commit adiciona o serviço `worker` ao `docker-compose.yml`, que é o ambiente de desenvolvimento.
- No Slack #arquitetura, o Marcos sugeriu "roda o worker num container separado" (2020-02-12) e depois anunciou "worker rodando no container `worker`, com supervisor reiniciando se cair" (2020-02-17).

Fonte adotada: o commit, para o que estava configurado para a VPS, porque é o arquivo versionado e traz o caminho de instalação no servidor. O Slack fica registrado como o relato do time. As fontes não permitem dizer qual das duas formas rodava de fato em produção, e isso fica como Needs Input.

## Needs Input

- Por que uma VPS, e não outra forma de hospedagem?
- Havia alternativa avaliada? Qual era o custo previsto?
- Na produção da VPS, o worker rodava sob supervisor direto no servidor (como no `scripts/supervisor/horalis-worker.conf`) ou num contêiner (como diz o Slack)?

## Substituição

Substituída pela [ADR-010](ADR-010-migracao-da-infraestrutura-para-a-aws.md). A migração para a AWS terminou em junho de 2021 (Slack #arquitetura, 2021-06-07), e os scripts da VPS foram removidos em `cad4e26` (2021-06-08).

## Evidências

- Commits: `48fa4b5` (script de deploy e crontab da VPS), `e4cf1d5` (configuração do supervisor para o worker na VPS), `cad4e26` (remoção).
- Arquivos (removidos, existem no histórico): `scripts/deploy.sh`, `scripts/crontab`, `scripts/supervisor/horalis-worker.conf`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md`, `docs/ARQUITETURA.md`, `contexto/slack/arquitetura.md`.
