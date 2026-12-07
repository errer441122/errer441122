🇮🇹 [Leggi in italiano](https://github.com/errer441122/errer441122/blob/main/README.it.md)

# Riccardo Capanna

Digital Marketing background (Digital Marketing BSc · 24ORE Business School) focused on **Marketing & Revenue Operations, CRM Governance, AI Workflow Automation (n8n), and AI Search Visibility (GEO / AEO)**.

My work centers on the operational gaps between tools where B2B teams quietly lose attribution, deliverability, consent compliance, or pipeline speed. I use **n8n** for workflow automation and **Excel** (macro-free) for attribution reconciliation — fixed rules first, AI only where reading unstructured text adds value, and real audits whenever public data is available.

---

## Featured Systems & Case Studies

| Focus | Project | What it solves |
| --- | --- | --- |
| **Email deliverability & DNS** | **[Sender Domain Health](https://github.com/errer441122/sender-domain-health)** · [live page](https://errer441122.github.io/sender-domain-health/?lang=en) | Checks SPF, DKIM and DMARC from public DNS and alerts on change. No AI. Executed on 23 real domains (7 of 20 Italian B2B companies only monitor DMARC). |
| **B2B pre-send gate & AI triage** | **[B2B Pre-Send Hold & Triage](https://github.com/errer441122/b2b-presend-suppression-gate)** · [live page](https://errer441122.github.io/b2b-presend-suppression-gate/?lang=en) | Cross-checks recipients, consents, support tickets and ERP orders before a B2B send; holds the whole company by VAT/domain. AI reads only uncategorised tickets and can hold, never pass. 48 dirty cases + 48,000 random recipients, run in n8n 2.48.7. *(IT · EN summary)* |
| **Campaign-to-order attribution** | **[B2B Campaign-to-Order Reconciliation](https://github.com/errer441122/b2b-campaign-erp-reconciliation)** · [live page](https://errer441122.github.io/b2b-campaign-erp-reconciliation/?lang=en) | Macro-free Excel workbook matching campaign leads, CRM contacts and ERP orders with 8 fixed rules (VAT/domain matching, credit notes, existing vs. new accounts, 180-day window) and routing edge cases to named owners. 60 dirty cases, 368 checks. *(IT · EN summary)* |
| **AI search visibility (GEO / AEO)** | **[AI Visibility Audit](https://github.com/errer441122/ai-visibility-audit-geo)** · [live page](https://errer441122.github.io/ai-visibility-audit-geo/?lang=en) | Open, zero-dependency Python GEO toolkit: live RFC 9309 `robots.txt` & `/llms.txt` auditor (5-brand SaaS benchmark), Nginx/Cloudflare server-log parser for 18 AI crawlers, and multi-run + paraphrase visibility runner with auditable raw JSON outputs. |
| **Lead routing & CRM hygiene** | **[AI Inbound Lead Router](https://github.com/errer441122/ai-inbound-lead-router)** · [live page](https://errer441122.github.io/ai-inbound-lead-router/?lang=en) | Scores inbound leads with AI and routes them in HubSpot without overwriting Sales-owned records or first-touch campaign UTMs. Full ICP rubric embedded in the workflow, `<script>`/`<style>` HTML cleaner, batch-safe `.item` upserts, and a live HubSpot + OpenAI/Gemini E2E harness. |
| **Lifecycle email & consent** | **[Klaviyo Lifecycle Lab](https://github.com/errer441122/klaviyo-lifecycle-lab)** · [live page](https://errer441122.github.io/klaviyo-lifecycle-lab/?lang=en) | Welcome (double opt-in), abandoned cart and win-back flows sent for real on a Shopify dev store, plus browser-runnable pre-send QA, consent-gated lifecycle sync and repeat-timing tools. One test subscriber, no sales: proves the mechanism, not commercial results. |

> *Repository structure:* the B2B operational systems (`b2b-presend-suppression-gate`, `b2b-campaign-erp-reconciliation`) and the real-data analytics repositories (`ecommerce-cx-analytics`, `digital-campaign-performance-dashboard`) live in dedicated, cleanly separated repositories with cross-links.

---

## Platforms & Operational Toolkit

- **Workflow Automation & AI Ops:** n8n (importable JSON workflows, error-trigger observability, webhook & form orchestration), Structured LLM Prompts & JSON Output Contracts, Human-in-the-Loop gates (AI holds or drafts, never auto-sends)
- **CRM, Attribution & Deliverability:** HubSpot (Contacts, Properties, Field Ownership, First/Last-Touch UTMs), B2B Campaign-to-ERP Reconciliation (Excel, no macros), GDPR Consent & Suppression Logic, DNS Authentication (SPF, DKIM, DMARC), Klaviyo & Shopify
- **AI Search (GEO / AEO) & Analytics:** Multi-engine AI visibility auditing (ChatGPT, Gemini, Perplexity, Claude), `robots.txt` AI-crawler governance, Source Gap & Digital PR mapping, GA4, Google Search Console
- **Operations:** Slack alerting, n8n error workflows, Trade-Show & Event Desk Operations, SOP & Playbook design

---

## Operating Principles

1. **Design for dirty data and failure, not the happy path.** Each project tests the failures of its own process: broken dates, duplicates, VAT/domain mismatches, conflicting consents across tools, Sales-owned records, unreachable websites, low AI confidence or missing exports.
2. **Fixed rules first, AI only for judgment, humans for the final call.** Deterministic checks run in Excel formulas or plain code; AI reads unstructured text only where fixed rules stop, and can never auto-approve an email send or overwrite Sales data.
3. **Say clearly what is real and what is simulated.** Real: live DNS checks on 23 real domains, live HTTPS `robots.txt` crawler benchmarks, real public UCI & Olist datasets, and Klaviyo/Shopify/DNS field notes. Simulated (and explicitly labelled): the B2B attribution (60 dirty cases / 368 checks), B2B pre-send gate (48 dirty cases / 48,000 random recipients), lead router (30 cases and 51 messages), and event workbooks. Every repo states its limits.

---

## Other Operational Tools & Reference Analyses

- **B2B Event Operations — [Stand Appointments & Event Follow-Up](https://github.com/errer441122/eventi-b2b-agenda-e-follow-up)** *(IT · EN summary)*: Two macro-free Excel workbooks for trade shows and open days — reschedule booth visits without losing the original booking, track pending notifications, and split post-event leads across Sales, Events, CRM Review and Excluded.
- **Retail RFM, Cohorts & Historical CLV (5,864 net customers, 36,694 orders, UCI Online Retail II — £472k same-day cancellations removed):** [digital-campaign-performance-dashboard](https://github.com/errer441122/digital-campaign-performance-dashboard) · [interactive report](https://errer441122.github.io/digital-campaign-performance-dashboard/)
- **Delivery-Delay CX Driver Analysis (95,639 reviews, Olist — full `>= 400` driver coverage & statsmodels cross-check):** [ecommerce-cx-analytics](https://github.com/errer441122/ecommerce-cx-analytics)

---

## Contact

[LinkedIn](https://www.linkedin.com/in/riccardo-capanna-039a43415/)
