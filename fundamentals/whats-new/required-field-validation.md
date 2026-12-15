# Required Field Validation

### **Overview**

ARM has enhanced required field validation across multiple workflows in the New UI to provide a more intuitive and user-friendly experience.

These enhancements help users easily identify missing or invalid information, understand validation errors, and complete their configurations before proceeding with an action.

### **Enhanced Validation Behavior**

The following improvements apply across supported workflows:

* **Required Field Highlighting:** Highlights missing or invalid mandatory fields when users attempt to proceed.
* **Inline Error Messages:** Displays clear and meaningful validation messages alongside the affected fields.
* **Automatic Navigation:** Automatically scrolls to and focuses on the first field requiring attention.
* **Dynamic Error Clearance:** Validation messages disappear when users provide valid inputs.
* **Informative Tooltips:** Explains why an action button is unavailable, helping users understand the reason and take appropriate action.

### **Supported Workflows**

#### **1. External Pull Request Creation**

When users click **Create Pull Request** without providing the required information, ARM highlights the missing or invalid fields, displays inline error messages, and automatically navigates to the first field requiring attention.

Tooltips provide additional guidance when the **Create Pull Request** button is unavailable.

<figure><img src="../../.gitbook/assets/image (830).png" alt="" width="375"><figcaption></figcaption></figure>

#### **2. Get Org Differences**

When users click **Save** or **Save and Run** without completing the required fields or run configurations, ARM highlights the affected fields and displays relevant validation messages.

Tooltips explain why an action is unavailable, helping users resolve validation errors before saving or running Org Differences.

<figure><img src="../../.gitbook/assets/image (834).png" alt=""><figcaption></figcaption></figure>

#### **3. Release Label Creation and Editing**

When users click **Save** without completing the required information, ARM highlights the affected fields and displays inline validation messages.

Additionally, ARM provides validation feedback when fewer than two revisions are selected. Tooltips explain why the **Save** button is unavailable.

<figure><img src="../../.gitbook/assets/image (871).png" alt=""><figcaption></figcaption></figure>

#### **4. Create Module**

Enhanced required field validation in the **SFDX → Modularization → Create module** workflow.

When users click **Next** or **Save module**, ARM highlights all missing or invalid required fields across both module creation steps and displays inline validation messages.

Additionally, ARM provides validation feedback when no metadata components are selected. Tooltips explain why the **Next** or **Save module** button is unavailable during processing.

<figure><img src="../../.gitbook/assets/image (878).png" alt=""><figcaption></figcaption></figure>

#### **5. Static Code Analysis**

Enhanced required field validation in the **Reports → Static Code Analysis → New static code analysis** workflow.

When users click **Create** without completing the required information, ARM highlights the missing or invalid fields and displays inline validation messages, including fields required for the selected source type.

Tooltips explain why the **Create** button is unavailable during processing.

<figure><img src="../../.gitbook/assets/image (877).png" alt=""><figcaption></figcaption></figure>

#### **6. Mail Extensions**

Enhanced required field validation in the **Global Settings → My Account → Mail Extensions** workflow.

When users click **Save** without providing valid extension names, ARM highlights the affected fields and displays inline validation messages beneath each missing or invalid extension name.

Tooltips explain why the **Add Extension** or **Save** button is unavailable.

<figure><img src="../../.gitbook/assets/image (872).png" alt=""><figcaption></figcaption></figure>

You can add this enhancement as **Section 7 – Plugin Configuration** under the **Supported Workflows** section of the existing **Required Field Validation** KB.

The overview, common validation behavior, benefits, and availability sections can remain unchanged.

#### **7. Plugin Configuration**

Enhanced required field validation in the **Global Settings → My Account → Plugins → Configure Plugin** workflow.

When users click **Save**, **Upload and Save**, or **Test Connection** without completing the required information, ARM highlights all missing or invalid fields and displays inline validation messages based on the selected plugin's configuration requirements.

Tooltips explain why an action is unavailable during processing, helping users understand and resolve configuration errors before saving or testing the plugin connection.

<figure><img src="../../.gitbook/assets/Screenshot 2026-12-09 at 14.42.42.png" alt="" width="188"><figcaption></figcaption></figure>

#### **8. SCA Validation Criteria**

Enhanced required field validation in the **Global Settings → My Account → Validation Criteria → Static Code Analysis** workflow.

When users click **Save** without completing the required validation criteria, ARM highlights all missing or invalid rule fields, including **Priority, Operator, and Value**, where applicable to the selected SCA tool, and displays inline validation messages.

Tooltips explain why the **Save** button is unavailable during processing.

<figure><img src="../../.gitbook/assets/Screenshot 2026-12-09 at 14.47.02.png" alt=""><figcaption></figcaption></figure>

#### **9. Approval Settings**

Enhanced required field validation in the **Global Settings → My Account** section across the following approval settings:

* **Deployment – Approval Settings:** Validates Salesforce Org, Level 1 approver, and Level 2 approver.
* **Data Deployment – Approval Settings:** Validates Salesforce Org, Level 1 approver, and Level 2 approver.
* **Feature Commit – Approval Settings:** Validates Repository, Branches, Level 1 approver, and Level 2 approver.

When users click **Save** without completing the required information, ARM highlights all missing or invalid fields across the configured approval rows and displays inline validation messages.

Tooltips explain why the **Save** button is unavailable during processing.

<figure><img src="../../.gitbook/assets/Screenshot 2026-12-09 at 14.48.35.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Screenshot 2026-12-09 at 14.48.54.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Screenshot 2026-12-09 at 14.49.15.png" alt=""><figcaption></figcaption></figure>

#### **10. ALM Settings**

Enhanced required field validation in the **Global Settings → My Account → ALM Settings** workflow.

When users attempt to validate or save their Jira OAuth configuration without completing the required information, ARM highlights missing or invalid **Client ID** and **Client Secret** fields and displays inline validation messages.

A tooltip explains why the **Save** button remains unavailable until the Jira settings are successfully validated.

<figure><img src="../../.gitbook/assets/Screenshot 2026-12-09 at 14.50.57.png" alt=""><figcaption></figcaption></figure>

#### **11. User Management**

Enhanced required field validation in the **Settings → Manage User** section across the **Create User, Edit User, and Reset Password** workflows.

When users submit these forms without completing the required information, ARM highlights all missing or invalid fields and displays inline validation messages.

Additionally, the Reset Password workflow provides clear feedback on password policy requirements and password mismatches. Tooltips explain why an action is unavailable, where applicable.

<figure><img src="../../.gitbook/assets/image (817).png" alt="" width="375"><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (884).png" alt="" width="375"><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (892).png" alt="" width="375"><figcaption></figcaption></figure>

#### **12. Role Management**

Enhanced required field validation in the **Settings → Roles → Create/Edit Role** workflow.

When users click **Save** without providing a valid role name or selecting the required permissions, ARM highlights the affected fields or sections and displays inline validation messages.

Tooltips explain why the **Save** button is unavailable, where applicable.

<figure><img src="../../.gitbook/assets/image (893).png" alt="" width="375"><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (896).png" alt="" width="375"><figcaption></figcaption></figure>

#### **13. Repository Registration**

Enhanced required field validation in the **Settings → Repository Manager → Register Repository** workflow.

When users click **Save** without completing the required information, ARM highlights all missing or invalid fields and displays inline validation messages based on the selected SCM provider and authentication type.

Tooltips explain why an action is unavailable, helping users resolve configuration errors before registering a repository.

<figure><img src="../../.gitbook/assets/image (902).png" alt="" width="375"><figcaption></figcaption></figure>

#### **14. Repository Tags**

Enhanced required field validation in the **Settings → Repository Manager → Tags** section across the **Create Tag** and **Register Tag** workflows.

When users click **Create** or **Register** without completing the required information, ARM highlights missing or invalid fields, including branch name, tag name, tag selection, and metadata folder path, where applicable.

Tooltips explain why an action is unavailable, helping users resolve validation errors before creating or registering tags.

<figure><img src="../../.gitbook/assets/image (918).png" alt="" width="375"><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (919).png" alt="" width="375"><figcaption></figcaption></figure>

#### **15. ALM Registration**

Enhanced required field validation in the **Settings → ALM → Register ALM** workflow.

When users click **Save** or **Validate and Save** without completing the required information, ARM highlights all missing or invalid fields and displays inline validation messages based on the selected ALM type.

Tooltips explain why an action is unavailable, helping users resolve configuration errors before registering an ALM connection.

<figure><img src="../../.gitbook/assets/image (923).png" alt="" width="375"><figcaption></figcaption></figure>

### **Benefits**

* Consistent validation experience across ARM workflows.
* Clear and actionable error messages.
* Easier identification of missing or invalid information.
* Reduced configuration errors and manual effort.
* Improved usability without affecting existing workflow functionality.

**Note:** These enhancements are available exclusively in the New UI.
