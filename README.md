# Hala Eats — Food & Business Platform (Web POS)

> **Case study.** The production code is private under NDA, so this repo documents what I worked on and how. Happy to walk through the details on a call.

## What is Hala Eats?

Hala Eats is a food and business platform whose web-based POS lets restaurants run sales, inventory and reporting from the browser.

## My role

I developed the web-based POS functionality and the business tooling around it.

## What I built

- **Web-based POS** — order entry, billing and receipt flows built for speed at the counter
- **Inventory management** — stock levels that stay honest as sales happen
- **Billing and reporting** for day-to-day operations
- **Sales analytics** so owners can see what's actually selling

## Tech stack

`React` `Node.js` `Express` `MySQL` `REST APIs`

## What was hard

- A POS has one job: never block a sale. The UI and APIs had to stay fast and predictable during rush hours
- Keeping inventory counts consistent with concurrent sales and refunds
- Reporting queries that stay quick as transaction history grows

---

More about me: [github.com/riddaarshad51-afk](https://github.com/riddaarshad51-afk)
