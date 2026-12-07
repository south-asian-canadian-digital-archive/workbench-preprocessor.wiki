# Checks and fixes

organise checks each sheet against the live site through JSON:API. It does not change the site during a check.

## Checks

| Area | Check |
|---|---|
| Site | The site answers. JSON:API is on. The login works. Collections use archival components. |
| Columns | Each column maps to a field. organise suggests a field for a header that is near a field name (capitals, `_`, no `field_`, typing errors, plurals). |
| Structure | Identifiers are valid. Each row has a title. organise counts the items that are on the site already, and leaves them out. See [Items already on the site](The-review-screen#items-already-on-the-site). |
| Files | Rows and files pair. The files are in the files folder. The site accepts each extension. No file is a derivative. |
| Dates | Each date is valid EDTF. |
| Terms | Each value matches a term on the site, by name or by authority URI. |
| Sizes | No file is larger than the upload limit of the site (`max_upload_mb`). |

## Dates

organise changes these common date forms to EDTF:

| Sheet | EDTF |
|---|---|
| `05/1978` | `1978-05` |
| `1970s` | `197X` |
| `c. 1975` | `1975~` |
| `1975-1979` | `1975/1979` |
| `May 1979` | `1979-05` |

## Terms

organise looks for each value in all the vocabularies that the field allows. A new term goes to the vocabulary that `sacda.toml` names for the field.

organise sends all the values of the sheet to the site in one request (`/api/organise/term-matches` in the `sacda_modules` module). The site returns the terms that each value could be, and organise chooses with its own rules. organise does not download the vocabularies. If the site does not have the module, or the request fails, organise downloads the vocabularies, as before. The progress text says why, for example "the site can't match terms itself (no term-matches endpoint in its sacda_modules yet) - downloading vocabularies instead".

For a new term, organise looks for an authority link:

- for subjects: the LCSH heading
- for names: the LC name heading
- for an `sh...` or `n...` identifier in the sheet: the heading of that identifier
- for a heading in `lcsh_terms`: an identifier in `lcsh_identifier` that names the heading exactly. See [Prepare a spreadsheet](Prepare-a-spreadsheet#columns).

A link from an identifier can also find an existing term: a term on the site with the same link. This happens only when the identifier names the heading exactly.

A new term without a link is information, not a warning. Most SACDA terms have no link.

organise never adds SACDA Thesaurus terms. If a thesaurus value is not on the site, organise shows an error.

If id.loc.gov does not answer (for example, when it limits requests), organise does not try again in the same run. This keeps a check again to about one second. Press `r` to try again.

If a term has a link but the vocabulary on the site cannot show `field_authority_link`, organise shows an error. It never removes the link. See [Troubleshooting](Troubleshooting#field_authority_link).

## Fixes

There are two types of fix:

- **Safe fixes** are on. Examples: EDTF dates, capitals, an identifier changed to its heading.
- **Suggestions** are off until you accept them. Examples: typing errors in columns or terms. Press `y` or `a` on the screen, or use `--accept-suggestions`.

Fixes change the bundle. They never change the sheet.
