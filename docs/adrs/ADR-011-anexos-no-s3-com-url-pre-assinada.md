# ADR-011: Anexos no S3 com download por URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, Thiago Fonseca, Juliana Prado
- **Relações:** depends on [ADR-010](ADR-010-migracao-da-infraestrutura-para-a-aws.md)

## Contexto e problema

Em 2021-08-10, o Thiago avisou que tinha subido "ontem no fim do dia" a segunda instância da aplicação atrás do balanceador. Na mesma manhã, a Clínica Movimento relatou que "o anexo sumiu": o exame enviado pela recepção dava 404 ao abrir.

A causa: os anexos iam para a pasta `anexos` dentro de `storage/app`, no disco local de cada servidor. O upload caía numa instância e o download na outra. A segunda instância foi retirada até a correção (Slack #arquitetura, 2021-08-10). Desde 2019, os anexos ficavam em disco local, com download passando pelo Laravel (`docs/ARQUITETURA.md`, seção Anexos; `33e9bfb`).

## Fatores de decisão

- Rodar mais de uma instância da aplicação.
- O arquivo nunca pode ficar público.

## Opções consideradas

1. **Bucket S3, com download por URL pré-assinada (`temporaryUrl`) que expira em poucos minutos.**
2. **Needs Input:** as fontes não registram outra alternativa avaliada, como disco compartilhado entre instâncias ou afinidade de sessão no balanceador. O Rafael anunciou a decisão direto.

## Decisão

"anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público" (Rafael, 2021-08-10). O Thiago criou o bucket com bloqueio de acesso público e criptografia, e uma role só com put/get para a aplicação.

Implementação:

- `72295a3`: disco `s3` e um serviço S3 local no compose.
- `1eec607`: `app/Anexos/ArmazenamentoAnexos.php` com URL temporária.
- `220dd2e`: comando `anexos:migrar-para-s3`.
- `6ac7756`: content-type.
- `e1f518b`: testes com storage fake.

Cerca de 41 mil arquivos foram copiados até 2021-08-18, e os locais foram apagados em 2021-08-19, depois da conferência de contagem.

## Consequências

### Positivas

- As duas instâncias voltaram ao balanceador em 2021-08-18, e upload e download funcionaram alternando instância (Slack #arquitetura).
- O download no HEAD redireciona para uma URL que vale 10 minutos (`ArmazenamentoAnexos::VALIDADE_MINUTOS`), e o objeto fica em `tenants/{tenant}/agendamentos/{id}/{uuid}.{ext}`.

### Negativas

- **Migração operacional dos arquivos existentes**, com um comando próprio, depois removido em `d7a7363`.
- **Desenvolvimento local precisa de um serviço compatível com S3** e de um endpoint público para assinar URLs que o navegador alcance (`AWS_PUBLIC_ENDPOINT`, chave `endpoint_publico` em `config/filesystems.php`).

## Observação sobre as fontes

O Slack de 2021-08-10 diz "minio no compose de dev", e o commit `72295a3` de fato adicionou `minio/minio`. No HEAD, o serviço local é `adobe/s3mock` (`23ac85a`, 2025-07-08). Para retratar o sistema atual, vale o código.

## Evidências

- Commits: `72295a3`, `1eec607`, `220dd2e`, `6ac7756`, `d7a7363`, `23ac85a`.
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `app/Console/Commands/MigrarAnexosParaS3.php` (removido).
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19), `docs/ARQUITETURA.md` (Anexos).
