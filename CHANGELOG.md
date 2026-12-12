# CHANGELOG — `schema`

Per-repo release log for the RasaOS Connection Contract schema +
reference validator. Reverse-chron.

This is canon expressed in JSON Schema. The contract source-of-truth
is `canon/v<v>/elements/ELEMENT_CONTRACT.md` and `canon/v<v>/canon/01_system_specification.html`
§5–§6. When canon advances, the schema follows in the same lock
sequence (`bin/lock-sequence`).

---

## 0.4.0 — 2026-12-11

### `nature` (brain|code), three new kinds, and the corpus schema (canon SA-038)

- `rasa.schema.v1.json`: new optional `nature` property (`brain` | `code`), pinned by kind — `core`, `domain`, `role`, `module`, `corpus`, `tenant` must be `brain`; `kernel`, `frontend`, `plugin`, `recipe` must be `code`. `ElementKind` adds `role`, `corpus`, `plugin` (ten kinds); `ElementName` regex follows; module `parent_kind` enum → `[domain, role, tenant]`.
- New `rasa.corpus.v1.json` — a corpus Element's `corpus.json`: named stores of type `files` / `sqlite` / `postgres` / `vector`; external databases reached only by a named `connection` (upper-snake env name), never a URL or credential in the file.
- `bin/validate` dispatches `corpus.json` to the corpus schema, warns when `nature` is absent, knows contract 1.4.0. `bin/test-negatives` recurses into subfolders.
- Fixtures: 3 new `nature` negatives, 1 corpus negative, 1 corpus positive (10/10 negatives fail as expected).
- Regression check against 106 live RasaOS manifests: 0 regressions; `plugin-connections` and `plugin-orchestration` become valid. Two were already invalid and still are: `orchestrator-soccer-club` (dead `orchestrator` kind) and `rasa-console` (no `$schema`).
- Additive: `nature` is optional, so no existing manifest breaks.

## 0.3.0 — 2026-07-12

### Added `html-embed` to the layout schema (canon SA-027 / FE-002 v1.1)

- `rasa.layout.v1.json`: `html-embed` joins the region `component` enum (now 22 — with the markdown-block / button-row / card-list additions) and gains a contract-enforced prop conditional (`props.html` ≤ 16384 chars, `props.height` 120–2000). Synced byte-for-byte to the kernel's enforced copy (`core/src/canvas/layout-schema.json`) — authoring home == vendored again. Additive; existing layouts unaffected. Absorbed into canon v1.4.0 (Spec Part X §56 + doc 10 v1.1 Appendix A).

## 0.2.0 — 2026-07-09

### Removed the `orchestrator` kind (canon SA-023)

- `orchestrator` dropped from the `ElementKind` enum and the `ElementName` regex; `parent_kind` enum → `[domain, tenant]`; relaxed the tenant install-machinery rule (the tenant is now the orchestrator). Breaking for elements still declaring `kind: orchestrator` (all folded).

## [0.1.0] · 2026-05-24 · INITIAL

**First release. canon-as-JSON-Schema, derived from canon v1.3.0.**

Per `/goal fill alls gaps please` follow-up — user direction: "can we
get a schema going..". Closes the Phase 7 (canon docs 03) substrate
gap by shipping the schema document + validator immediately, ahead
of Phase 7's planned implementation window.

### Shipped

- `rasa.schema.v1.json` — JSON Schema (draft-2020-12) covering the
  full Connection Contract per canon Spec §6 + ELEMENT_CONTRACT.md
  v1.3.0:
  - All 8 valid `kind` values locked in enum
  - `name` regex with three valid forms (first-party dotted, singleton
    exception for `rasa.core` / `rasa.kernel`, customer-tenant
    publisher-prefixed)
  - Full SemVer 2.0.0 regex for `version` + `contract_version`
  - Install policy enum (`directory-mirror`, `file-replace`, `opt-in`,
    `skip-if-exists`, `init-only-with-sha`)
  - `provides.engines[]` + `default_engine` declaration (SA-008)
  - `requires.elements[]` composition for recipe/tenant kinds
  - `requires.parent_kind[]` restriction for `module` kind only
  - Permission `ns:verb` pattern
  - Capability dotted-lowercase pattern
  - `tier` enum (`Free`, `Pro`, `Enterprise` — Tier 0 excluded; Clients are not Elements)
  - Tenant block for `kind: tenant` Elements
  - Open `rasa.{}` extension namespace
  - Permissive `element`/`seed` annotations (warning, not error, on extras)
- `bin/validate` — Python validator using `jsonschema` (>= 4.0). Two
  layers: JSON Schema validation (heavy lifting) + cross-field
  checks (`default_engine ∈ engines`, `kind: kernel` singleton
  reservation). Soft warnings for: missing `rasa.singleton` on core
  kind, unusual `element`/`seed` on tenant kind, unknown
  `contract_version`, VERSION/rasa.json#version mismatch, annotation
  fields in `element`/`seed` blocks.
- `bin/conformance` — Walks `elements/*/rasa.json` + workspace tenant;
  validates all against the schema. Used as smoke test for schema
  changes. **First run: 13 of 13 PASS.**
- `bin/test-negatives` — Runs the `tests/negative/` fixtures and
  asserts each one FAILS validation. Proves the schema catches what
  it claims to catch.
- `tests/negative/` — 6 intentionally-invalid fixtures covering: bad
  kind enum, bad name pattern, bad SemVer, kernel-singleton violation,
  default_engine ∉ engines, missing required field.

### Validates against (smoke-test pass at v0.1.0)

All 13 live `rasa.json` files in `~/rAI/rasa-os/`:

- `rasa.tenant.rasaos` (workspace tenant)
- `rasa.core`
- `rasa.domain.code`
- `rasa.domain.core`
- `rasa.domain.legal`
- `rasa.frontend.developos`
- `rasa.frontend.legalos`
- `rasa.orchestrator.company`
- `rasa.orchestrator.core`
- `rasa.orchestrator.firm`
- `rasa.orchestrator.workspace`
- `rasa.recipe.developos`
- `rasa.recipe.legalos`

One soft warning surfaced (treated as known author-annotation drift,
not blocking): `rasa.domain.code` has a `naming_convention` field
under `element` — author annotation; ELEMENT_CONTRACT §7 specifies
`description` + `files` as known fields under `element`/`seed` but
doesn't forbid additional annotations.

### Not yet shipped (deferred to v0.2+)

- Separate `recipe.schema.v1.json` (composition declaration JSON in
  Recipe Element's `content/`)
- Separate `tenant.schema.v1.json` (currently inline as a `$ref` in
  the main schema)
- `rasa.lock.schema.v1.json` (the install-target lockfile format)
- Go reference validator (for kernel use, Phase 7)
- Node reference validator (for CLI use, Phase 6)
- GitHub Pages publish so `https://rasa-os.github.io/schema/rasa.schema.v1.json`
  actually resolves (currently the URL is referenced by every live
  Element's `$schema` but doesn't resolve — clones from this repo work
  meanwhile)
- Per-kind canonical examples in `examples/<kind>.example.json`
- CI hook so every Element repo runs `bin/validate` on its own
  `rasa.json` pre-commit

### Role split

This Element ships the **schema document + validator** (substrate
authoring — canon-as-JSON-Schema). Reference validators in other
languages (Go for kernel, Node for CLI) are downstream Phase 6 / 7
implementation work owned by Chazz in the kernel + rasa-cli sessions
respectively.

### Notes

- Schema declares `$schema: "https://json-schema.org/draft/2020-12/schema"`
  — modern draft, well-supported by ajv, jsonschema (Python), and
  gojsonschema.
- The schema's `$id` is the canonical URL (`https://rasa-os.github.io/schema/rasa.schema.v1.json`)
  that every live Element pins via its own `$schema` field. Until
  GitHub Pages publishes, validators can resolve the schema by
  cloning this repo.
- Legacy pre-canon scaffolding directories (`.claude/`, `build/`,
  `docs/`, `env/`, `migrations/`, `tasks/`, parts of `tests/`) remain
  on disk but are gitignored from this v0.1.0 commit — they'll be
  cleaned out in v0.2 once their drift status is settled.
- Apache-2.0 LICENSE (matches `domain-code` + `domain-legal`
  lineage).
