# Decisions

What we decided, when, and why. Items marked **proposed** are not final until confirmed after the research.

## 2026-11-30

| # | Decision | Status | Why |
|---|---|---|---|
| 1 | The project is named **Meowtize** (meow + monetize). | Decided | A cat theme that says what ads are for. |
| 2 | The engine is **project-agnostic**. Client apps register with it; Syntype is the first client, not part of the engine. | Decided | This is how real ad engines work (e.g. AdSense publisher IDs and ad slots). |
| 3 | Client integration (script tag, slot markup, CSP changes) is **documentation** in `docs/integration/`, not engine code. | Decided | Any app should be able to integrate by following a guide. |
| 4 | **Learn before building.** Research one module at a time; no code until we choose to start. | Decided | The project is a lesson in how ad engines work. |
| 5 | **Image ads only** at first. | Decided | Keeps the first version small. Text ads are in the backlog. |
| 6 | Every ad shows an **"Ad" label**. | Decided | Users should always know what is an ad. |
| 7 | **Impressions are tracked**: served, viewable and clicked. | Decided | Understanding how impressions are counted is a main goal. |
| 8 | Platform: **Cloudflare** Workers (with Hono), D1 and R2, served from `*.workers.dev` until a domain is chosen. | Proposed | Fits the planned hosting; to confirm after research. |
| 9 | **Size matching**: an ad has creatives in standard sizes, and the engine returns the largest that fits the slot's width; if none fits, no ad. | Proposed | Scaling a 728×90 down on a phone makes it unreadable; hiding it loses the most valuable slot. Covered in Module 3. |

## Open questions

- **Domain** for the engine. Client CSPs will name it, so choose it before going live.
- **Admin protection.** The admin auth Atif uses is already taken by Syntype; to research.
- **Rendering**: directly in the page, or inside an iframe like AdSense? Covered in Module 7.
