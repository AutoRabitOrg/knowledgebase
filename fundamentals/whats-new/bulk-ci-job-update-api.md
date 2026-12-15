# Bulk CI Job Update API

### **Overview**

ARM introduces a Bulk CI Job Update API that allows users to update multiple CI Jobs in a single request using an ARM API token.

Users can apply a common set of configuration changes across multiple CI Jobs without manually updating each job through the ARM UI or making individual API calls.

Each CI Job is processed independently, ensuring that a failure in one job does not prevent other jobs from being processed.

Batch requests are processed asynchronously, and a Request ID is returned to track the progress and individual results.

**Availability:** ARM 26.4.12 onwards.

### **Supported API Endpoints**

| Method | Endpoint                                  | Description                                                     |
| ------ | ----------------------------------------- | --------------------------------------------------------------- |
| POST   | `/api/cijobs/v1/batch/update`             | Submit a bulk CI Job update request.                            |
| GET    | `/api/cijobs/v1/batch/update/{requestId}` | Retrieve batch processing status and individual update results. |

### **Authentication and Headers**

| Header         | Value              | Required               |
| -------------- | ------------------ | ---------------------- |
| `token`        | ARM API token      | Yes                    |
| `Content-Type` | `application/json` | Yes, for POST requests |
| `Accept`       | `application/json` | Recommended            |

### **Permissions**

The Bulk CI Job Update APIs are available exclusively to organization administrators:

* Super Admin.
* Standard Admin.

Users with CI Job editing permissions who are not organization administrators cannot submit or retrieve bulk update requests.

### **3.1 Submit a Bulk Update Request**

#### **API Endpoint**

```
POST {{baseUrl}}/api/cijobs/v1/batch/update
```

#### **Mandatory Request Parameters**

| Parameter      | Data Type        | Required | Description                                                                                                      |
| -------------- | ---------------- | -------- | ---------------------------------------------------------------------------------------------------------------- |
| `projectNames` | Array of strings | Yes      | List of existing CI Job names. A maximum of 10 CI Jobs can be specified per request.                             |
| `changes`      | Object           | Yes      | Common configuration changes to apply to all specified CI Jobs. At least one supported setting must be provided. |

#### **Optional Configuration Parameters**

The following optional parameters can be included within the `changes` object.

| Parameter            | Data Type        | Required | Description                                                          |
| -------------------- | ---------------- | -------- | -------------------------------------------------------------------- |
| `branchName`         | String           | No       | Registered branch associated with the repository.                    |
| `sourceFolder`       | String           | No       | Registered package directory for applicable Salesforce DX CI Jobs.   |
| `baselineRevision`   | String           | No       | Baseline revision represented by a short SHA of up to 10 characters. |
| `incrementalBuild`   | Boolean          | No       | Enables or disables incremental builds.                              |
| `triggerOn`          | String           | No       | Supports `Commit`, `Schedule`, or `Manual`.                          |
| `groupName`          | String           | No       | CI Job group name.                                                   |
| `deployedSFOrg`      | String           | No       | Registered destination Salesforce Org.                               |
| `testLevel`          | String           | No       | Salesforce test execution level.                                     |
| `validate`           | Boolean          | No       | Enables or disables validation-only deployment.                      |
| `rollbackEnabled`    | Boolean          | No       | Enables or disables the deployment Backup option.                    |
| `notificationEmails` | Array of strings | No       | Replaces the existing notification email recipients.                 |
| `mergeOnSuccess`     | Object           | No       | Updates or removes an existing merge-on-success configuration.       |

Although individual configuration parameters are optional, the `changes` object must contain at least one supported parameter.

#### **Configuration Rules**

| Parameter            | Validation and Behavior                                                                                                                                                                                   |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `branchName`         | Must be registered for the repository. Changing the branch clears the old baseline revision. The existing package directory must be valid for the new branch, or a valid `sourceFolder` must be supplied. |
| `sourceFolder`       | Applicable to Salesforce DX jobs and must be registered for the selected branch.                                                                                                                          |
| `baselineRevision`   | Supports a short SHA of up to 10 characters.                                                                                                                                                              |
| `incrementalBuild`   | Can be enabled only for supported CI Job types.                                                                                                                                                           |
| `triggerOn`          | Schedule requires an existing schedule configured through the ARM UI. Manual removes the saved schedule.                                                                                                  |
| `groupName`          | Specify an existing CI Job group or `Ungrouped`.                                                                                                                                                          |
| `testLevel`          | Supports `NoTestRun`, `RunLocalTests`, and `RunSpecifiedTests`. RunSpecifiedTests requires existing test classes.                                                                                         |
| `notificationEmails` | Replaces existing email recipients while retaining configured user-group notifications.                                                                                                                   |
| `mergeOnSuccess`     | Modifies or removes an existing merge process. It cannot create a new merge process.                                                                                                                      |

#### **Sample Request 1 – Update Test Level**

```
{
  "projectNames": [
    "Release_CI_Job_01",
    "Release_CI_Job_02",
    "Release_CI_Job_03"
  ],
  "changes": {
    "testLevel": "RunLocalTests"
  }
}
```

#### **Sample Request 2 – Update Multiple Configuration Settings**

```
{
  "projectNames": [
    "Release_CI_Job_01",
    "Release_CI_Job_02",
    "Release_CI_Job_03"
  ],
  "changes": {
    "testLevel": "RunLocalTests",
    "validate": true,
    "notificationEmails": [
      "release-team@example.com"
    ]
  }
}
```

#### **Sample Request 3 – Update Destination Salesforce Org**

```
{
  "projectNames": [
    "Release_CI_Job_01",
    "Release_CI_Job_02"
  ],
  "changes": {
    "deployedSFOrg": "QA_Sandbox",
    "rollbackEnabled": true
  }
}
```

Only the configuration values provided in the `changes` object are updated. All other existing configurations remain unchanged.

#### **Sample Success Response**

**HTTP Status:** `202 Accepted`

```
{
  "requestId": "example-request-id",
  "status": "IN_PROGRESS",
  "total": 3
}
```

#### **Response Parameters**

| Parameter   | Data Type | Description                                                  |
| ----------- | --------- | ------------------------------------------------------------ |
| `requestId` | String    | Unique identifier used to retrieve batch processing results. |
| `status`    | String    | Initial batch status, `IN_PROGRESS`.                         |
| `total`     | Integer   | Total number of CI Jobs included in the batch.               |

_Screenshot: Bulk CI Job Update API request and response displaying the Request ID._

#### **Sample Error Response – Maximum Batch Size Exceeded**

**HTTP Status:** `400 Bad Request`

```
{
  "code": "ARM-CI-API-034",
  "message": "Maximum number of CI Jobs exceeded.",
  "details": "A maximum of 10 CI Jobs can be included in a single batch update request.",
  "help": "https://knowledgebase.autorabit.com/error-codes/ci-job-api-messages/ARM-CI-API-034"
}
```

### **3.2 Retrieve Bulk Update Results**

The GET API allows users to retrieve batch processing status and individual CI Job update results using the Request ID returned by the POST API.

#### **API Endpoint**

```
GET {{baseUrl}}/api/cijobs/v1/batch/update/{requestId}
```

#### **Request Parameters**

| Parameter   | Data Type | Parameter Type | Required | Description                                 |
| ----------- | --------- | -------------- | -------- | ------------------------------------------- |
| `requestId` | String    | Path           | Yes      | Request ID returned by the Bulk Update API. |

**Optional Parameters:** None.

**Request Body:** Not required.

#### **Sample Request**

```
GET {{baseUrl}}/api/cijobs/v1/batch/update/example-request-id
```

#### **Sample Response 1 – Processing in Progress**

_Illustrative JSON structure:_

```
{
  "requestId": "example-request-id",
  "status": "IN_PROGRESS",
  "total": 3,
  "updated": 1,
  "unchanged": 0,
  "failed": 0,
  "pending": 2,
  "warned": 0,
  "results": [
    {
      "projectName": "Release_CI_Job_01",
      "status": "UPDATED"
    },
    {
      "projectName": "Release_CI_Job_02",
      "status": "PENDING"
    },
    {
      "projectName": "Release_CI_Job_03",
      "status": "PENDING"
    }
  ]
}
```

#### **Sample Response 2 – Completed with Successful and Failed Updates**

_Illustrative JSON structure:_

```
{
  "requestId": "example-request-id",
  "status": "COMPLETED",
  "total": 3,
  "updated": 1,
  "unchanged": 1,
  "failed": 1,
  "pending": 0,
  "warned": 0,
  "results": [
    {
      "projectName": "Release_CI_Job_01",
      "status": "UPDATED",
      "changes": {
        "testLevel": {
          "oldValue": "NoTestRun",
          "newValue": "RunLocalTests"
        }
      }
    },
    {
      "projectName": "Release_CI_Job_02",
      "status": "NO_CHANGE"
    },
    {
      "projectName": "Release_CI_Job_03",
      "status": "FAILED",
      "code": "ARM-CI-API-031",
      "reason": "CI Job has a running build."
    }
  ]
}
```

In this example:

* One CI Job was successfully updated.
* One CI Job already had the requested configuration.
* One CI Job failed because it had a running build.

The failed CI Job does not affect the processing of the remaining CI Jobs.

#### **Sample Response 3 – Interrupted Batch**

_Illustrative JSON structure:_

```
{
  "requestId": "example-request-id",
  "status": "INTERRUPTED",
  "total": 3,
  "updated": 1,
  "unchanged": 0,
  "failed": 2,
  "pending": 0,
  "warned": 0,
  "results": [
    {
      "projectName": "Release_CI_Job_01",
      "status": "UPDATED"
    },
    {
      "projectName": "Release_CI_Job_02",
      "status": "FAILED",
      "code": "ARM-CI-API-025",
      "reason": "Batch processing interrupted."
    },
    {
      "projectName": "Release_CI_Job_03",
      "status": "FAILED",
      "code": "ARM-CI-API-025",
      "reason": "Batch processing interrupted."
    }
  ]
}
```

Users should verify the configuration of the affected CI Jobs before resubmitting the remaining updates.

#### **Sample Error Response – Request ID Not Found**

**HTTP Status:** `404 Not Found`

```
{
  "code": "ARM-CI-API-036",
  "message": "Batch request not found.",
  "details": "The specified request ID is invalid, expired, or unavailable to the current organization.",
  "help": "https://knowledgebase.autorabit.com/error-codes/ci-job-api-messages/ARM-CI-API-036"
}
```

_Screenshot: GET API response displaying batch update results._

### **Response Parameters**

| Parameter   | Data Type | Description                                           |
| ----------- | --------- | ----------------------------------------------------- |
| `requestId` | String    | Unique batch request identifier.                      |
| `status`    | String    | Current batch processing status.                      |
| `total`     | Integer   | Total number of CI Jobs.                              |
| `updated`   | Integer   | Number of successfully updated CI Jobs.               |
| `unchanged` | Integer   | Number of CI Jobs requiring no configuration changes. |
| `failed`    | Integer   | Number of failed CI Jobs.                             |
| `pending`   | Integer   | Number of CI Jobs waiting to be processed.            |
| `warned`    | Integer   | Number of CI Jobs with warnings.                      |
| `results`   | Array     | Individual CI Job processing results.                 |

### **Batch Processing Statuses**

| Status        | Description                                                                             |
| ------------- | --------------------------------------------------------------------------------------- |
| `IN_PROGRESS` | Batch processing is in progress.                                                        |
| `COMPLETED`   | Processing has completed for all CI Jobs. Individual jobs may have succeeded or failed. |
| `INTERRUPTED` | Batch processing was interrupted before completion.                                     |

### **Individual CI Job Statuses**

| Status      | Description                                                   |
| ----------- | ------------------------------------------------------------- |
| `UPDATED`   | Requested configuration changes were successfully applied.    |
| `NO_CHANGE` | Existing configuration already matches the requested changes. |
| `FAILED`    | CI Job could not be updated. Failure information is provided. |
| `PENDING`   | CI Job is waiting to be processed.                            |

### **Batch Processing Limits**

| Configuration                         | Limit                   |
| ------------------------------------- | ----------------------- |
| Maximum CI Jobs per request           | 10                      |
| Concurrent batch requests             | 2 per ARM server        |
| Queued batch requests                 | Up to 20 per ARM server |
| Batch result retention                | 24 hours                |
| Batch cancellation                    | Not supported           |
| Batch listing                         | Not supported           |
| Automatic retry of failed jobs        | Not supported           |
| Different changes for individual jobs | Not supported           |

If the maximum number of concurrent and queued batch requests is reached, ARM returns HTTP `429`.

### **Audit Logging**

Each successfully changed configuration setting is recorded individually in the **CI Jobs** audit log.

The audit entry includes the CI Job name, configuration setting, previous value, updated value, and the user who performed the update.

Requests that do not change any configuration values do not generate audit entries.

_Screenshot: Audit log displaying bulk CI Job configuration changes._

### **Common Error Codes**

| Error Code     | HTTP Status | Description                                                                 |
| -------------- | ----------- | --------------------------------------------------------------------------- |
| ARM-CI-API-021 | 400         | Invalid configuration settings for an individual CI Job.                    |
| ARM-CI-API-024 | 400         | Unknown configuration parameter.                                            |
| ARM-CI-API-025 | 500         | Batch processing interrupted.                                               |
| ARM-CI-API-030 | 403         | Organization administrator permissions required.                            |
| ARM-CI-API-031 | 409         | CI Job has a running build.                                                 |
| ARM-CI-API-032 | 409         | CI Job has a queued build.                                                  |
| ARM-CI-API-033 | 400         | No CI Job names provided.                                                   |
| ARM-CI-API-034 | 400         | More than 10 CI Jobs specified.                                             |
| ARM-CI-API-035 | 400         | No configuration changes provided.                                          |
| ARM-CI-API-036 | 404         | Batch request not found or expired.                                         |
| ARM-CI-API-037 | 429         | Maximum number of batch requests reached.                                   |
| ARM-CI-API-038 | 501         | Update API unavailable on the current ARM version.                          |
| ARM-CI-API-039 | 500         | Unexpected update failure. Verify the CI Job configuration before retrying. |
| ARM-CI-API-061 | 409         | Another API request is modifying the CI Job.                                |

For individual job failures, the error code is included in the batch result rather than necessarily being returned as the HTTP status of the GET request.

### **Important Considerations**

* Only Super Admin and Standard Admin users can access the Bulk Update APIs.
* A maximum of 10 CI Jobs can be updated in a single request.
* All batch requests are processed asynchronously.
* The same configuration changes apply to every CI Job in the request.
* Duplicate CI Job names are processed only once, regardless of letter case.
* Each CI Job is processed independently.
* Invalid configuration values are validated separately for each CI Job.
* Successfully updated CI Jobs are not rolled back when another CI Job fails.
* CI Jobs with running or queued builds are not updated.
* Inactive CI Jobs can be updated and remain inactive.
* Batch results are available for 24 hours.
* Failed CI Jobs are not automatically retried.
* Schedule execution times must be configured through the ARM UI.
* For unlocked package CI Jobs, branch and package directory changes must be performed through the ARM UI.
* Activating, deactivating, renaming, and deleting CI Jobs are not supported through the Bulk Update API.
* In the event of an unexpected save failure, some configuration values may already have been saved. Review the affected CI Job before retrying.

### **Common API Error Response Format**

All three API enhancements follow ARM's standard error response format.

| Parameter | Data Type | Description                                                        |
| --------- | --------- | ------------------------------------------------------------------ |
| `code`    | String    | Unique ARM API error code.                                         |
| `message` | String    | Error description.                                                 |
| `details` | String    | Additional information explaining the issue and corrective action. |
| `help`    | String    | URL to the corresponding ARM error documentation.                  |

#### **Common HTTP Status Codes**

| HTTP Status                 | Description                                                               |
| --------------------------- | ------------------------------------------------------------------------- |
| `200 OK`                    | Request completed successfully, where applicable.                         |
| `202 Accepted`              | Batch update request accepted for background processing.                  |
| `400 Bad Request`           | Missing or invalid request parameters.                                    |
| `401 Unauthorized`          | Missing or invalid API token.                                             |
| `403 Forbidden`             | Insufficient permissions.                                                 |
| `404 Not Found`             | Requested resource not found.                                             |
| `406 Not Acceptable`        | Unsupported response format, such as XML.                                 |
| `409 Conflict`              | Duplicate resource, running or queued build, or conflicting operation.    |
| `429 Too Many Requests`     | Batch processing capacity exceeded.                                       |
| `500 Internal Server Error` | Unexpected processing failure.                                            |
| `501 Not Implemented`       | Requested update functionality is unavailable on the current ARM version. |

For non-administrator users, requesting a CI Job that does not exist may return `403 ARM-CI-API-050` instead of `404`, consistent with ARM's access control behavior.
