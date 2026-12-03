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

### **Benefits**

* Consistent validation experience across ARM workflows.
* Clear and actionable error messages.
* Easier identification of missing or invalid information.
* Reduced configuration errors and manual effort.
* Improved usability without affecting existing workflow functionality.

**Note:** These enhancements are available exclusively in the New UI.
