---
name: page-cro
description: Conversion review of a bjohnson.pro page for the $10M to $100M CEO buyer: first screen, message order, calls to action, trust, friction and the booking path. Use when a page isn't converting, before launching a page, or when Ben asks how to get more booked calls.
---

# Page conversion review

The only conversion that matters is a booked intro call (Calendly, `site.Params.calendly`) from a non-technical CEO of a $10M to $100M company. Review the rendered page, not the template code: build with Hugo and read the HTML, or run `/critique` for the persona view.

For general CRO frameworks and experiment ideas, also load the `cro` skill. This skill adds what is specific to this site and buyer.

## Check, in this order

1. **First screen.** Does the hero name the buyer's situation, the offer, a low-risk first step and the price signal? One primary button only?
2. **Message order.** Does the page answer the buyer's questions in order: is this for me, what's the problem, how does it work, can I trust it, what does it cost, what do I do next? Flag sections that come before the buyer needs them (podcast, side ventures, Ben's biography before client proof).
3. **Calls to action.** One primary action ("Book an intro call"), repeated at natural decision points. Count competing exits and say which to cut or move. Is there a softer step for buyers not ready to book (for example, a Wall self-check)?
4. **Trust.** Client proof near the top, specific and approved (run `claim-check`). Terms that reduce fear: fixed price, what they keep, how to leave, Particle41 optional.
5. **Friction.** What happens after clicking: does the Calendly page match the promise (30 minutes, no pitch deck)? Is there a reason to book now that is real, not invented? Never add fake urgency.
6. **Mobile.** Hero and button visible without scrolling on a 390px-wide screen.

## Output

The 3 to 5 changes most likely to increase booked calls, ranked, each with the current copy (short quote), the problem, and the fix. Note which need facts from Ben. Suggest testing hero changes with a fresh `buyer-critic` before shipping.
