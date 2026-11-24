# Install and update

## The setup script

The SACDA setup script prepares a computer for ingests. It also updates an existing install. Run it again to get new versions.

**Windows** (PowerShell):

```powershell
$UpdateUrl = "https://sacda.ufv.ca/static/update.ps1"; irm $UpdateUrl | iex
```

**macOS / Linux** (Terminal):

```bash
curl -fsSL https://sacda.ufv.ca/static/update.sh | sh
```

Links to the files: [update.ps1](https://sacda.ufv.ca/static/update.ps1), [update.sh](https://sacda.ufv.ca/static/update.sh).

The script does these steps:

1. It installs uv and Python.
2. It downloads Islandora Workbench and the SACDA configuration (`g/`).
3. It installs `organise` and adds it to your PATH.
4. It runs `organise doctor`.

If `organise doctor` finds a problem, the script says "not ready to ingest yet". Read the lines that start with `!!`.

## Credentials

Each site has a credentials file in `g/`. The files are not in git.

| Site | File |
|---|---|
| dev | `credentials-isle.yml` |
| test | `credentials-ufv-tst.yml` |
| prod | `credentials-ufv-prd.yml` |

Get the files from the SACDA admin. Copy them into the `g/` folder. You need only the files for the sites that you use. organise skips a site that has no credentials file.

## Install only organise

The release installer installs or updates only `organise`. It does not install Workbench or `g/`.

```bash
curl -fsSL https://github.com/south-asian-canadian-digital-archive/workbench-preprocessor/releases/latest/download/install.sh | sh
```

```powershell
irm https://github.com/south-asian-canadian-digital-archive/workbench-preprocessor/releases/latest/download/install.ps1 | iex
```

The installer does these steps:

1. It selects the build for your system.
2. It compares the build with `SHASUMS256.txt`. It stops if the checksum is wrong.
3. It puts `organise` on your PATH.
4. It finds the `g/` folder and records its path.
5. It runs `organise doctor`.

## organise doctor

`organise doctor` checks the computer and each site. Run it after an install, or when an ingest fails before it starts.

It checks these items:

- the `g/` folder, and the settings file
- `config/sacda.toml` and `config/schema.toml`
- Islandora Workbench and uv
- for each site: the connection, JSON:API and the login

Each line starts with a mark. `ok` is good. `!!` is a problem. A line with no mark is a note, for example "no credentials file - skipped". The last line says "Ready." or "Not ready".

`organise doctor --site test` checks only one site.
