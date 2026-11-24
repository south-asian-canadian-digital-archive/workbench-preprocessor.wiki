# Configuration

The configuration is in the `g/` folder. organise finds `g/` itself. If it cannot, use `--g <DIR>`.

## config/sacda.toml

`sacda.toml` holds the sites, the ingest defaults and the field rules. It holds no passwords.

### Sites

| Site | Host | Notes |
|---|---|---|
| `dev` | `https://isle.dvnl.work` | The default. Uploads stop at 100 MB. |
| `test` | `https://sacda-test.ufv.ca` | |
| `prod` | `https://sacda.ufv.ca` | `confirm = true`: you must type the site name. Uploads stop at 2048 MB. |

Each site has these keys:

- `host`: the site address
- `credentials`: the credentials file in `g/`
- `thesaurus_vocabulary`: the vocabulary for SACDA thesaurus terms (`sacda_thesaurus`)
- `max_upload_mb`: the largest file that the site accepts
- `confirm`: ask for the site name before an ingest

### Ingest defaults

| Key | Value | Meaning |
|---|---|---|
| `access_dir` | `access` | The files folder, relative to the sheet. |
| `subdelimiter` | `\|` | The separator between values in a CSV cell. |
| `intermediate_level` | `Series` | The level between the collection and a `File`. |
| `multi_file_model` | `Compound Object` | The model of an item with more than one file. |
| `no_file_model` | `Binary` | The model of an item with no file. |

### Fields

Each `[fields.<name>]` table tells organise how to read a term column:

- `vocab`: the vocabulary for new terms. `@thesaurus` means the `thesaurus_vocabulary` of the site.
- `relator`: the relation type, for example `relators:cre` for a creator.
- `authority`: where organise looks for a link (`lcsh` or `lcnaf`).

organise looks for existing terms in all vocabularies that the field allows. `vocab` sets only where a new term goes.

### Aliases

`[aliases]` maps old sheet headers to field names. organise uses the aliases first. It reports each rename, so you can change the sheet.

## config/schema.toml

`schema.toml` describes the site: the fields of each content type, the required fields, the vocabularies and the media types with their extensions. `scripts/gen_schema.py` makes it from the `config/sync` folder of the site. Do not change it by hand.

## config/templates/

The templates of the Workbench configs. organise uses them to write the configs of each bundle. `common.yml` also holds `protected_vocabularies`. organise does not add terms to these vocabularies.
