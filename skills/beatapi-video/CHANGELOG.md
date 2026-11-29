# Changelog

## 0.3.0 — 2026-10-02

- Ship current capability, result-view and Web guidance in the installable Skill and synchronize its OpenAPI.


## [Unreleased]

### Added

- Ad library data (`data:ads.*`: Meta, Google and TikTok ads, $0.003 per call) named wherever the Skill
  lists SEO data, plus a competitor ad research recipe (`recipes/ads-competitor-research.md`):
  find advertisers, pull ads per platform, drill into details and TikTok analysis, then report.
- Lyria in the music recipe (trigger words Lyria, Flow Music): `model:lyria-3.5` and
  `model:lyria-3-pro` with `generate` (description and/or lyrics, `duration`, `bpm`, `seed`),
  `extend`, `replace_section` and `lyrics`, their prices, that length is guidance, and that a
  follow-up stays in its family.
- Music recipe (`recipes/music-song.md`, trigger words 音乐, 歌曲, 写歌, Suno): write a song with
  `model:suno-v6` in simple or custom mode, then extend it, split stems or convert it to WAV
  through `action`, with the per-call prices, the follow-up fields (`source_task_id`, `audio_id`),
  the `output.tracks` result and the file lifetimes.
- API surface of 2026-11-26: results are read from `output.url` (`media[]` lists every file,
  `r2_url` is the old name); `GET /v1/tasks`, `callback_url` and case-insensitive enum values in
  the new `tasks.md`; 405 `method_not_allowed`, the `error` object, 404 for unknown paths and the
  edit-without-image `bad_request` in `errors.md`; `requires_topup`, `catalog_features` and
  single-value `next` prefill in `search.md`, `inspect.md` and `free-models.md`;
  `pricing.tiers[].surcharges` in `inspect.md` and `billing.md`. The bundled OpenAPI is
  re-synchronized from the BeatAPI documentation contract.
- GPT Image 2.6 naming: Flare and Sunburst are now `-beta` (fixed price per image); the bare
  names are the official version billed per token, with `quality` and a GIF whose `size` is
  honoured. The `-beta` rule is stated in `billing.md`.
- GPT Image 2.6 Flare and Sunburst: `output_format` `png` or `gif`, the GIF limits and how a
  GIF is billed (one price per GIF) in `billing.md`, with a pointer from `run.md`.
- Token-billed image models renamed from `-token` to `-std` (`gpt-image-2-std`,
  `gpt-image-2.5-flare-std`, `gpt-image-2.5-sunburst-std`, `nano-banana-2-std`,
  `nano-banana-pro-std`, `nano-banana-2-lite-std`); the old ids are removed, not
  aliased. Behaviour and prices are unchanged. `billing.md` states the naming rule
  (`-beta` = fixed price per image; official = per token, bare name on GPT Image 2.6,
  `-std` on older families) and which ids take `quality` and a custom GIF `size`.
  Charging (reserved estimate, settled tokens) and async-only runs are as before.
- SEO research recipe for a domain, using the `data:seo.*` capabilities, linked from the index.

### Changed

- Split the core `SKILL.md` into an index (66 lines, 3.6 KB, was 196 lines,
  11 KB) plus stand-alone pages under `references/`: `search.md`, `inspect.md`,
  `run.md`, `errors.md` and `billing.md` carry the former sections unchanged in
  substance, each under 4.5 KB. The index keeps the three-call loop, the `next`
  rule, the transport table, key handling, the rules that always apply and a
  table of which page to open; an agent that opens no page can still finish by
  following `next`.
- Add `references/free-models.md`: list what is free right now through Search,
  read the limit from Inspect, and what a 429 on a free model means.
- Bring the installable Skill's copy to the same structure:
  `skills/beatapi-video/references/current.md` is now the index, the six new
  pages are bundled beside it, and its `SKILL.md` says where the local copies
  are. A test fails when a bundled copy drifts from its root source.
- Rewrite the core `SKILL.md` for weak agents (about 7 KB, was 21 KB): one
  Search → Inspect → Run loop for every capability, a transport table, key
  format, copy-the-`next`-field guidance, text and JEV models through Run, and
  an error table. Setup, web search and recipes move to `references/`, which
  BeatAPI publishes under `https://beatapi.io/skill-refs/`.
- Add recipes: 小红书 topic research, competitor accounts, JEV decisions.
- Fix the Social Data example that searched for a phrase with no match and
  inspected a reference that does not exist.

- Synchronize the bundled OpenAPI contract with current capability, Social
  Data, onboarding, text, image, video, Effect, Workflow, and Realtime routes.
- Position the Skill around BeatAPI's Model/Data/Workflow capability layer and
  the Hosted MCP Search → Inspect → Run interface while retaining focused local
  plugin and CLI fallbacks.
- Update setup guidance for the published 0.3.0 CLI and current dynamic catalog.

## [0.2.0] - 2026-07-31

### Added

- Realtime Video session create, read, and close guidance for MCP and CLI.
- Browser/server credential boundaries, billing activation semantics, and
  Realtime limits.

### Changed

- Synchronize the installable contract to the current public OpenAPI baseline.
- Prefer bundled BeatAPI MCP tools while retaining the official CLI fallback.

## [0.1.0] - 2026-07-17

### Added

- Self-contained `beatapi-video` Agent Skill.
- Automatic and manual Music Video orchestration.
- Ecommerce Video, task polling, file upload, usage, and webhook guidance.
- Credit, limit, recovery, and credential-safety references.
- Safe request templates and eight forward-testing scenarios.
- OpenAPI contract lock, structural validator, tests, and CI.

[Unreleased]: https://github.com/BeatAPI/beatapi-skill/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/BeatAPI/beatapi-skill/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/BeatAPI/beatapi-skill/releases/tag/v0.1.0
