# CLAUDE.md — `schema`

Per-repo contract for Claude sessions opened in this folder. Extends
`~/.claude/CLAUDE.md` and `~/rAI/rasa-os/CLAUDE.md`; does not override
them. Read both first.

## What this is

**The RasaOS Connection Contract — expressed as JSON Schema.**

The canon source-of-truth for what `rasa.json` must look like is:

- `~/rAI/rasa-os/canon/v<version>/canon/01_system_specification.html` §5–§6
- `~/rAI/rasa-os/canon/v<version>/elements/ELEMENT_CONTRACT.md`

This repo translates that prose specification into machine-readable
JSON Schema + a reference validator. When canon advances, this repo
follows in the same lock sequence.

This is **not** an Element. There's no `rasa.json` in this folder —
this folder _defines_ what `rasa.json` should look like. It's a
Zone B consumer per workspace CLAUDE.md (a "sibling tooling repo")
with its own release lifecycle.

## What's in here (v0.1.0)

```
schema/
├── rasa.schema.v1.json         # the schema document
├── bin/
│   ├── validate                # validate a rasa.json (uses jsonschema)
│   ├── conformance             # smoke-test against all 13 live Elements
│   └── test-negatives          # assert tests/negative/ fixtures all fail
├── tests/negative/             # intentionally-invalid fixtures
├── README.md, CLAUDE.md, CHANGELOG.md, VERSION, LICENSE, .gitignore
└── .venv/                      # dev-time venv (gitignored)
```

Legacy pre-canon scaffolding directories (`.claude/`, `build/`,
`docs/`, `env/`, `migrations/`, `tasks/`, `tests/{stamps,suites,container}/`)
remain on disk from a pre-canon scaffolding pass but are gitignored
in v0.1.0. Cleaning them out is v0.2 work.

## Workflow when canon §6 changes

When a canon amendment touches the Connection Contract (adds a kind,
adds a field, tightens a regex), the schema follows in the same lock
sequence:

1. Canon amendment authored + absorbed (e.g. SA-018 adds `tenant`
   kind, SA-008 adds `provides.engines`).
2. ELEMENT_CONTRACT.md updated in canon to reflect the new field /
   rule.
3. `rasa.schema.v1.json` updated to match. The schema's
   `contract_version` enum and field set expand to cover the new
   contract version. **Backwards-compatible bumps only.** A breaking
   bump would create `rasa.schema.v2.json` alongside v1 (12-month
   overlap per Spec §6).
4. `bin/conformance` re-run against all live Elements. If any fail,
   either the schema is wrong (relax the rule) or the Element has
   drift (file a per-Element drift-fix task).
5. `bin/test-negatives` re-run to confirm no regressions in
   negative coverage.
6. Bump VERSION (minor for additive, patch for clarification, major
   for breaking).
7. CHANGELOG entry. Commit. Tag. Push.

## Don'ts

- **Don't make the schema disagree with canon.** Canon wins. If a
  rule in the schema isn't in canon, file a triage task in
  `canon/tasks/triage/` before encoding it here.
- **Don't write the Go or Node reference validators here.** Those
  are downstream Phase 6 (rasa-cli) and Phase 7 (kernel
  contracts/connection/) implementation work owned in their own
  repos. This repo ships the schema document; downstream consumers
  ship language-native validators using ajv / jsonschema /
  gojsonschema.
- **Don't break backwards compatibility in v1.** Adding a field with
  a new contract_version is fine. Removing or renaming a field
  requires `rasa.schema.v2.json` alongside v1 (12-month overlap).
- **Don't author ad-hoc validation logic in bin/validate that isn't
  in the schema.** If the rule belongs in the schema, encode it
  there. Only put rules in `bin/validate` that JSON Schema genuinely
  cannot express (cross-field $data extensions, etc.). Currently
  this is limited to: `default_engine ∈ engines`, `kind: kernel`
  singleton reservation.
- **Don't merge `tests/negative/` into the schema or main validator.**
  Keep them isolated as regression fixtures. The validator must work
  on them BEFORE any new schema rule lands.

## How a session here goes

1. Read this file. Read `~/rAI/rasa-os/canon/v<current>/elements/ELEMENT_CONTRACT.md`
   §5–§7.
2. If working on schema content: read `rasa.schema.v1.json` end-to-end.
3. Make your edit.
4. Run `.venv/bin/python3 bin/conformance` — every live Element must still pass.
5. Run `.venv/bin/python3 bin/test-negatives` — every negative fixture must still fail.
6. Bump VERSION + write CHANGELOG entry per §10.
7. Commit. Push when ready.

## Dependencies

- Python 3.9+
- `jsonschema` >= 4.0 (the only runtime dep — installed in `.venv/`
  for dev; PEP 668 may require `--break-system-packages` if installing
  system-wide)

## Future (v0.2+)

- Per-kind canonical examples in `examples/<kind>.example.json`
- Separate `recipe.schema.v1.json` and `tenant.schema.v1.json` files
  (currently inline as `$ref`s within the main schema)
- `rasa.lock.schema.v1.json` for the `.claude/rasa.lock.json` lockfile
- GitHub Pages publish so the `$id` URL resolves publicly
- CI hook for pre-commit `bin/validate` in every Element repo
- Pre-canon scaffold cleanup pass (gitignored at v0.1.0; remove from
  filesystem at v0.2)
