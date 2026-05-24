# schema — `rasa.schema.v1.json`

**Status:** Live, v0.1.0 (2026-05-24).
**Repo:** [RasaOS/schema](https://github.com/RasaOS/schema) (**public** — needed for `$schema` URL resolution).
**License:** Apache-2.0.
**Canon authority:** `~/rAI/rasa-os/canon/v1.3.0/canon/01_system_specification.html` §5–§6 + `~/rAI/rasa-os/canon/v1.3.0/elements/ELEMENT_CONTRACT.md`.

## What this is

The RasaOS **Connection Contract** — canon Spec §6 — expressed as
JSON Schema (draft-2020-12) + a reference validator.

Every Element's `rasa.json` declares its conformance with:

```json
"$schema": "https://rasa-os.github.io/schema/rasa.schema.v1.json"
```

This repo is what that URL points at. The schema is the canonical
machine-readable definition; downstream consumers (kernel,
rasa-cli, registry publish hooks) MAY embed language-native
validators against this schema (ajv in Node, jsonschema in Python,
gojsonschema in Go).

**This is not an Element.** It defines what Elements look like. It's
a Zone B consumer per workspace CLAUDE.md.

## What ships at v0.1.0

```
schema/
├── rasa.schema.v1.json     # JSON Schema (draft-2020-12)
├── bin/
│   ├── validate            # validate a rasa.json against the schema
│   ├── conformance         # smoke-test all live Element rasa.json files
│   └── test-negatives      # assert all negative fixtures fail as expected
├── tests/negative/         # 6 intentionally-invalid fixtures
└── README, CLAUDE, CHANGELOG, VERSION, LICENSE, .gitignore
```

**Validates against (v0.1.0 conformance):** 13 of 13 live Element
`rasa.json` files PASS — every Element in `~/rAI/rasa-os/elements/`
+ the workspace tenant.

## Usage

```sh
# Install dependency (in a venv, recommended)
python3 -m venv .venv
.venv/bin/pip install jsonschema

# Validate a single rasa.json
.venv/bin/python3 bin/validate ../elements/domain-code/rasa.json

# Validate every live Element + tenant
.venv/bin/python3 bin/conformance

# Confirm negative fixtures still fail (regression test)
.venv/bin/python3 bin/test-negatives
```

## What the schema enforces (v0.1.0)

**Required fields:** `$schema`, `contract_version`, `name`, `version`, `kind`.

**`kind` enum (canon v1.3+):** `domain`, `orchestrator`, `module`,
`core`, `kernel`, `frontend`, `recipe`, `tenant`. Exactly 8.

**`name` regex (three valid forms):**
1. First-party: `^rasa\.(domain|orchestrator|module|core|kernel|frontend|recipe|tenant)\..+$`
2. Singleton exception: exactly `rasa.core` or `rasa.kernel`
3. Customer tenant: `^<publisher>\.tenant\..+$` (lowercase DNS-like publisher prefix)

**`version` + `contract_version`:** SemVer 2.0.0.

**Install policies (`element.files[*].policy`):** `directory-mirror`,
`file-replace`, `opt-in`, `skip-if-exists`, `init-only-with-sha`.

**Permission format:** `ns:verb` lowercase. Known but extensible.

**Cross-field rules (in `bin/validate`, not JSON Schema):**
- `provides.default_engine` MUST be in `provides.engines` if both present
- `kind: kernel` is reserved for `rasa.kernel` (singleton)

**Soft warnings:** missing `rasa.singleton` on core kind, unusual
`element`/`seed` on tenant kind, unknown `contract_version`,
VERSION/rasa.json mismatch, author annotation fields under
`element`/`seed`.

## Backwards compatibility

`rasa.schema.v1.json` is backwards-compatible across Element Contract
versions `1.0.0`, `1.1.0`, `1.2.0`, and `1.3.0`. Newer contract
versions added fields (e.g. v1.2 added `provides`, v1.3 added the
`tenant` kind + tenant block) but never removed any.

A breaking schema change (removing or renaming a field) creates
`rasa.schema.v2.json` alongside v1, with a 12-month overlap per
canon Spec §6.

## When canon §6 changes

This repo follows the canon lock sequence:

1. Canon amendment authored + absorbed
2. ELEMENT_CONTRACT.md updated
3. `rasa.schema.v1.json` updated to match
4. `bin/conformance` + `bin/test-negatives` both green
5. VERSION + CHANGELOG bump
6. Commit + tag + push

See `CLAUDE.md` for the per-session contract.

## Future (v0.2+)

- Per-kind canonical examples in `examples/<kind>.example.json`
- Separate `recipe.schema.v1.json`, `tenant.schema.v1.json`,
  `rasa.lock.schema.v1.json` files (currently inline as `$ref`s)
- GitHub Pages publish so the `$id` URL resolves publicly (currently
  consumers must clone this repo)
- CI hook for pre-commit `bin/validate` in every Element repo
- Pre-canon scaffold directories cleanup pass

## Reference validators (downstream, not here)

Per workspace role-split:

- **Go reference validator** — Phase 7, lives in
  `kernel/contracts/connection/`, used by the kernel's Element loader.
  The kernel currently ships a permissive 26-line placeholder; the
  real one wraps `gojsonschema` against this repo's schema.
- **Node reference validator** — Phase 6, lives in `rasa-cli`, used
  by the CLI to validate user-supplied input at install time. Wraps
  `ajv` against this repo's schema.

Both consumers pin to a specific `rasa.schema.v1.json` tag from this
repo (the same discipline as the `element-contract` mirror).
