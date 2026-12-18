# Compare two Java coverage reports

## Try the built-in example

In a trusted project, choose **Tools → Compare Coverage Reports → Try example**. No reports are needed. Select the row under **Lost coverage** to inspect the same statement at lines 4 and 10. Switch to **Partial changes** to see the condition that went from two covered branches to one.

## Prepare two reports

1. Use one Java module and the same test suite for both runs. Generate an ungrouped JaCoCo XML report with line information for each run. Save separate copies so your second build cannot overwrite the first.
2. Record the full Git commit for each clean build. Run `git rev-parse HEAD` in the corresponding checkout or use the commit recorded by your build system. A report alone cannot prove which revision or suite it came from.
3. Make sure both commits exist in one trusted local Git checkout. Git must be available on the IDE process PATH.

| Build | Common XML path |
| --- | --- |
| Maven | `target/site/jacoco/jacoco.xml` |
| Gradle | `build/reports/jacoco/test/jacocoTestReport.xml` |

Paths depend on your configuration. For Maven, enable the JaCoCo agent and report goal. For Gradle, enable XML output in `jacocoTestReport` and run the report task after tests.

## Run the comparison

1. Choose **Tools → Compare Coverage Reports**. Click **Inputs** if the form is hidden.
2. Select the checkout with **Repository…**. Use **XML…** on each side to select the baseline and current reports.
3. Enter each full commit ID and the source root relative to the repository, such as `src/main/java` or `app/src/main/java`. Set matching module and suite labels.
4. Check **Report matches this revision and suite** on each side only after verifying the pairing. Click **Compare reports**.

## Read the results

- **Lost coverage** and **Gained** show changes in whether a matched line ran.
- **New or edited misses** separates uncovered new or changed code from matched losses.
- **Partial changes** highlights changes such as fewer covered branches on a line that still ran.
- **Excluded** explains where the evidence was insufficient for a comparison.

Select a finding to inspect both revisions. **Open current** navigates when the current editor source matches the revision. **Copy summary** lets you preview the aggregate results before copying. Keep both reports available for rechecking.

[Help and troubleshooting](support.md) · [Privacy](privacy.md)
