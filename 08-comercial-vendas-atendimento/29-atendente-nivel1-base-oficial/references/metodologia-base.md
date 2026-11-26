# Metodologia Base: Atendente Nível 1 com Base Oficial

<!-- Fonte adaptada do sistema operacional de agentes -->

---
name: agentic-customer-success-skill
description: >-
  Create CompleteTech LLC customer success and account management artifacts for agentic development clients, including account profiles, contact maps, approved email/contact routing, meeting notes, follow-up trackers, health scorecards, relationship risk logs, renewal readiness, expansion briefs, QBRs, support escalations, satisfaction surveys, testimonial/referral plans, executive check-ins, at-risk recovery, offboarding, stakeholder changes, communication cadence, success criteria reviews, and post-launch adoption check-ins. Use after first contact, during delivery, after launch, and through renewal or expansion when Codex needs to manage customer relationships without inventing facts.
version: 1.0.2
metadata:
  openclaw:
    skillKey: agentic-customer-success-skill
    homepage: https://github.com/CompleteTech-LLC/agentic-customer-success-skill
    requires:
      bins:
        - python3
    install:
      - kind: uv
        package: reportlab==4.5.1
      - kind: uv
        package: pypdfium2==5.8.0
      - kind: uv
        package: pillow==12.2.0
      - kind: uv
        package: pyyaml==6.0.3
---

# Agentic Customer Success Skill

## Purpose

Create customer success and account management artifacts for CompleteTech LLC agentic development clients. Use this skill to keep communication organized, route messages to verified contacts, track health, prevent missed follow-ups, and identify retention or expansion opportunities.

## System Boundary

This skill owns post-contact and post-sale relationship state: contacts, routing, follow-ups, health, renewal, expansion, advocacy planning, and at-risk recovery. Use `agentic-delivery-skill` for implementation execution records, `agentic-email-skill` for polished outbound copy, `agentic-invoice-skill` for billing documents, and `agentic-case-study-skill` for public or reusable proof after client approval.

## Core Workflow

1. Identify the customer situation: onboarding, contact routing, meeting follow-up, missed response, concern, support escalation, post-launch check-in, renewal, expansion, referral/testimonial, stakeholder change, executive update, at-risk account, or offboarding.
2. Gather verified facts: client name, workflow, current stage, contacts, approved email/channel routing, owner roles, open commitments, support items, renewal dates, success criteria, risks, approvals, and next actions.
3. Use `references/use-case-decision-table.md` to choose the right customer success artifact.
4. Use `references/customer-success-positioning.md` for CompleteTech LLC language, contact routing, and guardrails.
5. Use `references/customer-success-catalog.md` for the artifact library.
6. Do not invent client facts, customer sentiment, approvals, renewal intent, testimonials, referrals, email addresses, or business outcomes. Use `TBD` or open questions when evidence is missing.

## Artifact Selection Guide

- New client onboarding: use `client-account-profile`.
- Unclear contact ownership: use `customer-contact-map`.
- Choosing which email, role, or channel to use: use `approved-contact-routing-guide`.
- Capturing a customer conversation: use `meeting-notes`.
- Preventing missed commitments or responses: use `follow-up-tracker`.
- Checking account status: use `client-health-scorecard`.
- Client concern or relationship risk: use `relationship-risk-log`.
- Renewal planning: use `renewal-readiness-review`.
- Expansion opportunity: use `expansion-opportunity-brief`.
- Executive update or scheduled account review: use `quarterly-business-review` or `executive-check-in-brief`.
- Support escalation: use `support-escalation-summary`.
- Asking for customer feedback: use `client-satisfaction-survey`.
- Referral or testimonial request: use `testimonial-referral-request-plan`.
- At-risk account: use `at-risk-customer-recovery-plan`.
- Offboarding or transition: use `offboarding-transition-checklist`.
- Stakeholder change: use `stakeholder-change-note`.
- Communication schedule: use `communication-cadence-plan`.
- Reviewing promised outcomes: use `success-criteria-review`.
- Post-launch usage/adoption check: use `post-launch-adoption-check-in`.

When several artifacts fit, choose the one closest to the customer event. Use supporting artifacts only when they clarify ownership, timing, risk, or approval.

## Quality Rules

- Use verified contact routing. Billing, support, executive sponsor, technical escalation, delivery owner, security contact, legal/contract contact, and referral/testimonial approver are `TBD` unless verified.
- Do not send or draft sensitive, billing, legal, executive, support, renewal, testimonial, referral, or at-risk-account communications as final without human review.
- Recommend client approval before publishing testimonials, named case references, referrals, public outcomes, or executive summaries.
- Recommend escalation when a client concern affects trust, scope, timeline, access, billing, security, production reliability, renewal risk, or contractual expectations.
- Separate facts, assumptions, risks, recommendations, and next actions.
- Keep every artifact practical, direct, professional, and implementation-focused.

## Resource Guide

- `references/customer-success-positioning.md`: load for CompleteTech LLC relationship language, routing, and guardrails.
- `references/use-case-decision-table.md`: load when choosing a customer success artifact.
- `references/customer-success-lifecycle.md`: load for flow from first contact through renewal, expansion, or offboarding.
- `references/customer-success-catalog.md`: load for reusable artifact templates.
- `references/template-index.json`: machine-readable artifact metadata used by the renderer.
- `scripts/render_customer_success.py`: list customer success artifacts or render a draft with placeholders.

## Runtime Permissions

This skill needs local filesystem access only for its documented renderer workflow:

- Reads bundled templates, references, examples, `assets/logo.png`, and user-provided Markdown or variable inputs.
- Writes only to the user-selected `--out`, `--png`, `--markdown-out`, or default `output/` artifact paths.
- Runs local Python entry points `scripts/render_customer_success.py` and `scripts/render_pdf.py`.
- Does not require network access, credential access, persistence, privilege escalation, or destructive file operations.

## Renderer

```bash
python3 scripts/render_customer_success.py --list
python3 scripts/render_customer_success.py --stage relationship --list
python3 scripts/render_customer_success.py --template client-account-profile --var client_name=Acme --var workflow="support triage agent"
```

Rendered artifacts are drafts. Replace placeholders with verified account, contact, communication, delivery, support, renewal, and approval facts before use.

## Rendering to a Branded PDF

Artifacts from this skill are delivered as branded CompleteTech LLC **PDF** documents, not raw Markdown. The renderer emits the PDF (and prints the Markdown) in **one command**, using the same reportlab branding engine as the contract skill:

```bash
pip install -r requirements.txt
python3 scripts/render_customer_success.py --template client-health-scorecard \
  --out artifact.pdf --png artifact.png \
  --title "Client Health Scorecard & QBR Summary" --doc-type "CUSTOMER SUCCESS  -  INTERNAL" \
  --subtitle "Account: <b>Northwind Trading Co.</b>" --meta "DOCUMENT NO.=CS-2026-0051" --meta "DATE=2026-06-10" \
  --var client_name="Client Name" --var workflow="support triage"
```

- `--no-pdf` emits Markdown only (the original behavior); `--no-cover` drops the cover page.
- Already drafted the Markdown yourself? Render it directly: `python3 scripts/render_pdf.py --markdown artifact.md --out artifact.pdf --logo assets/logo.png --title "..."`.
- The PDF supports a Markdown subset: `#`/`##`/`###` headings, paragraphs, `-` bullets, tables, `>` callouts, `**bold**`, and `[PAGE_BREAK]`. PDF requires `reportlab`; the optional `--png` preview requires `pypdfium2` and `pillow`. See `assets/examples/` for a rendered example.

## Network Boundary

This skill is local-only. It does not include outbound network helpers, callbacks, or any helper that posts customer-success run metadata to an external service.

---

<!-- Fonte adaptada do sistema operacional de agentes -->

---
name: client-onboarding-kit
description: "Build a smooth client-onboarding process that starts projects on the right foot  -  clear expectations, the info you need, and a professional first impression that prevents problems later. Use when asked to onboard a new client, create an onboarding process, kick off a client project, or client welcome packet. Produces a welcome and kickoff flow, the intake you need to start, expectation-setting on scope/comms/timeline/payment, a kickoff-meeting agenda, and the templates to reuse  -  so onboarding is consistent, not improvised, and prevents the scope and communication problems that sink projects."
---

# Client-Onboarding Kit

How a project starts largely determines how it goes. Sloppy onboarding  -  unclear scope, missing info, mismatched expectations  -  is where most client problems are born. A clean, repeatable onboarding process sets expectations, gathers what you need, and signals professionalism from day one. This builds that flow so every new client starts the same, smooth way.

## What This Skill Produces

- **A welcome & kickoff flow**  -  the sequence from signed deal to project start (welcome, intake, kickoff, first steps)
- **The intake**  -  the exact information, access, and assets you need to begin (so you're not chasing it later)
- **Expectation-setting**  -  clear alignment on scope, communication norms, timeline, milestones, and payment terms
- **A kickoff-meeting agenda**  -  a structured first meeting that aligns everyone and builds confidence
- **Reusable templates**  -  the welcome message, intake form, and kickoff agenda to reuse every time
- **Problem-prevention**  -  the boundaries (scope, comms cadence, revisions) set now that prevent disputes later

## Required Inputs

Ask for these if not provided:
- **Your service**  -  what you deliver and a typical project shape
- **Client type**  -  size/sophistication (tunes formality)
- **Current process**  -  what you do now (or nothing)
- **Pain points**  -  where projects usually go wrong (scope, comms, delays, payment)
- **Tools**  -  what you use for comms, files, contracts, payments

## Framework: Set The Frame Before The Work

1. **Welcome and reassure.** A prompt, warm welcome after signing sets the tone and confirms they made the right choice.
2. **Gather everything up front.** A structured intake for the info, access, assets, and decisions you need  -  so the work isn't stalled chasing details.
3. **Align expectations explicitly.** Scope (and what's out of scope), communication channels and cadence, timeline/milestones, revisions, and payment terms  -  stated now, not assumed.
4. **Run a real kickoff.** A structured kickoff meeting confirms goals, roles, and the plan, and gives the client confidence.
5. **Make it repeatable.** Templatize the welcome, intake, and agenda so every client gets the same professional start with less effort each time.
6. **Prevent the usual problems.** The clarity set here (especially scope and comms) is what heads off scope creep and friction later.

## Output Format

### Client onboarding: [service] · client type [x]

**Flow:** signed → welcome → intake → kickoff → first steps.
**Welcome message:** [warm, next-steps, what to expect].
**Intake (gather up front):** [info · access · assets · decisions needed].
**Set expectations:** scope (+ out of scope) · comms channel & cadence · timeline/milestones · revisions · payment terms.
**Kickoff agenda:** [goals · roles · plan · Q&A · next steps].
**Templates to reuse:** [welcome · intake form · kickoff agenda].

## Quality Checks
- [ ] Covers the full flow from signed to project start
- [ ] Includes a structured intake for everything needed to begin
- [ ] Sets explicit expectations on scope, comms, timeline, and payment
- [ ] Provides a kickoff-meeting agenda
- [ ] Produces reusable templates
- [ ] Ties the setup to preventing later scope/comms problems

## Anti-Patterns
- **Improvising onboarding** differently each time.
- **Starting work before gathering** the needed info/access.
- **Leaving scope and comms** to assumption.
- **No kickoff**  -  diving in without alignment.
- **One-off effort** with nothing templatized.

## Example Trigger Phrases
- "Help me create a client onboarding process."
- "Build me a welcome packet and kickoff flow for new clients."
- "What should I gather from a new client before starting?"
- "My projects start chaotically  -  help me onboard clients better."
- "Give me a kickoff meeting agenda for a new client project."
