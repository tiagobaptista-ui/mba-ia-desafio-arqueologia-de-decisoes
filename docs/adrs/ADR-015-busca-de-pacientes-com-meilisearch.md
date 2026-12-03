# ADR-015: Busca de pacientes com Laravel Scout e Meilisearch

- **Status:** Rejected
- **Data:** 2023-06-06
- **Decisores:** Rafael Lima, Marcos Teixeira, Thiago Fonseca
- **Relações:** nenhuma

## Contexto e problema

Em 2023-05-09, o Marcos relatou que as clínicas grandes reclamavam da busca de pacientes: se a recepção digita o nome com erro ou sem acento, a busca não acha. O Marcos e o Thiago propuseram testar Laravel Scout com Meilisearch, "um buscador que entende quando a pessoa digita 'Joao Sauza' querendo dizer 'João Souza'". O Rafael aprovou como teste: "duas semanas e a gente decide" (`contexto/slack/geral.md`).

## Fatores de decisão

- Tolerância a erro de digitação e a falta de acento na busca por nome.
- Custo de operar mais um serviço: índice, reindexação quando falha, backup e alerta.
- O volume atual: a maior clínica tem cerca de 30 mil pacientes.

## Opções consideradas

1. **Laravel Scout com Meilisearch num contêiner ao lado do worker**, testado de 2023-05-16 a 2023-06-06:
   - `a08461f` (2023-05-16): Scout, `config/scout.php` e o `Paciente` indexável;
   - `0494bd3` (2023-05-16): Meilisearch no compose;
   - `8629f57` (2023-05-18): a busca do painel passa a usar `Paciente::search`, e o README ganha a instrução do `scout:import`. No mesmo dia, o Marcos avisou que "a busca por nome do painel tá usando o Scout".
2. **Manter a busca no banco** e, "se precisar", melhorar o filtro por nome (Thiago).

## Decisão

A opção 1 foi rejeitada em 2023-06-06. Pelo resultado do teste, "não compensou": é "mais um serviço pra manter (índice, reindexação quando falha, backup, alerta), e pro volume atual a diferença foi pequena" (Marcos). "a busca de hoje no banco dá conta" (Thiago). O Rafael autorizou reverter.

Saíram três reverts na `main`: `a9de541`, `307e564` e `c99efbb`. O contêiner foi desligado em 2023-06-07.

## Consequências

### Positivas

- Nenhum serviço a mais para operar. Durante o teste, um reinício do Meilisearch de madrugada perdeu as atualizações daquela hora, e o índice da Serra Azul ficou desatualizado até ser reindexado. A Juliana relatou o problema em 2023-05-24 ("ficou desatualizado ontem"), e o Thiago explicou a causa na mesma conversa.

### Negativas

- **O problema que motivou o teste continua.** No HEAD, a busca por nome é um `ilike` no Postgres (`app/Http/Controllers/PacienteController.php`), que não tolera erro de digitação. As fontes não registram melhoria posterior do filtro.

## Needs Input

- Quais foram os números do teste? O Marcos combinou "trazemos os números", mas eles não estão nas fontes.
- Alguma melhoria da busca no próprio banco foi avaliada depois da rejeição?

## Evidências

- Commits: `a08461f`, `0494bd3`, `8629f57`, `a9de541`, `307e564`, `c99efbb`.
- Arquivos: `config/scout.php` (removido), `app/Http/Controllers/PacienteController.php`, `docker-compose.yml`.
- Rastros: `contexto/slack/geral.md` (2023-05-09 a 2023-06-07).
