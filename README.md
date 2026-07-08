**SafeCase**

### AI-powered document anonymization for consulting firms.
### Confidentiality-first. Audit-ready. Built for the documents you can't afford to leak.

---

Professional service providers and their several consultants spend 4–8 hours manually (or semi-manually) anonymizing a single engagement report before it can be used as a case study. SafeCase does it in under 5 minutes — without ever exposing client data to a public AI.

---

## The Problem

Every consulting firm sits on a goldmine of past work — hundreds of project documents, strategy decks, engagement reports, and final deliverables accumulated over years of client engagements.

These documents prove capability. They inform new pitches. They train new analysts. They are, in many ways, a firm's most valuable institutional memory.

**But they can't be used as-is.**

Every document is laced with information legally protected under NDAs and data privacy regulation: client company names, leadership names, financial figures, proprietary strategies, brand logos, addresses, and contact details. Sharing or publishing them in original form is a legal liability — not a choice.

**The current workaround is manual anonymization** — a consultant reads every page and replaces sensitive entities one by one. For a 200-page engagement report, this takes 4–8 hours of focused senior-level time. It is slow, expensive, inconsistent, and entirely unscalable across a firm's document library.

**The obvious shortcut doesn't work either.**

Uploading client documents to public AI tools — ChatGPT, Gemini, Claude.ai — is explicitly off-limits at most firms. Consumer AI interfaces may use uploaded content for model improvement. This violates NDA terms, creates compliance exposure, and leaves an audit trail no legal team wants to explain. Most firms have written policies prohibiting it.

**The result: a critical business process stuck in the past, being done by hand.**

There are two documents that should exist after every closed client engagement:
1. The original — locked, confidential, NDA-protected
2. The sanitized version — safe to reference, safe to share internally, safe to build on

Today, most firms only ever have the first one.

SafeCase creates the second.

---

## Who This Is For

**Primary User — The Consulting Manager or Senior Associate**

Someone who has just closed a client engagement and is preparing documentation for future internal reference. They have a 150–300 page project report. They need it anonymized before it can be filed in the firm's knowledge base, shared with new team members, or adapted as a capability case study. They are not a developer. They need this done today — not in three days.

**Secondary User — Knowledge Management or Compliance Lead**

Someone responsible for ensuring client confidentiality across all archived documents firm-wide. They need a standardized, repeatable, auditable process — not ad hoc manual work by individual consultants using inconsistent naming conventions.

---

## What SafeCase Produces

Upload one document. Get two outputs.

### Output 1 — The Anonymized Document

An identical copy of the original — same structure, same formatting, same flow — with every sensitive entity replaced by a consistent, meaningful placeholder.

| Original Value | Replaced With | Entity Type |
|---|---|---|
| Infosys Limited | `company_001` | Company Name |
| Rajesh Mehta | `person_001` | Person Name |
| Priya Sharma | `person_002` | Person Name |
| [Infosys logo image] | `logo_001` | Company Logo |
| +91 98765 43210 | `phone_001` | Phone Number |
| rajesh.mehta@infosys.com | `email_001` | Email Address |
| 14th Floor, RMZ Ecoworld, Bengaluru | `address_001` | Address |
| www.infosys.com/project-x | `url_001` | Website/URL |
| InfraCloud Technologies | `company_002` | Company Name |

**Entity placeholders are consistent across the entire document** — the same entity always receives the same placeholder, regardless of how many times it appears or how it is referred to across 500 pages.

---

### Output 2 — The Audit Trail (Excel)

A structured mapping file that records exactly what was replaced by what — and how often.

| File Name | Original Term | Anonymized Term | Occurrences | Entity Type |
|---|---|---|---|---|
| project_alpha_report.pdf | Infosys Limited | company_001 | 47 | Company Name |
| project_alpha_report.pdf | Rajesh Mehta | person_001 | 12 | Person Name |
| project_alpha_report.pdf | Priya Sharma | person_002 | 8 | Person Name |
| project_alpha_report.pdf | [Logo] | logo_001 | 3 | Company Logo |
| project_alpha_report.pdf | +91 98765 43210 | phone_001 | 2 | Phone Number |
| project_alpha_report.pdf | 14th Floor, RMZ Ecoworld | address_001 | 5 | Address |
| project_alpha_report.pdf | InfraCloud Technologies | company_002 | 19 | Company Name |

This mapping file stays with the firm — stored securely, access-controlled, never uploaded externally. It is the key to the anonymization: authorized personnel can reverse the process when needed. Compliance teams can audit exactly what was changed and why.

---

## The Confidentiality Architecture

This is the most important design decision in SafeCase — and the one that makes it legally safe for consulting use.

Most AI-based document tools have a fundamental problem: they process documents through consumer interfaces that may retain data, log inputs, or use content for model improvement. For NDA-bound client documents, this is a hard no.

SafeCase is built differently, from the ground up.

**1. Enterprise API — not consumer interfaces**
SafeCase calls LLM providers through their enterprise API tier. Enterprise API agreements explicitly exclude user data from model training. Your client's data is processed and returned — it is not stored, reviewed, or learned from. This is a contractual guarantee from the provider, not an assumption.

**2. Stateless processing**
Raw document content is never written to a database. Documents are processed in memory and discarded immediately after anonymization. Nothing sensitive persists on any server.

**3. Local LLM option (coming in V2)**
For firms requiring complete air-gap security — where no data may leave internal infrastructure — SafeCase will support local LLM inference via Ollama. The document never leaves the firm's own machine.

**4. You own the mapping**
The audit trail Excel is generated locally and delivered directly to the user. It is never uploaded, stored externally, or shared with any third party.

**5. No account required for data**
SafeCase does not require documents to be associated with user accounts or stored in any cloud environment. Process and download. That's it.

---

## How It Works

```
User Uploads Document (PDF / DOCX)
             ↓
  Text Extraction + Image Detection
       (PyMuPDF / python-docx)
             ↓
  Pass 1 — Rule-Based PII Detection
     (Microsoft Presidio — fast, free,
    catches phones / emails / IDs / dates)
             ↓
  Pass 2 — Context-Aware Entity Detection
     (LLM API — catches company names,
    person names, brands, indirect references)
             ↓
   Entity Registry Lookup
  (Has this entity appeared before
   in this document? Use existing
   placeholder. If new, assign next.)
             ↓
  Replace All Instances Consistently
             ↓
   Generate Anonymized Document
        +
   Generate Excel Audit Trail
             ↓
        User Downloads Both
```

**Why a two-pass approach?**

Processing a 500-page document entirely through an LLM would cost approximately ₹3,000–4,000 per document. Presidio handles all rule-detectable PII first — phone numbers, email addresses, standard date formats, numeric identifiers — cheaply and fast, without any API call. The LLM only processes what rules cannot determine: contextual company names, leadership titles, brand references, indirect identifiers. This brings processing cost to under ₹250 per document — a 12x cost reduction with no quality loss.

---

## Tech Stack & Decisions

| Tool | Role | Why This Choice |
|---|---|---|
| **Python** | Core language | Richest AI/NLP ecosystem; all key libraries (Presidio, PyMuPDF, OpenPyXL) are Python-native |
| **Streamlit** | UI | Target user is a non-technical consultant, not a developer. Clean upload → download interface is all they need. A React frontend would be over-engineering at this stage. |
| **Microsoft Presidio** | Pass 1 PII detection | Purpose-built for PII, fully open-source, runs locally, zero API cost. Reduces LLM dependency significantly. |
| **Claude API (Anthropic)** | Pass 2 context-aware NER | Best-in-class instruction following for nuanced entity detection — handles indirect references, partial names, and contextual company mentions that rule-based systems miss. |
| **PyMuPDF** | PDF parsing | Handles complex multi-column layouts common in consulting strategy decks; preserves structure better than simpler parsers. |
| **OpenPyXL** | Excel output | Generates the formatted audit trail mapping file with proper column types, headers, and sorting. |
| **Langfuse** | Observability | Every LLM call is logged — token count, latency, entities detected, cost per run. Without this, there's no way to understand cost at scale or track detection quality over time. |
| **Python-dotenv** | Secret management | API keys never hardcoded. `.env.example` included so any team member can onboard without credentials being exposed in the repo. |

---

## Observability & Cost Metrics

SafeCase instruments every LLM call via **Langfuse**, enabling measurement of what matters for a real product decision:

| Metric | What It Tells You | Target |
|---|---|---|
| **Cost per document** | Is this viable to offer as a service? | Under ₹250 per document |
| **Presidio catch rate** | What % of PII does the rule layer catch before hitting the LLM? | >60% — higher means lower cost |
| **LLM detection rate** | What % of entities does the LLM catch that Presidio missed? | Tracked per entity type |
| **Processing time** | How long does a 200-page document take end to end? | Under 5 minutes |
| **Miss rate** | How often does the combined system fail to catch a PII instance? | Tracked via manual spot-checks |

These metrics directly inform product decisions: if Presidio's catch rate increases over time (by adding more rules), LLM cost per document drops. This is the path to a sustainable per-document or subscription pricing model.

---

## Roadmap

### V1 — MVP *(current build)*
- PDF input support
- Text-based PII detection: company names, person names, phone numbers, email addresses, addresses, URLs
- Consistent placeholder naming across entire document
- Excel audit trail output (original term → anonymized term → occurrences → entity type)
- Streamlit upload/download UI
- Langfuse observability active

### V2 — Next
- DOCX and PPTX format support
- Logo and embedded image detection — replaced with `logo_001` text placeholder
- Multi-file consistency — same client entity receives the same placeholder across multiple documents from the same engagement folder
- Local LLM option via Ollama for fully air-gapped processing

### V3 — Future
- N8N workflow integration — drop file in Google Drive, receive anonymized output automatically, no UI required
- Reverse mapping — authorized users can de-anonymize using the audit trail key file
- Team access with role-based permissions (processor vs. reviewer vs. admin)
- Batch processing — upload an entire engagement folder, receive all outputs at once
- On-premise deployment guide for enterprise self-hosting

---

## Project Structure

```
safecase.tk/
│
├── README.md                   ← you are here
├── app.py                      ← Streamlit UI entry point
├── requirements.txt
├── .env.example                ← API key template (never commit .env)
│
├── src/
│   ├── extractor.py            ← PDF/DOCX text + image extraction
│   ├── detector.py             ← Presidio pass 1 + LLM pass 2
│   ├── registry.py             ← Entity consistency manager
│   ├── anonymizer.py           ← Replacement engine
│   └── exporter.py             ← Anonymized doc + Excel audit trail generator
│
├── docs/
│   ├── PRD.md                  ← Product Requirements Document
│   └── architecture.md         ← System design decisions
│
└── demo/
    ├── sample_input_preview.png
    └── sample_output_preview.png
```

---

## How to Run

```bash
# 1. Clone the repository
git clone https://github.com/tanmoykoner/safecase.tk
cd safecase.tk

# 2. Install dependencies
pip install -r requirements.txt

# 3. Configure your API key
cp .env.example .env
# Open .env and add your ANTHROPIC_API_KEY

# 4. Launch
streamlit run app.py
```

The app opens in your browser. Upload a PDF. Click Anonymize. Download your two output files.

---

## Built By

**Tanmoy Koner**
(Aspiring Product Manager)

[LinkedIn](https://www.linkedin.com/in/tanmoy-g-koner/) · [Portfolio](https://nextleap.app/portfolio/tanmoy-koner)

---

SafeCase was built to solve a problem I watched play out firsthand across enterprise consulting engagements — where valuable project knowledge sits locked inside NDA-protected documents because no team has the time or tooling to sanitize it properly. Every anonymization task I saw was done manually, inconsistently, and expensively. The process was begging for a product.

This is that product.

*SafeCase processes documents via enterprise LLM APIs that contractually exclude user data from model training. No document content is stored on any server. The audit trail is generated and delivered locally. Built for confidentiality from the ground up.*
