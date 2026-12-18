# Comparing two Java test runs

These instructions describe the private desktop preview. The example uses synthetic Java code.

## Prepare the evidence

1. Choose one Java module and a consistent test suite. Record the full commit ID for each run. For a clean checkout, `git rev-parse HEAD` prints the checked-out commit. Use the recorded build ID for an older report.
2. Find the two JaCoCo XML files. Copy the baseline somewhere safe before a new build overwrites it.
3. Use a trusted local Git repository containing both commits. The commits may be the same when comparing different runs against unchanged source.

| Build | Common report location |
| --- | --- |
| Maven | `target/site/jacoco/jacoco.xml` |
| Gradle | `build/reports/jacoco/test/jacocoTestReport.xml` |

Build settings can change these paths. Use ungrouped XML with Java line information. A report alone cannot establish the revision or suite.

## Compare

1. Choose **Try example** to see the fallback move from line 4 to line 10.
2. Open **Inputs**, choose the repository and select the two reports.
3. For each side, enter its full commit ID, Java source root relative to the repository (often `src/main/java`), module and suite. Confirm only if the pairing is accurate.
4. Choose **Compare snapshots**. Read **Lost coverage** alongside **Excluded** and check how many lines could be matched.
5. Review the old and current coordinates, source excerpts and instruction counts. Overall coverage can increase while a particular line loses execution.

## Repeat

Use **Save baseline** to store a named record locally. Reopen it in the same repository through **Saved baselines** and choose **Use baseline**. For unchanged inputs choose **Recompare**. After a new build, verify the selections again.

[Limits, privacy and troubleshooting](support.md) · [Overview](README.md)
