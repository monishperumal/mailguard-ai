# MailGuard AI — Universal Spam Email Classifier Agent

A universal, client-side AI agent web application that classifies emails from any provider through a transparent **5-stage spam identification pipeline** and isolates detected spam into a dedicated **Spam Quarantine** folder.

## Features

1. **Common 5-Stage Spam Identification Pipeline**
   - **Stage 1 — Ingest & Normalize:** Normalizes raw RFC-822/`.eml`/HTML/plain-text messages, detects hidden zero-width characters, and extracts tokens, links, and attachments.
   - **Stage 2 — Header & Sender Authentication:** Checks display-name brand spoofing, `From` vs `Reply-To`/`Return-Path` mismatches (including custom-domain-to-freemail redirects), SPF/DKIM/DMARC authentication, high-risk TLDs, disposable address patterns, and user allow/block lists.
   - **Stage 3 — Content & NLP (Naive Bayes + Heuristics):** Runs a Multinomial Naive Bayes statistical classifier (with live **online retraining** when you mark emails as Spam or Not Spam) alongside threat-phrase detection (`Phishing`, `Financial Scam`, `Lottery/Prize`, `Malware/Attachment`, `Bulk Promo`), urgency pressure cues, obfuscated spellings (`fr3e`, `cl1ck`, `p@ypal`), caps/exclamation spikes, and monetary lures.
   - **Stage 4 — URL & Attachment Inspection:** Detects raw IP URLs, `@` obfuscation, anchor-text mismatches, lookalike phishing domains (`paypa1`, `app1e`), URL shorteners, high-risk TLDs, executable/script attachments, macro-enabled docs, double-extension disguises (`.pdf.exe`), and suspicious invoice archives.
   - **Stage 5 — AI Agent Decision & Routing:** Computes a weighted `0–100` risk score with confidence and routes every message to **Spam Quarantine**, **Suspicious Review**, or **Clean Inbox** with a full step-by-step reasoning trace.

2. **Universal Email Provider Support**
   - Supports **Gmail**, **Outlook / 365**, **Apple Mail**, **Yahoo Mail**, **Proton Mail**, **Thunderbird**, **Zoho Mail**, and **Generic IMAP / Plain Text**.
   - Four input modes in **Scan Email**: Raw `.eml` / Source Paste, Structured Form, Drag-and-Drop File Upload (`.eml`, `.txt`, `.msg`, `.mbox`), and Batch Multi-Email Scan (`---` separated).

3. **Separate Spam Quarantine Folder**
   - Detected spam is strictly isolated in **Spam Quarantine** (separate from **Clean Inbox** and **Suspicious Review**) with live badge counts.
   - External links are defanged (`hxxps://`) by default for safe inspection, and flagged phrases are highlighted directly inside the message body.
   - Search, filter by category/provider, sort by risk score, inspect the 5-stage AI Agent trace, restore false positives (**Not Spam → Inbox** to retrain the model), block sender domains, export spam to **CSV / JSON**, or bulk empty spam.

4. **Interactive AI Agent Assistant**
   - Built-in chat assistant backed by your live mailbox state and classification engine: list quarantined spam, explain why a threat was flagged, filter phishing or malware emails, manage block/allow lists, or analyze pasted emails inline.

## Usage

Open `index.html` in any modern web browser (no backend server required; all processing stays local in your browser and persists via `localStorage`).
