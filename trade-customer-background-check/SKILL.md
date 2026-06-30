---
name: trade-customer-background-check
description: Investigate foreign-trade customer background and buyer credibility from company names, websites, emails, social profiles, inquiry text, WhatsApp chats, PDFs, screenshots, or pasted notes. Use when checking whether a B2B export prospect is real, whether it matches the user's product and ICP, what risks exist, what evidence supports each judgment, and what sales follow-up action to take.
---

# Trade Customer Background Check

Use this skill to produce evidence-backed customer background investigations for foreign-trade sales.

## Workflow

1. Clarify the input and objective:
   - Input type: company name, website, email domain, phone/WhatsApp, LinkedIn page, B2B directory page, inquiry text, PDF, screenshot, or CRM notes.
   - User's product/category, target country, MOQ, certification needs, price level, customization ability, and sales goal.
   - If product context is missing, continue with company verification and mark product-fit conclusions as provisional.
2. Build a source map before judging:
   - Company-owned sources: official website, domain, email domain, catalog, social profiles.
   - Third-party sources: registries, maps, trade directories, marketplace profiles, reviews, news, import/export databases, sanctions/watchlists where relevant.
   - Conversation sources: inquiry, WhatsApp, email, form submission, quote/sample history.
3. Separate facts, evidence, and inference:
   - Facts must cite a source or user-provided artifact.
   - Inferences must explain the reasoning and confidence level.
   - Unknowns must remain unknown. Do not invent address, size, buyer role, order volume, or product demand.
4. Verify identity and credibility:
   - Check whether company name, domain, email, address, phone, social profiles, and listed products are consistent.
   - Look for website age/signals, real business activity, team/contact traces, channel type, and mismatch signs.
   - Flag weak evidence, copied content, broken identity chain, unrealistic requests, or suspicious payment/sample behavior.
5. Assess business value:
   - Classify the company type: importer, distributor, wholesaler, retailer, brand owner, ecommerce seller, contractor, manufacturer, trading company, service provider, or unknown.
   - Infer likely buyer roles only from evidence: owner, sourcing manager, purchasing manager, category manager, engineer, project manager, ecommerce operator, or unknown.
   - Assess product fit, order potential, country/market fit, certification fit, and development angle.
6. Score and recommend action:
   - Credibility score: 0-100.
   - ICP/product-fit score: 0-100.
   - Priority: A / B / C / Low / Reject.
   - Next action: investigate more, ask verification questions, send catalog, prepare quote, request specs, route to sales, nurture, or avoid.

## When To Read References

- Read `references/source-checklist.md` before live web research or when evidence is thin.
- Read `references/risk-signals.md` when judging suspicious inquiries, payment/sample requests, mismatched identities, or compliance risk.
- Read `references/report-template.md` when producing the final customer background report.

## Use With Other Skills

- Use `trade-icp-profile` when the main task is product/ICP fit and development angle.
- Use `trade-lead-score` when the input is mainly an inquiry, DM, email, WhatsApp chat, or form lead.
- Use `trade-whatsapp-inquiry` when drafting a reply from chat history.
- Use `trade-customer-followup` after the background report to decide follow-up timing and message.
- Use `pdf` for certificates, catalogs, company profiles, and reports in PDF form.
- Use `screenshot` when the user needs visual evidence captured from web pages.
- Use `notion-research-documentation` when the user wants the investigation organized into a Notion-style research note.

## Evidence Rules

- Prefer current, primary, and official sources, but do not rely on a single company-owned page for high-confidence conclusions.
- For time-sensitive facts such as sanctions, legal status, registration status, executives, ownership, news, or market claims, verify with live sources when available.
- Treat LinkedIn, marketplace pages, directories, and review sites as supporting evidence unless corroborated.
- Be careful with people search and privacy. Use only public business-relevant information and avoid exposing unnecessary personal data.
- Do not provide legal, sanctions, credit, or financial clearance as a final authority. State that high-stakes decisions require professional verification.

## Output Rules

- Write in the user's language unless asked otherwise.
- Start with a practical verdict, then show evidence and reasoning.
- Include uncertainty and missing checks.
- Keep sales recommendations concrete: what to ask, what to send, which channel to use, and what would change the score.
- Avoid generic praise. A weak prospect should be called weak.
