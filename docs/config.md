# `protoforge.yaml` reference

One file at the repo root drives the whole pipeline:

```
Drizzle schema → migrations (+ DBML docs) → TypeSpec → OpenAPI JSON → .proto
```

`protoforge` finds the file by walking up from the current directory (or use
`-c path`). Relative paths are resolved against the file's directory, and a stage's
own paths against that stage's `dir`. Forward slashes work on every OS.

Every option has a default; a section that is **absent** disables its stage, and a
section that is present but empty (`openapi:`) enables it with defaults. Unknown
keys are an error with a line number. The whole file is validated before anything
runs.

`protoforge config print` shows the resolved config, with defaults and `env:`
expansion applied.

## Top level

| key | default | meaning |
|---|---|---|
| `version` | `1` | Schema version. Must be `1`. |
| `env_file` | — | dotenv file loaded into every child process (and used for the variable named by `migration.database_url_env`). It does not override variables already set in the environment. A missing file is ignored. |
| `env` | — | Map of extra variables. Values support `${VAR}` expansion against the process environment plus `env_file`. These **do** override. |
| `tools` | auto | See [tools](#tools). |
| `migration`, `typespec`, `openapi`, `proto` | absent | Stage sections, described below. |
| `specs` | one spec `main` | One entry per service. See [specs](#specs). |
| `pipelines` | see below | Named stage sequences. |

## `tools`

Each value is a command line, split into argv shell-style (quotes work) but never run
through a shell. All of them are optional.

| key | default resolution |
|---|---|
| `node_runner` | From the nearest lockfile: `pnpm-lock.yaml` → `pnpm exec`, `bun.lock(b)` → `bunx`, `yarn.lock` → `yarn exec`, `package-lock.json` → `npx`; otherwise `npx`. |
| `drizzle_kit`, `drizzle_docs`, `tsp`, `openapi_format`, `spectral` | npm tools. Resolution order: this override, then the nearest `node_modules/.bin` from the stage dir up to the repo root, then `PATH`, then `<node_runner> <bin>`. |
| `ts_runner` | Runs the embedded Drizzle→TypeSpec script, which imports your TypeScript schema, so it must be TS-aware. Default: `tsx` (project `node_modules` or `PATH`), then `bun`, then `node` ≥ 24 (native type stripping). The `node` fallback only works if the schema's relative imports have explicit `.ts` extensions; it cannot resolve the extensionless imports in a typical Drizzle schema. |
| `openapi_generator` | This override, then `openapi-generator-cli` on `PATH`. Examples: `java -jar /opt/openapi-generator-cli.jar`, `npx @openapitools/openapi-generator-cli`. |

On Windows, `PATHEXT` is honoured, so `pnpm.cmd` and `npx.cmd` shims are found.

## `migration`

| key | default | meaning |
|---|---|---|
| `dialect` | `postgresql` | `postgresql` or `sqlite`. Picks the driver for `post_push_sql` and the `doctor` check, and is the default of `docs.dialect`. Set it to match `drizzle.config.ts` (`protoforge init` detects it). |
| `database_url_env` | `DATABASE_URL` | Name of the environment variable holding the database location, for both dialects. `post_push_sql`, `doctor` and their error messages use it. For `sqlite` the value is `file:./x.db`, `sqlite:./x.db`, `./x.db` or an absolute path; a relative path resolves against `dir`. `libsql://`, `http(s)://` and `:memory:` are rejected. |
| `dir` | `migration` | Drizzle project directory. |
| `drizzle_config` | `drizzle.config.ts` | Passed as `--config`. |
| `drizzle_out` | `drizzle` | Drizzle's `out` directory (read by `sync`). |
| `generate` | `false` | `drizzle-kit generate`. |
| `push` | `false` | `drizzle-kit push`. |
| `migrate` | `false` | `drizzle-kit migrate`. |
| `docs` | absent | `drizzle-docs generate <schema_dir> -d <dialect> -f <format> -o <out> --force`. Keys: `schema_dir` (`./src/schema`), `dialect` (follows `migration.dialect`; if set it must equal it), `format` (`dbml`), `out` (`schema.dbml`). Use `docs: {}` for all defaults. |
| `post_push_sql` | — | List of SQL strings (each may hold several statements), run in **one transaction** over the database named by `database_url_env` and rolled back on any error. `DO` blocks are PostgreSQL-only; SQLite allows DDL inside the transaction, and its database file must already exist. Runs only after `push`, or explicitly with `--only post_push_sql`. |
| `sync` | absent | Replaces `sync.sh`. For each `<drizzle_out>/<name>/migration.sql`, writes `<to>/<name><suffix>` with backticks turned into `"` and `--> statement-breakpoint` lines removed. Keys: `to` (required, relative to `dir`), `suffix` (`.up.sql`), `extra_replace` (rules, see below). Only the *contents* of `to` are cleaned (dotfiles are kept). Refuses `/`, `$HOME`, or anything outside the repo root. |
| `run_after` | — | [Escape-hatch commands](#run_after). |

Steps: `generate` → `docs` → `push` → `post_push_sql` → `migrate` → `sync` → `run_after`
(the order of the original task pipeline).

## `typespec`

| key | default | meaning |
|---|---|---|
| `dir` | `openapi` | TypeSpec project, shared by every spec. `compile` runs `tsp compile <specs.<name>.entry>` here once per spec. If `<dir>/tspconfig.yaml` is missing, a built-in one is used (`@typespec/openapi3`, JSON, OpenAPI 3.0.0, `output-dir: {cwd}`). The emitted `@typespec/openapi3/openapi.json` is moved to the spec's `output`, and `@typespec/` is removed. An entry that declares more than one `@service` is an error: give each service its own spec. |
| `from_drizzle` | absent | Runs the embedded Drizzle→TypeSpec generator. Its paths are relative to `typespec.dir`. |
| `run_after` | — | Escape hatch. |

`from_drizzle` keys:

| key | default | meaning |
|---|---|---|
| `schema_dir` | `../migration/src/schema` | Directory of Drizzle `*.ts` schema files. |
| `out` | `src/_generated/db.tsp` | Generated file. |
| `namespace` | `DbSchema` | TypeSpec namespace. |
| `read_only_columns` | `[id, created_at, updated_at]` | Columns that get `@visibility(Lifecycle.Read, Lifecycle.Delete)`. |
| `require_docs` | `warn` | Columns without a `//` doc comment: `warn` prints a warning, `error` fails without writing, `off` stays silent. |

Doc comments are read from the schema source with a small TypeScript parser, not
line regexes. A column's doc is the `//` run directly above its property (no blank
line in between), a `/** ... */` block above it, or a `//` comment at the end of its
line. Spread columns are resolved like JavaScript does it: `...base`,
`...ns.base` (namespace import), `...timestamps()` (helper returning an object) and
`...{ ... }` work across files and through aliased imports, and a later
member overrides an earlier one. Tables may be written as `pgTable("t", { ... })`,
`pgTable("t", (t) => ({ ... }))`, `schema.table("t", { ... })`, `sqliteTable("t", { ... })`
or `sqliteTable("t", (t) => ({ ... }))`. Columns are matched by property key.

Two hints can sit among the doc lines (lines starting with `@` are never part of `@doc`):

| hint | emits | notes |
|---|---|---|
| `@example <typespec value>` | `@example(<value>)` | any number per column |
| `@format <name>` | `@format("<name>")` | at most one per column. Repeating the column type's own format (a pg `uuid`) emits it once; contradicting it fails. On an array column it is ignored with a warning. Use `// @format uuid` on SQLite text ids. |

The dialect is detected from the exported tables: `pg-core` and `sqlite-core` tables
in one schema directory are an error. For SQLite, `text({ enum: [...] })` becomes a
named enum `<Singular table><Column>` (identical ones merge, a name clash with other
values fails), and the other columns map as in the README's SQLite table.

How it runs: the script is extracted to
`<project>/.protoforge-cache/drizzle-to-tsp.<hash>.mts`, where `<project>`
is the nearest ancestor of `schema_dir` that has `node_modules/drizzle-orm`. That way
`drizzle-orm` resolves from **your** dependencies. The parameters go in as one JSON
argument, and the file is deleted afterwards (kept with `--verbose`).

Steps: `from_drizzle` → `compile` → `run_after`.

## `openapi`

| key | default | meaning |
|---|---|---|
| `dir` | `openapi` | Directory holding the documents (each spec's `output` is relative to it). |
| `format` | `false` | `openapi-format --configFile oaf-config.yaml -o <output> <output>` for each spec. Without `<dir>/oaf-config.yaml`, a built-in config is used. |
| `go_tags` | `false` | Injects `x-protoforge-extra-tags` (`validate` and `jsonschema` tags) in Go, byte-identical to the former `transform_openapi.py`. |
| `lint` | — | Spectral ruleset path, used only by `--only lint`. |
| `run_after` | — | Escape hatch. |

Steps: `format` → `go_tags` → `lint` (only with `--only`) → `run_after`.

## `proto`

| key | default | meaning |
|---|---|---|
| `dir` | `proto` | Working dir for `openapi-generator-cli`. |
| `registry` | `registry` | Generator output root (relative to `dir`). |
| `templates` | embedded | Directory with `api.mustache` / `model.mustache`. By default the embedded templates are used, with `models.v1.` rewritten for `proto_package`. |
| `proto_package` | `v1` | Version of the shared models package: `package models.<v>;` in `registry/models/<v>`. Also the default for `specs.<name>.proto_package`. |
| `go_package_root` | `proto` | Gives `option go_package = "<root>/models/<v>;models<v>";` and, for services, `"<root>/services/<name>/<v>;<name><v>"`. |
| `well_known` | `{DateTime: google.protobuf.Timestamp}` | Passed as `--type-mappings` plus matching `--import-mappings` (models pass only, as before). |
| `any_type` | `google.protobuf.Any` | Replaces `AnyType` and its `any_type.proto` import. |
| `drop_imports` | `[]` | Import stems (prefix match) whose `import` lines are deleted, e.g. `todo_object_mapping`, `common_error_error`. |
| `flatten_requests` | `false` | Inlines model fields into `*Request` messages. A Go port of `flatten_services.py`. |
| `extra_replace` | — | Rules applied to `registry/models/<v>` and each `registry/services/<name>/<v>` after flattening. |
| `codegen` | absent | `{enabled: false, commands: ["buf generate"]}`, run in `dir`. |
| `run_after` | — | Escape hatch. |

Steps: `models` → `services` → `flatten` → `extra_replace` → `cleanup` (removes
`<dir>/.tmp`) → `codegen` → `run_after`.

### Streaming rpcs

Mark an operation with `x-protoforge-stream` to emit a streaming rpc (needs the
embedded `api.mustache`, or a custom one that emits the same marker):

| value | generated |
|---|---|
| `server` | `rpc X (XRequest) returns (stream XResponse);` |
| `client` | `rpc X (stream XRequest) returns (XResponse);` |
| `bidi` | `rpc X (stream XRequest) returns (stream XResponse);` |

In TypeSpec: `@extension("x-protoforge-stream", "server") op runEvent(...): ...;`
Any other value fails the `services` step.

Each generator run is
`openapi-generator-cli generate -g protobuf-schema --global-property models|apis` on
one spec's document. The `*.proto` files it writes get the built-in normalisations
that replace the old `sed -i` chain, then:

- `models` deletes `registry/models/<v>` and runs once for **every** spec, even with
  `--spec`, so building one service never drops another's models. Every file lands in
  the shared `registry/models/<v>`. A model emitted by several specs (say
  `common_error_error.proto`) is written once, and the step fails if the specs produce
  different content for it. The generator's header comment (document title and
  version) is ignored in that check; the file keeps the header of the first spec by name.
- `services` runs for each selected spec into `registry/services/<name>/<v>`
  (`package services.<name>.<v>;`). A full run deletes `registry/services` first, so
  a removed spec leaves nothing behind; with `--spec` only that spec's directory is
  replaced.

## `specs`

One entry per service (API). The map key is the spec name (`^[a-z][a-z0-9_]*$`); it
appears in the proto package and paths.

| key | default | meaning |
|---|---|---|
| `entry` | required | Passed to `tsp compile`, relative to `typespec.dir`. It must declare exactly one `@service`. |
| `output` | `<name>.openapi.json` | Compiled OpenAPI JSON, relative to `openapi.dir` (to `typespec.dir` when there is no `openapi` section). Must differ between specs. |
| `proto_package` | `proto.proto_package` | Version segment of this spec's services: `package services.<name>.<v>;` in `registry/services/<name>/<v>`. The models package version stays `proto.proto_package`. |

Without `specs`, there is a single spec `main` with `entry: ./src` and
`output: openapi.json`.

```yaml
typespec:
  dir: api                         # one TypeSpec project; shared models live in it
  from_drizzle: {}                 # runs once
specs:
  core:   { entry: ./src/core/main.tsp }                       # api/core.openapi.json
  pdf:    { entry: ./src/pdf/main.tsp, proto_package: v2 }     # services.pdf.v2
```

The `openapi` and `proto` settings (`format`, `go_tags`, `flatten_requests`,
`extra_replace`, ...) apply to every spec alike. `go_tags` is deliberately not per spec:
it changes the generated models, and the models are shared.

Limit `typespec.compile`, the `openapi` steps and the per-spec `proto` steps to some
specs with `--spec`:

```
protoforge run api --spec pdf
protoforge run api --spec core,pdf
```

## `pipelines`

Defaults (you can override or add to them):

```yaml
pipelines:
  api: [typespec, openapi, proto]
  sql: [migration]
  all: [sql, api]
  preview: [migration.docs, typespec, openapi]   # docs + OpenAPI, never touches the database
  proto-gen: [typespec, openapi, proto.models, proto.services, proto.flatten, proto.extra_replace, proto.cleanup]
                                                 # schema -> proto, no codegen, no database writes
```

`proto-gen` lists steps explicitly, so `proto.flatten` runs even when
`proto.flatten_requests` is false.

Entries may name stages, single steps (`stage.step`) or other pipelines. A step
entry runs just that step, even one that is off by default (e.g. `openapi.lint`):

```yaml
pipelines:
  drizzle-docs: [migration.docs]                    # generate drizzle docs only
  drizzle-to-tsp: [typespec.from_drizzle]           # Drizzle -> TypeSpec only
  openapi-only: [typespec.compile, openapi]         # compile TypeSpec -> OpenAPI, then post-process
  check: [typespec.from_drizzle, typespec.compile, openapi.lint]
```

Steps per stage: see the README. The same references work on the command line:
`protoforge run typespec.from_drizzle`. Cycles and unknown names are rejected,
and a pipeline must not share a name with a stage. A stage whose section is absent is
skipped with a warning.

## `extra_replace` rules

```yaml
extra_replace:
  - { glob: "*.proto", from: "literal", to: "replacement" }
  - { glob: "*.proto", regex: '(\w+)_v1', to: "${1}_v2" }    # Go RE2, applied to the whole file; use (?m) for ^/$ per line
  - { glob: "services/*.proto", delete_line_matching: '^// TODO' }
```

A glob without `/` matches the base name; one with `/` matches the path relative to
the rule's base dir. Rules apply in order, and a file is rewritten only when its
content changed.

## `run_after`

```yaml
run_after:
  - buf lint                                  # argv, no shell: portable
  - { cmd: "echo done > .stamp", shell: true } # opt-in: sh -c / cmd /C
```

These are an escape hatch for edge cases, not the intended path. Plain strings are
split into argv and executed **without** a shell, so they behave the same on Windows.

## Commands and flags

```
protoforge init [--force]
protoforge run [pipeline|stage ...]            # default: all
protoforge stage <name> [--only step[,step]]   # e.g. stage openapi --only format
protoforge doctor
protoforge config print
protoforge version

global: -c/--config, --dry-run, --verbose, --no-color, --continue-on-error,
        --spec name[,name]                     # limit per-spec work (see specs)
```

`--dry-run` prints every command (with its working dir) and every native file
operation, and changes nothing.
