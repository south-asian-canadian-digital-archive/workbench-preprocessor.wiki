# Command line

```
organise [OPTIONS] [SHEET] [COMMAND]
```

With no arguments in a terminal, organise opens the [pick screen](The-pick-screen).

## Commands

| Command | Action |
|---|---|
| `organise <sheet>` | Check the sheet and open the review screen. |
| `organise doctor` | Check this computer and each site. |
| `organise ingest <bundle-folder>` | Show the plan of the bundle and ask `Ingest into <site>? [y/N]`. Then run the bundle through Workbench. All `--check` runs come first. See [Ingest a bundle](#ingest-a-bundle). |
| `organise repair-media <bundle-folder>` | After an ingest with "Media for ... not created": write `repair-media/` in the bundle folder. That bundle adds the failed files to their items. It does not make the items again. organise checks the failed files at the firewall first, and saves blocked JPEGs again. It does this check also on a site with `waf_reencode = off`. With `--no-firewall-check`, it does not do the check. Then run `organise ingest <bundle-folder>/repair-media`. |

## Options for a sheet

| Option | Action |
|---|---|
| `-s`, `--site <SITE>` | The site to check and ingest into: `dev`, `test` or `prod`. The default is `dev`. |
| `--sheet <NAME>` | The worksheet in an Excel or ODS file. The default is the first worksheet. |
| `--access-dir <DIR>` | The files folder. The default is `access` next to the sheet. |
| `-o`, `--out <DIR>` | The bundle folder. The default is `ingest-<collection>-<site>` next to the sheet. |
| `--collection-title <TITLE>` | The title for a collection that is not in the sheet and not on the site. |
| `--accept-suggestions` | Use all suggestions, not only the safe fixes. |
| `--keep-unpaired` | Ingest rows without files and files without rows. The default skips them and lists them in the bundle. |
| `--update <COLUMNS>` | Items already on the site: overwrite these fields from the sheet. Use commas between columns, or `all`. |
| `--replace-media` | Items already on the site: replace their media with the file in the files folder. |
| `--add-missing-media` | Items already on the site with no media: upload their file from the files folder. |
| `--plain` | Do not open the screen. Print the report, and write the bundle if no problem remains. |
| `--ingest` | Ingest the bundle after organise writes it. |
| `--no-firewall-check` | Do not do the [firewall check](Configuration#firewall-check) of the JPEGs before the ingest. |
| `--skip-blocked` | If the firewall blocks a file and organise cannot fix it, leave out its item and ingest the rest. Do not ask. `blocked-files.csv` in the bundle folder lists the files. |
| `--yes` | Do not ask to type the site name for prod. Only with `--plain`: the screen always asks. |
| `--files-by-identifier` | Ignore the file column. Each access file is `<identifier>.<ext>`. |
| `--only <SPEC>` | Use only some rows. See [Part of a sheet](The-pick-screen#part-of-a-sheet). |
| `--offline` | Do not connect to the site. organise checks only the structure. It does not write a bundle. |
| `--g <DIR>` | The path to the `g/` folder, if organise cannot find it. |

## Options for doctor

| Option | Action |
|---|---|
| `-s`, `--site <SITE>` | Check only this site. |
| `--yes` | Do not ask to type the site name for prod. |
| `--g <DIR>` | The path to the `g/` folder. |

## Options for ingest

| Option | Action |
|---|---|
| `--check-only` | Run only the Workbench checks. Workbench writes nothing to the site. The firewall check does not run. |
| `--no-firewall-check` | Do not do the [firewall check](Configuration#firewall-check) of the JPEGs. |
| `--skip-blocked` | If the firewall blocks a file and organise cannot fix it, leave out its item and ingest the rest. Do not ask. `blocked-files.csv` in the bundle folder lists the files. |
| `--yes` | Do not ask before the ingest: no y/N question, and no site name for prod. |
| `--g <DIR>` | The path to the `g/` folder. |

## Ingest a bundle

`organise ingest <bundle-folder>` first prints the plan of the bundle:

![organise ingest asks before it starts](https://raw.githubusercontent.com/south-asian-canadian-digital-archive/workbench-preprocessor/main/docs/screenshots/19-ingest-cli-plan.png)

- when organise wrote the bundle, for example "just now" or "3 days ago"
- the site and the sheet
- what the ingest creates
- the items already on the site that it updates or gives a file

Then it asks `Ingest into <site>? [y/N]`. Type `y` to start. For prod, it asks you to type the site name instead. `--yes` skips the question. `--check-only` does not ask.

An old bundle can be out of date. Before it creates anything, the ingest reads the site again. If anything that the bundle creates is on the site already, the ingest stops with "STOPPED - nothing was ingested". Check the sheet again to write a new bundle. See [The ingest screen](The-ingest-screen#steps-of-an-ingest).

## Examples

```bash
organise                                    # open the pick screen
organise sheet.xlsx --site test             # check a sheet against test
organise sheet.csv --site test --plain      # print the report, no screen
organise sheet.csv --only 12-40 --site test # only rows 12 to 40
organise ingest ingest-2024_19-test         # ingest a bundle
organise ingest ingest-2024_19-test --check-only
organise repair-media ingest-2024_19-prod   # add media that failed
organise ingest ingest-2024_19-prod/repair-media
```
