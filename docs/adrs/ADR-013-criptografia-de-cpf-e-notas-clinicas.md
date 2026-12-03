# ADR-013: Criptografia por campo do CPF e das notas clínicas, com hash HMAC para a busca

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisores:** Rafael Lima, por recomendação de Paula Mendes (DPO, consultoria externa), com Helena Duarte em cópia
- **Relações:** nenhuma declarada aqui; a [ADR-014](ADR-014-schema-unico-com-tenant-id.md) depends on esta

## Contexto e problema

Depois do incidente de 12/04/2022, a equipe avaliava deixar de separar cada clínica num schema próprio ([ADR-003](ADR-003-um-schema-por-clinica.md)) e passar a guardar os dados de todas juntos. Antes, consultou a DPO.

Em 2022-05-03, a Paula respondeu por escrito, para o Rafael e a Helena, que do ponto de vista da LGPD a unificação "não é proibido, mas muda o nível de proteção que hoje vem 'de graça' pela separação" (`contexto/emails/2022-05-03-dpo-criptografia.md`).

## Fatores de decisão

- **Sem a separação física, quem tem acesso ao banco, ou uma consulta mal escrita, enxergaria dados sensíveis em texto claro.**
- **A recepção busca paciente por CPF o tempo todo**, então a busca precisa continuar funcionando.
- **A chave do hash deve ficar separada do banco**, como a chave de criptografia.

## Opções consideradas

1. **Confiar na criptografia em repouso do banco gerenciado**, que já estava ativa. A DPO disse que ela não basta: protege contra levarem o disco ou um backup, mas não contra o acesso pela aplicação ou por consultas.
2. **Criptografia em nível de campo, feita pela aplicação, para as notas clínicas e o CPF**, com uma "impressão digital" do CPF (hash com chave) para a busca. Recomendação da DPO.
3. **Unificar primeiro e "criptografar depois".** Não recomendada pela DPO.

## Decisão

Opção 2, aceita pelo Rafael em 2022-05-04, na resposta ao e-mail: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu". No mesmo dia, ele encaminhou ao time o resumo: "só depois disso a gente mexe na estrutura do banco".

Implementação:

- `1be1d22` (2022-05-10): cast `encrypted` em `Paciente::cpf` e `Agendamento::notas_clinicas`, com o CPF passando para `text`.
- `98ff77d` (2022-05-12): `app/Criptografia/HashCpf.php`, um HMAC-SHA256 com `CPF_HASH_KEY`, mais a coluna `cpf_hash` e a busca por ela.
- `1896d92` (2022-05-17): comando `pacientes:criptografar` para os dados existentes.
- `0b019de`: testes.

A ata de 2022-05-20 registra os casts e o `cpf_hash` em produção desde 17/05.

## Consequências

### Positivas

- Quem olha a tabela vê o CPF e as notas embaralhados, e só a aplicação, com a chave, consegue ler.
- A busca por CPF continua funcionando pelo hash (`PacienteController` e `Paciente::booted` recalculando `cpf_hash`).
- Era a condição posta na ata para a unificação do banco ([ADR-014](ADR-014-schema-unico-com-tenant-id.md)). A ata registra os casts e o `cpf_hash` em produção desde 17/05.

### Negativas

- **O CPF só pode ser buscado por igualdade do hash**, porque o CPF criptografado não pode ser pesquisado diretamente (e-mail da DPO).
- **Os dados passam a depender de duas chaves fora do banco**: `APP_KEY` para o `encrypted` e `CPF_HASH_KEY` para o hash. O `.env.example` traz uma chave fixa de desenvolvimento, que o seed usa.
- **Os dados antigos exigiram uma conversão** em todos os schemas. A ata de 2022-05-20 deixou como pendente "confirmar que o comando de conversão rodou em todos os schemas sem pendência", com a Juliana como responsável e prazo em 2022-05-27.

## Needs Input

- A conversão dos dados existentes foi confirmada em todos os schemas? As fontes não registram o fechamento dessa ação da ata. A mensagem de 2022-06-27 fala de "contagens batendo" na unificação, não da criptografia.

## Evidências

- Commits: `1be1d22`, `98ff77d`, `1896d92`, `0b019de`.
- Arquivos: `app/Criptografia/HashCpf.php`, `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`.
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md` (e-mail da DPO de 2022-05-03 e resposta do Rafael de 2022-05-04), `contexto/atas/2022-05-20-reuniao-tenancy.md` (Condição para a migração).
