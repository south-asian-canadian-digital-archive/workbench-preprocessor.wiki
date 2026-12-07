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

The footer shows only the keys that you can use now. Press `?` to see all of them.

![The list of keys](https://raw.githubusercontent.com/south-asian-canadian-digital-archive/workbench-preprocessor/main/docs/screenshots/15-help.png)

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
| `u` | Choose what to change on the items that are already on the site. See [Items already on the site](#items-already-on-the-site). |
| `?` | Show all the keys. Any key closes the list. |
| `w` | Write the bundle. |
| `i` | Write the bundle and show the plan. Press `i` again on the plan to start the ingest. See [After you write](#after-you-write). |
| `Tab`, `l` / `h` | Next view / previous view. |
| Esc | Stop the check that runs, or go back to the pick screen. |

organise does not check again until you press `c`. `w` and `i` show only when these conditions are true:

1. The last check includes all your decisions.
2. No decision remains.
3. No error remains.

![Ready to write](https://raw.githubusercontent.com/south-asian-canadian-digital-archive/workbench-preprocessor/main/docs/screenshots/08-ready.png)

When you change the rows with `s`, organise uses the sheet and the site data that it has. This takes about one second. Your decisions stay with their rows, by identifier.

## Items already on the site

Identifiers are unique. organise does not make an item again if it is already on the site. It skips that row. Thus you can check a sheet again after an ingest stops, and the next ingest continues with the rows that remain.

The check shows one warning with the count, for example:

> 3 of the 6 item(s) are ALREADY ON THE SITE (an earlier ingest) - they are skipped, never created again; 3 will be created (u: update their fields or media instead)

An info line for each item gives its node number. Collections and series that are on the site already also get an info line. organise adds the new items to them.

![Items already on the site](https://raw.githubusercontent.com/south-asian-canadian-digital-archive/workbench-preprocessor/main/docs/screenshots/16-already-on-site.png)

### Missing media

organise looks at the media of each item that is on the site. If an item has no media and its file is in the files folder, a finding asks:

> 1 of the 3 item(s) already on the site have no media at all, and their file is in the files folder (2099_15_01_01_003) - upload it to them? (items that have media are left alone)

Press `y` to upload the file to the item. organise does not upload a file to an item that has media.

organise looks only at items with one file. A compound item has its files on its parts.

### Update fields or media

Press `u` to open the panel. Select what to change, then press Enter:

![The panel for items already on the site](https://raw.githubusercontent.com/south-asian-canadian-digital-archive/workbench-preprocessor/main/docs/screenshots/13-update-existing.png)

- **Replace their media**: organise uploads the file from the files folder to each item first. Then it deletes the old media and its derivatives. If one upload fails, organise keeps all the old media. Only items with one file, and with the file in the folder, change.
- **Fields**: organise overwrites each selected field with the value in the sheet. Workbench skips an empty cell, so the field on the site stays as it is. Before the update, organise saves the current values to `g/logs/organise/<bundle>-update-backup-<time>.csv`. You cannot roll back an update, but you can give that file to Workbench to put the old values back.

The panel says "Nothing chosen = leave them as they are". Your choice is used from the next check.

Press `c` to check again. Then write or ingest as usual. The ingest runs Workbench's `update`, `add_media` and `delete_media` tasks after the new items.

On the command line, use `--update <columns>` (or `--update all`), `--replace-media` and `--add-missing-media`.

## After you write

After `w` or `i`, organise writes the bundle. Then it shows the plan. The ingest does not start yet.

![The plan](https://raw.githubusercontent.com/south-asian-canadian-digital-archive/workbench-preprocessor/main/docs/screenshots/17-plan.png)

The plan shows these items:

- the bundle folder and the site
- "WHAT THE INGEST CREATES (new on the site)": the number of collections, series and files, items, files and terms
- "ALREADY ON THE SITE (left alone, not created again)": the number of items that organise skips. Below it: how many of these get their fields overwritten, and how many get a file.
- the rows that organise left out, and the files that no row uses
- the steps, in sequence

Read the plan. Press `i` to start the ingest. Press Enter to stop. You can ingest the bundle later with `organise ingest <bundle-folder>`.

Before it starts, the ingest reads the site again. See [The ingest screen](The-ingest-screen#steps-of-an-ingest).

## Prod

The prod site has `confirm = true` in `sacda.toml`. Before organise checks a sheet against prod, you must type the site name (`prod`) in full. organise asks when you press Enter on the pick screen, or when you start organise with `--site prod`. If the text is wrong, the status line shows "Not confirmed - type 'prod' exactly".

`organise ingest` asks again for a bundle for prod. With `--plain` and with `organise ingest`, `--yes` skips the question. The screen always asks.
