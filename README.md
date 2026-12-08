# Arqueologia de Decisões: a Horalis reconstruída com IA

Este fork reúne as decisões arquiteturais da Horalis de 2019 a 2025 e o retrato do sistema de hoje, reconstruídos a partir do código, do histórico do git e dos rastros incompletos em `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`. O enunciado original do desafio está no [commit `683762f`](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/683762f/README.md).

## Como navegar

| Ordem | O quê | Onde | Para quê |
|-------|-------|------|----------|
| 1 | Índice das decisões | [docs/adrs/README.md](docs/adrs/README.md) | Linha do tempo, grafo de relações (Mermaid), pontos de atenção e os 12 candidatos descartados pela regra dos 3 Es |
| 2 | As 15 ADRs | [docs/adrs/](docs/adrs/) | Uma decisão por arquivo, em MADR, com status, data, relações, `Needs Input` e evidências (commits, arquivos e rastros) |
| 3 | HLD do estado atual | [docs/HLD.md](docs/HLD.md) | O sistema no HEAD, nas dez seções do curso, com links para as ADRs vigentes e 12 riscos |
| 4 | Diagramas C4 | [docs/c4/](docs/c4/) | `docs/c4/horalis-c1.puml` (contexto), `docs/c4/horalis-c2.puml` (containers) e `docs/c4/horalis-c3.puml` (componentes da aplicação) |

Sugestão de leitura: comece pelo índice para ter a história, abra as ADRs que interessam e termine no HLD e no C4 para ver o resultado de hoje. Se você é um agente de IA chegando agora, **não use o `docs/ARQUITETURA.md` como retrato atual**: ele é de 2019.

## Ferramentas de IA e o papel de cada uma

| Ferramenta | Papel |
|------------|-------|
| **Claude Code** (app desktop, modelo Claude Opus) | Ferramenta principal. Leu o código, o `git log` e os rastros pelo terminal, redigiu as ADRs, o índice, o HLD, o C4 e este README, e rodou as verificações. |
| **Skill `tlc-spec-driven`** (no Claude Code) | Organizou o trabalho em Specify, Design, Tasks e Execute. Os requisitos viraram IDs rastreáveis, um para cada critério de aceite, e o mapa de decisões foi aprovado antes de qualquer ADR ser escrita. Os artefatos de planejamento ficaram locais, fora do git. |
| **Subagente revisor** (Claude Code, contexto limpo) | Leu as ADRs sem o raciocínio que as produziu e conferiu cada afirmação contra as fontes, procurando invenção, citação errada e porquê sem fonte. |
| **Script de verificação** (Python, escrito pela IA e revisado) | Confere os critérios objetivos do avaliador: nome, numeração, ordem de data, status, seções, existência de todo hash citado (`git cat-file -e`) e dos caminhos do repositório citados com prefixo de pasta conhecido (`git log main -- <caminho>`), pares de substituição e emenda, coerência entre o Mermaid e os metadados, e o diff de restrições. |
| **PlantUML 1.2026.10** (jar oficial, JDK 21) | Compilou os três níveis com o mesmo `-checkonly` do avaliador. |

Os plugins de ADR e C4 do professor não foram usados. Eles traduziriam o status e o `Needs Input`, usariam outro formato de data e não citariam commits, e o gerador de C4 parte de um FDD que este repositório não tem. Preferi escrever direto no formato pedido, com a IA presa às fontes.

## Como o trabalho foi organizado

1. **Contexto do repositório.** Um `/init` gerou um `CLAUDE.md` local, fora do git porque o desafio proíbe mudanças fora das quatro pastas, para que cada nova sessão soubesse as restrições e que o `docs/ARQUITETURA.md` está desatualizado.
2. **Rastros primeiro, inteiros.** Na ordem: `contexto/LEIA-ME.md`, as duas atas, o e-mail da DPO, o Slack #arquitetura, o #geral e o postmortem. Os rastros têm o porquê, e o código não tem. Nenhum rastro foi resumido por subagente, para não perder detalhe.
3. **Histórico completo do git.** `git log --reverse` com autor e corpo, depois `git show --stat` nos commits candidatos e `git show <hash>:<arquivo>` para ler o que já foi removido: o `DefinirSchemaTenant`, o `scripts/deploy.sh`, o primeiro `EnviarLembretes`, o MinIO do compose de 2021. Os corpos dos commits estão vazios, exceto nos reverts, então todo porquê teve de vir dos rastros.
4. **Spec.** Cada critério de aceite virou um requisito com ID (ADR-01..09, IDX-01..03, HLD-01..03, C4-01..03, RDM-01..05, RST-01..02).
5. **Decisões que eram minhas.** Antes de escrever, a IA levantou as áreas cinzentas e eu decidi:
   - a POC do Meilisearch vira ADR `Rejected`, e não candidato descartado (escolha errada, desfeita depois da avaliação: veja o erro 13);
   - commits atômicos na `main`, com push;
   - baixar o PlantUML oficial;
   - não usar os plugins.
6. **Design: o mapa de decisões.** Uma tabela com as ADRs planejadas (16 na primeira versão), a data e a janela de cada uma, as relações, a evidência principal, onde há `Needs Input` e onde há divergência, e a lista de descartados. As ADRs só foram escritas depois desse mapa.
7. **Execução.** As ADRs foram escritas em ordem cronológica, com o script rodando depois de cada lote. Depois vieram o índice, o HLD (com a leitura dos controllers, migrations, configs e nginx do HEAD), o C4 (compilado assim que o primeiro nível ficou pronto) e por fim este README.
8. **Revisão independente.** Um subagente sem o contexto da redação conferiu cada ADR contra as fontes e devolveu 28 achados. Conferi cada um no git e nos rastros antes de aplicar, e só então vieram os commits. Uma segunda revisão, depois do push, achou mais 14 pontos, corrigidos em commits por cima. Por fim, a correção do avaliador tirou a POC do Meilisearch das ADRs.

## Prompts que escrevi ou adaptei

O prompt que abriu o trabalho foi o enunciado inteiro do desafio, colado depois da skill de planejamento:

```text
/tlc-spec-driven Desafio referente ao módulo Design Docs com IA.

Arqueologia de Decisões: Reconstruindo o Porquê de um Legado com IA
A Horalis é um SaaS de agendamento para clínicas que está no ar desde 2019. [...]
(o enunciado completo, com requisitos, restrições e critérios de aceite)
```

As decisões de julgamento ficaram comigo. A IA apresentava a pergunta com as opções e o risco de cada uma, e eu escolhia. Por exemplo:

```text
O teste com Scout + Meilisearch (commits a08461f a 8629f57, revertidos em 06/06/2023
após discussão no #geral) vira uma ADR com status Rejected ou entra na lista de
candidatos descartados do índice?
- ADR Rejected: registra por que a busca continua no Postgres, com motivos e
  alternativas tirados do #geral. Risco: o avaliador tratar um PoC como algo que
  não pede ADR.
- Lista de descartados: experimento temporário. Risco: perder cobertura.
→ Escolhi: ADR Rejected, que era a opção recomendada pela IA.
  O risco escrito na própria pergunta se confirmou na avaliação (erro 13).
```

O prompt do revisor independente foi escrito para que ele **não** recebesse minhas conclusões, só as fontes e a regra:

```text
Você é um revisor independente e cético. [...] Foram escritas 16 ADRs em
docs/adrs/ADR-*.md reconstruindo decisões arquiteturais a partir de três tipos de
fonte: (1) o código no HEAD, (2) o histórico do git, (3) rastros [...].

A regra do trabalho: nenhuma afirmação pode ser inventada. Todo porquê, alternativa,
consequência, data, número, citação entre aspas, autor de fala, nome de arquivo e
descrição do que um commit fez precisa estar sustentado por uma fonte. O que as
fontes não respondem deveria estar marcado como "Needs Input".

Procure especificamente:
- afirmações sem fonte ou que extrapolam a fonte (inferência apresentada como fato);
- citações entre aspas que não batem literalmente com o rastro, ou atribuídas à pessoa errada;
- datas erradas (inclusive datas deduzidas de "ontem", "sexta" etc.);
- commits descritos com conteúdo que não está no diff;
- porquês ou alternativas que deveriam ser Needs Input;
- divergências entre fontes que a ADR não registrou.

NÃO edite nenhum arquivo [...]. Devolva uma lista objetiva de achados, cada um com:
ADR, trecho problemático, o que a fonte realmente diz, e a gravidade.
```

## Erros da IA que peguei

A IA escreve rápido e soa convincente. Os erros 1 a 12 foram pegos confrontando o texto com a fonte. O 13 é de julgamento, sobre o que pede ADR, e foi apontado pelo avaliador.

### Pegos por mim durante a redação

1. **Prova atribuída à pessoa e ao fato errados (ADR-012).** O rascunho dizia que a sessão no Redis resolveu os logouts "conforme verificação do Marcos em 2021-08-18". A mensagem do Marcos naquele dia é "testei upload e download alternando instância, tudo ok": fala de anexos, não de login (`contexto/slack/arquitetura.md`). **Correção:** a ADR agora diz que as duas instâncias voltaram ao balanceador com a sessão no Redis (mensagem do Thiago) e registra que as fontes não trazem uma verificação específica do login.
2. **Pergunta transformada em afirmação (índice, descartados).** Para justificar que os upgrades de Laravel não pedem ADR, a IA citou como fala da fonte "a api não mudou nada pra fora". No Slack, essa frase é uma **pergunta** da Beatriz ("a api não mudou nada pra fora, né?"). Quem afirma é o Rafael: "nada, só dependência" (2023-07-05). **Correção:** a citação passou a ser a do Rafael.
3. **Número arredondado para cima (HLD).** O rascunho falava em "mais de 900 clínicas ativas". O #geral diz "chegamos a 900 clínicas ativas" (2025-02-03). **Correção:** "900 ativas em 2025-02-03".
4. **Causa inventada para uma consequência (ADR-001).** O primeiro rascunho listava como consequência negativa do monólito que "o mesmo deploy derrubou o painel e a API" no incidente de 2022. O postmortem atribui a queda à migration em 380 schemas, não ao fato de ser um monólito. **Correção:** a frase saiu, e a seção registra `Needs Input` para outras consequências negativas.
5. **Data deduzida apresentada como registrada (ADR-003).** A IA escreveu que a unificação foi "na janela de 2022-06-25". Essa data não aparece em fonte nenhuma: foi calculada a partir de "janela de sábado concluída", numa mensagem de segunda, 2022-06-27. **Correção:** a ADR cita a mensagem de 2022-06-27 como ela é.

### Pegos pelo revisor independente

Estes passaram pela minha leitura e pelo script, porque o script confere se hash e caminho existem, não se o commit diz o que o texto afirma. Foi o subagente revisor, lendo os diffs, que os encontrou. Conferi cada um com `git show` antes de corrigir.

6. **Afirmação genérica desmentida pelo código (ADR-014 e HLD).** O texto dizia que "comandos e jobs, que rodam sem contexto, filtram `tenant_id` explicitamente". O `EnviarLembreteAgendamento` recarrega o agendamento com `find($this->agendamentoId)`, sem filtro, e o `CriptografarDadosPacientes` percorre todas as clínicas. A IA generalizou a partir de um único arquivo, o `EnfileirarLembretes`. **Correção:** a ADR e o HLD listam quem filtra e quem não filtra, e o risco 1 do HLD cita o job.
7. **Commit certo para o fato errado (ADR-015, índice e HLD).** A remoção do canal de e-mail foi atribuída ao `5b4aca3` (2023-12-05), cuja mensagem é "remove canal de e-mail dos lembretes". O diff mostra que esse commit só apaga a classe. Quem tirou o e-mail da escolha de canais foi o `16d93d2`, três meses antes: a `FabricaDeCanais` só reconhece `whatsapp` e `sms`. **Correção:** as três peças citam o `16d93d2` e tratam o `5b4aca3` como limpeza.
8. **Descrição de commit sem ler o diff (ADR-008).** A ADR dizia que o `4381c6b` criou o `routes/api.php`. O arquivo vem do skeleton (`c5c258b`), e o `4381c6b` só trocou `auth:api` por `auth:sanctum` numa rota. O grupo `/api/v1` nasceu no `e75f608`. **Correção:** a lista de implementação foi refeita a partir dos diffs.
9. **Consequência positiva que era negativa (ADR-008).** A IA escreveu que a API "reaproveita os models, a tenancy e as regras do monólito", citando o `8cd4f7d` como exemplo. Esse commit é de 2025, e o diff dele remove o cálculo de horários que o controller da API mantinha por conta própria e que recebeu três correções próprias desde 2022 (`a00525b`, `0ff7246`, `70931e1`). Na mesma ADR, "a v1 evoluiu sem quebrar contrato" ignorava que o `1cd87ff` trocou `->get()` por `->paginate(20)`. **Correção:** as duas viraram consequências negativas, com a fonte literal da Beatriz ("não precisou de v2") no lugar da paráfrase.

O revisor também apontou divergências entre o git e o Slack que eu não tinha registrado: o worker em supervisor no servidor (git) contra o "container `worker`" (Slack), a fila anunciada às 09:40 com o commit às 16:10, e o piloto de WhatsApp de julho sem nenhum código de WhatsApp antes de setembro. Elas entraram nas ADRs 004, 005, 006 e 015 como divergências, com `Needs Input`.

### Pegos na segunda revisão

Depois do push, uma nova revisão de toda a entrega contra o código e os rastros encontrou 14 pontos. Os mais instrutivos:

10. **O mesmo erro corrigido num lugar e esquecido em outros (ADRs 005, 006, 007, 010 e 011).** O erro 5 tinha corrigido uma data deduzida na ADR-003. Ficaram outras cinco calculadas a partir de "ontem" numa mensagem: 2020-02-10, 2024-03-11 (duas vezes) e 2021-08-09 (duas vezes). **Correção:** as ADRs citam a data da mensagem e o "ontem" entre aspas.
11. **Compose de desenvolvimento lido como produção (ADR-010 e índice).** A IA escreveu que o `d93c79b` pôs o scheduler "em contêiner próprio, no lugar do crontab". O commit só acrescenta um serviço ao `docker-compose.yml` de desenvolvimento, e nenhuma fonte diz como o scheduler roda em produção, como o próprio HLD já admitia. **Correção:** a ADR descreve o commit como ele é e marca a produção como `Needs Input`.
12. **Verificação que parecia completa e não era.** O script dava "OK" para todos os caminhos, mas só testava os que começam com uma pasta conhecida. Passaram o arquivo do supervisor citado sem o diretório `scripts/supervisor/`, a pasta de anexos de runtime dentro de `storage/app` (nunca versionada) e nomes de arquivo sem `docs/`. **Correção:** caminhos completos, e este README diz o que o script cobre de fato.

Os demais pontos eram de coerência: relações inversas escritas nos metadados de três ADRs, o índice dizendo "exigida pela DPO" quando as ADRs falam em recomendação, o resumo de 2024–2025 sem as funcionalidades do período e detalhes do HLD que não batiam com o compose e as rotas.

Um último cuidado, que é armadilha das fontes e não erro da IA: o Slack de 2021 diz "minio no compose de dev", e o `72295a3` confirma. Mas o HEAD usa `adobe/s3mock` desde `23ac85a` (2025). O HLD e o C2 seguem o código, e a [ADR-011](docs/adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md) registra a diferença.

### Apontado pelo avaliador

13. **Experimento registrado como decisão (a antiga ADR-015).** A POC de busca com Laravel Scout e Meilisearch tinha virado uma ADR `Rejected`. A IA recomendou essa saída e eu aceitei, mesmo com o risco já escrito na pergunta. O teste foi aprovado como teste ("duas semanas e a gente decide"), ficou três semanas na `main`, foi revertido em `a9de541`, `307e564` e `c99efbb` e não chegou ao HEAD. É uma experiência, não uma decisão arquitetural: falha no E de estável, e nada dele ficou no sistema. O status `Rejected` não resolve isso, porque o que se rejeitou foi o resultado de um teste, e não uma decisão sobre o sistema. **Correção:** a ADR saiu, e a do WhatsApp passou de 016 para 015 (as referências deste README já usam o número novo). O caso entrou na lista de descartados do [índice](docs/adrs/README.md), com a justificativa pelos 3 Es, e o HLD aponta para essa lista.

## Como conferir

```bash
git merge-base --is-ancestor 683762f main && echo ok
```

```bash
git diff --stat 683762f main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'
```

```bash
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
```

O PlantUML 1.2026.x exige Java 11 ou superior.
