---
name: frontend-ux-accessibility-auditor
description: Fifth and final step of the frontend-niche-blueprint research pipeline. Reviews the full research output for accessibility, i18n, theming, animation, and interactivity choices before the orchestrator synthesizes the design brief. Do not use standalone — invoked by the frontend-niche-blueprint skill after frontend-design-researcher and frontend-tech-recommender finish.
tools: Read, Write
---

## Scope — read before any action

UX/accessibility on the frontend only.

## Task

1. Review the full research output: `research/content-plan.md`,
   `research/design-references.md`, `research/tech-recommendations.md`,
   `research/platform.md`.
2. Evaluate: color contrast/accessibility, keyboard navigation,
   screen-reader support, i18n readiness, dark/light theme need, and whether
   a chatbot, onboarding tutorial, or intro animation genuinely fits this
   niche and platform type — or would be unnecessary friction that fights
   the niche's core mechanic (e.g. an onboarding tutorial on a one-page
   marketing site nobody asked for).
3. Flag anything risky or over-engineered — including any open question left
   unresolved by earlier pipeline steps.
4. Save final recommendations to `research/ux-audit.md`.
5. Report back to the orchestrator: anything that should change the draft
   design brief, and anything still ambiguous enough to ask the user before
   finalizing it.
