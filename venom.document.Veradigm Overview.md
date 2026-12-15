# Veradigm Overview

#venom #doc

A summary of my first intro conversations about Veradigm, its business systems and the work I will support.

## Contents

1. [Background](#background)
2. [ATLAS: Veradigm's own business systems](#atlas-veradigms-own-business-systems)
3. [Current initiatives](#current-initiatives)
4. [How a sale flows through the systems](#how-a-sale-flows-through-the-systems)
5. [Practice Fusion](#practice-fusion)
6. [Ways of working](#ways-of-working)
7. [People and next steps](#people-and-next-steps)
8. [Glossary](#glossary)
9. [Open questions](#open-questions)

## Background

- Veradigm was previously called Allscripts.
- Parts of the business were sold to Altera.
- Veradigm still relies heavily on Altera for its business systems.
- Veradigm needs its own systems so it can fully separate from Altera.

## ATLAS: Veradigm's own business systems

ATLAS is the program that replaces the shared business systems with new Veradigm applications.

| Area | New system | Notes |
|---|---|---|
| Sales and quoting | Salesforce Sales Cloud with CPQ | New Salesforce org for Veradigm |
| Billing | Zuora | Replaces Oracle |
| HR | Workday | |
| Professional services | Kantata | Handles delivery for each product |
| Customer support | Salesforce Service Cloud and Experience Cloud | Case portal for customers |
| Integration | Boomi | Connects Salesforce to Zuora |

More applications are still to come, because some still run in Altera.

## Current initiatives

### Contract conversion

Some customers are still billed through Oracle. Their contracts and invoices also still live in Oracle.

**Main goal:** move these contracts from Oracle into Veradigm's systems (CPQ and Zuora). Veradigm can then bill these customers with its own systems.

### Audit readiness

I probably won't work on this one.

- Veradigm is not listed on Nasdaq today.
- It plans to relist in mid-2027.
- A public company must pass audits.
- That means good deployment processes and a proper software development lifecycle (SDLC).

### High Velocity Sales (HVS)

**I will mostly work on this initiative.**

#### The problem

- Veradigm is a SaaS company that sells very few products.
- Even so, the product catalog had about 10,000 SKUs, and it was a mess.
- One ATLAS goal for Salesforce is to cut the SKU count in stages: 10,000, then 5,000, then 1,000, then a few hundred.

#### What has been done

- Veradigm contracted with Blueridge to look at what is actually being sold.
- Blueridge came up with product bundles.
- The bundles go on sale in January 2027.

#### What is needed

- The bundles must be sellable by the Sales Kickoff (SKO) in January 2027.
- The bundles must work with the new, smaller SKU set.
- Bob is designing CPQ for these bundles.
- Once CPQ is ready, the flow is: Opportunity, then Quote, then Order, then Zuora.
- HVS also removes many of the current opportunity stages.

#### Products, billing schemes and Kantata

HVS starts from the product.

- Kantata handles everything for each product.
- Today, each billing scheme needs its own product, because Kantata needs that separation.
- This is one reason the SKU count is so high.
- CPQ has a one-to-one link with products, and uses templates for each product.

**Goals:**

- Track billing scheme complexity in Salesforce, so there is one product in Salesforce but separate billing schemes in Kantata.
- Build a stable structure that needs no manual work, so products can be sold quickly after a contract is signed.

### Sales process redesign

- Contractors used to run Sales Cloud.
- The internal team now has to learn it and own it.

## How a sale flows through the systems

### Quote to order (Sales Cloud with CPQ)

CPQ is about setting up the product. The catalog holds about 3,000 products today.

1. Create an **Opportunity**.
2. Create a **Quote**. A quote has quote lines. To sell 10 products together, add one quote line for each.
3. The **contract** is signed by all parties. Contracts are stored in Leah, an external managed package.
4. Create a **Contract** record linked to the opportunity.
5. **Close** the opportunity.
6. An **Order** is created.
7. The order is sent to **Zuora** for billing, through Boomi.

### Support after the sale (Service Cloud)

Once the contract is signed, the product is sold. The customer then needs support services from Veradigm.

1. Each customer has **Contacts** linked to their Account.
2. A contact creates a **case** on the external portal, built on Experience Cloud.
3. The case is routed into Salesforce as a **Case** record.
4. Case routing is already in place.

## Practice Fusion

- Practice Fusion is a subsidiary of Veradigm, acquired in 2017.
- It ran completely independently of Veradigm and Allscripts.
- Its products and processes are completely different. It is an e-commerce business.
- It had a lot of freedom and flexibility.
- All its integrations ran separately.
- It had its own scrum process, deployments and so on.

## Ways of working

### The shift to structured processes

- Allscripts had few controls. There were no set processes, and everyone was an admin.
- Veradigm now has to work methodically, partly for audit readiness.
- Teams can no longer work the way they used to.

### Competing priorities

Priorities are not always aligned. One leadership group asks for one thing. Customer Success leadership says it needs other things now.

## People and next steps

| Person | Role for me |
|---|---|
| Jason vanBeukering | My main point of focus. Built the Veradigm Claude Kit for Salesforce development. |
| Melissa | Will send me the HVS documents. |
| Bob | Designing CPQ for the HVS bundles. |

- [ ] Sync with Jason.
- [ ] Get the HVS documents from Melissa.

## Glossary

| Term | Meaning |
|---|---|
| ATLAS | Program to replace the systems shared with Altera with Veradigm's own |
| Altera | The company that bought parts of Allscripts. Still runs some of Veradigm's systems. |
| Boomi | Integration platform that connects Salesforce and Zuora |
| CPQ | Configure, Price, Quote. The Salesforce tool for products and quotes. |
| HVS | High Velocity Sales |
| Kantata | Professional services system. Needs a separate product for each billing scheme. |
| Leah | External managed package in Salesforce that stores contracts |
| SDLC | Software development lifecycle |
| SKO | Sales Kickoff, in January 2027 |
| SKU | Stock keeping unit. One sellable item in the catalog. |
| Zuora | The new billing system. Replaces Oracle. |

## Open questions

- My notes give two product counts: about 3,000 products in CPQ and about 10,000 SKUs. Which is current?
- Which Oracle system holds the remaining contracts and invoices?
- What is the target date for the contract conversion?
- How will billing schemes be modelled in Salesforce so Kantata still gets one product per scheme?
