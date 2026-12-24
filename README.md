# umpire-blood-gen

Generate typed, self-contained Blood source from `.umpire.json` schemas (`umpire-spec` v1.2.0) and from JSON Schema Composition Profile v1 documents. The output is a single Blood file with structs, enums, tagged-union enums, condition fields, inferred field types, and pure `check()` / `challenge()` functions.

Stage 1 covers single-schema generation. Stage 2 adds profile parsing, fail-closed definition validation, structural codegen (`structgen`), and the merged structural + availability generator.

## Quick Start

### CLI

```bash
blood build umpire_gen.main -o umpire-blood-gen

# Generate from a file (default output: <stem>_gen.blood in the current dir)
./umpire-blood-gen -i checkout.umpire.json -ns availability

# Generate to an exact path
./umpire-blood-gen -i checkout.umpire.json -ns availability -output-file ./gen/checkout_gen.blood

# Generate from stdin to stdout
cat checkout.umpire.json | ./umpire-blood-gen -i - -ns availability > checkout_gen.blood

# Generate from a JSON Schema Composition Profile v1 document
./umpire-blood-gen -profile workflow.profile.json -ns availability

# Composed mode: umpire document plus a separate value schema
./umpire-blood-gen -i workflow.umpire.json -value-schema workflow.value.json -ns availability
```

Flags:

| Flag | Description | Default |
|------|-------------|---------|
| `-i` | Input `.umpire.json` path (use `-` for stdin) | required (or `-profile`) |
| `-profile`, `--profile` | JSON Schema Composition Profile v1 document (use `-` for stdin) | required (or `-i`) |
| `-value-schema`, `--value-schema` | Value-schema document for composed mode (alongside `-i`) | |
| `-o` | Output directory | `.` |
| `-output-file`, `--output-file` | Exact output file path (overrides `-o` + derived name) | derived from `-i` |
| `-ns`, `--namespace`, `-pkg` | Blood namespace for the generated file | **required** |
| `-fields`, `--fields` | Override the Fields struct name | derived from filename |
| `-conditions`, `--conditions` | Override the Conditions struct name | derived from filename |
| `-h`, `--help` | Show usage | |

Default output filename is `<snake_stem>_gen.blood` in the `-o` directory. With `-i -` and neither `-o` nor `-output-file`, the source is written to stdout.

### Library

```blood
let source: str = generate(schema_json, Config {
    namespace_name: "availability",
    schema_name: "Checkout",
    fields_name: .None,
    conditions_name: .None,
})?
```

`parse_schema(schema_json)` returns the validated internal `Schema`.

### Profile API

```blood
// Parse a profile document; issues are returned normalized (deduped, sorted).
let r: ProfileResult = parse_profile(profile_json)?

// Fail-closed generation: when definition issues exist, generate_profile fails
// with ProfileError { message, issues } carrying the typed issue list.
let src: str = generate_profile(profile_json, cfg)?

// Composed mode from separate documents.
let src: str = generate_composed(umpire_json, value_schema_json, cfg)?
```

Profile definition validation enforces the closed Profile v1 vocabulary: exact
top-level keys, `$schema`/`profileVersion`, a closed JSON Schema Draft 2020-12
keyword allowlist, local `$defs` references (no dangling, cyclic, or external
refs), tagged-union discriminator rules, cross-field correspondence between
`valueSchema.properties` and `umpire.fields`, `isEmpty` compatibility,
default-value validation, safe integer bounds, and generated symbol collision
checks. Issues use exact `{ code, path }` JSON Pointer tuples.

The merged generator emits one self-contained file: named structs for objects,
real enums for string/number/bool enums, tagged-union enums for discriminated
`oneOf` branches, `StructuralIssue`, `validate_<snake>_json` (raw JSON
validation), and `decode_<snake>` (strict typed decode) — with Umpire
availability (`check`, `challenge`, `FieldStatus`, `<Schema>Availability`)
evaluated directly over the richer structural field types, and zero duplicate
declarations.

## Project Layout

| File | Purpose |
|------|---------|
| `main.blood`, `cli.blood` | CLI entrypoint, flag parsing, output path/name derivation |
| `profile.blood` | Public profile API: `parse_profile`, `parse_composed`, `generate_profile`, `generate_composed`, `ProfileError` |
| `profile_validate.blood` | Closed-vocabulary definition validation and issue normalization |
| `profile_util.blood` | Shared JSON pointer/object helpers for profile validation and structgen |
| `structgen_build.blood` | Structural IR types (`StructSpec`, `StructTypeDef`, ...) and valueSchema → IR builder |
| `structgen_emit.blood` | Structural Blood emission: enums, tagged unions, validators, decoders |
| `structural.blood` | Merged structural + availability generation |
| `codegen.blood` | Top-level `generate`, structs, availability serialization, check/challenge emission |
| `schema.blood`, `schema_parse.blood` | Closed-member v1.2.0 parsing and validation |
| `infer.blood` | Field/condition type inference and helper-need tracking |
| `graph.blood` | Dependency graph, cycle detection, topological order |
| `emit_expr.blood` | Expression DSL to Blood expressions |
| `emit_checkops.blood` | Portable check operators and default messages |
| `emit_rules.blood` | Rule evaluation, oneOf/anyOf/eitherOf, fair rules, requires |
| `naming.blood` | Identifier casing, keyword escaping, string/number literals |
| `error.blood` | Shared `Error` type |
| `conformance_tests.blood` | Generates, compiles, and runs every `spec/conformance/` fixture |
| `profile_conformance_tests.blood` | Profile definition-failure and positive-fixture conformance over `spec/profiles/conformance/` |
| `codegen_tests.blood` | Unit tests for naming, inference, CLI, cycles, challenge |

## Generated Output

For a schema named `Checkout` in namespace `availability`, the tool emits:

- `CheckoutFields` — one `Option<T>` field per schema field, with `default()` and `from_json_object(obj)`
- `CheckoutConditions` — one `Option<T>` field per declared condition, with `default()` and `from_json_object(obj)`
- `CheckoutAvailability` — one `FieldStatus` per field plus `active_<group>` branch fields, with `to_value(a)`
- `FieldStatus` / `FieldStatus.to_value` — exact conformance status shape, omitting `valid` and absent `error`
- `check(f, c, prev)` — pure evaluation (no Fs/Env/Net effects), returning `CheckoutAvailability` or failing with `Error` when a referenced runtime condition is missing
- `challenge(field, f, c, prev)` — explains status and rule reasons for one field

### Field types

A field's `isEmpty` and usage determine its Blood type:

- `"string"` → `Option<str>`, `"number"` → `Option<f64>`, `"boolean"` → `Option<bool>`
- `"array"` → `Option<Vec<str>>` when every `contains` value is a string, `Option<Vec<f64>>` when every value is a number, and `Option<Vec<std.json.Value>>` when there is no `contains` constraint or the values mix types
- `"object"`, `"present"`, or untyped fields that may hold arbitrary JSON → `Option<std.json.Value>`
- Validators and `check` rules infer concrete types (`email`/`url`/`matches` → `str`, `min`/`max`/`range`/`integer` → `f64`); standalone `minLength`/`maxLength` stays `Option<std.json.Value>` because it accepts both strings and arrays

Non-`matches` schemas emit zero external dependencies (pure `std`). Schemas using `matches` compile patterns with `regex.Matcher`.

## Development

```bash
make test    # sync fixtures if needed, then blood test
make check   # blood check && blood lint
make build   # blood build umpire_gen.main -o umpire-blood-gen
```

The conformance suite loads `spec/conformance/index.json` (or `$UMPIRE_SPEC_CONFORMANCE_DIR`), generates code for every fixture, compiles and runs it in a temporary Blood package, and compares `Availability.to_value()` against each fixture's `expectedAvailability`.

The profile conformance suite loads `spec/profiles/conformance/index.json` (or `$UMPIRE_SPEC_PROFILES_CONFORMANCE_DIR`), asserts fail-closed `ProfileError` with exact `{ code, path }` issues for every definition failure, and for every positive fixture compiles and runs the generated file, comparing `validate_<snake>_json` output against `expectedStructure` and `decode` + `check` output against `expectedAvailability`.
