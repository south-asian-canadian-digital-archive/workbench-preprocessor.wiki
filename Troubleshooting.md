# Troubleshooting

## organise: command not found

Run the setup script again. See [Install and update](Install-and-update). Then open a new terminal.

## doctor: "no credentials-….yml - skipped"

The credentials file of that site is not in `g/`. Get it from the SACDA admin. You need it only for the sites that you use.

## doctor: uv is not on PATH

Run the setup script again. It installs uv.

## JSON:API is off

organise reads the site through JSON:API. `organise doctor` shows how to enable it. Ask the site admin.

## "… is down: it answered 5xx"

The site did not answer, or answered with a server error. For example, Cloudflare answers dev with error 530 (1033) when the tunnel stops. organise did not check JSON:API or the login. `organise doctor` shows "login not checked (the site didn't answer)". Open the site in a browser. If the site does not open, wait or ask the site admin.

## Login fails with 403

Drupal blocks a login after too many failed attempts (flood control). Wait, or ask the site admin to clear the block. Then make sure that the credentials file is correct.

## The Google Sheet does not download

Share the sheet as "anyone with the link". Then press `u` and paste the link again.

## "folder not found" for the files folder

Press `f` on the pick screen or the review screen. Click **Browse…** and select the folder that holds the access files. organise reads the sheet again.

## A file is too large

Each site has an upload limit (`max_upload_mb`). Dev stops at 100 MB. Make a smaller access file, or ingest the file on a different site.

## id.loc.gov lookups fail

id.loc.gov limits the number of requests. organise does not try again in the same run. Wait some minutes, then press `r`.

## field_authority_link

The error says that Workbench cannot see `field_authority_link` on a vocabulary.

Workbench reads the fields of a vocabulary from its form display (`core.entity_form_display.taxonomy_term.<vocab>.default`). If the site has no form display for the vocabulary, Workbench sees no fields. Then the terms job fails with `KeyError: 'field_authority_link'`.

The site config must include that form display. Ask the site admin to deploy it. Then press `r`.

## STOPPED - nothing was ingested

The bundle is out of date. Something that it creates is on the site already, usually from an earlier ingest of the same sheet. organise stopped before Workbench started. Nothing changed on the site.

Do not run the bundle again. Open the sheet and check it again. organise leaves out what is on the site, and offers to upload files to items that have none. Then write a new bundle. See [Duplicate check](The-ingest-screen#duplicate-check).

The ingest also stops if organise cannot read the site, or if the credentials file of the site is missing. Try again later, or add the credentials file.

## Media for ... not created

Workbench created the item, but not its media. Often the site firewall blocked the file. Run:

```bash
organise repair-media <bundle-folder>
organise ingest <bundle-folder>/repair-media
```

The first command finds the failed files in the logs, checks them at the firewall and writes a small bundle. The second command adds the files to their items. It does not make the items again.

## The site firewall blocks a file

On prod, the ingest screen can show "… file(s) can't be uploaded". organise could not make a copy of these JPEGs that passes the firewall. Nothing is ingested yet.

- Press `s` to leave out the items with these files and ingest the rest. organise leaves out a compound object with all its parts. An item on the site whose media you replace keeps its old media.
- Press `q` to stop. Nothing is ingested.

`blocked-files.csv` in the bundle folder lists the files that are left out, with their support IDs. Ask UFV IT for a firewall exclusion. Give them the support IDs. Then check the sheet again to add the items.

To leave the files out without a question, add `--skip-blocked`. When organise does not run in a terminal and you do not use this option, the ingest stops with "nothing was ingested: … blocked file(s) can't be uploaded".

If the output says "ERROR: the site firewall blocks … (support ID …) - not a JPEG, so not changed", organise cannot fix the file. Only `organise repair-media` checks files that are not JPEGs. Ask UFV IT for a firewall exclusion.

With `waf_reencode = probe-only`, organise does not make copies. It asks the same question about each blocked file. See [Firewall check](Configuration#firewall-check).

## "the site gave no answer to the firewall check 5 times in a row"

The site did not answer. Nothing was ingested. Try again later. To ingest without the check, add `--no-firewall-check`.

## Files on the site have the full path as their name

Versions before 0.2.15 gave Workbench Windows paths with `\`. Drupal then named each file after its whole path, and derivatives failed. Update organise. To fix the items that have bad names, check the sheet again, press `u` and select "Replace their media".

## "STOPPED - nothing was ingested: ... are already on ..."

The bundle is older than an earlier ingest. If organise ran it, it would make duplicates. Check the sheet again (also after an ingest that stopped partway). organise leaves out the items on the site and offers to upload files to items that have none. Then ingest.

Before each ingest, organise also reads the media of each item that is to get a file. If an item has media now, organise leaves it out. It does not upload a second copy.

## "Media for ... not created"

The item is on the site, but its file is not. Often the firewall in front of prod blocked the upload. Run:

```
organise repair-media <bundle-folder>
organise ingest <bundle-folder>/repair-media
```

The first command finds the failed files in the logs, checks them at the firewall, and saves blocked JPEGs again. The second command adds the files to their items. If the firewall blocks a file that is not a JPEG, organise shows its support ID. Send the support ID to UFV IT and ask for a firewall exclusion.

## The ingest stopped partway

What Workbench created stays on the site. You have two choices:

- **Continue**: check the sheet again and ingest. organise skips the items that are on the site. It offers to upload the files of items that have no media.
- **Undo**: press `r` on the ingest screen. See [Roll back](The-ingest-screen#roll-back).

## The ingest failed

Press `c` on the error panel. Send the debug report to the SACDA admin. The report is also in `g/logs/organise/<bundle>-error-report.txt`.

## I cannot select text in the terminal

The screen uses the mouse. Hold Shift (or Option) while you drag.
