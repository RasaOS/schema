# Negative test fixtures

Each `.json` file here is **intentionally invalid**. Running `bin/validate <file>`
on any of these MUST report at least one FAIL.

Used to prove the schema actually catches what it claims to catch — not just
that valid Elements pass.

Run the full negative-fixture suite:

```sh
.venv/bin/python3 ../../bin/test-negatives
```

(Future: when `bin/test-negatives` is authored, it asserts each fixture
fails AND fails on the expected rule.)

## Current fixtures (v0.1.0)

| Fixture | What's wrong | Schema rule that catches it |
|---------|--------------|----------------------------|
| `bad-kind.json` | `kind: skill` (not in enum) | `kind` enum |
| `bad-name.json` | `name: rasa-domain-test` (dashes not dots) | `name` pattern (ElementName $def) |
| `bad-version.json` | `version: v1` (not SemVer) | `version` SemVer pattern |
| `bad-kernel-name.json` | `kind: kernel` with `name: rasa.kernel.firm` (singleton reserved) | cross-field: kernel-singleton check in bin/validate |
| `bad-engine.json` | `provides.default_engine: codex` not in `provides.engines: [claude]` | cross-field: default_engine ∈ engines check |
| `missing-required.json` | missing `version` | required fields list |
