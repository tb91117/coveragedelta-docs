# Troubleshooting and privacy

| Symptom | What to check |
| --- | --- |
| Only totals are shown | Check that both commits are available locally and the module, scope and confirmations match. |
| A file is excluded | Check the package filters, source roots and whether both reports include the file. Missing evidence does not establish a loss. |
| Ambiguous context | Repeated statements or edits near a target can prevent a reliable match. Review the two source revisions manually. |
| Report rejected | Choose a single ungrouped JaCoCo XML report with line detail. HTML and binary execution data are unsupported. |
| Changed inputs | Review the current source and reports. Reconfirm the revision and suite before comparing again. |

## What stays local

The desktop preview reads Git objects and XML locally. Saving a baseline creates an unencrypted record of counters, relative filenames, labels, revision metadata and a report fingerprint. It excludes source text and raw XML. On Windows, records are stored under `%LOCALAPPDATA%\CoverageDelta\preview`.

To remove one, open the same repository, select **Saved baselines**, choose the record and confirm **Delete**. Removing the application folder alone leaves saved records in place.

**Copy summary** offers counts and warnings with optional file locations. Check the text before sharing. Clipboard history can retain copies.

## Public support

[Open an issue](https://github.com/tb91117/coveragedelta-docs/issues/new/choose) with a short description and, if relevant, your tool versions. Never attach your project, XML, logs, screenshots with identifying information, payment data or secrets. Please do not disclose security vulnerabilities in public issues.

[Back to the guide](guide.md)
