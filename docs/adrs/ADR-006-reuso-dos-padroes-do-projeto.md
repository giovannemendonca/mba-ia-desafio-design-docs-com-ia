# ADR-006: Reuso dos padrões existentes do projeto

- **Status:** Aceito
- **Data da decisão:** reunião técnica de webhooks (decidido em [09:30] Larissa)
- **Decisores:** Larissa, Bruno, Diego

## Contexto

A base de código segue um padrão claro: cada domínio é um módulo em `src/modules/<dominio>/` com `controller`, `service`, `repository`, `routes` e `schemas` ([09:27] Bruno). A feature de webhooks é nova, mas não deve introduzir convenções paralelas.

## Decisão

Seguir o que já existe, sem adicionar dependências novas para as preocupações transversais:

| Preocupação | Reuso | Arquivo |
|---|---|---|
| Estrutura de módulo | novo módulo `webhooks` (a criar em `modules/`) com os mesmos cinco tipos de arquivo | `src/modules/orders/` como modelo |
| Erros | classes derivadas de `AppError` com código `WEBHOOK_*` | `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts` |
| Tratamento de erro HTTP | o `errorMiddleware` já trata `AppError`, Zod e Prisma | `src/middlewares/error.middleware.ts` |
| Logs | Pino já usado no projeto inteiro | `src/shared/logger/index.ts` |
| Validação | schemas Zod aplicados pelo middleware `validate` | `src/middlewares/validate.middleware.ts` |
| Autorização | `authenticate` e `requireRole('ADMIN')` | `src/middlewares/auth.middleware.ts` |
| Identificadores | UUID, como as demais tabelas | `prisma/schema.prisma` |

## Alternativas Consideradas

1. **Módulo isolado com tratamento de erro e logger próprios.** Não escolhida: duplicaria o que o `errorMiddleware` e o Pino já fazem e quebraria a consistência do projeto ([09:29] Bruno).

## Consequências

**Positivas**
- Menor curva para quem já conhece a base; o `errorMiddleware` captura os novos erros sem alteração ([09:29] Bruno).
- Nenhuma dependência nova para logs, erros ou validação.

**Negativas / trade-offs**
- O módulo herda as limitações dos padrões atuais, por exemplo a ausência de métricas e de tracing distribuído no projeto.
- O `logger` precisa ser estendido para mascarar a secret dos webhooks (ver FDD), porque a lista `redactPaths` atual não a cobre.
