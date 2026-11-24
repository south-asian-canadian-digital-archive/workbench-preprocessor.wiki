# organise manual

`organise` is the SACDA ingest tool. It reads a spreadsheet, checks it against an archive site, writes an Islandora Workbench bundle and ingests the bundle.

This manual describes each screen, key, option and file. For a short start-to-finish guide, read the [README](https://github.com/south-asian-canadian-digital-archive/workbench-preprocessor#readme).

organise works only with the SACDA configuration (the `g/` folder). It does not work with other Islandora sites.

![The review screen](https://raw.githubusercontent.com/south-asian-canadian-digital-archive/workbench-preprocessor/main/docs/screenshots/04-review.png)

## Pages

1. [Install and update](Install-and-update)
2. [Prepare a spreadsheet](Prepare-a-spreadsheet)
3. [The pick screen](The-pick-screen)
4. [The review screen](The-review-screen)
5. [Checks and fixes](Checks-and-fixes)
6. [The ingest screen](The-ingest-screen)
7. [Command line](Command-line)
8. [Files that organise writes](Files-that-organise-writes)
9. [Configuration](Configuration)
10. [Troubleshooting](Troubleshooting)
11. [For developers](For-developers)

## Words in this manual

| Word | Meaning |
|---|---|
| sheet | The spreadsheet that describes one batch. It can be a CSV, TSV, Excel or ODS file, or a Google Sheets link. |
| site | An Islandora site: `dev` (isle.dvnl.work), `test` (sacda-test.ufv.ca) or `prod` (sacda.ufv.ca). |
| access file | A file to attach to an item, for example a TIFF or a PDF. |
| files folder | The folder that holds the access files for a sheet. |
| bundle | The folder that organise writes. It holds the Workbench CSVs and configs for one batch. |
| finding | A problem or a note from the check. |
| suggestion | A finding with a fix that you can accept (`y`) or refuse (`n`). |
| `g/` | The SACDA configuration folder. It holds `config/sacda.toml`, the templates and the credentials files. |
