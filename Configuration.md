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
- `waf_reencode`: the firewall check before an ingest. See [Firewall check](#firewall-check).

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

### Firewall check

The firewall in front of prod (F5 Distributed Cloud) blocks some JPEG files. The firewall mistakes some bytes for a Windows command (`;sc`). JPEG data is almost random, so these bytes are there by chance. When the firewall blocks a file, Workbench creates the item without its media.

`waf_reencode` tells organise what to do before an ingest:

| Value | Action |
|---|---|
| `auto` | Send each JPEG to the site one time, without a login. Save each blocked JPEG again, and upload the copy. This is the value for prod. |
| `probe-only` | Send each JPEG one time. List the blocked JPEGs, and stop the ingest if there are blocked JPEGs. |
| `off` | Do not check. This is the default. |

You can set `waf_reencode` for one site (`[sites.prod]`) or for all sites (`[ingest]`). The site value is used first.

How the check works:

1. organise sends the JPEG to the same address as Workbench: `/file/upload/media/image/field_media_image`. It does not send a login, so Drupal does not save the file.
2. If the answer is the block page of the firewall, the JPEG is blocked. organise records the support ID of the block page.
3. organise makes a lossless copy without those bytes in `reencoded/` in the bundle folder. The copy has the same pixels and the same metadata (EXIF, XMP, ICC profile, IPTC, comments). Only the compression codes are different. If a thumbnail in the metadata has those bytes, organise changes its codes too. Then organise sends the copy. If the firewall blocks it, organise tries a second lossless copy.
4. If the firewall blocks both lossless copies, organise saves the JPEG again at quality 95, then 92, then 90. It does this also for a JPEG that cannot have a lossless copy, for example a progressive JPEG. If the firewall blocks all the copies, organise asks before it ingests anything: leave out the items with these files, or stop. `--skip-blocked` leaves them out without a question. organise never uploads the original file in place of a copy.
5. The bundle CSVs then name the copy. `reencoded/manifest.csv` records the original, the copy, the md5 checksum of each, the quality and the support IDs.

organise sends only JPEG files. organise can fix only JPEG files, and it must send all of a file for the check. Other files that the firewall blocks fail in the ingest. Use `organise repair-media` for them (see [Command line](Command-line)).

The checks go one at a time, with a short pause between them, because the site has few PHP workers. organise records each JPEG that passes in `g/logs/organise/<site>-firewall-passed.txt` (md5 checksum and size). It does not send that JPEG again before an ingest. `organise repair-media` sends the failed files again in all cases. If the firewall rules change, delete this file. If the site does not answer 5 checks in sequence, the ingest stops. To skip the check for one ingest, use `--no-firewall-check`.

## config/schema.toml

`schema.toml` describes the site: the fields of each content type, the required fields, the vocabularies and the media types with their extensions. `scripts/gen_schema.py` makes it from the `config/sync` folder of the site. Do not change it by hand.

## config/templates/

The templates of the Workbench configs. organise uses them to write the configs of each bundle. `common.yml` also holds `protected_vocabularies`. organise does not add terms to these vocabularies.
