# Resolution Transfer

Resolution Transfer enables administrators to carry issue resolutions from an origin project or branch to a destination project or branch, avoiding repetitive manual updates when similar issues are analyzed in multiple locations.

{% hint style="info" %}
Exercise caution when transferring resolutions to the main branch of your project. Your main branch typically serves as the baseline for all other branches and quality gates. Transferring incorrect or outdated resolutions to it may affect issue visibility and quality reporting across your entire project.
{% endhint %}

{% hint style="info" %}
Resolution Transfer assumes that the source and target projects contain the same codebase. Before proceeding, please verify that both projects share the same code. Transferring resolutions between projects with different codebases may result in mismatched or incorrectly applied issue statuses.&#x20;

Please proceed with caution and review the results after transfer.
{% endhint %}

Resolution Transfer copies triage decisions you have already made — False Positive, Accepted and Exception — from one project or branch onto the matching open issues of another. A finding you reviewed once does not have to be reviewed again.

Use it when:

* You create a new branch or project from an existing one.
* You finish a large triage clean-up and want other branches to benefit.
* A long-lived branch, such as a release branch, keeps showing findings you already reviewed on main.

A transfer runs on demand (Run Now) or on a schedule, and every run produces a per-issue report.

### Before you start

* **Permissions:** only organization administrators can use Resolution Transfer.
* **Analyse the destination first.** A transfer can only pair with issues that already exist, so run it after the destination's analysis has finished.
* **Choose a source and a destination.** Each is a project plus an optional branch. Pull requests are supported.
* **There is no rollback.** Once an issue's status has changed, it stays changed, and stopping a run keeps whatever had already moved. Take extra care when the destination is a main or reference branch, because the quality gate there can change.
* **First time with a new pair?** Plan to run it once by hand and check the report before you schedule it.

### Create and run a transfer job

1. Sign in as an organization administrator and open Resolution Transfer at organization level.
2. Create a new job.
3. Choose the **source**: the project, and optionally a branch, where the issues are already triaged.
4. Choose the **destination** the same way. If it is a main or reference branch, CodeScan asks you to confirm. Confirm only if you want the decisions applied to that baseline branch.
5. Choose which decisions to transfer: False Positive, Accepted, Exception.
6. Choose **Run Now**, or save a schedule as a Unix cron expression (the page shows the format). A scheduled job runs at the next matching time.
7. Follow the run. It works in batches of 10,000 issues, and issue counts update as it progresses. When it finishes, CodeScan recomputes the destination's measures, refreshes dashboards and recalculates the quality gate. You can see this under Background Tasks as a _measure computation_ task.
8. Download the CSV report to see what moved and what did not.

You can stop a run at any point. Issues that had already moved stay moved.

<figure><img src="../../../.gitbook/assets/Screenshot 2026-12-15 at 12.41.46.png" alt=""><figcaption></figcaption></figure>

### What is transferred, and how issues are matched

**Transferred**

* The three decisions: False Positive, Accepted and Exception.
* For an exception, its reason and expiry date.
* The original reviewer. The destination issue shows who first triaged it, not a service account, so your audit trail survives the copy.

**Matching is exact.** An issue matches when it has the same rule, the same file path and the same line. If the code in the destination has moved on, the issue is reported as "not found". CodeScan does not guess.

**Only open destination issues are updated.** An issue already resolved in the destination is reported as such, so it is safe to run the same transfer again.

**Not transferred**

* Severity changes, assignees, tags, confirmations and ordinary comments.
* Exceptions that have already expired.
* Issues already closed or resolved in the destination.

### Reading the report and troubleshooting

The CSV report has one row per issue: its resolution type, whether the transfer succeeded, and the reason if it did not. Reports are kept for 90 days after the run. Download any report you need for longer. After 90 days only the run summary remains.

If something in a report is unclear, kindly contact Support support@autorabit.com with the project names, the branches and the time of the run.
