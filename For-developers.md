# For developers

## Code map

organise is a Cargo workspace. A change to the screen does not rebuild the checks.

| Crate | Package | Content |
|---|---|---|
| `crates/core` | `sacda-core` (`use sacda::...`) | All the data work, with no UI. |
| `crates/tui` | `sacda-tui` | The interactive screen. It calls only into `sacda-core`. |
| `.` | `workbench-preprocessor` | The `organise` binary: the command line and the plain mode. |

Modules in `sacda-core`:

| Module | Content |
|---|---|
| `config` | Reads `sacda.toml` and `schema.toml`. |
| `input` | Tables, Google Sheets and cell cleaning. |
| `source` | Loads and cleans a sheet. |
| `tree` | Identifiers to the tree, and the item models. |
| `precheck/` | The checks, vocabularies, fixes and `Session::settle`. |
| `authority/` | The LC lookups and their disk cache. |
| `suggest` | "Did you mean" for columns and terms. |
| `edtf` | Date parsing and fixes. |
| `site` | JSON:API client. It only reads, except to delete terms in a rollback. |
| `bundle` | Writes the bundle. |
| `run` | Runs Workbench, and stops it. The duplicate check before an ingest. |
| `rollback` | What an ingest created, and the rollback. |
| `waf` | The firewall check, the JPEG copies and `organise repair-media`. |
| `subset` | Part of a sheet (`--only`). |
| `fixity` | Reads checksum lines from the Workbench logs. |
| `progress` | Progress messages and cancel. |
| `sheets` | Google Sheets links and the settings of each sheet. |
| `doctor` | `organise doctor`. |

## Build and test

```bash
cargo build --release
cargo test --workspace
cargo test --workspace -- --ignored   # also the live id.loc.gov test
cargo clippy --workspace --all-targets
```

The tests do not need the `g/` folder.

## Release

1. Change `version` in the root `Cargo.toml`.
2. Go to Actions → **Draft release (multi-platform)** → Run workflow, with the tag (for example `v0.2.13`).
3. The workflow runs clippy and the tests. It builds Linux, Windows and both macOS targets, and writes `SHASUMS256.txt`.
4. It makes a draft release. Download the files and check them with `shasum -a 256 -c SHASUMS256.txt`.
5. Publish the draft.

The installers download the latest published release.
