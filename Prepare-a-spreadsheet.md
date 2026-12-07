# Prepare a spreadsheet

organise reads the archivists' spreadsheet layout. You do not need to rename columns for Workbench.

## File types

organise reads CSV, TSV, Excel, ODS and Google Sheets links.

- An Excel or ODS file can have more than one worksheet. organise reads the first worksheet. Use `--sheet <name>` to read a different one.
- A Google Sheet must be shared as "anyone with the link". organise downloads a new copy for each check.
- organise reads CSV files in UTF-8 or Windows-1252.

## Cells

organise cleans each cell. It removes spaces at the start and end. It removes `#VALUE!`. It repairs non-breaking spaces and broken accents (mojibake).

In term cells, `;` and `|` both separate values.

## Columns

organise maps each header to a Drupal field. It uses these rules, in this sequence:

1. The `[aliases]` list in `config/sacda.toml`. For example, `itemTitle` becomes `title`, `date` becomes `field_edtf_date` and `creator` becomes `field_linked_agent`.
2. The field name without `field_`, in any case or in camelCase. For example, `extent` and `custodialHistory`.
3. The field label. For example, `Subject (Topical)`.

organise ignores working columns, for example `notes`, `Cataloguer's Notes`, `SB`, `datetype`, `levelOfDescription` and blank headers. The list is `[sheet] ignore_columns` in `sacda.toml`.

If a header matches no field, organise shows an error. If the header is near a field name, it suggests that field.

Some columns have special rules:

| Column | Rule |
|---|---|
| `lcsh_identifier` | Gives authority links to the headings in `lcsh_terms`. organise always ingests the headings in `lcsh_terms` as you wrote them. For each heading, organise looks for an identifier in the same row, in any position, whose LC heading is the same: the same letters, or the same words in a different sequence. A heading that is only near gets no link ("Cars" is not "Cats"). Each identifier gives a link to one heading only. That identifier gives the link of the heading when organise makes it as a new term. organise does not use an identifier that names no heading. It shows a warning: "ID(s) … match none of the headings written … - not used; the headings are ingested as written". The warning also says if id.loc.gov does not know the identifier, or did not answer. If a row has identifiers but no `lcsh_terms`, organise uses the headings of the identifiers. |
| `fondsCollectionTitle` | The title for a collection that is not in the sheet and not on the site. |
| `accessIdentifier` | The access file name without its extension. |
| `file` | The access file name. |
| `field_archival_level` | Sets the level of a row. This replaces the level from the identifier. |

Place keys such as `vancouver_bc` become place names (`Vancouver`).

## Identifiers make the tree

The identifier of each row sets its place in the tree.

| Identifier | Meaning |
|---|---|
| `2024_19` | A collection |
| `2024_19_01` | A component in the collection |
| `2024_19_01_02` | A component in that component |
| The longest identifiers | Items |

There is no limit to the depth.

- A row that ends with `_00` or `_000` describes its container. A row that other identifiers extend also describes a container.
- If no row describes a container, organise makes the container. It uses the items' `fileTitle` as the title.
- The top level is `Collection`. A component that holds items is `File`. A level between them is `Series`.
- Rows with the same item identifier make one item with more than one file. That item is a `Compound Object`, with one part for each file.
- The media type of the file sets the item model: Image, Audio, Video, Digital Document or Binary. An item without a file is Binary.

If the collection is not in the sheet, organise looks for it on the site. Then it adds the new rows to that collection. If the collection is not on the site, it needs a title. Press `t` on the review screen, or use `--collection-title`.

## Access files

Put the access files in a folder named `access` next to the sheet. You can also select a different folder with `f` on the screen, or with `--access-dir`.

organise searches all subfolders. The folder structure does not need to match the tree.

organise finds the file for a row in one of two ways:

- **File column** (default): the `file` column, or `<identifier>.<ext>` if the column is empty.
- **Identifier only**: always `<identifier>.<ext>`. organise ignores the file column. Press `m` on the pick screen, or use `--files-by-identifier`. SACDA staging uses this rule.

The site must accept the file extension. organise does not accept derivative files.

## Example sheets

`g/data/examples/` has an example for each case: a full collection, additions to an existing collection, deep nesting and a sheet with errors. `make_examples.py` makes them again.
