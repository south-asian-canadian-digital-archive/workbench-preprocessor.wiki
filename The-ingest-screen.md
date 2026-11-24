# The ingest screen

The ingest screen opens when you press `i`, use `--ingest` or run `organise ingest`.

## Steps of an ingest

organise runs Workbench for each step in `bundle.toml`:

1. Workbench `--check` on each step. If a check fails, Workbench writes nothing to the site.
2. One terms job for each vocabulary with new terms.
3. The components job. The items job runs as its secondary task.

Items refer to terms by name. Workbench cannot add terms during the items job (`allow_adding_terms: false`). For this reason, the terms jobs run first.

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

When you stop an ingest, organise stops Workbench and all its processes. What Workbench created stays on the site. The rollback files are in `g/rollback/`.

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

## Checksums

Workbench compares the checksum of each uploaded file with the checksum in Drupal (`fixity_algorithm: md5`). Workbench writes the result only in its log.

After each step, organise reads the new part of the log. It adds one row for each file to `g/logs/organise/<bundle>-checksums.csv`. The columns are: identifier, file, algorithm, local checksum, Drupal checksum, result (`match` or `MISMATCH`) and time.

A mismatch is an error. The ingest shows as failed.

## Without a terminal

If the output goes to a pipe or a file, organise prints plain lines. It does not open the screen.
