# Revisão de código do Carrinho

## Escopo

- **Intervalo:** `70f3185...HEAD` (de `70f3185`, commit do blueprint do Cart, até `9905b30`).
- **Commits revisados:** `2f57ae7` (ticket 01), `219f256` (02), `e6b8e03` (03), `fe96f0d` (04), `4daed62` (05), `b0ec203` (06), `4ab2672` (07), `70a6923` (08), `9cdf99c` (seeds), `e3f93c2` (09), mais os commits `chore`/`docs` intermediários (`260d1c2`, `764e912`, `ccfe05d`, `866eb5d`, `aeccafc`, `9905b30`).
- **Tamanho:** 102 arquivos, +9221/−176 linhas, em backend, frontend, shared, e2e e docs.

## Método

Usei o skill `code-review` (mattpocock-skills), com dois eixos independentes, cada um revisado por um sub-agente separado e com contexto limpo:

- **Standards:** o diff contra `CODING_STANDARDS.md`, as ADRs `docs/adr/0001`–`0010` e `GLOSSARY.md`, mais a base de *code smells* de Fowler. Os smells são sempre julgamento, e uma regra documentada no repositório prevalece sobre eles.
- **Spec:** o diff contra `docs/carrinho/frd-carrinho.md`, `docs/carrinho/blueprint-carrinho.md` e os tickets `docs/carrinho/issues/01`–`09`. Divergências aceitas e registradas em `## Comments` não contam como achado.

Conferi cada achado dos sub-agentes no código em `HEAD` antes de registrá-lo. Descartei os que não se confirmaram ou eram apenas especulação.

Não reporto aqui os avisos do `npm audit` sobre drizzle-orm e vitest: foram adiados de propósito. Nenhum código foi alterado nesta revisão.

## Achados

| ID | Severidade | Eixo | Arquivo:linha | Descrição | Correção sugerida |
| --- | --- | --- | --- | --- | --- |
| R1 | alto | Standards + Spec | `backend/src/carts/carts.service.ts:113-124`; `backend/src/carts/carts.repository.ts:185-201` | **Corrida ao remover.** `removeItem` escolhe entre `removeLastItem` e `removeItem` pelo `cart.items.length` lido antes do lock. A escrita condicional (`recordChange`) só confere `status = from`.<br><br>Cenário: Cart com 2 Cart Items, dois `DELETE` concorrentes de Products diferentes. Os dois leem 2 itens, os dois gravam `with_items` → `with_items` e passam pelo guard. O Cart termina `with_items`, sem itens e ainda com o Coupon.<br><br>Fere:<br>• `CODING_STANDARDS.md:12`: "A conditional write is guarded by every stored value the Service based its decision on".<br>• FRD: "Remover o último item leva o Cart a `empty` e também remove o Coupon aplicado".<br><br>Esse Cart ainda passa no `checkout`. No `confirm`, `orders.repository.ts:78` faria `insert(...).values([])`. Pela leitura do código isso deve virar erro 500; não executei esse caminho. | Decidir `empty` ou `with_items` dentro da transação, depois do lock. Por exemplo: remover o item, contar os itens que restam e só então definir o status e o `couponId`. Outra opção é guardar a escrita pela contagem de itens lida. Incluir um teste de integração com duas remoções concorrentes. |
| R2 | médio | Standards + Spec | `backend/src/carts/carts.service.ts:70-91`; `backend/src/carts/carts.repository.ts:136-149` | **Corrida ao adicionar.** O limite de 99 e o Stock são verificados contra a quantidade lida antes do lock. A soma acontece no SQL (`quantity + excluded.quantity`), e o guard só confere o status.<br><br>Dois `POST` concorrentes do mesmo Product podem:<br>• passar do Stock sem `INSUFFICIENT_STOCK`;<br>• passar de 99 e esbarrar no CHECK `cart_items_quantity_range`, o que vira 500 em vez de `422 QUANTITY_LIMIT_EXCEEDED`.<br><br>Fere `CODING_STANDARDS.md:12` e o FRD: "Se a soma com um item existente passar de 99, o Service rejeita com `QUANTITY_LIMIT_EXCEEDED`".<br><br>A confirmação ainda protege o Stock real (ADR 0009), por isso a severidade é menor que a de R1. | Validar a quantidade resultante dentro da transação, depois do lock, ou guardar o `upsert` pela quantidade lida (`WHERE quantity = :lida`). Tratar uma violação do CHECK como `QUANTITY_LIMIT_EXCEEDED`. |
| R3 | médio | Standards | `backend/src/carts/carts.repository.ts:26-31`; `backend/src/orders/orders.repository.ts:19-24`; `backend/src/orders/orders.repository.ts:30` | **Cópias locais de tipos do contrato.** `CartItemRecord` e `OrderItemRecord` repetem os campos de `CartItem`/`OrderItem` de `shared`, e `NewOrder.items` é um tipo inline com os mesmos campos.<br><br>Fere `CODING_STANDARDS.md:25`: "Types that mirror a contract shape (… Cart or Order items …) are aliases or `Pick`s of the `shared` types". | Trocar por `Omit<CartItem, "lineTotalCents">` ou `Pick<CartItem, "productId" \| "quantity" \| "unitPriceCents">`. |
| R4 | baixo | Standards | `frontend/src/domain/error-messages.ts:43`; `e2e/support/database.ts:70` | **Mesma regra de R3, em tipos menores:**<br>• `items: readonly { productId: string; name: string }[]` copia campos de `CartItem`;<br>• `type: "percentage" \| "fixed"` copia `CouponType`, que o seed já importa de `shared`. | Usar `Pick<CartItem, "productId" \| "name">` e `CouponType`. |
| R5 | baixo | Standards (smell: Duplicated Code) | `backend/src/carts/carts.service.ts:314`; `backend/src/orders/orders.service.ts:23` | O cálculo `lineTotalCents = quantity * unitPriceCents` aparece em dois Services. | Extrair uma função de cálculo de linha compartilhada (no Service ou em `shared`). |
| R6 | baixo | Standards (smell: Duplicated Code) | `backend/scripts/seed/seed-database.ts:122-130`; `backend/src/app.ts:55-63` | O seed monta o `CartsService` repetindo a composição de `buildApp`. Uma dependência nova exige editar os dois lugares. | Extrair uma fábrica única do `CartsService`, que receba `db` e `clock`, e usá-la nos dois pontos. |
| R7 | baixo | Standards (smell: Duplicated Code) | `e2e/support/database.ts:22, 33, 50, 77, 91` | Cada helper repete `new pg.Client` / `connect` / `try` / `finally` / `end`. | Criar um helper `withClient(fn)`. |
| R8 | baixo | Standards (smell: Mysterious Name) | `backend/scripts/seed/journeys.ts:10`; `backend/src/carts/cart-transitions.ts:5` | O seed exporta um `CartAction` (os passos de uma jornada) com o mesmo nome do `CartAction` da máquina de estados, que é outro tipo. | Renomear o do seed, por exemplo para `SeedCartStep`. |
| R9 | baixo | Standards (smell: Divergent Change) | `frontend/src/presentation/quantity-input.ts:21` | `apiErrorMessage` é um helper genérico de erro de API, mas fica no módulo do campo de quantidade. `cart-page.ts` e `product-card.ts` o importam de lá. | Mover para um módulo de apresentação de erros, ou para junto de `domain/error-messages.ts`. |
| R10 | baixo | Spec | `docs/carrinho/issues/09-lacunas-e2e.md:5, 27` | O ticket 09 diz "Os 12 testes de cart.spec.ts", mas antes de `e3f93c2` o arquivo tinha 13 testes (hoje são 17 = 13 + 4). O relatório E2E traz a contagem certa. Só o ticket está inconsistente. | Corrigir para 13 no ticket. |

### Achados × requisitos do FRD

| Achado | Requisitos tocados |
| --- | --- |
| R1 | RN-008, RN-020 |
| R2 | RN-005, RN-006, RN-020 |
| R3, R4 | RF-008 (forma do contrato) |
| R5 | RN-012 |
| R6, R7, R8, R9 | nenhum (smells sem efeito em requisito) |
| R10 | RF-019 (documentação dos testes) |

## Matriz de requisitos implementados e testados

Cada requisito e regra do [FRD do Carrinho](frd-carrinho.md), com onde está implementado e quais testes o verificam. Estado no `main` depois das correções desta revisão e do [relatório de segurança](security-report-carrinho.md) (tickets 10–15). As células citam o arquivo e a linha onde o teste começa:

- **I-C** e **I-O**: integração, `backend/test/integration/carts.test.ts` e `orders.test.ts`; **I-D**: `domain-errors.test.ts`.
- **E**: E2E, `e2e/tests/cart.spec.ts`.
- **U**: unidade, `frontend/test/unit/`.

| Id | Implementado em | Testado em | Situação |
| --- | --- | --- | --- |
| RF-001 | `frontend/src/api/browser-storage.ts`, `api/carts.ts` | E 513 (navegador limpo é Shopper novo), E 461 (o mesmo Shopper entre Carts) | implementado e testado |
| RF-002 | `carts.controller.ts` (`POST /api/carts`), `carts.service.ts` `createCart`; `api/carts.ts` cria na primeira adição | I-C 37, 56; E 60 | implementado e testado |
| RF-003 | `carts.service.ts` `getCart`; `presentation/cart-page.ts` | I-C 75, 92, 104; E 60 (recarregar mantém o Cart) | implementado e testado |
| RF-004 | `frontend/src/api/carts.ts` (descarta em `order_created`, `abandoned` e `CART_NOT_FOUND`) | E 311 (Cart novo depois do Order), E 403, E 434 | **parcial nos testes:** o descarte por `CART_NOT_FOUND` não tem teste em nenhuma seam |
| RF-005 | `carts.service.ts` `addItem` | I-C 113, 164, 303, 317; E 60 | implementado e testado |
| RF-006 | `carts.service.ts` `updateItemQuantity` | I-C 333, 361, 424, 436; E 140 | implementado e testado |
| RF-007 | `carts.service.ts` `removeItem` | I-C 447, 476, 495, 507; E 176 | implementado e testado |
| RF-008 | `carts.service.ts` `toCart`; `shared` (contrato do Cart) | I-C 37, 139 (ordem de entrada), 716; E 140 | implementado e testado |
| RF-009 | `frontend/src/domain/quantity.ts` | U `quantity.test.ts`; E 117 | implementado e testado |
| RF-010 | `carts.service.ts` `applyCoupon` | I-C 518–664; I-O 291; E 205, 236, 461 | implementado e testado |
| RF-011 | `carts.service.ts` `removeCoupon` | I-C 675, 693, 707; E 205 | implementado e testado |
| RF-012 | `cart-transitions.ts`, `carts.service.ts` `checkout` | I-C 716, 741, 752, 767; E 260 | implementado e testado |
| RF-013 | `cart-transitions.ts`, `carts.service.ts` `edit` | I-C 776, 804, 819, 830; E 260 | implementado e testado |
| RF-014 | `carts.service.ts` `confirm` | I-O 37, 78, 102, 130, 139; E 311 | implementado e testado |
| RF-015 | `orders.service.ts`, `orders.controller.ts`; `presentation/order-page.ts` | I-O 78, 270, 282; E 311 | implementado e testado |
| RF-016 | `carts.service.ts` `abandon` | I-C 1005, 1020, 1046; E 403 | implementado e testado |
| RF-017 | `presentation/cart-page.ts` | E 434 | implementado e testado |
| RF-018 | `backend/src/domain-error.ts`, `http/`; `domain/error-messages.ts` | I-D 36, 51, 60, 69; U `error-messages.test.ts`, `cart-error-message.test.ts`; E 129, 160, 236, 380 | implementado e testado |
| RF-019 | `Makefile` (`make test`) | 188 testes nos três níveis ([relatório de testes](testes-carrinho.md)) | implementado |
| RN-001 | `backend/src/carts/cart-transitions.ts` | I-C 752, 804, 819, 838, 935, 1055; I-O 102, 375; U `cart-status.test.ts` | implementado e testado |
| RN-002 | `cart-transitions.ts` | I-C 558, 741 | implementado e testado |
| RN-003 | `cart-transitions.ts`; `domain/cart-status.ts` | I-C 847, 868, 913; U `cart-status.test.ts`; E 260 | implementado e testado |
| RN-004 | `cart_items_cart_product_unique`; `carts.repository.ts` (upsert) | I-C 164; E 60 | implementado e testado |
| RN-005 | schema da rota (`shared`); `carts.service.ts` `addItem`; check `cart_items_quantity_range` | I-C 236, 254, 361, 1302 (corrida); U `quantity.test.ts` | implementado e testado |
| RN-006 | `carts.service.ts` `assertInStock` | I-C 269, 287, 404, 1286 (corrida); E 129, 160 | implementado e testado |
| RN-007 | `carts.repository.ts` (preço só na inserção) | I-C 164, 179; E 526 | implementado e testado |
| RN-008 | `carts.service.ts` `removeItem` | I-C 476, 983, 1270 (corrida); E 176 | implementado e testado |
| RN-009 | `carts.service.ts` `assertNotExpired`, busca em maiúsculas | I-C 537, 570, 637; I-O 194; E 236 | implementado e testado |
| RN-010 | `carts.repository.ts` `setCoupon` | I-C 622 | implementado e testado |
| RN-011 | `carts.service.ts` (`hasUsedCoupon`, `existsForShopperAndCoupon`); índice `orders_shopper_coupon_unique` | I-O 291, 313, 332 (corrida), 350; E 461 | implementado e testado |
| RN-012 | `backend/src/money.ts` `lineTotalCents`; `carts.service.ts` `toCart` | I-C 113, 139, 957; I-O 37 | implementado e testado |
| RN-013 | `carts.service.ts` `discountOf` | I-C 518 (9999 com 10% → 999), 613 (100%) | implementado e testado |
| RN-014 | `carts.service.ts` `discountOf` | I-C 584, 598 (fixo acima do Subtotal → Total 0) | implementado e testado |
| RN-015 | `carts.service.ts` `confirm` em `inTransaction` (ADR 0010) | I-O 146, 181, 194, 313 | implementado e testado |
| RN-016 | `products.repository.ts` `decrementStock` (ADR 0009) | I-O 146 (todos os Products em falta), 243 (corrida pela última unidade); E 380 | implementado e testado |
| RN-017 | `orders.repository.ts` `create` | I-O 37, 220 (cópia do Coupon) | implementado e testado |
| RN-018 | `carts.service.ts` `findCartAbandoningIfIdle`; `backend/src/clock.ts` | I-C 1071, 1086, 1096, 1106, 1118, 1134, 1170–1255; E 434 | implementado e testado |
| RN-019 | `cart-transitions.ts` (sem `abandon` em `empty`); [ADR 0011](../adr/0011-empty-cart-is-never-abandoned.md) | I-C 1029, 1148 | implementado e testado |
| RN-020 | `carts.service.ts` `underLock` e `confirm`; `carts.repository.ts` `findByIdForUpdate` | I-C 891, 1270, 1286, 1302; I-O 243, 332 | implementado e testado; o teste de 1270 já passava antes da correção (ver R1 em "Correções aplicadas") |
| RN-021 | `shared` (schema de UUID 8-4-4-4-12) | I-C 56, 104, 214, 225, 393 e o bloco `ids in the urn:uuid: form`; I-O 139, 282 | implementado e testado |

**Lacuna encontrada pela matriz:** RF-004 descarta o Cart id quando a API responde `CART_NOT_FOUND`, mas nenhum teste cobre esse caminho; os E2E cobrem só `order_created` e `abandoned`. Um teste E2E que apaga o Cart no banco e então adiciona um Product fecharia a lacuna.

## O que está bom

- **Camadas:** respeitam `CODING_STANDARDS.md`.
  - Os Controllers só tratam HTTP.
  - Os Repositories convertem violação de unicidade ou escrita sem linha em `null`/`false`.
  - Os Services decidem o erro de domínio, e o envelope de erro mapeia 404/409/422 sem vazar stack trace.
- **Máquina de estados:** `cart-transitions.ts` reproduz a tabela de transições do FRD.
- **Dinheiro** (ADR 0005): tudo em centavos inteiros, inclusive Subtotal, Discount e Total.
- **Coupon:**
  - A expiração usa `now >= expiresAt`, com o relógio injetado.
  - O Coupon é revalidado dentro da transação do `confirm`.
  - O índice único parcial garante o uso único por Shopper, mesmo com confirmações concorrentes, com rollback completo.
- **Confirmação:**
  - Move o Cart primeiro, o que trava a linha.
  - Baixa o Stock com update condicional em ordem de id (ADR 0009) e reporta todos os Products em falta.
  - Grava uma cópia do Coupon no Order (ADR 0010, `inTransaction`).
- **Abandono:** a regra de 24h ociosas (`>=`) é aplicada antes de qualquer operação, e um `GET` não reinicia a contagem.
- **Frontend** (ADR 0003):
  - `fetch` só existe em `api/http.ts`, e o domínio é puro e tem testes unitários.
  - O id do Cart é descartado em `order_created`, `abandoned` e `CART_NOT_FOUND`.
- **Testes:** a cobertura de integração e E2E é ampla e segue os cenários do FRD, com valores esperados vindos de literais conhecidos.

## Correções aplicadas

Os achados viraram três tickets, um commit cada. `make check` e `make test` (31 testes unitários, 130 de integração, 20 E2E) ficaram verdes depois das correções.

| Achado | Decisão | Onde |
| --- | --- | --- |
| R1, R2 | **Corrigidos.** Adicionar, alterar e remover um Cart Item agora releem o Cart com a linha travada (`findByIdForUpdate`, `SELECT … FOR UPDATE OF carts`) dentro de `InTransaction` (ADR 0010) e só então decidem último item, limite de 99 e Stock. Três testes de integração novos cobrem as corridas. Os dois de adição falhavam antes da correção; o das duas remoções passou mesmo antes, em 10 execuções, porque as leituras não chegaram a se intercalar nesta máquina, e fica como teste de regressão. | [Ticket 10](issues/10-decidir-sob-o-lock-do-cart.md), `e6ca2d4` |
| R3, R4 | **Corrigidos.** `CartItemRecord`, `OrderItemRecord`, `NewOrder.items` e o tipo de itens de `cartErrorMessage` viraram `Pick`s de `CartItem`/`OrderItem`; o `CouponRow` do E2E usa `CouponType`. | [Ticket 11](issues/11-tipos-de-item-do-shared.md), `2497ff6` |
| R5 | **Corrigido.** `lineTotalCents` em `backend/src/money.ts`, usado pelos dois Services. | [Ticket 12](issues/12-line-total-unico.md), `ac028a1` |
| R10 | **Corrigido** no texto do ticket 09 (13 testes existentes), no mesmo commit deste relatório. | [Ticket 09](issues/09-lacunas-e2e.md) |
| R6 | **Aceito.** O seed é um script de demonstração com um só ponto de montagem; uma fábrica compartilhada só valeria a pena com um terceiro consumidor. | — |
| R7 | **Aceito.** Código de suporte de teste, curto e estável; o boilerplate repetido não esconde regra nenhuma. | — |
| R8 | **Aceito.** Os dois `CartAction` vivem em módulos que não se importam um ao outro (seed e backend); o risco de confusão é baixo. | — |
| R9 | **Aceito.** Só três módulos de apresentação usam o helper; mover agora é custo sem ganho para o escopo do curso. | — |
