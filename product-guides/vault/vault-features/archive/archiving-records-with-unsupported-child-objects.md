# Archiving Records with Unsupported Child Objects

### Overview

Certain Salesforce child objects cannot be backed up due to Salesforce query restrictions. Archiving their parent records may result in cascade deletion of these child records without a backup in Vault.

### Affected Objects

* **NetworkUserHistoryRecent:** Salesforce allows queries for only one site user at a time.
* **FeedSignal:** Salesforce does not support direct queries.
* **Other restricted objects:** Objects that return "Implementation restriction" or "does not support query" errors.

**Note:** ActionableListMember is now supported through the mandatory Salesforce query filter.

### Archive Behaviour

* **Manual approval:** Vault displays affected child objects and their failure reasons. Users must select **"I understand and want to continue"** before proceeding with deletion.
* **Automatic deletion:** Vault proceeds with deletion for recognised Salesforce query restrictions and records the warning in the job log.
* **Other backup failures:** Connection issues, insufficient permissions or other capture failures involving cascade-delete children block deletion of the affected parent records.

### Logging and Audit

* **Job Log:** Records affected objects, failure reasons, warning acceptance or automatic deletion details.
* **Activity Log:** Records the user, timestamp, archive details and affected objects upon manual warning acceptance.

### Limitations

* **Recovery:** Unbacked child records cannot be restored from Vault, even when their parent records are restored. Salesforce Recycle Bin recovery may be possible.
* **Automatic deletion:** No user acceptance is required, and warnings are recorded only in the job log.
* **Warning scope:** Only cascade-delete child objects, including nested children, trigger warnings.
* **Hierarchical backups:** Unsupported objects are logged and displayed with zero records and no error on the backup results screen.
* **Error classification:** Unrecognised Salesforce query restriction errors are treated as backup failures and block affected parent deletion.
* **Object accessibility:** Missing permissions or licences (`INVALID_TYPE`) block affected parent deletion. Users must resolve the issue and rerun the archive.
* **FeedSignal:** Remains unsupported because Vault does not currently support its required parent subquery.

### Important Note

Users should carefully review warnings before approving deletion, as child records that were not backed up cannot be restored from Vault.

Archives without affected child objects continue to follow the existing archive process.
