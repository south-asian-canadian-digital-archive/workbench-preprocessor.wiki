# The ingest screen

The ingest screen opens when you press `i`, use `--ingest` or run `organise ingest`.

## Steps of an ingest

organise runs Workbench for each step in `bundle.toml`:

1. The duplicate check. See [Duplicate check](#duplicate-check).
2. The [firewall check](Configuration#firewall-check) of the JPEGs, on sites that have `waf_reencode`. If a JPEG stays blocked, organise asks what to do before it ingests anything: `s` leaves out the items with these files and ingests the rest, `q` stops. See [Troubleshooting](Troubleshooting#the-site-firewall-blocks-a-file).
3. Workbench `--check` on each step. If a check fails, Workbench writes nothing to the site.
4. One terms job for each vocabulary with new terms.
5. The components job. The items job runs as its secondary task.
6. For [items already on the site](The-review-screen#items-already-on-the-site): the `update` job, one `add-media-<type>` job for each media type, and the `delete-old-media` job.

Items refer to terms by name. Workbench cannot add terms during the items job (`allow_adding_terms: false`). For this reason, the terms jobs run first.

### Duplicate check

Before each ingest, organise reads the site again. This prevents duplicates when a bundle is old, for example after an earlier ingest of the same sheet. The check runs from the screen, from `--ingest` and from `organise ingest`. It does not run with `--check-only`.

1. organise lists the identifiers of all collections, series and items that the bundle creates. The output shows `Checking that none of the … new collection(s)/series/item(s) is on <site> already ...`.
2. If one or more of them are on the site, the ingest stops before Workbench starts. The error panel shows "STOPPED - nothing was ingested", with the identifiers and node numbers.
3. organise looks at the items that are to get a file. If an item has media now, organise removes it from the `add-media-<type>.csv` of the bundle, so the item does not get a second copy. The output shows "… of them have media now - left out, so no second copy is uploaded". If no item remains, the output shows "Nothing left to do - every item that was to get a file has media already."

When the bundle replaces media, organise expects the media that the bundle deletes. Only other media counts. If organise leaves out an item, it also keeps the old media of that item. It does not delete media from an item that gets no new file.

If organise cannot read the site, or has no login for it, the ingest also stops. Nothing is ingested. Try again later.

When organise stops an ingest before Workbench starts, the panel title is "Ingest stopped". When a Workbench step fails, the title is "Workbench stopped".

![The ingest stopped: the bundle is out of date](https://raw.githubusercontent.com/south-asian-canadian-digital-archive/workbench-preprocessor/main/docs/screenshots/18-stopped.png)

When the ingest stops this way, do not run the bundle again. Check the sheet again. organise then leaves out what is on the site, and offers to upload files to items that have none.

## While the ingest runs

The screen shows the Workbench output in a pane, and a progress bar at the bottom. The bar shows:

- the step number and the number of steps
- the records done, and the number of rows in the CSV of the step
- the time so far, and about how much time remains

![The ingest screen while Workbench runs](https://raw.githubusercontent.com/south-asian-canadian-digital-archive/workbench-preprocessor/main/docs/screenshots/09-ingest-running.png)

| Key | Action |
|---|---|
| ↑ ↓, `j` `k`, wheel | Scroll. |
| PgUp PgDn, Space | Scroll one page. |
| Home, `g` | Go to the start. |
| End, `G` | Go to the end and follow the output. |
| `q`, Esc, Ctrl-C | Stop the ingest. organise asks y/n first. |

When you stop an ingest, organise stops Workbench and all its processes. What Workbench created stays on the site until you roll it back. See [Roll back](#roll-back). To continue later, check the sheet again. organise skips what the stopped ingest created.

### Pauses and stalls

When the site answers slowly, Workbench pauses for some seconds (`adaptive_pause` in the config). The bar shows "site slow: Workbench paused" and the number of pauses. The stats panel shows the total.

The time left comes from the pace of the records done. If no record comes for a long time, the bar shows "waiting on the site" and the time since the last record.

## When the ingest ends

![The stats panel](https://raw.githubusercontent.com/south-asian-canadian-digital-archive/workbench-preprocessor/main/docs/screenshots/10-ingest-done.png)

The stats panel shows these items:

- the time, and the records created, skipped and failed, for each step
- the totals
- the number of new nodes, and the average time for each node
- the checksum results
- the links to the collections

| Key | Action |
|---|---|
| `o` | Open the collection in the browser. |
| `v`, `Tab` | Show or hide the panel. |
| `q`, Enter | Close the screen. |

When you close the screen, a summary stays in the terminal.

## When the ingest fails

![The error panel](https://raw.githubusercontent.com/south-asian-canadian-digital-archive/workbench-preprocessor/main/docs/screenshots/11-ingest-error.png)

An error panel shows the error, the failed step, its config file and the Python traceback.

Press `c` to copy a debug report. organise also saves it as `<bundle>-error-report.txt`. Paste the report in an issue, or give it to an LLM. The report contains:

- the organise version and the operating system
- the Workbench path and its git commit
- the site and the bundle
- the failed step, the error and the traceback
- the last 50 error lines
- the config of the step, with the username and password removed
- the CSV header and the first three rows

## Roll back

After an ingest stops, fails or ends, press `r`. A panel lists what this ingest created:

- new terms, for each vocabulary
- collections, series and files
- items, with their media and files

![The rollback panel](https://raw.githubusercontent.com/south-asian-canadian-digital-archive/workbench-preprocessor/main/docs/screenshots/12-rollback.png)

At the start, organise selects all groups. Press Space to change a group, `a` to select all, and Enter to continue. organise asks "Delete … from <site>? y". Press `y` to delete.

organise keeps the dependencies:

- If you select collections, it also selects their items.
- If you select terms, it also selects all the nodes, because the nodes use the terms.
- If you clear items, it also clears collections and terms.

organise deletes items first, then collections, series and files, then terms. It uses the Workbench rollback files for the nodes. Media and files go with them. It deletes terms through the REST API of the site, but only if the name and the vocabulary did not change. If a group fails, organise stops and does not delete the groups that depend on it. Press `r` again to retry.

![A rollback that ended](https://raw.githubusercontent.com/south-asian-canadian-digital-archive/workbench-preprocessor/main/docs/screenshots/14-rollback-done.png)

Press `q` two times to stop a rollback. The log is `g/logs/organise/<bundle>-rollback.log`.

## Checksums

Workbench compares the checksum of each uploaded file with the checksum in Drupal (`fixity_algorithm: md5`). Workbench writes the result only in its log.

After each step, organise reads the new part of the log. It adds one row for each file to `g/logs/organise/<bundle>-checksums.csv`. The columns are: identifier, file, algorithm, local checksum, Drupal checksum, result (`match` or `MISMATCH`) and time.

A mismatch is an error. The ingest shows as failed.

## Without a terminal

If the output goes to a pipe or a file, organise prints plain lines. It does not open the screen.
