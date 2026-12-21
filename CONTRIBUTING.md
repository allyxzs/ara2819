# Contributing to ARA 2819 — Heritage Guide

Thank you for helping improve this museum heritage-guide agent.

## Principles

- **Local-first:** keep the experience usable from `index.html` without accounts, servers, tracking or network calls. Visitor notes and language preferences belong in the browser.
- **Trilingual parity:** every user-facing change must be complete in English, Portuguese (pt-BR) and Spanish. Do not ship a fact, prompt, glossary term or quiz question in only one language.
- **Inclusive interpretation:** write for varied ages, mobility, vision, hearing, sensory needs and prior knowledge. Offer observation before explanation and avoid stereotypes or single-voice history.
- **Care for collections:** never suggest touching, moving or photographing originals where a museum prohibits it. Distinguish evidence, testimony, reconstruction and uncertainty.

## Making changes

1. Open `index.html` in a browser and check all three languages, keyboard navigation and narrow screens.
2. Keep facts, timeline items, glossary entries and quiz data structurally consistent across EN/PT/ES.
3. Update `docs/guide.md` and `examples/scenarios.md` when guide behaviour or recommended routes change.
4. Run the test suite before submitting:

   ```sh
   node tests/run.mjs
   ```

5. Describe what changed, which audiences it helps, and how you checked accessibility and language parity.

## Content guidance

Prefer specific, verifiable museum practice over generic advice: route timing, seating, step-free alternatives, verbal description, replica handling, contested-history facilitation and closing reflection. Cite or name sources for factual claims when adding historical content, and flag anything that needs community review.
