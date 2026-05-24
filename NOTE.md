# NOTE

## What I picked
The product page's **"Add to cart" reports success even when the add actually fails.** One-file fix in [`assets/product-form.js`](assets/product-form.js).

## Why it's the highest-impact thing here
Add to cart is the most conversion-critical interaction on the store — and it lies. `handleSubmit()` chains off `fetch('/cart/add.js')` but never inspects the response. `fetch()` does **not** reject on HTTP 422, and Shopify returns 422 for out-of-stock, inventory caps, or an invalid variant. So on a *failed* add the success branch still ran: the button played its "Added ✓" animation (fired optimistically on click), `CartAddEvent` dispatched, and the cart drawer auto-opened — on nothing. The shopper thinks they bought it; the sale is silently lost. The `liveRegion` and `addToCartTextError` elements the markup already renders were never touched, so screen-reader users got zero feedback (a WCAG 4.1.3 gap). Two tells it shipped half-finished: a stray `console.log(event)` and a `refreshCartDrawer()` that's never called.

I passed on bigger-*looking* wins that were traps: killing the site-wide 143 KB Swiper (it powers 9 carousels) and async-loading the 46 KB render-blocking CSS (white FOUC on a black theme).

## What I did
- Check `response.ok`; on failure throw Shopify's real `description`.
- Show it in the existing error element **and** announce it via the assertive live region; revert the optimistic "Added" state so the button is usable again.
- Make the engraving-fee add non-blocking; delete the `console.log` and the dead helper.

51 insertions, 12 deletions, one file. No new markup — it reuses DOM the theme already rendered.

## What I'd do next
Wire a real cart-drawer refresh on *success* (the dead `refreshCartDrawer` was the intended fix — the drawer can show stale contents). Move the hard-coded engraving fee variant IDs to metafields. Add a Playwright test for the 422 path.
