# The review screen

The review screen opens after the first check. It shows the findings and the decisions that you must make.

## The first check

The first check shows a progress window with the step, a bar and the time. To stop the check, press Esc or click the button.

![The progress window](https://raw.githubusercontent.com/south-asian-canadian-digital-archive/workbench-preprocessor/main/docs/screenshots/03-checking.png)

Later checks run in the background. The status line shows their progress. You can read and decide findings while a check runs.

## Views

Press `Tab` or `l` to go to the next view, and `h` to go to the previous view. You can also press `1`, `2` or `3`.

| Key | View | Content |
|---|---|---|
| `1` | Findings | Errors, warnings, information and fixes. |
| `2` | Tree | The collection, components and items, as organise will make them. |
| `3` | New terms | The terms that the ingest will add to the site. |

![The Findings view](https://raw.githubusercontent.com/south-asian-canadian-digital-archive/workbench-preprocessor/main/docs/screenshots/04-review.png)

The detail pane shows more about the selected finding.

![The Tree view](https://raw.githubusercontent.com/south-asian-canadian-digital-archive/workbench-preprocessor/main/docs/screenshots/06-tree.png)

![The New terms view](https://raw.githubusercontent.com/south-asian-canadian-digital-archive/workbench-preprocessor/main/docs/screenshots/07-new-terms.png)

organise never adds SACDA Thesaurus terms. A thesaurus value must be a term that is on the site.

## Findings

| Label | What to do |
|---|---|
| `error` | Change the sheet. organise cannot write the bundle while an error remains. |
| `warning` | Read it. A warning with `[?]` is a suggestion: press `y` to use the fix, or `n` to keep the value of the sheet. |
| `info` | Information only. |
| `fixed` | A safe fix that organise uses. |

Each decision shows a box: `[?]` is not decided, `[✓]` uses the fix, `[–]` keeps the value.

### Term suggestions

![A term suggestion](https://raw.githubusercontent.com/south-asian-canadian-digital-archive/workbench-preprocessor/main/docs/screenshots/05-term-suggestion.png)

A term suggestion shows these items:

- the value in the sheet
- the existing term that is near to it, with its term number and a link to it on the site
- the reason: a spelling mistake (with the number of letters), singular and plural, accents or capitals, or word order

`y` uses the existing term. `n` adds the value of the sheet as a new term.

One decision applies to all rows with the same value and the same suggested term. For example, 52 rows of "Masjid" → "Masjids" need one key press.

organise does not add terms to the vocabularies in `protected_vocabularies` (`config/templates/common.yml`). For these, `n` is not available. Use the existing term, or change the sheet.

### Rows and files that do not pair

organise lists the rows and files that do not pair. Each list shows the row numbers and identifiers, or the file names.

- rows with no file
- rows that name a file that is not in the files folder
- files that no row uses

| Key | Result |
|---|---|
| `y` | Skip them. organise lists them in the bundle, in `skipped-rows.csv` or `unmatched-files.csv`. |
| `n` | Ingest them. A row has no media, or no missing file. Each unused file becomes an item, with its identifier as the title. |

The `n` choice for unused files is available only when each file name is an identifier with a known parent.

## Keys

| Key | Action |
|---|---|
| `y` | Use the fix. |
| `n` | Keep the value of the sheet. |
| `a` | Use all suggestions that are not decided. |
| `o` | Open the link of the finding in the browser (LCSH or LC heading, the site term, or an id.loc.gov search). |
| Space | On the New terms view: include or exclude the authority link of the term. |
| `L` | On the New terms view: include or exclude all authority links. |
| `c` | Check again with your decisions. The label shows "re-check (needed)" after a change. |
| `r` | Read the sheet and the site again. Use it after you change the sheet. |
| `s` | Change the rows. See [The pick screen](The-pick-screen#part-of-a-sheet). |
| `f` | Change the files folder. organise reads the sheet again. |
| `t` | Give a title to a collection that is not in the sheet and not on the site. |
| `w` | Write the bundle. |
| `i` | Write the bundle and ingest it. |
| `Tab`, `l` / `h` | Next view / previous view. |
| Esc | Stop the check that runs, or go back to the pick screen. |

organise does not check again until you press `c`. `w` and `i` show only when these conditions are true:

1. The last check includes all your decisions.
2. No decision remains.
3. No error remains.

![Ready to write](https://raw.githubusercontent.com/south-asian-canadian-digital-archive/workbench-preprocessor/main/docs/screenshots/08-ready.png)

When you change the rows with `s`, organise uses the sheet and the site data that it has. This takes about one second. Your decisions stay with their rows, by identifier.

## After you write

The next screen shows the bundle folder. Press `i` to ingest now, or Enter to finish. You can ingest the bundle later with `organise ingest <bundle-folder>`.

## Prod

The prod site has `confirm = true` in `sacda.toml`. Before organise writes to prod, you must type the site name in full. `--yes` skips this question.
