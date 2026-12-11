# Design Docs: Sistema de Webhooks de Notificação de Pedidos

Entrega do desafio **"Da Reunião ao Documento: Design Docs Gerados por IA"** (MBA em Engenharia de Software com IA, Full Cycle). O enunciado original está no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia).

## Sobre o desafio

A partir da transcrição de uma reunião técnica de 55 minutos (`TRANSCRICAO.md`) e do código de um Order Management System (Node.js, TypeScript, Express e Prisma sobre MySQL), o objetivo é documentar uma feature que ainda não existe: webhooks que avisam clientes B2B quando o status de um pedido muda. A entrega é só documental: o código da aplicação (`src/`, `prisma/`, `tests/`) não foi alterado.

O pacote tem PRD, RFC, FDD, 8 ADRs e um tracker que liga cada item à sua origem. A parte mais difícil não é escrever, e sim separar o que foi decidido do que foi descartado, adiado ou apenas mencionado, e não inventar nada sem origem. Por isso o tracker foi tratado como um teste, e não como um anexo.

## Ferramentas de IA utilizadas

| Ferramenta | Papel |
|---|---|
| **Claude Code** (modelo Claude) | Ler a transcrição e o código do repositório, propor a estrutura dos documentos, redigir PRD, RFC, FDD e ADRs, gerar o tracker e escrever o script de validação. |
| **Script de validação em Python** (escrito com o Claude Code, não faz parte da entrega) | Conferir mecanicamente citações, caminhos, cobertura do tracker e estrutura dos ADRs, em vez de confiar na leitura da IA. |

Tudo foi produzido em uma única sessão do Claude Code, com o repositório clonado localmente.

## Workflow adotado

A ordem seguiu a sugerida pelo enunciado, porque cada documento depende dos anteriores:

1. **Contextualização.** Leitura integral da transcrição e dos arquivos de código que a feature toca: `order.service.ts`, `order.status.ts`, `src/shared/errors/*`, os middlewares, `routes/index.ts`, `app.ts`, `server.ts`, `config/*`, `logger` e `prisma/schema.prisma`.
2. **Triagem da transcrição.** Antes de escrever, classificar tudo que foi dito em: decidido, requisito, restrição, descartado, adiado e detalhe secundário (ver prompt 1).
3. **ADRs.** 8 decisões, cada uma com contexto, decisão, alternativas e consequências, citando o falante e o horário.
4. **RFC.** Consolida a proposta sobre as decisões, com alternativas descartadas e questões em aberto.
5. **FDD.** O "como construir": modelo de dados, fluxos, 7 endpoints com exemplos, matriz de erros `WEBHOOK_*`, resiliência, observabilidade e a integração com 15 pontos do código real.
6. **PRD.** Por último entre os grandes documentos, já como consolidação.
7. **Tracker.** Gerado por um script a partir de uma lista de itens, com os IDs idênticos aos usados nos documentos.
8. **Validação e ajustes.** O script de validação roda sobre todos os documentos (ver "Iterações e ajustes").

Uma convenção que mantive em todos os documentos: quando a reunião **não fechou** um detalhe de que o FDD precisa, o item é marcado como **(proposta)**, para não ser confundido com decisão do time.

## Prompts customizados

Os dois prompts abaixo resumem as instruções de trabalho usadas na sessão (reescritos de forma limpa).

**Prompt 1: triagem da transcrição, com foco no que NÃO entra**

```text
Leia TRANSCRICAO.md inteira e classifique cada ponto discutido em uma tabela com as colunas:
categoria | resumo | timestamp e falante no formato [hh:mm] Nome.

Categorias permitidas: DECISÃO FECHADA, REQUISITO FUNCIONAL, REQUISITO NÃO FUNCIONAL,
RESTRIÇÃO, GANCHO COM O CÓDIGO, DESCARTADO, ADIADO/EM ABERTO, DETALHE SECUNDÁRIO.

Regras:
- Só use o que está escrito. Se um detalhe não foi dito, não complete.
- Quando alguém corrigir outra pessoa (ex.: de onde vem o customer_id), registre a versão final.
- Para cada DESCARTADO e ADIADO, cite quem decidiu e por quê.
- Liste separadamente tudo que o enunciado pede e a reunião NÃO cobriu
  (ex.: métricas e tracing), para eu marcar como proposta.
- Considere a resposta inválida se algum timestamp não existir no arquivo.
```

**Prompt 2: auditoria do tracker contra alucinação**

```text
Escreva um script que valide o pacote docs/ contra TRANSCRICAO.md e o repositório:
1. Toda citação "[hh:mm] Nome" em qualquer documento deve existir como linha da transcrição
   com aquele horário e aquele falante.
2. Todo ID (PRD-FR-01, FDD-API-03, RFC-ALT-02 etc.) presente nos documentos deve ter linha no TRACKER.md,
   e toda linha do tracker deve apontar para um item que existe.
3. Fonte=TRANSCRICAO exige localização no formato [hh:mm] Nome válido;
   Fonte=CODIGO exige um caminho de arquivo que exista.
4. Todo caminho de código citado nos documentos deve existir no repositório.
5. Os ADRs devem ter Status, Contexto, Decisão, Alternativas Consideradas e Consequências.
Imprima cobertura (%), proporção TRANSCRICAO/CODIGO e cada violação.
```

## Iterações e ajustes

Foram dois ciclos de validação automatizada depois da primeira geração completa, mais ajustes de leitura crítica. Os principais:

1. **Arquivos citados que não existem (achado pelo script).** A primeira versão citava `src/worker.ts` e `src/modules/webhooks/...` como caminhos completos. O critério de aceite proíbe mencionar arquivo inexistente, e esses arquivos são exatamente o que a feature vai criar. Reescrevi as menções como "novo `worker.ts` (a criar, ao lado de `src/server.ts`)" e mantive caminhos completos só para o que já existe. O script passou a dar zero violações.
2. **Exemplo inconsistente no FDD (achado na releitura).** No exemplo da requisição enviada ao cliente, `X-Timestamp` estava em ISO 8601 e o `t=` do `X-Signature` em um epoch qualquer que não correspondia àquele instante. Calculei o epoch correto (`1796991002`) e alinhei os dois.
3. **Ambiguidade da transcrição: "5 tentativas".** A reunião fala em 5 tentativas, mas cita cinco intervalos (1 min, 5 min, 30 min, 2 h, 12 h) que somam cerca de 14h36. Em vez de escolher em silêncio, o FDD adota "envio inicial mais 5 reenvios" marcado como **proposta**, e o RFC registra isso para confirmação na revisão.
4. **Observabilidade sem origem na reunião.** O enunciado exige métricas, logs e tracing, mas a reunião só fala de logs (Pino) e do registro de quem fez o replay. Marquei métricas e tracing como proposta, limitadas ao que o projeto já tem, e no tracker apontei `package.json` e o `request-logger.middleware.ts`, que sustentam a proposta, em vez de inventar uma citação.
5. **Correção feita na própria reunião.** Marcos disse que o `customer_id` viria do JWT; Bruno e Larissa corrigiram em seguida (o JWT é de um operador, o `customer_id` vem no body ou na query). Usei a versão corrigida nos contratos do FDD.

## Como navegar a entrega

Ordem sugerida de leitura:

| # | Arquivo | Para quê |
|---|---|---|
| 1 | [`docs/PRD.md`](docs/PRD.md) | Por quê e o quê: problema, escopo, requisitos e métricas |
| 2 | [`docs/RFC.md`](docs/RFC.md) | Proposta técnica, alternativas descartadas e questões em aberto |
| 3 | [`docs/adrs/`](docs/adrs/) | As 8 decisões, uma por arquivo (`ADR-001` a `ADR-008`) |
| 4 | [`docs/FDD.md`](docs/FDD.md) | Como construir: dados, fluxos, contratos, erros, integração com o código |
| 5 | [`docs/TRACKER.md`](docs/TRACKER.md) | De onde veio cada item (160 linhas) |

Números do pacote, conferidos pelo script de validação: 155 itens identificáveis nos documentos, todos com linha no tracker; 86% das linhas do tracker têm fonte `TRANSCRICAO` e 22 apontam para arquivos reais do código; 16 requisitos funcionais no PRD; 7 endpoints com exemplo de request e response no FDD; 10 códigos `WEBHOOK_*`.

`TRANSCRICAO.md`, `src/`, `prisma/` e `tests/` permanecem como no repositório base. O `docs/adrs/README.md` do boilerplate foi removido para que a pasta contenha apenas os ADRs.
