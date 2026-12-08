🇮🇹 [Leggi in italiano](https://github.com/errer441122/errer441122/blob/main/README.it.md)

# Riccardo Capanna

Final-year Digital Marketing BSc student (24ORE Business School · graduating May 2027) focused on **Italian B2B Marketing & Event Operations, CRM Governance, AI Workflow Automation (n8n), and AI Search Visibility (GEO / AEO)**.

Tools like n8n, HubSpot or DNS monitors are common; what sets these projects apart is the **Italian B2B operational logic** behind them — VAT/P.IVA matching across CRM and ERP orders, trade-show lead handoffs, and conflicting GDPR consents across disconnected files. Fixed rules run first (macro-free Excel or deterministic code), AI reads unstructured text only where fixed rules stop, and public-data audits run live whenever possible.

---

## Core B2B Operations & Automation (Pinned)

| Focus | Project | What it solves |
| --- | --- | --- |
| **Trade-show & event operations** | **[B2B Event Stand Agenda & Follow-Up](https://github.com/errer441122/eventi-b2b-agenda-e-follow-up)** *(IT · EN summary)* | Two macro-free Excel workbooks for trade shows and open days: reschedule booth visits without dropping the original slot (62 checks) and route 26 post-event leads across Sales, Events, CRM Review and Excluded. |
| **Campaign-to-order attribution** | **[B2B Campaign-to-Order Reconciliation](https://github.com/errer441122/b2b-campaign-erp-reconciliation)** · [live page](https://errer441122.github.io/b2b-campaign-erp-reconciliation/?lang=en) | Macro-free Excel workbook matching campaign leads, CRM contacts and ERP orders with 8 fixed rules (VAT/domain matching, credit notes, existing vs. new accounts, 180-day window) and routing edge cases to named owners. 60 dirty cases, 368 checks. *(IT · EN summary)* |
| **B2B pre-send gate & AI triage** | **[B2B Pre-Send Hold & Triage](https://github.com/errer441122/b2b-presend-suppression-gate)** · [live page](https://errer441122.github.io/b2b-presend-suppression-gate/?lang=en) | Cross-checks recipients, consents, support tickets and ERP orders before a B2B send; holds the whole company by VAT/domain. AI triages only uncategorised tickets (type, owner team, urgency, verbatim quote) and can hold, never pass. 92 tests + 48,000 random recipients; 30-ticket `gpt-4o-mini` eval (owner team 28/30, urgency 28/30), run in n8n 2.48.7. *(IT · EN summary)* |
| **Email deliverability & DNS** | **[Sender Domain Health](https://github.com/errer441122/sender-domain-health)** · [live page](https://errer441122.github.io/sender-domain-health/?lang=en) | Checks SPF, DKIM and DMARC from public DNS and alerts on change. No AI. Executed on 23 real domains (7 of 20 Italian B2B companies only monitor DMARC). |
| **Lead routing & CRM hygiene** | **[AI Inbound Lead Router](https://github.com/errer441122/ai-inbound-lead-router)** · [live page](https://errer441122.github.io/ai-inbound-lead-router/?lang=en) | Scores inbound leads with AI and routes them in HubSpot without overwriting Sales-owned records or first-touch UTMs. 51 unseen messages on `gpt-4o-mini` (leak-free rubric: 0/27 false Sales alerts, 11/24 to Sales, 4 review, 9 lost in nurture), 5/5 live HubSpot v3 E2E (`--cleanup`), plus 86-record opening-draft QA (60/60 zero non-sales leaks; 10/11 unseen drafts pass). |
| **Lifecycle email & consent** | **[Klaviyo Lifecycle Lab](https://github.com/errer441122/klaviyo-lifecycle-lab)** · [live page](https://errer441122.github.io/klaviyo-lifecycle-lab/?lang=en) | Welcome (double opt-in), abandoned cart and win-back flows sent for real on a Shopify dev store, plus browser-runnable pre-send QA, consent-gated lifecycle sync and repeat-timing tools (56 tests). One test subscriber, no sales: proves the mechanism, not commercial results. |

---

## AI Search (GEO / AEO) & Marketing Analytics

| Focus | Project | What it covers |
| --- | --- | --- |
| **AI search visibility (GEO / AEO)** | **[AI Visibility Audit](https://github.com/errer441122/ai-visibility-audit-geo)** · [live page](https://errer441122.github.io/ai-visibility-audit-geo/?lang=en) | Open, zero-dependency Python GEO toolkit: live RFC 9309 `robots.txt` & `/llms.txt` auditor (5-brand SaaS benchmark), Nginx/Cloudflare server-log parser for 18 AI crawlers, and multi-run + paraphrase visibility runner with auditable raw JSON outputs. Archived run (8 Dec 2026) with web search required: 16 answers from `gpt-4o-mini`, 107 citations; Notion named in 7 of 14 non-branded answers (14 of 14 when the model answered from memory). |
| **Retail RFM, cohorts & CLV** | **[Digital Campaign Performance](https://github.com/errer441122/digital-campaign-performance-dashboard)** · [interactive report](https://errer441122.github.io/digital-campaign-performance-dashboard/) | Order-level CRM retention, RFM segmentation, cohorts and historical CLV on 36,694 net UCI Online Retail II orders (5,864 customers; £472k same-day cancellations removed; DuckDB/pandas cross-checked, 17 tests). *Legacy repo URL kept for CV links; no ad-campaign spend data.* |
| **Customer experience drivers** | **[E-Commerce CX Analytics](https://github.com/errer441122/ecommerce-cx-analytics)** | Statistical driver analysis on 95,639 real Olist e-commerce reviews (Wilson CI, full `>= 400` state/category coverage, negation-aware lexicon, ridge logistic regression cross-checked with `statsmodels`, 10 tests). |

> *Repository structure:* the 6 core B2B operations and automation projects are pinned below; the 3 GEO and real-data analytics repositories remain public in their own dedicated repos with cross-links.

---

## Platforms & Operational Toolkit

- **Event & Marketing Operations:** Trade-Show & Open-Day Desk Operations, Post-Event Lead Handoff, B2B Campaign-to-ERP Reconciliation (Excel, no macros), SOP & Checklist design
- **Workflow Automation & AI Ops:** n8n (importable JSON workflows, error-trigger observability, webhook & form orchestration), Structured LLM Prompts & JSON Output Contracts, Human-in-the-Loop gates (AI holds or drafts, never auto-sends)
- **CRM, Consent & Deliverability:** HubSpot (Contacts, Properties, Field Ownership, First/Last-Touch UTMs), GDPR Consent & Suppression Logic, DNS Authentication (SPF, DKIM, DMARC), Klaviyo & Shopify, Slack alerting
- **AI Search (GEO / AEO) & Analytics:** `robots.txt` AI-crawler governance, server-log AI-bot parsing, multi-run visibility auditing, Python/DuckDB/pandas analytics, GA4, Google Search Console

---

## Operating Principles

1. **Design for dirty data and failure, not the happy path.** Every project tests the real breakpoints of its process: broken dates, duplicates, VAT/domain mismatches, conflicting consents across tools, Sales-owned records, unreachable websites, low AI confidence or missing exports.
2. **Fixed rules first, AI only for judgment, humans for the final call.** Deterministic checks run in Excel formulas or plain code; AI reads unstructured text only where fixed rules stop, and can never auto-approve an email send or overwrite Sales data.
3. **State clearly what is real and what is simulated.** Real: live DNS checks on 23 real domains, live HTTPS `robots.txt` benchmarks across 5 SaaS sites, real public UCI & Olist datasets, 5 lead-router scenarios against a real HubSpot test account, an archived OpenAI visibility run (16 answers), and Klaviyo/Shopify/DNS field notes. Simulated (and explicitly labelled): the event workbooks (26 post-event cases / 62 desk checks), B2B attribution (60 dirty cases / 368 checks), B2B pre-send gate (48 dirty cases / 48,000 random recipients), and lead router (30 benchmark cases; the 5 end-to-end messages are invented). Every repository documents its limits.

---

## Contact

[LinkedIn](https://www.linkedin.com/in/riccardo-capanna-039a43415/)
