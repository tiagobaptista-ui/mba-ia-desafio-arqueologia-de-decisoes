# ADR-012: Sessão do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima (implementação de Thiago Fonseca, `4e96d46`)
- **Relações:**
  - depends on [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)
  - relates to [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md)

## Contexto e problema

Junto com os anexos sumidos ([ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md)), havia outra reclamação em 2021-08-10: usuários sendo deslogados do nada. A sessão ficava em arquivo, em `storage/framework/sessions`, e a troca de instância perdia a sessão (Juliana e Thiago, Slack #arquitetura, 2021-08-10). O arranjo vinha de 2019 (`docs/ARQUITETURA.md`, seção Autenticação).

## Fatores de decisão

- Rodar mais de uma instância da aplicação atrás do balanceador.
- Reaproveitar o Redis que já existia: "a gente já tem no ElastiCache".

## Opções consideradas

1. **Sessão no Redis, com `SESSION_DRIVER=redis` usando a conexão existente.**
2. **Needs Input:** as fontes não registram outra alternativa avaliada, como sessão no banco ou afinidade de sessão no balanceador.

## Decisão

"no mesmo movimento a sessão vai pro Redis" e "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe" (Rafael, 2021-08-10). Implementada em `4e96d46` (2021-08-17), com `config/session.php`, `config/cache.php` e `.env.example`. As duas instâncias voltaram ao balanceador em 2021-08-18.

## Consequências

### Positivas

- A sessão vale em qualquer instância. Com ela no Redis, as duas instâncias voltaram ao balanceador em 2021-08-18 (Thiago, Slack #arquitetura). As fontes não trazem uma verificação específica do login depois da mudança: a do Marcos foi de upload e download.
- Nenhum serviço novo: usa o Redis que veio com a fila ([ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)).

### Negativas

- **O Redis passou a guardar fila e sessão** (`docs/postmortems/2022-04-12-deploy-travado.md`: "Redis gerenciado (ElastiCache) para fila e sessões"). A disponibilidade do login passa a depender do Redis.
- **O mesmo commit também mudou o cache.** O `4e96d46` trocou `CACHE_DRIVER` para `redis` no `.env.example`, o que o Slack não discutiu. No HEAD, esse cache guarda a trava de despacho dos lembretes ([ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)). As fontes não registram o motivo dessa troca.

## Evidências

- Commits: `4e96d46`.
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-18), `docs/ARQUITETURA.md` (Autenticação), `docs/postmortems/2022-04-12-deploy-travado.md`.
