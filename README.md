# Meowtize

A small, project-agnostic ad engine (a first-party ad server, in the spirit of AdSense) built as a learning project.

Any client app can show Meowtize ads by adding a script tag and marking its ad slots. The engine knows nothing about the apps that use it. [Syntype](https://syntype.vercel.my) is the first client.

## Status

**Research phase. No code yet.** We are learning how ad engines work, one module at a time, before building anything.

| Where | What |
|---|---|
| [`docs/research/`](docs/research/00-curriculum.md) | The research curriculum, one file per module |
| [`docs/decisions.md`](docs/decisions.md) | What we decided and why, dated |
| [`docs/backlog.md`](docs/backlog.md) | Everything deferred, rated so nothing is lost |
| [`docs/glossary.md`](docs/glossary.md) | Ad-industry terms as they come up |
| [`docs/integration/`](docs/integration/README.md) | How client apps integrate Meowtize (written later) |

## Planned shape (tentative until research is done)

- Platform: Cloudflare Workers, D1 for data, R2 for images.
- Ads: images only at first, always labelled "Ad".
- Measurement: served, viewable and clicked impressions.
