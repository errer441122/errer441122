🇬🇧 [Read in English](https://github.com/errer441122)

# Riccardo Capanna

Laureando in Digital Marketing (Digital Marketing BSc · 24ORE Business School · laurea maggio 2027), con focus su **Marketing Operations ed Eventi B2B, gestione del CRM, automazione dei processi con l'AI (n8n) e visibilità nelle ricerche AI (GEO / AEO)**.

Strumenti come n8n, HubSpot o controlli DNS oggi sono diffusi: il filo conduttore di questi progetti è la **logica operativa del B2B italiano** — incrocio per partita IVA e dominio tra CRM e ordini ERP, passaggio lead da fiere ed eventi ai commerciali, e consensi GDPR in conflitto tra file diversi. Prima le regole fisse (Excel senza macro o codice deterministico), l'AI solo dove serve leggere testo libero, e audit reali quando ci sono dati pubblici.

---

## Progetti principali — Operazioni B2B e Automazione (in evidenza)

Ogni progetto porta prima alla pagina in italiano (quando presente), poi al codice.

| Ambito | Progetto | Cosa risolve |
| --- | --- | --- |
| **Operazioni fiere ed eventi B2B** | **[Agenda stand e follow-up eventi B2B](https://github.com/errer441122/eventi-b2b-agenda-e-follow-up)** | Due fogli Excel senza macro per fiere e open day: spostare le visite allo stand senza perdere la prenotazione originale (62 controlli) e dividere 26 pratiche post-evento tra Vendite, Eventi, Verifica CRM ed Esclusi. |
| **Attribuzione dalla campagna all'ordine** | **[B2B Campaign-to-Order Reconciliation](https://errer441122.github.io/b2b-campaign-erp-reconciliation/?lang=it)** · [codice](https://github.com/errer441122/b2b-campaign-erp-reconciliation) | Foglio Excel senza macro che incrocia lead delle campagne, contatti del CRM e ordini del gestionale con 8 regole fisse (partita IVA o dominio, note di credito, clienti già attivi o nuovi, finestra di 180 giorni) e passa i casi dubbi a una persona indicata per nome. 60 casi sporchi, 368 controlli. |
| **Controllo prima degli invii B2B, con AI** | **[B2B Pre-Send Hold & Triage](https://errer441122.github.io/b2b-presend-suppression-gate/?lang=it)** · [codice](https://github.com/errer441122/b2b-presend-suppression-gate) | Incrocia destinatari, consensi, ticket dell'assistenza e ordini ERP prima di un invio B2B; ferma tutta l'azienda per P.IVA o dominio. L'AI smista solo i ticket senza categoria (tipo, reparto, urgenza, prova testuale) e può fermare, mai far passare. 92 test + 48.000 destinatari casuali; verifica su 30 ticket con `gpt-4o-mini` (reparto 28/30, urgenza 28/30), eseguito in n8n 2.48.7. |
| **Recapito delle email e DNS** | **[Sender Domain Health](https://errer441122.github.io/sender-domain-health/?lang=it)** · [codice](https://github.com/errer441122/sender-domain-health) | Controlla SPF, DKIM e DMARC dal DNS pubblico e avvisa quando cambiano. Niente AI. Eseguito su 23 domini reali (7 aziende B2B italiane su 20 tengono DMARC solo in monitoraggio). |
| **Smistamento lead e pulizia del CRM** | **[AI Inbound Lead Router](https://errer441122.github.io/ai-inbound-lead-router/?lang=it)** · [codice](https://github.com/errer441122/ai-inbound-lead-router) | Valuta con l'AI i contatti in arrivo e li smista in HubSpot senza sovrascrivere i contatti già seguiti dai venditori né gli UTM di primo contatto. 51 messaggi mai visti su `gpt-4o-mini` (rubrica pulita: 0/27 falsi allarmi Sales, 11/24 a Sales, 4 revisione, 9 persi in nurture), 5/5 scenari live su HubSpot v3 (`--cleanup`) e QA bozze su 86 record (60/60 zero leak; 10/11 bozze unseen ok). |
| **Email del ciclo di vita e consenso** | **[Klaviyo Lifecycle Lab](https://errer441122.github.io/klaviyo-lifecycle-lab/?lang=it)** · [codice](https://github.com/errer441122/klaviyo-lifecycle-lab) | Flussi di benvenuto (con doppio consenso), carrello abbandonato e riattivazione inviati davvero da un negozio Shopify di prova, più strumenti nel browser per il controllo prima dell'invio, le fasi del cliente legate al consenso e i tempi del secondo ordine (56 test). Un iscritto di prova, nessuna vendita: dimostra il meccanismo, non risultati commerciali. |

---

## Ricerca AI (GEO / AEO) e Marketing Analytics

| Ambito | Progetto | Cosa copre |
| --- | --- | --- |
| **Visibilità nelle ricerche AI (GEO / AEO)** | **[AI Visibility Audit](https://errer441122.github.io/ai-visibility-audit-geo/?lang=it)** · [codice](https://github.com/errer441122/ai-visibility-audit-geo) | Toolkit Python aperto senza dipendenze: audit live RFC 9309 di `robots.txt` e `/llms.txt` (benchmark su 5 SaaS reali), parser log server Nginx/Cloudflare per 18 bot AI e runner multi-run con parafrasi e JSON grezzi verificabili. Audit archiviato (8 dicembre 2026) con ricerca web obbligatoria: 16 risposte di `gpt-4o-mini`, 107 citazioni; Notion nominato in 7 risposte su 14 senza marchio nella domanda (14 su 14 quando il modello rispondeva a memoria). |
| **RFM, coorti e CLV nel retail** | **[Digital Campaign Performance](https://github.com/errer441122/digital-campaign-performance-dashboard)** · [report interattivo](https://errer441122.github.io/digital-campaign-performance-dashboard/) | Retention CRM su ordini, segmentazione RFM, coorti e CLV storico su 36.694 ordini netti UCI Online Retail II (5.864 clienti; rimossi £472k di annullamenti in giornata; verifica DuckDB/pandas, 17 test; in inglese). *Nome repo mantenuto per link sul CV; non contiene dati di campagne adv.* |
| **Driver di customer experience** | **[E-Commerce CX Analytics](https://github.com/errer441122/ecommerce-cx-analytics)** | Analisi statistica su 95.639 recensioni reali Olist (intervalli di Wilson, copertura completa `>= 400` per stati e categorie, lessico sensibile alle negazioni, regressione logistica ridge verificata con `statsmodels`, 10 test; in inglese). |

> *Struttura dei repository:* i 6 progetti principali di operazioni B2B e automazione sono fissati qui sotto; i 3 repository dedicati a GEO e analisi su dati pubblici restano separati e collegati tra loro.

---

## Strumenti e piattaforme

- **Operazioni eventi e marketing:** gestione operativa del desk fiere e open day, passaggio lead post-evento, riconciliazione tra campagne B2B e gestionale (Excel, senza macro), procedure e checklist
- **Automazione dei processi e AI:** n8n (workflow JSON da importare, monitoraggio degli errori, webhook e moduli), prompt strutturati con risposta in JSON, controlli con una persona nel mezzo (l'AI ferma o prepara una bozza, non invia mai da sola)
- **CRM, consensi e recapito email:** HubSpot (contatti, proprietà, campi che spettano ai venditori, UTM di prima e ultima campagna), consensi GDPR e liste di esclusione, autenticazione DNS (SPF, DKIM, DMARC), Klaviyo e Shopify, avvisi su Slack
- **Ricerca AI (GEO / AEO) e analisi:** regole `robots.txt` per i crawler AI, analisi dei log server per bot AI, audit di visibilità multi-run, analisi Python/DuckDB/pandas, GA4, Google Search Console

---

## Come lavoro

1. **Progettare per i dati sporchi e gli errori, non per il caso perfetto.** Ogni progetto mette alla prova i veri punti di rottura del processo: date rotte, doppioni, partite IVA e domini che non coincidono, consensi in conflitto tra programmi diversi, contatti già seguiti dai venditori, siti irraggiungibili, AI poco sicura, export mancanti.
2. **Prima le regole fisse, l'AI solo per giudicare, l'ultima parola a una persona.** I controlli fissi stanno in formule Excel o in codice semplice; l'AI legge testo libero solo dove le regole si fermano, e non può mai approvare un invio né sovrascrivere i dati dei venditori.
3. **Dire chiaramente cosa è reale e cosa è simulato.** Reale: controlli DNS dal vivo su 23 domini reali, benchmark live HTTPS dei `robots.txt` su 5 siti SaaS, dataset pubblici reali UCI e Olist, 5 scenari del lead router su un vero account HubSpot di prova, un audit di visibilità OpenAI archiviato (16 risposte), appunti dal campo su Klaviyo, Shopify e DNS. Simulato (e dichiarato): i fogli per gli eventi (26 pratiche post-evento / 62 controlli desk), l'attribuzione B2B (60 casi sporchi / 368 controlli), il controllo prima degli invii B2B (48 casi sporchi / 48.000 destinatari casuali) e il lead router (30 casi di benchmark; i messaggi dei 5 scenari completi sono inventati). Ogni repository dichiara i propri limiti.

---

## Contatti

[LinkedIn](https://www.linkedin.com/in/riccardo-capanna-039a43415/)
