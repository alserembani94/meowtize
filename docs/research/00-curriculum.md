# Research curriculum

How an ad engine works, learned one module at a time. The order follows the life of an ad request: Module 2 is the backbone, and the later modules each explain one step of it in depth.

Research goes into real protocol detail for learning. The implementation stays simple, and each module ends with decisions about what to build.

| # | Module | Status |
|---|---|---|
| 1 | [The ecosystem](01-ecosystem.md): advertisers, publishers, ad servers, networks, exchanges, SSPs, DSPs, and where AdSense sits | In review |
| 2 | The life of an ad request: tag → request → selection → response → render → tracking | Not started |
| 3 | The inventory model: publishers, properties, ad units, standard sizes | Not started |
| 4 | Ad selection: eligibility, targeting, priority, weighting, frequency capping, pacing | Not started |
| 5 | Measurement: served, rendered and viewable impressions, clicks, conversions, deduplication | Not started |
| 6 | Trust and safety: invalid traffic, ads.txt, publisher verification, creative review, redirects | Not started |
| 7 | The integration contract: async tags, single-page apps, lazy loading, layout shift, CSP, privacy and consent | Not started |
| 8 | The money side (concepts only): CPM, CPC, CPA, eCPM, revenue share | Not started |
| 9 | Synthesis: what a minimal, project-agnostic v1 keeps and leaves out | Not started |

## Each module's checkpoint

A module is done when parts 1 and 4 are complete.

1. **Explain it back.** Answer a few questions in your own words; gaps are corrected before moving on.
2. **Hands-on trace.** Look at a real system (for example, AdSense requests in the browser's Network tab), following exact steps given in the module.
3. **Source check.** Every claim links to a primary source (IAB Tech Lab, MRC, Google's documentation, Prebid, Revive Adserver, Cloudflare).
4. **Decision point.** Each feature the module introduces is rated (see [backlog.md](../backlog.md)) and decided: build, defer or skip. Results go in [decisions.md](../decisions.md) or [backlog.md](../backlog.md).
