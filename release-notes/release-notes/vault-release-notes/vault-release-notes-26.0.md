# AutoRABIT Vault Release Notes 26.0

<figure><img src="/broken/files/qz78m5azLmHMNWukXKsS" alt=""><figcaption></figcaption></figure>

{% @mailchimp/mailchimpSubscribe cta="Sign up to receive AutoRABIT Vault updates!" listId="a085e26e7e" %}

## AutoRABIT Vault 26.2.12

**Release date:** 30 December 2026

## One-Time Scheduled Runs Across Modules

Added the option to schedule a single future run without changing your recurring schedule. In the Run dialog, choose **Schedule one-time** and pick a date, time, and time zone.

* Available in Backup, Archive, Live Data Masking, Replicate, Search & Compare, Restore, and Compare.
* The Next Run column shows the pending one-time run, and you can cancel it there.
* Each configuration can have one pending one-time run. If you schedule another, AutoRABIT Vault asks whether to replace the existing one.
* If a one-time run falls in the same minute as the recurring run, only the recurring run starts. AutoRABIT Vault warns you when you schedule it.
* If the same configuration is already running at the scheduled time, the one-time run is skipped. AutoRABIT Vault emails you when a run is skipped for either reason or fails to start.

## Clone Backup and Archive Configurations

Added the ability to clone a Backup or Archive configuration to the same org, to other connected orgs, or both. Object and metadata selections are copied for you. You can change the name, backup type, schedule, retention, and notification recipients as you clone.

* Vault checks compatibility when you clone to a different org and warns you about schedule overlaps.
* If a configuration with the same name exists, you can create a new copy, overwrite it, or skip that org.
* You clone one configuration at a time. Clones are inactive by default, so activate each one when you are ready for it to run.
* Clones are independent. Later changes to the original are not applied to them.

## Delete and Restore Registered Salesforce Orgs

Added self-service deletion of registered Salesforce orgs for AutoRABIT Vault Admins, under **Setup > Salesforce Orgs List**. Previously, removing an org required a support request. Admins can choose between two methods:

* **Soft Delete:** Removes the org from active use and hides its data. An Admin can restore it from **Deleted ORGs** within 14 calendar days. After that, the org can no longer be restored and is permanently deleted.
* **Permanently Delete:** Deletes the org, its configurations, backups, and restore points. This cannot be undone.

**Before you delete an org:**

* Both methods stop all in-progress jobs and schedules for that org.
* Restoring an org resumes the schedules that were active before deletion. Stopped jobs are not restarted.
* A soft-deleted org still counts toward your org license limit. A permanently deleted org does not.
* Storage cleanup after a permanent deletion takes 2 to 5 days on AWS, and 1 to 2 days on Azure or Google Cloud. It takes longer if your Azure or Google Cloud storage has its own soft delete retention.
* You can register the org again once permanent deletion is complete.

## More Precise Anomaly Detection Thresholds

Improved Anomaly Detection, so you can set separate thresholds for deletions, additions, and modifications. Previously, one percentage applied to all three.

* Set each threshold as a percentage or an absolute count.
* Set global thresholds once, then override them for individual objects or metadata types.
* Select any number of data objects. The previous limit of 10 no longer applies. Metadata types remain limited to 10.
* A blank threshold means that change type is not monitored.
* Alerts now list deletions first.

New configurations start at 5% for deletions and 20% for additions and modifications. Existing configurations keep their current behavior until you edit them.

## Alert Rules Move to Anomaly Detection

AutoRABIT Vault Alert rules are being replaced by Anomaly Detection. AutoRABIT Vault moves supported rules automatically and emails the rule recipients a summary of the old and new thresholds. The original rules are disabled but kept for reference, and past alert results stay available on the Alerts tab. New Alert rules can no longer be created.

Anomaly Detection checks each change type separately. If a rule counted several change types together, its threshold is divided between them. For example, “Added + Deleted: more than 10” becomes 5 or more added and 5 or more deleted. These rules may alert more often than before.

**Action required:** Review your migrated thresholds in Anomaly Detection and raise any that are too sensitive. Rules that could not be moved, such as those with a percentage threshold or no objects selected, continue to run as Alert rules.

## Terms & Conditions Acceptance at Sign-In

AutoRABIT Vault now asks each user to accept the current Terms & Conditions before continuing. This applies to every sign-in method, including single sign-on. Users accept once and are asked again only when a new version is published.

{% hint style="warning" %}
**Action required:** Let your AutoRABIT Vault users know to expect this prompt the next time they sign in.
{% endhint %}

## Job IDs Visible in AutoRABIT Vault

Added the Job ID to the AutoRABIT Vault interface. Previously, finding it required browser developer tools. Include the Job ID when you contact Support so the team can locate your job faster.

## Stronger Encryption Enforcement for New Amazon S3 Buckets

When AutoRABIT Vault creates an encrypted Amazon S3 bucket, it now also applies a bucket policy that rejects uploads using a different encryption setting. For buckets that use a KMS key, uploads that specify a different key are rejected. Existing buckets and their policies are not changed.

This release also resolves an issue where some AutoRABIT Vault uploads were denied on buckets that already had an encryption policy.

**Action required, only if Vault creates new S3 buckets in your AWS account:**

* Grant Vault the `s3:PutBucketPolicy` permission before you set up the new storage.
* For KMS encryption, enter the full key ARN, starting with `arn:aws:kms:`. Vault does not accept key aliases, or AWS GovCloud and China key ARNs, for new buckets.

## Improved Reliability for Concurrent Backups

Resolved an issue where backups running at the same time could compete for the same database records, causing timeouts and temporary slowness in AutoRABIT Vault. AutoRABIT Vault now makes fewer database updates during each backup. Salesforce API usage counts are also recorded more reliably under heavy load.

## Improved Application Security

Strengthened safeguards around account and role management. AutoRABIT Vault now limits repeated account activation emails, password reset emails, and role creation requests. Registration messages have also been updated to protect account privacy.



***

## AutoRABIT Vault 26.2.11

**Release date:** 9 December 2026

#### Improved Administrative Access Controls

Strengthened access controls for administrative information and user-management actions. Vault checks the assigned permissions before allowing access to protected functionality. Accounts without the required permissions are prevented from performing restricted administrative actions. This improves consistent enforcement of access boundaries across the affected workflows. The applicable permission-enforcement setting must be enabled for all associated controls to take effect.

#### Salesforce Winter ’27 Compatibility Review

Added metadata backup support for Salesforce Winter ’27. Vault recognizes additional metadata types introduced with Salesforce API 68.0. Supported components can be included in metadata backups alongside existing types. This expands backup coverage for organizations adopting the latest Salesforce capabilities. Retrieval of individual components remains subject to their availability and Salesforce support.

#### Improved Session Inactivity Handling

Improved session inactivity handling through application activity tracking. Previously, sessions could remain active during extended periods without interaction. Vault uses application activity to support the applicable session timeout behavior. This helps reduce exposure from unattended application sessions. Session expiration follows the timeout policy configured for the environment.

#### Session Lifecycle Audit Logging

Added audit logging for session expiration, disconnection, and total session duration. Log entries distinguish expired sessions from disconnections caused by actions such as account deactivation or password reset. Each applicable entry includes the termination reason, start and end times, duration, and a Session Ref. Authorized administrators can correlate login and termination events through Activity Log and CEF exports. This improves session investigations and provides clearer evidence of session lifecycle activity.

#### Vault Connect Compatibility with Encrypted Amazon S3 Storage

Resolved an issue affecting Vault Connect writes to storage configured with SSE-S3 encryption. Affected bucket policies could reject ingestion even when Verify Access succeeded. Vault Connect now includes the applicable encryption information when writing to customer storage. This allows supported ingestion and job-log operations to work with those encryption requirements. Existing SSE-KMS behavior continues to use the configured encryption key.

#### Switch Salesforce Org Authentication Methods

Added authentication switching for existing Salesforce org registrations. Administrators can select an alternative among AuthHUB, Web Server Flow, and Client Credentials Flow. The switching workflow validates the connection against the registered Salesforce Org ID. The existing authentication remains active until the replacement connection is validated and confirmed. Configurations, schedule definitions, and historical data are preserved with the existing registration.

#### Complete ContentDocumentLink Backup Retrieval

Resolved an issue that omitted complete batches of ContentDocumentLink records from backups. Previously, only the final partial batch could be retrieved, producing incomplete counts. Vault now processes document batches correctly and records ContentDocumentLink activity in UI logs. This improves backup completeness and alignment with eligible Salesforce records. **Action required:** Run a full backup with ContentDocument and ContentDocumentLink selected, no ContentDocument filter, and Salesforce View All Data and Query All Files permissions.

#### Clear Handling of Empty Hierarchical Archives

Resolved an error affecting hierarchical archives when an object contains no records. Previously, empty objects could cause processing exceptions without a useful failure reason. Vault now handles empty objects without attempting unavailable child processing. Jobs containing other eligible records can continue processing those records. When all selected objects return no records, the job remains Failed and displays a clear explanation.

#### Reliable Cleanup of Expired File Downloads

Resolved an issue that prevented scheduled cleanup of expired file-download jobs. Previously, a processing error left expired download jobs and their associated files uncleared. Vault now identifies and removes eligible expired download resources successfully. This supports consistent cleanup of files prepared for download. Recent and in-progress download jobs remain available according to their applicable lifecycle.

#### Person Account Custom Field Replication

Corrected replication of supported Contact-derived custom fields exposed on Person Accounts as `__pc` fields. Previously, these columns were removed from the load data, leaving destination values blank. Vault now retains eligible Person Account custom fields during replication. Non-creatable fields remain excluded, and existing Business Account handling is preserved. This improves transfer of Person Account information between compatible Salesforce orgs.

#### Interface, Download, and Activity Log Improvements

Improved scheduling controls, table presentation, backup downloads, and activity-log exports. Scheduling Options now provides smoother scrolling and filters the applicable configurations. Table information icons and Search & Compare filter controls display with corrected visibility and alignment. Backup downloads handle search-cache content correctly, and emailed links preserve the required module permissions. Selected-user CEF exports provide the corresponding user’s event logs with applicable access checks.

#### Azure Retention Cleanup with Hierarchical Namespace

Corrected retention deletion order for Azure storage with Hierarchical Namespace enabled. Previously, Vault attempted to remove directories before their contents, causing non-empty-directory errors. Retention processing now deletes child contents before removing their parent directories. This allows eligible backup content to be cleaned up in the required sequence. The change applies to the affected Azure retention workflow.

***

## AutoRABIT Vault 26.2.10

**Release date:** 25 November 2026

#### **Accurate File Replication Results and Failure Counts**

Improved ContentVersion replication when a source file is missing, unreadable, or exceeds the applicable upload limit. Previously, one missing file could cause an entire batch to fail while Failed Records remained unchanged. Vault now isolates unavailable files so that the remaining eligible files can continue to Salesforce. Files that cannot be submitted or belong to a rejected batch are counted as failed with reasons in the results. Object counts, job totals, and supported child-object summaries retain results without counting the same failure twice.

#### **Enforced SSO Login Restrictions for Subusers**

Corrected enforcement of Disable login with AutoRABIT Vault credentials for non-admin accounts. Previously, affected subusers could sign in with Vault credentials despite the configured restriction. Vault now blocks credential-based login for those accounts when the setting is enabled. Restricted subusers must authenticate through the configured SSO provider. Administrator accounts remain exempt from this credential-login restriction.

#### **Improved Handling of Persistent Storage Waits**

Addressed a condition associated with persistent storage input and output waits. The condition was observed during job execution and while no jobs were running. The applicable correction is covered by a shared fix included in the release scope. This work targets unnecessary storage waits affecting the application environment. The available resolution does not establish a specific performance improvement or processing-time guarantee.

#### **Token Management Permission Change Warning**

Confirmed the warning displayed when a role change removes a subuser's Token Management permission. The Update User dialog explains that the subuser will lose the ability to manage API tokens. The dialog also offers an option to revoke API tokens already generated by that subuser. This provides an opportunity to review token access before completing the role update. The warning represents expected permission-removal behavior rather than a newly introduced defect correction.

#### **Reduced API Usage for Rich Text Image Backups**

Improved rich text image backup processing to avoid repeated downloads of the same stored image. Previously, duplicate references and ineffective stored-image checks increased Salesforce API consumption. Vault now reuses stored images, removes duplicate download references, and avoids repeating object-information requests. API usage accounting now includes Salesforce calls made during rich text image processing. Backup completion emails indicate when image downloads are still pending after the main backup completes.

#### **More Accurate File Archive and Restore Results**

Improved result reporting for ContentVersion, ContentDocument, and ContentDocumentLink archive workflows. Archive counts now use each object's results, and failed file records retain the applicable Salesforce error reason. ContentDocumentLink archive results are available for download, with a clear message when a result file is unavailable. Related restore processing avoids double-counting ContentVersion records recovered from the Salesforce recycle bin. These corrections cover linked file-processing issues whose final release validation remains pending.

***

## AutoRABIT Vault 26.2.9

**Release date:** 18 November 2026

#### **Clearer Handling of Salesforce Query Warnings**

Improved logging of known Salesforce query errors during backup processing. Previously, unavailable objects and invalid query fields could produce repeated error stack traces. Affected object, field, and malformed-query responses now appear as concise warning messages. This makes routine query issues easier to distinguish when reviewing operational logs. The change affects logging and does not make unavailable Salesforce objects or fields retrievable.

#### **Improved Advanced Search Across Multiple Backups**

Enhanced Advanced Search to prepare multiple backups in parallel and support incremental results. Previously, sequential preparation delayed searches spanning several backups. Reusable prepared data reduces repeated conversion work during subsequent searches. The job listing now includes a refresh option and displays jobs as they complete. Search duration depends on data volume and whether the selected backups require initial preparation.

#### **Accurate Subscription End Date Display**

Corrected the subscription end date displayed in AutoRABIT Vault. Previously, the interface could show an earlier expiry date than the applicable subscription term. The displayed date now reflects the corrected subscription information. This provides a more accurate reference when reviewing subscription validity. The correction concerns the displayed date and does not represent a change to the contracted term.

#### **nCino Object Support in Replicate**

Added supported nCino objects to the Replicate object-selection workflow. nCino-managed data can be selected alongside supported Salesforce objects for replication. The workflow supports applicable field values and object relationships between source and destination orgs. Job results provide visibility into nCino object processing and supported replication outcomes. Object, field, and relationship compatibility remains subject to supported source and destination configurations.

#### **Improved Application Security**

Implemented security improvements across applicable AutoRABIT Vault operations. Strengthened validation of requests before processing. Improved access controls for protected information and administrative actions. Added safeguards to support authorized processing and downloads. These changes form part of the application update in this release.

#### **Correct Results Downloads for Related Objects**

Resolved incorrect or unavailable results downloads for related objects in Restore and Replicate jobs. Previously, a child-object download could fail, while a parent-object link could return another object's file. Downloads now retrieve the results associated with the selected object and its parent context. This restores access to the corresponding success and failure record files for affected hierarchical jobs. The correction applies to results-file retrieval for the affected hierarchical job workflows.

#### **Improved Retrieval of Namespaced Metadata**

Corrected namespace handling for affected Layout and DuplicateRule metadata during backup. Previously, affected component names could result in an entity-not-found error. Metadata retrieval now applies the corrected namespace handling for those components. InstalledPackage retrieval is also restricted to first-generation managed packages. Availability of individual metadata components remains subject to Salesforce retrieval support.

#### **Accurate Handling of Missing Metadata During Restore**

Improved metadata restore validation when a selected component is absent from the deployment files. Missing members are now identified and reported as failures before deployment is attempted. Corrected path lookup also improves handling of affected metadata types and nested folders. Retry preserves earlier results and avoids redeploying members that remain unavailable. This change improves reporting and processing; it cannot restore metadata files that Salesforce did not return.

#### **Complete Supported nCino Relationships in EZ Restore**

Corrected EZ Restore handling of associated nCino records in orgs with Person Accounts enabled. Previously, affected restores could omit related records that were included by Selective Restore. EZ Restore now applies the Person Account child-selection setting during relationship processing. This allows the supported associated records to be included in the restore scope. The correction applies to the affected archived-data hierarchy in Person Account-enabled Salesforce orgs.

#### **Visible Progress Information for Backup File Downloads**

Restored the progress information icon when Download Files is selected in Backup. Previously, the missing icon prevented access to file-download progress information. The download workflow now provides access to the applicable progress indicator. This makes ongoing backup file downloads easier to monitor. Progress information remains accessible within the existing file-download workflow.

#### **Improved Readability of the Settings Screen**

Resolved overlapping text on the AutoRABIT Vault Settings screen. Previously, affected text could overlap adjacent content and reduce readability. Updated layout styling improves spacing and alignment. Settings information is easier to read and distinguish from nearby controls. The correction applies to the affected Settings screen layout.

#### **Improved Table Layout Across the Application**

Updated table layouts across AutoRABIT Vault. The changes address spacing, column presentation, and horizontal-scrolling concerns. The revised layout improves readability when reviewing tabular information. More consistent table presentation makes job and configuration details easier to scan. The update applies to affected table views across the application.

#### **Consistent Salesforce Org Selection Across Modules**

Improved retention of the selected Salesforce org across applicable modules. Previously, navigation could leave different modules showing inconsistent org selections. The application now maintains the selected org state across modules that share the same context. This helps keep the displayed data aligned with the org shown as selected. The change applies where the same Salesforce org is supported by the destination module.

***

## AutoRABIT Vault 26.2.8

**Release date:** 4 November 2026

#### Improved Reliability for Flow and Workflow Rule Restoration

**Category**: Data Restore

We have resolved an issue that could affect the reactivation of Salesforce Flows and Workflow Rules during restore operations.

Previously, certain timing-related conditions could result in inconsistent activation behavior when restoring these automation components.

**What's improved**:

More consistent reactivation of Flows and Workflow Rules during restore operations.

Reduced risk of unexpected automation states following a restore.

Improved reliability of recovery operations involving Salesforce automation.

**Customer Benefit**: Greater confidence in restoring Salesforce data with less need for manual verification of state of Flows and Workflow Rules after recovery.

#### Corrected Column Alignment in File Upload Diagnostic Reports

**Category**: Data Operations

We have fixed an issue where columns in CSV diagnostic reports generated during file upload operations were not aligned correctly with their corresponding data.

**What's improved**:

Correct alignment of columns and values in diagnostic CSV files.

Improved readability of file upload error reports.

Easier identification and investigation of upload-related issues.

**Customer Benefit**: Administrators can review diagnostic reports more efficiently and troubleshoot file upload issues with greater clarity.

#### Enhanced Platform Stability and Security

**Category**: Platform Improvements

This release includes several backend enhancements designed to strengthen the stability, security, and reliability of AutoRABIT Vault.

**What's improved**:

**Audit reliability**: Enhanced audit-related processing for more consistent and reliable operations.

**Resource management**: Improved handling of system resources to reduce the risk of resource-related issues.

**Concurrent processing**: Strengthened processing reliability when multiple operations execute simultaneously.

**Operational diagnostics**: Refined application logging to support more effective issue investigation.

**Customer Benefit**: A more resilient and dependable platform that supports consistent performance and reliable operations.

These improvements are applied at the platform level and do not require changes to existing customer workflows.

#### Fixed Login Redirection for Subusers

**Category**: User Experience

We have resolved an issue where subusers could be redirected to an unexpected location after successfully signing in to AutoRABIT Vault.

**What's improved:**

Subusers are now directed to the expected application location after authentication.

More consistent navigation following successful login.

**Customer Benefit:** A smoother and more predictable sign-in experience for subusers.

#### Improved Table Alignment and Readability

**Category:** User Interface

We have refined the presentation of tables across the AutoRABIT Vault application to improve readability and visual consistency.

**What's improved:**

Improved alignment of table columns.

More consistent spacing between table elements.

Cleaner presentation of structured information.

**Customer Benefit:** Easier navigation and review of information, particularly in screens that display large amounts of tabular data.

***

## AutoRABIT Vault 26.2.7

**Release date:** 28 October 2026

#### Access Archived Data in Salesforce Without Salesforce Connect

Added an alternative AutoRABIT Vault Connect experience for viewing archived data within Salesforce.

<figure><img src="../../../.gitbook/assets/2 (31).png" alt=""><figcaption></figcaption></figure>

The managed package provides access to archived information without requiring Salesforce Connect or external objects.

Archived data can be explored through supported list, search, and related-record experiences.

<figure><img src="../../../.gitbook/assets/image (5413).png" alt=""><figcaption></figcaption></figure>

This extends access to archived information within familiar Salesforce workflows.

Availability depends on AutoRABIT Vault Connect access and completion of the required connection and managed-package setup.

#### Updated Application Dependencies for Improved Security

Implemented security updates across AutoRABIT Vault. Strengthened application protection. Improved the security of supported operations. These updates are included in this release.

**Accurate Scheduler Attribution in Backup and Archive Emails**

Corrected the execution source shown in scheduled Backup and Archive notification emails. Previously, scheduled executions could display an individual account name in the Triggered by information. Notifications now identify Scheduler as the execution source for jobs started by the scheduler. This makes automated executions easier to distinguish when reviewing job notifications. This correction applies to scheduled Backup and Archive emails.

#### Reliable Reactivation of Salesforce Automation After Data Jobs

Improved automation handling for Restore, Replicate, and Archive jobs that temporarily disable Salesforce automation. Previously, delayed Salesforce deployments could leave Flows and Workflow Rules inactive after processing. Jobs now wait for confirmed automation deactivation before writing or deleting records and verify reactivation afterward. Coordinated handling across parallel jobs reduces the risk of reactivating automation while another job still requires it disabled. Objects are skipped when safe deactivation cannot be confirmed; automatic retry of the deactivation is not performed.

#### Clearer Scheduling Layout for nCino Backup Configuration

Improved the layout of the nCino backup configuration screen. Previously, the scheduler appeared beside the backup options and crowded the configuration area. The scheduler now appears on a separate line below the backup options. Updated spacing and alignment make scheduling controls easier to identify and review. This change applies to the nCino backup configuration creation flow.

#### Open Archived Record Details from Record Names

Added clickable record names to archived-record lists in AutoRABIT Vault Connect. Selecting a record name opens a read-only view of its available archived fields and values. The detail view provides information beyond the fields displayed in the list. Archived details remain accessible even when the original record no longer exists in the live Salesforce org. The record detail experience follows Salesforce Lightning conventions and preserves the read-only nature of archived data.

***

## AutoRABIT Vault 26.2.6

**Release date:** 7 October 2026

#### Improved Object Selection Table Alignment

Corrected the alignment of table headers, values, and action icons on the object selection screen. The Filters and Hierarchy icons now appear consistently beneath their corresponding headers, improving readability and navigation.

#### Enhanced Security Controls Across AutoRABIT Vault Workflows

Strengthened security controls across AutoRABIT Vault administrative and data-processing workflows.

#### Complete Profile Metadata in Full Backups

Resolved an issue that produced empty Profile metadata files in downloaded Full Metadata Backup packages. AutoRABIT Vault now captures and includes complete Profile metadata, ensuring that backup packages contain the information required for inspection and recovery.

#### Authenticated Access for Email Download Links

Added active-session validation to download links delivered through AutoRABIT Vault email notifications. Signed-out recipients are directed to the login page and returned to the download after authentication. This protection covers Backup and Archive downloads, Archival Report ZIP files, Salesforce files, and Compare exports.

#### Search and Compare with Proxy Setup

Confirmed that Search and Compare works in proxy-enabled environments when the required proxy and network permissions are configured. AutoRABIT Vault routes these operations through the configured proxy as designed. Administrators should ensure that the necessary permissions are available.

#### Reliable Restoration of Experience Cloud Metadata

Resolved an issue that could cause Experience Cloud metadata restoration to fail when components listed in the deployment manifest were missing from the generated package. AutoRABIT Vault now includes the required ExperienceBundle and DigitalExperience components consistently when preparing Restore packages.

#### Archival Reports for Azure and Google Cloud Storage

Resolved an issue that prevented archival reports from being generated or downloaded when Azure Blob Storage or Google Cloud Storage was configured. AutoRABIT Vault now generates accessible reports for completed Archive jobs using either supported storage provider.

#### Bulk Clone Masking Rules Across Salesforce Orgs

Added the ability to clone multiple masking rules from one Salesforce org to multiple target orgs in a single operation. AutoRABIT Vault validates compatibility and records the outcome for each selected org, simplifying the rollout of consistent masking configurations across environments.

#### Clone Masking Rules Across Compatible Objects

Added the ability to clone an existing masking rule to compatible fields across multiple Salesforce objects. Users can select a source rule and apply it to fields with the same data type on up to five target objects. AutoRABIT Vault also identifies fields that already have masking rules, helping prevent duplicate configurations.

***

## AutoRABIT Vault 26.2.5

**Release date:** 26 August 2026

#### Complete Metadata Details in Restore Job Summaries

Resolved an issue where Restore job summaries did not display all selected metadata types.\
The summary previously showed only `Network` and `NetworkBranding` in affected restore executions.

AutoRABIT Vault now includes `DigitalExperience`, `DigitalExperienceBundle`, `ExperienceBundle`, and other selected metadata types. This provides an accurate view of the metadata processed by the Restore job.

#### Successful Restoration of NetworkBranding Metadata

Resolved an issue that caused `NetworkBranding` metadata restores to fail with a missing `primaryColor` error.

The failure occurred even when the backup containing the same metadata completed successfully.

AutoRABIT Vault now handles the required field correctly during the EZ Restore operation. This allows `NetworkBranding` metadata to be restored without the previous validation failure.

#### Salesforce Org Reauthentication Using Valid Client Credentials

Resolved an incorrect **Invalid Client ID and Client Secret** error during Salesforce org reauthentication. The issue affected existing orgs configured through the Client Credentials authentication flow. AutoRABIT Vault now validates the provided Client ID and Client Secret correctly during reauthentication. This prevents valid Salesforce org connections from being rejected unnecessarily.

#### Improved Timeout Handling for Large Live Data Masking Jobs

Resolved an issue causing Live Data Masking jobs to fail when large Salesforce queries timed out.\
Previously, AutoRABIT Vault repeated the same query until all retry attempts were exhausted. AutoRABIT Vault now retries timed-out queries only once and retrieves the remaining records sequentially. This improves completion reliability and reports timeouts accurately instead of displaying **No records found**.

#### Incremental Record Selection for Scheduled Live Data Masking

Added incremental record selection for scheduled and manual Live Data Masking jobs.\
Each run can process newly created records, newly updated records, both record types, or all records. Scheduled executions identify eligible records using the previous successful run and process each qualifying record only once. This reduces processing time, Salesforce API usage, and repeated masking of unchanged records.

#### Retry Failed Records in Live Data Masking Rollback Jobs

Added a **Retry** option for failed Live Data Masking rollback jobs.\
AutoRABIT Vault retries only the records that failed during the selected rollback without reprocessing successful records. The retry results identify newly successful records, remaining failures, and the associated failure details. Retry remains available while the rollback data is retained for seven days, reducing API usage and manual reprocessing.

***

## AutoRABIT Vault 26.2.4

**Release date:** 12 August 2026

#### Incremental Backup Support for Login History

AutoRABIT Vault now supports incremental backups for **Login History**, capturing only records added or modified since the previous backup. This enhancement improves backup efficiency and reduces processing time.

#### System Details Displayed in the System Limits Tab

The System Limits tab now displays system details, providing greater visibility into the underlying infrastructure.

#### Object Search by API Name in Masking Rules

The object search field now supports identifying objects by their API names during masking rule creation. This enhancement makes it easier to find and select the required objects.

#### Notification Origin Instance Tracking

Notifications now identify the specific instance from which they originated, improving traceability across multiple instances.

#### Activity Logs Missing from Downloaded CEF Files

Fixed an issue where downloaded CEF files did not contain activity logs for the selected one-month date range.

#### Expired SAML Credentials Message Updated

Updated the message displayed for expired SAML credentials to provide clearer and more helpful information.

#### Improved Support for Missing Synthetic Data Configurations

AutoRABIT Vault now remains operational when the Synthetic Data masking configuration or Synthetic Data Generator settings are unavailable for on-premises instances.

***

## AutoRABIT Vault 26.2.3

**Release date:** 29 July 2026

#### Optimized Processing for Salesforce Objects with Base64/Binary Fields

Extended Synthetic Backup optimization to additional Salesforce objects containing Base64/Binary fields, including EventLogFile, StaticResource, and QuoteDocument. This enhancement reduces processing delays caused by large binary fields and improves backup performance.

#### Product Rebranding: “Vault” to “AutoRABIT Vault”

Updated applicable “Vault” references to “AutoRABIT Vault” across the application. The change covers the UI, authentication pages, emails, logs, reports, API responses, tooltips, and branding assets, including an updated product logo aligned with the latest design standards.

#### Authentication Grant Type Switching

Added the ability to switch an existing Salesforce org connection between Authorization Code and Client Credentials without re-registering the org. Existing configurations remain preserved, confirmation is required before switching, and unsuccessful attempts retain the previous working authentication setup. All changes are captured in the audit logs.

***

## AutoRABIT Vault 26.2.2

**Release date:** 22 July 2026

#### OAuth Client Credentials Flow for Salesforce Org Connection

AutoRABIT Vault now supports connecting Salesforce orgs using the OAuth Client Credentials Flow. Administrators can authenticate AutoRABIT Vault with Salesforce through a connected app without requiring interactive user login, enabling seamless machine-to-machine integration for automated backup, restore, and masking operations.

#### Support for Salesforce Refresh Token Rotation (Local External Client Apps)

AutoRABIT Vault now handles Salesforce's Refresh Token Rotation for Local External Client Apps (ECAs). When Salesforce issues a new refresh token during an access token refresh, AutoRABIT Vault securely persists the updated token and continues authentication without manual intervention. This ensures uninterrupted operations and compliance with Salesforce's latest OAuth security requirements.

***

## AutoRABIT Vault 26.2.1

**Release date:** 15 July 2026

#### Search & Compare Logs Downloaded in CSV Instead of ZIP Format

Fixed an issue where downloading logs from the Search & Compare Job History page produced a CSV file instead of the expected ZIP format. Logs are now correctly downloaded as a ZIP archive containing the complete log files.

#### Live Data Masking Job Failing in GCP and Azure Setups

Resolved an issue where Live Data Masking jobs failed in GCP and Azure environments despite records being processed successfully. The failure was caused by a missing log file during the cloud storage upload step. Jobs now complete successfully across all supported cloud setups.

#### Fixed an Issue With Sub-User Creation

Fixed a critical issue where adding sub-users failed. The user is now correctly populated during user creation, ensuring users can be added without errors.

#### Support for S3 Bucket Versioning

AutoRABIT Vault now supports Amazon S3 bucket versioning as an additional security measure to protect backup files from accidental overwrites or deletions.

Customers using their own S3 storage buckets are strongly encouraged to enable the required versioning permissions in the bucket’s IAM policy to improve backup resilience and recoverability.

For the recommended IAM policy updates, refer to the following documentation:

[S3 IAM Policy Permissions | AutoRABIT Knowledge Base](https://knowledgebase.autorabit.com/product-guides/vault/vault-faqs/common-restore-errors-and-solutions/s3-iam-policy-permissions#step-6-add-the-s3-versioning-permissions-to-the-existing-policy)\
[DT-13716: Ignore Bucket Version check validationDone](https://autorabit.atlassian.net/browse/DT-13716)

***

## AutoRABIT Vault 26.2.0

**Release date:** 8 July 2026

#### Salesforce Data Anomaly Detection and Recovery

AutoRABIT Vault now includes Salesforce data anomaly detection and recovery capabilities. This enhancement helps identify unusual Salesforce data changes, review anomalies through dashboards and alerts, and recover affected records with greater precision.

<figure><img src="../../../.gitbook/assets/1 (15).png" alt=""><figcaption></figcaption></figure>

#### Context-Aware Synthetic Data Masking

AutoRABIT Vault now supports synthetic data masking. Masked values are generated based on the original data type, such as names, email addresses, and phone numbers, that are realistic while helping protect sensitive information.

<figure><img src="../../../.gitbook/assets/Synthetic Data Gen.png" alt=""><figcaption></figcaption></figure>

#### Pattern-Based Field Masking

Pattern-based field masking has been added to support more precise protection of sensitive data. This enhancement identifies and replaces only the sensitive portions of field values, such as embedded email addresses, account numbers, and other sensitive text.

<figure><img src="../../../.gitbook/assets/Pattern Based Masking.png" alt=""><figcaption></figcaption></figure>

#### Secure AutoRABIT Vault APIs for AutoRABIT Tool Integrations

Secure AutoRABIT Vault APIs have been introduced to support machine-to-machine integrations with other AutoRABIT tools. These APIs enable external workflows to trigger AutoRABIT Vault jobs, track job progress, and retrieve results more efficiently.

<figure><img src="../../../.gitbook/assets/Token Gen.png" alt=""><figcaption></figcaption></figure>

#### Enhanced Log Segregation

Log files are now enhanced for faster troubleshooting, more targeted support investigations, and more efficient audit-related analysis.

#### AWS SDK Upgrade

AWS SDK is upgraded to address known vulnerabilities and long-term maintainability.

#### Column Adjustment and View Customization

Supported AutoRABIT AutoRABIT Vault views now allow columns to be resized and selected based on preference. This improves readability and helps focus on the most relevant information in table-based views.

#### Full Backup Execution Reliability for Sandbox Orgs

An issue where full backup jobs for sandbox orgs could remain stuck for an extended period has been resolved. This improves backup reliability and reduces interruptions caused by long-running jobs.

***

## AutoRABIT Vault 26.1.9

**Release date:** 24 June 2026

**Sandbox Backup — Incorrect Failure Status on Partial Component Errors**\
Addressed an issue in the AutoRABIT Vault Sandbox Backup module where a backup job was reported as **Failed** even when the majority of components were successfully backed up. The failure was triggered by specific error types in individual components, causing the entire job status to reflect as a complete failure rather than a partial success. This fix improves the accuracy and clarity of backup job status reporting.

**Backup Module: Toggle State Retention on the Data Tab**

Fixed an issue in the Backup module where changing the ON/OFF toggle on the **Data** tab incorrectly redirected the view to the **MetaData** tab. The **Data** tab now remains active after the toggle state is updated.

***

## AutoRABIT Vault 26.1.8

**Release date:** 10 June 2026

**Backup Configuration Retention Period Fix**

Fixed a validation issue where the Backup Configuration retention field was restricted to a maximum of 9 years. Users can now configure retention values up to 99 years, enabling proper long-term retention policies.

AutoRABIT **Vault Replicate Job Schedule Issue**

Fixed an issue where scheduled Replication Jobs were not triggering at their configured times. Customers who configured a Replication Job with a daily schedule and specific interval observed that the job would not trigger as expected.

***

## AutoRABIT Vault 26.1.7

**Release date:** 3 June 2026

**Export AutoRABIT Vault User List with Access & Login Details**

AutoRABIT Vault Admins can now export the complete list of users along with key access and activity details. This enables faster user access reviews, simplifies compliance and audit reporting, and reduces dependency on support for user access reports.

**AutoRABIT** **Vault Logging Out Immediately After Login**

Fixed an issue where AutoRABIT Vault was logging users out immediately after a successful login, preventing access to the application entirely.

**Email Messages & Campaign Members Failing During Replication**

Resolved replication failures for Email Messages and Campaign Members. Email Messages and Campaign Members are failing with errors, even though the associated Leads and Contacts were successfully created in the target org. Cross-reference ID resolution during replication has been corrected.

**Corrupted Log Files for Failed Records**

Fixed an issue where downloading failed records log files resulted in corrupted files that could not be opened in Excel or CSV viewers. The root cause was a file format mismatch; now the log files will be downloaded in a format that opens correctly without manual renaming or extraction.

**Search & Compare Job History Table Data Misalignment**

Fixed a display issue in the Search & Compare Job History page where table data was misaligned with column headers. Row values appeared under incorrect columns, and Job Info icons were stacked vertically instead of being aligned with their respective rows. The table now renders correctly with proper column alignment.

**Schema Settings Lost When Saving Replication Configuration**

Fixed a bug where saved schema settings were lost after editing and saving a Replication Configuration. If a schema was already associated with a config and the user edited other fields, the schema would be silently removed upon saving. Schema selections are now correctly preserved across edits.

***

## AutoRABIT Vault 26.1.6

**Release date:** 20 May 2026

**Restore Summary Not Visible in** AutoRABIT **Vault Job**

Fixed an issue where the Restore Summary was not visible in the AutoRABIT Vault job.

**Backup Jobs Not Loading in the Replicate Module**

Resolved an issue where Backup Job details were not displayed in the Replicate module. The issue was caused by a missing null check in the backend query, which prevented backup job information from loading correctly.

***

## AutoRABIT Vault 26.1.5

**Release date:** 6 May 2026

**Enhance Authentication Event Logging with Detailed Failure Reasons**

* Enhanced the authentication logging framework to capture granular failure reasons for all authentication attempts across UI login, API, and service-to-service flows. Logs follow a structured CEF format and are searchable by username, customerId, failureReason, and timestamp.

**Upgrade Salesforce APIs to Spring '26 (v66)**

* Upgraded all Salesforce APIs from the current version to v66 (Spring '26) to leverage new capabilities, improved performance, and stay compliant with customer Salesforce org versions.

**Field-Level Restoration Not Working as Expected**

* Fixed an issue where field-level restoration from a compare job failed to restore blank/null values when using the "Select field" option, even with "Override data with blank values" enabled. Full-record restoration worked correctly; the fix ensures field-level selection also honors the override setting.

**Schema Search Showing "Path Not Found"**

* Fixed an issue in Archive Configuration where searching for parent or child schemas incorrectly displayed a "Path Not Found" message instead of the expected schema hierarchy results.

**Backup Configuration Screen Freezing on Object Deselection**

* Fixed a UI freeze that occurred when selecting/deselecting Data or Metadata objects during Backup and Replication configuration setup.

***

## AutoRABIT Vault 26.1.4

**Release date:** 29 April 2026

**Replication Job Configuration — Target Org Update Issue**\
Resolved an issue where modifying a Replication Job Configuration to update the Target Org resulted in an "Invalid Request" error, requiring the job to be recreated. Additionally, records uploaded via CSV were not displaying correctly during edit. Both issues have been addressed, allowing seamless updates and proper data visibility.

**Accounts Backup Download Issue**\
Fixed a problem where downloading the Accounts object from a backup job failed with a request error, causing the loading process to stall indefinitely. The download process now completes successfully across environments.

**Activity Log User Information Display**\
Addressed an intermittent issue where Activity Log entries displayed null values instead of the associated user details. User information is now consistently captured and displayed correctly.

**Archive Deletion Navigation Behavior**\
Corrected the navigation flow after deleting a configuration from the Archive section. The interface now remains within the Archive view instead of redirecting to another section.

***

## AutoRABIT Vault 26.1.3

**Release date:** 22 April 2026

**Configurable** **Session Timeout**\
Administrators can now define session timeout duration from **Settings → General**. The configured value is centrally enforced for all users during authenticated API sessions.

* Applies to all users within the customer environment
* Enforced from the next login session onward
* Does not impact already active sessions

This enhancement improves session management and security control across the organization.

**High‑Frequency Logging**

Introduces fine-grained logging for storage operations to enhance troubleshooting and observability of I/O operations to storage.

**Backup Logging Improvements**

Refined logs to provide clearer insights into backup status processes, balancing visibility and log volume.

**Enhanced Audit Logging for User Sessions & Role Changes**

Added detailed audit logs for user sessions and role management activities to improve traceability for compliance and security.

**Backup Performance Improvement**

Optimized rich text field processing during backup to significantly reduce backup runtime, especially for orgs with extensive rich text content.

**Restore Fix — Hierarchical Child Object Not Processed**

Corrected an issue where restore jobs were not processing child objects in hierarchical schemas, ensuring complete data restoration.

**Improved Backup Status Reporting**\
Addressed an issue where the overall backup summary status did not align with the detailed component-level results. In some cases, components marked as failed in the summary were shown as successful in the detailed view. Additionally, certain data sets incorrectly reported errors despite having no records.

This fix ensures:

* Consistency between summary and detailed backup statuses
* Accurate reporting of component-level results
* Proper handling of empty data sets, eliminating false error indications

***

## AutoRABIT Vault 26.1.2

**Release date:** 8 April 2026

**AutoRABIT Vault On‑prem search & compare failure**

* Resolved failures in AutoRABIT Vault On‑prem search and compare jobs to ensure jobs complete successfully.

**Partial child records Fetched When “Include All Child Objects” selected**

* Corrected Replicate behavior so “Include All Child Objects” now processes all expected child records.

**Resolved Data Type Mismatch in Search Jobs**

Fixed an issue where data type mismatches between source data and schema caused errors during Search job execution.

**Masking info icon shown without rules**

* Updated UI to hide the masking info icon when no masking rules are configured.

**Slow compare jobs for same dataset**

* Improved Search & Compare performance where compare jobs were taking significantly longer than earlier runs on the same dataset.

**Restore module missing for sub‑user**

* Identified that the missing module issue was caused by insufficient permissions, and enhanced the error handling to display a clear and informative message indicating the permission constraint.

**nCino backup retention mismatch**

* Aligned backup retention details so configuration and edit views show consistent values for nCino backups.

**Sub‑user org registration failure**

* Resolved issues causing org registration to fail for sub‑users.

**Date range masking timestamp shift**

* Fixed a defect where date range masking altered the timestamp for datetime records.

**“Edit Client Keys” auth flow issues**

* Addressed authentication flow problems in the “Edit Client Keys” screen to provide a reliable sign‑in experience.

**Retention period edit view mismatch**

* Corrected retention period editing so years, months, and days are all displayed consistently instead of only days.

**No max limit shown for retention period**

* Added validation/feedback so the maximum allowed retention limit is enforced and clearly shown.

**Task restore records mismatch**

* Fixed Task Restore so it now restores the correct set of records as expected.

**Date range masking issues in Replicate & Live Masking**

* Resolved date range masking inconsistencies affecting both Replicate and Live Data Masking configurations.

**Synthetic backup record count higher than actual**

* Fixed synthetic backup logic so generated record counts now align with actual data volumes.

**AutoRABIT Vault on‑prem checklist**

* Introduced/updated an on‑prem validation checklist for AutoRABIT Vault deployments to standardize setup and verification.

**Performance degradation in parallel Search & Compare**

* Optimized system resources and job handling to reduce CPU, memory, and I/O bottlenecks during parallel Search & Compare jobs.

**Errors when exporting >100K records**

* Resolved authentication issues that caused errors when exporting large datasets

***

## AutoRABIT Vault 26.1.1

**Release date:** 25 March 2026

**Range-Based Date Masking for Sensitive Date Fields**\
Introduced range‑based date masking for sensitive date fields, enabling more flexible and realistic anonymization by shifting dates within configurable ranges.

<figure><img src="../../../.gitbook/assets/1 (1) (1).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/2 (1) (1).png" alt=""><figcaption></figcaption></figure>

**Error while creating backup config with filter**\
Fixed an error occurring when creating backup configurations with filters, so filtered backup configs can now be created reliably.

**Intermittent archive job failure**\
Resolved intermittent archive job failures caused by “Failed to write backup to storage” errors, improving archive job reliability.

**Live Data Masking - Auto-delete of Local Masking Rules**\
Fixed an issue where local masking rules were not automatically deleted when their associated Live Data Masking configuration was removed, preventing leftover rules.

**Search bar missing in field selection during configuration creation**\
Added the missing search bar in the field selection section when creating Search & Compare configurations, making it easier to find and select fields.

**Order of latest snapshot records in compare screen**\
Adjusted snapshot ordering on the compare screen, so the latest snapshot records now display in the correct lower section, improving readability of comparisons.

**Backup download email content mismatch**\
Corrected the email template triggered for backup downloads so its content now accurately reflects the download action rather than showing backup summary text.

**Search & Compare | Improved Failure Messaging**\
Improved failure messaging by displaying a clearer message “Job failed. Please review the job logs for more details”, within the job details view, guiding users to review job logs for more information when a job fails.

**Case Sensitivity toggle in Search & Compare**\
Added a case sensitivity toggle in Search & Compare, allowing users to choose whether text comparisons are case‑sensitive or case‑insensitive.

**Metadata restore issues**\
Introduced a rollback capability for failed jobs, enabling recovery of missing files and resolution of metadata-related errors.

**Environment-based backup retention policy**\
Implemented environment‑based backup retention policies, allowing distinct retention behavior for Production versus Sandbox environments and correcting existing sandbox retention settings.

**Reports failing to replicate in target org**\
Fixed a problem that caused certain reports to fail replication to target orgs, improving reliability and coverage for report replication.

**Compare job stuck “In Progress” with lengthy Customer ID**\
Resolved an issue where compare jobs could remain stuck “In Progress” when the Customer ID was unusually long, improving job completion reliability.

**Boolean config field accepts uppercase value without validation**\
Improved validation for boolean configuration fields in Search & Compare so invalid uppercase values are no longer accepted without proper validation.

**Config updates not reflected in the generated query**\
Fixed an issue where updates to the selected object in Search & Compare configuration edits were not reflected in the generated query, ensuring configuration changes take effect correctly.

**Provided Retry option for Live Data Masking**\
Introduced a Retry option for Live Data Masking jobs, allowing users to quickly rerun failed masking operations without recreating the configuration.

**Unable to access/login to** AutoRABIT **Vault**\
Fixed a login issue that prevented some users from accessing AutoRABIT Vault, improving authentication stability and reducing access errors.

**Restore seems stuck**\
Resolved an issue where certain restore jobs are not retaining the partial selection of the records. After the fix is rolled-out the partial selection of the records is being retained.

**Unable to replicate files larger than 10MB**\
Fixed an issue that prevented replication of files larger than 10 MB, ensuring large files are now handled correctly during replication.

***

## AutoRABIT Vault 26.1.0

**Release date:** 4 March 2026

**Search Across Backups and Archives**

AutoRABIT Vault now enables advanced searches across Backups and Archives within a selectable six-month time span using an intuitive query builder. Users can define specific criteria, execute the search configuration, and identify data from Archives & Backups.

<figure><img src="../../../.gitbook/assets/1 (12).png" alt=""><figcaption></figcaption></figure>

The feature allows comparison of selected snapshots to pinpoint changes across Orgs based on the defined criteria. Once differences are identified, the **Review and Restore** capability enables targeted data restoration, ensuring precise recovery of required records.

<figure><img src="../../../.gitbook/assets/2 (12).png" alt=""><figcaption></figcaption></figure>

This enhancement streamlines historical data analysis and controlled restoration from backups and archives.

<figure><img src="../../../.gitbook/assets/3 (12).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**Note:**

The **Search & Compare** functionality is supported only for data available in **AWS S3**. Data stored outside AWS S3 is not supported for Search & Compare operations.
{% endhint %}

**Salesforce Org Registration – Enhanced to Support External Client Apps**

Updated the Salesforce Org registration flow to use OAuth 2.0 aligned with Salesforce’s requirement to support OAuth flow through External Connected Apps. The enhanced guided setup enables secure onboarding of Production and Sandbox environments with real-time validation, encrypted credential storage, automatic token management, actionable error guidance, environment health visibility, and complete audit logging.

#### Multi-Factor Authentication – QR Code Display

Resolved an issue where the QR code was not displayed during the multi-factor authentication (MFA) setup process. This fix ensures that the QR code is properly generated and available during authentication setup, allowing users to complete MFA configuration successfully.

<figure><img src="../../../.gitbook/assets/image (4809).png" alt=""><figcaption></figcaption></figure>

**SSO Login – SAML Issuer Handling Fix**

Resolved an issue where users could encounter login failures when authenticating through SSO due to improper handling of the SAML issuer during validation. The authentication process has been updated to correctly process the issuer value, ensuring successful login when the required attributes are provided by the Identity Provider.
