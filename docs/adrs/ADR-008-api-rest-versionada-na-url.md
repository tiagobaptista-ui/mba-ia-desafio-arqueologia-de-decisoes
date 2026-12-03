# ADR-008: API REST versionada na URL (`/api/v1`), dentro do monólito

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, Marcos Teixeira
- **Relações:** relates to [ADR-001](ADR-001-monolito-laravel-com-blade.md)

## Contexto e problema

Em 2021-02-17, o Rafael e a Beatriz fecharam o escopo da primeira versão do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Até então, todo o sistema era Blade, e o app precisava de uma API. App de loja não permite forçar atualização, então há pacientes que ficam meses com a versão antiga instalada (Slack #arquitetura, 2021-02-17).

## Fatores de decisão

- Não quebrar o contrato de clientes antigos que não se atualizam.
- Versão fácil de enxergar no log e de rotear.
- Simplicidade: no app, a versão fica só na base URL.

## Opções consideradas

1. **REST com a versão na URL (`/api/v1/...`).** Proposta da Beatriz.
2. **Versão no header.** Levantada pelo Marcos ("versão no header não seria mais 'correto'?"). Descartada porque, na URL, a versão é mais fácil de ver no log e de rotear.
3. **Needs Input:** o `docs/ARQUITETURA.md` de 2019 previa o "App do paciente em React Native, consumindo uma API GraphQL". As fontes de 2021 não mencionam GraphQL e não explicam por que o plano mudou.

## Decisão

REST, com a versão na URL e a API no mesmo monólito, em `routes/api.php` ("a api mora no mesmo monolito", Rafael). Se mudar muito, vira `/api/v2`, e a v1 continua viva até o pessoal atualizar (Beatriz).

Implementação:

- O `routes/api.php` já vinha no skeleton do projeto inicial (`c5c258b`).
- `4381c6b` (2021-03-02): instala o Sanctum e troca `auth:api` por `auth:sanctum` na rota `/user` do skeleton.
- `e75f608` (2021-03-04): cria o grupo `/api/v1`, com o login.
- `c1f87bc`: horários.
- `5d1b376`: agendamentos.
- `b267361`: cancelamento.
- `4f09b9c`: testes da v1.

A `/api/v1` entrou em produção em 2021-03-24.

## Consequências

### Positivas

- A v1 continuou sendo a única versão. Ela ganhou dados do profissional e do serviço (`5da94bb`) e reagendamento (`09c6423`), e em 2023-08-01 a Beatriz registrou: "o app 3.0 continua usando /api/v1, não precisou de v2".
- A API mora no mesmo projeto e usa os mesmos models e a mesma tenancy do painel.

### Negativas

- O contrato da v1 precisa ser mantido enquanto houver versões antigas do app em uso (o raciocínio da própria Beatriz em 2021-02-17).
- **A v1 mudou o formato de uma resposta sem virar v2.** O `1cd87ff` (2021-07-13) trocou `->get()` por `->paginate(20)` na lista de agendamentos, o que muda a resposta e limita a lista a 20 itens por página. As fontes não registram se isso afetou versões antigas do app.
- **A regra de horários livres ficou duplicada entre a API e o painel até 2025.** O `HorarioController` da API tinha um cálculo próprio, que recebeu três correções: fuso da clínica (`a00525b`, 2022-03-15), bloqueios (`0ff7246`, 2022-11-22) e agendamentos cancelados (`70931e1`, 2023-02-07). Só em `8cd4f7d` (2025-02-18) a API passou a usar o mesmo serviço de disponibilidade do painel (`app/Agenda/Disponibilidade.php`).

## Needs Input

- Por que o plano de GraphQL do `docs/ARQUITETURA.md` foi abandonado?
- Uma API em serviço separado chegou a ser considerada?

## Evidências

- Commits: `c5c258b`, `4381c6b`, `e75f608`, `c1f87bc`, `5d1b376`, `b267361`, `4f09b9c`, `1cd87ff`, `09c6423`, `a00525b`, `0ff7246`, `70931e1`, `8cd4f7d`.
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`, `app/Http/Resources/AgendamentoResource.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17 a 2021-03-24 e 2023-08-01), `docs/ARQUITETURA.md` (Próximos passos).
