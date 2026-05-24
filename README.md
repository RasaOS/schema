# schema — SCAFFOLD

**Status:** Scaffold (README + `.claude/` toolkit). Not yet a git repo.
**Phase:** Implementation Playbook **Phase 7** (canon doc 03).
**Canon authority:** `~/rAI/rasa-os/canon/v1.3.0/canon/01_system_specification.html` §6 (Connection Contract).
**Future repo:** `github.com/RasaOS/schema` (public — needed for
`$schema` URL resolution).

## What this is

The canonical schema repository for the **Connection Contract** —
every `rasa.json` field, type, and required-vs-optional rule that
governs how an Element declares itself.

```
schema/
├── rasa.schema.v1.json         # JSON Schema for rasa.json
├── rasa.lock.schema.v1.json    # JSON Schema for rasa.lock.json
├── recipe.schema.v1.json       # JSON Schema for a Recipe (canon doc 09)
├── tenant.schema.v1.json       # JSON Schema for tenant kind (SA-018, v1.3)
├── validator/                  # reference validator (Go + Node bindings)
└── examples/                   # canonical example rasa.json per Element kind
```

Hosted publicly at `rasa-os.github.io/schema/*.json` so any Element
can self-validate via `$schema`
(`https://rasa-os.github.io/schema/rasa.schema.v1.json`).

## Field surface (canon v1.3.0 baseline)

Schema must accept all kinds locked in Spec §6:

- `domain`, `orchestrator`, `module`, `core`, `kernel`, `frontend`,
  `recipe`, `tenant` (8th kind, SA-018 v1.3)
- `rasa.{namespace, domain, shape, shape_pattern, role,
  conforms_to, bin_tools, singleton, ...}` extension fields
- `requires.elements[]` (Recipe + Tenant composition declaration)
- `contract_version` (currently `1.3.0` — backwards-compat with
  `1.0.0` / `1.1.0` / `1.2.0`)

Singleton-name regex exception (Spec §3): names like `rasa.core` and
`rasa.kernel` are valid without an `.identifier` suffix.

## What lives here when this becomes a real repo

- JSON Schema documents (v1; eventually v2 with 12-month overlap)
- A reference validator (Go for kernel use, Node for CLI use)
- Conformance fixtures covering every Element kind
- The publishing pipeline that pushes to `rasa-os.github.io/schema/`

## Blocked on

- Schema authorship pass — Spec §6 has the field list; this repo
  formalizes it into machine-readable JSON Schema.
- GitHub Pages enable on the eventual `RasaOS/schema` repo.

Downstream consumers when this lands:
- `kernel/contracts/connection/` imports the schema + validator
- `elements/*/bin/check-manifest` runs against this schema (currently
  each Element has its own permissive check)
- `registry/` and `registry-public/` validate at publish
- `rasa-cli` validates user-supplied input at install time

## Notes

- The `.claude/` folder in this scaffold is the generic `domain-code`
  toolkit copy from pre-canon scaffolding. Will be re-evaluated when
  Phase 7 authoring begins.
