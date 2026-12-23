# Files that organise writes

## The bundle

organise writes the bundle to `ingest-<collection>-<site>/`, next to the sheet. It uses the templates in `g/config/templates/`.

| File | Content |
|---|---|
| `bundle.toml` | The steps, in sequence. |
| `precheck-report.txt` | The findings and the fixes that organise used. |
| `terms-<vocab>.csv` and its config | The new terms of one vocabulary. There is one pair for each vocabulary with new terms. |
| `components.csv` and its config | The collection and its components, parents first. |
| `items.csv` and its config | The items. They run as the secondary task of the components. |
| `update.csv` and its config | Fields to overwrite on items already on the site. |
| `add-media-<type>.csv` and its config | Files to upload to items already on the site, one job for each media type. Before the ingest, organise removes the rows of items that have media now. |
| `delete-old-media.csv` and its config | The old media of items whose media organise replaces. This step runs last, and only if every upload worked. |
| `skipped-rows.csv` | The rows that organise skipped, with the reason. |
| `unmatched-files.csv` | The files that no row uses. |
| `blocked-files.csv` | The files of the items that organise left out because the site firewall blocks a file: identifier (or node ID), file, reason and support IDs. |
| `reencoded/` | Copies of the JPEGs that the firewall blocked. The CSVs name these copies. `reencoded/manifest.csv` lists each original and its copy, with md5 checksums, the quality (`lossless`, or 95, 92 or 90) and the support IDs. The original files do not change. |
| `repair-media/` | A bundle from `organise repair-media`: files that failed to upload, by node ID. |

The `field_authority_link` column is in a terms CSV only when one or more terms have a link.

## Logs

All logs are in `g/logs/organise/`.

| File | Content |
|---|---|
| `<bundle>-output.log` | All the output that the ingest screen showed. |
| `<bundle>-<step>.log` | The Workbench log of one step. |
| `<bundle>-checksums.csv` | One row for each uploaded file, with its checksum result. |
| `<bundle>-new-nodes.csv` | The new nodes, with their links. |
| `<bundle>-error-report.txt` | The debug report of a failed ingest. |
| `<bundle>-rollback.log` | The Workbench log of a rollback. |
| `<bundle>-update-backup-<time>.csv` | The values that an update overwrote, in Workbench CSV form. `<time>` is in seconds since 1970. |
| `<bundle>-repair-media-<type>.log` | The Workbench log of a `repair-media` bundle. |
| `<site>-firewall-passed.txt` | The JPEGs that passed the [firewall check](Configuration#firewall-check) on that site (md5 checksum and size). organise does not send them again. Delete the file if the firewall rules change. |

## Other files

| Path | Content |
|---|---|
| `g/rollback/` | The Workbench rollback files. |
| `sheets.json` (next to the settings file) | The Google Sheets links, and the files folder, file name rule and rows of each sheet. |
| The cache folder | Downloaded Google Sheets and id.loc.gov results. Press `c` on the pick screen to delete them. |

organise never deletes bundles, logs or rollback files.
