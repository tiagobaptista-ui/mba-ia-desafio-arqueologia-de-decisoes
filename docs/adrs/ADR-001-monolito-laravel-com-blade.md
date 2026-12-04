# ADR-001: Monólito PHP/Laravel com telas Blade renderizadas no servidor

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Helena Duarte (CEO), Rafael Lima (CTO), Juliana Prado (desenvolvedora)
- **Relações:** nenhuma

## Contexto e problema

O Horalis começou como um MVP de três meses para três clínicas parceiras (Clínica Movimento, Odonto Vila Mariana e Clínica Integrar), com as clínicas usando em produção no começo de julho de 2019. A Helena tratou o prazo como inegociável, porque a primeira mensalidade das parceiras começava a contar em julho. As telas do escopo eram agenda, cadastro de pacientes, marcação, lembrete e um relatório simples (ata do kickoff, `contexto/atas/2019-04-02-kickoff-tecnico.md`).

## Fatores de decisão

- O time (Rafael e Juliana) domina PHP e Laravel e já entregou projetos assim.
- Com três meses de prazo, não havia espaço para aprender uma stack nova nem para manter dois projetos (API e front).
- As telas do MVP são formulários e listagens, sem necessidade de interface muito dinâmica.

## Opções consideradas

1. **Monólito em PHP com Laravel e telas renderizadas no servidor em Blade.**
2. **Back-end em Node com uma SPA em React.** Descartada porque ninguém do time tinha experiência real com essa combinação, e o prazo não comportava a curva de aprendizado. O Rafael comentou que poderia fazer sentido rever no futuro, se houvesse app ou front mais rico.

## Decisão

Opção 1: um monólito Laravel com as telas em Blade e sem front-end separado. O commit `92b00f0` ("remove frontend do skeleton, vamos de blade puro", 2019-04-01) tirou do skeleton do Laravel 5.8 (`c5c258b`) o Vue, o Sass e o `webpack.mix.js`. Ele é do dia anterior ao kickoff, e a ata do dia 2019-04-02 é o registro formal da escolha. O `docs/ARQUITETURA.md` (julho de 2019) confirma: "Não existe front-end separado nem build de JavaScript". O visual vem de `public/css/painel.css`.

## Consequências

### Positivas

- Um único projeto para entregar e operar no prazo do MVP, que entrou no ar para as três parceiras em 2019-07-01 (Slack #arquitetura).
- A decisão continua vigente no HEAD. O painel está em `routes/web.php` e `resources/views/`, sem build de JavaScript. Quando o app do paciente chegou, em 2021, a API foi construída dentro do mesmo monólito ([ADR-008](ADR-008-api-rest-versionada-na-url.md)).

### Negativas

- **Needs Input:** as fontes não registram efeito negativo atribuído à escolha.
  - O Rafael deixou a revisão em aberto para quando houvesse app ou front mais rico, e não há registro de que ela tenha sido feita fora do caso da API ([ADR-008](ADR-008-api-rest-versionada-na-url.md)).
  - O `docs/ARQUITETURA.md` também previa "Separar a agenda num microsserviço em 2020, quando o número de clínicas justificar". Isso não aconteceu, e nenhuma fonte explica por quê.
  - O sistema passou por upgrades sucessivos do Laravel (`5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`), mas nenhuma fonte os trata como custo da escolha.

## Evidências

- Commits: `c5c258b` (projeto inicial em Laravel 5.8), `92b00f0` (remoção do front-end do skeleton).
- Arquivos: `routes/web.php`, `resources/views/layouts/painel.blade.php`, `public/css/painel.css`, `composer.json`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2), `docs/ARQUITETURA.md` (Visão geral).
- ADR ligada: a [ADR-008](ADR-008-api-rest-versionada-na-url.md) declara relação com esta.
