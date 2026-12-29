# REPutation training plans

The page for the Start 12 and Build 12 plans, at https://plans.reputationcoaching.co.uk. One HTML file on GitHub Pages, with no build step.

**This repo is public.** Never put these in it: the full plans, a buyer's name or email, or any Stripe key.

## Turning sales on or off

Sales are on. To stop them, set `open` to `false`. The Stripe links also work on their own, so switch those off in Stripe too.
Near the top of the script in `index.html`:

| Setting | What it does |
|---|---|
| `price` | The price shown on the page. Change it in Stripe too |
| `address` | The business address buyers see |
| `open` | `true` switches the Buy buttons on |
| `draft` | `false` hides the grey bar at the top |
| `pay` | The Stripe payment link for each plan. Empty shows "Tell me when it opens" instead |

