# Xinzuo theme — TYICDI fix

**🎥 Loom walkthrough (≤3 min):** <!-- PASTE YOUR LOOM URL HERE -->
`https://www.loom.com/share/78f49e45d4cb404da0c1e376e5bc3c7d`

---

## The one thing I fixed

**The PDP "Add to cart" silently reports success when the add actually fails.**

`fetch('/cart/add.js')` doesn't reject on HTTP 422 (the status Shopify returns for out-of-stock / inventory caps / invalid variants), and the handler never checked the response — so a failed add still played the "Added ✓" animation and auto-opened the cart drawer on an empty cart, with no error and no screen-reader feedback. The fix inspects the response, surfaces Shopify's real error in the error element + assertive live region the markup already rendered, and resets the button.

Full reasoning in [`NOTE.md`](NOTE.md). The entire change is one file: [`assets/product-form.js`](assets/product-form.js).

## Before / after

| Before — false success | After — the real error |
| ---------------------- | ---------------------- |
| ![before](before.png)  | ![after](after.png)    |
