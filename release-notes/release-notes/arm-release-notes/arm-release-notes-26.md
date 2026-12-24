# ARM Release Notes 26

<figure><img src="../../../.gitbook/assets/ARM_Banner_1920x1080.png" alt=""><figcaption></figcaption></figure>

{% @mailchimp/mailchimpSubscribe cta="Sign up to receive updated release notes!" listId="a085e26e7e" %}

## ARM 26.4.13

**Release date:** 27 December 2026

#### Branching Baseline – Required Field Validation (New UI)

Enhanced required-field validation in **Settings → Branching Baseline → New Baseline** with inline error messages and automatic scrolling to the first invalid field.

Improved automatic refresh and status tracking for queued and running baselines while preserving search filters, pagination, and expanded rows.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/required-field-validation" %}

#### Credentials Management – Required Field Validation (New UI)

Enhanced required-field validation in **Settings → Credentials → Create/Edit Credentials** with credential type-specific inline error messages and automatic scrolling to invalid fields.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/required-field-validation" %}

#### API Token Manager – Required Field Validation (New UI)

Enhanced required-field validation in **Settings → API Token Manager → Create Token** with inline error messages for missing or invalid token names, types, formats, and length requirements.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/required-field-validation" %}

#### Search and Substitute – Required Field Validation (New UI)

Enhanced required-field validation in **Settings → Search and Substitute → Create/Update Rule** with inline error messages and automatic scrolling to the first invalid field.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/required-field-validation" %}

### Salesforce Org Registration – AutoRABIT Connector <a href="#salesforce-org-registration-autorabit-connector" id="salesforce-org-registration-autorabit-connector"></a>

Introduced AutoRABIT Connector to centralize Salesforce org authentication and access token management in ARM.

The connector supports Client Credentials, Authorization Code and Credentials, and JWT Bearer authentication flows for new Salesforce org registrations.

Existing Salesforce org connections remain unaffected.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/autorabit-connector" %}

#### Azure DevOps Services – Microsoft Entra ID OAuth Support

Added support for Microsoft Entra ID OAuth authentication for Azure DevOps Services repositories, eliminating the need for Personal Access Tokens (PATs) when using OAuth.

ARM automatically refreshes OAuth tokens and allows administrators to migrate existing repositories from Standard authentication to OAuth without re-registering them.

**Note:** This enhancement applies only to Azure DevOps Services (Cloud). Existing PAT-based connections remain unaffected.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/azure-devops-oauth" %}

#### DORA Metrics Dashboard (New UI)

Introduced the **DORA Metrics** tab under the ARM Dashboard to monitor Salesforce deployment performance, delivery efficiency, and release quality.

The dashboard provides six key metrics.

* Deployment Frequency
* Deployment Activity
* Lead Time for Changes
* Change Failure Rate
* Quality of Releases
* Time to Restore

Users can monitor performance trends and view detailed metrics across different time periods. Administrators can configure which Salesforce orgs contribute to these metrics.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/dora-metrics" %}

#### CI Job Configuration Update API

Introduced a new API to update existing CI Job configurations using an ARM API token.

The API supports partial updates, validates the submitted configuration, and returns the updated CI Job details while enforcing existing permissions and audit logging.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/update-ci-job-api" %}

#### GitHub Signed Commits Support

Added support for digitally signed commits in ARM for GitHub repositories that enforce signed commit requirements.

Authorized users can configure signing credentials to generate commits that display the **Verified** badge upon successful verification by GitHub.

**Note:** ARM does not fall back to unsigned commits when signing is enabled.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/github-signed-commits" %}

#### GitHub App – JWT Authentication Support

Added support for GitHub App authentication using JSON Web Tokens (JWT), enabling ARM to connect to GitHub repositories without PATs, service accounts, or individual user authorization.

ARM securely manages private keys and automatically renews short-lived installation access tokens across supported Git workflows. Existing authentication methods remain unaffected.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/github-app-jwt-authentication" %}

#### Salesforce Org Connection Error Messages

Improved Salesforce org connection error messages across ARM display the affected org name, username, and specific failure reason, when available.

Users are guided to re-authenticate the affected org, simplifying troubleshooting and avoiding unnecessary re-authentication.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/salesforce-org-connection-errors" %}

#### VS Code Extension – Static Code Analysis Tool Selection

Enhanced the ARM VS Code extension to dynamically display supported Static Code Analysis tools based on the connected ARM account’s plug-in configuration.

Developers can now select CodeScan or other configured analysis tools during pre-validation, in addition to Apex PMD/Lint.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/static-code-analysis-in-vs-code" %}

#### Apache Tomcat Upgrade – On-Premises

Upgraded Apache Tomcat to version **11.0.30** for applicable On-Premises environments running ARM versions **26.4.8 and 26.4.9**, incorporating security and stability improvements.

#### Apache Tomcat Upgrade – SaaS and Dedicated

Upgraded Apache Tomcat to version **11.0.30** for SaaS and Dedicated environments running ARM version **26.4.13 and later**, improving platform security and reliability.

#### Dev Hub Access Permissions

Fixed an issue where updating Salesforce org permissions unintentionally revoked a user's Dev Hub access when both shared the same name. Salesforce org and Dev Hub permissions are now managed independently.

#### Deactivated Picklist Value Cleanup

Fixed an issue where automatic cleanup of deactivated picklist values did not handle multi-select picklists or values containing special characters.

Deactivated values are now removed from all associated Record Types across Metadata and SFDX repositories, supporting **Replace**, **Replace All**, and **Append** configurations.

#### Deployment Approval Visibility

Fixed an issue where non-admin users configured as Level 1 or Level 2 deployment approvers could not view pending Metadata.zip deployments.

Configured approvers can now view and approve pending deployments regardless of the source type, without requiring additional administrative privileges.

#### Deployment Approval – nCino Org Selection

Fixed an issue where an nCino org configured in Data Deployment Approval settings was unavailable for selection in Deployment Approval settings.

The same org can now be configured independently in both approval settings, regardless of the configuration order.

#### Bulk CI Job Update API – Group Validation

Fixed an issue where the Bulk CI Job Update API accepted nonexistent group names. The API now validates group names and rejects invalid entries with an appropriate error message.

***

## ARM 26.4.12

**Release date:** 20 December 2026

#### User Management – Required Field Validation (New UI) <a href="#user-management-required-field-validation-new-ui" id="user-management-required-field-validation-new-ui"></a>

Enhanced required-field validation in the **Settings → Manage User → Create User, Edit User, and Reset Password** workflows. Submitting these forms now displays inline validation messages for all missing or invalid required fields and automatically scrolls to the first invalid field.

The **Reset Password** workflow also provides clear feedback on password policy requirements and password mismatches. Validation messages disappear as users provide valid inputs, and tooltips explain why an action is disabled when applicable.

Additionally, the underlying code has been refactored to improve maintainability without affecting existing User Management functionality.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/required-field-validation" %}

#### Role Management – Required Field Validation (New UI) <a href="#role-management-required-field-validation-new-ui" id="role-management-required-field-validation-new-ui"></a>

Enhanced required-field validation in the **Settings → Roles → Create/Edit Role** workflow. Clicking **Save** now displays inline validation messages for missing or invalid role names and missing permission selections, automatically scrolling to the first invalid field or section.

Validation messages disappear as users provide valid inputs, and tooltips explain why the Save button is disabled when applicable. Additionally, the underlying code has been refactored to improve maintainability without affecting existing Role Management functionality.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/required-field-validation" %}

#### Repository Registration – Required Field Validation (New UI) <a href="#repository-registration-required-field-validation-new-ui" id="repository-registration-required-field-validation-new-ui"></a>

Enhanced required-field validation in the **Settings → Repository Manager → Register Repository** workflow. Clicking **Save** now displays inline validation messages for all missing or invalid required fields based on the selected SCM provider and authentication type, automatically scrolling to the first invalid field.

Validation messages disappear as users provide valid inputs, and tooltips explain why an action is disabled when applicable. Additionally, the underlying code has been refactored to improve maintainability without affecting existing repository registration and authentication workflows.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/required-field-validation" %}

#### Repository Tags – Required Field Validation (New UI) <a href="#repository-tags-required-field-validation-new-ui" id="repository-tags-required-field-validation-new-ui"></a>

Enhanced required-field validation in the **Settings → Repository Manager → Tags** workflow for both **Create Tag** and **Register Tag** operations. Clicking **Create** or **Register** now displays inline validation messages for missing or invalid required fields, including branch name, tag name, tag selection, and metadata folder path, where applicable.

Validation messages disappear as users provide valid inputs, and tooltips explain why an action is disabled when applicable. Additionally, the underlying code has been refactored to improve maintainability without affecting existing tag creation, registration, and unregistration functionality.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/required-field-validation" %}

#### ALM Registration – Required Field Validation (New UI) <a href="#alm-registration-required-field-validation-new-ui" id="alm-registration-required-field-validation-new-ui"></a>

Enhanced required-field validation in the **Settings → ALM → Register ALM** workflow. Clicking **Save** or **Validate and Save** now displays inline validation messages for all missing or invalid required fields based on the selected ALM type and automatically scrolls to the first invalid field.

Validation messages disappear as users provide valid inputs, and tooltips explain why an action is disabled when applicable. Additionally, the underlying code has been refactored to improve maintainability without affecting existing ALM registration and authentication workflows.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/required-field-validation" %}

#### CI Job Clone API Enhancement <a href="#ci-job-clone-api-enhancement" id="ci-job-clone-api-enhancement"></a>

Enhanced the existing **CI Job Clone API** to allow users to specify the following optional parameters when cloning a CI Job using an ARM API token:

* Branch
* Destination Salesforce Org
* Active Status

These optional parameters enable users to customize cloned CI Jobs in a single API call without requiring manual configuration through the ARM UI. The API validates the provided values and returns the cloned job's configuration details.

This enhancement simplifies automated CI Job provisioning, reduces manual effort, and helps prevent unintended job executions.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/ci-job-clone-api" %}

#### CI Job Lifecycle Management APIs <a href="#ci-job-lifecycle-management-apis" id="ci-job-lifecycle-management-apis"></a>

Introduced new APIs to **create, activate, deactivate, and delete CI Jobs** using an ARM API token, enabling users to automate CI Job lifecycle management without relying on the ARM UI.

New CI Jobs are created as inactive by default unless explicitly configured as active. Deactivated jobs are not triggered by commits or schedules, and running jobs cannot be deleted. All operations follow existing permission controls and are recorded in audit logs.

This enhancement simplifies automated CI/CD provisioning, reduces manual configuration effort, and improves operational efficiency.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/ci-job-lifecycle-apis" %}

#### Bulk CI Job Update API <a href="#bulk-ci-job-update-api" id="bulk-ci-job-update-api"></a>

Introduced a new API that enables users to update multiple CI Jobs in a single request using an ARM API token. Users can apply a common set of configuration changes across selected CI Jobs without modifying each job individually.

Each CI Job is processed independently, ensuring that a failure in one job does not affect the others. Large batch requests are processed asynchronously, with a request ID provided to track individual update results. All changes are recorded in the audit log.

This enhancement simplifies bulk CI Job management, reduces manual configuration effort, and improves release provisioning efficiency.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/bulk-ci-job-update-api" %}

#### Account Lockout Security Enhancement <a href="#account-lockout-security-enhancement" id="account-lockout-security-enhancement"></a>

Enhanced ARM's account lockout mechanism to strengthen protection against unauthorized access. Locked accounts now remain locked across browser sessions, page refreshes, and navigation between authentication pages.

Users must successfully complete security code verification or reset their password to unlock their accounts. This enhancement strengthens protection against brute-force attacks while preserving existing authentication and password recovery workflows.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/account-lockout-security" %}

#### Duplicate CI Job Trigger Fix <a href="#duplicate-ci-job-trigger-fix" id="duplicate-ci-job-trigger-fix"></a>

Fixed an issue where CI Jobs configured with **Trigger Build on Commit** were triggered twice for a single commit despite having only one webhook configured. This fix prevents duplicate build executions and unnecessary resource consumption.

#### Deployment Audit Report Fix <a href="#deployment-audit-report-fix" id="deployment-audit-report-fix"></a>

Fixed an issue where downloaded CSV reports for manual Org-to-Org deployments did not capture all successful deployment iterations. The reporting functionality has been improved to include successful deployment iterations across different Salesforce orgs, ensuring accurate audit reporting and improved governance visibility.

#### Deployment Component Audit Report Fix <a href="#deployment-component-audit-report-fix" id="deployment-component-audit-report-fix"></a>

Fixed an issue where certain successful manual deployments were missing from the **Deployment Component Audit** report and CSV exports. The audit reporting process has been improved to correctly capture deployed components, including deployments whose results were not immediately available.

Additionally, a recovery mechanism has been introduced to restore missing historical audit records where deployment results are accessible, without modifying existing records or introducing duplicates.

Validation-only deployments remain excluded from the audit report by design.

***

## DataLoader and DataLoader Pro 26.4.12

**Release Date:** 20 December 2026

#### Aggregate Query Results in DataLoader Exports

DataLoader Extract jobs now correctly process aggregate queries containing column aliases, including `COUNT`, `WHERE`, and `GROUP BY` queries. The aggregate results are displayed in the interface and included in the downloaded CSV instead of producing an empty file.

***

## ARM 26.4.11

**Release date:** 13 December 2026

#### **Configurable Picklist Value Cleanup**

Introduced a new setting, **Automatically Clean Up Deactivated Picklist Values**, under **Admin → My Account → Salesforce Settings**.

This setting allows administrators to control whether ARM automatically removes deactivated picklist value references from affected Record Types.

* **Enabled (Default):** ARM automatically removes deactivated picklist value references from affected Record Types, preserving the existing behavior.
* **Disabled:** ARM processes only the selected metadata without automatically modifying or including additional Record Types for cleanup.

This enhancement provides administrators with greater flexibility and control over metadata processing without affecting previously committed metadata.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/faq/automatic-cleanup-of-deactivated-picklist-values" %}

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/automatic-picklist-value-cleanup" %}

#### **Plugin Configuration – Required Field Validation (New UI)**

Enhanced required-field validation in the **My Account → Plugins → Configure Plugin** workflow.

When users click **Save**, **Upload and Save**, or **Test Connection**, ARM displays inline validation messages for missing or invalid required fields and automatically scrolls to the first invalid field.

Validation messages are cleared as users provide valid inputs, and informative tooltips explain why an action is disabled, where applicable.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/required-field-validation" %}

#### **SCA Validation Criteria – Required Field Validation (New UI)**

Enhanced required-field validation in the **My Account → Validation Criteria → Static Code Analysis** workflow.

Clicking **Save** now displays inline validation messages for incomplete rule fields, including **Key, Operator, and Value**, and automatically scrolls to the first invalid field.

Validation messages are cleared as users provide valid inputs, making it easier to identify and correct incomplete configurations.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/required-field-validation" %}

#### **Approval Settings – Required Field Validation (New UI)**

Enhanced required-field validation in the **My Account** section across the following workflows:

* Deployment – Approval Settings
* Data Deployment – Approval Settings
* Feature Commit – Approval Settings

Clicking **Save** now displays inline validation messages for missing or invalid required fields and automatically scrolls to the first invalid field.

Validation messages are cleared as users provide valid inputs, and informative tooltips explain why the Save button is disabled, where applicable.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/required-field-validation" %}

#### **ALM Settings – Required Field Validation (New UI)**

Enhanced required-field validation in the **My Account → ALM Settings** workflow.

ARM now displays inline validation messages for missing or invalid **Client ID** and **Client Secret** values and automatically scrolls to the first invalid field.

Additionally, an informative tooltip explains why the **Save** button remains disabled until the Jira settings are successfully validated.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/required-field-validation" %}

#### **CI Job Standard Authentication Fix**

Fixed an issue where CI Job deployments failed with an **HTTP 400 Bad Request** authentication error when using Salesforce orgs configured with Standard authentication without a security token.

ARM now correctly handles authentication for existing Standard-authenticated Salesforce orgs where a security token is not required, allowing CI Job deployments to proceed.

#### **Vlocity Merge Conflict Resolution Fix**

Fixed an issue in EZ-Merge where resolving conflicts for certain Vlocity components, including OmniScripts, incorrectly prompted users to re-authenticate and redirected them to the ARM login page.

Users can now complete the conflict resolution process without unexpected login interruptions.

#### **CI Job SCM Authentication Handling Fix**

Fixed an issue where SCM authentication failures during Git fetch or pull operations resulted in misleading revision validation errors during CI Job execution.

ARM now stops further processing when an SCM authentication failure occurs and displays the appropriate authentication error, allowing users to identify and address the actual cause of the failure.

### **Full Deployment Navigation Fix (New UI)**

Fixed an issue in the New UI where the **Next** button became unresponsive during the Full Deployment workflow due to a navigation error. The navigation flow has been corrected to allow users to proceed to the next step without interruptions.

### **Credential Length Limit Enhancement**

Increased the maximum supported length for passwords and API keys in ARM Credential Management beyond the existing 800-character limit. This enhancement allows users to configure longer API keys, including those generated by Checkmarx, without encountering credential length validation errors.

***

## DataLoader and DataLoader Pro 26.4.11

**Release Date:** 13 December 2026

### Improved Performance for Large CSV Uploads

Data Loader now processes and validates large CSV files more efficiently. Uploading files around 80 MB no longer causes the browser to become unresponsive or crash in the existing and new interfaces.

***

## ARM 26.4.10

**Release date:** 6 December 2026

### Branches Kanban Board - New UI <a href="#branches-kanban-board-new-ui" id="branches-kanban-board-new-ui"></a>

Introduced a new **Branches Kanban** tab on the Dashboard, providing a centralized visual representation of branches across five environment stages: Development, Integration, QA, UAT, and Production.

The Kanban Board automatically updates branch stages based on successful deployments and rollbacks, allowing users to track branch progression and release readiness.

Key capabilities include:

* View branch activity, code coverage, test results, commit details, and deployment status.
* Track ALM Work Items, Commit Labels, Release Labels, Pull Requests, and code analysis results.
* Identify blocked branches, pending approvals, ongoing jobs, and rollbacks.
* Filter branches by name, owner, repository, release label, and activity period.
* Navigate directly to relevant ARM workflows from branch cards.

Additionally, introduced a **Type** field in Repository Registration, Branch Creation, Branch Registration, and Scratch Org Creation, with **Development** selected by default.

Existing branches without a configured Type must be updated manually to appear on the Kanban Board. This feature is available exclusively in the New UI.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/branches-kanban-board" %}

### SFDX Create Module – Required Field Validation (New UI) <a href="#sfdx-create-module-required-field-validation-new-ui" id="sfdx-create-module-required-field-validation-new-ui"></a>

Enhanced required-field validation in the **SFDX Modularization → Create Module** workflow. Clicking **Next** or **Save module** now displays inline validation messages for missing required fields and automatically scrolls to the first invalid field.

Validation messages disappear as users provide valid inputs, and tooltips explain why an action is disabled. Additionally, the underlying code has been refactored to improve maintainability without affecting existing functionality.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/required-field-validation" %}

### Scheduled Deployments – General Availability <a href="#scheduled-deployments-general-availability" id="scheduled-deployments-general-availability"></a>

Scheduled Deployments are now available by default to all ARM customers without requiring feature flag activation.

Users can schedule deployments for a future date, time, and time zone from the **Review & Deploy** screen and edit or cancel scheduled deployments from **Deployment History** before execution.

Existing L1/L2 approval workflows, user permissions, and scheduled deployments remain unaffected. The **Deploy Now**functionality continues to work as before.

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm-1/arm-features/deployment/schedule-a-deployment" %}

### Static Code Analysis – Required Field Validation (New UI) <a href="#static-code-analysis-required-field-validation-new-ui" id="static-code-analysis-required-field-validation-new-ui"></a>

Enhanced required-field validation in the **Reports → Static Code Analysis → New Static Code Analysis** workflow. Clicking **Create** now displays inline validation messages for all missing or invalid required fields and automatically scrolls to the first invalid field.

Validation messages disappear as users provide valid inputs, and tooltips explain why the Create button is disabled. Additionally, the underlying code has been refactored to improve maintainability without affecting existing Static Code Analysis functionality.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/required-field-validation" %}

### Mail Extensions – Required Field Validation (New UI) <a href="#mail-extensions-required-field-validation-new-ui" id="mail-extensions-required-field-validation-new-ui"></a>

Enhanced required-field validation in the **Global Settings → My Account → Mail Extensions** workflow. Clicking **Save**now displays inline validation messages for all missing or invalid extension names and automatically scrolls to the first invalid field.

Validation messages disappear as users provide valid inputs, and tooltips explain why the **Add Extension** or **Save** button is disabled. Additionally, the underlying code has been refactored to improve maintainability without affecting existing Mail Extensions functionality.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/required-field-validation" %}

### Developer Productivity Dashboard – Date Range Fix <a href="#developer-productivity-dashboard-date-range-fix" id="developer-productivity-dashboard-date-range-fix"></a>

Fixed an issue where the **Developer Productivity Dashboard** displayed dates outside the selected custom date range and omitted dates with no commits. The dashboard now displays all dates within the selected range, including the start and end dates, with zero commit counts for dates without activity.

### CodeScan/SonarQube Configuration Validation Fix - New UI <a href="#codescan-sonarqube-configuration-validation-fix-new-ui" id="codescan-sonarqube-configuration-validation-fix-new-ui"></a>

Fixed validation and Save button enablement issues in the **My Account → CodeScan/SonarQube Configuration**section.

The **Baseline Branch** is now correctly validated as a mandatory field, and users can save the configuration by providing only the Scan Project and Baseline Branch. Salesforce Org and Repository remain optional and no longer prevent users from saving the configuration when left empty.

These changes ensure consistent configuration behavior across the Classic and New UI.

***

## DataLoader and DataLoader Pro 26.4.10

**Release Date:** 6 December 2026

### Load Saved Details When Editing Data Loader Basic Jobs <a href="#load-saved-details-when-editing-data-loader-basic-jobs" id="load-saved-details-when-editing-data-loader-basic-jobs"></a>

Editing an existing DataLoader Basic extract job now loads its saved Salesforce environment, login details, and selected objects. The **Edit extract process** wizard displays the existing configuration, allowing it to be reviewed and modified.

***

## ARM 26.4.9

**Release Date:** 29 November 2026

#### Enhanced Salesforce Authentication in Preparation for SOAP API Login Retirement <a href="#id-1.-enhanced-salesforce-authentication-in-preparation-for-soap-api-login-retirement" id="id-1.-enhanced-salesforce-authentication-in-preparation-for-soap-api-login-retirement"></a>

Enhanced Salesforce authentication in ARM in preparation for Salesforce's upcoming retirement of SOAP API username and password authentication.

The **Standard authentication** option is no longer available for new Salesforce Org and Dev Hub registrations across both Classic and New UI, including API-based registrations. Users are encouraged to register Salesforce Orgs using **OAuth authentication through External Client Applications (ECA)**.

Existing Salesforce Orgs registered using Standard authentication can continue to operate, subject to Salesforce's authentication requirements. Users can update their existing credentials or migrate to OAuth authentication.

ARM also provides improved error messages to help users identify authentication failures related to Salesforce permissions, security tokens, and SOAP API login restrictions.

**Note:** Customers using Standard authentication are encouraged to migrate to OAuth before Salesforce retires SOAP API login in Summer '27.

[Learn more about Salesforce SOAP API Login Retirement](https://help.salesforce.com/s/articleView?id=005132110\&type=1)

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/salesforce-authentication-changes" %}

#### Enhanced EZ-Merge Pull Requests with Iterative Changes and Automatic Revalidation <a href="#id-2.-enhanced-ez-merge-pull-requests-with-iterative-changes-and-automatic-revalidation" id="id-2.-enhanced-ez-merge-pull-requests-with-iterative-changes-and-automatic-revalidation"></a>

Enhanced the **EZ-Merge** workflow to support iterative changes and automatic revalidation of pull requests before completing a merge.

Users can enable the **Create Pull Request Before Merge Validations** option under Merge Settings to create a pull request before executing deployment validations and static code analysis.

Additional commits made to the temporary branch are automatically detected, triggering the configured validations again while retaining the existing pull request and previous validation results.

Additionally, the **Back Sync Changes to Source Branch** option allows users to automatically synchronize changes from the temporary branch back to the original source branch.

This enhancement improves flexibility, collaboration, and validation accuracy throughout the merge process.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/ez-merge-pr-revalidation" %}

#### Enhanced Deployment Notes with Approver Visibility and Clickable Links <a href="#id-3.-enhanced-deployment-notes-with-approver-visibility-and-clickable-links" id="id-3.-enhanced-deployment-notes-with-approver-visibility-and-clickable-links"></a>

Enhanced **Deployment Notes** to provide better visibility and accessibility during the deployment approval process.

Approvers can now review deployment notes through a dedicated, read-only **Deployment Notes** tab before approving or rejecting a deployment.

URLs included in deployment notes are now clickable and open in a new browser tab from both the approval screen and Deployment History. Support for special characters in deployment notes has also been improved.

This enhancement provides approvers with better access to relevant deployment information, supporting informed approval decisions.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/enhanced-deployment-notes" %}

#### Update Existing Commit Templates from EZ-Commit <a href="#id-4.-update-existing-commit-templates-from-ez-commit" id="id-4.-update-existing-commit-templates-from-ez-commit"></a>

Enhanced **EZ-Commit** to allow users to update existing Commit Templates with newly selected metadata components during the commit process.

When a commit is initiated using an existing Commit Template, users can choose to either update the existing template or create a new template.

ARM ensures that newly selected components are added without creating duplicate entries while respecting existing user permissions.

This enhancement simplifies Commit Template management and eliminates the need to manually update templates when additional metadata components are introduced.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/update-commit-templates" %}

#### Updated Default Behavior for Ignore Developer Files <a href="#id-5.-updated-default-behavior-for-ignore-developer-files" id="id-5.-updated-default-behavior-for-ignore-developer-files"></a>

Updated the **Ignore Developer Files** option to be **disabled by default** across the following workflows in both Classic and New UI:

* Deployment Settings
* CI Jobs
* EZ-Commit
* EZ-Merge

Users can manually enable this option to exclude developer files listed in the repository's `.forceignore` file based on their requirements.

When disabled, ARM retains its existing package generation behavior, ensuring that existing customer workflows remain unaffected unless the option is explicitly enabled.

All other functionality of the Ignore Developer Files option remains unchanged.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/ignore-developer-files" %}

#### Fixed Incorrect CI Job Names During Parallel Executions <a href="#id-6.-fixed-incorrect-ci-job-names-during-parallel-executions" id="id-6.-fixed-incorrect-ci-job-names-during-parallel-executions"></a>

Resolved an issue where the **CI Job History** screen incorrectly displayed the cloned CI Job name for both the original and cloned jobs when executed in parallel.

ARM now correctly displays the respective CI Job names throughout the execution lifecycle, including **In Progress** and **Completed** states.

This fix ensures accurate job identification and improves visibility when monitoring multiple CI Jobs running simultaneously.

#### Fixed Salesforce Org Mapping Save and Deletion Issues <a href="#id-7.-fixed-salesforce-org-mapping-save-and-deletion-issues" id="id-7.-fixed-salesforce-org-mapping-save-and-deletion-issues"></a>

Resolved multiple issues in **Salesforce Org Mappings** across both Classic and New UI, where deleted mappings reappeared, valid existing mappings were unintentionally removed, and saving mapping configurations resulted in application errors.

ARM now correctly preserves existing mappings, prevents duplicate entries, and ensures that only intentionally removed manual mappings are deleted.

Additionally, mappings managed through **My Profile** are now read-only within Salesforce Org Mappings and are automatically updated based on the user's profile configuration and access permissions when the mappings are saved.

This fix improves mapping accuracy, prevents unintended data loss, and ensures reliable Salesforce Org Mapping management.

#### Fixed Incorrect Revision Selection in GitHub Webhook-Triggered CI Jobs <a href="#id-8.-fixed-incorrect-revision-selection-in-github-webhook-triggered-ci-jobs" id="id-8.-fixed-incorrect-revision-selection-in-github-webhook-triggered-ci-jobs"></a>

Resolved an issue where **GitHub webhook-triggered CI Jobs** incorrectly selected the **From Revision** when the **Process Commit Revision Received via Hook Only** option was enabled, causing previously deployed metadata changes to be included in subsequent builds.

ARM now correctly determines the From Revision using the GitHub webhook payload for both direct commits and pull request merges.

This fix ensures accurate revision comparison, prevents unnecessary redeployment of previously processed changes, and improves the reliability of incremental CI deployments.

#### Fixed Blank Page Issue When Switching to the New UI <a href="#id-9.-fixed-blank-page-issue-when-switching-to-the-new-ui" id="id-9.-fixed-blank-page-issue-when-switching-to-the-new-ui"></a>

Resolved an issue where users encountered a blank page after logging in or switching from the Classic UI to the New UI when their organization's network firewall blocked FullStory requests.

ARM now handles blocked or redirected FullStory requests without interrupting the application loading process.

This fix ensures a seamless transition to the New UI and allows users to access ARM without being affected by FullStory-related network restrictions.

#### Fixed Custom Object Plural Label Change Detection in Deployments <a href="#id-10.-fixed-custom-object-plural-label-change-detection-in-deployments" id="id-10.-fixed-custom-object-plural-label-change-detection-in-deployments"></a>

Resolved an issue where changes made exclusively to the **Plural Label (**`<pluralLabel>`**)** of a Salesforce custom object were not detected during revision-based deployments, resulting in a **“No metadata found”** error.

ARM now correctly identifies and includes custom object metadata when only the Plural Label has been modified across **Single Revision Deployments, Revision Range Deployments, Commit History Deployments, and CI Jobs**.

This fix ensures accurate metadata change detection and prevents valid custom object updates from being excluded from deployment packages.

#### Improved Error Details for Branching Baseline Failures <a href="#id-11.-improved-error-details-for-branching-baseline-failures" id="id-11.-improved-error-details-for-branching-baseline-failures"></a>

Resolved an issue where **Branching Baseline** execution logs displayed only a generic error message when a Git push was rejected due to repository protection rules or security policies.

ARM now displays detailed error information returned by the Git provider directly in the Branching Baseline execution logs, including the rejection reason, violated repository rules, affected metadata file paths, and relevant remediation links, where available.

This fix helps users quickly identify the root cause of baseline failures and take appropriate corrective actions without relying on backend logs.

#### Fixed Automatic Log Refresh in Deployment History (New UI) <a href="#id-12.-fixed-automatic-log-refresh-in-deployment-history-new-ui" id="id-12.-fixed-automatic-log-refresh-in-deployment-history-new-ui"></a>

Resolved an issue where the **Deployment History** log drawer did not automatically refresh during ongoing deployments, requiring users to manually refresh the logs or reload the page.

ARM now automatically refreshes deployment logs during execution, including validation and Validate-Deploy operations.

This fix improves real-time visibility into deployment progress and eliminates the need for manual log refreshes during ongoing operations.

#### Improved Salesforce Authentication for Vlocity Local Compilation

Resolved an issue where Vlocity deployments with Local Compilation enabled could invalidate Salesforce authentication for organizations registered using OAuth via External Client Applications (ECA), requiring customers to repeatedly re-authenticate their Salesforce Orgs.

ARM now uses the current access token instead of the refresh token to authenticate the Salesforce CLI, preventing conflicts with Salesforce's Refresh Token Rotation mechanism.

This fix applies to both Vlocity CI Jobs and Vlocity deployments, including Pack Retry operations. Existing Local Compilation functionality remains unchanged, with no changes to the user interface.

Additionally, authentication failures now stop the affected Vlocity operation with a clear error message.

#### Improved Authentication Error Handling for Vlocity CI Jobs

Resolved an issue where Vlocity CI Jobs displayed misleading deployment errors when Salesforce rejected the connection from the AutoRABIT agent server.

ARM now validates the Salesforce connection before executing Vlocity deployment and Pack Retry operations. If authentication fails, ARM stops the deployment and displays a clear error message in the deployment logs, guiding users to verify their Connected App IP restrictions or re-authorize the Salesforce Org.

ARM also identifies authentication failures that occur during deployment and displays appropriate error messages.

This fix applies to Vlocity CI Jobs with or without Local Compilation enabled, helping customers quickly identify and resolve authentication issues without unnecessary DataPack troubleshooting.

***

## ARM 26.4.8

**Release date:** 22 November 2026

**Improved Error Details for Environment Provisioning Template Failures**

Enhanced **Environment Provisioning Template execution logs** to provide clearer and more actionable error information when an execution fails.

ARM now displays detailed failure information, including the affected execution step, relevant configuration, and underlying error messages, helping users quickly identify issues, make necessary corrections, and retry failed executions.

Additionally, introduced a new execution status, **Partially Successful**, alongside the existing **Successful** and **Failed** statuses. Previously, if even one record migration failed, the entire execution was marked as Failed. With this enhancement, ARM now displays **Partially Successful** when some records are migrated successfully while others fail, providing better visibility into the overall execution outcome.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/enhanced-template-execution-logs" %}

#### Enhanced SAML Single Sign-On with Federation ID Support (New UI) <a href="#id-2.-enhanced-saml-single-sign-on-with-federation-id-support-new-ui" id="id-2.-enhanced-saml-single-sign-on-with-federation-id-support-new-ui"></a>

Enhanced **SAML Single Sign-On (SSO)** to support user identification through a configurable **Federation ID**.

Administrators can now assign a unique Federation ID to ARM users and configure SSO to identify users by **Username, Federation ID, or Microsoft Entra ID**.

When Federation ID is selected, ARM matches the value received in the SAML assertion against the user's configured Federation ID, simplifying user authentication while preserving existing SSO configurations and username/password login options.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/sso-with-federation-id" %}

#### Unified CodeScan Project for Version Control Scans <a href="#id-3.-unified-codescan-project-for-version-control-scans" id="id-3.-unified-codescan-project-for-version-control-scans"></a>

Enhanced **CodeScan integration** to ensure that scans performed through **EZ-Commit, EZ-Merge, CI Jobs, Deployments, and standalone Reports** are consistently associated with the same CodeScan project for a given repository.

ARM now retrieves **Baseline branches** from the appropriate CodeScan project, enabling users to select existing baselines for changed-line scanning.

This improvement provides more consistent scan results and better visibility across version control workflows while preserving existing project mappings.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/unified-codescan-projects" %}

#### Improved Required Field Validation for Deployment Creation (New UI) <a href="#id-4.-improved-required-field-validation-for-deployment-creation-new-ui" id="id-4.-improved-required-field-validation-for-deployment-creation-new-ui"></a>

Enhanced the **Create Deployment and Quick Deploy** workflows with clear, user-friendly validation for mandatory fields.

When users click **Next, Submit, or Deploy** without completing required information, ARM now highlights missing or invalid fields, displays inline error messages, and automatically navigates to the first field requiring attention.

Additionally, meaningful tooltips explain why an action is unavailable, helping users resolve validation errors before proceeding with deployment.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/required-field-validation" %}

#### Improved Required Field Validation for External Pull Request Creation (New UI) <a href="#id-5.-improved-required-field-validation-for-external-pull-request-creation-new-ui" id="id-5.-improved-required-field-validation-for-external-pull-request-creation-new-ui"></a>

Enhanced the **External Pull Request creation** workflow with clear, user-friendly validation for mandatory fields.

When users click **Create Pull Request** without completing required information, ARM now highlights missing or invalid fields, displays inline error messages, and automatically navigates to the first field requiring attention.

Additionally, meaningful tooltips explain why the **Create Pull Request** button is unavailable, helping users resolve validation errors and create pull requests more efficiently.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/required-field-validation" %}

#### Improved Required Field Validation for Get Org Differences (New UI) <a href="#id-6.-improved-required-field-validation-for-get-org-differences-new-ui" id="id-6.-improved-required-field-validation-for-get-org-differences-new-ui"></a>

Enhanced the **Get Org Differences** workflow with clear, user-friendly validation for mandatory fields and run configurations.

When users click **Save** or **Save and Run** without completing required information, ARM now highlights missing or invalid fields, displays inline error messages, and automatically navigates to the first field requiring attention.

Additionally, meaningful tooltips explain why an action is unavailable, helping users resolve validation errors before saving or running Org Differences.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/required-field-validation" %}

#### Improved Required Field Validation for Release Label Creation and Editing (New UI) <a href="#id-7.-improved-required-field-validation-for-release-label-creation-and-editing-new-ui" id="id-7.-improved-required-field-validation-for-release-label-creation-and-editing-new-ui"></a>

Enhanced the **Create and Edit Release Label** workflows with clear, user-friendly validation for mandatory fields and revision selection.

When users click **Save** without completing required information, ARM now highlights missing or invalid fields, displays inline error messages, and automatically navigates to the first field requiring attention.

Additionally, ARM provides clear validation feedback when fewer than **two revisions** are selected and meaningful tooltips explaining why the **Save** button is unavailable.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/required-field-validation" %}

#### Added Ignore Developer Files Option for Salesforce Deployments <a href="#id-8.-added-ignore-developer-files-option-for-salesforce-deployments" id="id-8.-added-ignore-developer-files-option-for-salesforce-deployments"></a>

Introduced a new **Ignore Developer Files** option, enabled by default, across **Deployment Settings, CI Jobs, EZ-Commit, and EZ-Merge** in both Classic and New UI.

When enabled, ARM automatically excludes unnecessary development files, such as test files, editor configurations, and TypeScript files with corresponding JavaScript files, while preserving required metadata.

This enhancement helps prevent deployment failures caused by unnecessary development files and ensures consistent file handling during validation and deployment.

**Note:** **Starting with this release, the Ignore Developer Files option will be enabled by default, automatically excluding files listed in the repository's `.forceignore` file. If you need to include these files during Commit, Merge, or Deployment operations, manually disable this option in the respective workflow.**

**From the next release, this option will be disabled by default.**

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/ignore-developer-files" %}

#### Clone Release Labels with Existing Configurations and Revisions (New UI) <a href="#id-9.-clone-release-labels-with-existing-configurations-and-revisions-new-ui" id="id-9.-clone-release-labels-with-existing-configurations-and-revisions-new-ui"></a>

Introduced a new **Clone Release Label** option, allowing users to quickly create a Release Label by copying an existing one.

Users can click the **Clone** icon, provide a unique Release Label name, and automatically copy all existing configurations, including repository, branch, label type, and associated revisions.

The cloned Release Label can be managed independently, allowing users to add or remove revisions without affecting the original.

This enhancement reduces manual effort, saves time, and ensures consistency when creating similar Release Labels.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/clone-release-labels" %}

#### API Support for Deploying Existing Release Labels <a href="#id-10.-api-support-for-deploying-existing-release-labels-arm-1.0" id="id-10.-api-support-for-deploying-existing-release-labels-arm-1.0"></a>

Introduced new **Deployment APIs** that allow users to initiate Salesforce deployments using existing ARM Release Labels and monitor deployment status through external tools and CI/CD pipelines.

The **POST API** enables users to deploy or validate an existing Release Label against a destination Salesforce org, with support for configurable deployment options.

The **GET API** allows users to track deployment progress, retrieve execution status, and review failure details when available.

This enhancement simplifies automated Salesforce org promotion, reduces manual intervention, and provides consistent deployment tracking through ARM Deployment History.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/whats-new/release-label-deployment-apis" %}

#### Fixed Missing Commit Details for Branch & Pull Request API <a href="#id-11.-fixed-missing-commit-details-for-branch-and-pull-request-api" id="id-11.-fixed-missing-commit-details-for-branch-and-pull-request-api"></a>

Resolved an issue where commits created through the **Branch & Pull Request API** appeared as Completed in Commit History, but the **Log** and **Committed Files** tabs displayed no information.

ARM now correctly displays commit processing steps, detailed execution logs, and committed files with their corresponding change actions.

Additionally, **Commit History** now reflects the appropriate execution status, including **In Progress, Failed, and No Modifications**, providing better visibility and troubleshooting for API-initiated commits.

#### Fixed Incorrect “No Modifications” Status in CI Jobs <a href="#id-12.-fixed-incorrect-no-modifications-status-in-ci-jobs" id="id-12.-fixed-incorrect-no-modifications-status-in-ci-jobs"></a>

Addressed an issue where **CI Jobs** incorrectly reported **“Build has no modification”** despite metadata changes being available for deployment.

The correction improves revision comparison and change detection, helping CI Jobs accurately identify modified components and process eligible changes during deployment.

#### Fixed Incorrect “No Modifications” Status in Incremental CI Jobs <a href="#id-13.-fixed-incorrect-no-modifications-status-in-incremental-ci-jobs" id="id-13.-fixed-incorrect-no-modifications-status-in-incremental-ci-jobs"></a>

Resolved an issue where **SFDX Incremental CI Jobs** incorrectly reported **“No Modifications”** when metadata components were stored directly under the selected package directory instead of the standard `main/default` structure.

ARM now correctly identifies and packages modified metadata components from both folder structures, including repositories using a combination of both layouts.

This fix ensures accurate change detection, prevents metadata components from being unintentionally excluded, and improves the reliability of incremental CI deployments.

#### Fixed Dark Theme Display Issues in Deployment Component Audit Report <a href="#id-14.-fixed-dark-theme-display-issues-in-deployment-component-audit-report" id="id-14.-fixed-dark-theme-display-issues-in-deployment-component-audit-report"></a>

Resolved a UI issue in the **Deployment Component Audit Report** where deployment group headers displayed incorrect background and text colors under **Dark Theme**, making deployment details difficult to read.

ARM now applies consistent Dark Theme styling to the **Grouped by Deployment** tab, ensuring proper text visibility, improved contrast, and a consistent viewing experience across deployment groups and component details.

#### Updated Time Zone Support for Alberta and Northwest Territories, Canada <a href="#id-15.-updated-time-zone-support-for-alberta-and-northwest-territories-canada" id="id-15.-updated-time-zone-support-for-alberta-and-northwest-territories-canada"></a>

Updated ARM's time-zone support to reflect the Canadian time-zone changes effective **November 1, 2026**.

ARM now correctly recognizes **UTC−06:00** for **America/Edmonton, America/Yellowknife, and America/Inuvik**, instead of the previously displayed UTC−07:00 offset.

This update improves time-zone accuracy and consistency across ARM, helping customers maintain accurate time-related information and meet regional compliance requirements.

#### Apache Tomcat 11.0.27 Platform Upgrade for ARM On-Premises <a href="#id-16.-apache-tomcat-11.0.27-platform-upgrade-for-arm-on-premises" id="id-16.-apache-tomcat-11.0.27-platform-upgrade-for-arm-on-premises"></a>

Upgraded **Apache Tomcat to version 11.0.27** for supported ARM on-premises environments.

***

## ARM 26.4.7

**Release date:** 15 November 2026

#### Improved GitHub OAuth Authorization Error Handling <a href="#improved-github-oauth-authorization-error-handling" id="improved-github-oauth-authorization-error-handling"></a>

Resolved an issue where users were **unexpectedly logged out of ARM** when registering or re-authorizing GitHub repositories without the required organization permissions.

ARM now displays a **clear error message with guidance to resolve authorization issues**, allowing users to grant the necessary permissions without creating a new OAuth application or resetting existing credentials.

#### Fixed Salesforce OAuth Authentication Failures in CI Jobs <a href="#fixed-salesforce-oauth-authentication-failures-in-ci-jobs" id="fixed-salesforce-oauth-authentication-failures-in-ci-jobs"></a>

Resolved an issue where **CI Job deployments failed due to Salesforce authentication requests being redirected to the org's My Domain URL**, resulting in security policy restrictions.

ARM now uses the **registered Salesforce login URL** for authentication with External Client App (ECA) connections, preventing unexpected login failures caused by URL restrictions.

This fix improves **CI Job deployment reliability for DX and Non-DX repositories** while maintaining existing deployment functionality.

**Note:** Deployment and metadata API requests continue to use the Salesforce instance URL.

#### Fixed Search and Substitute for Dashboard Users During Deployment <a href="#fixed-search-and-substitute-for-dashboard-users-during-deployment" id="fixed-search-and-substitute-for-dashboard-users-during-deployment"></a>

Resolved an issue where **Search and Substitute failed to replace Dashboard running users** when multiple usernames were provided as comma-separated values, resulting in deployment failures.

ARM now correctly identifies and replaces matching usernames from the configured list, ensuring **accurate Dashboard user substitutions** during deployments and CI Jobs.

#### Fixed Missing Metadata Components During SFDX Deployments <a href="#fixed-missing-metadata-components-during-sfdx-deployments" id="fixed-missing-metadata-components-during-sfdx-deployments"></a>

Resolved an issue where **Sharing Reasons and Translation metadata were excluded from deployments** when more than 50 Skip Members were configured and the **Do not include Skip Members** option was enabled.

ARM now correctly includes the required metadata components, preventing **“No local changes to deploy”** errors and ensuring successful deployment validation.

#### Improved Credential Management and Private Credential Visibility <a href="#improved-credential-management-and-private-credential-visibility" id="improved-credential-management-and-private-credential-visibility"></a>

Enhanced credential management to allow **Super Admins to enable or disable Manage Credentials** for their own accounts.

Additionally, resolved an issue where **other users' Private credentials were visible in credential selection dropdowns**, including Branch Creation and EZ-Commit.

Credential dropdowns now display only the **logged-in user's Private credentials and Global credentials**, improving credential privacy and preventing incorrect credential selection.

#### Fixed Object Translation Errors in SFDX CI Job Deployments <a href="#fixed-object-translation-errors-in-sfdx-ci-job-deployments" id="fixed-object-translation-errors-in-sfdx-ci-job-deployments"></a>

Resolved an issue where **SFDX CI Jobs failed due to orphaned field translation files** when the **Ignore Installed Components** or **Skip Members** option was enabled.

ARM now correctly excludes the entire object translation folder, preventing metadata validation errors and ensuring successful CI Job deployments.

#### Fixed Deployment Status Update Failures in Vlocity CI Jobs <a href="#fixed-deployment-status-update-failures-in-vlocity-ci-jobs" id="fixed-deployment-status-update-failures-in-vlocity-ci-jobs"></a>

Resolved an issue where **Vlocity CI Jobs encountered HTTP 500 errors** while updating deployment status, even when the deployment completed successfully.

ARM now correctly updates deployment status and recognizes successful Vlocity retry operations.

Additionally, **deployment logs now display detailed DataPack errors and failure summaries**, making it easier to identify and troubleshoot deployment failures.

#### Fixed WaveDataflow Retrieval in Branching Baseline <a href="#fixed-wavedataflow-retrieval-in-branching-baseline" id="fixed-wavedataflow-retrieval-in-branching-baseline"></a>

Resolved an issue where **WaveDataflow components associated with CRM Analytics recipes were missing** during Branching Baseline operations.

ARM now automatically identifies and retrieves these components, ensuring they are correctly included in the repository.

This fix also improves WaveDataflow retrieval across other supported metadata retrieval operations.

#### Fixed SharingReason Validation Failures in SFDX Deployments <a href="#fixed-sharingreason-validation-failures-in-sfdx-deployments" id="fixed-sharingreason-validation-failures-in-sfdx-deployments"></a>

Resolved an issue where **deployment validation failed when only a SharingReason component was selected**, due to an incomplete parent CustomObject definition being included in the deployment package.

ARM now correctly processes selected SharingReason components, preventing unnecessary validation errors in **Single Revision and Revision Range deployments**.

#### Fixed Incorrect Commit Status in EZ-Commit <a href="#fixed-incorrect-commit-status-in-ez-commit" id="fixed-incorrect-commit-status-in-ez-commit"></a>

Resolved an issue where **EZ-Commit continued to display "In Progress"** even when the commit was awaiting approval, preventing users from approving or rejecting it.

ARM now correctly updates and displays the commit status, ensuring users can proceed with the **approval or rejection workflow** without unnecessary delays.

#### Added Mandatory Dev Hub Org Validation for CI Jobs <a href="#added-mandatory-dev-hub-org-validation-for-ci-jobs" id="added-mandatory-dev-hub-org-validation-for-ci-jobs"></a>

Resolved an issue where users could create **Package Installation CI Jobs (Types 9 and 10)** without selecting a Dev Hub Org when the **Create a scratch org and install package** option was enabled.

ARM now validates the **Dev Hub Org** selection and displays an appropriate error message, preventing users from proceeding until the required configuration is provided.

#### Improved Required Field Validation for Merge Request Creation (New UI) <a href="#improved-required-field-validation-for-merge-request-creation-new-ui" id="improved-required-field-validation-for-merge-request-creation-new-ui"></a>

Enhanced the **Merge Request creation process** with clear, user-friendly validation for mandatory fields.

When users click **Create Merge Request** without completing required fields, ARM now highlights the missing information, displays inline error messages, and automatically navigates to the first invalid field.

Additionally, ARM automatically populates the **Target Branch** based on the selected Source Branch's default configuration and provides meaningful tooltips when Merge Request creation is unavailable.

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm-1/arm-features/version-control/ez-merge/merge-requests/required-field-validation-for-merge-request-creation-new-ui" %}

#### Improved Required Field Validation for SFDX Package Version Creation (New UI) <a href="#improved-required-field-validation-for-sfdx-package-version-creation-new-ui" id="improved-required-field-validation-for-sfdx-package-version-creation-new-ui"></a>

Enhanced the **Create Package Version** workflow with clear, user-friendly validation for mandatory fields.

When users click **Create** without completing required fields, ARM now highlights the missing or invalid information, displays inline error messages, and automatically navigates to the first invalid field.

Additionally, meaningful tooltips explain why the **Create** button is unavailable, helping users complete package version creation more efficiently.

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm-1/arm-features/salesforce-dx/create-an-unlocked-managed-package/required-field-validation-for-sfdx-package-version-creation-new-ui" %}

#### Improved Required Field Validation for Commit Label Creation (New UI) <a href="#improved-required-field-validation-for-commit-label-creation-new-ui" id="improved-required-field-validation-for-commit-label-creation-new-ui"></a>

Enhanced the **Create Commit Label** workflow with clear, user-friendly validation for mandatory fields.

When users click **Create** without completing required fields, ARM now highlights the missing information, displays inline error messages, and automatically navigates to the first invalid field.

Additionally, meaningful tooltips explain why the **Create** button is unavailable, helping users create Commit Labels more efficiently.

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm-1/arm-features/version-control/change-labels/commit-labels/required-field-validation-for-commit-label-creation-new-ui" %}

#### Enhanced Deployment Component Audit Report for CI Jobs and Quick Deployments (New UI) <a href="#enhanced-deployment-component-audit-report-for-ci-jobs-and-quick-deployments-new-ui" id="enhanced-deployment-component-audit-report-for-ci-jobs-and-quick-deployments-new-ui"></a>

Enhanced the **Deployment Component Audit Report** to display associated **ALM Stories** for CI Job builds and rollbacks, improving traceability of deployed changes.

Additionally, **Quick Deployments initiated from CI Jobs** are now automatically recorded in the audit report upon successful completion, with their own deployment ID and completion time.

These improvements provide more accurate deployment tracking and audit visibility across CI operations.

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm-1/arm-features/reports/deployment-component-audit-report" %}

***

## DataLoader and DataLoader Pro 26.4.7

**Release Date:** 15 November 2026

#### Complete Relationship Data in Data Loader Exports <a href="#id-4.-complete-relationship-data-in-data-loader-exports" id="id-4.-complete-relationship-data-in-data-loader-exports"></a>

Resolved an issue where parent relationship fields included in a Data Loader query appeared blank in the exported CSV even though Salesforce returned values. Data Loader now processes and exports the related field data correctly, including queries using grouping, limits, ordering, currency fields, and nested relationships.

***

## ARM 26.4.6

**Release date:** 8 November 2026

#### Automatic Field Population in EZ-Commit (New UI)

Enhanced the **EZ-Commit workflow** to automatically populate known values and suggest relevant information, reducing repetitive manual entry and improving user efficiency.

ARM now automatically fills fields such as **Reviewer Email, Salesforce Org Author, Parent Branch, and Credentials** when the information is available. It also suggests meaningful values for **Commit Labels, Commit Comments, and Branch Names** based on the current context.

All automatically populated and suggested values remain **editable**, allowing users to review and modify them before proceeding.

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm-1/arm-features/version-control/ez-commits/automatic-field-population-in-ez-commit-new-ui" %}

#### Enhanced SIEM Audit Logging for User Creation

Enhanced **ARM's Security Information and Event Management (SIEM) audit logging** to capture user creation activities, improving security monitoring and audit traceability.

ARM now records an **audit event whenever a user account is created**, including the administrator who performed the action. This applies to user creation through both the **ARM UI and APIs**.

This enhancement improves **user activity tracking, security auditing, and compliance reporting**, while maintaining existing audit logging functionality.

**Note:** Audit logging must be enabled for these events to be recorded.

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm-1/security-information-and-event-management/arm-event-type" %}

#### Improved Required Field Validation in EZ-Commit (New UI)

Enhanced the **Create EZ-Commit workflow** with clearer required-field validation to help users identify and correct missing information.

The **Next and Submit** buttons now remain enabled, and clicking them highlights missing required fields with **inline error messages**. ARM automatically scrolls to the first missing field, allowing users to quickly identify and complete the required information.

Validation messages disappear as fields are completed, providing a **smoother and more intuitive EZ-Commit experience**.

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm-1/arm-features/version-control/ez-commits/required-field-validation-in-ez-commit-new-ui" %}

#### Optimized Branch Baseline Processing with Queue Management

Enhanced **Branch Baseline processing** by introducing a queue mechanism that limits the number of concurrent baseline operations(Two), preventing excessive server resource consumption and improving overall application stability.

When the concurrent processing limit is reached, additional baseline requests are automatically **queued and processed as capacity becomes available**. Users can view and cancel queued requests, with support available in both **Classic and New UI**.

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm-1/getting-started-1/registration/branching-baseline/queued-processing-and-concurrent-execution-limit" %}

#### Improved EZ-Merge with Automatic Field Population and Required Field Validation (New UI)

Enhanced the **EZ-Merge workflow** to reduce manual effort and improve usability by automatically populating known values and providing clearer required-field validation.

ARM now automatically fills the **Target Branch** based on the selected source branch, populates **Reviewer Emails**, and applies **Deployment Validation and Static Code Analysis** options based on the organization's Merge Review Settings.

The **Dry Run and Merge** buttons remain enabled, and clicking them highlights missing required fields with **inline error messages**, allowing users to identify and correct missing information before proceeding.

All automatically populated values remain editable, providing a smoother and more efficient merge experience.

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm-1/arm-features/version-control/ez-merge/automatic-field-population-and-improved-required-field-validation-in-ez-merge-new-ui" %}

#### Improved Required Field Validation in Commit Templates (New UI)

Enhanced the **Create Commit Template workflow** with clearer required-field validation to simplify template creation, editing, and cloning.

The **Next and Save Template** buttons now support click-based validation, highlighting missing required fields such as **Template Name, Source Org, and Metadata Selection** with inline error messages.

ARM automatically scrolls to the first missing field, and validation messages disappear as users complete the required information. When an action is temporarily unavailable, a tooltip explains the reason, providing a **smoother and more intuitive user experience**.

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm-1/arm-features/version-control/commit-templates/improved-required-field-validation-in-commit-templates-new-ui" %}

#### Introduced "Select All" Option for Release Labels (Classic and New UI)

Enhanced the **Release Label creation and update workflow** by introducing a **Select All** option, allowing users to select or deselect all available revisions with a single click.

Users can continue to select or deselect individual revisions as needed, reducing manual effort and simplifying Release Label management.

This enhancement is available in both **Classic UI and New UI**.

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm-1/arm-features/version-control/change-labels/release-labels/select-all-revisions-in-release-labels-new-ui" %}

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm/arm-features/version-control/change-labels/release-labels/select-all-revisions-in-release-labels-classic-ui" %}

#### Extended Branch and Pull Request API Support for DX Repositories

Enhanced the **ARM Branch and Pull Request API** to support **Salesforce DX (Source Format) repositories**, extending the existing functionality available for metadata-format repositories.

Users can now automate **branch creation, Salesforce metadata retrieval, commit operations, and Pull Request creation** for DX repositories through a single API request. The enhancement also supports existing branches, package directory selection, and Commit History tracking.

**Note:** For DX repositories with multiple package directories, users must specify the target package directory in the API request.

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm-1/introduction-to-arm-developer-apis/api-references" %}

#### Update Repository Remote URL from Version Control Repositories (New UI)

Introduced the ability for **Super Admins** to update a repository's remote URL directly from the **Version Control Repositories** screen without requiring Support assistance.

Users can now modify repository URLs when migrating repositories, renaming organizations, or switching connection methods such as HTTPS and SSH.

ARM automatically updates the repository URL across associated configurations and records, ensuring consistency across existing workflows.

The enhancement includes **URL validation, confirmation prompts, progress tracking, and audit logging**, providing a secure and streamlined repository management experience.

**Note:** This functionality is available only to the registered organization's Super Admin.

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm-1/getting-started-1/registration/version-control-repository/update-repository-remote-url-in-version-control-repositories-new-ui" %}

#### Fixed Missing Skip Org Mappings Permission in Role Management (New UI)

Resolved an issue where the **Skip Org Mappings** permission was not visible when creating or editing roles in the **New UI**, preventing authorized users from assigning it.

The permission is now consistently available under **Special Permissions in Version Control**, matching the Classic UI experience.

This fix also ensures that existing **Skip Org Mappings** permissions are preserved when roles are edited and saved, preventing unintended permission changes.

**Note:** Roles that previously lost this permission must be updated manually to restore it.

#### Fixed CRM Analytics Metadata Deletion Failures in EZ-Commit

Resolved an issue where **EZ-Commit failed when processing deleted CRM Analytics (Wave) metadata components** in Salesforce DX (SFDX) repositories.

ARM now supports deletion of **WaveApplication, WaveComponent, WaveDashboard, WaveDataset, WaveLens, WaveRecipe, and WaveXmd** metadata types, allowing users to commit these deletions to Git repositories without encountering metadata recognition errors.

#### Improved Test Class Validation for Multiple Salesforce Orgs in EZ-Commit (New UI)

Resolved an issue where the **Submit** button became disabled without an explanation when users selected multiple Salesforce orgs with the **Run Specified Tests** option during EZ-Commit validation.

Enhanced the validation logic to clearly identify Salesforce orgs with missing test class selections and provide appropriate feedback, allowing users to complete the required information before submitting.

This improvement provides a **clearer and more intuitive EZ-Commit validation experience** when working with multiple Salesforce orgs.

#### Fixed Search & Substitute Rules Not Applied to Encoded URLs During Deployment

Resolved an issue where **Search & Substitute rules failed to replace URL values containing XML-encoded special characters**, such as `&amp;`, during deployments.

Enhanced XML entity handling and escaping to ensure Search & Substitute rules correctly process encoded values retrieved from Git repositories.

This fix improves the reliability of **Search & Substitute operations across Deployments and EZ-Commit**, while preserving existing functionality.

#### Fixed Missing Package Directory Option in Static Code Analysis (New UI)

Resolved an issue where the **Package Directory** field was missing when creating a Static Code Analysis label using a Salesforce Org with **Run with DX Format** enabled.

ARM now displays the **Package Directory** field, defaulting to `force-app`, while allowing users to specify a custom package directory for Salesforce DX metadata analysis.

This fix also introduces **required-field validation**, ensuring the correct package directory is configured and used during Static Code Analysis.

**Note:** This fix applies only to the New UI. Existing labels and Classic UI functionality remain unchanged.

#### Fixed Prevalidation Request Errors in AutoRABIT VS Code Extension

Resolved an issue where users encountered a **JavaScript error after successfully submitting a Prevalidation Request** through the AutoRABIT VS Code extension.

The issue also prevented submitted requests from appearing in the **Prevalidations** section, making it difficult for users to track their status.

This fix improves compatibility with newer VS Code environments, ensuring that **Prevalidation Requests are submitted without errors and displayed correctly** in the extension for tracking.

#### Fixed Missing Metadata Components in Version Control Deployments

Resolved an issue where **metadata components stored in subfolders were not included in deployment packages**, particularly when multiple metadata types contained subfolders with the same name.

Enhanced deployment package preparation to correctly identify and include metadata components from nested folders, ensuring accurate deployments without modifying the source repository.

This fix improves reliability across **Release Label, Commit Label, Single Revision, Revision Range, and Full Deploy from Version Control**, as well as **CI Jobs, Merge Prevalidation, and EZ-Commit workflows**.

Additionally, improved **File Diff accuracy** for metadata stored in subfolders.

#### Fixed Incorrect CustomLabels Display and Rollback History in DX CI Jobs

Resolved an issue where **DX Version Control CI Jobs incorrectly displayed an additional CustomLabels metadata type** in the Build Changes screen, even when only specific custom labels were modified.

This issue also caused the **Rollback History report to incorrectly list unrelated custom labels as rolled back**.

ARM now correctly identifies and displays only the relevant custom labels during build preparation and ensures that **rollback operations restore only the affected labels**, improving deployment accuracy and rollback reporting.

**Note:** This fix applies to Salesforce DX Version Control CI Jobs.

#### Improved SonarQube Plugin Connection Error Messages

Resolved an issue where the **SonarQube plugin displayed an empty warning message** when the **Test Connection** operation failed due to expired authentication tokens or incorrect credentials.

ARM now displays a **clear and meaningful error message** when the connection test fails, helping users identify and troubleshoot connection issues more effectively.

This fix improves the user experience when configuring or updating the **SonarQube plugin under My Account → Plugins**.

***

## DataLoader and DataLoader Pro 26.4.6

**Release Date:** 8 November 2026

#### Bulk Skip Records Management in Data Loader Pro

Added a searchable side pane for managing **Skip Records** settings across ancestor objects in Data Loader Pro. **Select All** applies to the complete list or the currently filtered results, including objects outside the visible grid page. **SAVE** persists all pending changes, while **Close (X)** discards unsaved changes.

***

## ARM 26.4.5

**Release date:** 1 November 2026

#### Deployed Components Audit Report - FR - New UI

Introduced a new **Deployment Component Audit Report** under **Reports**, providing centralized visibility into metadata components successfully deployed to Salesforce orgs.

Users can track **what was deployed, when, by whom, and from which source**, including repository, branch, revision, and associated ALM story details.

The report supports **advanced filtering, deployment-wise grouping, and CSV export**, helping customers improve deployment traceability, auditing, and compliance reporting.

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm-1/arm-features/reports/deployment-component-audit-report" %}

#### Scheduled Deployments with Approval Workflow - FR - New UI

Introduced the ability to **schedule deployments for a specific date, time, and time zone**, allowing users to automate deployments during planned maintenance windows without manual intervention.

Users can schedule deployments from the **Review & Deploy** step and **edit or cancel scheduled deployments** through Deployment History before execution.

For deployments requiring approval, ARM follows the existing **L1/L2 approval workflow** and executes the deployment at the scheduled time only after all required approvals are completed.

**Note:** This feature is available only when the **SCHEDULED\_DEPLOYMENTS** feature flag is enabled. Once enabled, the **Schedule** option becomes available during deployment.

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm-1/arm-features/deployment/schedule-a-deployment" %}

#### Enhanced Commit History with Revision Types, Status Indicators, and Expandable Details (New UI)

Enhanced the **Commit History** page in the New UI to provide better visibility into commit types, execution statuses, and associated details.

ARM now displays **revision-type badges (PV, EZ, VM)**, clear **commit status indicators**, and **expandable rows** that allow users to view additional commit information without navigating to another page.

This enhancement improves **commit tracking, troubleshooting, and usability** while retaining the existing filters, navigation, and Commit History functionality.

**API Support for Automated Branch Creation, Metadata Commit, and Pull Request Generation**

Introduced a new ARM API to streamline Salesforce metadata management by automating branch creation, metadata retrieval, commit operations, and Pull Request creation through a single request.

Users can provide a package manifest, target Salesforce org, repository, and base branch to automatically retrieve and commit the specified metadata to a new branch and create a Pull Request.

Note: This API is supported only for Non-DX repositories. DX repositories are currently not supported.

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm-1/introduction-to-arm-developer-apis/api-references" %}

#### Fixed Search & Substitute Rules Not Replacing Metadata Values Containing Special Characters (Classic UI)

Resolved an issue where **Search & Substitute rules created in the Classic UI** failed to replace metadata values containing special characters during EZ-Commit, Deployments, and CI Jobs.

The Classic UI now preserves special characters in **Search Criteria** and **Substitute** fields, ensuring accurate value replacement and consistent behavior across the Classic and New UI.

**Note:** Existing rules affected by this issue must be edited to re-enter the original values containing special characters.

#### Optimized Version Control Performance and Resource Utilization

Improved **ARM performance and resource efficiency** by optimizing repository history retrieval and eliminating unnecessary full repository downloads during commit history and reporting operations.

These improvements help **reduce CPU usage, disk I/O, and system overhead**, particularly for large repositories, contributing to better application stability and performance.

**Note:** This optimization applies to repositories using **Optimized Workspaces** and does not change existing Version Control functionality or reporting results.

***

## ARM 26.4.4

**Release date:** 25 October 2026

#### External Approval Workflow Integration with ServiceNow

Introduced an External Approval Workflow using ServiceNow, enabling customers to manage deployment approvals through ServiceNow Change Requests for CI Jobs and Deployments.

ARM supports automatic or manual Change Request creation based on configured approval rules. For Normal Changes, deployment remains on hold until approval is received from ServiceNow, while Standard Changes can proceed without waiting for additional approval.

Once approved, ARM resumes the deployment without rebuilding the package and updates the ServiceNow Change Request with the deployment outcome.

This enhancement improves deployment governance, approval tracking, and auditability through integration with ServiceNow.

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm-1/getting-started-1/registration/alm-management/service-now" %}

#### Salesforce API 68.0 – Additional Metadata Type Support (Phase 3)

Expanded ARM compatibility with Salesforce API 68.0 by adding support for 16 additional metadata types, including 11 non-settings types and 5 settings types.

This enhancement enables users to retrieve, commit, compare, deploy, merge, and filter the supported metadata types across applicable ARM workflows.

Supported Non-Settings Metadata Types (11)

* DebugLevel
* HealthInsDataSyncDefn
* LightningOutApp
* PlanningDimensionDef
* RecLifecyclCompanCpblDef
* RecLifecyclCompanDef
* ScndTelephPrvdOtbdDtl
* SecondaryTelephonyProvider
* SecurityCustomBaseline
* TelephonyProvider
* TrustedTelephonyProvider

Supported Settings Metadata Types (5)

* CustomPreferencePageSettings
* DigitalWalletSettings
* GenerativeCampaignsSettings
* ServiceHeliosSettings
* ServiceItamSettings

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm-1/getting-started/understanding-arm/arm-supported-metadata-types#metadata-types-supported-in-arm" %}

#### Controlled Credential Management for Standard Admins

Introduced a new Manage Credentials permission, allowing Super Admins to grant selected Standard Admins controlled access to credentials owned by other users.

Authorized Standard Admins can update, rotate, or delete Global credentials and delete Private credentials without accessing existing passwords or tokens. OAuth credentials remain restricted to their original owners.

ARM also provides dependency warnings before credential deletion and captures credential management activities in audit history, improving security, administrative flexibility, and accountability.

Note: This permission is disabled by default and can only be managed by the Super Admin. It is not available to Custom Admins or regular users.

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm-1/getting-started-1/arm-administration/user-management/managing-credentials-with-admin-permissions#prerequisites" %}

#### API Support for Release Label Creation and Updates

Introduced new REST API capabilities to create and update Release Labels with multiple revisions, eliminating the need to manually select individual revisions through the ARM UI.

Users can create Salesforce and Vlocity Release Labels by specifying the repository, branch, Release Label details, package directory, and revision IDs.

The Update API supports bulk revision management through ADD, REMOVE, and REPLACE operations, allowing users to efficiently maintain Release Labels containing large numbers of revisions.

These APIs follow existing ARM authentication, authorization, and validation rules, enabling streamlined Release Label management through automated CI/CD workflows.

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm-1/introduction-to-arm-developer-apis/api-references" %}

#### Fixed Mandatory Package Directory Field During Release Label Creation (New UI)

Resolved an issue in the New UI where the Package Directory field was incorrectly marked as mandatory when creating a Release Label, preventing users from saving without selecting a directory.

The Package Directory field is now optional, consistent with the Old UI, allowing users to create Release Labels without specifying a package directory.

#### Fixed Pull Request Creation After Successful SCA Refresh in EZ-Merge

Resolved an issue where EZ-Merge failed to create a Pull Request after a previously failed Static Code Analysis (SCA)check passed upon refresh.

ARM now automatically initiates Pull Request creation when the refreshed SCA quality gate passes and the Create a Pull Request on Merged Changes option is enabled.

Additionally, improved error handling ensures that Pull Request creation failures are correctly reflected in the EZ-Merge status and execution logs, preventing merges from remaining stuck in progress.

#### Fixed Search Functionality in My Version Control Mappings (Classic UI)

Resolved an issue in the Old UI where searching for an existing repository under Profile > My Version Control Mappings incorrectly displayed "No version control mappings found."

ARM now supports case-insensitive searches by repository name, branch name, repository URL, and credential name, ensuring matching Version Control mappings are displayed correctly with proper pagination.

#### Fixed Missing Package Directory Filter in Release Labels (New UI)

Resolved an issue in the New UI where the Package Directory filter was missing under Version Control > Manage Labels > Release Labels for DX repositories.

ARM now displays the Package Directory filter when a branch is selected for a DX repository, allowing users to filter Release Labels by package directory, consistent with the Old UI.

#### Fixed Custom Label Deployment Inconsistencies in Pull Request-Based CI Jobs

Resolved an issue where Custom Labels and other metadata components displayed inconsistently between File Changes and Metadata Changes in Pull Request-based CI Jobs, resulting in incorrect component selection during deployment validation.

ARM now correctly identifies metadata changes based on Pull Request differences, ensuring consistent component selection and accurate deployment packages, including destructive changes, for Git-based CI Jobs.

#### Fixed Quick Deploy Execution Through ARM APIs

Resolved an issue where Quick Deploy operations triggered through ARM APIs and webhooks failed due to incorrect processing of CI Job names and build numbers.

ARM now correctly processes Quick Deploy requests using the specified CI Job and build number, enabling successful execution through API-based workflows.

Additionally, improved API error handling ensures that failed Quick Deploy requests return appropriate failure responses instead of incorrectly indicating success.

#### Fixed Pagination Options for Metadata Selection in EZ-Commit (Classic UI)

Resolved an issue in the Old UI where pagination and page-size options were missing when manually selecting metadata components, such as CustomFields and Profiles, in EZ-Commit.

ARM now displays the pagination and page-size controls, allowing users to view and select more metadata components per page, improving bulk metadata selection.

#### Fixed Duplicate CI Job Builds When Reopening GitLab Pull Requests

Resolved an issue where reopening an existing GitLab Merge Request (Pull Request) triggered multiple duplicate CI Job validation builds instead of a single execution.

ARM now correctly processes GitLab webhook events, ensuring that reopening a Merge Request triggers only one CI Job build, while relevant changes continue to trigger validations as expected.

This fix prevents unnecessary duplicate executions and improves the reliability of Pull Request-based CI Jobs.

#### Fixed Missing Audit Log CSV Download in Deployment History (New UI)

Resolved an issue in the New UI where the Audit Log CSV download icon was missing under Deployment History > Audit Log, preventing users from downloading audit logs.

ARM now displays the download icon and allows users to export audit logs in CSV format, following the same file naming convention and including the relevant audit data as the classic UI.

***

## DataLoader and DataLoader Pro 26.4.4

**Release date:** **25 October 2026**

#### Accurate Currency, Decimal, and Percentage Values

Resolved an issue where large currency values could be extracted in exponential notation instead of their original format. Currency, decimal, and percentage values are now processed accurately across DataLoader and DataLoader Pro.

#### Improved DataLoader Reliability and Data Protection

Resolved multiple issues affecting DataLoader extraction, migration, masking, and configuration synchronization. The improvements ensure configured fields are masked correctly, mappings are applied consistently, Salesforce automation is restored after failures, and bulk API extractions use appropriate polling, timeouts, progress logging, and PK chunking. Lookup and processing failures now provide clearer diagnostic information instead of being silently ignored.

***

## ARM 26.4.3

**Release date:** 18 October 2026

#### Fixed Workspace Synchronization Errors in EZ-Commit and EZ-Merge

Resolved an issue where **EZ-Commit and EZ-Merge** operations could fail with the error **“Remote and Local Workspaces are not in sync”** during file comparison and checkout operations.

Improved Git response handling to ensure proper workspace synchronization, preventing unexpected failures in **EZ-Commit, EZ-Merge, and branch registration**.

#### Multiple AccelQ Test Jobs Support in CI Jobs (New UI)

Enhanced the AccelQ integration in the **New UI** to support configuring up to **5 AccelQ test jobs within a single CI Job**. Users can select multiple test suites from the same AccelQ project or configure test jobs from up to 5 different AccelQ projects.

After a single deployment, ARM triggers the configured test jobs **one by one**. Depending on the agent configuration and availability in AccelQ, these jobs may execute **in parallel or sequentially**. Each test job supports its own run parameters.

The CI Job Build History displays consolidated results, including overall test status, test case counts, and individual test job outcomes.

This enhancement eliminates the need to create separate CI Jobs for each AccelQ test suite while maintaining backward compatibility with existing single-test job configurations.

#### Multiple Rollbacks and Revision-Based Metadata Selection (New UI)

Enhanced the Rollback functionality in the **New UI** to support multiple rollbacks from the same CI Job or Deployment execution.

Introduced two tabs: **All Metadata** and **Revision Based Changes**, allowing users to select metadata from the complete deployment package or by individual revisions. Both tabs follow the same existing metadata rollback process.

ARM prevents duplicate selections, tracks each rollback independently, and allows failed components to be retried.

**Note:** Available only for supported Version Control-based CI Jobs and Deployments in the New UI.

#### API Support for CI Job Deployment and Static Code Analysis Reports

Introduced new REST API endpoints to retrieve **CI Job deployment validation results and Static Code Analysis (SCA) reports** using an ARM API token.

Users can retrieve detailed validation failures, including failed components, error messages, and line numbers, along with SCA results from **CodeScan, Apex PMD, and Checkmarx**.

This enhancement enables automated CI/CD workflows to identify deployment failures and review code quality results without accessing the ARM UI.

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm-1/introduction-to-arm-developer-apis/api-references" %}

#### Fixed Dev Hub Registration Inconsistency During Salesforce Org Deletion

Resolved an issue where deleting a Salesforce Org from **SF Org Management** could leave its associated Dev Hub registration in **Hub Management**, resulting in CI Job failures during SFDX package version creation.

ARM now ensures that deleting a Salesforce Org also removes its associated Dev Hub registration, preventing orphaned Dev Hub configurations and maintaining consistency between **SF Org Management** and **Hub Management**.

#### Improved EZ-Merge Handling for No-Modification Scenarios

Resolved an issue where EZ-Merge could be automatically rejected during pre-validation when all merge conflicts were resolved by retaining the destination branch's changes, leaving no modifications to deploy.

ARM now correctly identifies these scenarios, marks the merge as **“Merged - No Modifications,”** and skips unnecessary pre-validation, review, commit, and push operations.

Additionally, when a target Salesforce Org has no metadata changes to validate, ARM handles the empty deployment package without failing the merge and displays an appropriate message. This fix also improves merge status visibility in both the **Classic UI and New UI**.

#### Fixed User Permission Exclusion During Permission Set Deployment

Resolved an issue where the **UseAnyApiAuth** user permission was incorrectly excluded from the deployment package when **Ignore Missing Visibility Settings** was enabled.

ARM now retains this permission during package preparation, ensuring it is correctly deployed to the target Salesforce org through **CI Jobs and Deployments**.

#### Fixed Incremental Build Revision Tracking in CI Jobs

Resolved an issue where editing and saving a CI Job without configuration changes could reset the **Incremental Build** revision tracking, causing previously processed changes to be picked up again.

ARM now preserves the last processed revision when no relevant configuration changes are made, ensuring subsequent builds process only new changes. This fix applies to CI Jobs **with or without a configured baseline** in both the Old UI and New UI.

#### Improved EZ-Merge Performance and Workspace Processing

Enhanced EZ-Merge performance by optimizing workspace operations and reducing unnecessary file processing, particularly for large repositories.

The improvements include limiting concurrent EZ-Merge executions, introducing repository-level workspace locking to prevent operations from blocking other repositories, and processing only the required files instead of the entire repository.

These changes help reduce merge execution times, improve system stability, and minimize performance impacts on other users sharing the same instance.

#### Apache Tomcat Upgrade to Version 11.0.26

Upgraded **Apache Tomcat to version 11.0.26** as part of ARM **26.4.3 and later releases** for **SaaS, Dedicated, and On-Premises environments**.

This upgrade incorporates the latest Tomcat security updates, stability improvements, and performance enhancements.

***

## ARM 26.4.2

**Release date:** 11 October 2026

#### EZ-Commit Auto Draft Deleted Components Fix

Fixed an issue where components already deleted and committed through **Select Manually** continued to appear under the **Deleted** tab in EZ-Commit Auto Draft. In some cases, attempting to commit these components again resulted in a **“No Modifications”** message.

The Auto Draft processing logic has been corrected to remove empty files after deletions are committed, ensuring previously committed deletions no longer appear as pending changes.

#### Target Branch HEAD Revision Validation for EZ-Merge Approvals(Only New UI)

Added a new **Validate Target Branch Head Revision before Approval** setting under **Settings → My Account → Merge Settings** to help prevent approvals when the target branch has changed after a Merge or Quick Merge was created.

When enabled, ARM compares the current target branch HEAD revision with the revision captured when the merge was created. If new commits are detected while the merge is in **Approval Pending**, ARM displays a warning to the approver before proceeding:

> **The target branch head revision has changed since this merge was created.**

The validation applies to **Merge and Quick Merge** workflows, including **multi-level approvals** and scenarios where **Auto Commit on Approval** is enabled. When the setting is disabled, the existing approval behavior remains unchanged.

#### EZ-Merge Re-Push for Failed Git Pushes

Fixed an issue where the **Re-Push** option was not available after an EZ-Merge push failed due to repository restrictions such as branch protection or target branch changes.

The **DISABLE\_MERGE\_REPUSH** feature flag now correctly controls this behavior. When the flag is **disabled (false)**, ARM retains the merge in a state that allows users to retry the push after resolving the repository issue. When the flag is **enabled (true)**, the merge is marked as failed and the Re-Push option is not available.

The fix applies to both the **New UI and Old UI** and ensures Post Merge Updates are performed only after the changes are successfully pushed to the remote repository.

#### Environment Provisioning Template Log Display Fix (New UI)

Fixed an issue in the New UI where logs were not displayed for certain **Unsupported Metadata (TAF)** Environment Provisioning template steps, even though the logs were generated successfully.

The log retrieval logic has been updated to use the template step’s actual file path instead of deriving the log filename from the step label. This ensures logs are correctly retrieved and displayed for affected TAF templates, including **Edit Queue**, **AnalyticSettings**, **Create Organization-Wide Email Footers**, and **Social Accounts Contacts And Lead Settings**.

This issue was limited to the **New UI** and did not affect template execution, Info, Re-run, or the Old UI.

#### Azure DevOps Pull Request CI Trigger Fix

Fixed an issue where **CI Jobs configured for Azure DevOps Pull Request triggers** were not starting automatically, while commit-based triggers continued to work as expected.

The Azure webhook URL matching logic has been updated to support both **DefaultCollection** URL formats used by Azure DevOps, ensuring Pull Request webhook events are correctly recognized and processed. This improves CI Job triggering for Azure DevOps repositories without affecting existing commit-based webhook behavior.

#### Vlocity Commit and Release Label Selection Fix (New UI)

Fixed an issue in the New UI where **Commit Labels** and **Release Labels** were not available for selection during **Vlocity EZ-Commit** under the Post Commit options.

The EZ-Commit request logic has been corrected to send the selected component type, ensuring ARM retrieves the appropriate labels for both **Vlocity** and **Metadata** commits. Additional fixes were made to preserve the Vlocity label type when creating or editing Release Labels and to refresh the available label list when switching component types.

This update ensures users can correctly select applicable **Commit Labels** and **Release Labels** during Vlocity EZ-Commit workflows without affecting existing Metadata label behavior.

#### Environment Provisioning Navigation Error Fix (New UI)

Fixed an issue in the New UI where navigating between **Environment Provisioning** template options displayed an unexpected **“No static resource api/deployment/posttemplateexists”** error.

The template name validation logic has been corrected to prevent unnecessary API requests when the template name is empty or when switching between template types. Users can now navigate between **Migration** and **Unsupported Metadata** template workflows without encountering the unexpected error.

***

## ARM 26.4.1

**Release date: 7 October 2026**

#### CI Job Build History Reporting Fix

Fixed an issue where **CI Job Reports** displayed only the most recent build instead of including all builds executed during the selected reporting period. The reporting logic has been updated to correctly aggregate CI Job build data week by week, ensuring **Reports → Analytics → Weekly Reports → CI Job Reports** accurately reflects the complete build history for the selected CI Job.

#### Profile and Permission Set Refactoring UI Update

Updated the **Deployment** UI to clearly display the applicable refactoring options based on the selected Salesforce API version. For API versions **below 40**, both **Profile** and **Permission Set Refactoring** options are available. For API version **40 and later**, only the **Profile Refactoring** option is displayed, as Permission Set refactoring is not supported for these API versions.

This update prevents confusion and ensures the available refactoring options accurately reflect the supported Salesforce API behavior.

#### Salesforce API 68.0 Metadata Support – Phase 2

Expanded ARM support for **Salesforce API version 68.0** with additional metadata types. These metadata types are now supported across applicable ARM workflows, including **metadata retrieval, EZ-Commit, file differences, deployments, EZ-Merge, and metadata filtering**.

The following metadata types are included in Phase 2:

* HelpSettings
* IndustriesMaczPricingSettings
* IndustriesMfgAdvnOrderSettings
* IndustriesRepossessionSettings
* InvMgmtForUnusableQtySettings
* MCETransformationsSettings
* TransactableMarketplacePrivateOfferSettings
* UiWidgetSettings
* CnfgItmTypAttrSrcRcnRule
* CnfgItmTypSrcRcnRule
* CnfgMgmtDataBndl
* CnfgMgmtItemFieldMap
* CnfgMgmtItemValueMap
* CnfgMgmtRcnRuleSugg
* CnfgMgmtSvcMapLyot
* ContentWorkspacePermission
* CnfgItemTypeIdentFieldMap
* CnfgItemTypeIdentRule

***

## ARM 26.3.13

**Release date:** 27 September 2026

#### Salesforce Standard Authentication Retirement Notifications

Added notifications to help customers prepare for Salesforce’s retirement of username- and password-based **Standard authentication**.

Warnings are displayed for Salesforce orgs using Standard authentication in the following areas:

* Salesforce Org registration and configuration
* Environment Provisioning template execution
* CI Job, Deployment, and Environment Provisioning email notifications

The warning is not displayed for orgs using OAuth or OAuth via ECA. Customers can migrate existing Standard-authenticated orgs to **OAuth via ECA**, including orgs whose Standard connection has already stopped working, without affecting their existing mappings, CI Jobs, schedules, or permissions.

#### Salesforce API Version 68.0 Support – Phase 1

Added ARM compatibility with Salesforce API version 68.0 across metadata retrieval, deployment, validation-only deployments, Org Compare, and EZ-Commit workflows. ARM continues to support Salesforce organizations running earlier API versions.

As part of Phase 1, added support for the following Agentforce metadata types:

* AiAgentDefinition
* AiAgentDefinitionVersion
* AiSurface
* AiResponseFormat
* AiTestingDefinition
* AgentPlatformSettings
* AgentforceForDevelopersSettings
* AgentforcePlatformTracingSettings
* BotEmailDefinition

These metadata types are supported across retrieval, commit, change detection, deployment, merge, and filtering workflows. Support for the remaining metadata types introduced with API version 68.0 is planned for the next release.

#### Cascading Selection for Custom Setting Data – Environment Provisioning

Enhanced Custom Setting selection while creating Environment Provisioning migration templates.

Selecting a Custom Setting now automatically selects all eligible fields. After retrieving records, selecting all records automatically selects every eligible field within those records. Selecting an individual record also selects its eligible fields.

Users can still refine the migration by deselecting individual records or fields. Existing behavior for mandatory, system, and non-editable fields remains unchanged. This enhancement applies to List and Hierarchy Custom Settings where applicable.

#### Target Branch Credentials for Pull Request Creation in EZ-Merge

Fixed an issue where the **Create Pull Request on Merged Changes** option used the credentials of the user who registered the repository instead of the credentials configured for the target branch.

With this fix, ARM uses the target branch credentials when creating the pull request. The help link for this option has also been updated to direct users to the relevant Knowledge Base article.

#### Merge Conflict Handling Improvements

Fixed an issue where attempting to download large conflicted Profile files could fail and invalidate the user session.

With this fix, the **Download Files** option is not displayed in Merge Request history when conflicts are present, preventing failed downloads and unexpected logout. An additional issue with the **Revert** action after selecting the source or destination version during conflict resolution has also been resolved.

#### SCA Run Options Fix in CI Jobs – New UI

Fixed an issue where the selected **Run on** option under **Run SCA Analysis** was not retained when reopening a CI Job in Edit mode.

Also fixed an issue where the applicable SCA run options and **Mark Build As Unstable If It Doesn’t Meet Below Criteria** setting were not displayed when SonarQube was selected.

With this fix, saved SCA options are displayed correctly, and the applicable SonarQube configuration options are available in the New UI.

***

## DataLoader and DataLoader Pro 26.3.13

**Release date:** 27 September 2026

#### Accurate Save Messaging for DataLoader Pro Jobs

When **Skip mappings** was selected while saving a DataLoader Pro job, the application could display an incorrect message. Save-message handling was corrected to accurately reflect the selected mapping behavior. The correction applies to new and existing jobs with single or multiple objects in both the existing and new interfaces.

#### Preserved Query Changes in Cloned DataLoader Extract Jobs

Changes made to a SOQL query while cloning a DataLoader Basic Extract Job were not retained, causing the cloned job to use the original query. Query-modification handling was corrected so the edited query is saved with the cloned job. The cloned job now executes using the updated query criteria in both the existing and new interfaces.

***

## ARM 26.3.12.1

**Release date:** 23 September 2026

#### GitLab OAuth Support for Repository Registration

Added **OAuth authentication support for GitLab repositories**, providing a secure alternative to Personal Access Token (PAT) and SSH authentication.

Users can now authorize ARM through GitLab OAuth and register GitLab repositories using the generated **Client ID and Client Secret**. ARM also supports re-authorization when OAuth access needs to be renewed or updated.

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm-1/arm-features/version-control/introduction-to-version-control/configure-gitlab-oauth-for-repository-registration-in-arm" %}

## ARM 26.3.12

**Release date:** 20 September 2026

#### Org Sync Performance and Stability Improvements

Improved **Org Sync performance and application stability** by allowing a maximum of **two Org Sync jobs to run at the same time**.

Any additional manual or scheduled Org Sync requests are automatically queued and will start once an active job is completed. The queued status is displayed in the **ARM UI** for better visibility.

#### Salesforce API 67 Settings Metadata Support

Added ARM support for the following **Settings metadata types introduced in Salesforce API version 67**:

* EmailAuthorizationSettings
* EnterpriseApiSettings
* EvidenceMgmtSettings
* IndustriesInsuranceSettings
* LaborCostOptimCrewMgmtSettings
* QualityManagementSettings
* ServiceIssueManagementSettings
* ServiceItsmChangeManagementSettings
* ThunderbirdVoiceSettings

These metadata types are now supported across applicable ARM workflows, including **retrieval, EZ-Commit change detection, constructive and destructive changes, and deployment**.

#### Installation Key Handling Fix in CI Jobs

Fixed an issue where the Installation Key could be incorrectly processed while saving or updating package installation CI Jobs, resulting in an **Invalid InstallationKey for SubscriberPackageVersion** error.

With this fix, the Installation Key is processed correctly when users enter or update the value, preventing the masked value from interfering with the newly entered key. This fix applies to **CI Job types 9 and 10** in both the **Old and New UIs**.

#### Installed Package Validation Fix in EZ-Commit and EZ-Merge

Fixed an issue where configurations containing only **InstalledPackage** metadata could fail during validation with a **Missing Active RSS Component** error, even though the same configuration could be deployed successfully.

With this fix, InstalledPackage metadata is handled correctly during validation deployments. The fix applies to **EZ-Commit and EZ-Merge** workflows for both **DX and non-DX repositories**.

#### CI Job Queue Processing Fix

Fixed an issue where validation and deployment CI Jobs could remain in the **Pending** state with a message indicating that another deployment to the same destination was in progress, even when no active job was running.

With this fix, ARM correctly identifies and clears inactive queue entries, allowing eligible CI Jobs to proceed automatically without manual intervention.

The fix applies to both **manually triggered and webhook-triggered CI Jobs**.

#### Dotfile Details Logout Fix in Commit History

Fixed an issue where expanding `.gitignore` or other dotfiles under **Commit History → File Changes** could unexpectedly redirect users to the login page.

With this fix, dotfile details are loaded correctly, allowing users to view the file changes without being unexpectedly logged out.

#### Duplicate Repository Name Validation

Fixed an issue where different users could register repositories using the same repository name with different repository URLs.

With this fix, ARM validates repository names across registered repositories. If the repository name is already in use, registration is prevented and an appropriate validation message is displayed.

#### Org Sync Schedule Email Field Fix – New UI

Fixed an issue where the **Email Notification** field was missing when configuring an Org Sync schedule in the **New UI**.

With this fix, the Email Notification field is restored and displayed as **mandatory**, consistent with the Old UI.

***

## DataLoader and DataLoader Pro 26.3.12

**Release date:** 20 September 2026

#### Reliable Loading for Test Environment Jobs

Resolved an issue where editing a Test Environment job repeatedly requested Salesforce organization and object data, leaving the page stuck in a loading state. Job initialization now runs only once and prevents duplicate requests. Users can open and edit Test Environment jobs normally. Automatic Timeout Status for Stalled Jobs

Jobs that remain in progress for more than 24 hours are now automatically marked as **Timeout** when the status scheduler runs. This prevents outdated job statuses from remaining active indefinitely. The update applies across DataLoader Jobs, and Feature Management operations.

#### Correct Job Statuses Following Instance Restarts

Jobs interrupted by an instance restart no longer remain indefinitely in an **In Progress** state. Interrupted jobs are now marked as **Aborted** or **Failed**, preventing stale records from blocking later processing. The correction covers DataLoader Jobs, and Feature Management activities.

#### Automatic Recovery of Stalled nCino and DataLoader Jobs

DataLoader jobs could remain in an **In Progress** state when processing was interrupted or the status was not updated for more than 24 hours. Status-handling logic was corrected to move these stalled jobs to the appropriate terminal status. This prevents inactive jobs from appearing to run indefinitely and ensures that subsequent DataLoader processing can continue normally.

***

## ARM 26.3.11

**Release date:** 13 September 2026

#### Apache Tomcat 11.0.24 Upgrade – Enhancement

ARM now runs on **Apache Tomcat 11.0.24** on Shared, Dedicated, and On-Premises instances. This replaces **11.0.22** and includes Tomcat security and stability updates. Application startup and existing ARM workflows are unchanged.

#### Salesforce Org Delete After Clone Fix

Fixed an issue where a cloned Salesforce org could not be deleted if the org name contained a leading or trailing space. ARM showed **Salesforce org does not exist** even though the org was visible in the UI.

With this fix, org names are trimmed when registering or cloning. Cloned orgs can be deleted in both the Classic UI and the New UI. Re-authentication no longer clears the cloned flag or the original registration date.

#### EZ-Merge Validating Salesforce XML Log Fix

Fixed an issue where **EZ-Merge** showed **No log data available** during the **Validating Salesforce XML** stage when **Skip Flow/Layout/Profile/Perm.Set Access-Setting Duplicity Check** was enabled.

With this fix, that stage writes execution details to the process log in both the Classic UI and the New UI, for DX and Non-DX repositories.

#### EZ-Commit Folder Metadata Duplicate Member Fix

Fixed an issue where removing a folder-based metadata type and adding it again listed the same members twice. This affected folder types such as **ReportFolder**, **DashboardFolder**, **DocumentFolder**, and **EmailFolder**.

With this fix, removing the folder clears its members. Adding the same folder again lists each member only once in both the Classic UI and the New UI, for DX and Non-DX repositories.

#### CI Job Abort Cleanup Fix

Fixed an issue where aborting a CI Job from the UI could leave an unhandled interruption error in the agent log during job cleanup.

With this fix, abort completes for Version Control to Org and Org to Org CI Jobs without that agent error.

#### Scratch Org Create Button Fix – New UI

Fixed an issue in the New UI where **Create Scratch Org** stayed disabled on the last step of the Scratch Org flow when only the main user was present.

With this fix, the button is enabled for a single main user and for orgs with multiple permitted users.

#### SCA Job Name Validation Fix

Fixed an issue where an SCA job name that included **\\** or **;** could be saved, then failed on Run or Delete. A semicolon in the name could also end the user session.

With this fix, new SCA job names reject those characters. Existing jobs can still be run, scheduled, deleted, and viewed in logs and history.

#### Branching Baseline Revision Details Fix – New UI

Fixed an issue in the New UI where **Branching Baseline** Revision Details could fail to render the revision value.

With this fix, Revision Details open from a completed baseline row and show author, date, message, file count, and revision without an error.

***

## ARM 26.3.10

**Release date:** 6 September 2026

#### API 67 Metadata Types – Enhancement

ARM now supports the following Salesforce API 67 metadata types across commit, constructive changes, and deployment:

* AdminSuccessSettings
* AgentforceAccountManagementSettings
* AgenticCtxtDecorDefinition
* DataMaskPolicy
* DataMaskSettings

These types can be retrieved, compared, committed, and deployed when the org is on API 67.0 or later. Settings types can be updated but cannot be deleted, which matches Salesforce Metadata Coverage. Existing metadata types are unchanged.

#### Run Tests Based on Changes Deployment Log – Enhancement

When **Run Tests Based on Changes** is used, the deployment log previously showed only the final consolidated list of Apex test classes. It was not clear which classes came from the deployed Apex, dependency mapping, or default org test classes.

With this enhancement, the deployment log lists:

* Test classes identified from the Apex classes in the package
* Default Apex test classes configured on the Salesforce org
* The final consolidated list passed to Salesforce

This applies to Version Control to Org and Org to Org deployments in both the Classic UI and the New UI.

#### Data Retention Audit Cleanup Fix

Fixed issues where the daily Data Retention job did not delete eligible **Workspace Audit** and **Mailer Audit** records. The job could report success while old audit rows were left in place.

With this fix, ARM normalizes legacy audit values and completes Workspace Audit and Mailer Audit cleanup according to the configured retention period.

#### Release Label and High-Volume Page Load Fix

Fixed an issue where Release Labels and other high-volume pages could stop responding with a DynamoDB throughput error. Opening a label with a large number of revisions could leave the page stuck.

With this fix, ARM retries and handles temporary DynamoDB capacity limits so Release Labels, CI Jobs, Deployments, EZ-Commit, EZ-Merge, Feature Migration, Data Loader, and Administration pages can load and complete.

#### EZ-Commit Prompt Metadata File Diff Fix

Fixed an issue where EZ-Commit file diff failed for **Prompt** metadata destructive changes with no matching SFDX folder type. After the diff, Prompt could also show **No Modifications** because the file extension was incorrect.

With this fix, Prompt metadata is recognized in DX and Non-DX repositories. File diff and constructive and destructive commits complete, and Prompt files use the **.prompt-meta.xml** extension.

#### EZ-Commit Picklist Record Type Scope Fix

Fixed an issue where committing picklist changes on one object could show extra file changes on Record Types for other objects. Deactivating or activating picklist values on the selected object updated unrelated objects that shared similar picklist labels.

With this fix, EZ-Commit applies picklist and Record Type updates only to the selected object in both DX and Non-DX repositories.

#### Unused API Token Endpoint Removal

Removed an unused API endpoint that returned API token values in the HTTP response body.

Token creation and use in the application and the VS Code plugin are unchanged.

***

## DataLoader and DataLoader Pro 26.3.10

**Release date:** 6 September 2026

#### Correct Empty Relationship Fields in Data Loader Exports

Resolved an issue where empty User Role or Manager fields could incorrectly display the user’s name in exported CSV files. Data Loader now leaves these relationship fields blank when no value is available. The correction applies to normal and aggregate queries in both the existing and new interfaces.

***

## ARM 26.3.9.1

**Release date:** 2 September 2026

#### Salesforce Winter ’27 (API 68.0) Deploy Result Parsing Fix

Fixed an issue that caused EZ-Merge, deployments, and CI Jobs to fail after Salesforce upgraded sandboxes to Winter ’27 (API 68.0). When an Apex test level was selected, ARM could not parse the updated Metadata API deploy result and failed with "Cannot invoke "com.sforce.soap.metadata.DeployDetails.getComponentFailures()" because "deployDetails" is null". Validations that ran without a test level completed successfully, and the same deployment could succeed directly in Salesforce. ARM Salesforce libraries are now updated to API 68.0 so deploy results and test coverage responses parse correctly across all Apex test levels.

**Impacted Areas:**

* EZ-Merge
* Deployments
* CI Jobs
* Pre-Validated Commit
* Pre-Validated Merge
* Salesforce Code Coverage Reports

***

## ARM 26.3.9

**Release date:** 30 August 2026

#### Support Custom Package XML Filenames in Deployment – Enhancement

Custom Deployment previously required the uploaded Salesforce package manifest to be named exactly **package.xml**. Customers maintaining multiple manifests, such as `qa.xml`, `uat.xml`, or `production.xml`, had to rename the file before each deployment.

Custom Deployment now accepts any `.xml` filename that contains a valid Salesforce Package manifest, consistent with EZ-Commit. ARM validates the XML contents rather than the filename, processes accepted files internally as **package.xml**, and rejects non-package metadata files such as Profile or CustomObject XML. Existing deployments that use **package.xml** continue to work without change.

#### Extend Deployment Approval Auto-Reject Timeout to 7 Days – Enhancement

Pending L1 and L2 deployment approvals were automatically rejected after **3 days (72 hours)**, which did not always give approvers enough time to complete review.

Pending L1 and L2 approvals now remain active for **7 days (168 hours)** before auto-rejection. A notification email is sent **24 hours before auto-rejection** to the primary and secondary approvers and the deployment creator. The notification includes the deployment identifier, pending approval level, auto-rejection date and time, and the action required to avoid rejection. Approvals or rejections completed before the warning window do not trigger the reminder. Existing approval statuses, including **Auto Rejected**, are unchanged.

#### Display Actual Static Code Analysis Pass/Fail Result – Enhancement

ARM previously displayed a green tick when Static Code Analysis execution completed, even when the CodeScan or SonarQube Quality Gate had failed. This made it appear as though analysis had passed.

ARM now keeps the existing completion indicator and displays the actual Quality Gate result next to **Static Code Analysis** as **Analysis: PASS** or **Analysis: FAIL**. PASS and FAIL use the corresponding success and failure treatments. The result is shown only after the final outcome is received from CodeScan or SonarQube and applies to **Commit**, **Merge**, and **Quick Merge** in both the Classic UI and the New UI. This display applies to **CodeScan** and **SonarQube** only.

#### ECA Concurrent Session Lockout Fix

Fixed an issue where an ECA-enabled Salesforce org could be locked out with an **INVALID\_SESSION\_ID** error when a CI Job using **Deploy from Salesforce Org** and an **EZ-Commit** ran at the same time against the same source org. After the conflict, **Re-Authorize** did not reliably restore the org.

With this fix, ARM coordinates refresh-token rotation for the same org so concurrent CI Job and EZ-Commit operations can complete without invalidating each other’s session. Re-authorization restores org connectivity when needed, and single-operation workflows are unchanged.

#### OAuth and OAuth-with-ECA Registration and Re-Authorization Fix

Fixed issues where Salesforce org registration and re-authorization failed in several OAuth flows. OAuth to **OAuth-with-ECA** re-authorization did not complete, new OAuth registrations and re-authorization below API version 64 failed, and OAuth to OAuth-with-ECA re-authorization failed when **PKCE** was disabled.

With this fix, PKCE is supported for the standard OAuth flow as well as OAuth via ECA. Registration, re-authorization, token refresh, and test connection succeed with PKCE enabled or disabled, including when converting an existing org from OAuth to **OAuth via ECA**.

#### EZ-Merge Git Push Status Fix

Fixed an issue where **EZ-Merge** could be marked **Successful** when the remote Git push was rejected, for example by branch protection rules. The locally created commit revision was still shown as successful, and users had to inspect logs to discover that the push had failed.

With this fix, ARM validates the remote Git push result before marking the merge complete. If the push is rejected, the merge is marked **Failed**, the local commit revision is not shown as a successful revision, and the Git rejection error is displayed to the user. Merges that push successfully continue to be marked **Successful**.

#### Revision Number Display Fix in Commits, Merges, and CI Jobs

Fixed an issue where the full Git commit hash was displayed after merge conflict resolution, in merge notifications, in the EZ-Commit label section, and in CI Jobs.

With this fix, revision numbers are displayed as a **short SHA** across **Commit**, **Merge**, and **CI Job** views in both the Classic UI and the New UI.

#### Profile Compare Deploy View Fix

Fixed an issue in **Profile Compare** where **Deploy** and **Update and Deploy** applied permission changes to the target org, but the comparison grid did not refresh to show the post-deployment state. The grid could display stale or inverted source and target values.

With this fix, comparison data is refreshed after Deploy and Update and Deploy so the grid reflects the actual org state. Permissions continue to be applied only to the target org.

#### Vlocity Release Label Merge Board Type Fix

Fixed an issue where the **Board Type** field was not auto-populated during **Release Label Merge** for Vlocity release labels. The field remained blank and required manual input, unlike non-Vlocity release label merges.

With this fix, Board Type is automatically populated from the selected Vlocity release label and repository configuration for both release label and commit label merge workflows.

#### CI Job DynamoDB Throughput Error Fix

Fixed an issue where CI Jobs could fail during build processing with a DynamoDB throttling error indicating that throughput exceeded the current table or index capacity.

With this fix, CI Job processing handles this condition correctly so scheduled, webhook, pull request, and parallel CI Job executions can complete without this failure.

#### Quick Deploy After Validate Only Fix

Fixed an issue where **Quick Deploy** was unavailable after a successful **Validate Only** deployment to a Production org when the test level was set to **Salesforce Defaults**. In the Classic UI, the label name was disabled. In the New UI, a valid Asynchronous ID was not available for selection.

With this fix, Quick Deploy is available after a successful Validate Only deployment to Production when using Salesforce Defaults. The label name is populated and ARM-generated Asynchronous IDs are available. Quick Deploy remains unavailable after Validate Only on non-production orgs when Salesforce Defaults are used, which is expected.

#### Branching Baseline Commit Log Fix

Fixed an issue where initiating a **Branch Baseline** could fail with a UI exception while loading commit logs, including the message **Error parsing SCM commit log file**. Concurrent access to the commit log file could corrupt the file and block the baseline.

With this fix, ARM locks the commit log file during read and write operations and releases the lock when the operation completes. Branch Baseline can retrieve commit logs and proceed even when push protection is enabled or configuration files such as `.gitignore` and `package.xml` are missing from the branch.

***

## DataLoader and DataLoader Pro 26.3.9

**Release date:** 30 August 2026

#### Data Loader Pro Job Configuration Settings Not Retained

Resolved an issue where selected Data Loader Pro job settings were not retained during execution.

Options such as disabling workflows and validation rules and processing null values are now saved and applied correctly.

***

## ARM 26.3.8

**Release date:** 23 August 2026

#### Create Pull Request for Merged Changes in ez-Merge – New Enhancement (New UI)

Introduced the **Create Pull Request On Merged Changes** option in ez-Merge. When enabled, ARM applies the merged changes to a temporary branch, validates them, and creates a pull request targeting the selected destination branch instead of committing the changes directly.

The option is available only when **Pre-validation Merge** is configured and supports all pull-request-enabled repositories. Pull request details and the URL are available in the new **Pull Request Creation** process log.

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm-1/arm-features/version-control/ez-merge/create-pull-request-on-merged-changes-in-ez-merge" %}

#### Duplicate Picklist Member Selection Fix in EZ-Commit – New UI

Fixed an issue where a Custom Object already added as a Picklist member remained available in the dropdown and could be selected again without any feedback.

With this fix, previously added Custom Objects are no longer displayed in the dropdown, preventing duplicate selection and improving the metadata selection experience.

#### Branching Baseline Gitignore Handling Fix

Fixed an issue where the Branching Baseline process replaced the repository’s existing `.gitignore` file with a default version. This caused ignored files, such as `manifest/package.xml`, to be included and could trigger repository push-protection violations.

With this fix, ARM retains and applies the existing `.gitignore` file during the Branching Baseline process. The default `.gitignore` file is used only when one is not already available in the repository.

#### EZ-Commit File Diff Failure Fix – Old UI

Fixed an issue where Picklist metadata was incorrectly treated as a Custom Field when reusing a previously validated EZ-Commit label. This caused false deleted components and resulted in a file-diff failure.

With this fix, Picklist values are correctly processed as Picklist metadata, preventing false destructive entries and file-diff failures.

#### SonarQube SCA Execution with S3 Fix

Fixed an issue where SonarQube SCA executions failed when using S3 and incorrectly displayed the **Updating CodeScan Project** message.

With this fix, the S3-specific analysis path is restricted to CodeScan, ensuring SonarQube SCA executions are processed correctly.

#### Ignore Missing Visibility Setting Display Fix

Fixed an issue where the **Ignore Missing Visibility** setting was not displayed in the commit history details.

With this fix, the setting and its configured value are now visible under **More** on the Commit History Details page.

#### Standard Field Changes Detection Fix in EZ-Commit – New UI

Fixed an issue where changes to standard field permissions were not detected or displayed during comparison in EZ-Commit.

With this fix, standard field permission changes are correctly retrieved and displayed in the New UI.

#### Skipped Components Exclusion Fix

Fixed an issue where components configured as skipped were still included during repository-to-org deployments, even when **Do Not Include Skip Members During Deployment** was enabled.

With this fix, skipped components are correctly excluded from CI Job and Manual Deployment workflows for both DX and non-DX repositories.

#### Password Reset Screen Responsiveness Fix

Fixed an issue where the password reset screen became unresponsive when a Pendo survey appeared during login, preventing users from entering a new password.

With this fix, users can complete the password reset process without interference from Pendo notifications.

#### Support Contact Information on Password Reset – Enhancement

Added the AutoRABIT Support email address to the password reset message. Users who do not receive the reset email or continue experiencing login issues can now contact [**support@autorabit.com**](mailto:support@autorabit.com) directly for assistance.

#### CheckmarxOne Analysis Report Category Display Fix – New UI

Fixed an issue where the **Critical** category was missing from CheckmarxOne SCA analysis reports and appeared as an unlabeled column.

With this fix, all severity categories—Critical, High, Medium, Low, and Information—are displayed correctly.

#### AI Bundle Metadata Processing Fix

Fixed issues where **AiAuthoringBundle** and **GenAiPlannerBundle** metadata could be incorrectly included or processed during commit, CI Job, and deployment workflows.

With this fix, bundle metadata is handled correctly based on user selection, exclusion lists, and skipped members for both DX and non-DX repositories, preventing unintended deployment failures.

***

## DataLoader and DataLoader Pro 26.3.8

**Release date:** 23 August 2026

#### Data Loader Pro Org Re-Registration Consistency

Corrected inconsistent behavior between manual and scheduled executions after a Salesforce source org was re-registered with different name casing. The system now correctly identifies the source and destination orgs regardless of case sensitivity in the registration name.

***

## ARM 26.3.7

**Release date:** 16 August 2026

#### Vlocity CI Job Deployment Report Fix - New UI

Fixed an issue in the New UI where **Deployment Reports** for Vlocity CI Jobs displayed a **"Reports not available"**&#x6D;essage even when the deployment completed successfully. The CI Job deployment flow has been updated to capture and store Vlocity deployment results correctly, allowing users to view component-level deployment details directly from the CI Job History.

#### Vlocity Deployment Validation Flow Fix

Fixed an issue where **Vlocity deployments and Quick Merge workflows** could fail or remain stuck due to unsupported validation and Static Code Analysis (SCA) options being processed for Vlocity components.

The deployment configuration flow has been updated to correctly handle Vlocity deployments by hiding SCA, deployment validation, and their related configuration fields when they are not applicable. This ensures Vlocity deployment and Quick Merge workflows can be configured and processed without unintended validation failures.

#### Auto Populate Apex Test Classes Progress Status Fix

Fixed an issue where the **Auto Populate** progress status for default Apex test classes was incorrectly carried over when switching between Salesforce orgs. The loading and progress state is now handled independently for each selected org, allowing users to initiate Auto Populate for different Salesforce orgs without requiring a page refresh or waiting for another org's process to complete.

#### EZ-Commit Version Control Credential Handling Fix

Fixed an issue where **EZ-Commit** used the repository credentials configured under Admin settings instead of the logged-in user's profile-mapped Version Control credentials when **Salesforce Org Author** was set to **All** and **Skip Mappings** was disabled.

EZ-Commit now consistently uses the credentials mapped to the user performing the commit, ensuring repository permissions and branch protection rules are correctly enforced for both **Direct** and **Pre-Validated** commits.

#### Rollback Button State Fix - New UI

Fixed an issue in the New UI where the **Rollback** button remained enabled even after a rollback completed successfully. The Deployment History screen now disables the Rollback button while rollback is in progress and hides it once the rollback has completed successfully.

#### Weekly Reports Data Consistency Fix

Fixed an issue where data generated from the **Weekly Reports** module did not match the corresponding build information displayed in **CI Job History**. The filtering logic in both the UI and back end has been corrected to ensure reports display accurate and consistent CI Job build data across both the **Classic** and **New UI**.

#### CI Job Apex PMD SCA Criteria Status Fix

Fixed an issue where **CI Jobs** configured with **Apex PMD SCA criteria** could be incorrectly marked as unstable during execution. The SCA criteria processing and logging have been corrected to ensure the build status accurately reflects the Apex PMD analysis results.

#### EZ-Commit ALM Mapping Fix - Classic UI

Fixed an issue in the Classic UI where **ALM Work Item** details were not correctly populated and configured during EZ-Commit when using a Scratch Org with **Skip Mappings** disabled. The EZ-Commit selection flow now ensures ALM work items are fully loaded before resolving their statuses, allowing the mapped work item, current status, and available status options to be populated and function correctly. This provides consistent ALM mapping behavior across the Classic and New UI.

***

## DataLoader and DataLoader Pro 26.3.7

**Release date:** 16 August 2026

#### Summary Side Panel Alignment Fix

The Summary side pop-up in Dataloader Pro and DL Config now displays content with proper left alignment. This reduces unused blank space, improves readability, and helps prevent long values from appearing clipped at the right edge.

***

## ARM 26.3.6

**Release date:** 9 August 2026

#### Azure DevOps SSO Enhancement New UI

Enhanced Azure DevOps Single Sign-On (SSO) to support authentication using **Microsoft Entra Tenant ID** and **Object ID**, providing greater flexibility in user identity mapping. Administrators can now configure these identifiers for users, enabling successful SSO authentication even when the Identity Provider (IDP) username differs from the ARM username. If the Tenant ID and Object ID are not configured or do not match, ARM automatically falls back to the existing username-based validation, ensuring backward compatibility with current SSO configurations.

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm-1/integration-and-plugins/sso/sso-with-microsoft-azure-ad" %}

#### Org-to-Org CI Job Incremental Build Fix

Fixed an issue in **Org-to-Org CI Jobs** where destructive change tracking did not behave correctly for unpackaged deployments. The destructive change processing has been improved to correctly maintain the destructive baseline, ensuring deleted components are tracked consistently across deployment cycles while preserving the expected behavior for incremental builds.

#### External Credential File Diff Fix

Fixed an issue where deleting **External Credential** metadata in DX repositories caused file diff generation to fail during EZ-Commit with a **"No enum constant"** error. ARM now correctly recognizes External Credential metadata during deletion workflows, enabling successful file diff generation for both direct and pre-validation commit operations.

#### Scratch Org Azure Boards Mapping Fix - New UI

Fixed an issue in the New UI where the **Team Name** field was not displayed during Scratch Org creation when configuring **Azure Boards** ALM mappings. The ALM mapping workflow has been updated to correctly display the required Team Name field, allowing users to complete Scratch Org creation without additional manual configuration.

#### Deployment Destructive Changes Pagination Fix

Fixed an issue where the **Destructive Changes** selection list did not display all available components during deployments, making it difficult to select destructive changes. The pagination logic has been improved to dynamically track the total number of filtered records, ensuring all matching components are displayed correctly during browsing and search.

#### Profile Rollback Permission Restoration Fix

Enhanced the rollback process for **Profile** metadata to correctly restore **Object** and **Field** permissions to their original state. ARM now preserves the pre-deployment permission state, including cases where no permissions previously existed, ensuring newly added permissions are properly removed during rollback for both **Deployments** and **CI Jobs**.

#### Search & Substitute XPath Handling Fix

Fixed an issue where **Search & Substitute** rules failed to replace values containing special characters, such as single quotes, in Custom Metadata fields. The XPath parsing logic has been corrected to properly handle these values, ensuring substitutions are applied successfully during deployment instead of being silently skipped.

#### Custom Field Translation Deletion Fix

Fixed an issue where deleting a **Custom Field** through EZ-Commit did not remove its associated **Field Translation** metadata from the repository. ARM now automatically deletes the related field translations when a destructive commit is performed for Custom Fields, ensuring translation metadata remains synchronized with the deleted field in both DX and non-DX repositories.

#### Ignore Missing Visibility Settings Fix

Fixed an issue in **CI Jobs** where enabling **Ignore Missing Visibility Settings, If Package Contains Profiles or Permission Sets** incorrectly removed valid Permission Set tab visibility entries during deployment. The backend logic has been updated to remove only references to metadata that are unavailable in the target org, preserving existing valid visibility settings and preventing unintended changes to Permission Sets.

#### EZ-Commit Object Selection Fix - New UI

Fixed an issue in the New UI where duplicate object names could appear in the **EZ-Commit** object selection picklist, preventing users from accessing the required fields. The object filtering logic has been updated to correctly handle object prefixes, ensuring object names are displayed uniquely and the appropriate fields are available for selection.

#### Deployment Timeout Status Fix

Fixed an issue where long-running **Quick Deploy** operations with a large number of components could be incorrectly marked as **Timed Out** in ARM, even though the deployment completed successfully in Salesforce. The deployment status handling has been improved to prevent active deployments from being incorrectly classified as timed out while background processing is still in progress, ensuring the deployment status accurately reflects the final outcome.

#### Automatic Cleanup of Deactivated Picklist Value References

Introduced an enhancement that automatically removes references to **deactivated picklist values** from affected **Record Types** during metadata processing. When a picklist value is deactivated, ARM identifies all Record Types belonging to the same object, removes only the invalid picklist value references, and automatically includes the updated Record Types in the generated deployment or commit package. This ensures metadata consistency across branches and deployments while preserving all other Record Type configurations and unrelated metadata.

{% embed url="https://knowledgebase.autorabit.com/fundamentals/faq/automatic-cleanup-of-deactivated-picklist-values" %}

***

## DataLoader and DataLoader Pro 26.3.6

**Release date:** 9 August 2026

#### External ID Mapping Persistence

Addressed a DataLoader issue reported through Support Case, where saved custom **External ID** field mappings reverted after a browser refresh. The mapping now persists as expected, helping users retain intended source-to-destination field relationships across sessions.

***

## ARM 26.3.5

**Release date:** 2 August 2026

#### Profile Rollback Restoration Improvement

Enhanced the rollback process for **Profile** metadata to ensure profile permissions are restored correctly after a rollback operation. ARM now creates a more complete Profile backup by including the required dependent metadata, enabling Salesforce to accurately restore Profile permissions during rollback for both **CI Jobs** and **Deployments**.

#### GitLab Cloud Pull Request Support

Added support for creating **GitLab Cloud Pull Requests** directly from ARM, allowing users to create Pull Requests without leaving the application. ARM validates the selected repository and branches before creating the Pull Request and displays the Pull Request number and URL upon successful creation, providing a streamlined and integrated GitLab Cloud workflow. Refer to the documentation on External Pull Requests [here](https://knowledgebase.autorabit.com/product-guides/arm-1/arm-features/version-control/external-pull-request).

#### Dependent CI Job Execution Fix

Fixed an issue where a **Child CI Job** triggered automatically after a successful **Parent CI Job** deployment could fail during the build phase without displaying an error. The post-deployment execution flow has been improved to handle deployment status correctly, ensuring dependent Child CI Jobs execute reliably when triggered from Parent CI Jobs.

#### Salesforce Org Registration API

Added a new API that enables Salesforce organizations to be registered in ARM using standard **Username**, **Password**, and **Security Token** authentication. The API supports secure, token-based access, allowing Salesforce Org registration to be automated and integrated with external provisioning and onboarding workflows without relying on the ARM user interface. Refer to the full list of API references [here](https://knowledgebase.autorabit.com/product-guides/arm-1/introduction-to-arm-developer-apis/api-references).

#### CI Job Clone API

Added a new API that enables users to clone an existing **CI Job** in ARM, allowing CI Job configurations to be duplicated programmatically without using the ARM user interface. This simplifies the automation of CI/CD setup and integration with external systems. Refer to the full list of API references [here](https://knowledgebase.autorabit.com/product-guides/arm-1/introduction-to-arm-developer-apis/api-references).

#### CI Job Baseline Revision Pagination Fix

Fixed an issue where the **Baseline Revision** selection dialog retained the previously selected page after clicking **Get Latest Head** or **Get All Revisions**. The revision list now refreshes from the first page, ensuring users can immediately view the latest revisions and browse the complete revision list as expected.

***

## DataLoader and DataLoader Pro 26.3.5

**Release date:** 2 August 2026

#### DataLoader Pro Job Visibility for Subusers (DevHub Orgs)

Fixed an issue where Dataloader Pro jobs created by a subuser were not visible to the same subuser who created them. Jobs now correctly appear for both the creator (subuser) and admin users, ensuring consistent ownership-based visibility.

***

## ARM 26.3.4

**Release date:** 26 July 2026

#### Provar CI Job Execution Fix (New UI)

Fixed an issue where CI Jobs configured by selecting the **Provar Plugin** before entering Version Control details failed to execute due to missing credential and test file information. The configuration flow has been corrected so Provar jobs execute successfully regardless of the order in which the Provar and Version Control options are selected.

#### GitHub Enterprise Pull Request Webhook Fix

Fixed an issue where CI Jobs configured to trigger on Pull Request events in GitHub Enterprise were not starting automatically, even though the webhook payload was successfully received. The webhook processing logic has been updated to correctly identify the configured repository and process Pull Request events, ensuring CI Jobs are triggered as expected.

#### Deployment History Search Fix New UI

Fixed an issue where searching by **Deployment Label** in the Deployment History page did not return matching deployment records, even though the deployments were present in the history. The search logic has been updated to use the correct deployment label field, ensuring accurate results when searching by full or partial deployment label names.

#### Scratch Org ALM Mapping Validation Fix

Fixed an issue where creating a Scratch Org failed with the error **"Please fill in all required ALM mapping fields"** even when all required mappings were configured. The validation logic has been updated to correctly recognize ServiceNow ALM mappings, allowing users to proceed with Scratch Org creation successfully.

#### Org Synchronization Deployment Navigation Fix (New UI)

Fixed an issue where initiating an Org Synchronization deployment did not automatically redirect users to the Deployment History page. The navigation flow has been updated to redirect users after deployment initiation, and automatic log polling has been added so deployment progress and status are displayed without requiring manual page refreshes.

**Automatic OAuth Token Refresh and PKCE Support for External Connected Apps – Enhancement**

Enhanced Salesforce External Connected App authentication with automatic OAuth token refresh and support for **Proof Key for Code Exchange (PKCE)** for newly registered Salesforce organizations.

When an access token expires, ARM uses the stored refresh token to obtain a new access token and automatically retries the original Salesforce API request, eliminating the need for manual reauthorization. PKCE support further strengthens the security of the OAuth authorization flow.

#### AiAuthoringBundle Merge Validation Fix

Fixed an issue where EZ-Merge validation for **AiAuthoringBundle** metadata failed because the required `.bundle-meta.xml` file was not included in the deployment package during merge validation. ARM now automatically includes the corresponding bundle metadata file, ensuring successful validation and consistent behavior across subsequent versions of the same agent.

***

## ARM 26.3.3

**Release date:** 19 July 2026

#### Release Label Artifact Update Fix

Fixed an issue where updating an existing Release Label with a new revision did not regenerate the associated artifact correctly, resulting in missing delta files. ARM now regenerates the package manifest using the latest revision data whenever a Release Label is updated, ensuring the generated artifact accurately reflects all changes included in the updated Release Label.

#### Ignore Installed Components Information Update

Updated the **Ignore Installed Components** option across ARM to provide clearer guidance on its behavior. An informational message is now displayed wherever this option is available, helping users understand when installed components will be skipped during deployment and CI Job execution. This enhancement improves usability by setting the correct expectations before the operation is initiated.

#### Additional Vlocity DataPack Metadata Support

Added support for the following Vlocity DataPack metadata types in ARM:

* OfferMigrationPlan
* CpqConfigurationSetup
* IntegrationRetryPolicy
* String

These metadata types can now be retrieved through Vlocity commit workflows, committed to version control, and deployed between Salesforce orgs while preserving the required matching keys, parent-child relationships, and Global Key handling.

#### Financial Cloud Standard Value Set Support

Added support for additional Salesforce Financial Cloud Standard Value Sets to ensure standard picklist values are correctly retrieved during metadata operations. This enhancement improves compatibility with Salesforce Financial Cloud by enabling standard value sets to be included in EZ-Commit, Review Artifact creation, and selective deployment workflows.

#### Deployment History Visibility Fix

Fixed an issue where newly initiated deployments could temporarily disappear from the **Deployment History** page after clicking **Deploy**, requiring multiple page refreshes before becoming visible. The deployment processing flow has been updated to ensure deployment jobs are displayed immediately after they are initiated, providing a more consistent and reliable user experience.

#### Sharing Rule Destructive Change Detection Fix

Fixed an issue where deleted **Sharing Rule** metadata was not automatically detected as a destructive change during Version Control deployments. ARM now correctly identifies deleted Sharing Rule components and automatically includes them in the **Destructive Items** list, ensuring consistent destructive change handling across DX, Non-DX, and Release Label deployment workflows.

***

## ARM 26.3.2

**Release date:** 12 July 2026

#### Salesforce CLI Upgrade

Upgraded the bundled **Salesforce CLI (SF CLI)** from **v2.130.9** to **v2.140.6** to incorporate the latest Salesforce CLI enhancements, stability improvements, and bug fixes. This update improves compatibility with the latest Salesforce platform capabilities and ensures continued support for ARM operations that rely on the Salesforce CLI.

#### EZ-Merge Multi-Level Approval Fix - New UI

Fixed an issue in the New UI where EZ-Merge requests requiring multiple approval levels could complete after the first approval instead of progressing through the configured approval workflow. The approval flow has been corrected to properly process all configured approvers, ensuring merge requests follow the expected approval sequence before completion.

#### Subscription Management for All Customers

Enhanced **Subscription Management** to be available for all ARM customers, regardless of the number of purchased licenses. Customers with fewer than 20 licenses can now access subscription details, release allocated licenses, and manage license usage without requiring manual intervention for license downgrades. Team management remains unchanged for customers with 20 or more licenses, while the **Create Team** option is unavailable for customers with fewer than 20 licenses.

This enhancement simplifies license management and enables a smoother license downgrade process.

#### Vlocity Build Tool CLI Upgrade

Upgraded the bundled **Vlocity Build Tool (VBT) CLI** from **v1.17.20** to **v1.17.24** to include the latest fixes, stability improvements, and compatibility updates for Vlocity-related operations in ARM.

#### Compare Process Notification Improvement

Updated the Compare Changes workflow to display a clear warning message instead of an error when a compare or commit operation is already in progress in another browser tab or session. This provides a more accurate user experience and better communicates the operation status during concurrent Compare Changes activities.

#### External Client Application File Diff Fix

Fixed an issue where deleting an **External Client Application (ECA)** through EZ-Commit did not generate the expected file diff, causing the commit process to fail. Support for ECA metadata has been added to ensure file differences are generated correctly during both direct commits and pre-validation commit workflows involving metadata deletions.

#### EZ-Merge File Difference Consistency Fix

Fixed an issue where the file changes displayed during EZ-Merge did not match the changes shown during the corresponding EZ-Commit. The merge file comparison logic has been corrected to ensure the merge preview accurately reflects the committed changes, providing consistent and reliable file difference information during conflict resolution.

#### Provar Configuration Display Fix - New UI

Fixed an issue in the New UI where Provar configuration fields were not displayed after selecting **Provar** in the CI Job Tests screen. The configuration options now load correctly, allowing users to configure the required Provar settings, including Repository, Branch, Test Cases Root Path, and Test Cases Execution Path.

#### SonarQube Baseline Branch Support - New UI

Fixed multiple issues in the New UI where the **Baseline Branch** dropdown was not displayed for SonarQube Static Code Analysis. The Baseline Branch selection is now available and retained correctly across EZ-Merge, CI Job Edit, and SCA Label workflows, ensuring a consistent configuration experience with CodeScan.

#### Credential Creation Save Button Fix - Old UI

Fixed an issue in the Old UI where the **Save** button did not respond when creating a new credential due to a client-side loading error. The credential creation dialog now loads correctly, allowing users to save new credentials successfully.

#### Release Labels Loading Fix - New UI

Fixed an issue in the New UI where navigating directly to the **Release Labels** page from the left-side menu caused the page to remain in an infinite loading state. The navigation flow has been corrected to ensure the Release Labels page loads successfully when accessed directly.

#### Package.xml Upload Fix (Old UI)

Fixed an issue in the Classic (Old) UI where clicking **Select Package.xml** while creating a Custom Deployment from **Package.xml** did not respond or open the local file browser. The upload component has been corrected to initialize properly, allowing users to successfully select and upload **Package.xml** and ZIP deployment files during deployment creation. This issue was limited to the Classic UI and did not affect the New UI.

***

## DataLoader and DataLoader Pro 26.3.2

**Release date:** 12 July 2026

#### Knowledge KAV language filter not auto-populating in New UI

Fixed an issue in the New UI where the **Language** filter on the Knowledge KAV object did not prefill with the existing language value. The filter behavior now matches the Old UI.

***

## ARM 26.3.1.1

**Release date:** 6 July 2026

#### SSO Login Redirection Fix

Fixed an issue that prevented users from logging in through Single Sign-On (SSO) due to an overly restrictive Content Security Policy (CSP). The SSO redirection flow has been updated to allow successful authentication and seamless redirection to the configured identity provider.

**Impacted Areas:**

* SSO Authentication

***

## ARM 26.3.1

**Release date:** 5 July 2026

#### Backup-Enabled Validation Metadata Retrieval Fix

Fixed an issue where Validate Only deployments with Backup enabled could fail due to additional metadata retrieval during the backup flow. The backup metadata retrieval process has been improved to correctly handle validation scenarios and avoid unnecessary failures when deployment components are limited to selected metadata.

**Impacted Areas:**

* Deployment Module

#### Branch Unregistration Improvements

Improved the branch unregistration process to ensure branch-related records are cleaned up correctly during synchronization. The update enhances multi-branch unregistration handling, removes stale branch mapping data, and improves logging to provide more accurate status reporting and consistent behavior across branch synchronization workflows.

**Impacted Areas:**

* Version Control Repository Settings
* Sync Branches

#### Apache Tomcat 11.0.22 Upgrade

Upgraded Apache Tomcat from **11.0.21** to **11.0.22** across Shared, Dedicated, and On-Prem environments to incorporate the latest security fixes and stability improvements. This update enhances platform security while maintaining compatibility and consistent performance across all deployment models.

**Impacted Areas:**

* Shared Instances
* Dedicated Instances
* On-Prem Deployments

#### Permission Set Compare Changes Consistency Fix

Fixed an issue where the **Compare Changes** view did not match the actual changes committed to GitHub when using **Create/Append Revision to Existing Label** in EZ-Commit. Permission Set commit options are now applied consistently throughout the commit workflow, ensuring the Compare Changes view accurately reflects the final commit content.

**Impacted Areas:**

* EZ-Commit

#### CI Job File Changes Retention Fix

Fixed an issue where the **File Changes** tab in CI Job history could appear empty after historical CI Job data was cleaned up. The retention process has been updated to preserve the required file difference information, ensuring deployed file changes remain available for supported CI Job history records.

**Impacted Areas:**

* CI Jobs

#### Microsoft Teams Workflows Webhook Support

Added support for **Microsoft Teams Workflows** webhook URLs, enabling ARM notifications to continue working as Microsoft phases out traditional Incoming Webhooks. ARM can now deliver deployment and system notifications using the new Teams Workflows integration, helping customers transition seamlessly to Microsoft's supported notification model.

**Impacted Areas:**

* Notification Integrations

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm-1/arm-features/webhooks/teams-workflows" %}

***

## DataLoader and DataLoader Pro 26.3.1

**Release date:** 5 June 2026

#### Query Editor Workflow for Dynamic and Custom Queries – DL & DL PRO

The Query Editor in DataLoader Basic and DataLoader Pro now supports two modes: **Query Builder Mode** (build queries using field selections, filters, and order-by options) and **Manual Query Edit Mode** (edit queries directly in the text editor). Users can seamlessly switch between modes with clear confirmation prompts, and the system correctly manages state transitions to prevent conflicts between manual edits and dynamic query generation.

***

## ARM 26.2.13

**Release date:** 28 June 2026

#### Environment Provisioning History Performance Improvement

Improved the Environment Provisioning History screen performance by implementing backend pagination. This ensures history records load based on the selected page size, reducing load time during initial access and page refresh.

**Impacted Area:**

* Environment Provisioning History

#### CodeScan Project-Level Exclusions Support

Improved CodeScan integration to correctly honor project-level file exclusions configured in the CodeScan UI when no exclusions are defined in the ARM CodeScan plugin. ARM-defined exclusions continue to take precedence when explicitly configured, ensuring consistent and expected scan behavior across analysis workflows.

**Impacted Areas:**

* CodeScan Integration

#### Profile IP Ranges Handling Enhancement

Enhanced Profile IP Range handling to support consistent **Append**, **Replace All**, and **Remove IP Ranges** behavior across commit and deployment workflows. The **Replace All** option now ensures Profile IP ranges are fully synchronized from the source or branch metadata, aligning target org values with the selected deployment source while keeping other Profile metadata behavior unchanged.

**Impacted Areas:**

* Commit Workflows
* Deployments

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm-1/getting-started-1/arm-administration/manage-users-account-settings/profile-ip-range-handling" %}

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm/arm-administration/profile-ip-range-handling" %}

#### GitHub Enterprise OAuth Validation

Improved repository registration by validating GitHub repository URLs before allowing OAuth authentication. OAuth registration is now restricted to GitHub Cloud repositories, and users attempting to register GitHub Enterprise repositories are prompted to use Username/PAT authentication instead, preventing unsupported configurations and subsequent branch operation failures.

**Impacted Area:**

* Repository Registration (New UI)
* GitHub OAuth Authentication

#### CI Job Repository Cloning Performance Improvement

Improved CI Job execution performance by resolving an issue that caused unnecessary repository cloning during Repo-to-Org workflows. Repository configuration handling has been enhanced to reuse existing repository data where applicable, reducing clone operations and improving overall CI Job execution time.

**Impacted Areas:**

* CI Jobs – Repo-to-Org (DX & Non-DX)
* Repository Cloning Performance

#### GitHub OAuth Branch Creation UI Improvement

Improved the EZ-Commit branch creation experience for GitHub OAuth repositories by hiding the **Credentials** selection when OAuth authentication is in use. This ensures the branch creation dialog displays only relevant options, providing a cleaner and more intuitive user experience.

**Impacted Area:**

* EZ-Commit Branch Creation
* GitHub OAuth Repository Integration (New UI)

#### Pre-Validation Commit SCA Date Filter Fix - New UI

Fixed an issue in the New UI where Pre-Validation Commit SCA did not correctly apply the selected date range due to a date format parsing error. The date selection handling has been updated so SCA analyzes only the components within the chosen date range.

**Impacted Area:**

* EZ-Commit → Pre-Validation Commit

***

## ARM 26.2.12

**Release date:** 21 June 2026

#### Merge Conflict Resolution Progress Indicator

Enhanced the merge conflict resolution workflow to provide better visibility and prevent duplicate actions during commit processing. A progress indicator is now displayed when conflict resolution commits and related background downloads are initiated, and user actions are properly synchronized to prevent multiple commit requests and UI exceptions.

**Impacted Area:**

* Version Control → Commit History → Conflict Resolution Workflow

#### AccelQ Error Details Display Fix

Fixed an issue where error details for failed AccelQ test cases were not displayed in the Old UI. Users can now view failure information, including error messages and test execution details, directly from the test report, providing consistent behavior across both Old and New UI experiences.

**Impacted Areas:**

* CI Jobs – Test Results
* Deployment Module – Test Results
* AccelQ Integration (Old UI)

#### Deployment Comparison Handling for Destructive Changes

Fixed an issue in the New UI where deployment comparisons could become unresponsive when only destructive changes were selected. Comparison handling has been improved to correctly process destructive metadata selections and prevent comparison workflows from getting stuck during metadata retrieval.

**Impacted Areas:**

* Org-to-Org Deployments
* Deployment Comparison (New UI)
* Destructive Change Processing

#### Register Branch Usability Improvements

Enhanced the Register Branch experience by enabling branch searches to be executed using the **Enter** key in the Branch Name Search field, providing a faster and more intuitive workflow. Additionally, the informational Note message has been updated for improved clarity.

**Updated Note Message:**

* **Previous:** _Support to "src" as default folder is no more exists._
* **Updated:** _Support to "src" as default folder if no other folders exist._

**Impacted Areas:**

* Register Branch (Classic UI)
* User Interface Messaging

#### Deployment Compare Screen Validation Message Fix - New UI

Fixed an issue in the New UI where an incorrect destructive-change confirmation dialog was displayed on the Compare screen when no constructive members were selected. Users now receive an appropriate validation message prompting them to select at least one member before proceeding, ensuring a clearer and more consistent deployment experience.

**Impacted Areas:**

* Deployment Compare Screen (New UI)

#### Dataloader Post-Activity Status Handling Fix

Fixed an issue in CI Jobs where Dataloader post-activity processing could continue logging repeated status checks even after the Dataloader job had completed. Status handling has been improved to correctly recognize completion states and stop further polling, ensuring post-activity logs accurately reflect the final execution status.

**Impacted Area:**

* CI Jobs – Post Activities

#### CodeScan Report Synchronization Fix

Fixed an issue where ARM displayed incorrect CodeScan analysis results by retrieving report data from an unrelated scan instead of the executed analysis. Report retrieval logic has been updated to ensure ARM displays the correct violations and file counts, keeping SCA results synchronized with the corresponding CodeScan execution.

**Impacted Areas:**

* Static Code Analysis (SCA) Reports

***

## ARM 26.2.11

**Release date:** 14 June 2026

#### Parallel Processor Execution Fix

Fixed an issue in CI Jobs where Parallel Processor executions could fail to trigger external automation workflows due to backend request handling inconsistencies. The execution logic has been updated to ensure parallel processor requests are processed correctly, improving the reliability of post-deployment automation integrations.

**Impacted Areas:**

* CI Jobs
* Parallel Processor Integration
* Post-Deployment Automation Workflows

#### Branching Baseline Deletion Control Improvement

Improved Branching Baseline handling by restricting deletion actions when an abort operation is already in progress. This prevents users from performing conflicting actions on baseline iterations and helps maintain consistent baseline processing behavior.

**Impacted Area:**

* Settings → Branching Baseline Module

#### Connected App Search & Substitute Support

Enhanced Search & Substitute to support `ConnectedApp` metadata, allowing users to dynamically replace Connected App configuration values during Commit, CI Job, and Deployment execution.

This enhancement helps manage environment-specific Connected App configurations without manual XML updates.

**Impacted Areas:**

* Search & Substitute

#### Permission Set Agent Access Support

Added support for the `<agentAccesses>` node in Salesforce Permission Sets to ensure agent access configurations are correctly retained during metadata operations. Previously, these entries were retrieved successfully but were excluded during commit processing. With this enhancement, agent access configurations are now preserved across version control and deployment workflows.

**Impacted Areas:**

* Version Control
* Deployments

#### Package.xml Custom Object Retrieval Fix

Fixed an issue in EZ-Commit where certain metadata components, including Custom Objects, could be skipped when retrieving components using an uploaded `package.xml`. The package.xml retrieval logic has been improved to ensure valid metadata components are retained and displayed correctly in the Added/Modified Metadata Components tab.

**Impacted Area:**

* EZ-Commit using `package.xml`

#### Merge Approval Link Fix - New UI

Fixed an issue in the New UI where approvers saw an “Unknown Error” after clicking the approval link from an EZ-Merge email notification. The approval link now redirects correctly to the Merge Label approval pop-up, allowing users to review and approve merge requests as expected.

**Impacted Area:**

* EZ-Merge Approval Workflow (New UI)

#### Branch Permission Inheritance for Commit Visibility

Fixed an issue where commit labels created by sub-users were not visible to Custom Admins when branches were created through the EZ-Commit workflow. Branch permissions are now automatically inherited and synchronized during branch creation, ensuring authorized users can view and approve commits without requiring manual branch access assignment.

**Impacted Areas:**

* EZ-Commit Branch Creation
* Commit Label Visibility

#### Commit Label Visibility for Custom Admins

Fixed an issue where Custom Admins could not view or approve commit labels created by sub-users when branches were created through the EZ-Commit workflow. Branch permissions are now automatically inherited from the parent branch and synchronized during branch creation, ensuring commit labels remain visible and accessible to authorized approvers.

**Impacted Areas:**

* EZ-Commit Branch Creation
* Commit Label Visibility

***

## DataLoader Pro 26.2.11

**Release date:** 14 June 2026

#### DL Data Retention Policy Fix

Fixed missing components in the data retention policy for "DL & DL PRO". Single DataLoader bulk file deletion was not being executed, and "DL & DL PRO" S3 backup deletions were targeting the wrong bucket. ARM data retention settings now apply to "DL & DL PRO" by default without requiring a separate checkbox.

#### DataLoader Pro Query Failure on Knowledge\_\_kav Object

Fixed an issue where DataLoader Pro jobs failed when a custom query was applied to the `Knowledge__kav` object. The error occurred because the system incorrectly appended a `WHERE` clause to queries that already contained filtering conditions (e.g., `LIMIT`), resulting in a syntax error. Query construction logic has been corrected to handle Knowledge objects properly.

***

## ARM 26.2.10

**Release date:** 7 June 2026

#### Support for Salesforce Run Relevant Tests in Deployments (New Enhancement)

AutoRABIT now supports Salesforce’s **Run Relevant Tests** test level for deployment validations and deployments. This option executes only the Apex tests identified by Salesforce as impacted by the changes being deployed, helping reduce deployment time and improve CI/CD efficiency while maintaining required test coverage. Support is available across validation, deployment, and Quick Deploy workflows.

#### Salesforce Summer ’26 (API Version 67) Support (New)

AutoRABIT now supports **Salesforce API Version 67**, enabling compatibility with the latest Salesforce Summer ’26 release. This update includes support for newly introduced metadata types such as **FlowValueMap, EmailAuthorizationSettings, InsPlcyLimitConsumptionRule, and OrchestrationPlanCtxMapping**, along with support for Salesforce metadata enhancements in Queue, DataSrcDataModelFieldMap, Network, InvocableActionExtension, and Flow.

#### EZ-Commit Performance Improvements for Large Salesforce Schemas

Enhanced EZ-Commit performance for Salesforce orgs containing large volumes of custom fields and metadata components. Optimizations to schema processing and change detection improve component loading, retrieval responsiveness, and overall user experience across EZ-Commit, AutoDraft, and Package Manifest workflows.

#### My Profile – VC Mappings Performance Improvements

Improved performance of the **My Profile → VC Mappings** page for environments with a large number of branches. Backend pagination and loading optimizations reduce page load times and improve responsiveness when viewing and managing version control mappings.

#### EZ-Commit User Experience Improvements

Enhanced the EZ-Commit save experience by improving validation feedback for required fields. Mandatory fields are now clearly highlighted when left unselected, helping users identify missing information more quickly and reducing submission errors.

***

## ARM 26.2.9

**Release date:** 31 May 2026

#### Bitbucket Token Authentication & Email Support Update

**Effective Date: 9 June 2026**

To align with Bitbucket's deprecation of App Passwords, ARM now supports Token-based authentication for Bitbucket integrations and introduces an optional **Email Address** field for Bitbucket credentials. The email address is used for Bitbucket API operations such as Pull Request creation, while Git operations (Clone, Fetch, Push) continue to work using Token or SSH authentication.

Existing App Password credentials will continue to function until Bitbucket's deprecation date. Customers are encouraged to migrate to Token-based authentication and update their Bitbucket credentials with an email address to ensure uninterrupted API functionality.

**Action Required:**\
Review and update your Bitbucket credentials to use Token authentication and provide an email address for API-based operations.

For complete details, configuration steps, and migration guidance, please refer to the documentation link below:

**Documentation:**

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm-1/getting-started-1/registration/version-control-repository/bitbucket/configuring-bitbucket-token-authentication-and-email-support" %}

{% embed url="https://knowledgebase.autorabit.com/product-guides/arm/registration/version-control-repository/bitbucket/configuring-bitbucket-token-authentication-and-email-support" %}

#### Pin/Favorite CI Jobs for Quick Access - New UI

Introduced the ability to pin or favorite CI Jobs in the New UI, allowing users to quickly access frequently used jobs without searching through the full job list. Pinned jobs are displayed in a dedicated section at the top of the CI Job List and are maintained individually for each user.

**Impacted Area:**

* CI Jobs List (New UI)

#### SiteDotCom Metadata Retrieval Fix

Fixed an issue where `SiteDotComSite` metadata changes were not included in Single Revision Deployments and Release Labels when only the `.site` file was modified. Metadata processing has been improved to correctly retain and retrieve associated SiteDotCom components, ensuring changes are accurately captured across deployment workflows.

**Impacted Areas:**

* Single Revision Deployment
* Revision Range Deployment
* Release Labels
* Org-to-Org Deployments
* CI Jobs (DX & Non-DX)
* SiteDotCom Metadata Processing

#### SonarQube Analysis Result Synchronization Fix

Fixed an issue where SonarQube violations were not displayed in the ARM Analysis Dashboard despite being available in SonarQube. The result retrieval process has been updated to correctly fetch and synchronize SonarQube scan results, ensuring accurate visibility of violations within ARM.

**Impacted Areas:**

* EZ-Commit
* EZ-Merge
* Static Code Analysis (SCA)
* CI Jobs using SonarQube Integration

***

## ARM 26.2.8.1

**Release date:** 27 May 2026

#### Conflict File Truncation Fix

Fixed an issue in EZ-Merge where conflicted files could become truncated during conflict resolution, causing merge failures for certain profile files. The file copy handling has been improved to ensure complete file content is preserved during conflict processing.

**Impacted Areas:**

* EZ-Merge

#### Multiple Branch Mapping Retention Fix

Fixed an issue in My Version Control Mappings where selecting and saving a new branch caused previously mapped branches to become unselected. The credential update logic has been improved to retain mappings for existing branches while updating credentials only for the selected branch.

**Impacted Areas:**

* My Version Control Mappings
* Branch Creation
* Branch Registration
* Credential Mapping Workflows

***

## ARM 26.2.8

**Release date:** 24 May 2026

#### Improvements to Log Viewer Experience - New UI

We’ve enhanced the log viewing experience across multiple ARM modules to improve usability and performance.

**What’s Improved**

* Removed unwanted auto-scroll behavior for completed jobs and logs
* Users can now freely interact with the page without UI locking
* Added quick navigation buttons to:
  * Scroll to Top
  * Scroll to Bottom
* Added Full-Screen mode for easier log analysis
* Improved live log streaming and polling for running jobs
* Enhanced handling of large logs for smoother scrolling and improved responsiveness

**Impacted Areas**

CI Jobs, Deployment, Dataloader, Reports, SFDX, Admin Settings, and Version Control.

#### Improvements to EZ-Commit Destructive Changes Handling

Enhanced the handling and display of deleted metadata changes in EZ-Commit for improved consistency and accuracy.

**What’s Improved**

* Added support for displaying `Action = D` for deleted metadata changes in the Old UI
* Improved consistency between the Old UI and New UI for destructive changes handling
* Updated deleted changes behavior during the `package.xml` upload flow:
  * `Modified By` and `Modified Date` fields will now remain empty for destructive changes to avoid misleading information

**Impacted Areas**

EZ-Commit – Deleted Metadata Changes Handling (Destructive Changes)

***

## ARM 26.2.7

**Release date:** 17 May 2026

#### Report Folder Selection Handling

Improved metadata filtering in VC-EZ-Commit to correctly recognize nested Report folders from `package.xml` uploads, even when a corresponding metadata file is not present. This ensures complete folder hierarchies are properly detected and displayed during metadata selection.

**Impacted Area:** VC-EZ-Commit

#### Azure Logic App Audit Log API Compatibility

Enhanced the Audit Logs service to improve compatibility with Azure Logic Apps by removing mandatory header validation for GET requests. This resolves issues where audit log API calls were failing due to automatically stripped `Content-Type` headers in Azure Logic App integrations.

**Impacted Area:** Audit Logs Service

#### Branch Credential Mapping Improvement

Improved branch credential mapping in ARM Version Control to ensure branches created through the EZ-Commit workflow are correctly associated with the user-selected credentials. This resolves issues where feature branches created by sub-users were not searchable during PR creation workflows.

**Impacted Areas:**

* EZ-Commit
* Pull Request Workflow
* Branch Registration & Credential Mapping
* Version Control Repository Integration

#### Enhanced Pagination Support - New UI

Improved pagination options across deployment reporting screens by adding support for viewing up to 100 records per page. This enhancement helps users review large datasets more efficiently within Deployment History, Release Labels, and related deployment report views.

**Impacted Areas:**

* Deployment History
* Release Labels

#### Active CI Job Filtering in Permissions - New UI

Updated the New UI permissions workflow to display only active CI jobs during user permission assignment, aligning the behavior with the Old UI experience. This prevents inactive jobs from appearing in CI job selection lists across permission management screens.

**Impacted Areas:**

* Users & Permissions

#### AiAuthoringBundle Metadata Support

Added support for the `AiAuthoringBundle` metadata type across ARM metadata operations, enabling proper handling during deployments, exclusions, skip-member configurations, and CI job processing. This resolves issues where deployments involving `AiAuthoringBundle` components were failing or not being recognized correctly.

**Impacted Areas:**

* CI Jobs
* Deployment Module
* Version Control

***

## DataLoader Pro 26.2.7

**Release date:** 17 May 2026

#### ZIP File Attachments Not Migrating via Data Loader Pro

Resolved an issue where ZIP file attachments associated with HTML Report object records were not being migrated from Production to sandbox environments using Data Loader Pro. PDF and other attachment types migrated correctly, but ZIP files were silently skipped. All attachment types now migrate as expected.

***

## ARM 26.2.6.1

**Release date:** 13 May 2026

#### Deployment and Validation Status Reporting Failure for Salesforce Summer ’26 Sandboxes

Resolved an issue where Merge/Commit validations and deployments were incorrectly reported as failed in ARM for Salesforce Sandbox/Production environments upgraded to Salesforce Summer ’26 (API version 67).

Customers experienced the following error in ARM UI popup messages and logs when using any Test Level option:

* Run Local Tests
* Run All Tests
* Run Specified Tests
* Use Salesforce Default

`com.sforce.ws.ConnectionException: unable to find end tag at: START_TAG seen ...`

**Resolution**

Upgraded Salesforce Metadata API libraries to version 67 to support Salesforce Summer ’26 API response changes and ensure accurate deployment and validation status reporting.

***

## ARM 26.2.6

**Release date:** 10 May 2026

#### Testim Integration with ARM CI Jobs – New UI

Testim is now integrated with ARM CI Jobs to enable automated testing, rollback handling, and improved deployment visibility.

* Enabled execution of Testim tests (Suite, Label, Plan) within CI Jobs
* Added automatic test execution during CI runs
* Introduced rollback on failure based on test results
* Added email notifications with test results, job details, and rollback status
* Provided execution logs and results in CI Job history

More Information: https://knowledgebase.autorabit.com/product-guides/arm-1/integration-and-plugins/testim

***

#### Date Filter UX Improvements – New UI

Enhancements to the date filter improve usability and accuracy in the New UI.

* Calendar now opens only for Custom Range selection
* Predefined ranges apply instantly without requiring Apply
* Fixed incorrect month display and removed future month visibility

***

#### SCM Authentication Improvements for Branch Registration

Improvements to repository credential handling ensure consistent authentication during branch registration.

* Save button enabled only when changes are made
* Validates last modified user’s credentials during branch registration
* Automatically falls back to repository-level credentials if validation fails

***

#### CI Job History – Job Name Visibility Enhancements – New UI

Enhancements improve visibility and readability of CI job names.

* Job Name column is now resizable in CI List and Job History pages
* Improved handling of long job names to reduce truncation

***

#### EZ Commit Label Validation Fix – New UI

Resolved inconsistency in label validation between New UI and Old UI.

* Updated validation logic to support special characters
* Fixed regex for allowed and invalid characters
* Labels with characters like -, ., +, \[ ] are now accepted

***

#### Run Specified Tests – Multiple Test Input Fix – New UI

Resolved issue with handling multiple test class inputs during deployments.

* Restored support for comma-separated test classes
* Supports input via comma, Enter key, and pasted values
* Each test class is correctly parsed as an individual entry

***

#### Commit Fetching Fix for SFDX Repositories

Resolved issue where commits were not fetched for SFDX repositories.

* Updated SSH-based logic to fetch revisions based on selected package directory
* Ensures commits are retrieved correctly when a package folder is selected

***

## ARM 26.2.5.1

**Release date:** 13 May 2026

#### Deployment and Validation Status Reporting Failure for Salesforce Summer ’26 Sandboxes

Resolved an issue where Merge/Commit validations and deployments were incorrectly reported as failed in ARM for Salesforce Sandbox/Production environments upgraded to Salesforce Summer ’26 (API version 67).

Customers experienced the following error in ARM UI popup messages and logs when using any Test Level option:

* Run Local Tests
* Run All Tests
* Run Specified Tests
* Use Salesforce Default

`com.sforce.ws.ConnectionException: unable to find end tag at: START_TAG seen ...`

**Resolution**

Upgraded Salesforce Metadata API libraries to version 67 to support Salesforce Summer ’26 API response changes and ensure accurate deployment and validation status reporting.

***

## ARM 26.2.5

**Release date:** 3 May 2026

#### Configurable Deployment Behavior for Profile IP Ranges (Limited)

Introduced a new configuration to control how Profile IP Ranges are handled during deployments. This feature is enabled via a **Feature Flag**, and the **Deployment Mode** options are visible only when the flag is turned ON.

**Deployment Mode Options:**

* **Append (Default):** Adds new IP ranges without removing existing ones in the target
* **Replace All:** Ensures the target matches the source/package by deploying only the IP ranges included and removing any others from the target

**Important Notes:**

* The **Replace All** option is fully supported for **Org-to-Org deployments**, where it aligns the target exactly with the source.
* For other deployment types (such as CI Jobs, Single Revision, Commit Label, and Revision Range), behavior depends on **package preparation**. Only the IP ranges included in the deployment package are applied, and any others **will be removed** from the target.
* Since these deployments follow a **delta-based mechanism**, users should carefully prepare packages when using **Replace All** to avoid unintended removal of IP ranges.

#### BotOne V Metadata Upload – Full Path Exposure Fix (Support Case #213285)

Fixed an issue where full file path details were exposed during metadata ZIP upload for the BotOne V type, posing a potential security concern.

This issue occurred due to missing bot metadata during Release Label package generation. The fix ensures that the required bot metadata is included, preventing path exposure and ensuring correct upload behavior.

**Impacted Areas:**\
Release Labels, DX Deployments, DX ZIP Deployment, CI Jobs (DX with Bot metadata)

#### Independent Visibility for Permission Set Commit Options (Enhancement)

Improved the EZ Commit experience by making Permission Set commit options visible independently in the Submit Validation panel. Previously, the **Remove user permissions** option was only shown when **Commit access settings for selected metadata** was enabled, causing confusion.

With this enhancement:

* Both options are now displayed by default when a Permission Set is selected.
* Users can choose either option independently or use both together, without any dependency between them.

**Impacted Areas:**\
Version Control – EZ Commit

#### SonarQube New Code Identification Fix for PR Analysis (Support Case #204387)

Fixed an issue where SonarQube analysis from ARM did not correctly identify new code for commits made to non-main branches without an associated Pull Request. Previously, such analyses were treated as standalone branches, leading to incorrect reporting.

With this fix, the selected baseline branch is now correctly used during Pull Request analysis. This ensures that changes are properly compared and reflected under **New Code** in SonarQube, improving accuracy and consistency in reporting.

**Impacted Areas:**\
EZ Commit, EZ Merge, SCA Reports, Deployments with SCA (SonarQube Integration)

#### Stale Scheduled Job Execution Fix for ACCELQ Jobs (Support Case #222962)

Fixed an issue where scheduled jobs were triggering even when they were not present, deleted, or not properly saved in the UI. This caused inconsistencies between the UI and scheduler, leading to repeated and unnecessary job executions.

With this fix, cleanup logic has been implemented to remove stale and orphaned scheduler (cron) entries for ACCELQ jobs. Jobs that are deleted or not properly configured are no longer triggered, ensuring alignment between the UI and scheduler state.

**Impacted Areas:**\
CI Jobs, Scheduler (ACCELQ Jobs), Deployment Execution

#### Pattern-Based Substitution Support for Named Credentials (Enhancement)

Enhanced the Search & Substitute feature to support pattern/wildcard-based substitution for Named Credential parameter values. Previously, only exact-match substitutions were supported, requiring multiple rules for similar URL patterns.

With this enhancement, a new subelement, **namedCredential.parameterValueMatchExpression**, allows users to define a single rule to handle multiple URL variations dynamically. This reduces duplication and simplifies maintenance by replacing only the matched portion while preserving the remaining value.

Existing exact-match behavior using **namedCredential.parameterValue** remains unchanged.

**Impacted Areas:**\
Admin – Search & Substitute, CI Jobs, Deployment Configuration

***

## DataLoader Pro 26.2.5

**Release date:** 3 May 2026

**DataLoader Pro Job Result Inaccessible**\
Resolved an issue where result files from completed DataLoader Pro jobs were not accessible. Users can now successfully view and download job results as expected.

***

## ARM 26.2.4

**Release date:** 26 April 2026

#### Accurate Error Message Display for Deployment Failures (Support Case #207169)

Fixed an issue where incorrect or misleading error messages were displayed in the Deployment UI logs. In certain cases, users saw generic authentication-related errors, even when the actual failure was due to invalid deployment configurations (e.g., selecting “No Test Run” for Production deployments).

With this fix, the UI now reflects the correct backend error messages, providing clear and accurate insights into deployment failures. This helps users quickly identify and resolve issues.

**Impacted Areas:**\
Deployment, CI Jobs

#### Template Sharing for Subusers – Environment Provisioning (Both UIs) - New Enhancement

Introduced an enhancement to allow Subusers to share environment provisioning templates they have created. Previously, only Admin users could share templates.

With this update:

* Subusers can now share their own templates.
* Sharing remains restricted for templates created by other users.
* Admin users continue to have full sharing access across all templates.

This improvement reduces dependency on Admins and enables better collaboration.

**Impacted Areas:**\
Environment Provisioning (Template Management) – Old UI & New UI

#### Multiple Diff View Support in EZ-Commit – New UI (Support Case #215475)

Enhanced the EZ-Commit experience in the New UI to allow users to view multiple file diffs simultaneously. Previously, opening a diff would automatically close any previously opened diff, limiting comparison across components.

With this update, users can expand multiple diff sections at the same time, enabling easier side-by-side review and improved validation before committing.

**Impacted Areas:**\
EZ-Commit, CI Jobs, Deployments, Version Control, Merge Requests

#### Baseline Revision Selection Display Fix – Classic UI (Support Case #211183)

Fixed an issue in the Classic UI where the selected Baseline Revision was not visually reflected in the CI Job edit screen, even though it was correctly saved. This caused confusion and unnecessary validation errors.

With this fix, the selected revision is now properly highlighted, and users are automatically navigated to the relevant page. If no revision is selected, the default view is shown without disruption.

**Impacted Areas:**\
CI Jobs, Deployments, Merge Requests (Revision Selection Popup)

#### Merge Conflict Email Notification Accuracy Fix (Support Case #210042)

Fixed an issue where non-conflicting files were incorrectly listed under the “Conflicted Files” section in merge conflict email notifications.

With this fix, only the actual conflicting files are displayed in the “Conflicted Files” section, while successfully merged files are shown correctly under “Merged Files,” improving clarity and accuracy of notifications.

**Impacted Areas:**\
Version Control – EZ-Merge

#### Apache Tomcat Upgrade for On-Prem Instances

Upgraded Apache Tomcat from version 11.0.13 to 11.0.21 for all On-Prem deployments. This update ensures improved performance, enhanced security, and better stability of the ARM application environment.

**Impacted Areas:**\
On-Prem Installations

#### Login Redirection Issue Fix – New UI (Support Case #214960,#222145,#218645)

Fixed an issue where users were unable to log in correctly after enabling the New UI and were repeatedly redirected despite switching back to the Old UI.

This fix ensures stable login behavior by restoring failed script handling and improving error visibility, allowing users to successfully access the application across browsers.

**Impacted Areas:**\
Login, UI Navigation (Old UI & New UI)

#### Faster Branch Creation Using GitHub API (Both UIs) - New Enhancement

Introduced an enhancement to improve branch creation performance by creating branches instantly using the GitHub API. Previously, branch creation was delayed due to synchronous workspace copy and setup processes.

With this update:

* Branches are created immediately upon user action.
* Workspace checkout and related processes run asynchronously in the background.
* Users can access and start working on the branch without delay.
* The system falls back to the existing process if GitHub pull request support is not enabled.

This enhancement improves responsiveness and overall user experience.

**Impacted Areas:**\
Version Control, EZ-Commit (Old UI & New UI)

#### CI Jobs List Auto-Refresh Fix After Activate/Deactivate (Support Case #217089 – New UI)

Fixed an issue in the New UI where the CI Jobs list did not automatically refresh after activating or deactivating a job. Previously, although the change was successfully applied in the backend, the UI did not reflect the updated _Last Date Modified_ or reorder the job in the list until a manual refresh was performed.

With this fix, the CI Jobs list now refreshes automatically upon successful activation or deactivation. The _Last Date Modified_ timestamp is updated instantly, and the modified job is moved to the top of the list, ensuring consistency with the default sorting behavior.

**Impacted Areas:**\
CI Jobs – List Page (New UI)

#### Users/Permissions Access Issue for Non-Admin Users (Support Case #216643 – New UI)

Fixed an issue where non-admin users were unable to directly access the Users/Permissions section in the New UI despite having the required permissions. Access was only possible after navigating via the Old UI, leading to inconsistent behavior.

With this fix, routing logic now correctly validates user permissions, allowing direct access from the New UI and ensuring consistent behavior across both interfaces.

**Impacted Areas:**\
User Management – Navigation (Old UI & New UI)

#### Apache Tomcat Upgrade to Version 11.0.21 (Shared & Dedicated Environments)

Upgraded Apache Tomcat from version 11.0.13 to 11.0.21 across both Shared (SaaS) and Dedicated environments to address known security vulnerabilities and improve overall platform stability.

This upgrade ensures a secure and reliable runtime environment, with validation confirming compatibility across multi-tenant and customer-specific setups. Core functionalities, performance, and environment-specific configurations continue to operate as expected post-upgrade.

**Impacted Areas:**\
Platform Infrastructure – Shared (SaaS) & Dedicated Environments

#### Salesforce CLI Upgrade to v2.130.9 (Support Case #219699)

Upgraded the Salesforce CLI from version 2.125.2 to 2.130.9 across development and CI/CD environments to ensure compatibility with the latest Salesforce features, bug fixes, and security updates.

Post-upgrade validation confirmed that existing workflows—including deployments, org authentication, and package operations—continue to function as expected, with no impact on automation or pipelines.

**Impacted Areas:**\
Development Environments, CI/CD Pipelines, Deployment Workflows

***

## DataLoader 26.2.4

**Release date:** 26 April 2026

**Data Retention Policy for nCino & DataLoader** — Admins can now enable automatic cleanup of unused jobs (DataLoader processes, Feature Deployments, CI Job histories, etc.) via a configurable retention policy under My Account.

***

## DataLoader 26.2.3

**Release date:** 26 April 2026

**Dataloader Extract Job not returning all field columns**

* When using a DataLoader Extract job with a WHERE IN clause, the downloaded file did not include all field columns from the query. Removing the WHERE IN clause returned all columns correctly. Fixed to ensure all queried fields are present in the extracted output, regardless of clause type.

***

## ARM 26.2.2

**Release date:** 12 April 2026

#### ARM Deployment: Improved Error Message Rendering (Support Case #206745 – New UI)

Fixed an issue in the New UI where ARM did not correctly parse or escape `< >` characters in error messages returned from Salesforce during deployments. This caused error details to display incorrectly in the Failed Components section of the deployment report.

With this fix, error messages are now properly rendered, ensuring accurate and readable visibility into deployment failures.

**Impacted Areas:**\
Deployment Report (Failed Components Section)

***

#### Permission Set XML Consistency for Data Cloud (Support Case #211123)

Resolved an issue where Data Cloud-enabled Permission Sets showed inconsistencies between ARM IDE and Compare Files, due to the `<dataspaceScopes>` node missing in comparison results. This prevented users from committing changes successfully.

Support for the `dataspaceScopes` field has now been added, ensuring accurate metadata mapping when present in the Salesforce org. This enables seamless comparison, commit, and deployment of Permission Sets.

**Impacted Areas:**\
EZ Commit, Merge, Deployment, CI Jobs (DX and Non-DX)

***

#### EZ Commit: Duplicate Component Selection Prevention (Support Case #212351 – New UI)

Fixed an issue in the New UI where components selected under the Added/Modified Components tab in EZ-Commit (with Autodraft enabled) were not reflected in the All Metadata Components tab, allowing duplicate selections during commit.

With this fix, component selections are now synchronized across tabs, preventing duplicates and ensuring accurate commit lists.

**Impacted Areas:**\
EZ-Commit Flow

***

#### CI & Selective Deployment: Consistent Component Evaluation (Support Case #210095)

Addressed inconsistent behavior between CI Jobs and Selective Deployment when using the Ignore Installed Components option.

* In CI Jobs, component evaluation was correctly performed at the parent level, resulting in the expected “No local changes to deploy” message.
* In Selective Deployment, evaluation was limited to the child level, leading to incorrect deployment eligibility.

This fix aligns Selective Deployment logic with CI behavior, ensuring consistent and accurate component evaluation across deployment flows.

**Impacted Areas:**\
Org-to-Org Deployment, VC-to-Org Deployment (Workflow Metadata)

***

#### Salesforce Org Registration via OAuth with ECA Fails with “Undefined Error” (Support Case #217635)

Fixed an issue where users encountered an “undefined error” while registering a Salesforce Org in AR using OAuth via ECA. This issue was specific to version 26.2.1 and did not occur in earlier releases.

With this fix, the missing SfOrg ID is now properly added during new org registration, allowing Salesforce orgs to be registered successfully through OAuth with ECA.

**Impacted Areas:**\
Salesforce Org Registration, ECA OAuth Flow

***

#### ALM Integration Enhancements (Salesforce)

**Note:** These enhancements are available only in the New UI.

**Overview**

This release enhances AutoRABIT’s ALM integration by extending automatic Work Item status updates beyond commit operations. Updates are now supported across multiple modules, enabling consistent lifecycle tracking within Salesforce ALM.

**What’s New**

**Work Item Status Updates Across Modules**\
Work Item status updates are now supported in:

* EZ-Commit (existing support)
* Merge Requests (new UI)
* EZ-Merge (new UI)
* CI Jobs (new UI)

These enhancements enable automatic synchronization of Work Item statuses during key development activities such as commits, merges, and CI pipeline executions, improving traceability and process consistency.

***

## ARM 26.2.1

**Release date:** 5 April 2026

1. **Custom Setting Migration Template – Save Confirmation Pop-up Fix (New UI) \[SupportCase#205885]**\
   Fixed an issue where newly provisioned data values were not displayed in the Save confirmation pop-up while creating or editing a Custom Setting migration template in the New UI. This prevented users from verifying configuration details before saving.\
   This issue was limited to the New UI and did not impact the Old UI.\
   **Impacted Areas:**\
   Environment Provisioning, Custom Setting Migration Template (Save & Edit – New UI)<br>
2. **Quick Deploy Not Enabled for UseSalesforceDefaults – \[Support Case #203174]**\
   Fixed an issue where the Quick Deploy option was not available in CI jobs when using the UseSalesforceDefaults test level, even though it was supported and enabled in the Salesforce Production org.\
   This update ensures ARM behavior aligns with Salesforce by correctly enabling Quick Deploy based on the selected test level.\
   **Impacted Areas:**\
   CI Jobs (Org-to-Org, VC-to-Org Deployments)<br>
3. **CI Job Stuck in In-Progress State Blocking PR Validation Trigger – \[Support Case #201347]**\
   Fixed an issue where CI jobs remained in an In-progress state in the Job History UI even after successful validation. This prevented subsequent CI builds, including PR validation jobs, from triggering automatically.\
   The issue also caused abort actions from the UI to fail. With this fix, CI job statuses are now correctly updated upon completion, ensuring normal job execution flow.\
   **Impacted Areas:**\
   CI Jobs<br>
4. **AI Metadata Components Not Processed in Org-to-Org Deployments – \[Support Case #201393]**\
   Fixed an issue where AI metadata components (GenAiFunction) were not properly processed during Org-to-Org deployments, causing compare operations to hang indefinitely and direct deployments to fail with a “No changes found” message.\
   This update ensures AI metadata components are correctly considered during deployment and comparison workflows, enabling successful execution.\
   **Impacted Areas:**\
   Deployments (Org-to-Org)<br>
5. **Release Label Not Fetching Latest HEAD Revisions – \[Support Case #201799]**\
   Fixed an issue where merged revisions from pull requests were not being fetched during Release Label creation, even though they were present in the remote repository. This led to discrepancies where revisions were visible in EZ-Merge but missing in Release Label selection.\
   This update improves the revision-fetching logic to include all relevant folder-based and merged revisions, ensuring consistency across features.\
   **Impacted Areas:**\
   Release Labels, EZ-Merge, CI Job Configuration, Deployments (Single Revision & Range), nCino Flows<br>
6. **Commit History Date Format Inconsistency – \[Support Case #209987]**\
   Fixed an issue where the commit history date format in the New UI differed from the Old UI. Previously, the New UI displayed dates in DD/MM/YY format, while the Old UI followed MM/DD/YY, leading to inconsistency.\
   This update standardizes the date format in the New UI to match the Old UI for a consistent user experience.\
   **Impacted Areas:**\
   Commit History, Version Control<br>
7. **Save Button Triggering Re-authentication in Salesforce Org Details – \[Support Case #213381]**\
   Fixed an issue where clicking the Save button in the Salesforce Org Detail page incorrectly triggered the re-authentication flow, redirecting users to the Salesforce login page.\
   This update ensures that the Save action only updates org details within the application, while the Re-authenticate action correctly handles the login flow, maintaining clear separation of functionality.\
   **Impacted Areas:**\
   Settings → Salesforce Org<br>
8. **EZ Commit Pagination Infinite Loop in New UI – \[Support Case #213239]**\
   Fixed an issue in the EZ Commit flow where the paginated component list entered an infinite loop when users rapidly navigated between pages after setting a higher pagination limit.\
   This update improves pagination handling to ensure smooth and stable navigation across component lists.\
   **Impacted Areas:**\
   Version Control (EZ Commit), Metadata Selection Pagination (New UI)<br>
9. **Unable to Add Users in New UI Due to Missing Mail Extension – \[Support Case #214523]**\
   Fixed an issue where admins were unable to add new users in the New UI because the mail extension dropdown appeared empty, preventing user creation.\
   This update ensures the default domain is correctly handled and displayed, allowing admins to successfully add users.\
   **Impacted Areas:**\
   Admin → User Management (New UI)

***

## DataLoader Pro 26.2.1

**Release date:** 5 April 2026

**New UI: DataLoader Pro CSV validation incorrect**

Fixed DataLoader Pro in the new UI so invalid CSV input is correctly validated and flagged.

***

## DataLoader 26.2.1

**Release date:** 5 April 2026

**DataLoader Basic job stuck / Salesforce error during extract**

Fixed an issue where DataLoader Basic extract jobs showed a stuck status and unexpected Salesforce errors during execution.

**Fields and query not loading when editing extract job**

Fixed DataLoader extract job editing so fields and the saved query now load correctly.

***

## ARM 26.1.13

**Release date:** 29 March 2026

#### Automatic Dependency Fetch for Data Cloud Data Kits (DX only) - New UI

ARM now automatically retrieves all dependent metadata for a selected Salesforce Data Cloud Data Kit using connected org credentials. This eliminates the need to manually download and upload the package manifest (_package.xml_) during commit or deployment workflows.

This enhancement streamlines the process, reduces manual effort, and minimizes errors.

**Impacted Areas:**\
Data Cloud Deployments, Commit Workflow.

***

#### Environment Provisioning – Post Deployment Behavior Fix - #201758

Fixed issues with the Post Deployment step to ensure templates are included only when explicitly selected.

This update improves usability and ensures more reliable execution of provisioning steps.

**Impacted Areas:**\
Environment Provisioning, Migration Templates

#### CodeScan Baseline Not Applied in EZ Commit – Fix - (#199417,#204388,#204387)

Resolved an issue where the configured CodeScan baseline was not applied during **EZ Commit** or **EZ Merge** operations for mapped Salesforce orgs.

The system now correctly uses the defined baseline for analysis.

**Impacted Areas:**\
EZ Commit, EZ Merge, SCA Module

#### OmniStudio Components Missing in CI Deployments – Fix - #206010

Fixed an issue where OmniStudio components (such as **OmniScript** and **OmniDataTransform**) were excluded from CI deployments when listed under excluded metadata types.

Improved visibility helps identify such configurations and ensures accurate deployments.

**Impacted Areas:**\
CI Jobs, OmniStudio Deployments

#### CI Jobs History – “More Info” Text Selection Fix - #209352

Fixed a regression in the New UI where users were unable to select or copy text from the **More Info** popup in CI Jobs History.

Text selection and copying now work as expected.

**Impacted Areas:**\
CI Jobs History, More Info Popup (New UI)

#### Missing Bot & GenAI Metadata in Deployments – Fix - #209232

Fixed an issue where **GenAI** and **GenAI Planner Bundle** metadata were not included during deployments using Release Labels, even when selected.

Deployments now correctly include all selected metadata components.

**Impacted Areas:**\
Commits, Deployments

#### Assessment Metadata Missing in Release Label Deployments – Fix - #204091

Resolved an issue where **AssessmentQuestionSet** and **AssessmentQuestion** metadata were not included during Release Label deployments.

These components are now properly processed and deployed.

**Impacted Areas:**\
Deployments, CI Jobs

#### LightningTypeBundle Metadata Not Detected in EZ Commit – Fix - #210860

Fixed an issue where **LightningTypeBundle** metadata was not retrieved or displayed in **Review Artifacts** during EZ Commit, resulting in missing diffs.

The system now correctly detects and processes this metadata across workflows.

**Impacted Areas:**\
EZ Commit, EZ Merge, CI Jobs, Deployments

***

## DataLoader Pro 26.1.13

**Release date:** 29 March 2026

**DataLoader Pro - Pagination Issue in DataLoader Pro (New UI)**

Resolved an issue where pagination did not function correctly after fetching objects in DataLoader Pro job configuration. Pagination now works as expected when navigating through master objects.

***

## DataLoader 26.1.13

**Release date:** 29 March 2026

**DataLoader Basic** - **Concurrent Job Validation in Data Loader Basic (New UI)**

Fixed an issue where multiple jobs could be triggered for the same org without proper validation. The system now correctly prevents concurrent job execution and displays an appropriate error message when a job is already in progress.

***

## ARM 26.1.12

**Release date:** 22 March 2026

#### Code Coverage & Test Class Report Structure Enhancement (New Enhancement)

Improved the structure of the **Code Coverage Report CSV** and **Test Class report** so that the test class name is now repeated on every row for each test method. This makes sorting, filtering, and analysis by class and method more reliable, especially for larger orgs.

**Impacted Areas**\
Code Coverage Report CSV\
Test Class Report

***

#### Parallel Processor Support in CI Jobs – New UI

The **Parallel Processor** configuration is now available in the **New UI** for CI Jobs. This feature allows users to configure **GET or POST requests** to be executed before or after a Salesforce deployment as part of the CI job execution.

This capability was previously available in the **Old UI** and has now been integrated into the **New UI** with the same functionality and behavior, ensuring feature parity across both interfaces.

**Impacted Areas**\
CI Jobs – New UI Configuration

***

#### Scratch Org Deployment – Access Token Retrieval Fix

Fixed an issue where **CI Job deployments from a Salesforce Org to a Scratch Org** could fail with a **400 Bad Request error** while attempting to fetch an access token using the stored refresh token. This occurred when the **destination org was registered using Standard authentication and had a different login URL than the source org** (for example, Production/Developer source org and Sandbox destination org).

The token retrieval logic has been updated to correctly handle such scenarios, preventing CI job failures during Scratch Org deployments.

**Impacted Areas**\
CI Jobs – Deploy from Salesforce Org to Scratch Org

***

#### Dev Hub Selection Retention Fix – Create Unlocked Package Version and Install It to Salesforce (New UI)

Fixed an issue in the **New UI** where the selected **Dev Hub** was not retained in the CI Job type **“Create Unlocked Package Version and Install It to Salesforce.”** After saving the job configuration and completing deployment, returning to the **Edit Deployment** screen showed the **Dev Hub** field as empty, even though a value had been previously selected.

The initialization logic has been corrected to ensure the saved **Dev Hub selection is retained and displayed properly** when reopening the job configuration.

**Impacted Areas**\
CI Job → Create Unlocked Package Version and Install It to Salesforce → Deployment Settings → Dev Hub Selection (New UI)

***

#### ContentAsset Handling Fix – Release Label Artifacts

Fixed an issue where **including a ContentAsset modification revision in a Release Label artifact** caused package generation to fail with an error indicating missing source files for the **ContentAsset** type.

The packaging logic has been updated to ensure that when a **ContentAsset** `.meta.xml` **file** is detected, the corresponding **binary asset file** is also included in the generated package if it exists in the repository. This prevents manifest generation failures and ensures ContentAssets are packaged correctly.

**Impacted Areas**\
Release Labels in Version Control (DX and Non-DX)\
Release Label Deployment and Merge (ContentAsset changes)

***

#### CI Job Backup Failure Fix – Unsupported Metadata Type Handling

Fixed an issue where **CI Jobs configured for Backup to Version Control** could fail with the error **“Missing metadata type definition in registry for id 'CustomObjectBinding'.”**

This occurred because Salesforce exposes the **CustomObjectBinding** metadata type during discovery, even though it is not currently supported for retrieval. The system previously attempted to include this metadata in retrieval batches, causing the job to fail.

The metadata type has now been **added to the exclusion map**, preventing retrieval attempts and allowing CI backup jobs to complete successfully.

**Impacted Areas**\
CI Jobs – Backup to Version Control

***

#### 1-Month Data Retention Policy Option

ARM now supports a **1-Month retention policy** to provide greater flexibility in managing system data. Previously, retention policies were limited to **3 months, 6 months, and 12 months**.

With this enhancement, administrators can configure a **30-day retention period**, enabling automatic removal of data older than one month. This helps organizations better manage storage usage, improve system performance, and align with internal compliance or governance requirements.

Existing configurations using **3-month, 6-month, or 12-month** retention policies remain unchanged.

**Impacted Areas**\
Administration → Retention Policy Settings

***

#### Multiple Approver Support for EZ-Merge – New UI

Added support for selecting **multiple approvers in EZ-Merge** within the **New UI**. Previously, users were limited to selecting only a **single approver** when creating a merge request, unlike the Old UI which allowed multiple approvers.

This enhancement restores the ability to **select multiple approvers for merge approvals**, aligning the New UI behavior with the functionality available in the Old UI.

**Impacted Areas**\
EZ-Merge – New UI

***

#### CI Job Configuration Save Fix – Install Package Job (New UI)

Fixed an issue in the **New UI** where configuration changes were not saved correctly for the CI Job type **“Install an Unlocked or Managed Package from a Version Control Branch.”** In some cases, fields such as **Run Apex Compile, Security Type, and Upgrade Type** reverted to different values when switching between the New UI and Old UI.

The issue was caused by values not being properly retained in **disabled fields** during the save operation. This has been corrected to ensure the selected configuration values are saved and displayed accurately.

**Impacted Areas**\
CI Job → Edit Job → Deploy Page (New UI)

***

#### Salesforce Spring ’26 (API 66) Metadata Support

ARM now supports additional metadata types introduced with **Salesforce Spring ’26 (API 66)**. The following metadata types are now supported:

* AffinityScoreDefinition
* CleanDataService
* DuplicateRule
* ExtlClntAppCanvasSettings
* Flow sub-types (FlowSchedule, FlowScreenStyleSetting)
* GiftEntryGridTemplate

**Impacted Areas**\
Version Control\
Deployments\
CI Jobs

***

## DataLoader Pro 26.1.12

**Release date:** 22 March 2026

**Flexible Result File Downloads**\
Users can now download Dataloader Pro job results in their preferred file format, making it easier to consume and share output data. This enhancement allows teams to align exports with their reporting standards or downstream tools without needing manual conversions after download.

**Default Columns in Dataloader UI**\
Default column configurations have been introduced and corrected across Dataloader Basic and Pro screens. Previously, no default view options were applied, forcing users to manually adjust columns each time they accessed a screen. With this fix, users now see a sensible default column set, improving usability and reducing setup time for common workflows.

**Correct Status for Aborted DL Pro Jobs**\
Aborted DL Pro jobs from the old UI now show an accurate status instead of incorrectly appearing as “Failed” in both the old and new interfaces. This fix improves the reliability of job status reporting, enabling teams to distinguish between genuine failures and intentional aborts, and to analyze actual failure trends more accurately.

***

## DataLoader 26.1.12

**Release date:** 22 March 2026

**Accurate Count(id) in DL Basic Extract**\
The Count(id) column now correctly displays record counts in the new UI for DL Basic Extract jobs. Earlier, the column appeared empty in the new UI while still showing values in the old UI, leading to confusion and forcing users to cross-check between interfaces. The fix aligns both UIs so users can confidently rely on the new interface for record counts.

**Accurate Count(id) in DL Basic Extract**\
The Count(id) column now correctly displays record counts in the new UI for DL Basic Extract jobs. Earlier, the column appeared empty in the new UI while still showing values in the old UI, leading to confusion and forcing users to cross-check between interfaces. The fix aligns both UIs so users can confidently rely on the new interface for record counts.

***

## ARM 26.1.11

**Release date:** 15 March 2026

#### Backup to Version Control – Credential Refresh Fix

Fixed an issue in **CI → Jobs → Backup to Version Control** where changing the selected repository or branch did not refresh the associated credentials. The system previously continued using credentials from the initial selection, which could lead to authentication failures or incorrect commit identities. The credential refresh logic has been corrected to ensure the appropriate credentials are loaded whenever the repository or branch selection changes.

**Impacted Areas**\
CI → Jobs → Backup to Version Control

***

#### EZ-Commit – Retrieval Logs Button Fix

Fixed an issue in **Version Control → EZ-Commit (Review Artifact screen)** where the **Retrieval Logs** button became unresponsive after the first click. Users can now open the logs panel multiple times without interruption, ensuring smooth review of retrieval logs during the commit process.

**Impacted Areas**\
EZ-Commit (Version Control) → Retrieval Logs Button

***

#### Mail Extension Placeholder & Validation Fix – New UI

Fixed an issue in the **New UI → My Account → Mail Extensions** where the placeholder text in the **Extension Name field** suggested using an “@” symbol even though the system does not allow it. The placeholder and validation message have been updated to display valid examples and ensure consistency with the accepted input format.

**Impacted Areas**\
New UI → My Account → Mail Extensions

***

#### Env Provisioning – Unsupported Metadata Template Execution Fix

Fixed an issue in **Env Provisioning** where executing the **“DisableTeams” template (Environment Provisioning Unsupported Metadata)** returned a **Succeeded** status, but the changes were not reflected in the target Salesforce Org. The template creation logic has been updated to ensure the configuration is properly processed so that all expected settings are applied after execution.

**Impacted Areas**\
Env Provisioning

***

#### Environment Provisioning History – Pagination Fix

Fixed an issue in the **Environment Provisioning History** page where the grid displayed only **10 records** even when a higher page size was selected. Pagination has been corrected to ensure the grid displays the number of records based on the selected page size.

**Impacted Areas**\
Environment Provisioning History Page

***

#### Environment Provisioning – Duplicate Template Name Validation

Fixed an issue in **New UI → Environment Provisioning → Templates** where the system allowed creation of templates with duplicate names without any validation. A validation check has been added to prevent duplicate template names and ensure users receive an appropriate error message when attempting to create one.

**Impacted Areas**\
Create New Environment Provisioning Template

***

#### #200317 – CI Jobs: Email Notification After Quick Deploy

Enhanced **CI Job notifications** to support sending report emails after **Quick Deploy** execution. Previously, email notifications were sent only after the **Validate** stage. With this update, users will also receive CI Job report emails once the **Quick Deploy** process is completed.

**Impacted Areas**\
CI Jobs with notification enabled and Quick Deploy applicable

***

#### #201002 – Revision Range Deployment Commit Selection Fix

Fixed an issue in **Deployment → Revision Range Deployments** where users were unable to select commits from the **first page of the “To” revision list** during a revision-range deployment. The UI logic has been corrected to allow proper selection of commits from the displayed list.

**Impacted Areas**\
Deployment → Revision Range Deployments

***

#### #198567 – Quick Merge Continue Button Fix (New UI)

Fixed an issue in **New UI → Version Control → Commit History** where the **Continue** button in **Quick Merge** was disabled immediately after performing a new **EZ-Commit**. Users can now proceed with Quick Merge without needing to exit and reopen the page.

**Impacted Areas**\
Version Control → Commit History → Quick Merge

***

#### #202013 – CheckmarxOne Project Creation During EZ-Merge

Resolved an issue where **AutoRABIT EZ-Merge operations with CheckmarxOne SCA validation** created a **new project in CheckmarxOne for every execution**. With the fix, scans executed during EZ-Merge will use a **single common project** instead of creating multiple projects.

To apply this behavior, enable the feature flag **ENABLE\_CHECKMARK\_COMMON\_PROJECT\_EZMERGE**, which ensures all EZ-Merge scans are executed under the project **“AR-Merge.”**

**Impacted Areas**\
EZ-Merge with CheckmarxOne SCA Validation

***

#### #203270 – CI Job Validate Only Execution Fix

Fixed an issue in **CI Jobs** where a queued job triggered with the **Validate Only** option executed as a **regular deployment**instead of validation. The issue occurred when multiple jobs were triggered and one entered the queue. The logic has been corrected to ensure queued jobs retain the **Validate Only** configuration and execute accordingly.

**Impacted Areas**\
CI Jobs with Deployment (Validate Only and Real Deployment) option

***

#### GitHub OAuth Authentication Support for Repository Integration (New UI)

Introduced OAuth-based authentication support for GitHub repository integration in ARM, alongside the existing Personal Access Token (PAT) method. Users can now select OAuth during repository registration, authorize access via GitHub, and securely connect repositories without manually managing tokens.

> **Note:** This feature is currently available only in the New UI.

For step-by-step guidance, refer to the documentation:<br>

[https://knowledgebase.autorabit.com/product-guides/arm-1/arm-features/version-control/introduction-to-version-control/oauth-support-for-github](https://knowledgebase.autorabit.com/product-guides/arm-1/arm-features/version-control/introduction-to-version-control/oauth-support-for-github)

**Impacted Areas:**\
Version Control → Repository Registration (GitHub OAuth)

***

## DataLoader Pro 26.1.11

**Release date:** 15 March 2026

**DL Pro – Corrected Record Count Display for Objects with Similar Names**

An issue was resolved where the **success count and error count** were displayed incorrectly in the **DL Pro results table** when multiple objects had the same name but different prefixes. The system now correctly distinguishes between such objects, ensuring that **success, error, and extracted record counts** are displayed accurately in the DataLoader parent and child relations result table.

***

## DataLoader 26.1.11

**Release date:** 15 March 2026

**Deployment from Deployment History Fix**

An issue was resolved where deploying a dataset directly from the **Deployment History** screen resulted in the error _“Unable to fetch feature deployment iteration objects.”_ This has been fixed, and datasets can now be deployed successfully from the **Deployment History** view as expected.

**Relational Compare Fix in Deploy using Template**

An issue was resolved where performing a **relational compare** during **Deploy using Template** failed with the error _“Cannot retrieve data from Salesforce with the unique identifier.”_ This occurred when parent records were not fetched during the relational compare process. The issue has been fixed, and relational compare now retrieves data correctly and proceeds without errors.

**Aggregate Query Handling Improvement**

An issue was addressed in **DataLoader** where running aggregate SOQL queries resulted in the error _“Field must be grouped or aggregated.”_ Query validation and extract operations have been improved to correctly support relational field extraction when using **GROUP BY** and **ORDER BY** clauses, ensuring aggregate queries execute successfully.

***

## ARM 26.1.10

**Release date:** 8 March 2026

#### RecordType Picklist Values Detection Fix #190557

Resolved an issue where newly added `<picklistValues>` in **RecordType metadata** were not detected during **CI Job runs** or **Single Revision deployments** when the file contained a `<description>` node. The delta generation logic has been updated to ensure picklist value changes are correctly identified and included in deployment packages.

**Impacted Areas**\
Deployments, CI Jobs

***

## DataLoader Pro 26.1.10

**Release date:** 8 March 2026

#### Processing Rule Migration – Parent-Child Relationship Fix

Resolved an issue where **Processing Rule child records were not created during sandbox migration**, causing all rules to be imported as parent records.

The migration logic has been updated to correctly handle **self-referential parent-child relationships**, ensuring that both parent and associated child rules are migrated as expected.

***

## ARM 26.1.9

**Release date:** 1 March 2026

This release includes usability improvements, UI consistency enhancements, deployment fixes, and expanded authentication support.

#### Merge Request – Delete Feature Branch Behavior Improvement

We’ve improved the behavior of the **“Delete Feature Branch”** option in Merge Requests to ensure a smoother and more predictable user experience.

#### What’s Improved

* The **Delete Feature Branch** button is automatically hidden after commit when _“Delete source branch”_ is selected.
* The button remains visible if the option is not selected.
* The button is temporarily disabled while deletion is in progress to prevent duplicate actions.

This enhancement prevents accidental multiple deletions and improves workflow clarity.

#### Clear AutorabitExtId – Status & Log Visibility Fix

Resolved icon visibility issues during the **Clear AutorabitExtId** operation in both Old UI and New UI.

### Enhancements

* Status and Log icons no longer disappear during or after execution.
* Status now correctly updates to **Success** or **Failed** upon completion.
* Log access remains available after execution.
* In the New UI, the **Live Status Log** icon is visible during execution.

This ensures better execution tracking and improved transparency.

#### Static Resource Deletion Fix – CI Deployment

Addressed a CI deployment issue related to incomplete Static Resource deletions.

### Enhancements

* Static Resources are now fully removed during deletion.
* Prevents deployment errors caused by residual metadata.
* Ensures accurate manifest generation in CI jobs.

This improves deployment reliability and consistency.

#### Search Functionality Enhancement – Metadata Filters

Search functionality has been improved and aligned across Old UI and New UI.

#### Search Now Supports Filtering By:

* Metadata Member Name
* Modified By
* Modified Date

This resolves previous inconsistencies and ensures consistent filtering behavior across interfaces.

#### JIRA OAuth Redirection – 413 Error Fix

Resolved a **413 – Request Entity Too Large** error occurring during JIRA OAuth registration in the New UI.

OAuth registration now works seamlessly in both Old UI and New UI.

#### Salesforce Org Registration via OAuth – External Client App (ECA)

ARM now supports OAuth via External Client App (ECA) as a modern Salesforce authentication method.

#### What’s New

* New authentication option: OAuth via External Client App
* Secure OAuth authorization
* Encrypted token storage
* Token lifecycle management
* Re-authentication support with editable **Consumer ID** and **Consumer Key**
* Please use the link below for Step-by-Step guidance
* [https://knowledgebase.autorabit.com/product-guides/arm/registration/salesforce-org/register-salesforce-org-using-oauth-via-external-client-app-eca](https://knowledgebase.autorabit.com/product-guides/arm/registration/salesforce-org/register-salesforce-org-using-oauth-via-external-client-app-eca)

#### Migration Support

Existing Salesforce orgs using Standard or Connected App OAuth can migrate to ECA without:

* Creating a new org entry
* Losing pipelines, jobs, or configurations
* Affecting existing mappings

The authentication type and connection status update automatically upon successful migration.

This enhancement strengthens security and aligns with modern Salesforce authentication standards.

#### Salesforce Org Visibility After Permission Update (New UI)

Fixed an issue where updating User Permissions in the New UI caused the associated Salesforce Org to disappear from **My Profile → My Salesforce Orgs**.

The save logic has been corrected to ensure the Org association remains intact after permission updates.

***

## DataLoader Pro 26.1.9

**Release date:** 1 March 2026

#### Hierarchical Object Handling – Parent Resolution Consistency

Enhanced object hierarchy handling to ensure consistent behavior between job configuration and execution.

Previously, in cases where an object (e.g., **Loan**) functioned both as a child (in the UI) and as a parent (in the hierarchy), additional parent objects were fetched during execution even if they were not selected during job creation.

With this fix, only the objects selected during configuration will be processed during execution, unless mandatory parent dependencies are explicitly required.

***

## ARM 26.1.8

**Release date:** 22 February 2026

#### Test Mapping Management – Bulk Import/Export (New UI)

Enhanced Test Mapping management is now available in the new UI to simplify maintenance and reduce unnecessary test executions.

Users can now download existing test mappings, edit them offline, and re-upload via CSV for bulk updates. The uploaded file fully replaces the existing mapping set after confirmation. System validations ensure correct file format and structure before processing.

A backup of the previous file is automatically maintained (one version at a time) and can be downloaded if needed. The UI also displays last updated date and updated by details, with changes tracked in back-end tables.

**Note:** Only three columns are supported in import: Sno, Apex Test Class, and Apex Class/Trigger.

**Impacted Areas (DEV)**\
CI Jobs – Test Mapping Configuration (New UI)

**Functional Impact Areas (QA)**\
CI/CD – Run Tests Based on Changes\
Test Mapping Management (New UI Only)\*\*

#### Rollback Log – Org Name Display Fix

Fixed an issue where the **Org Name** was displayed as `null` on the Rollback Log page after executing a CI Job with rollback enabled.

The internal Org Name value was not populated during rollback execution, resulting in unclear log entries. Logging logic has been corrected to prevent null internal values from being displayed.

Additionally, unnecessary fields (`constructiveChanges`, `destructiveChangesPre`, `destructiveChangesPost`, `destructiveChanges`) were removed from rollback logging to avoid misleading entries.

**Impacted Areas (DEV)**\
Rollback Log Page

**Functional Impact Areas (QA)**\
CI Rollback

#### CI Job History – Pagination Missing for Sub-users

Fixed an issue where **Sub-users** could not see pagination controls on the **CI Job History** page. As a result, only the first **25** job records were shown and users could not navigate to additional history entries.

Sub-users can now view pagination (Next/Previous/page numbers) and access all available CI Job History records.

#### Sync Branch – Unregister Button Visibility Fix

Fixed a UI issue in the **Sync Branch** pop-up where the **Unregister** button was not visible when a large number of branches (100+) were listed. The modal did not provide scrolling, preventing users from accessing the action button.

A scrollable container has now been added to the branch list to ensure proper responsiveness. The Unregister button remains accessible regardless of the number of branches displayed or screen resolution.

**Impacted Areas (DEV)**\
Sync Branches Popup

**Functional Impact Areas (QA)**\
Sync Branches Popup

#### Report Deployment – Package Structure Fix- #193182

Fixed an issue where Report deployments were failing with the error:\
_“An object '\<reportfolder/reportname>' of type Report was named in package.xml, but was not found in zipped directory.”_

The failure occurred due to additional child folder entries being incorrectly added to the generated `package.xml` during deployment. Package-generation logic has been corrected to include only the required Report folders and Report components, preventing mismatches between the package.xml and the zipped directory.

**Impacted Areas (DEV)**\
Deployments, CI Jobs (Org to Org, SCM Repo to Org), Commits including Reports

**Functional Impact Areas (QA)**\
Org to Org Deployment\
CI – Salesforce to Salesforce Deployment\
Repo to Org Deployment

#### ALM Integration (New UI) – Work Items Not Displaying - #198093

Fixed an issue where work items were not displayed in the **ALM Integration (New UI)** for certain projects and sprint selections. The issue occurred due to the request payload using the project/sprint key instead of the required ID, resulting in empty responses.

The request handling has been updated to use the correct ID parameter, ensuring work items load properly for the selected project and sprint.

**Impacted Areas (DEV)**\
EZ-Merge – ALM Integration

**Functional Impact Areas (QA)**\
EZ-Merge – ALM Work Items (New UI)\*\*

#### Pagination Count & Record Display Fix

Fixed an issue where changing the pagination dropdown (e.g., 10 to 20 or 50 records) did not update the displayed results on the **CI Job History and Details** pages. The back-end logic has been corrected to properly apply the selected page size.

Also resolved pagination count mismatches observed in the following modules:

* Credential Page
* Commit History
* Branching Baseline
* CI Job Details

Pagination now correctly reflects the selected page size and displays accurate record counts across affected screens.

**Impacted Areas (DEV)**\
CI Job Details Page

**Functional Impact Areas (QA)**\
CI Job History and Related Modules

#### Default Apex Test Cases – Success Message Added

Fixed an issue where no confirmation message was shown after successfully downloading the **Default Apex Test Cases** file.

A success toast notification is now displayed once the export action completes, providing clear confirmation to the user.

**Impacted Areas (DEV)**\
Salesforce Org – Export (Default Apex Test Cases)

**Functional Impact Areas (QA)**\
UI/UX Validation – Toast Notifications & Front-End Response Handling

***

## ARM 26.1.7

**Release date:** 15 February 2026

#### Internal Cases

#### Smart Commit Pattern & Webhook Selection Not Persisting

Fixed an issue where the selected Smart Commit pattern and enabled Webhook settings under ALM Management were getting cleared after saving the Integration configuration.

The issue was caused by null values overwriting existing records in the database during update operations. The update logic has been modified to prevent null fields from overriding saved configurations, ensuring selections are retained correctly.

**Impacted Areas:** ALM Configuration Updation

#### Default Branch Not Updated After Deletion via Sync Branches

Fixed an issue where ARM did not automatically assign a new default branch after the existing default branch was deleted using the **Sync Branches** operation.

When the default branch was removed, the system failed to promote the last-used branch as the new default. The logic has been enhanced to detect deletion of the default branch and automatically update the last-used branch as the new default.

The implementation introduces a streamlined default-branch update flow (without unnecessary workspace creation) and consolidates common logic to avoid duplication.

**Impacted Areas:**\
Branch Management (Sync Branches), Branch Creation, Registration, Deletion, and Updation

#### Default Branch Not Reflected in UI After Sync (New UI)

Fixed an issue in the New UI where, after deleting the current default branch via the **Sync Branches** operation, the updated default branch was not immediately reflected in the UI. The system required a full page refresh for the new default branch to appear correctly.

The backend correctly promoted the next available branch as the default; however, the UI state was not refreshed automatically. The flow has been updated to call the repository details API after sync, ensuring the updated default branch is reflected instantly without requiring a manual refresh.

**Impacted Areas:**\
Sync Branches in VC Repositories

#### Time Zone Discrepancy in Default Date Range (New UI)

Fixed an issue in the New UI where the default calendar date range was calculated using the system time zone instead of the time zone configured in the user’s profile. This resulted in incorrect date ranges and missing recent entries across history-related screens.

The logic has been updated to apply the user-specific time zone when determining the default date range, aligning the New UI behavior with the Old UI.

**Impacted Areas:**\
Default date range handling in CI Jobs, Deployments, Dashboards, and Analytics

#### Repository Search Not Updating Branch Details Panel (New UI)

Fixed an issue where searching for a repository on the **Repositories** screen filtered the list correctly but did not update the right-hand **Branches** detail panel. The previously selected repository’s branch data remained visible, and the newly searched repository could not be selected to load its details.

The behavior has been corrected to reset the detail view after search and default to the first tab selection, ensuring that users can select a searched repository and immediately view the corresponding Branches data.

**Impacted Areas:**\
Search functionality in VC Repositories

#### Support Cases:

**Support Case: #186557**

#### Sandbox Mapping Failure in My Salesforce Orgs

Fixed an issue where mapping a specific sandbox under **Profile → My Salesforce Orgs** resulted in an error, even after re-registering the sandbox.

The issue was caused by a SOQL query length limit being exceeded (100,000 character limit) while retrieving Salesforce users for sandboxes with large user datasets.

The logic in `getSfUsers` has been enhanced to partition large SOQL queries into manageable chunks, ensuring successful user retrieval and sandbox mapping without errors.

**Impacted Areas:**\
Profile → My Salesforce Orgs (Sandbox User Mapping)\
Salesforce Integration – User Retrieval

**Support Case: #174294**

#### Reports with Subfolders Not Recognized in EZ Commit

Fixed an issue where Reports containing subfolders were not retrieved in **EZ Commit** when uploading a `package.xml`, although the same worked correctly in the Deployment module.

Enhanced metadata handling to correctly process members with subfolder paths ("/"), ensuring proper retrieval and commit of Report, Document, and EmailTemplate metadata in both DX and non-DX modes.

**Impacted Areas:** EZ Commit (Report, Document, EmailTemplate metadata – DX & Non-DX)

**Support Case: #186894**

#### Workflow Deletion – Destructive Merge Validation Failure

Fixed an issue where **Merge Validation** failed for revisions containing only destructive metadata (e.g., deleted Workflow components) when **Run Destructive = Enabled** and **Type = Post**.

Previously, the system generated the destructive XML only if at least one non-destructive component was present. As a result, revisions with only destructive members produced an empty `package.xml`, causing validation failure.

The logic has been updated to always process destructive components and generate the destructive XML package correctly, even when no non-destructive components are included.

**Impacted Areas:** EZ-Merge (Pre-Validation)

**Support Case: #189316**

#### Incorrect Storage Display in Super Admin Workspace Management

Fixed a UI issue where increasing workspace storage from the **Super Admin** account did not correctly update the displayed used and remaining storage values. The discrepancy was visible only in the Super Admin view, while registered user accounts displayed accurate values.

The calculation logic for available storage has been corrected in the Super Admin → Workspace Management UI to ensure accurate storage metrics are shown.

**Impacted Areas :** Super Admin → Workspace Management

**Support Case: #177966**

**CI Jobs – Parallel Processor Endpoint Handling**

Enhanced Parallel Processor configuration to support scenarios where the target API does not accept the default `/version/parallelexec` suffix appended at runtime.

A new internal flag (`AR_37880_PARALLEL_EXEC_ENDPOINT_IGNORE_LAST_SEGMENT`) allows trimming of the auto-appended version and `parallelexec` segments, enabling compatibility with custom API endpoint structures.

**Impacted Areas:** CI Jobs – Parallel Processor

***

## ARM 26.1.6

**Release date:** 8 February 2026

\
**Support Ticket: #186267**

**Reports – Code Coverage**

Fixed an issue where recent Salesforce Tooling API changes could result in inconsistent code coverage data, leading to failures during Code Coverage report generation.

The SOQL query used to retrieve coverage data has been updated, and additional validations have been added before processing the queried data to prevent unexpected errors and ensure reports run reliably.

**Impacted Areas:** Reports – Code Coverage

**Support Ticket: #187473**

**CI Job History**

Fixed an issue where changing the page size after applying a group filter could display CI jobs unrelated to the selected group.

The filtering logic has been improved to ensure group and other applied filters are retained correctly when the page size is changed, providing consistent and accurate CI job history results.

**Impacted Areas:** CI Job Results, CI Job History Page

***

## DataLoader Pro 26.1.6

**Release date:** 8 February 2026

#### Improved Filtered Data Migration

Resolved an issue where data migrations could fail when filters were applied to master objects. The system now ensures that all required related records are included automatically, preventing migration failures due to missing references.

#### Selective Deployment – Improved Log Visibility

Fixed an issue where data retrieval logs were not visible during selective deployments. Logs are now displayed correctly and only when applicable, providing clearer visibility into deployment progress.

***

## ARM 26.1.5

**Release date:** 1 February 2026

**Refreshed UI**\
\
The refreshed ARM UI is now available to all customers on shared instances.

Customers on shared instances can access the refreshed UI immediately and switch between the existing UI and the refreshed UI at any time using the in-app toggle. Switching does not impact configuration, data, or any in-progress work.

For customers on dedicated instances, the refreshed UI can be enabled on request. Please contact AutoRABIT Support or your Customer Success Manager to schedule the upgrade.\
\
**Support Case: #182599**

**CI Job Not Updating Branch After Multiple Builds**

Fixed an issue where CI jobs continued to run successfully but stopped updating the target branch after multiple builds. The backend logic has been updated to correctly detect metadata changes and commit them to the branch, ensuring the repository stays in sync with the latest successful CI job execution.

This fix applies to CI jobs regardless of whether **“Check-out with user credentials and commit changes with the actual modified user credentials”** is enabled or disabled.

**Impacted Area:** Version Control → CI Jobs

**Support Case: #184383**

**Admin Visibility of DevHub-Enabled Salesforce Orgs**

Fixed an issue where Salesforce orgs registered with **DevHub enabled** were visible in **Admin → Salesforce Org Management** but not shown under **My Profile → My Salesforce Orgs** for other Admin users. Backend logic has been corrected to ensure that any org present in Salesforce Org Management is also visible in My Salesforce Orgs for **all Admin users**, regardless of DevHub configuration.

**Impacted Area:**\
Admin → Salesforce Org Management\
Profile → My Salesforce Orgs

***

## ARM 26.1.4

**Release date:** 25 January 2026\
\
**Refreshed UI – Phase 2 – Europe / Canada / Middle East Region**\
The refreshed ARM UI is now available to customers in the APAC region as part of a phased, region-based rollout. This update refreshes the UI layout only, with no changes to functionality or core workflows. Some UI elements have been repositioned to improve usability and consistency.

Customers can switch between the existing UI and the refreshed UI at any time using the provided toggle. No configuration, data, or in-progress work is lost when switching between experiences.

Availability will expand to additional regions in upcoming releases.\
\
**Support Case: 160127 :** Pagination added for Single Revision deployments\
The Single Revision deployment page could become unresponsive when handling a large number of revisions on a branch. Pagination has been introduced in the UI to efficiently manage large revision lists and prevent page freezes during deployments across CI Jobs and Deployments modules.\
\
**Support Case: 177903:** EZ-Merge reverse sync conflict resolution loop\
When performing a reverse sync using Entire Branch EZ-Merge with the conflict resolution strategy set to Source changes, AutoRABIT continued to prompt for manual conflict resolution and surfaced new conflicts repeatedly. This issue has been fixed to ensure conflicts are automatically resolved using source branch changes as expected, allowing the operation to complete successfully.\
\
**Support Case: 180026:** CI Job deployment fails with “no local changes to deploy”\
CI Jobs were unable to correctly determine whether a Matching Rule was installed or org-created because the NamespacePrefix was not being evaluated. The CI Jobs module has been updated to check NamespacePrefix and apply the same installed versus unmanaged filtering logic used in the Deployments module.\
\
**Support Case: 173748:** Branching Baseline status mismatch between UI and backend\
In Branching Baseline, the UI logs showed the process as completed while the backend status was failed, leading to confusing and unclear logs. This has been fixed to correctly surface backend failures in the UI and display clear error information.

***

## DataLoader Pro 26.1.4

**Release date:** 25 January 2026

#### DataLoader Pro – FeedItem & ContentDocumentLink Status Handling

Improved DataLoader Pro job execution for Account migrations by correctly handling field mappings for objects processed via **Bulk API v1**, ensuring accurate status reporting for related objects such as **FeedItem** and **ContentDocumentLink**.

#### DataLoader Pro – Parent Record Handling with Filters

Enhanced DataLoader Pro data retrieval logic to ensure that when filters are applied, **all related parent records (including self-referenced and multi-level parents)** are automatically identified and migrated up to the top level, preventing partial data migration when filters are used.

#### DataLoader Pro – Batch Size Handling for Screen Section Objects

Fixed an issue where DataLoader Pro jobs completed with a “No Records” status when a batch size was specified for Screen Section objects by improving handling of recursive processing scenarios.

***

## DataLoader 26.1.4

**Release date:** 25 January 2026

#### DataLoader Extract – Limit Not Applied

Fixed an issue where the **Limit** specified in the Extract Job configuration pop-up was not being honored during execution, causing all records to be extracted instead of the defined subset.

#### DataLoader – Insert Operation Stability

Fixed an issue where DataLoader insert jobs failed without producing success or error records by handling duplicate column generation during CSV preparation for lookup-mapped fields.

***

## ARM 26.1.3

**Release date:** 18 January 2026

**Refreshed UI – APAC only**\
The refreshed ARM UI is now available to customers in the APAC region as part of a phased, region-based rollout. This update refreshes the UI layout only, with no changes to functionality or core workflows. Some UI elements have been repositioned to improve usability and consistency.

Customers can switch between the existing UI and the refreshed UI at any time using the provided toggle. No configuration, data, or in-progress work is lost when switching between experiences.

Availability will expand to additional regions in upcoming releases.\
\
\
**Support Case #178052 – Unable to View Compare Changes**\
Fixed an issue in **EZ-Commit** where users could not view **Compare Changes** on the review page during diff generation, resulting in an error.

A new backend API now clears any stuck _live status_ key from in-memory storage, preventing failures in the compare/diff flow.

**Impacted Area:** Version Control → EZ-Commit (Review → Compare Changes / Diff Generation)

**Support Case #175864 – Skip Org Mappings Missing During Role Creation**\
Fixed an issue where the **Skip Org Mappings** option was not visible during role creation or editing, even when it was expected to be configurable.

The visibility condition has been corrected to ensure the option is displayed appropriately based on configuration and not incorrectly hidden at the org level.

**Impacted Area:** Admin → Roles (Create / Edit Roles)

**Internal Case – Workspace Limit Error During Pre-validation Commit**\
Fixed an issue where **Pre-validation commits** in the ARM–SIT integration branch failed during the **Delta** step due to a workspace limit error.

Backend logic has been updated to avoid unnecessary workspace creation, allowing the pre-validation commit to complete successfully.

**Impacted Areas:**

* Version Control → EZ-Commits
* Version Control → Merges

***

## DataLoader Pro 26.1.3

**Release date:** 18 January 2026

#### DataLoader - Validation and Workflow Rules Visibility Fix

Resolved an issue where **Validation Rules and Workflow Rules** were not displayed in the Data Loader job pop-up when disabled during Insert, Update, or Upsert operations.

#### DataLoader - Test Environment Dropdown Fix

Fixed an issue where the **“All Groups”** dropdown remained disabled after creating a Data Loader job in the Test environment and required a manual page refresh. The dropdown is now enabled immediately, improving usability.

#### DataLoader Pro - Custom Mapping Fix

Resolved an issue where **Data Loader Pro jobs** failed when custom object mappings were selected. The issue has been fixed to ensure successful job execution with custom mappings.

#### DataLoader Pro - Group Job Clone Filter Restoration Fix

Resolved an issue where **object filters were not restored when cloning group jobs** in Data Loader Pro. Filters are now correctly retained and displayed after cloning.

#### DataLoader Pro - Upsert Fix for Knowledge Objects

Resolved an issue where **Data Loader Pro upsert jobs** processed zero records despite valid source data being present. The issue was fixed by correctly handling **external ID fields for Knowledge (KAV) objects**.

#### DataLoader Pro - Skip Object Selection UI Fix

Resolved an issue where the **Skip** checkbox was not reflected in the UI after an ancestor object was skipped. The selection state is now correctly saved and displayed.

***

## ARM 26.1.2

**Release date:** 11 January 2026

**Internal Case**\
An issue where adding a user to a team completed user creation but returned an API 404 error has been resolved. The user creation process now completes successfully without errors.

_Impacted Area:_\
Admin → Subscriptions → Team User Management

**Support Case: #173910**

Single Revision Merge now validates that the selected revision belongs to the chosen source branch. If a revision from a different branch is entered, the merge is blocked with a clear validation message.

_Impacted Area:_\
Version Control → EZ-Merge (Single Revision)

***

## ARM 26.1.1

**Release date:** 4 January 2026

**Support Case: #160652**

**Improved handling of Record Type picklist values in CI delta jobs:** CI jobs now more accurately process Record Type changes when delta is enabled. If picklist values are added or removed, only the actual differences are included in the build as expected. If a Record Type change does not involve picklist values (for example, updating only the description), the generated build file excludes picklist value tags. This prevents unintended dependency issues and ensures existing picklist values in the target org are not accidentally overwritten during deployment.

Impacted Areas: Commits, CI job and Deployments.

**Support Case: #173939**

**Improved commit stability during concurrent approvals:** Commits no longer fail when reviewers approve multiple commits at the same time. The commit processing logic has been updated to correctly handle queued commits, preventing unnecessary failures and eliminating the need for developers to recommit their changes when approvals occur concurrently.

Impacted Areas: Commits

**Support Case: #174471**

**Fixed deployment failures when using “Ignore missing visibility settings”:** Deployments using the _Ignore missing visibility settings_ option now work correctly for single-revision delta deployments. An issue where Profile metadata was not fully packaged—resulting in truncated files and deployment failures—has been resolved by improving the file copying mechanism used during deployment processing. This ensures Profile metadata is included correctly and deployments behave consistently with CI jobs.

Impacted Areas: Deployments

***
