🇮🇹 [Leggi in italiano](https://github.com/errer441122/errer441122/blob/main/README.it.md)

# Riccardo Capanna

Digital Marketing student (24ORE Business School, graduating May 2027). I work on the jobs that get lost between marketing, sales and the ERP: contacts not ready yet, trade shows, CRM fields that change by themselves, and what AI says about a brand.

| When | Project | What it is for |
| --- | --- | --- |
| **After the website form** | **[Ready contacts](https://github.com/errer441122/b2b-lead-nurturing-hubspot-n8n)** · [try it](https://errer441122.github.io/b2b-lead-nurturing-hubspot-n8n/?lang=en) · HubSpot + n8n + AI | *Someone downloads the guide: does sales call now, or is it too early?* Every contact gets points with a reason. Whoever is not ready gets three emails, one question each. Whoever is ready becomes a HubSpot task for sales. On Monday, a count of which campaigns bring contacts that sales accepts. |
| **During and after a trade show** | **[Stand agenda and follow-up](https://github.com/errer441122/eventi-b2b-agenda-e-follow-up)** · Excel + HubSpot | *The shift changed: who do I tell? And after the show, who calls whom, and by when?* Two Excel workbooks: one finds the first free slot, also for people without an appointment; the other splits contacts between sales, materials to send and cases to check, and shows who has not called back yet. The cleared cases go into HubSpot: contact, consent, a task with its deadline, and the email with the materials. |
| **When a CRM field changes by itself** | **[Who changed this field?](https://github.com/errer441122/crm-field-conflicts)** · [try it](https://errer441122.github.io/crm-field-conflicts/?lang=en) · HubSpot + browser | *That customer was mine: who took them?* It reads the history of a field, finds the contacts that two programs or two people keep rewriting, and points to what to check. After the change, it says whether it worked. |
| **When buyers ask AI** | **[AI Visibility Audit](https://github.com/errer441122/ai-visibility-audit-geo)** · [try it](https://errer441122.github.io/ai-visibility-audit-geo/?lang=en) · Python | *Which brands does AI name, and which pages does it take them from?* It counts the names, opens the cited pages and lists at most three things to fix this week. |
| **Before switching emails on** | **[Klaviyo Lifecycle Lab](https://github.com/errer441122/klaviyo-lifecycle-lab)** · [try it](https://errer441122.github.io/klaviyo-lifecycle-lab/?lang=en) · Python | *Which of your emails will never arrive?* It is e-commerce, not B2B, but its emails really went out: three, to a single test subscriber. A fourth was dropped without a warning, so the tool now finds the lost ones beforehand. |

## What I measured

- **[16 real AI answers](https://github.com/errer441122/ai-visibility-audit-geo/tree/main/caso-notion), with web search required (OpenAI `gpt-4o-mini`, 8 December 2026):** 107 citations from 62 sites. The tracked brand is named in 6 of the 14 answers whose question did not name it.
- **[24,545 real support tickets](https://github.com/errer441122/crm-field-conflicts) of an IT company, from public data:** 714 bounce between two teams, and stay open 16.9 days against 5.1 for those that never moved (medians).

## What is real and what is not

The AI answers, the support tickets and the Klaviyo emails are real; the shop that sent them is a test shop. The trade-show follow-up was also run for real in HubSpot, on a free account: made-up contacts, and two emails sent only to me. Ready contacts went through four weeks on the same account: made-up contacts, and a fake mailbox. "Who changed this field?" has yet to be tried on HubSpot. The contacts in the Excel workbooks and in the example companies are invented, and every page says so. No company uses these projects yet.

## How I work

1. **Fixed rules first.** AI only comes in where a rule is not enough.
2. **A person decides.** A person sends, or switches the automatic emails on. Those only go to people who gave permission.
3. **Limits are written down,** in every project.

I set the rules and the tests; AI assistants wrote the code.
