---
name: product-marketing
description: Use when preparing Pluck browser-store screenshots, store listing copy, search optimization, launch graphics, release marketing, reviewer notes, or localized promotional assets.
---

# Pluck product marketing

Use the existing store documentation as the contract. Do not invent browser support, Pinterest capabilities, image quality guarantees, store approvals, privacy behavior, or affiliation.

## Read first

- `README.md` for current support/status and product behavior.
- `docs/STORE_ASSETS.md` for the canonical asset checklist and claim constraints.
- `docs/STORE_PUBLISHING.md` and `docs/RELEASE_CHECKLIST.md` before store/release work.
- Recent commits before preparing update notes.

## Hard rules

1. **Real extension behavior only.** Capture the actual browser extension and actual visible state. Never generate fake Pinterest or Pluck UI.
2. **Respect trademarks.** Do not use Pinterest branding as Pluck branding or imply affiliation.
3. **Do not overclaim resolution.** Follow the exact language constraints in `docs/STORE_ASSETS.md`.
4. **Store support/status must be current.** Verify approvals and tested browsers before publishing copy.
5. **Privacy copy must match code.** No-account/no-server/no-analytics statements are valuable only while true.
6. **Reuse existing assets.** Existing screenshots under `store-assets/` are inputs to refresh or compare, not something to ignore and regenerate blindly.

## Screenshot workflow

The product has a simple visual story. Prefer a before/action/result sequence:

1. Pinterest feed before hover.
2. Pluck Copy button on the visible still image.
3. Copied success state.
4. Clean paste result in a neutral destination app.
5. Settings or higher-quality toggle only if the store allows another frame and the feature needs explanation.

Hide diagnostics and developer UI. Use non-sensitive, legally safe example imagery. Keep browser chrome only when it helps prove context.

For Mac App Store / Safari material, follow the exact dimensions and existing screenshot conventions in `docs/STORE_ASSETS.md`. For Chrome Web Store, Edge Add-ons, Firefox AMO, and any future store, verify the current required sizes and metadata fields separately before export.

## Store-specific copy

Do not reuse one listing verbatim across every browser store. Preserve the same core promise while adapting:

- title/subtitle/short-description limits;
- permission explanation expectations;
- privacy disclosures;
- screenshots/tiles requirements;
- search terms and category conventions;
- reviewer notes.

The core value proposition should remain brutally simple: copy the visible Pinterest image without opening the Pin, then paste it where the user is already working.

## Search optimization

Research current store search language before changing titles/descriptions. Candidate terms should come from the user's task—copy image, clipboard, Pinterest workflow, browser extension—not from internal implementation names. Do not stuff competitor trademarks into metadata where store policy prohibits it.

## Reviewer material

When preparing a submission, produce reviewer notes from the facts already documented in `docs/STORE_ASSETS.md` and current code. Explain only permissions actually requested by the target package and how the reviewer can reproduce the core flow.

## Release workflow

For a release:

1. Compare against the previous tag/version.
2. Extract user-facing changes only.
3. Update store copy/screenshots only when those changes affect positioning or visible behavior.
4. Keep browser support claims aligned with live testing, not build output alone.
5. Generate one shared launch fact sheet, then adapt it per store/social surface.

## Output contract

Produce:

- store-by-store listing matrix;
- screenshot storyboard and capture checklist;
- final listing copy within current field limits;
- reviewer notes and permission explanations;
- release highlights grounded in commits;
- required icon/tile/screenshot exports;
- legal/trademark/privacy warnings that still need human review.
