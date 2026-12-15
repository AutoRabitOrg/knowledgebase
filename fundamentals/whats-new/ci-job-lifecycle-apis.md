# CI Job Lifecycle APIs

### **Overview**

ARM introduces new APIs to create, activate, deactivate, and delete CI Jobs using an ARM API token.

These APIs enable users to automate CI Job lifecycle management through external tools and CI/CD pipelines without manually performing these operations through the ARM UI.

New CI Jobs are created as **inactive by default**, unless explicitly configured as active.

**Availability:** ARM 26.4.12 onwards.

### **Supported API Endpoints**

| Method | Endpoint                          | Description                            |
| ------ | --------------------------------- | -------------------------------------- |
| POST   | `/api/cijobs/v1/create`           | Create a CI Job.                       |
| POST   | `/api/cijobs/v1/activate`         | Activate a CI Job.                     |
| POST   | `/api/cijobs/v1/deactivate`       | Deactivate a CI Job.                   |
| DELETE | `/api/cijobs/v1/delete/{jobname}` | Delete a CI Job and its build history. |

### **Authentication and Headers**

| Header         | Value              | Required                     |
| -------------- | ------------------ | ---------------------------- |
| `token`        | ARM API token      | Yes                          |
| `Content-Type` | `application/json` | Yes, for JSON request bodies |
| `Accept`       | `application/json` | Recommended                  |

### **Permissions**

| Operation  | Required Permissions                                                                                                                      |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Create     | Super Admin, Standard Admin, or users with Create CI Job permission and access to the applicable repository, branch, and Salesforce Orgs. |
| Activate   | Super Admin, Standard Admin, or users with CI Job List or Create CI Job permission and access to the CI Job.                              |
| Deactivate | Same permissions as Activate.                                                                                                             |
| Delete     | Same permissions as Activate.                                                                                                             |

### **2.1 Create a CI Job**

The Create API allows users to create a new CI Job with the required configurations without using the ARM CI Job creation wizard.

#### **API Endpoint**

```
POST {{baseUrl}}/api/cijobs/v1/create
```

#### **Supported CI Job Types**

| Category      | Supported Job Types                                                     |
| ------------- | ----------------------------------------------------------------------- |
| Non-DX        | `SF`, `SFWithAC`, `VC`, `SF2SF`, `SF2SFWithAC`, `VC2SF`, `TESTEXECONSF` |
| Salesforce DX | `SFDXVC2SF`, `UPVC2SF`, `CUPVC2SF`                                      |

| Salesforce DX Job Type | Description                                 |
| ---------------------- | ------------------------------------------- |
| `SFDXVC2SF`            | Salesforce DX repository to Salesforce Org. |
| `UPVC2SF`              | Install unlocked packages.                  |
| `CUPVC2SF`             | Create an unlocked package version.         |

nCino CI Jobs are not supported.

#### **Mandatory Request Parameters**

| Parameter     | Data Type | Required                              | Description                                |
| ------------- | --------- | ------------------------------------- | ------------------------------------------ |
| `jobName`     | String    | Yes, unless `projectName` is provided | Unique name of the new CI Job.             |
| `projectName` | String    | Yes, unless `jobName` is provided     | Alternative parameter for the CI Job name. |
| `jobType`     | String    | Yes                                   | Supported CI Job type.                     |

#### **Conditionally Required and Optional Parameters**

Additional mandatory fields depend on the selected CI Job type.

| Parameter            | Data Type          | Required           | Description                                                 |
| -------------------- | ------------------ | ------------------ | ----------------------------------------------------------- |
| `description`        | String             | Optional           | CI Job description.                                         |
| `repositoryName`     | String             | Conditional        | Registered version control repository.                      |
| `branchName`         | String             | Conditional        | Registered branch associated with the CI Job.               |
| `sourceFolder`       | String             | Conditional        | Package directory. Required for `SFDXVC2SF` and `CUPVC2SF`. |
| `baselineRevision`   | String             | Optional           | Baseline revision.                                          |
| `deployedSFOrg`      | String             | Conditional        | Destination Salesforce Org for applicable deployment jobs.  |
| `testLevel`          | String             | Job-type dependent | Salesforce test execution level.                            |
| `validate`           | Boolean            | Optional           | Enables validation-only deployment.                         |
| `triggerOn`          | String             | Job-type dependent | CI Job trigger configuration.                               |
| `notificationEmails` | Array of strings   | Optional           | Notification email recipients.                              |
| `active`             | Boolean            | Optional           | Active status. Defaults to `false`.                         |
| `groupName`          | String             | Optional           | CI Job group name.                                          |
| `incrementalBuild`   | Boolean            | Optional           | Enables incremental builds where supported.                 |
| `apexTests`          | Job-type dependent | Conditional        | Apex test configuration.                                    |
| `rollbackEnabled`    | Boolean            | Optional           | Enables the deployment Backup option.                       |
| `mergeOnSuccess`     | Object             | Optional           | Merge-on-success configuration.                             |

Additional package-specific and test automation parameters may be required depending on the selected CI Job type.

#### **Supported Test Levels**

* `UseSalesforceDefaults`
* `NoTestRun`
* `RunSpecifiedTests`
* `RunLocalTests`
* `RunAllTestsInOrg`

#### **Sample Request 1 – Create an Inactive CI Job**

```
{
  "jobName": "Release_CI_Job",
  "jobType": "VC2SF",
  "description": "Created by the release pipeline",
  "repositoryName": "Salesforce_Repository",
  "branchName": "release/feature-dev",
  "baselineRevision": "55478d9",
  "deployedSFOrg": "QA_Sandbox",
  "testLevel": "NoTestRun",
  "validate": true,
  "triggerOn": "Commit",
  "notificationEmails": [
    "release-team@example.com"
  ]
}
```

Since `active` is not specified, ARM creates the CI Job as inactive.

#### **Sample Success Response**

_Illustrative JSON structure:_

```
{
  "jobName": "Release_CI_Job",
  "active": false,
  "message": "CI Job created successfully."
}
```

#### **Sample Request 2 – Create an Active CI Job**

```
{
  "jobName": "Release_CI_Job_Active",
  "jobType": "VC2SF",
  "description": "Active release CI Job",
  "repositoryName": "Salesforce_Repository",
  "branchName": "release/feature-dev",
  "deployedSFOrg": "QA_Sandbox",
  "testLevel": "RunLocalTests",
  "validate": true,
  "triggerOn": "Commit",
  "active": true,
  "notificationEmails": [
    "release-team@example.com"
  ]
}
```

#### **Sample Success Response**

_Illustrative JSON structure:_

```
{
  "jobName": "Release_CI_Job_Active",
  "active": true,
  "message": "CI Job created successfully."
}
```

#### **Sample Error Response**

**HTTP Status:** `409 Conflict`

```
{
  "code": "ARM-CI-API-014",
  "message": "CI Job already exists.",
  "details": "A CI Job with the specified name already exists.",
  "help": "https://knowledgebase.autorabit.com/error-codes/ci-job-api-messages/ARM-CI-API-014"
}
```

#### **Validation Behavior**

ARM validates the following before creating a CI Job:

* CI Job name must be unique, regardless of letter case.
* Repository type must match the selected CI Job type.
* All applicable mandatory fields must be provided.
* Unknown or incorrectly spelled request parameters are rejected.
* Invalid configuration values are reported together in a single validation response.

_Screenshot: Create CI Job API request and response in Postman._

### **2.2 Activate a CI Job**

The Activate API allows users to activate an existing inactive CI Job.

#### **API Endpoint**

```
POST {{baseUrl}}/api/cijobs/v1/activate
```

#### **Request Parameters**

| Parameter     | Data Type | Required | Description                              |
| ------------- | --------- | -------- | ---------------------------------------- |
| `projectName` | String    | Yes      | Name of the existing CI Job to activate. |

**Optional Parameters:** None.

#### **Sample Request**

```
{
  "projectName": "Release_CI_Job"
}
```

#### **Sample Success Response**

_Illustrative JSON structure:_

```
{
  "projectName": "Release_CI_Job",
  "active": true,
  "message": "CI Job activated successfully."
}
```

#### **Sample Response – Already Active**

**HTTP Status:** `200 OK`

```
{
  "projectName": "Release_CI_Job",
  "active": true,
  "message": "CI Job is already active."
}
```

#### **Sample Error Response**

**HTTP Status:** `403 Forbidden`

```
{
  "code": "ARM-CI-API-050",
  "message": "Insufficient permissions.",
  "details": "The user does not have permission to activate this CI Job.",
  "help": "https://knowledgebase.autorabit.com/error-codes/ci-job-api-messages/ARM-CI-API-050"
}
```

#### **Functional Behavior**

* The CI Job becomes active.
* Configured commit-based and scheduled triggers become applicable.
* Activating an already active CI Job returns HTTP `200`.
* The activation operation is recorded in the audit log.

_Screenshot: Activate CI Job API request and response._

### **2.3 Deactivate a CI Job**

The Deactivate API allows users to deactivate an existing active CI Job.

#### **API Endpoint**

```
POST {{baseUrl}}/api/cijobs/v1/deactivate
```

#### **Request Parameters**

| Parameter     | Data Type | Required | Description                                |
| ------------- | --------- | -------- | ------------------------------------------ |
| `projectName` | String    | Yes      | Name of the existing CI Job to deactivate. |

**Optional Parameters:** None.

#### **Sample Request**

```
{
  "projectName": "Release_CI_Job"
}
```

#### **Sample Success Response**

_Illustrative JSON structure:_

```
{
  "projectName": "Release_CI_Job",
  "active": false,
  "message": "CI Job deactivated successfully."
}
```

#### **Sample Response – Already Inactive**

**HTTP Status:** `200 OK`

```
{
  "projectName": "Release_CI_Job",
  "active": false,
  "message": "CI Job is already inactive."
}
```

#### **Sample Error Response**

**HTTP Status:** `400 Bad Request`

```
{
  "code": "ARM-CI-API-053",
  "message": "CI Job name is required.",
  "details": "Provide a valid projectName in the request.",
  "help": "https://knowledgebase.autorabit.com/error-codes/ci-job-api-messages/ARM-CI-API-053"
}
```

#### **Functional Behavior**

* The CI Job becomes inactive.
* New commits do not automatically trigger the CI Job.
* Scheduled executions are skipped and logged.
* Existing CI Job configurations are retained.
* Any currently running build is allowed to continue.
* Deactivating an already inactive CI Job returns HTTP `200`.

_Screenshot: Deactivate CI Job API request and response._

### **2.4 Delete a CI Job**

The Delete API allows users to permanently remove an existing CI Job and its associated build history.

#### **API Endpoint**

```
DELETE {{baseUrl}}/api/cijobs/v1/delete/{jobname}
```

#### **Request Parameters**

| Parameter | Data Type | Parameter Type | Required | Description                   |
| --------- | --------- | -------------- | -------- | ----------------------------- |
| `jobname` | String    | Path           | Yes      | Name of the CI Job to delete. |

**Optional Parameters:** None.

**Request Body:** Not required.

#### **Sample Request**

```
DELETE {{baseUrl}}/api/cijobs/v1/delete/Release_CI_Job
```

#### **Sample Success Response**

_Illustrative JSON structure:_

```
{
  "projectName": "Release_CI_Job",
  "message": "CI Job deleted successfully."
}
```

#### **Sample Error Response – Running CI Job**

**HTTP Status:** `409 Conflict`

```
{
  "code": "ARM-CI-API-051",
  "message": "CI Job has a running build.",
  "details": "Wait until the running build completes before deleting the CI Job.",
  "help": "https://knowledgebase.autorabit.com/error-codes/ci-job-api-messages/ARM-CI-API-051"
}
```

#### **Functional Behavior**

* The CI Job is permanently removed.
* Associated build history is deleted.
* Running or queued CI Jobs cannot be deleted.
* The deletion is recorded in the audit log.

**Important:** Deleting a CI Job also deletes its associated build history. Review the job and its historical information before performing this operation.

_Screenshot: Delete CI Job API request and response._

### **Audit Logging**

All four lifecycle operations are recorded in the **CI Jobs** module of the ARM audit log.

| Operation  | Audit Behavior                             |
| ---------- | ------------------------------------------ |
| Create     | Records the user and newly created CI Job. |
| Activate   | Records the user and activated CI Job.     |
| Deactivate | Records the user and deactivated CI Job.   |
| Delete     | Records the user and deleted CI Job.       |

### **Common Error Codes**

| Error Code     | HTTP Status | Description                                    |
| -------------- | ----------- | ---------------------------------------------- |
| ARM-CI-API-001 | 404         | CI Job not found.                              |
| ARM-CI-API-014 | 409         | CI Job name already exists.                    |
| ARM-CI-API-050 | 403         | Insufficient permissions.                      |
| ARM-CI-API-051 | 409         | CI Job has a running build.                    |
| ARM-CI-API-052 | 409         | CI Job has a queued build.                     |
| ARM-CI-API-053 | 400         | CI Job name is required.                       |
| ARM-CI-API-054 | 400         | Unsupported CI Job type.                       |
| ARM-CI-API-056 | 400         | Missing or invalid CI Job configuration.       |
| ARM-CI-API-057 | 500         | Activation or deactivation failed.             |
| ARM-CI-API-058 | 500         | CI Job deletion did not complete successfully. |
| ARM-CI-API-059 | 500         | CI Job creation failed.                        |
| ARM-CI-API-060 | 400         | nCino CI Jobs are not supported.               |
| ARM-CI-API-061 | 409         | Another API request is modifying the CI Job.   |

### **Important Considerations**

* New CI Jobs are inactive by default unless explicitly configured as active.
* Inactive CI Jobs cannot be edited through the ARM UI until they are activated.
* Deactivating a CI Job does not terminate an existing running build.
* Running or queued CI Jobs cannot be deleted.
* Deleting a CI Job also deletes its build history.
* CI Job names are matched without case sensitivity.
* Ensure the specified CI Job group exists before assigning it during creation.
* nCino CI Jobs are not supported by these APIs.
* Existing CI Job management functionality through the ARM UI remains unchanged.
