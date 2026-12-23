[中文](README.md) | **English**

# Fresh Market (鲜集) · Grocery E-commerce App Prototype

A high-fidelity interactive prototype of a fresh grocery app, with 7 clickable pages. The app interface is in Chinese.

It starts from a "What's for dinner tonight?" recipe recommendation and connects "buy all ingredients → add to cart → cart → checkout → order → invoice" into one walkable flow.

## At a glance (STAR)

| | |
| --- | --- |
| **Situation** | People cooking after work decide on a dish, then hunt for each ingredient; many steps and easy to forget (design assumption). |
| **Task** | Build a clickable prototype from one-tap recipe shopping to checkout, orders and invoices. The author decided requirements and trade-offs. |
| **Action** | Built 7 linked pages; after 5-user testing, checkout creates an order, orders can be invoiced and recipes moved up. |
| **Result** | In testing, 3 reached checkout alone and 2 with a hint; 2 could not find invoicing. Fixed, not yet retested. |

## Users and pain point

**For (design assumption, no interviews):** people cooking after work who want to spend less time picking ingredients.

**Pain:** deciding what to eat, then searching and adding each ingredient takes many steps and things get forgotten.

![Fresh Market grocery app prototype](preview.png)

**Try it online:** [Open the prototype →](https://sjiayi093-debug.github.io/fresh-market-prototype/)

**Project type:** app interaction prototype with demo data; no backend, real payment or real inventory. It shows mobile information architecture, an e-commerce transaction flow, interaction details and linked state.

## Walk through the main flow

1. On the home page, tap `+` on 有机菜心 (organic choy sum) to add it to the cart
2. Switch to 购物车 (Cart) at the bottom and change quantities or selections
3. Tap 去结算 (Checkout) to see the total and feedback
4. Go to 我的 (Me) → all orders / invoices to try cancel, confirm receipt, reorder and invoicing

## Design decisions

- **Start from a scenario:** the home page uses a dinner recipe as the way into buying, so users go from "what do I want to eat" to "all ingredients at once".
- **Closed main flow:** home, categories, cart, orders and invoices; 7 pages form one path that works end to end.
- **Linked state:** items added from home, categories or "reorder" go into the cart; badge, total and selection update together.
- **Easy to demo:** one `index.html` plus local `images/`; no framework, no build step, no external dependencies.

## Pages and features

- **Linked add-to-cart:** items added anywhere appear in the cart and update the tab badge
- **Cart management:** select, select all, change quantity, delete in manage mode, live total and checkout
- **Order flow:** filter, cancel, confirm receipt (status becomes completed), reorder, refund progress
- **Invoice flow:** choose a title → issue → the order moves to the issued list
- **Feedback:** every action shows a toast; includes carousel, countdown, switches and delete micro-interactions

| Page | Content and actions |
|------|----------------|
| Home | Location/search panel, delivery or pickup, auto-rotating banner, frequent categories, flash sale with live countdown, one-tap recipe ingredients, two-column product feed, new-user gift |
| Categories | Left category bar linked with subcategories and products; add to cart directly |
| Cart | Select/select all, quantity, delete in manage mode, total, checkout |
| Me | Membership, coupons/favorites/points, order status shortcuts, menu |
| Settings | Notification and recommendation switches, clear cache, log out |
| Invoices | Available/issued tabs, invoice title, request |
| All orders | Status filter, details, pay/cancel/confirm receipt/reorder/refund progress |

## Visuals and layout

- **Real product photos** instead of emoji, square-cropped with a light filter. Images are from Wikimedia Commons; authors and licenses are in [IMAGE_CREDITS.md](IMAGE_CREDITS.md).
- **First-screen order:** 5 frequent categories stay; after testing, the dinner recipes moved above the flash sale, and the new-user gift stays below.
- **Reading and tapping:** 13px base font, 1.5 line height; larger prices and tags, 30px add button; less red and fewer outlines.
- **Desktop intro:** wide screens show a project note and a 3-step path on the left; narrow screens stack.
- **One phone:** all 7 pages share a 390 × 720 px screen in a 410 × 740 px frame; content scrolls inside, with fixed status bar, bottom navigation and checkout bar.
- **Scaling:** scales down at 390:720 when height or width is limited.

## Tech stack

- HTML / CSS / JavaScript
- No framework, build tool or external dependency
- All logic is in `index.html`; product images are local files in `images/`

## Run locally

**Option 1:** open `index.html` in a browser.

**Option 2:** use a local server:

```bash
python3 -m http.server 8080
# or: npx http-server -p 8080
```

Then visit `http://localhost:8080`.

> Use a modern browser such as Chrome, Safari or Edge. When the system "reduce motion" setting is on, the carousel and scroll animations are turned off.

## Results

5 real users: a student who shops online often, an office worker who cooks, a person not used to digital products, an operations worker and a person with design and technical background. A small sample: it shows where problems are, not a statistical conclusion. This tested the version before the changes below; no retest yet.

| Measure | Result |
| --- | --- |
| Finding the recipe entry | at once 2, after a while 3 |
| Add to cart through checkout | alone 3, with a hint 2 |
| Finding where to get an invoice | alone 1, with a hint 2, not found 2 |
| Home page | clear 1, a bit crowded 4 |
| Would shop like this | yes 2, maybe 2, no 1 |

> "Why can't I get an invoice for the order I just placed?" (translated)

**Changed as a result:** checkout now creates an order that can be invoiced; the order list has an invoice button; the dinner recipes moved above the flash sale.

## Failure cases

1. **The phone frame jumped between pages** because content heights differed. It was fixed at 390×844, which was too tall on desktop, and finally set to 390×720 with scaling to the visible height.
2. **The recipe entry sat too low.** It had been moved down to lighten the first screen; 3 of 5 testers needed a while to find it, so it moved back up.
3. **No invoice after checkout.** Checkout only showed a message and created no order, and invoicing was hidden under "Me"; 2 of 5 did not find it. Now an order is created and can be invoiced from the order list.

## Who did what

The author decided requirements and trade-offs; AI (Claude Code and others) took part in code and docs.

**Short PRD and notes (Chinese):** [docs/PRD.md](docs/PRD.md)

## Limits and what is not done

- **This is a prototype, not a launched product:** there are no real user interviews, task success rates or retention data, so it is not a validated business result.
- **Data is demo state:** brand, products, prices, orders and invoices live in the page and reset on refresh; there is no backend, login, real payment, inventory or logistics.
- **Images are illustrative:** not photos of products on sale; sources and licenses are in [IMAGE_CREDITS.md](IMAGE_CREDITS.md).
