# nCino Release Notes 26.0

{% @mailchimp/mailchimpSubscribe cta="Sign up to receive nCino release updates!" listId="a085e26e7e" %}

## nCino Release - 26.4.12

**Release date:** 20 December 2026

#### Multiple-Template Deployment from a Single Revision

nCino deployments and CI Jobs using a Version Control revision containing multiple templates now load the template configuration and External ID details correctly. This prevents null External ID errors and allows all templates in the selected revision to be deployed successfully.

#### Deployment Initialization Logs for Multiple Features

The **Deployment Initialization** logs are now available when an nCino Feature Deployment contains multiple features. The log viewer no longer displays the **Log does not exist** message for this deployment step.

#### Correct Rollback Validation Message

When a rollback is blocked because another deployment to the destination org is awaiting approval, the application now displays a rollback-specific message. The notification no longer incorrectly refers to the attempted operation as a redeployment.

#### Version-Based Data Selection for Entire-Branch CI Jobs

nCino CI Jobs using the **Entire Branch** fetch type now retrieve template data from the latest commit where the corresponding `version.json` file was updated. Data-only changes committed after that point are not included until the template version file is updated, keeping the deployment aligned with the selected template version.

## nCino Release - 26.4.11

**Release date:** 13 December 2026

#### Reliable CI Jobs Triggered by Commits

nCino CI Jobs configured with **Trigger build on commit** now complete their Build, Deploy, and Commit stages successfully when triggered by an upstream commit. Build data access was corrected to prevent empty files, commit errors, and jobs becoming stuck in the Commit state.

#### Correct Loading Behavior on the Compare Screen

The nCino Compare screen now displays the appropriate content when switching between objects before initiating the comparison. This removes the continuous skeleton-loading behavior from selective deployment and selective comparison workflows.

#### Enhanced nCino Compare Workflow

The nCino Compare workflow now provides searchable **Destination Org**, **Repository**, and **Branch** selections while retaining values when switching between Salesforce and Version Control destinations. Staging iterations also display confirmation messages for destination changes, and **Select All** correctly selects records across pages.

#### Object Summary Available in the Existing Interface

Object summary details now load correctly when an object is selected from an nCino Feature Deployment iteration in the existing interface. This resolves the **Object summary is not available** error and allows the object details to be reviewed.

#### External ID Support for Custom Objects During Compare

The nCino Compare operation now recognizes custom External ID fields for objects without a default External ID or Lookup Key, including objects with an auto-number **Name** field. The available custom External ID can be selected as the **Unique ID** without encountering an HTTP 400 error.

#### Clone Feature Templates with 32-Character Names

Feature templates with names containing up to 32 characters can now be cloned or used to create a version without an incorrect validation message. The correction applies to Community and Standard Templates in the existing and new interfaces.

#### Recognize ID Columns in UTF-8 CSV Files

Data Loader now recognizes the `Id` column in CSV files saved as UTF-8 with a Byte Order Mark. These files can be used successfully with Single Data Loader Insert, Update, Upsert, and Delete operations, while CSV files without a Byte Order Mark continue to work as before.

#### Feature Template Creation with Pricebook Objects

nCino Feature Templates containing **PricebookEntry** and **Pricebook2** records can now be created successfully. The generated Pricebook2 query no longer includes the **IsStandard** field twice, preventing the related `INVALID_FIELD` error during data retrieval.

## nCino Release - 26.4.10

**Release date:** 06 December 2026

#### Download Available Record Details for Staging Iterations <a href="#download-available-record-details-for-staging-iterations" id="download-available-record-details-for-staging-iterations"></a>

The **Available Count** download option in staging iteration **Feature Details** now downloads the selected object’s record details successfully. This resolves the **File not found** error encountered in both the existing and new nCino interfaces.

#### Preserve Object Selections When Showing All Objects <a href="#preserve-object-selections-when-showing-all-objects" id="preserve-object-selections-when-showing-all-objects"></a>

In the existing **Feature Management** interface, selecting **Show All Objects** during template creation no longer clears previously selected objects. The option now displays all available objects while preserving the selections in the right pane.

#### Reliable Selective Redeployment After Approval <a href="#reliable-selective-redeployment-after-approval" id="reliable-selective-redeployment-after-approval"></a>

Selective deployment iterations can now be redeployed successfully after completing the configured approval process. The deployment retrieves the selected records from the correct location after approval, preventing failures caused by missing iteration data.

***

## nCino Release - 26.4.9

**Release date:** 29 November 2026

#### Preserve nCino RBC Lookup Relationships During Deployment

nCino Record-Based Configuration deployments now preserve lookup relationships when the referenced parent record already exists in the destination org but is not included in the deployment dataset. The enhancement applies to deployments sourced from Version Control and Salesforce orgs, reducing unintended blank lookup values and post-deployment corrections.

#### Reliable Feature Deployments for Auto-Number Name Fields

Feature deployments no longer use the Salesforce `Name` field as the default lookup field when it is configured as an auto-number field. This prevents deployment failures for custom objects without a configured default lookup key.

#### Updated External ID Mappings During Redeployment

Redeployments now use the newly selected External ID mappings instead of retaining mappings from the previous deployment. Feature Deployments and CI Jobs also support ID-to-ID mappings without encountering the related SOQL query error.

***

## nCino Release - 26.4.8

**Release date:** 22 November 2026

#### Clear Reporting for Files Exceeding the Supported Size Limit <a href="#id-1.-clear-reporting-for-files-exceeding-the-supported-size-limit" id="id-1.-clear-reporting-for-files-exceeding-the-supported-size-limit"></a>

Attachments and Lightning Files that exceed the supported binary size limit are now reported clearly in Feature Details and execution logs instead of being silently skipped. Deployment counts now reconcile retrieved, successful, and failed or skipped files across nCino Feature Deployments and CI Jobs.

#### Reliable Attachment Cleanup During Redeployment and Rollback <a href="#id-2.-reliable-attachment-cleanup-during-redeployment-and-rollback" id="id-2.-reliable-attachment-cleanup-during-redeployment-and-rollback"></a>

Resolved an issue where some attachments remained in the destination org when more than 200 records required deletion. Redeployment and rollback operations now process the complete attachment set and report accurate deletion statuses, counts, and error details.

#### Accurate Deployment of Selectively Committed Records <a href="#id-3.-accurate-deployment-of-selectively-committed-records" id="id-3.-accurate-deployment-of-selectively-committed-records"></a>

Resolved an issue where deploying a selective-commit iteration retrieved and deployed the complete dataset. The deployment now includes only the selected objects and records, together with the related records included during the selective commit. The correction applies to both existing and new interfaces.

#### Reliable Query Processing for Long External ID Fields <a href="#id-4.-reliable-query-processing-for-long-external-id-fields" id="id-4.-reliable-query-processing-for-long-external-id-fields"></a>

Enhanced query preparation and execution for External ID fields with longer names and large query structures. This prevents malformed-query failures during destination backup and deployment processing across nCino Feature Deployments, CI Jobs, Data Loader Basic, and Data Loader Pro.

#### Additional Options in nCino Template Creation <a href="#id-5.-additional-options-in-ncino-template-creation" id="id-5.-additional-options-in-ncino-template-creation"></a>

Additional supported templates are now available in the nCino **Template Creation** screen. The new options follow the existing configuration, validation, saving, and listing workflows, while previously created templates and configurations remain unaffected.

***

## nCino Release - 26.4.7

**Release date:** 15 November 2026

#### Complete Standard and Community Version Visibility <a href="#id-1.-complete-standard-and-community-version-visibility" id="id-1.-complete-standard-and-community-version-visibility"></a>

For nCino Partners, features containing Standard or Community versions now appear correctly under the **All**, **Standard**, and **Community** filters. Opening a feature displays all its Standard and Community versions regardless of the selected listing filter. In the new interface, **Associated Partner** is renamed to **Type**.

#### Lightning Files Support for nCino Template Deployment <a href="#id-3.-lightning-files-support-for-ncino-template-deployment" id="id-3.-lightning-files-support-for-ncino-template-deployment"></a>

nCino Template deployments now support Lightning Files through `ContentDocument`, `ContentVersion`, and `ContentDocumentLink`, alongside existing Classic Attachments. **Files** and **Attachments** can be included independently, together, or excluded from the configuration. The enhancement applies to new templates and applicable version-creation, cloning, and reuse workflows.

<figure><img src="../../../.gitbook/assets/2 (6).png" alt=""><figcaption></figcaption></figure>

***

## nCino Release - 26.4.6

**Release date:** 8 November 2026

#### Sorting for nCino Features and Versions

Added sorting controls for nCino feature and version lists across CI Jobs and Feature Deployment workflows. Lists can be sorted by creation date and, where supported, alphabetically. Sorting is applied immediately while preserving searches, selections, and source configuration.

***

## nCino Release - 26.4.5

**Release date:** 1 November 2026

#### Consistent Multi-Level Approvals for nCino CI Job Operations

Multi-level approval controls now apply consistently to nCino CI Job builds, reruns, scheduled executions, deployments, commits, and rollbacks in the new interface. Approvers are prepopulated using the priority: CI Job configuration, My Account configuration, and the latest applicable build for the same destination. New manual or scheduled builds are prevented while an existing build is awaiting approval or completing its approved operation. Rollbacks can use independent L1 and L2 approval workflows with approval decisions retained in the build history.

***

## nCino Release - 26.4.4

**Release date:** 25 October 2026

#### Reliable Selective Rollback for Post-Deployment Orgs

Resolved an issue where an nCino CI Job rollback failed when only a post-deployment org was selected and the destination org was excluded. Rollback processing now runs independently for selected post-deployment orgs, including scenarios involving multiple templates and selective template rollback.

#### Reliable nCino Feature Version Creation

Resolved an issue where creating a new version of an existing nCino feature could fail with a **No object found** error despite using the previous version’s object configuration. Feature Management now recognizes the configured objects correctly and provides reliable access to version datasets.

#### Accurate Currency, Decimal, and Percentage Values

Resolved an issue where large currency values could be extracted in exponential notation instead of their original format. Currency, decimal, and percentage values are now processed accurately across nCino datasets, deployments, and CI Jobs.

***

## nCino Release - 26.4.3

**Release date:** 18 October 2026

#### Reliable Migration of Same-Named Attachments

Resolved an issue where attachments could be overwritten when multiple records contained attachments with the same name. Attachments are now distinguished and migrated correctly across nCino Deployments, nCino CI Jobs, and DataLoader Pro, including rollback operations.

#### Correct Notification for nCino Rollbacks

Resolved an issue where an incorrect notification appeared after initiating a rollback from an nCino deployment. The application now displays the appropriate confirmation message: **Rollback initiated successfully**.

#### Preserve Version-Control Files During Rollback

Resolved an issue where certain files could be deleted from version control when a rollback was performed for an nCino CI Job with commit enabled. Rollback processing now preserves the required files and generates a valid rollback commit for subsequent deployments.

#### Reliable Rollback for Deploy-from-Version-Control CI Jobs

Resolved an issue where rollback could fail during the Commit stage for nCino CI Jobs created using **Deploy from Version Control**. Rollback commit processing now handles missing feature-history information correctly, allowing selective rollback operations to complete successfully.

#### Correct External Field Mappings During Redeployment

Resolved an issue where External Field Mapping values were not displayed during nCino feature redeployment, resulting in a **Partially Completed** status. External ID mappings are now loaded according to the selected destination org, allowing redeployments to complete without null partition-value errors.

***

## nCino Release - 26.4.2

**Release date:** 11 October 2026

#### Correct Backup Snapshot Availability for Rejected Deployments

Resolved an issue in the existing interface where selecting **Download Backup Snapshot** for a rejected nCino deployment resulted in an error. The option is now hidden for rejected deployments when no backup snapshot is available, preventing unsuccessful download attempts.

#### Improved nCino Processing Stability

Improved the stability and resource handling of nCino deployments and CI Jobs. The changes address potential processing loops and unexpected errors, helping ensure reliable job execution across supported nCino workflows.

#### Reliable CI Job Action Changes

Resolved an issue where changing an nCino CI Job action from **Commit Only** to **Deploy Only** could display an **Unable to retrieve source columns** error. Required feature configurations, External ID mappings, and sorting fields are now loaded correctly when the CI Job is edited.

#### Accurate Post-Deployment Results for Rollback Iterations

Resolved an issue where the **Post Deployment Result** option appeared for rollback iterations that did not execute any post-deployment activities. The option is now displayed only when relevant post-deployment processing occurred, preventing empty **No Data Found** results.

#### Responsive File Diff Handling for Large nCino Commits

Improved File Diff handling in nCino Commit History to prevent the interface from becoming unresponsive when processing large files. Files containing up to 3,000 lines continue to display an inline diff, while larger files provide a message directing users to download the diff. Change Logs also display the complete feature list when a commit contains multiple templates.

***

## nCino Release - 26.4.1

**Release date:** 4 October 2026

#### Accurate Record Downloads for Selective Commits

Downloaded files from the **Feature Details** window could contain every record from the source object instead of only the records retrieved for a Selective Commit. Download processing was corrected to export only the applicable retrieved records. The number of records in the downloaded file now matches the **Retrieved count** displayed in the application. The correction applies to both the existing and new interfaces.

#### Approver Selection for Deferred Deployments and Commits

Users can now select approvers when deploying or committing a previously retrieved Feature Deployment dataset. This supports workflows where a dataset is retrieved and reviewed before its destination and approval details are confirmed. Approvers are populated based on the destination configuration, followed by the job configuration and the previous applicable iteration. The deployment or commit is then submitted through the configured approval workflow before execution.

***

## nCino Release - 26.3.13

**Release date:** 27 September 2026

#### Automatic Field Mapping for First-Time Subset Deployments

When deploying a subset of a newly created dataset, source-to-destination field mappings—including the External ID mapping—were not automatically populated if no previous deployment existed. Mapping initialization now retrieves the required information from the source data and destination organization. First-time subset deployments now populate the mappings automatically and complete successfully in both the existing and new interfaces.

***

## nCino Release - 26.3.12

**Release date:** 20 September 2026

#### Successful Dataset Comparison with Version Control

Resolved an issue where dataset comparisons failed because empty or invalid request parameters were sent when Version Control was selected as the destination. Request handling now excludes Salesforce organization fields that do not apply to Version Control. Comparisons with both Version Control and Salesforce organizations now complete successfully.

#### Correct Record Type Assignment for Document Rule Deployments

Resolved an issue where the Record Type ID was not populated for Document Rule records during nCino data deployments. Bulk deployment requests now include the Record Type ID and correctly respect the destination organization’s record-type configuration. The correction applies to deployments and CI Jobs.

#### Automatic Timeout Status for Stalled Jobs

Jobs that remain in progress for more than 24 hours are now automatically marked as **Timeout** when the status scheduler runs. This prevents outdated job statuses from remaining active indefinitely. The update applies across nCino CI Jobs, and Feature Management operations.

#### Consistent Loading Across nCino Screens

Resolved intermittent blank screens and delayed content loading in the existing nCino interface. Commit History now loads consistently without requiring a manual refresh. Feature Management, Deployment History, and CI Job screens also display an appropriate loading message while data is being retrieved.

#### Correct Job Statuses Following Instance Restarts

Jobs interrupted by an instance restart no longer remain indefinitely in an **In Progress** state. Interrupted jobs are now marked as **Aborted** or **Failed**, preventing stale records from blocking later processing. The correction covers nCino Jobs, and Feature Management activities.

#### Automatic Recovery of Queued CI Job Commits

Resolved an issue where a scheduled nCino CI Job commit interrupted by a service restart remained in progress and blocked later commits to the same branch. Interrupted commits are now marked as **Aborted**. Subsequent commits can leave the queue and continue normally.

***

## nCino Release - 26.3.11

**Release date:** 13 September 2026

#### Automatic Cleanup of nCino CI Job Files

Resolved an issue where object files generated during nCino CI Job execution remained in the file system after the job was completed. These files are now automatically deleted after successful or failed job execution, including rollback-related processing. This prevents unnecessary file accumulation and improves storage management.

#### External ID Added to Salesforce Deployment Results

Deployment results now include the configured External ID field to help identify source records when Salesforce does not return a record ID. The External ID is available for successful and failed records in the application and downloadable result files across Feature Deployments, nCino CI Jobs, and Data Loader Pro.

***

## nCino Release - 26.3.10

**Release date:** 6 September 2026

#### Reliable nCino Full and Delta CI Job Execution

Resolved an issue that could cause scheduled or manually triggered nCino Full and Delta CI Jobs to fail with the **AR-1056** error. Temporary workspaces are now cleared after commits, deployments, and CI Job activities are completed. This prevents stale workspace information from affecting subsequent job executions.

***

## nCino Release - 26.3.9

**Release date:** 30 August 2026

#### Corrected Feature Cloning and Version Creation

Resolved an issue where feature version operations could incorrectly create a separate feature because the feature prefix was applied improperly. Cloning and version creation now follow the expected behavior for standard and community templates in both the existing and new user interfaces.

#### Approval Setting Deletion Not Retained

Resolved an issue where deleting an nCino approval setting for a Salesforce org was not persisted after saving. Deleted settings now remain removed when the approval configuration is reopened.

#### Improved Approval Reminder and Auto-Rejection Processing

Resolved an issue that could interrupt approval reminder processing across Salesforce orgs.\
Log handling and executor shutdown have been corrected to prevent processing failures and thread leakage. Day 7 and Day 12 reminders and Day 14 automatic rejections are now processed reliably.

#### Sorting Criteria Not Saved for Commit-Only CI Jobs

Resolved an issue where **Sorting Criteria** configured for an nCino CI Job using the **Commit Only** trigger were not saved. The configured criteria are now retained and applied during job execution.

#### Improved User Interface Behavior

Resolved multiple user interface issues affecting queue notifications, filter behavior, and filter status indicators. Feature versions now reset correctly when the selected feature changes, and clearing filters no longer causes errors. The **Apply** button also remains unavailable until the required version data finishes loading.

#### Pre-Deployment Backup for All Objects

nCino now completes the backup of all objects included in a deployment before executing any deployment changes. The deployment proceeds only after every required object is backed up successfully. If any backup fails, the deployment is stopped to ensure that a complete recovery point remains available.

***

## nCino Release - 26.3.8

**Release date:** 23 August 2026

**Approval Reminder and Auto-Rejection Reliability**: Resolved an issue where CI jobs awaiting approval could remain stuck indefinitely when approval detail records were missing. This fix ensures that approval reminders and auto-rejection triggers function correctly even when initial records are absent.

**Selective Feature Deployment Cancel Action**: Fixed the Cancel button behavior on the Selective Feature Deployment page to ensure users can exit the flow without unresponsiveness. The interface now correctly handles the cancellation request, allowing for a smoother navigation experience during feature selection.

**Failed Record Visibility for Baseline Revision CI Jobs**: Fixed an issue where the Failed Count link showed no records after a partially successful Deploy from Version Control CI job using Baseline Revision. Users can now correctly access and view the specific records that failed during the baseline revision deployment process.

**Data Retrieval Log Availability**: Resolved an issue where the Data Retrieval step showed “Log does not exist” even after a CI job completed successfully. This ensures that comprehensive execution logs are available for review immediately following the completion of nCino data retrieval tasks.

**In-Progress CI Job Log Messaging**: Improved log availability behavior while CI jobs are still running to provide more reliable access to execution logs. The "Log does not exist" message is no longer incorrectly displayed while build and deployment processes are actively in progress.

**Throughput Exception Reduction**: Implemented query and data-access improvements to reduce read throughput exceptions across DL and nCino components. These optimizations enhance system stability by identifying and mitigating high-frequency data access patterns that previously triggered exceptions.

**nCino New UI Code Refactoring**: Completed code refactoring work in the new nCino UI to improve maintainability and streamline the codebase. This internal cleanup enhances the performance and long-term stability of the nCino integration components within the updated user interface.

***

## nCino Release - 26.3.7

**Release date:** 16 August 2026

**Feature Version Cleanup**

Deleting a feature version now also removes its related entry from the featureVersionChangeLog table. This keeps version history data aligned with actual records and helps prevent stale audit entries from remaining behind.

**CI Job History Build Number Validation**

In nCino CI Job History, the Build Number filter now handles invalid non-numeric input more safely. Users are prevented from triggering backend numeric conversion errors when searching with alphabetic values in that field.

**nCino CI Jobs Pagination**

Pagination behavior in the nCino CI Jobs listing has been corrected for more reliable page navigation. Users can move across job records more consistently and review multi-page results without missing or incorrectly displayed data.

**Sorting Criteria Field Availability**

Field-based sorting in nCino Deployments and CI Jobs now properly loads available fields instead of showing “No fields found.” This restores the ability to configure object-level sorting rules needed for ordered execution and deployment control.

***

## nCino Release - 26.3.6

**Release date:** 9 August 2026

#### CI Job Name Display

Fixed an issue in nCino CI Jobs where the **Job Name** field appeared blank while editing an existing job, even though a valid name had already been saved. The field now loads correctly in the edit form, making it easier for users to review and update job settings without risking accidental overwrites.

#### Deployment History Commit Stability

Resolved a **NullPointerException** in nCino Deployment History that occurred during commit actions when a feature deployment iterator reference was missing. This fix restores a more reliable commit experience and helps ensure deployment history operations complete without unexpected failures.

***

## nCino Release - 26.3.5

**Release date:** 2 August 2026

#### Rollback Build DynamoDB Duplicate Key Error

Resolved a rollback build failure caused by a DynamoDB exception ("Provided list of item keys contains duplicates"). Rollback operations after CI Job execution now handle item keys correctly without passing duplicates to the DynamoDB API.

#### Post Deployment Result Not Generated After Rollback with Removed Org

Fixed a bug where removing a pre-selected Post Deployment Org before initiating rollback would result in no Post Deployment Result being generated. The rollback now correctly produces execution results for all selected orgs.

#### Feature Deployment Stuck at Retrieving Dataset

Addressed a customer-reported issue where nCino Feature Deployment failed with "sfOrg is null" and became stuck at the dataset retrieval stage. The root cause was related to HTML content on the object.

#### Incorrect Post-Deploy Logs in CI Jobs (New UI)

Fixed a display issue in the new UI where viewing Post-Deploy logs incorrectly showed deployment logs instead of the specific post-deploy org execution details.

#### nCino CI Jobs with ECA Orgs Failing After Initial Successful Builds

Resolved an issue where scheduled nCino CI jobs using ECA (External Connected App) OAuth-based org connections would fail after a few successful runs. The failure was caused by OAuth token expiry or refresh token issues during subsequent scheduled executions. Token refresh now works reliably across repeated builds.

***

## nCino Release - 26.3.4

**Release date:** 26 July 2026

#### Batch Size Should Not Default to Zero

Fixed an issue where the batch size field was auto-populated with zero by default. The batch size field will no longer be pre-filled with a value in all areas involving data migration.

#### \[nCino] Deployment Iteration – Step 5 Data Deployment DynamoDB Error

Resolved a failure in **Step 5 – Data Deployment** during Feature Deployment using Deploy from Template Configuration. The deployment was failing with a DynamoDB error due to an empty attribute. Data Deployment now completes successfully without DynamoDB validation errors.

#### CI Job Build Fails with "No Default External ID Found" Error

Fixed a CI Job build failure that occurred during **Step 2 – Object Configuration** when using **Deploy using Salesforce and Version Control**. The build was throwing an exception, causing the entire CI Job to fail. The object configuration step now handles this scenario correctly.

***

## nCino Release - 26.3.3

**Release date:** 19 July 2026

#### Fixed Queue Item Persistence Failure During Data Retrieval Processing

Resolved an exception that occurred when writing queue items to DynamoDB due to a null attribute in the table schema mapping. Queue items are now persisted successfully even when optional fields are absent, preventing queue processing interruptions.

#### Fixed "Request Parameter: empty/null" Error in nCino CI Job Creation

Fixed an issue where creating a CI Job with **Deploy from VC Configuration** displayed a generic "Request Parameter: empty/null" error when External ID Mappings were not fully loaded. The application now handles the loading state properly before allowing users to proceed.

#### Fixed Incorrect Post-Deployment Org Status in nCino CI Jobs

Corrected the job status reporting for nCino CI Jobs where individual post-deployment org status was shown as **"Success"** instead of **"Partially Successful"** when one or more post-deployment orgs encountered failures. The status now accurately reflects mixed outcomes.

#### Fixed nCino Feature Deployment Stuck at Retrieving Dataset

Resolved an issue where nCino jobs would stall in the queue during the **Retrieving Dataset** step, even after removing and re-initiating the job. The fix ensures dataset retrieval proceeds without requiring an instance restart.

#### Hidden nCino-Specific Settings for Non-nCino Customers

Fixed a visibility issue where nCino-specific approval and notification options (e.g., Data Deployment Approval, Commit Approval) were displayed under **Settings → My Account** and **Settings → Notifications** for non-nCino customers. These sections are now hidden for tenants without the nCino module.

#### Fixed Dataset Creation Failure with "Repository/Branch/UniqueId details not found"

Resolved an error where dataset creation failed with **"Repository/Branch/UniqueId details not found"** when using **Version Control using Salesforce Org** as the source type in nCino Deployments. Datasets are now generated successfully with the correct configuration.

***

## nCino Release - 26.3.2

**Release date:** 12 July 2026

#### Feature Migration API triggered repeatedly

Fixed an issue where the `1.0?completeInfo=true` API was triggered repeatedly during Feature Migration until the action was cancelled. The call now runs only as intended, reducing unnecessary server load and UI confusion.

#### nCino user type not retained in Edit Mode

Fixed an issue in Super Admin where the selected nCino user type was not retained after saving. The saved value now remains correctly set in Edit Mode across both Old and New UI.

#### Post-deployment status mismatch between New UI and Old UI

Resolved an inconsistency where the New UI showed post-deployment orgs as **Success** and displayed **No Objects found** while deployment was still in progress. Deployment status messaging is now consistent across both UIs.

#### Deploy from Version Control failed while loading External ID Mappings

Fixed an issue where deployment from Version Control could fail for Salesforce Org sources because the External ID Mappings API returned a backend exception when `featureName` was null. External ID Mappings now load correctly and no longer block deployment.

***

## nCino Release - 26.3.1

**Release date:** 5 July 2026

#### nCino CI Job Failure Due to DynamoDB Throughput Error

Fixed an issue where nCino CI job builds failed with a DynamoDB throughput capacity error during build status updates. The system now handles DynamoDB auto-scaling scenarios gracefully, preventing job failures under high-throughput conditions.

#### Feature Version Creation Error Fix

Resolved an error where creating a new version for an existing feature failed with the message _"No feature with name \[Feature Name]-."_ The feature versioning flow now correctly identifies and resolves the feature name, allowing new versions to be created without errors.

***

## nCino Release - 26.2.13

**Release date:** 28 June 2026

#### Latest Templates and Versions Sorting in CI Jobs Features Dropdown

The **Features** template list and the related **Version/Versions** dropdown in CI Jobs and Feature Deployments now display the most recently changed items first. This allows users to quickly locate and select the latest updated template and version without scrolling through the entire list.

#### Consistent Deploy Destination Org Dropdown Across UIs

Fixed an inconsistency where the **Deploy – Dest Org** dropdown in the New UI listed the source org as a selectable target, while the Old UI did not. The behavior is now aligned across both UIs to prevent accidental same-org deployments and eliminate user confusion.

#### External Field Mappings Retained for Post-Approval Deployments

Fixed an issue where configured **external field mappings** were missing when deploying a dataset from **Deployment History** after it had passed the approval process. All mapped fields are now correctly applied during post-approval deployments.

#### Accurate Deployment Status for Dataset Retrieval in Deployment History

Fixed an issue where performing a **dataset retrieval** (without an actual deployment) incorrectly showed the status as **Success** in Deployment History. The status now accurately reflects that only retrieval was performed, preventing misleading audit and release validation records.

#### VC-to-VC Commit Deployment to Org Fix

Fixed an issue where a successful **VC-to-VC commit** was followed by a deployment failure with the error _"No objects were retrieved for label: {}"_. The deployment process now correctly retrieves committed components and completes successfully.

***

## nCino Release - 26.2.12

**Release date:** 21 June 2026

#### Custom Field Exclusion for Cleaner nCino Commits and Deployments

Users can now exclude unwanted Salesforce system fields during nCino commit and deployment review — reducing noise in pull requests and keeping change reviews focused on meaningful business changes.

#### Rollback Enabled for Partially Successful Deployments

Rollback is now available when a deployment partially succeeds before hitting an error. Previously, any error incorrectly blocked rollback for components that deployed successfully.

#### Fixed Undefined Error When Opening CI Jobs in Old UI

Resolved a blocking `undefined` error that appeared when navigating to CI Jobs in the Old UI. CI Jobs now load correctly.

#### Improved Notification Email Visibility in Preview Screens

Long notification email addresses in the Deployment and CI Jobs Preview screens now wrap properly instead of being truncated, making it easier to verify notification recipients.

***

## nCino Release - 26.2.11

**Release date:** 14 June 2026

#### nCino Retention Policy Fix

Fixed missing components in the data retention policy for nCino. Single DataLoader bulk file deletion was not being executed, and nCino S3 backup deletions were targeting the wrong bucket. ARM data retention settings now apply to nCino by default without requiring a separate checkbox.

#### Classic UI Deployment Approval Settings Not Loading

Fixed a blocking issue where the Deployment Approval settings fragment in the Classic UI failed to load due to an API error. Admins can now access and configure deployment approval settings under **My Account** as expected.

***

## nCino Release - 26.2.10

**Release date:** 7 June 2026

#### Multi-Level Approvals for nCino Deployments and Commits

Introduced a configurable multi-level approval workflow for **nCino Data Deployments** and **nCino Commits**, enabling organizations to define **Level 1 (L1)** and **Level 2 (L2)** approvers for deployment and commit activities.

**Key Highlights:**

* Configure L1 and L2 approvers at the branch level.
*   CI JOBs Approver Selection

    <figure><img src="../../../.gitbook/assets/2 (14).png" alt=""><figcaption></figcaption></figure>

    <figure><img src="../../../.gitbook/assets/3 (14).png" alt=""><figcaption></figcaption></figure>

    <figure><img src="../../../.gitbook/assets/4 (13).png" alt=""><figcaption></figcaption></figure>

    <figure><img src="../../../.gitbook/assets/5 (11).png" alt=""><figcaption></figcaption></figure>
*   **Feature Deployment Approver Selection**

    <figure><img src="../../../.gitbook/assets/3 (15).png" alt=""><figcaption></figcaption></figure>

    <figure><img src="../../../.gitbook/assets/4 (14).png" alt=""><figcaption></figcaption></figure>

    <figure><img src="../../../.gitbook/assets/5 (12).png" alt=""><figcaption></figcaption></figure>

    <figure><img src="../../../.gitbook/assets/6 (10).png" alt=""><figcaption></figcaption></figure>
* Approval requests are automatically sent to designated approvers via email.
*   Supports one-approver completion logic, where approval from any configured approver completes the respective approval stage.

    **CI JOB Approvals Flow**

    <figure><img src="../../../.gitbook/assets/7 (8).png" alt=""><figcaption></figcaption></figure>

    <figure><img src="../../../.gitbook/assets/8 (9).png" alt=""><figcaption></figcaption></figure>

    **Feature Deployment Flow**

    <figure><img src="../../../.gitbook/assets/13 (4).png" alt=""><figcaption></figcaption></figure>

    <figure><img src="../../../.gitbook/assets/15 (4).png" alt=""><figcaption></figcaption></figure>

    <figure><img src="../../../.gitbook/assets/16 (5).png" alt=""><figcaption></figcaption></figure>
* Provides approval status notifications, approval reports, and deployment progress updates.
* Includes approval history with approver details, approval status, and comments.
* Automatically rejects pending approval requests after 14 days of inactivity.
* Supports reminder notifications for pending approvals before expiration.
* Prevents users from approving deployments or commits that they created themselves.
* Provides end-to-end visibility into approval status through deployment and commit workflows.

#### RBC Deployment Label Name Auto-Population

Fixed an issue where the deployment label name was not auto-populating with the selected Feature/Template name during RBC deployments in the new UI. The label name now auto-fills as expected, matching the old UI behavior.

***

## nCino Release - 26.2.8

**Release date:** 24 May 2026

#### CI Job History Pagination Shows Stale Data on Back Navigation

The pagination now properly refreshes and displays the most up-to-date job data when navigating back and forth, including any newly completed jobs.

#### Removed Salesforce Org Persists in Post-Deployment Activities After Navigation

The removed org is now correctly cleared and no longer reappears after navigating back and forth during CI Job creation.

***

## nCino Release - 26.2.7

**Release date:** 17 May 2026

#### CI Job History Pagination Shows Stale Data on Back Navigation

Code refactoring for the Feature Commit History module in the New UI, improving maintainability and code quality.

#### Create Feature: New UI Code Refactoring

Code refactoring for the Create Feature module in the New UI, improving maintainability and code quality.

## nCino Release - 26.2.6

**Release date:** 10 May 2026

**Create Branch from Feature Deployment**

Users can now create a new branch in Version Control directly from the Feature Deployment screen via a new "+" button next to the Branch field. This eliminates the need to navigate to Admin → VC Repos, reducing context switching.

**Null-Safety Fix for nCino Operations**

Fixed a null pointer exception with proper null-safety checks during nCino operations.

**New UI Deployment Screen Freeze Fix**

Fixed the New UI deployment screen freezing when encountering unsupported sObject types. The UI now correctly blocks deployment and stays responsive, matching Old UI behavior.

**CI Build Results Object Click Error Fix**

Fixed a "Request parameters are empty/null" error in the New UI when clicking on objects in successful CI Build Results, which was caused by incorrect API parameter passing.

**Build Trigger Dialog Auto-Close Fix**

Fixed the build trigger dialog not auto-closing after a build is successfully queued. The dialog now dismisses automatically.

***

## nCino Release - 26.2.5

**Release date:** 3 May 2026

**Selective Deployment Download Scope**\
Fixed an issue where downloading data from a selective deployment iteration exported the entire dataset instead of only the records belonging to that iteration. Downloads now correctly scope to the current iteration.

***

## nCino Release - 26.2.4

**Release date:** 26 April 2026

**Server start issue on data retention bucket update**\
Server failed to start when the data retention bucket was updated in the installation file. Fixed to handle bucket configuration changes gracefully.

**nCino Delta jobs failing**\
Delta-based CI Jobs were incorrectly migrating extra objects, causing upsert failures on parent field updates. Fixed delta logic to deploy only the intended object.

**Re-login prompt for sub-users without Commit History access**\
Sub-users without Commit History permission were shown commit-related actions and prompted to re-login on click. Fixed to hide these options for users lacking the required permission.

**Compare for sub-users**\
Sub-users with Feature Deployment and Deployment History access received a 401 Unauthorized error on Compare. Fixed authorization to allow Compare for users with correct permissions.

**Sub-user permission and roles issue in new UI**\
Feature Deployment module was visible to sub-users even without permission, and granting creation access didn't auto-grant history access. Fixed permission enforcement and default role assignment.

**Field Configuration RBC failures**\
Parent Route values were being cleared during deployment when multiple references to the same parent existed. Also fixed self-referencing parent Screen Sections not being picked up.

***

## nCino Release - 26.2.3

**Release date:** 26 April 2026

**Re-login prompt when going to nCino Deployment History tab in new UI**

* Non-admin users were prompted to re-login when accessing the Deployment History tab in the nCino module on the new UI. After re-login, they still could not view the module. This issue did not occur in the old UI. Fixed to allow proper access without re-login prompts.

**nCino Rollback not working**

* nCino CI Job rollback was failing because the agent could not locate the required backup directory from the previous build. The baseline revision was also incorrectly updating on failed/partial/rollback builds. Fixed rollback flow and ensured baseline revision only updates on successful deploy builds.

***

## nCino Release - 26.1.13

**Release date:** 29 March 2026

**Streamlined Feature Migration Logging**

HTTP response bodies are no longer logged in standard logs. Logging now captures only essential details such as status, endpoint, request ID, and response time—reducing log noise and improving security.

***

## nCino Release - 26.1.11

**Release date:** 15 March 2026

**View Dataset Pagination Improvement**

Pagination has been improved in the **View Dataset** functionality to ensure records are retrieved and displayed in paginated responses instead of loading the entire dataset at once. This enhancement improves performance and reduces response times when working with large datasets.

**Feature Management – Change Log Action Stability Fix**

An issue was resolved in the **Feature Management** module where clicking the **Change Log** action triggered a console error in the New UI. The issue occurred due to an undefined reference while accessing the change log data. This has been fixed, and the **Change Log** action now loads correctly without any console errors.

**Compare Module – Icon Update**

The icons for **Global Compare** and **Field-Level Compare** in the **Compare module** have been updated with new icons to improve visual clarity and consistency in the user interface.

***

## nCino Release - 26.1.8

**Release date:** 22 February 2026

**CI Jobs & Feature Deployment – Version Control Merge Enhancement**

Enhanced version control behavior to ensure data from **CI Jobs & Feature Deployment** branches is seamlessly merged into the intended target branches. Merging into the same source branch is now restricted to prevent unintended updates.

**CI Jobs – “Features” Selection Improvement**

Resolved an issue with the select all **“Features”** functionality in CI Jobs to ensure accurate and seamless selection of all available features.

***

## nCino Release - 26.1.7

**Release date:** 15 February 2026

**Relational Compare – Select All Fix**

Resolved an issue where selecting **“All”** in Parent or Child relational compare was staging all object records instead of only the related records. The logic has been corrected to ensure only the relevant, user-selected records are included.

**Data Comparison Step Status Display Fix**

Fixed an issue where the **Data Comparison** step was not marked as completed. The correct current step is now updated in staging iteration details, and irrelevant steps are skipped in the UI.

***

## nCino Release - 26.1.5

**Release date:** 1 February 2026

#### Feature Deployment Status Handling

An issue was resolved where a feature deployment could remain stuck in an **IN PROGRESS** state even after successful execution, blocking subsequent deployments. The deployment status handling logic has been corrected to ensure the final state transitions properly, preventing further deployment or integration blocks.

#### Staging Deployment Data Scope

An issue was fixed where deployments triggered after staging would incorrectly process the entire dataset instead of only the staged data. The deployment logic has been updated to ensure the latest staging iteration is correctly used during deployment.

#### Selective Re-Deployment – External ID Mappings

An issue was resolved where External ID mappings were not loading during selective re-deployment iterations. The fix ensures External ID mappings are correctly stored and retrieved as part of the dataset, enabling accurate re-deployments.

***

## nCino Release - 26.1.4

**Release date:** 25 January 2026

#### Batch Size Support for Data Migration

Reintroduced the **Batch Size** option for data migration to process records in controlled batches, helping manage system load and ensure proper trigger execution during create or update operations in the target org.

#### Feature Deployment – Screens Template Batch Size Handling

Resolved an issue where enabling a batch size during the Screens template deployment caused failures by adding validation for CSV file size limits in bulk operations.

#### Forms Manager Template Deployment

Resolved an issue where Forms Manager template deployments remained stuck in an _In Progress_ state by correcting the handling of self-referenced records during entry object data retrieval.

***

## nCino Release - 26.1.3

**Release date:** 18 January 2026

#### Query Editor Validation Fix (nCino)

Resolved an issue where valid queries entered in the **Query Editor** were incorrectly rejected with a validation error, preventing query execution during template configuration.

#### nCino CI Job Deployment Consistency Fix

Resolved an issue where the same **nCino template** produced inconsistent results between Deployment and CI Jobs. The fix ensures consistent behavior by correcting record type ID update logic during nCino CI job deployments.

***

## nCino + DataLoader 26.1.2

**Release date:** 11 January 2026

**Clone Version – Bucket Filter Retention**

Fixed an issue where filters applied to entry objects were not retained when switching between buckets in a cloned version, ensuring filter configurations persist consistently across buckets.

**Create Version – Entry Object Query Not Retained Across Object Sets**

Fixed an issue where entry object filter queries from the original version were not fully populated when creating a new version of a multi-bucket feature template. The filter queries are now consistently carried forward for all object sets during version creation.

***

## nCino Release - 26.1.1

**Release date:** 4 January 2026

#### Version Control Source Reset in CI Jobs

Resolved an issue where source details were not refreshed when changing the source type or repository during CI Job editing. The source configuration now resets correctly, ensuring accurate and consistent setup.

#### Single DataLoader – Limit Value Persistence Issue

Fixed an issue where an unintended record limit was applied to subsequent Single DataLoader jobs. The system now correctly resets and applies record counts and limits when running jobs again or switching between extract, insert, and update operations with new CSV files.

#### DataLoader Extract – Download Performance Improvement

Improved the performance of the DataLoader Extract file download process. The download now initiates promptly upon user action, reducing extended pending time and ensuring faster response and file availability compared to earlier behavior.

#### nCino Object Migration with Rollback – Stability Fix

Resolved an issue where nCino object migrations failed during rollback-enabled feature deployments. The rollback process has been stabilized to prevent errors and ensure successful execution during rollback builds.
