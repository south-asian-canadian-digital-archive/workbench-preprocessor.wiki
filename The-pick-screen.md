# The pick screen

The pick screen opens when you type `organise` with no sheet. It lists the sheets and the sites.

![The pick screen](https://raw.githubusercontent.com/south-asian-canadian-digital-archive/workbench-preprocessor/main/docs/screenshots/01-pick.png)

## Parts of the screen

- **Google Sheets**: the links that you added. They stay between runs. A new link shows "just pulled". Each link shows the name of the sheet and its tab, the collection that most rows describe, the number of rows and the identifier range. This helps you identify each batch of one fonds.
- **Spreadsheets**: the sheets in the current folder.
- **Sites**: `dev`, `test` and `prod`.
- **Panel**: the files folder of the selected sheet, the number of files in it, the file name rule and the rows.

## Keys

The footer shows only the main keys. Press `?` to see all of them.

| Key | Action |
|---|---|
| ↑ ↓ | Select a sheet. |
| ← → | Select a site. |
| Enter | Check the selected sheet against the selected site. For prod, type `prod` and press Enter first. |
| `u` | Add a Google Sheets link. organise downloads the sheet immediately. |
| `x` | Remove the selected Google Sheets link. |
| `f` | Set the files folder of the selected sheet. See [The files folder box](#the-files-folder-box). |
| `m` | Change the file name rule: "file column" or "identifier only". See [Prepare a spreadsheet](Prepare-a-spreadsheet#access-files). |
| `s` | Select which rows to use. See [Part of a sheet](#part-of-a-sheet). |
| `c` | List the temporary files. Press Enter to delete them. |
| `?` | Show all the keys. |
| `q` | Quit. |

![The files folder box](https://raw.githubusercontent.com/south-asian-canadian-digital-archive/workbench-preprocessor/main/docs/screenshots/02-files-folder.png)

organise records the files folder, the file name rule and the rows for each sheet. The record is `sheets.json`, next to the organise settings file. `organise doctor` shows where the settings file is.

The panel counts the files in the background. A large folder can take some seconds.

## The files folder box

Press `f` to open the box. You can set the folder in three ways:

- **Browse…**: click the button, or press Ctrl+O. The folder window of your system opens. Select the folder. organise uses it immediately. The window can open behind the terminal.
- **Type**: type the path. A relative path starts in the folder where you started organise. Press `Tab` to complete a folder name. If more than one folder matches, the box lists them. Type more letters, then press `Tab` again.
- **Drag**: drag the folder from Finder or Explorer into the terminal window.

The box shows the full path. A green line means that the folder exists. Press Enter to use it. Leave the box empty and press Enter to use `access` next to the sheet.

On Linux, the folder window needs `zenity` or `kdialog`, and a desktop. Over SSH, type the path.

## Part of a sheet

Press `s` to use only some rows. Write the rows like PDF pages. Use the row numbers of the sheet.

| Text | Rows |
|---|---|
| `12` | Row 12 |
| `12,15` | Rows 12 and 15 |
| `-40` | Rows 1 to 40 |
| `100-` | Row 100 to the end |
| `12-40` | Rows 12 to 40 |
| `2024_19_1545` | This identifier and all rows below it |

organise always adds the rows of the collection and series of the selected items. The header shows the selection, for example "only rows 12-40". `--only` does the same on the command line.

You can ingest parts of a sheet in more than one run. Each identifier is unique, so organise skips items that are already on the site. It adds new items to collections and series that are already on the site.

## Temporary files

`c` lists the files in the organise cache folder, with their sizes. The cache holds downloaded Google Sheets and the id.loc.gov lookup results. Press Enter to delete them.

organise does not delete cache files automatically. It never deletes bundles, logs, rollback files or the id map. These files record what organise ingested.

## Mouse

You can click sheets, sites and the key chips in the footer. Click a sheet again to open it. The wheel scrolls.

The screen uses the mouse, so the terminal does not select text as usual. To select text, hold Shift while you drag. Some terminals use Option.
