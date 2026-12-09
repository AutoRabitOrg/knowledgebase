# Automatic Picklist Value Cleanup

### **Overview**

ARM introduces a configurable setting, **Automatically Clean Up Deactivated Picklist Values**, allowing administrators to enable or disable the automatic removal of deactivated picklist value references from affected Record Types during metadata processing.

The setting is **enabled by default** for all customers, preserving the existing automatic cleanup functionality. Administrators can disable this setting if they prefer ARM to process only the selected metadata without automatically modifying additional Record Types for picklist cleanup.

**Availability:** Classic and New UI.

### **Configure Automatic Picklist Value Cleanup**

#### **New UI**

1. Log in to ARM as an administrator.
2. Navigate to **Settings → My Account → Salesforce Settings**.
3. Locate the **Automatically Clean Up Deactivated Picklist Values** setting.
4. Enable or disable the toggle based on your organization's requirements.
5. Save the changes.

<figure><img src="../../.gitbook/assets/Screenshot 2026-12-09 at 11.14.42.png" alt="" width="563"><figcaption></figcaption></figure>

#### **Classic UI**

1. Log in to ARM as an administrator.
2. Navigate to **Admin → My Account → Salesforce Settings**.
3. Locate the **Automatically Clean Up Deactivated Picklist Values** setting.
4. Select or deselect the checkbox based on your organization's requirements.
5. Save the changes.

<figure><img src="../../.gitbook/assets/Screenshot 2026-12-09 at 11.22.23.png" alt=""><figcaption></figcaption></figure>

### **Configuration Behavior**

| Setting               | ARM Behavior                                                                                                                                                                |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Enabled (Default)** | ARM automatically identifies deactivated picklist values, removes their references from affected Record Types, and includes the updated Record Types in the commit package. |
| **Disabled**          | ARM processes only the metadata selected by the user without automatically scanning, modifying, or including additional Record Types for picklist cleanup.                  |

#### **When Enabled**

ARM continues to perform the existing automatic cleanup functionality:

* Identifies deactivated picklist values.
* Scans associated Record Types.
* Removes references to deactivated picklist values.
* Includes affected Record Types in the commit package.
* Preserves unaffected metadata.

#### **When Disabled**

ARM restores the previous metadata processing behavior. Additional Record Types are not automatically scanned, modified, or included in the commit package solely for picklist cleanup.

### **Example**

Consider a Salesforce picklist field named **Status** with the following values:

| Picklist Value | Status      |
| -------------- | ----------- |
| New            | Active      |
| In Progress    | Active      |
| Completed      | Active      |
| Pending Review | Deactivated |

Assume the **Pending Review** value is referenced in multiple Record Types.

| Scenario                   | Result                                                                                                                           |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Automatic cleanup enabled  | ARM removes references to Pending Review from affected Record Types and includes the updated Record Types in the commit package. |
| Automatic cleanup disabled | ARM processes only the selected metadata without automatically removing Pending Review references from additional Record Types.  |

### **Important Considerations**

* The setting is enabled by default for all customers.
* Only users with appropriate administrative permissions can modify the setting.
* The configuration applies at the organization level to all applicable users.
* Configuration changes apply to subsequent applicable metadata processing operations.
* Changing the setting does not modify previously committed metadata.
* Existing automatic cleanup functionality remains unchanged when the setting is enabled.
* Unrelated metadata processing operations remain unaffected.

### **Benefits**

* Greater administrative control over automatic metadata cleanup.
* Flexibility to choose between automatic cleanup and previous metadata processing behavior.
* Control over the inclusion of additional Record Types in commit packages.
* Backward compatibility with existing automatic cleanup functionality.
