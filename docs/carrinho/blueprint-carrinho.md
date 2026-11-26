# Blueprint do Carrinho

Quebra do [FRD do Carrinho](frd-carrinho.md) em tickets verticais (tracer bullets). Cada ticket atravessa as camadas que lhe cabem (banco, contrato, API, frontend e testes nas seams do FRD), termina testado e funcionando, e atualiza o README com o que acrescenta.

## Tickets

| # | Ticket | Bloqueado por | Entrega |
| --- | --- | --- | --- |
| 01 | [Prefactor: erros de domínio e relógio injetado](issues/01-erros-de-dominio-e-relogio.md) | — | Erro de domínio mapeado para o envelope; relógio como dependência da montagem do app |
| 02 | [Adicionar ao Cart e ver o Cart](issues/02-adicionar-e-ver-cart.md) | 01 | Tabelas de Cart, criar e ler Cart, adicionar item, Shopper id, `#/carrinho` |
| 03 | [Alterar e remover Cart Items](issues/03-alterar-e-remover-itens.md) | 02 | Alterar quantidade, remover item, último item → Vazio |
| 04 | [Aplicar Coupon](issues/04-aplicar-coupon.md) | 03 | Tabela de Coupons, aplicar/trocar/remover, aritmética do Discount |
| 05 | [Checkout e voltar a editar](issues/05-checkout-e-voltar-a-editar.md) | 04 | Tabela de transições, itens travados no checkout, visão de checkout |
| 06 | [Confirmar o Order](issues/06-confirmar-order.md) | 05 | Transação de confirmação (ADR 0009), Order, página de confirmação |
| 07 | [Coupon de uso único por Shopper](issues/07-coupon-uso-unico-por-shopper.md) | 06 | `COUPON_ALREADY_USED` ao aplicar e ao confirmar, índice único parcial |
| 08 | [Abandono do Cart](issues/08-abandono.md) | 05 | Abandono explícito e por 24 h sob demanda, "Seu carrinho expirou" |
| 09 | [Lacunas do E2E do Carrinho e relatório E2E](issues/09-lacunas-e2e.md) | — | Quatro testes E2E novos (Cart expirado, uso único do Coupon, navegador limpo, preço fixo) e `e2e-report-carrinho.md` |
| 10 | [Alterações de itens decididas sob o lock do Cart](issues/10-decidir-sob-o-lock-do-cart.md) | — | Achados R1 e R2 da revisão: corridas entre alterações de itens |
| 11 | [Tipos de item derivados do `shared`](issues/11-tipos-de-item-do-shared.md) | — | Achados R3 e R4 da revisão: `Pick`s do `shared` |
| 12 | [Um único cálculo do total da linha](issues/12-line-total-unico.md) | — | Achado R5 da revisão |
| 13 | [Banco e API publicados só no localhost](issues/13-portas-so-no-localhost.md) | — | Achados S6 e S7 do relatório de segurança |
| 14 | [UUID estrito no contrato](issues/14-uuid-estrito-no-contrato.md) | — | Achado S4 do relatório de segurança |
| 15 | [Cabeçalhos de segurança no nginx](issues/15-cabecalhos-de-seguranca-no-nginx.md) | — | Achado S8 do relatório de segurança |

## Grafo de dependências

```mermaid
graph LR
    T01[01 Erros e relógio] --> T02[02 Adicionar e ver]
    T02 --> T03[03 Alterar e remover]
    T03 --> T04[04 Coupon]
    T04 --> T05[05 Checkout]
    T05 --> T06[06 Confirmar Order]
    T06 --> T07[07 Uso único]
    T05 --> T08[08 Abandono]
    T07 -.-> T09[09 Lacunas E2E]
    T09 -.-> T10[10 Lock do Cart]
    T09 -.-> T11[11 Tipos do shared]
    T09 -.-> T12[12 Total da linha]
    T09 -.-> T13[13 Portas no localhost]
    T09 -.-> T14[14 UUID estrito]
    T09 -.-> T15[15 Cabeçalhos no nginx]
    T08 -.-> T09
```

## Ordem de execução

Trabalha-se a **fronteira**: qualquer ticket cujos bloqueadores estejam concluídos.

1. 01
2. 02
3. 03
4. 04
5. 05
6. 06 e 08 (independentes entre si; qualquer ordem)
7. 07 (depois de 06)
8. 09 (acrescentado depois de 01–08 concluídos; por isso não tem bloqueador aberto)
9. 10, 11 e 12 (acrescentados a partir da [revisão do carrinho](review-carrinho.md); independentes entre si)
10. 13, 14 e 15 (acrescentados a partir do [relatório de segurança](security-report-carrinho.md); independentes entre si)

Cada ticket é implementado numa sessão limpa (`/clear` entre tickets), por TDD nas seams acordadas no FRD, terminando com um commit no `main` que fecha o ticket. Os tickets 01–15 foram feitos assim, direto no `main`; a partir da avaliação do curso, as mudanças seguintes são feitas numa worktree com branch `feat/*` e integradas por `git merge --no-ff` (ver `AGENTS.md`).

## Matriz de requisitos × tickets

Os ids vêm do [FRD do Carrinho](frd-carrinho.md) (seções "Requisitos Funcionais" e "Regras de Negócio"). Um ticket aparece numa linha quando entrega ou altera o requisito; a [revisão do carrinho](review-carrinho.md) traz a matriz de implementado × testado.

| Requisito | Tickets |
| --- | --- |
| RF-001 Shopper reconhecido pelo navegador | 02, 07, 09 |
| RF-002 Criar o Cart na primeira adição | 02 |
| RF-003 Consultar o Cart | 02 |
| RF-004 Descartar Cart id final ou inexistente | 06, 08 |
| RF-005 Adicionar Product | 02 |
| RF-006 Alterar quantidade | 03 |
| RF-007 Remover Cart Item | 03 |
| RF-008 Cart completo em toda resposta | 02, 03, 04, 11, 12 |
| RF-009 Validar quantidade na interface | 02, 03 |
| RF-010 Aplicar Coupon | 04, 07 |
| RF-011 Remover Coupon | 04 |
| RF-012 Iniciar checkout | 05 |
| RF-013 Voltar a editar | 05 |
| RF-014 Confirmar o Order | 06 |
| RF-015 Ler o Order e página de confirmação | 06 |
| RF-016 Abandonar explicitamente | 08 |
| RF-017 Aviso de Cart expirado | 08, 09 |
| RF-018 Envelope de erro e mensagens em português | 01, 02, 03, 04, 05, 06, 07, 08 |
| RF-019 Fluxo coberto por `make test` | 01–10, 14, 15 |
| RN-001 Tabela de transições | 02, 03, 05, 06, 08 |
| RN-002 `CART_EMPTY` em Coupon e checkout | 04, 05 |
| RN-003 Itens travados no checkout, Coupon editável | 05 |
| RN-004 Um Cart Item por Product | 02 |
| RN-005 Quantidade de 1 a 99 | 02, 03, 10 |
| RN-006 Quantidade até o Stock, sem reserva | 02, 03, 10 |
| RN-007 Preço unitário congelado | 02, 09 |
| RN-008 Último item → Vazio sem Coupon | 03, 04, 10 |
| RN-009 Código sem maiúsculas e expiração | 04, 06 |
| RN-010 Um Coupon por Cart | 04 |
| RN-011 Uso único por Shopper | 07, 09 |
| RN-012 Subtotal e total da linha | 02, 12 |
| RN-013 Discount percentual | 04 |
| RN-014 Discount fixo e Total ≥ 0 | 04 |
| RN-015 Confirmação tudo ou nada | 06, 07 |
| RN-016 Baixa de Stock condicional em ordem de id | 06 |
| RN-017 Order nasce Criado com cópias | 06 |
| RN-018 Abandono por 24 h sob demanda | 01, 08, 09 |
| RN-019 Cart Vazio nunca Abandonado | 08 |
| RN-020 Decisões sob o lock do Cart | 06, 10 |
| RN-021 UUID estrito | 02, 14 |

Tickets sem requisito do FRD: 13 (portas só no localhost) e 15 (cabeçalhos do nginx) vêm do [relatório de segurança](security-report-carrinho.md) e endurecem a infraestrutura. 11 e 12 não mudam comportamento (padrões de código) e aparecem só em RF-008 e RN-012 porque mexem no código que os implementa.

## Modelo de dados

Tabelas criadas pela feature (`backend/src/db/schema.ts`), com o requisito que origina cada campo. Todo id é UUID gerado pelo banco ([ADR 0006](../adr/0006-uuid-identifiers.md)); todo dinheiro é inteiro em centavos ([ADR 0005](../adr/0005-money-as-integer-cents.md)).

### `carts` (ticket 02; `coupon_id` no 04)

| Campo | Tipo | Restrições | Origem |
| --- | --- | --- | --- |
| `id` | uuid | PK | RF-002, RF-003 |
| `shopper_id` | uuid | not null | RF-001, RN-011 |
| `status` | text | not null, default `empty`, check `carts_status_known` (cinco valores) | RN-001 |
| `last_changed_at` | timestamptz | not null | RN-018 |
| `coupon_id` | uuid | FK `coupons.id`, nulo sem Coupon | RF-010, RF-011, RN-008, RN-010 |

### `cart_items` (ticket 02)

| Campo | Tipo | Restrições | Origem |
| --- | --- | --- | --- |
| `id` | uuid | PK | RF-005 |
| `cart_id` | uuid | not null, FK `carts.id` on delete cascade | RF-005 |
| `product_id` | uuid | not null, FK `products.id`; único com `cart_id` (`cart_items_cart_product_unique`) | RF-005, RN-004 |
| `quantity` | integer | not null, check 1..99 (`cart_items_quantity_range`) | RF-006, RN-005 |
| `unit_price_cents` | integer | not null, check ≥ 0 | RN-007 |
| `insertion_order` | bigint identity | interno, nunca exposto | RF-008 (itens na ordem de entrada) |

### `coupons` (ticket 04)

| Campo | Tipo | Restrições | Origem |
| --- | --- | --- | --- |
| `id` | uuid | PK | RF-010 |
| `code` | text | not null, único, check em maiúsculas | RN-009, RN-011 |
| `type` | text | not null, `percentage` ou `fixed` | RN-013, RN-014 |
| `value` | integer | not null, check coerente com o tipo (1..100 ou > 0 centavos) | RN-013, RN-014 |
| `expires_at` | timestamptz | not null | RN-009, RN-015 |

### `orders` (ticket 06; índice único no 07)

| Campo | Tipo | Restrições | Origem |
| --- | --- | --- | --- |
| `id` | uuid | PK | RF-014, RF-015 |
| `shopper_id` | uuid | not null | RN-011 |
| `cart_id` | uuid | not null, único, FK `carts.id` | RF-014, RN-015 (um Cart vira no máximo um Order) |
| `status` | text | not null, default `created`, check `orders_status_known` | RN-017 |
| `subtotal_cents`, `discount_cents`, `total_cents` | integer | not null, check ≥ 0 | RN-012, RN-013, RN-014, RN-017 |
| `coupon_code`, `coupon_type`, `coupon_value` | text, text, integer | todos nulos ou todos preenchidos; sem FK para `coupons` | RN-017 |
| `created_at` | timestamptz | not null, do relógio injetado | RF-015, RN-017 |
| índice `orders_shopper_coupon_unique` | | único parcial em (`shopper_id`, `coupon_code`) onde `coupon_code` não é nulo | RN-011 |

### `order_items` (ticket 06)

| Campo | Tipo | Restrições | Origem |
| --- | --- | --- | --- |
| `id` | uuid | PK | RF-015 |
| `order_id` | uuid | not null, FK `orders.id` on delete cascade | RF-014 |
| `product_id` | uuid | not null, FK `products.id`; único com `order_id` | RN-017 |
| `quantity` | integer | not null, check 1..99 | RN-017 |
| `unit_price_cents` | integer | not null, check ≥ 0 | RN-007, RN-017 |
| `insertion_order` | bigint identity | interno, nunca exposto | RF-015 (mesma ordem do Cart) |

### `products` (scaffolding; usada pela feature)

| Campo | Uso pela feature | Origem |
| --- | --- | --- |
| `price_cents` | copiado para `cart_items.unit_price_cents` na primeira adição | RN-007 |
| `stock` | comparado ao adicionar e alterar; decrementado na confirmação, check ≥ 0 | RN-006, RN-016 |

## Pseudo-código das regras

### Desconto e valores do Cart (RN-012, RN-013, RN-014)

Usado em toda resposta de Cart e na criação do Order (`toCart` e `discountOf` em `carts.service.ts`, `lineTotalCents` em `money.ts`).

```text
função valores(itens, coupon):
    para cada item em itens:
        item.totalDaLinha ← item.quantidade × item.precoUnitario      # RN-012
    subtotal ← soma de item.totalDaLinha                               # RN-012

    se coupon é nulo:
        desconto ← 0
    senão se coupon.tipo = "percentage":
        desconto ← piso(subtotal × coupon.valor / 100)                 # RN-013
    senão:                                                             # "fixed"
        desconto ← mínimo(coupon.valor, subtotal)                      # RN-014

    total ← subtotal − desconto                                        # RN-014: nunca negativo
    devolve (subtotal, desconto, total)
```

### Validação do Coupon ao aplicar (RN-002, RN-009, RN-010, RN-011)

```text
função aplicarCoupon(cartId, codigo):
    cart ← lerCartAbandonandoSeOcioso(cartId)                          # RN-018
    exigir transição(cart.status, "applyCoupon")                       # RN-001, RN-002
    coupon ← buscarCoupon(maiúsculas(codigo))                          # RN-009
    se coupon é nulo: erro COUPON_NOT_FOUND
    se agora ≥ coupon.expiracao: erro COUPON_EXPIRED                   # RN-009
    se existe Order de cart.shopper com coupon.codigo:
        erro COUPON_ALREADY_USED                                       # RN-011
    gravar cart.coupon ← coupon se cart.status ainda = status lido     # RN-010: substitui o anterior
```

### Stock ao adicionar ou alterar um Cart Item (RN-004, RN-005, RN-006, RN-020)

```text
função adicionarItem(cartId, productId, quantidade):              # quantidade já validada 1..99 pelo schema
    lerCartAbandonandoSeOcioso(cartId)                                 # RN-018
    em transação:
        cart ← lerCartTravando(cartId)                                 # RN-020: SELECT … FOR UPDATE
        novoStatus ← transição(cart.status, "addItem")                 # RN-001
        product ← buscarProduct(productId)
        se product é nulo: erro PRODUCT_NOT_FOUND
        existente ← item de cart com productId                         # RN-004
        resultante ← (existente.quantidade ou 0) + quantidade
        se resultante > 99: erro QUANTITY_LIMIT_EXCEEDED               # RN-005
        se resultante > product.stock:
            erro INSUFFICIENT_STOCK [{productId, resultante, product.stock}]   # RN-006, sem reservar
        upsert item (precoUnitario ← product.preco só se o item é novo)        # RN-007
        gravar cart.status ← novoStatus, cart.ultimaAlteracao ← agora
```

Alterar a quantidade segue o mesmo caminho, comparando a nova quantidade (não a soma) ao Stock.

### Baixa de Stock na confirmação (RN-015, RN-016, RN-017, ADR 0009)

```text
função confirmar(cartId):
    cart ← lerCartAbandonandoSeOcioso(cartId)                          # RN-018
    exigir transição(cart.status, "confirm")                           # RN-001: só a partir de checkout
    em transação:                                                      # RN-015: tudo ou nada
        se não gravarCondicional(cart → order_created, onde status = "checkout"):
            erro INVALID_CART_TRANSITION                               # outra requisição venceu
        cart ← reler cart (linha travada pela escrita acima)           # RN-020
        se cart.coupon:
            se agora ≥ cart.coupon.expiracao: erro COUPON_EXPIRED      # desfaz tudo
            se existe Order de cart.shopper com cart.coupon.codigo:
                erro COUPON_ALREADY_USED                               # desfaz tudo
        faltas ← []
        para cada item em cart.itens, em ordem crescente de productId: # RN-016: evita deadlock
            linhas ← UPDATE products SET stock = stock − item.quantidade
                     WHERE id = item.productId AND stock ≥ item.quantidade
            se linhas = 0:
                faltas.adicionar({productId, item.quantidade, stock atual})
        se faltas não vazia: erro INSUFFICIENT_STOCK(faltas)           # todas as faltas; desfaz tudo
        (subtotal, desconto, total) ← valores(cart.itens, cart.coupon)
        inserir Order(status "created", cópias dos itens, valores e Coupon)   # RN-017
        se o índice único (shopper, coupon) recusar: erro COUPON_ALREADY_USED # RN-011 sob concorrência
    devolve o Order
```

## Notas sobre as dependências

- 04 depende de 03 só pela regra "remover o último item também remove o Coupon"; 05 depende de 04 só para testar o Coupon editável durante o checkout. As arestas foram mantidas para uma cadeia linear, já que o trabalho é sequencial.
- 07 foi separado de 06 para manter a confirmação dentro de uma janela de contexto: 06 entrega a transação e o Order; 07 acrescenta a regra de uso único e sua corrida.
