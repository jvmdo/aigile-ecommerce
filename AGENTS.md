# aigile-ecommerce

Simplified e-commerce (catalog, cart, coupons, orders) built as the Module 6 practical project of an AI-assisted development course. This file holds the instructions for any coding agent; `CLAUDE.md` only points here.

## Course deliverables

Besides the files the skills produce, the course requires these docs (in Portuguese). Save each skill output at the matching path:

| Step | Skill | File |
| --- | --- | --- |
| Scaffolding spec | `/to-spec` | `docs/scaffolding-specification.md` |
| Scaffolding blueprint | `/to-tickets` | `docs/scaffolding-blueprint.md` |
| Scaffolding review | `/code-review` | `docs/scaffolding-review-report.md` |
| Cart FRD | `/to-spec` | `docs/carrinho/frd-carrinho.md` |
| Cart blueprint | `/to-tickets` | `docs/carrinho/blueprint-carrinho.md` |
| Cart review | `/code-review` | `docs/carrinho/review-carrinho.md` |
| Cart tests | `/tdd` | `docs/carrinho/testes-carrinho.md` |
| Seeds | — | `docs/seeds-report.md` |
| Cart E2E | `/tdd` | `docs/carrinho/e2e-report-carrinho.md` |
| Cart security | `/security-review` | `docs/carrinho/security-report-carrinho.md` |
| Reverse engineering | `/to-spec` (fresh session) | `docs/carrinho/reverse-frd-carrinho.md`, `docs/carrinho/compare-frd-carrinho.md` |

Run the steps in this order: review a feature before generating its seeds and E2E tests.

## Traceability

Requirements and business rules carry stable ids: `RF-NNN` and `RN-NNN` in an FRD, `RF-R-NNN` and `RN-R-NNN` in a reverse-engineered FRD. Every ticket, test report, review finding and blueprint matrix cites the ids it touches, so a reader can go from a rule to its ticket, test and review finding. A new requirement gets the next free number; an id is never reused or renumbered.

## Git workflow

Each change is made in a git worktree on a feature branch and merged back with a merge commit, so the integration point stays visible in history:

```sh
git worktree add ../aigile-ecommerce-<slug> -b feat/<slug>   # from the base clone, on main
# ...commit in the worktree...
git merge --no-ff feat/<slug>                                # from the base clone, on main
git worktree remove ../aigile-ecommerce-<slug>
```

Commits follow Conventional Commits, with messages in Portuguese. Existing history on `main` stays as it is: no rebase, amend or force-push of commits already there.

## Before writing code

- Dependency versions are pinned in `docs/adr/0008-pinned-dependency-versions.md`; install exactly those, not the latest.
- Everything runs in containers (ADR 0004). The `Makefile` lists the targets with a comment each; `make test` runs unit, integration and E2E; `make check` runs typecheck and Biome.

## Coding standards (summary)

`CODING_STANDARDS.md` is the source of truth; read it before writing or reviewing code. In short:

- **Backend** is Controller → Service → Repository, grouped by feature. Controllers do HTTP only, Services hold business rules with no HTTP, Repositories wrap Drizzle with no rules. Multi-repository writes use `InTransaction` (ADR 0010); conditional writes are guarded by every stored value the decision read (ADR 0009).
- **Errors** use the envelope `{ error: { code, message, details? } }`: malformed input `400`, business-rule violations `409`/`422`, never a stack trace or database error.
- **Contracts** live only in the `shared` package; backend and frontend import them.
- **Frontend** is Presentation → Domain (pure functions) → API (the only `fetch`).
- **Money** is integer cents (ADR 0005); **ids** are UUIDs (ADR 0006).
- **Tests** assert observable behaviour at the seams the spec names, with expected values taken from literals or the spec.

## Domain language (summary)

`GLOSSARY.md` is the source of truth. Code uses the English term; course docs use the Portuguese one.

- **Product** (Produto) with **Stock** (Estoque).
- **Shopper** (Comprador): anonymous, one browser, no account.
- **Cart** (Carrinho) holds **Cart Items** (one per Product, unit price frozen at first add). **Cart Status**: Empty → With Items → In Checkout → Order Created or Abandoned (both final). An Empty Cart is never Abandoned (ADR 0011).
- **Order** (Pedido) with **Order Items**, recording the Coupon as it was.
- **Coupon** (Cupom): percentage or fixed, one per Cart, one use per Shopper. **Discount** rounds down to the cent and never exceeds the Subtotal; **Total** = Subtotal − Discount, never negative.

## What the agent does

- Uses the glossary terms in code, tests and messages; code identifiers in English, user-facing text in Portuguese.
- Reads the ADRs touching the area before changing it, and records a new decision as an ADR in `docs/adr/`.
- Writes tests first for behaviour changes (`/tdd`) and runs `make test` before declaring a change done.
- Closes a ticket in the same commit as its implementation (see `docs/agents/issue-tracker.md`).
- Reports test results and review findings as they are, including failures and skipped steps.

## What the agent does not do

- Commit to `main` directly; work lands through a `--no-ff` merge of a feature branch.
- Rewrite, rebase or force-push history already on `main`.
- Upgrade pinned dependencies outside an ADR.
- Redefine an API shape outside `shared`, or expose sequential ids.
- Commit secrets or `.env` files.

## Agent skills

### Issue tracker

Specs and tickets live as markdown files under `docs/`. See `docs/agents/issue-tracker.md`.

### Triage labels

Default five-role vocabulary, recorded as a `Status:` line in each ticket. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.
