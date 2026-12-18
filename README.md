# CoverageDelta for IntelliJ IDEA

Find Java lines your tests stopped covering between Git revisions. CoverageDelta compares two existing JaCoCo XML reports locally. It follows matching lines when code moves and separates uncertain matches from confirmed losses.

## Try the example

With CoverageDelta installed, open a trusted project and choose **Tools → Compare Coverage Reports → Try example**. In **Lost coverage**, select `demo/Ledger.java`. The statement `return 5;` moved from line 4 to line 10. Both instructions ran in the baseline. Neither ran in the current report.

Switch to **Partial changes**. The condition still ran, but its branch coverage fell from two branches to one.

## Use your own reports

[Follow the comparison guide](guide.md) for report paths, Git revisions and reading results. CoverageDelta 1.0.0 is free and targets IntelliJ IDEA 2026.2.6, build 262.13037.15. It does not run your tests.

[Help and troubleshooting](support.md) · [Report a problem or suggest a change](https://github.com/tb91117/coveragedelta-docs/issues/new/choose) · [Privacy](privacy.md) · [License](EULA-1.0.0.txt)

Published by BranchHeron. This repository contains documentation and public support for the plugin.
