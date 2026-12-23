# DORA Metrics

The **DORA Metrics** dashboard in AutoRABIT Release Management (ARM) provides insights into Salesforce deployment performance, delivery efficiency, release quality, and recovery time.

DORA (DevOps Research and Assessment) metrics help organizations evaluate their software delivery processes, identify bottlenecks, and monitor improvements over time.

ARM provides four standard DORA metrics and two additional ARM-specific metrics to give users a comprehensive view of their Salesforce release management activities.

The dashboard includes the following six metrics:

* Deployment Frequency
* Deployment Activity
* Lead Time for Changes
* Change Failure Rate
* Quality of Releases
* Time to Restore

> **Note:** The DORA Metrics dashboard is available in the ARM New UI.

### Prerequisites

* Access to the ARM Dashboard.
* At least one registered Salesforce org with the **Include in DORA metrics** option enabled.
* Deployment history for the selected reporting period to display the corresponding metrics.

### Configure Salesforce Orgs for DORA Metrics

Administrators can configure which Salesforce orgs contribute to DORA metrics. This allows organizations to monitor deployment performance for specific environments, such as Production or UAT.

1. Log in to your AutoRABIT account.
2. Navigate to **Settings → Salesforce Orgs**.
3. Locate the Salesforce org you want to include in DORA metrics.
4. Open the Salesforce org configuration for editing.
5. Enable the **Include in DORA metrics** checkbox.

_📷 \[Insert Screenshot – Salesforce Org Configuration highlighting the Include in DORA metrics checkbox]_

6. Click **Save**.
7. Repeat the above steps for any additional Salesforce orgs you want to include.

Once enabled, deployments to the selected Salesforce orgs are considered when calculating DORA metrics.

> **Note:** The **Include in DORA metrics** option is disabled by default. Deployments to Salesforce orgs where this option is disabled are excluded from all DORA metric calculations.

If no Salesforce orgs are configured, the DORA Metrics dashboard displays a message with a link to the Salesforce Org settings.

_📷 \[Insert Screenshot – DORA Metrics Dashboard when no Salesforce orgs are configured]_

### Access the DORA Metrics Dashboard

1. Log in to your AutoRABIT account.
2. Navigate to **Dashboard** from the left navigation menu.
3. Select the **DORA Metrics** tab.
4. Select the required reporting period from the available options.
5. Review the metrics displayed in the **Overview** section.

_📷 \[Insert Screenshot – DORA Metrics Dashboard Overview displaying all six metric cards]_

### DORA Metrics Overview

The **Overview** section provides a consolidated view of deployment performance across all configured Salesforce orgs.

Each metric card displays the current value for the selected reporting period, along with historical trends and a comparison against the previous reporting period of the same duration.

| Field                     | Description                                                                                |
| ------------------------- | ------------------------------------------------------------------------------------------ |
| **Metric Value**          | Displays the calculated value for the selected reporting period.                           |
| **Performance Indicator** | Indicates whether the metric falls under Good, Fair, or Needs Attention, where applicable. |
| **Period Comparison**     | Displays the change compared with the previous reporting period of the same duration.      |
| **Trend Line**            | Provides a graphical representation of changes in the metric over time.                    |
| **Last Updated**          | Displays when the dashboard data was last updated.                                         |

The Overview section also provides trend charts for individual metrics and highlights the most frequently deployed metadata types during the selected period.

_📷 \[Insert Screenshot – Metric Trends and Top Deployed Metadata Types]_

#### Select a Reporting Period

Users can select a reporting period to analyze deployment performance over different time intervals.

| Reporting Period   | Description                                             |
| ------------------ | ------------------------------------------------------- |
| **Last 4 Weeks**   | Displays deployment metrics for the last four weeks.    |
| **Last 3 Months**  | Displays deployment metrics for the last three months.  |
| **Last 6 Months**  | Displays deployment metrics for the last six months.    |
| **Last 12 Months** | Displays deployment metrics for the last twelve months. |

Users can also switch between **Weeks** and **Months** to view the graphical representation of deployment trends.

_📷 \[Insert Screenshot – Reporting Period dropdown and Weeks/Months selection]_

> **Note:** Switching between Weeks and Months changes only the chart's time axis. The calculated metric values for the selected reporting period remain unchanged.

### Understanding DORA Metrics

#### 1. Deployment Frequency

Deployment Frequency measures how often successful deployments are performed against the configured Salesforce orgs.

This metric helps organizations understand how frequently changes are delivered and identify variations in their release cycles.

**Calculation**

Deployment Frequency = Total successful deployments ÷ Number of weeks in the selected period

**Example**

If 40 successful deployments are completed over four weeks, the Deployment Frequency is **10 deployments per week**.

##### View Deployment Frequency

1. Navigate to **Dashboard → DORA Metrics**.
2. Select **Deployment Frequency**.
3. Select the required reporting period.
4. Switch between **Weeks** and **Months** to analyze deployment trends.
5. Use the **Org** filter to view deployment activity for specific Salesforce orgs.

The chart displays the number of deployments and components deployed during the selected reporting period.

_📷 \[Insert Screenshot – Deployment Frequency chart with Org filter]_

#### 2. Deployment Activity

Deployment Activity provides insights into the volume of metadata components successfully deployed across the configured Salesforce orgs.

This metric helps users identify deployment contributions, frequently modified metadata types, and deployment activity across branches.

**Calculation**

Deployment Activity = Total number of components in successful deployments during the selected period

##### View Deployment Activity

1. Navigate to **Dashboard → DORA Metrics**.
2. Select **Deployment Activity**.
3. Select the required reporting period.
4. Apply the available filters to analyze deployment activity.

| Filter            | Description                                                          |
| ----------------- | -------------------------------------------------------------------- |
| **User**          | Displays deployment activity associated with selected users.         |
| **Branch**        | Displays deployment activity associated with selected branches.      |
| **Metadata Type** | Displays deployment activity for selected Salesforce metadata types. |

The bubble chart represents deployment activity by user and metadata type. The size of each bubble indicates the number of components deployed.

_📷 \[Insert Screenshot – Deployment Activity bubble chart with User, Branch, and Metadata Type filters]_

> **Note:** Deployment Activity measures the volume of changes deployed. An increase or decrease in deployment volume does not automatically indicate better or worse performance. Therefore, this metric does not have a performance rating.

#### 3. Lead Time for Changes

Lead Time for Changes measures the time taken for changes to reach a Salesforce org from the date the associated branch was created in ARM.

This metric helps organizations identify delays in their development and release processes.

**Calculation**

Lead Time for Changes = Deployment completion time − Branch creation time in ARM

ARM displays both the **Average Lead Time** and **Median Lead Time** for eligible deployments.

**Example**

If a branch is created on December 1 at 10:00 AM and successfully deployed on December 5 at 10:00 AM, the Lead Time for Changes is **4 days**.

##### View Lead Time for Changes

1. Navigate to **Dashboard → DORA Metrics**.
2. Select **Lead Time for Changes**.
3. Select the required reporting period.
4. Apply the **Deployed by** and **Org** filters as required.

The chart displays the average lead time for each week. The size of each bubble represents the number of deployments, while the color indicates the relative lead time.

_📷 \[Insert Screenshot – Lead Time for Changes chart displaying Average, Median, and deployment count]_

> **Note:** Lead Time for Changes is calculated only for successful deployments associated with a branch, such as Version Control deployments and branch-based CI Job deployments. Package ZIP and Org-to-Org deployments are excluded because they do not have an associated branch.

The metric card also displays the number of eligible deployments used in the calculation.

For example, **Based on 412 of 631 deployments** indicates that 412 deployments had the required branch information to calculate lead time.

#### 4. Change Failure Rate

Change Failure Rate measures the percentage of deployments that failed during the selected reporting period.

This metric helps organizations evaluate deployment reliability and identify recurring deployment failures.

**Calculation**

Change Failure Rate = (Failed deployments ÷ Total successful and failed deployments) × 100

**Example**

If 100 deployments are completed, of which 95 are successful and 5 fail, the Change Failure Rate is **5%**.

##### View Change Failure Rate

1. Navigate to **Dashboard → DORA Metrics**.
2. Select **Change Failure Rate**.
3. Select the required reporting period.
4. Switch between **Weeks** and **Months** to review failure trends.
5. Apply the **Org** filter to analyze failures for specific Salesforce orgs.

The chart displays the deployment failure rate along with a comparison of successful and failed deployments.

_📷 \[Insert Screenshot – Change Failure Rate chart displaying successful and failed deployments]_

> **Note:** A successful deployment that is subsequently rolled back continues to be considered successful for Change Failure Rate. The rollback is reflected in the Quality of Releases metric.

#### 5. Quality of Releases

Quality of Releases measures the percentage of successful deployments that did not require a rollback.

This metric helps organizations evaluate release stability and identify how frequently deployed changes require reversal.

**Calculation**

Quality of Releases = \[1 − (Successful deployments rolled back ÷ Total successful deployments)] × 100

**Example**

If 100 deployments are successful and 5 of those deployments are subsequently rolled back, the Quality of Releases is **95%**.

##### View Quality of Releases

1. Navigate to **Dashboard → DORA Metrics**.
2. Select **Quality of Releases**.
3. Select the required reporting period.
4. Switch between **Weeks** and **Months** to review release quality trends.
5. Apply the **Org** filter to analyze release quality for specific Salesforce orgs.

The chart displays release quality percentages along with a comparison of deployments and rollbacks.

_📷 \[Insert Screenshot – Quality of Releases chart displaying deployments and rollbacks]_

> **Note:** A deployment that is subsequently rolled back reduces the Quality of Releases percentage. Validate-only rollback operations are excluded.

#### 6. Time to Restore

Time to Restore measures the time taken to complete a successful rollback after a deployment.

This metric helps organizations understand how quickly they recover from deployments that require reversal.

**Calculation**

Time to Restore = Rollback completion time − Original deployment completion time

ARM displays both the **Average Time to Restore** and **Median Time to Restore**.

**Example**

If a deployment completes at 10:00 AM and its corresponding rollback completes at 12:30 PM on the same day, the Time to Restore is **2 hours and 30 minutes**.

##### View Time to Restore

1. Navigate to **Dashboard → DORA Metrics**.
2. Select **Time to Restore**.
3. Select the required reporting period.
4. Apply the **Org** filter to view recovery times for specific Salesforce orgs.
5. Review the recovery time associated with each successful rollback.

_📷 \[Insert Screenshot – Time to Restore chart displaying Average and Median recovery times]_

> **Note:** Only successful rollback operations are considered when calculating Time to Restore. Validate-only rollback operations are excluded.

### Performance Indicators

ARM uses predefined performance indicators to help users evaluate deployment efficiency, reliability, and recovery time.

The following performance indicators are available:

* 🟢 **Good** – The metric meets the defined performance target.
* 🟠 **Fair** – The metric falls within the intermediate performance range.
* 🔴 **Needs Attention** – The metric falls outside the recommended performance range.

| Metric                    | 🟢 Good            | 🟠 Fair                    | 🔴 Needs Attention    |
| ------------------------- | ------------------ | -------------------------- | --------------------- |
| **Deployment Frequency**  | 7 or more per week | 2 to fewer than 7 per week | Fewer than 2 per week |
| **Lead Time for Changes** | 7 days or less     | Over 7 to 14 days          | Over 14 days          |
| **Change Failure Rate**   | 5% or less         | Over 5% to 15%             | Over 15%              |
| **Quality of Releases**   | 95% or higher      | 90% to below 95%           | Below 90%             |
| **Time to Restore**       | 1 day or less      | Over 1 to 7 days           | Over 7 days           |

> **Note:** Performance thresholds are predefined and cannot be customized. Deployment Activity does not have a performance indicator because it represents deployment volume.

### Apply Filters

Users can apply filters within individual metric views to analyze deployment performance for specific Salesforce orgs, users, branches, and metadata types.

The available filters vary depending on the selected metric.

| Metric                | Available Filters           |
| --------------------- | --------------------------- |
| Deployment Frequency  | Org                         |
| Deployment Activity   | User, Branch, Metadata Type |
| Lead Time for Changes | Deployed by, Org            |
| Change Failure Rate   | Org                         |
| Quality of Releases   | Org                         |
| Time to Restore       | Org                         |

_📷 \[Insert Screenshot – Metric Details with Filter Panel]_

#### How Filters Work

* Selecting multiple values within the same filter displays results matching any of the selected values.
* Applying multiple filters displays results that satisfy all selected filter categories.
* Leaving a filter empty includes all available values for that filter.

**Example**

If you select two users under the **User** filter and **ApexClass** under the **Metadata Type** filter, the dashboard displays Apex classes deployed by either of the selected users.

### How Deployments Are Counted

ARM calculates DORA metrics based on deployments completed during the selected reporting period for Salesforce orgs configured to participate in DORA metrics.

The following table explains which operations are considered in the metric calculations.

| Operation                  | Included in Deployment Count | Description                                                        |
| -------------------------- | ---------------------------- | ------------------------------------------------------------------ |
| Release Label Deployment   | Yes                          | Includes actual deployment operations.                             |
| Package Deployment         | Yes                          | Includes metadata package deployments.                             |
| Org-to-Org Deployment      | Yes                          | Includes actual metadata deployments between Salesforce orgs.      |
| Version Control Deployment | Yes                          | Includes deployments initiated from version control.               |
| Quick Deploy               | Yes                          | Counted when the Quick Deploy operation is performed.              |
| CI Job Deployment          | Yes                          | Counted when the CI job executes an actual deployment.             |
| Scheduled Deployment       | Yes                          | Counted when the deployment completes.                             |
| API-Based Deployment       | Yes                          | Counted using the same rules as manually initiated deployments.    |
| Validate-Only Deployment   | No                           | Validation does not deploy changes to the target org.              |
| CI Job Validation          | No                           | Validation-only CI jobs are excluded.                              |
| EZ-Merge                   | No                           | Performs validation against the Salesforce org.                    |
| EZ-Commit Pre-Validation   | No                           | Performs validation without deploying changes.                     |
| Rollback                   | No                           | Tracked separately for Quality of Releases and Time to Restore.    |
| Cancelled Deployment       | No                           | Cancelled operations are excluded.                                 |
| Data Deployment            | No                           | Data loads, nCino data, and Vlocity data deployments are excluded. |

### Important Considerations

* Metrics are calculated based on the deployment completion date, regardless of when the deployment was initiated.
* Only Salesforce orgs with **Include in DORA metrics** enabled are considered.
* Quick Deploy operations are counted on the date the deployment is performed, rather than the original validation date.
* Percentage-based metrics are calculated using the total eligible deployments for the selected reporting period.
* Weeks without deployments appear as gaps in rate-based trend charts. This prevents periods without deployment activity from being represented as 100% release quality or 0% failure rate.
* Changing the reporting period recalculates the metrics and compares them against the previous period of the same duration.
* Successful deployments that are subsequently rolled back affect Quality of Releases while retaining their successful status for Change Failure Rate.

### Frequently Asked Questions

#### Why is my DORA Metrics dashboard not displaying any data?

Verify that at least one Salesforce org has the **Include in DORA metrics** option enabled and that eligible deployments were completed during the selected reporting period.

#### Can I include multiple Salesforce orgs in DORA metrics?

Yes. Administrators can enable the **Include in DORA metrics** option for multiple Salesforce orgs, including Production and UAT environments.

#### Are CI Job deployments included in DORA metrics?

Yes. CI jobs that perform actual deployments are included. Validation-only CI jobs are excluded.

#### Why is the deployment count different for Lead Time for Changes?

Lead Time for Changes requires an associated branch creation date. Deployments without branch information, such as Package ZIP and Org-to-Org deployments, are excluded from this calculation.

#### Does a rollback increase the Change Failure Rate?

No. A successful deployment that is subsequently rolled back affects Quality of Releases. The time taken to complete the rollback is reflected in Time to Restore.

#### Why are there gaps in the trend charts?

A gap indicates that no eligible deployments were available to calculate the corresponding rate for that period.

#### Can administrators customize the performance thresholds?

No. The performance thresholds are predefined in ARM.

#### Can I export DORA metrics to Excel, CSV, or PDF?

Export functionality is currently unavailable for the DORA Metrics dashboard.
