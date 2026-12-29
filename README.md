# REPutation training plans

The page for the Start 12 and Build 12 plans, at https://plans.reputationcoaching.co.uk. One HTML file on GitHub Pages, with no build step.

**This repo is public.** Never put these in it: the full plans, a buyer's name or email, or any Stripe key.

## Opening for sales
Near the top of the script in `index.html`:

| Setting | What it does |
|---|---|
| `price` | The price shown on the page. Change it in Stripe too |
| `address` | The business address buyers see |
| `open` | `true` switches the Buy buttons on |
| `draft` | `false` hides the grey bar at the top |
| `pay` | The Stripe payment link for each plan. Keep these empty until sales open |

Then delete the `robots` line at the top so search engines can list the page.
