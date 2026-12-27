🇮🇹 [Leggi in italiano](https://github.com/errer441122/errer441122/blob/main/README.it.md)

# Riccardo Capanna

Digital Marketing student (24ORE Business School, graduating May 2027). I work on the jobs that get lost between marketing, sales and the ERP: contacts not ready yet, incomplete requests, trade shows, campaigns, customers who buy less, and what AI says about a brand.

| When | Project | What it is for |
| --- | --- | --- |
| **After the website form** | **[Ready contacts](https://github.com/errer441122/b2b-lead-nurturing-hubspot-n8n)** · [try it](https://errer441122.github.io/b2b-lead-nurturing-hubspot-n8n/?lang=en) · HubSpot + n8n + AI | *Someone downloads the guide: does sales call now, or is it too early?* Every contact gets points with a reason. Whoever is not ready gets three emails, one question each. Whoever is ready becomes a HubSpot task for sales. On Monday, a count of which campaigns bring contacts that sales accepts. |
| **When a request comes in** | **[Complete requests](https://github.com/errer441122/b2b-inbox-assistant)** · [try it](https://errer441122.github.io/b2b-inbox-assistant/?lang=en) · n8n + HubSpot + AI | *A customer asks for a price without saying how many, where or by when: who asks for the missing details?* AI copies the details that are there; rules pick the office and write the email that asks for the others. A colleague sends it, and the request stays open until everything is in. |
| **During and after a trade show** | **[Stand agenda and follow-up](https://github.com/errer441122/eventi-b2b-agenda-e-follow-up)** · Excel + HubSpot | *The shift changed: who do I tell? And after the show, who calls whom, and by when?* Two Excel workbooks: one finds the first free slot, also for people without an appointment; the other splits contacts between sales, materials to send and cases to check, and shows who has not called back yet. The cleared cases go into HubSpot: contact, consent, a task with its deadline, and the email with the materials. |
| **At quarter end** | **[From campaign to order](https://github.com/errer441122/b2b-campaign-erp-reconciliation)** · [try it](https://errer441122.github.io/b2b-campaign-erp-reconciliation/?lang=en) · Excel | *Which orders really came from campaigns, and what did a new customer cost?* It matches leads, CRM and ERP orders with 8 fixed rules. Doubtful cases go to a named person. |
| **When a customer buys less** | **[Who to call this week](https://github.com/errer441122/b2b-customer-call-list)** · [try it](https://errer441122.github.io/b2b-customer-call-list/call.html?lang=en) · browser | *They still order, but less: who notices?* From the orders of the ERP: who to call for each salesperson, how much is missing, what they stopped buying. |
| **When buyers ask AI** | **[AI Visibility Audit](https://github.com/errer441122/ai-visibility-audit-geo)** · [try it](https://errer441122.github.io/ai-visibility-audit-geo/?lang=en) · Python | *Which brands does AI name, and which pages does it take them from?* It counts the names, opens the cited pages and lists at most three things to fix this week. |
| **Before switching emails on** | **[Klaviyo Lifecycle Lab](https://github.com/errer441122/klaviyo-lifecycle-lab)** · [try it](https://errer441122.github.io/klaviyo-lifecycle-lab/?lang=en) · Python | *Which of your emails will never arrive?* It is e-commerce, not B2B, but its emails really went out: three, to a single test subscriber. A fourth was dropped without a warning, so the tool now finds the lost ones beforehand. |

## What I measured

- **[16 real AI answers](https://github.com/errer441122/ai-visibility-audit-geo/tree/main/caso-notion), with web search required (OpenAI `gpt-4o-mini`, 8 December 2026):** 107 citations from 62 sites. The tracked brand is named in 6 of the 14 answers whose question did not name it.
- **[36,694 real orders](https://github.com/errer441122/b2b-customer-call-list/blob/main/analysis/crm_slowing.md) of a UK seller, from public data:** 43% of the money lost in a year was from customers who still ordered.

## What is real and what is not

The AI answers, the orders in the analyses and the Klaviyo emails are real; the shop that sent them is a test shop. The trade-show follow-up was also run for real in HubSpot, on a free account: made-up contacts, and two emails sent only to me. Ready contacts went through four weeks on the same account: made-up contacts, and a fake mailbox. In Complete requests the AI that reads is real, while the messages, HubSpot and the mailbox are simulated. The contacts, leads and orders in the Excel workbooks and in the example companies are invented, and every page says so. No company uses these projects yet.

## How I work

1. **Fixed rules first.** AI only comes in where a rule is not enough.
2. **A person decides.** A person sends, or switches the automatic emails on. Those only go to people who gave permission.
3. **Limits are written down,** in every project.

I set the rules and the tests; AI assistants wrote the code.
