# ShopFloor Audit

**K-Dub Hacks 2026 · Manufacturing AI (FEWA Group) · Track B: Audit-Ready, Faster.** AI-assisted ISO 9001 readiness
for a 45-person manufacturer, built from its own messy, partly French data room, with a quality professional making
every call. Built solo by Jacob Smith with Claude Code and the CODITECT framework, as a case study.

> Know where you stand, practise audit day, and know who does what next.

**Live demo:** https://shopfloor-audit.fly.dev

Judges: press **Demo admin** on the sign-in page (one click, no password). Demo sessions can do everything except
change the AI key or the privacy rules. Set the secret `SFR_DEMO_BUTTONS=0` to turn the button off after judging.

## What it does

| Area | What you get | AI or rules |
|---|---|---|
| Evidence room | Every file and website page gets an ID, type, language, date and standing (current / superseded / draft / expired / irrelevant) | Local extraction (PDF, DOCX, XLSX, CSV, EML, EDI, OCR in English and French); catalog by AI |
| Living evidence | Overdue calibrations, a never-calibrated CMM, expired or missing supplier certificates, unapproved suppliers on BOMs, lapsed welder tickets, a double-paid invoice, all re-checked against today's date | Rules only, no AI |
| ISO 9001 readiness | Clauses 4 to 10: met / partly / missing, evidence for and against, auditor questions, a prioritized action plan | AI, every quote checked |
| Gap to action | Drafts of missing procedures, forms and records, pre-filled from Avonbrook's records, downloadable as Word | AI, with [TO CONFIRM] blanks for a person |
| Audit rehearsal | The auditor asks, a staff member types the answer they'd give on the day. The AI checks it against that clause's records: accepted, "show me the record", or a finding (minor / major) with the finding statement, the records that prove it, a coaching tip, and the auditor's follow-up question to answer next | AI, every quote checked |
| Coach | Each person's next steps in plain language, ordered by what unblocks the most for the least work, with the arithmetic: 111 days of work left, 93 days to Stage 1, and the Quality Coordinator carrying 54% of it (4.6 days a week). Tick a task and your name goes on it | Rules over the approved action plan |
| Beyond ISO 9001 | How much of the evidence carries over to ISO 14001, ISO 45001, IATF 16949 and AS9100D, how ready that shared part is, what each standard adds (our own summaries), and what Avonbrook already has on file for it | Rules + search |
| Contradictions | Where documents disagree with each other or with the website: certificates listed as valid but expired, "all gauges calibrated" against an overdue register, a welding certificate narrower than the website claims | AI, every quote checked |
| Ask the evidence | Plain-language questions answered with cited quotes, across English, French and Spanish documents | Multilingual search + AI |
| Phone scanner | Photograph a certificate or packing slip at `/scan.html`: OCR, filed in the evidence room, rules re-run at once, AI triage says which red tags it could clear or raise | OCR + rules + AI |
| Internal MCP (stdio) | Avonbrook's own agents: evidence search, documents (withheld refused), live alerts, readiness, Ask | Rules + AI |

## Architecture

```mermaid
flowchart LR
  A[Company folder<br/>+ website] --> B[Local extraction<br/>PDF, Word, Excel, email, EDI,<br/>tesseract OCR eng+fra]
  P[Phone scanner] --> B
  B --> C{Privacy filter}
  C -- withheld --> X[(never sent)]
  C --> D[Evidence corpus<br/>stable IDs D001...]
  D --> R[Rules engine<br/>dates, money, BOM math]
  D --> E[Evidence packs<br/>~40k characters each,<br/>one per clause group or theme]
  E --> M[AI model<br/>parallel requests]
  M --> Q[Quote checker<br/>every quote matched<br/>against the source]
  R --> H[Human review<br/>approve / needs info / reject]
  Q --> H
  H --> U[Web app]
  H --> CP[Customer portal]
  H --> PP[Public passport QR]
  H --> MCP[MCP server]
```

**How it plugs into a headless CMS like Payload.** The company's files stay in a folder it controls (local disk,
a NAS or its own cloud bucket); this app is an index and an API on top, never a copy. Each catalog `doc_type` maps
to a Payload collection (Invoices, MillCertificates, SupplierCertificates, BOMs, Procedures…), and every extracted
value keeps `source` (doc ID + exact quote), `verified` (the quote check) and `approved_by` (the human review),
which is exactly what `data/store/reviews.json` holds today. The MCP server would then query Payload's REST or
GraphQL API instead of the JSON store, with the same tools and the same "published data only" rule for buyers.

```mermaid
flowchart LR
  F[(Company-owned folder<br/>or bucket)] --> S[ShopFloor Ready<br/>extract, check, review]
  S -- "values + source + verified + approved_by" --> P[Payload CMS<br/>collections per doc type]
  P --> M[MCP server / REST API]
  M --> AG[Buyer's or auditor's AI agent]
```

**Trade-offs we made**
- **Small evidence packs instead of one huge prompt.** The event model is slow on long prompts, so each ISO clause group, contradiction theme and supplier group gets its own pack of about 40k characters, sent in parallel. A whole contradiction pass takes about 90 seconds instead of timing out after 20 minutes. Results are cached per pack, so a failed piece re-runs alone.
- **Rules for anything with a date or a dollar amount.** The AI never decides whether a certificate is expired or what the regional value content is. Code does, every time.
- **Multilingual retrieval.** Questions are expanded with French and Spanish terms (cast → coulée, certificate → certificat, supplier → fournisseur) so the French mill certificate is found for an English question.
- **Quote checking instead of trusting the model.** Every quote is matched against the original text: ✓ found, ≈ mostly, ? not found.
- **Unproven counts against you.** An input with no origin proof is non-originating until a person says otherwise.

## Models and services

| What | Used for |
|---|---|
| **GLM-5.3 on Spur Compute** (`spur-glm-5-3`, hosted in Canada, no data retention), OpenAI-compatible API | All AI analyses in the live demo, using the event's credits. About US$0.50 of credits for the whole data room |
| **Anthropic Claude** (optional) | Same code path with structured outputs and prompt caching; switch by pasting an Anthropic key in Data control |
| tesseract OCR (English + French) | Scans and phone photos |
| FastAPI, plain JavaScript (no build step) | Server and web app |
| Fly.io (Toronto region, persistent volume) | Hosting |
| MCP Python SDK | The agent front door |

## How the company stays in control

- Files stay in the company's folder (`data/avonbrook-raw/`); the app is an index on top.
- **Privacy rules run before any AI call.** Files named `DO_NOT_SHARE`, HR exports, or files with home phones and birth dates are withheld automatically; a reviewer can block or allow any file.
- **Egress log.** Every AI call records when, why, which files and how many tokens.
- **A person decides.** Every clause, contradiction, HS code, passport field and customer statement has Approve / Needs info / Reject, with a name and time, saved in `data/store/reviews.json`.
- **Customers see only what is published.** A customer account is blocked from every page and API except its own portal.
- Nothing is a legal or customs determination; the auditor still certifies and the broker still rules.

## Rule-based sentinels (no AI)

Run on every document, every time, against today's date (`app/sentinel.py`):

- **Expiry sentinel** reads certificates and letters in English, French and Spanish ("Valid To", "Date d'expiration", "est échu depuis le…", "vigencia hasta").
- **Register vs source** catches a register that says "valid" while the supplier's own certificate says expired.
- **Training sentinel** finds lapsed welder tickets (critical when the notes tie the person to a product), expiring qualifications and missing orientation records.
- **Revision sentinel** groups versions of one document and flags exports built on an outdated revision.
- **Payables sentinel** flags the same invoice entered or paid twice.

## MCP front doors for agents

**Avonbrook's own agents, or an auditor's (stdio, on the company's machine):**

```bash
claude mcp add avonbrook -- "$PWD/.venv/bin/python" -m app.mcp_server
```

Tools: `search_evidence`, `get_document` (withheld files refused), `live_alerts`, `cusma_content`,
`product_passport` (approved public fields only), `iso_readiness_summary`, `ask_avonbrook`.
Every call is logged in `data/store/access_log.jsonl` and shown in the Data control tab.

## Run it

```bash
cd shopfloor-audit
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
cp .env.example .env        # add SFR_API_KEY (Spur or another OpenAI-compatible gateway) or an Anthropic key
# put the Avonbrook data room in data/avonbrook-raw/
.venv/bin/python -m app.corpus          # extract the files and crawl the website
.venv/bin/python -m app.run_all         # run every AI analysis once (cached afterwards)
.venv/bin/uvicorn app.server:app --port 8077
```

Open http://localhost:8077. Requires `tesseract` (with the French language pack) for OCR. With no passwords set,
the local app opens without a sign-in.

**Deploy (Fly.io):** `fly deploy --app shopfloor-audit --ha=false`. Secrets: `SFR_PROVIDER`, `SFR_API_KEY`,
`SFR_BASE_URL`, `SFR_MODEL` and `SFR_PASSWORD` (admin).

**Companion app:** the trade side (CUSMA content, product passport, customer portal) is a separate application,
ShopFloor Trade, built on the same evidence core.

## What we'd build next

- **Keep the evidence fresh:** agents that watch the inbox and supplier portals, re-check certificates as they arrive, and close red tags with a person's approval.
- **More standards from the same evidence:** map the clause evidence to ISO 14001, ISO 45001 and IATF 16949, so one record serves several audits.
- **The auditor's view:** a read-only sign-in for the registrar, so Stage 1 document review happens in the app with every record one click away.
- **Structured records:** each document type becomes a collection (invoices, mill certificates, supplier certificates, BOMs) where every value keeps its source, confidence and verified flag.
- **Audit day mode:** the mock auditor runs a full sampled audit trail on a tablet, pulling records live.

All Avonbrook data is fictitious (K-Dub Hacks 2026) and is not included in this repository.
