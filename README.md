# CoverageDelta by BranchHeron

Find Java lines that your tests stopped executing between two runs. CoverageDelta compares local JaCoCo XML reports against their matching Git revisions and shows where the same code moved.

**Private preview.** This public repository hosts documentation and feedback. There is no public download or verified IntelliJ release yet.

## What a loss looks like

A test used to exercise the fallback in `Ledger.java`. Six lines were inserted above it before the next run.

| Run | Line | Statement | Instructions executed |
| --- | ---: | --- | ---: |
| Baseline | 4 | `return 5;` | 2 of 2 |
| Current | 10 | `return 5;` | 0 of 2 |

The fallback still exists but the second run missed it. If the file is missing from the second report, the result is unknown. Neither result tells you which test caused the change.

## Get started

- [Prepare reports and compare two revisions](guide.md)
- [Troubleshoot exclusions and local storage](support.md)
- [Ask a question or report a problem](https://github.com/tb91117/coveragedelta-docs/issues/new/choose)

## Help shape the preview

When did you last investigate a coverage drop? Tell us how you compared runs, whether you had both reports and which step took the longest. Short descriptions of real workflows are useful even without installing anything.

Issues are public. Use invented examples. Keep source files, coverage reports, internal names, credentials, local paths and personal details out of issues.
