# Schedule a Deployment

**Overview**

The Scheduled Deployments with Approval Workflow feature in AutoRABIT ARM allows users to schedule Salesforce deployments for a specific date, time, and time zone.

This feature enables organizations to automate deployment execution during planned release windows, maintenance periods, or non-business hours without requiring manual intervention at the scheduled time.

For deployments requiring approval, ARM follows the existing L1/L2 approval workflow, ensuring that all required approvals are completed before the scheduled deployment executes.

Users can also schedule deployments after successful validation, modify existing deployment schedules, cancel scheduled deployments, or initiate immediate deployment when required.

**Availability:** Available to all customers using the New UI. No additional feature enablement is required.

**Module:** Deployment.

### **Key Features**

* **Schedule Deployments:** Configure deployments to execute automatically at a specified date, time, and time zone.
* **Approval Workflow Integration:** Supports existing L1/L2 approval processes before deployment execution.
* **Post-Validation Scheduling:** Schedule actual deployments after successful deployment validation.
* **Edit Scheduled Deployments:** Modify the scheduled execution date and time before deployment begins.
* **Cancel Scheduled Deployments:** Cancel pending deployment schedules without deploying changes to the destination Salesforce org.
* **Deploy Now:** Execute a scheduled deployment immediately, superseding the existing schedule, subject to applicable approval requirements.
* **Centralized Management:** View and manage scheduled deployments directly from Deployment History.

### **How to Schedule a Deployment**

#### **1. Configure the Deployment**

1. Log in to AutoRABIT ARM.
2. Navigate to **Deployment → Create Deployment**.
3. Select the deployment source and destination Salesforce org.
4. Select the metadata components to be deployed.
5. Configure the required deployment options in the **Deployment Settings** step.
6. Proceed to the **Review & Deploy** step.

**Note:** If the **Validate Only** option is selected during the Deployment Settings step, the **Schedule** option will not be available in the Review & Deploy step. Users must first complete the validation successfully before scheduling the actual deployment from Deployment History.

<figure><img src="../../../../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

#### **2. Configure the Deployment Schedule**

1. In the **Review & Deploy** step, review the deployment configuration.
2. Click **Schedule**.
3. Configure the following scheduling details:

| Field     | Description                                                 |
| --------- | ----------------------------------------------------------- |
| Date      | Select the date on which the deployment should execute.     |
| Time      | Specify the preferred deployment execution time.            |
| Time Zone | Select the time zone applicable to the scheduled execution. |

4. Review the scheduling details.
5. Confirm the schedule.

<div align="center"><img src="../../../../.gitbook/assets/image (1).png" alt=""></div>

<figure><img src="../../../../.gitbook/assets/image (2).png" alt="" width="367"><figcaption></figcaption></figure>

#### **3. View the Scheduled Deployment**

Once the deployment is scheduled successfully, navigate to **Deployment → History** to view the deployment.

Deployments that do not require approval appear with the **Scheduled** status. For deployments requiring approval, ARM follows the configured approval workflow before execution.

ARM automatically initiates the deployment at the configured date and time, provided all applicable approval requirements have been satisfied.

![](<../../../../.gitbook/assets/image (883).png>)

### **Scheduling Deployments After Validation**

ARM supports scheduling actual deployments after successful validation. This allows users to validate their metadata changes in advance and schedule the actual deployment for a preferred release window.

#### **Step 1: Perform Deployment Validation**

1. Navigate to **Deployment → Create Deployment**.
2. Configure the deployment source, destination Salesforce org, and metadata components.
3. Navigate to **Deployment Settings**.
4. Enable the **Validate Only** option.
5. Proceed to the **Review & Deploy** step.
6. Submit the deployment for validation.

**Important:** When the **Validate Only** option is enabled, the **Schedule** option will not be displayed in the Review & Deploy step. The validation must complete successfully before the actual deployment can be scheduled.

#### **Step 2: Schedule the Validated Deployment**

1. Once the validation completes successfully, navigate to **Deployment → History**.
2. Locate and select the successfully validated deployment.
3. Click **Schedule deployment**.
4. Select the preferred date, time, and time zone.
5. Review and confirm the schedule.

ARM schedules the actual deployment for the configured execution time, subject to any applicable approval requirements.

<figure><img src="../../../../.gitbook/assets/image (883).png" alt=""><figcaption></figcaption></figure>

#### **Deployment Scheduling Behavior**

| Deployment Configuration | Schedule Availability                                  |
| ------------------------ | ------------------------------------------------------ |
| Regular deployment       | Available in the Review & Deploy step.                 |
| Validate Only selected   | Not available in the Review & Deploy step.             |
| Validation in progress   | Not available until validation completes successfully. |
| Validation successful    | Available in Deployment History.                       |
| Validation failed        | Not available for the failed validation.               |

### **Approval Workflow for Scheduled Deployments**

Scheduled deployments are integrated with ARM's existing deployment approval workflow.

If the destination Salesforce org requires deployment approval, ARM initiates the configured approval process when the deployment is scheduled.

#### **How the Approval Workflow Works**

1. The user creates and schedules a deployment.
2. ARM initiates the configured approval workflow.
3. The deployment moves to **L1 Approval Pending**, if L1 approval is required.
4. Once L1 approval is completed, the deployment moves to **L2 Approval Pending**, if L2 approval is required.
5. Approvers review and approve the deployment using the existing approval process.
6. Once all required approvals are completed, the deployment remains scheduled until the configured execution time.
7. ARM automatically executes the deployment at the scheduled date and time.

#### **Scheduled Deployment Workflow**

<figure><img src="../../../../.gitbook/assets/image (888).png" alt="" width="375"><figcaption></figcaption></figure>

#### **Pending Approvals at the Scheduled Time**

Deployments requiring approval will execute automatically only if all required approvals are completed before the scheduled execution time.

If any required approval remains pending when the scheduled time is reached, ARM will not automatically execute the deployment.

**Important:** Scheduling a deployment does not bypass the existing approval workflow. All configured approval requirements remain applicable.

_Screenshot: Scheduled deployment with pending approval in Deployment History._

### **Managing Scheduled Deployments**

Users can view and manage their scheduled deployments directly from **Deployment → History**.

ARM provides the following actions for managing scheduled deployments:

| Action          | Description                                                                                         |
| --------------- | --------------------------------------------------------------------------------------------------- |
| Edit Schedule   | Modify the existing deployment schedule.                                                            |
| Cancel Schedule | Cancel the scheduled execution without deploying changes.                                           |
| Deploy Now      | Supersede the existing schedule and initiate immediate deployment, subject to applicable approvals. |

#### **Edit a Scheduled Deployment**

Users can modify an existing deployment schedule if there is a change in the planned release or maintenance window.

1. Navigate to **Deployment → History**.
2. Locate and select the deployment with the **Scheduled** status.
3. Click **Edit Schedule**.
4. Review the existing scheduling details.
5. Update the required date and time.
6. Click **Save Schedule**.

Once saved, ARM updates the deployment schedule with the new execution time.

#### **Cancel a Scheduled Deployment**

Users can cancel a scheduled deployment if the deployment is no longer required or needs to be postponed without specifying a new execution time.

1. Navigate to **Deployment → History**.
2. Locate and select the scheduled deployment.
3. Click **Cancel Schedule**.
4. Confirm the cancellation.

The scheduled execution is cancelled, and the deployment remains available as a draft. No changes are deployed to the destination Salesforce org.

<figure><img src="../../../../.gitbook/assets/image (887).png" alt=""><figcaption></figcaption></figure>

#### **Deploy Immediately**

Users can initiate a scheduled deployment immediately instead of waiting for the configured execution time.

1. Navigate to **Deployment → History**.
2. Locate and select the scheduled deployment.
3. Click **Deploy Now**.
4. Proceed with the deployment.

This action supersedes the existing deployment schedule and initiates the deployment immediately, subject to any applicable approval requirements.

**Note:** The **Deploy Now** action does not bypass the configured deployment approval workflow.

### **Example Use Cases**

#### **Deployments Outside Business Hours**

A release manager wants to deploy Salesforce changes during a weekend maintenance window. Instead of manually initiating the deployment during the weekend, the release manager can configure and schedule the deployment in advance.

#### **Validate Now and Deploy Later**

A developer wants to validate metadata changes during business hours but execute the actual deployment during an approved maintenance window.

The developer can perform a Validate Only deployment and, once the validation completes successfully, schedule the actual deployment directly from Deployment History.

#### **Deployments Requiring Multiple Approvals**

An organization requires both L1 and L2 approvals before deploying changes to its Production Salesforce org.

The release manager can schedule the deployment in advance, allowing approvers to complete their reviews before the planned execution time. ARM automatically executes the deployment at the scheduled time once all required approvals have been completed.

#### **Changes to a Planned Release Window**

If a planned maintenance window changes, the release manager can use the **Edit Schedule** option to update the execution time without recreating the deployment.

### **Important Considerations**

* Scheduled Deployments are available to all customers using the New UI without requiring additional feature enablement.
* The **Schedule** option is not available in the Review & Deploy step when **Validate Only** is enabled.
* Users can schedule the actual deployment from Deployment History only after successful validation.
* All required approvals must be completed before the scheduled execution time.
* Deployments with pending approvals will not execute automatically at the scheduled time.
* Cancelling a deployment schedule does not deploy changes to the destination Salesforce org.
* The **Deploy Now** action supersedes the existing schedule but does not bypass approval requirements.
* Users should verify the selected date, time, and time zone before confirming a deployment schedule.

### **Benefits**

* Automates deployments during planned release and maintenance windows.
* Reduces manual intervention during non-business hours.
* Enables deployment validation and execution at different times.
* Maintains existing deployment approval and governance controls.
* Provides flexibility to modify, cancel, or immediately execute scheduled deployments.
* Improves release planning and deployment management.
