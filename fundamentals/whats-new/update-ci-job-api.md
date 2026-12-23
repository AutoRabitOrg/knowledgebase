# Update CI Job API

The **Update CI Job API** allows users to update the configuration of an existing CI Job in AutoRABIT Release Management (ARM) using an ARM API token.

This API supports partial updates, allowing users to modify specific CI Job settings without updating the entire configuration. Any settings that are not included in the request remain unchanged.

Users can integrate this API into their automation scripts and external CI/CD pipelines to manage CI Job configurations without manually navigating through the CI Job configuration wizard.

### Prerequisites

* An active ARM account.
* A valid ARM API token.
* The required permissions to access and update CI Jobs.
* An existing CI Job in ARM.
* Access to the repositories, branches, and Salesforce orgs specified in the request.

### API Details

| Parameter           | Description             |
| ------------------- | ----------------------- |
| **HTTP Method**     | PATCH                   |
| **Endpoint**        | `/api/cijobs/v1/update` |
| **Authentication**  | ARM API Token           |
| **Content Type**    | `application/json`      |
| **Request Format**  | JSON                    |
| **Response Format** | JSON                    |

### Request URL

```
PATCH https://<ARM-Instance-URL>/api/cijobs/v1/update
```

Replace `<ARM-Instance-URL>` with your ARM instance hostname.

### Authentication

The API requires a valid ARM API token for authentication.

The permissions associated with the user generating the API token determine whether the user can update the specified CI Job.

> **Note:** Generate an API token using **Settings → API Token Manager** in ARM. Ensure that the associated user has the required CI Job permissions.

### Request Parameters

The following parameters can be included in the request body to update an existing CI Job.

| Parameter            | Data Type        | Required | Description                                                         |
| -------------------- | ---------------- | -------- | ------------------------------------------------------------------- |
| `projectName`        | String           | Yes      | Name of the existing CI Job to be updated.                          |
| `branchName`         | String           | No       | Name of the source branch associated with the CI Job.               |
| `sourceFolder`       | String           | No       | Package directory or source folder containing the metadata.         |
| `baselineRevision`   | String           | No       | Baseline revision used to identify changes for deployment.          |
| `incrementalBuild`   | Boolean          | No       | Enables or disables incremental builds.                             |
| `triggerOn`          | String           | No       | Specifies the CI Job trigger, such as Commit, Schedule, or Manual.  |
| `groupName`          | String           | No       | Name of the group associated with the CI Job.                       |
| `deployedSFOrg`      | String           | No       | Name of the registered destination Salesforce org.                  |
| `testLevel`          | String           | No       | Specifies the deployment test level.                                |
| `validate`           | Boolean          | No       | Enables or disables validation-only execution.                      |
| `rollbackEnabled`    | Boolean          | No       | Enables or disables rollback functionality.                         |
| `notificationEmails` | Array of Strings | No       | List of email addresses configured to receive CI Job notifications. |
| `mergeOnSuccess`     | Object           | No       | Configures automatic merging after a successful CI Job execution.   |

#### Merge on Success Parameters

The following parameters are available within the `mergeOnSuccess` object.

| Parameter    | Data Type | Description                                  |
| ------------ | --------- | -------------------------------------------- |
| `enabled`    | Boolean   | Enables or disables Merge on Success.        |
| `fromBranch` | String    | Source branch from which changes are merged. |
| `toBranch`   | String    | Target branch into which changes are merged. |

> **Note:** When enabling Merge on Success, provide the required source and target branch details according to the existing CI Job configuration rules.

#### Supported Test Levels

| Value               | Description                                                          |
| ------------------- | -------------------------------------------------------------------- |
| `NoTestRun`         | Executes the deployment without running Apex tests, where permitted. |
| `RunLocalTests`     | Runs local Apex tests in the destination Salesforce org.             |
| `RunSpecifiedTests` | Runs the specified Apex test classes.                                |

### Sample Request Body

The following example demonstrates how to update multiple configuration settings for an existing CI Job.

```
{
  "projectName": "Pricing-Deployment-CI",
  "branchName": "release/pricing-dev",
  "sourceFolder": "force-app",
  "baselineRevision": "55478d9",
  "incrementalBuild": false,
  "triggerOn": "Commit",
  "groupName": "Pricing",
  "deployedSFOrg": "PricingTi",
  "testLevel": "NoTestRun",
  "validate": true,
  "rollbackEnabled": true,
  "notificationEmails": [
    "developer@example.com",
    "release.manager@example.com"
  ],
  "mergeOnSuccess": {
    "enabled": true,
    "fromBranch": "release/pricing-dev",
    "toBranch": "develop"
  }
}
```

### Partial Configuration Updates

The Update CI Job API allows users to update individual settings by including only the parameters that need to be modified.

The existing configuration of all other parameters remains unchanged.

#### Example 1. Update the Source Branch

The following request updates only the source branch of an existing CI Job.

```
{
  "projectName": "Pricing-Deployment-CI",
  "branchName": "release/pricing-v2"
}
```

**Expected Result**

The source branch is updated to `release/pricing-v2`. All other CI Job settings remain unchanged.

#### Example 2. Update the Destination Salesforce Org

```
{
  "projectName": "Pricing-Deployment-CI",
  "deployedSFOrg": "Pricing-UAT"
}
```

**Expected Result**

The destination Salesforce org is updated to `Pricing-UAT`.

#### Example 3. Update the Baseline Revision

```
{
  "projectName": "Pricing-Deployment-CI",
  "baselineRevision": "8f42abc",
  "incrementalBuild": true
}
```

**Expected Result**

The baseline revision is updated, and incremental builds are enabled.

#### Example 4. Update the Test Level and Validation Settings

```
{
  "projectName": "Pricing-Deployment-CI",
  "testLevel": "RunLocalTests",
  "validate": true
}
```

**Expected Result**

The CI Job is configured to perform validation using the `RunLocalTests` test level.

#### Example 5. Update Notification Recipients

```
{
  "projectName": "Pricing-Deployment-CI",
  "notificationEmails": [
    "devops@example.com",
    "qa@example.com",
    "release@example.com"
  ]
}
```

**Expected Result**

The CI Job notification configuration is updated with the provided email addresses.

#### Example 6. Configure Merge on Success

```
{
  "projectName": "Pricing-Deployment-CI",
  "mergeOnSuccess": {
    "enabled": true,
    "fromBranch": "develop",
    "toBranch": "release"
  }
}
```

**Expected Result**

Merge on Success is enabled, and changes are configured to merge from the `develop` branch into the `release` branch after successful CI Job execution.

#### Example 7. Update the CI Job Group

```
{
  "projectName": "Pricing-Deployment-CI",
  "groupName": "Release Management"
}
```

**Expected Result**

The CI Job is associated with the specified group.

### Execute the API Using Postman

1. Open **Postman**.
2. Create a new HTTP request.
3. Select **PATCH** as the request method.
4.  Enter the following request URL.

    ```
    https://<ARM-Instance-URL>/api/cijobs/v1/update
    ```
5. Configure authentication using your ARM API token.
6.  Navigate to the **Headers** tab and configure the following header.

    | Key          | Value            |
    | ------------ | ---------------- |
    | Content-Type | application/json |
7. Navigate to the **Body** tab.
8. Select **raw** and choose **JSON** from the dropdown.
9. Enter the required request body.
10. Click **Send**.

_📷 \[Insert Screenshot – Postman PATCH Request with Endpoint and Request Body]_

11. Review the response returned by ARM to verify the updated CI Job configuration.

_📷 \[Insert Screenshot – Successful API Response displaying the updated CI Job configuration]_

### API Response

Upon successful execution, ARM returns the complete CI Job configuration, including the updated settings and the existing settings that were not modified.

This allows users to verify the resulting configuration without making an additional API request.

#### Sample Response

The following example illustrates the expected configuration after updating the source branch.

```
{
  "projectName": "Pricing-Deployment-CI",
  "branchName": "release/pricing-v2",
  "sourceFolder": "force-app",
  "baselineRevision": "55478d9",
  "incrementalBuild": false,
  "triggerOn": "Commit",
  "groupName": "Pricing",
  "deployedSFOrg": "PricingTi",
  "testLevel": "NoTestRun",
  "validate": true,
  "rollbackEnabled": true,
  "notificationEmails": [
    "developer@example.com",
    "release.manager@example.com"
  ],
  "mergeOnSuccess": {
    "enabled": true,
    "fromBranch": "release/pricing-dev",
    "toBranch": "develop"
  }
}
```

> **Note:** The sample response is illustrative. The actual response structure depends on the implemented API specification.

### Validation and Error Handling

The API follows the same configuration and validation rules as the CI Job creation and edit wizard in ARM.

If any parameter in the request contains an invalid value, the entire update is rejected, and the existing CI Job configuration remains unchanged.

#### Example of an Invalid Request

```
{
  "projectName": "Pricing-Deployment-CI",
  "branchName": "release/pricing-v2",
  "deployedSFOrg": "Invalid-Salesforce-Org"
}
```

If the specified destination Salesforce org is invalid, ARM returns a validation error identifying the invalid value.

The source branch is also left unchanged, even if the provided branch name is valid.

_📷 \[Insert Screenshot – API Validation Error displaying the invalid configuration value]_

#### Common Errors

| Scenario                               | Resolution                                                                              |
| -------------------------------------- | --------------------------------------------------------------------------------------- |
| Invalid API token                      | Verify that the API token is valid and active.                                          |
| Insufficient permissions               | Ensure that the user associated with the API token has permission to update the CI Job. |
| CI Job not found                       | Verify that the value provided in `projectName` matches an existing CI Job.             |
| Invalid branch                         | Verify that the specified branch is available in the associated repository.             |
| Invalid destination org                | Verify that the Salesforce org is registered and accessible in ARM.                     |
| Invalid baseline revision              | Verify that the specified revision is valid for the repository.                         |
| Invalid test level                     | Provide a supported test level applicable to the destination org.                       |
| Invalid notification email             | Verify that all provided email addresses are valid.                                     |
| Invalid Merge on Success configuration | Verify the source and target branch details and their configuration.                    |

### Permissions and Audit Logging

All CI Job configuration updates performed through the API follow the existing ARM permission controls.

Users can update only those CI Jobs for which they have the required permissions.

Every successful configuration change is recorded in the ARM Audit Log with the following details:

* User who performed the update.
* CI Job name.
* Configuration setting modified.
* Previous value.
* Updated value.

_📷 \[Insert Screenshot – Audit Log displaying CI Job configuration changes with old and new values]_

### Important Considerations

* The API supports updating one CI Job per request.
* The `projectName` parameter identifies the existing CI Job and cannot be used to rename it.
* Only the parameters included in the request are updated.
* Parameters omitted from the request retain their existing values.
* All provided parameters must pass validation before any changes are saved.
* The API follows the same validation rules as the CI Job configuration wizard.
* Existing CI Jobs can continue to be modified through the ARM user interface.
* Bulk configuration updates are handled through a separate Batch Update API.
