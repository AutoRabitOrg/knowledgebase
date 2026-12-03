# Branches Kanban Board

### **Overview**

The **Branches Kanban Board** provides a centralized visual representation of version control branches across different environment stages in ARM. It enables administrators, release managers, and developers to monitor branch progression, review validation results, track deployment activities, and identify potential release blockers from a single dashboard.

The board automatically updates branch placement based on successful deployments and rollbacks, providing visibility into the environments where branch changes are currently deployed.

**Availability:** New UI only.

### **1. Accessing the Branches Kanban Board**

1. Log in to ARM.
2. Navigate to **Dashboard** from the left navigation menu.
3. Select the **Branches Kanban** tab.

The board displays branches across five environment stages, along with the number of branches in each stage.

<figure><img src="../../.gitbook/assets/image (643).png" alt=""><figcaption></figcaption></figure>

### **2. Understanding the Kanban Board**

The Kanban Board organizes branches into the following five columns:

| Environment Stage | Description                                                    |
| ----------------- | -------------------------------------------------------------- |
| **Development**   | Branches associated with development activities.               |
| **Integration**   | Branches associated with integration environments.             |
| **QA**            | Branches associated with quality assurance environments.       |
| **UAT**           | Branches associated with user acceptance testing environments. |
| **Production**    | Branches associated with production environments.              |

Each column displays the environment stage name, branch count, and individual branch cards. If no branches are available in a particular stage, the column displays **None**.

<figure><img src="../../.gitbook/assets/image (346).png" alt=""><figcaption></figcaption></figure>

### **3. Configuring the Type Field**

To determine where a branch should appear on the Kanban Board, ARM uses the configured **Type** of the branch and the Salesforce Orgs where its changes are currently deployed.

The following Type values are available:

* Development
* Integration
* QA
* UAT
* Production

#### **3.1 Repository Registration**

When registering a new repository, users can specify the Type of the branch being registered.

**Development** is selected by default. Users can select a different Type based on their development and release management process.

<figure><img src="../../.gitbook/assets/image (672).png" alt="" width="375"><figcaption></figcaption></figure>

#### **3.2 Branch Creation**

1. Navigate to **Version Control → Repository Manager**.
2. Select the required repository.
3. Click **Create Branch**.
4. Provide the required branch details.
5. Select the appropriate value from the **Type** dropdown.
6. Click **Create**.

<figure><img src="../../.gitbook/assets/image (742).png" alt="" width="375"><figcaption></figcaption></figure>

#### **3.3 Branch Registration**

1. Navigate to **Version Control → Repository Manager**.
2. Select the required repository.
3. Click **Register Branch**.
4. Select the branches to be registered.
5. Specify the appropriate **Type** for each branch.
6. Provide the remaining required details.
7. Click **Register**.

Users can assign different Types to individual branches during registration.

<figure><img src="../../.gitbook/assets/image (743).png" alt="" width="375"><figcaption></figcaption></figure>

#### **3.4 Salesforce Org Registration**

The Type configured for a Salesforce Org determines the environment stage associated with that Org when a successful deployment occurs.

1. Navigate to **Settings → Salesforce Org**.
2. Click **Register Salesforce Org**.
3. Enter the required Salesforce Org details.
4. Select the appropriate value from the **Type** dropdown.
5. Complete the registration process.

<figure><img src="../../.gitbook/assets/image (816).png" alt="" width="375"><figcaption></figcaption></figure>

#### **3.5 Updating an Existing Salesforce Org Type**

Users can also update the Type of an existing Salesforce Org.

1. Navigate to **Settings → Salesforce Org**.
2. Select the required Salesforce Org.
3. Navigate to the **Details** tab.
4. Select the appropriate value from the **Type** dropdown.
5. Click **Save**.

<figure><img src="../../.gitbook/assets/image (817).png" alt=""><figcaption></figcaption></figure>

#### **3.6 Scratch Org Creation**

1. Navigate to **SFDX → Scratch Org Management**.
2. Initiate the Scratch Org creation process.
3. In the **Source** step, provide the required Scratch Org details.
4. Select the appropriate value from the **Type** dropdown.
5. Complete the remaining configuration and create the Scratch Org.

<figure><img src="../../.gitbook/assets/image (818).png" alt=""><figcaption></figcaption></figure>

#### **Default Type Behavior**

For newly created or registered branches, **Development** is selected by default. If no other Type is specified, ARM considers the branch Type as Development.

**Important:** Existing branches without a configured Type are not automatically assigned the Development Type. Users must manually update the Type of these branches to make them available on the Kanban Board.

### **4. Understanding Branch Progression**

The Kanban Board automatically determines the appropriate environment stage based on the branch's configured Type and successful deployments.

| Scenario                                               | Kanban Board Behavior                                                                     |
| ------------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| Branch has a configured Type but has not been deployed | Displays under its configured branch Type.                                                |
| Branch is successfully deployed to a Salesforce Org    | Determines placement based on the destination Org Type and other currently deployed Orgs. |
| Branch is deployed to multiple Salesforce Orgs         | Displays under the highest environment stage reached.                                     |
| Deployment fails                                       | Branch placement remains unchanged.                                                       |
| Validation-only deployment                             | Branch placement remains unchanged.                                                       |
| Successful rollback                                    | Recalculates the stage based on the remaining deployed Orgs.                              |
| Failed or validation-only rollback                     | Branch placement remains unchanged.                                                       |
| Branch has no configured Type                          | Branch is not displayed on the board.                                                     |

#### **Example: Branch Progression**

Consider a branch with its Type configured as **Development**.

<figure><img src="../../.gitbook/assets/image (457).png" alt=""><figcaption></figcaption></figure>

A branch does not need to progress through every intermediate stage. For example, if a Development branch is successfully deployed directly to UAT, the branch appears under the UAT column.

If a branch is deployed to multiple UAT Orgs and a rollback is performed on only one of them, the branch remains under UAT as long as it is still deployed to another UAT Org.

If all deployments associated with the branch are rolled back successfully, the branch returns to its configured branch Type.

**Note:** The Kanban Board is a visualization of branch progression. Moving branches manually between columns using drag-and-drop is not supported.

### **5. Understanding Branch Cards**

Each branch is represented by an individual card containing information about its latest activity, validation results, and deployment status.

#### **5.1 Collapsed Branch Card**

By default, the branch card displays a summary of the branch.

| Field                 | Description                                                                                  |
| --------------------- | -------------------------------------------------------------------------------------------- |
| **Branch Name**       | Name of the version control branch.                                                          |
| **Default**           | Indicates the default branch of the repository.                                              |
| **Repository Name**   | Repository associated with the branch.                                                       |
| **Latest Activity**   | Most recent recorded branch activity and its time.                                           |
| **Revision Type**     | Indicates the type of revision or operation performed.                                       |
| **Code Coverage**     | Code coverage recorded during the latest applicable build.                                   |
| **Failed Tests**      | Number of failed tests recorded during the latest applicable build.                          |
| **Commit Count**      | Number of commits associated with the branch.                                                |
| **Status Indicators** | Indicates ongoing jobs, blocked branches, pending approvals, or rollbacks, where applicable. |

#### **5.2 Expanded Branch Card**

Click the expand icon on a branch card to view additional information without leaving the Kanban Board.

<figure><img src="../../.gitbook/assets/image (504).png" alt=""><figcaption></figcaption></figure>

Illustrative expanded branch card based on the provided screenshot.

_Screenshot 8: Expanded branch card displaying detailed branch information._

The expanded card provides the following information:

| Field                | Description                                                                         |
| -------------------- | ----------------------------------------------------------------------------------- |
| **Owner**            | User who created the branch.                                                        |
| **Work Items**       | ALM Work Items associated with the branch.                                          |
| **Commit Label**     | Associated Commit Label.                                                            |
| **Release Label**    | Associated Release Label.                                                           |
| **Commit ID**        | Revision identifier associated with the latest recorded activity.                   |
| **Apex Tests**       | Apex test execution results, including passed and failed tests where available.     |
| **Code Analysis**    | Static code analysis tool, execution status, and criteria results, where available. |
| **Pull Request**     | Associated external pull request and comment count.                                 |
| **Live in**          | Salesforce Orgs where the branch changes are currently deployed.                    |
| **Waiting on**       | Pending approval information, where applicable.                                     |
| **Rolled back from** | Salesforce Org and rollback information, where applicable.                          |

If information is unavailable, ARM displays an appropriate message, such as **None linked**, **Not run**, **Not deployed yet**, or a dash.

### **6. Branch Status Indicators**

The Kanban Board provides visual indicators to help users identify branches that require attention.

#### **6.1 Branch Card Flags**

| Status               | Description                                                                                            |
| -------------------- | ------------------------------------------------------------------------------------------------------ |
| Waiting for L1 or L2 | Deployment is waiting for the applicable approval level.                                               |
| Blocked              | Branch requires attention due to a merge conflict, failed code analysis, or branch registration issue. |
| Rolled back          | Branch changes have been rolled back from a Salesforce Org.                                            |

A branch may display multiple flags when more than one condition applies.

#### **6.2 Branch Card Border Colors**

The colored border on the left side of each branch card represents its current state.

<figure><img src="../../.gitbook/assets/image (601).png" alt=""><figcaption></figcaption></figure>

Code coverage and failed test indicators also help users identify potential quality issues. Code coverage is evaluated against the configured Org target, while failed test indicators highlight unsuccessful tests.

### **7. Searching and Filtering Branches**

The Kanban Board provides multiple search and filter options to help users locate relevant branches across repositories and environment stages.

<figure><img src="../../.gitbook/assets/image (819).png" alt=""><figcaption></figcaption></figure>

| Filter                      | Description                                                                                       |
| --------------------------- | ------------------------------------------------------------------------------------------------- |
| **Search branches by name** | Search for branches using a full or partial branch name.                                          |
| **Branch updated in**       | Filter branches based on their recent activity period.                                            |
| **Owner**                   | Filter branches based on the user who created them.                                               |
| **Repository**              | Display branches associated with the selected repository.                                         |
| **Release label**           | Display branches associated with the selected Release Label.                                      |
| **My branches**             | Display branches that the currently logged-in user has access to, regardless of who created them. |
| **Reset**                   | Clear the applied filters and restore the default activity period.                                |
| **Refresh**                 | Refresh the Kanban Board to retrieve updated branch information.                                  |

#### **Branch Updated In**

The following activity periods are available:

* 24 hours
* 48 hours
* 72 hours
* One week
* 2 weeks
* One month
* Three months

**One month** is selected by default.

Users can combine multiple filters to narrow the results. The board updates the displayed branch counts based on the selected filters.

For example, a release manager can select a repository, Release Label, and activity period to monitor branches associated with a particular release.

### **8. Navigating to Related ARM Workflows**

The Kanban Board allows users to navigate directly to relevant ARM workflows by clicking the corresponding information displayed on branch cards.

| Branch Card Information       | Destination                 |
| ----------------------------- | --------------------------- |
| Branch Name                   | Repository Manager          |
| Latest Activity               | Commit History              |
| Code Coverage or Failed Tests | CI Job History              |
| Work Items                    | ALM Labels                  |
| Commit Label                  | Commit Labels               |
| Release Label                 | Release Labels              |
| Code Analysis                 | Static Code Analysis Report |
| Pull Request                  | External Pull Requests      |
| Live in                       | Relevant CI Job History     |
| Rolled back from              | Relevant CI Job History     |

Where applicable, the destination screen is filtered to the relevant branch, repository, or Salesforce Org, reducing the need to manually search for associated records.

### **9. Example Use Case**

#### **Monitoring Release Readiness**

A release manager wants to review branches associated with an upcoming production release.

1. Navigate to **Dashboard → Branches Kanban**.
2. Select the required **Release label** from the filter.
3. Review the branches displayed under the QA and UAT columns.
4. Identify branches with failed tests, insufficient code coverage, or blocked statuses.
5. Expand the relevant branch cards to review additional information.
6. Click the failed test count or code analysis result to investigate the issue in the corresponding ARM workflow.
7. Coordinate with the development team to resolve the identified issues.
8. Monitor branch progression as successful deployments are completed.

This enables release managers to identify potential issues earlier and make informed release decisions without manually reviewing multiple ARM modules.

### **10. Important Considerations**

* The Branches Kanban Board is available exclusively in the **New UI**.
* Branches must have a configured Type to appear on the board.
* Development is the default Type for newly created or registered branches.
* Existing branches without a configured Type must be updated manually.
* Salesforce Orgs must have the appropriate Type configured for accurate branch progression tracking.
* Successful deployments and rollbacks determine branch progression.
* Failed deployments and validation-only operations do not change branch placement.
* Branches deployed to multiple Salesforce Orgs are displayed under the highest environment stage reached.
* The Kanban Board does not support manually moving branches between columns.
* The existing branch management and deployment workflows remain unchanged.

### **11. Benefits**

* **Centralized visibility:** Monitor branches across repositories and environment stages from a single dashboard.
* **Automated branch progression:** Track the environment stages reached through successful deployments and rollbacks.
* **Improved release visibility:** Review code coverage, test results, code analysis, and deployment information.
* **Early identification of blockers:** Identify branches requiring attention before production releases.
* **Simplified navigation:** Access relevant ARM workflows directly from branch cards.
* **Reduced manual effort:** Eliminate the need to review multiple modules independently to understand branch status.
