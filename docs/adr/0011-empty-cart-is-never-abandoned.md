# An Empty Cart is never Abandoned

The course text says "any status → Abandoned", but the course's state diagram only draws that transition from With Items and In Checkout. We follow the diagram: only a Cart With Items or In Checkout can become Abandoned, whether explicitly (`POST /api/carts/:id/abandon`) or after 24 hours without a change. Abandoning an Empty Cart is refused with `409 INVALID_CART_TRANSITION`, and the 24-hour rule skips Empty Carts (FRD rule RN-019).

An Empty Cart has nothing to lose. Abandonment exists so a forgotten Cart with items stops being open forever and the Shopper is told it expired; an Empty Cart carries no items and never a Coupon (removing the last item also removes the Coupon, RN-008). Marking it Abandoned would show "Seu carrinho expirou." to a Shopper who had nothing in it. It would also add a final status to a Cart the Shopper can simply keep using.

This is a decision, not a gap: the integration tests "responds 409 INVALID_CART_TRANSITION for an empty Cart, which stays empty" and "never abandons an empty Cart" (`backend/test/integration/carts.test.ts`) pin it down.

## Considered Options

- **Any status → Abandoned, as the course text says**: abandoning would then also apply to final statuses, which contradicts their being final, and to Empty Carts, which have nothing to abandon.
- **Empty → Abandoned only by the 24-hour rule**: a Shopper who opened a Cart and removed everything would come back to "expired" for a Cart that held nothing.

## Consequences

- Empty Carts are never cleaned up by the application; a Cart created and left Empty stays Empty. Accepted: no reverse-engineering or security finding showed a cost at this project's scale (see note 16 of the reverse FRD).
