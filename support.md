# CoverageDelta help

| Symptom | What to check |
| --- | --- |
| Plugin unavailable | Version 1.0.0 targets IntelliJ IDEA 2026.2.6 build 262.13037.15. Check the IDE build under Help → About. |
| Only totals appear | Verify both commits are present locally, Git is available, module and suite match, and both report pairings are confirmed. |
| A file is excluded | Check package filters, source roots and whether both reports include the file. Repeated code can make line matching ambiguous. |
| Report rejected | Choose an ungrouped JaCoCo XML report with Java line detail. HTML and binary execution data are unsupported. |
| Navigation unavailable | Compare the editor document with the selected current commit. Unsaved changes can prevent navigation. The example uses bundled source. |
| Copy unavailable | Check whether the reports or current files changed. Verify the inputs and repeat the comparison. |

## Ask for help or suggest a change

[Open a public GitHub issue](https://github.com/tb91117/coveragedelta-docs/issues/new/choose). Include the plugin and IDE versions, operating system, build tool, steps, expected result and actual result. Use fictional examples. Omit source, reports, personal data, internal paths, repository names, commit IDs and credentials.

[Comparison guide](guide.md) · [Plugin privacy](privacy.md)
