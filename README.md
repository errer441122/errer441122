🇮🇹 [Leggi in italiano](https://github.com/errer441122/errer441122/blob/main/README.it.md)

# Riccardo Capanna

Digital Marketing student (24ORE Business School, graduating May 2027). I build small automations for **B2B marketing**: the jobs that get lost between marketing, sales, the technical office and the ERP.

Four projects, all in the same setting: a company that makes machines and sells them at trade shows, on its website and by email.

| When | Project | The question it answers |
| --- | --- | --- |
| **After the trade show** | **[From the stand to the order](https://github.com/errer441122/eventi-b2b-agenda-e-follow-up)** · [try it](https://errer441122.github.io/eventi-b2b-agenda-e-follow-up/?lang=en) · Excel, phone | *Who do we call back tonight, and which orders came from companies that were really new?* At the stand, notes are taken on a phone, even offline, and the emails are ready that evening. Three Excel workbooks follow the contact to the ERP order. |
| **A request comes in** | **[From “I'd like a quote” to a complete request](https://github.com/errer441122/ai-inbound-lead-router)** · [try it](https://errer441122.github.io/ai-inbound-lead-router/?lang=en) · n8n, HubSpot, AI | *What is missing before we can quote, and who should handle it?* AI copies the details, fixed rules find what is missing and prepare the reply. The request stays open until it is complete, and every morning shows who is waiting. |
| **Before sending an email** | **[Before you press Send](https://github.com/errer441122/sender-domain-health)** · [try it](https://errer441122.github.io/sender-domain-health/?lang=en) · n8n | *Do the email, the landing page, the campaign name and the domain agree?* You send the test email to a mailbox: it opens every link, compares the languages and replies with what to fix. |
| **When buyers ask AI** | **[What AI says about our machines](https://github.com/errer441122/ai-visibility-audit-geo)** · [try it](https://errer441122.github.io/ai-visibility-audit-geo/?lang=en) · n8n, AI | *Are the numbers right, and where do the others come from?* It compares the answer with the data sheet, says who can get it corrected and checks again the month after. |

## What I measured

- **40 messages the AI had never seen:** all 40 went to the right office. 111 of 124 details were read correctly; 4 were made up, and the rules threw them away.
- **20 customer replies, also never seen before:** 39 of 44 details were read correctly, 1 was wrong.
- **33 real Italian B2B websites:** 29 redirect visitors, and 6 of those lose the campaign name on the way.
- **11 real packaging machines:** for 4 of them the AI gives only the data sheet's numbers. For 5 it quotes used-machine dealers.

## What is real and what is not

The websites, the machines and the AI answers are real. I removed their names. The customers, messages and orders are invented. No company uses these projects yet. The n8n workflows run in a real n8n with a fake HubSpot, a fake AI service and a fake mailbox.

## How I work

1. **Fixed rules first.** AI only reads free text, and what it cannot find in the text is thrown away.
2. **A person decides.** Nothing goes to a customer by itself.
3. **Limits are written down,** in every project.

I set the rules and the tests; AI assistants wrote the code.

[LinkedIn](https://www.linkedin.com/in/riccardo-capanna-039a43415/)
