# CI Job Clone API

### **Overview**

ARM has enhanced the existing CI Job Clone API to allow users to customize the branch, destination Salesforce Org, baseline revision, and active status when cloning a CI Job.

All other applicable configurations are inherited from the source CI Job.

**Availability:** ARM 26.4.12 onwards.

### **API Endpoint**

```
POST {{baseUrl}}/api/cijobs/v1/clone
```

### **Authentication and Headers**

| Header         | Value              | Required                     |
| -------------- | ------------------ | ---------------------------- |
| `token`        | ARM API token      | Yes                          |
| `Content-Type` | `application/json` | Yes, for JSON request bodies |
| `Accept`       | `application/json` | Recommended                  |

Generate an API token of type **API** through API Token Manager in ARM.

### **Permissions**

The following users can access the Clone API:

* Super Admin or Standard Admin.
* Users with CI Job List or Create CI Job permissions and access to the source CI Job.
* Users specifying a different branch or destination Salesforce Org must also have access to those resources.

### **Request Parameters**

| Parameter          | Data Type | Required | Description                                                          |
| ------------------ | --------- | -------- | -------------------------------------------------------------------- |
| `projectName`      | String    | **Yes**  | Name of the existing CI Job to clone.                                |
| `newProjectName`   | String    | **Yes**  | Unique name of the new CI Job.                                       |
| `branchName`       | String    | No       | Registered branch that the cloned CI Job should monitor.             |
| `deployedSFOrg`    | String    | No       | Registered destination Salesforce Org.                               |
| `baseLineRevision` | String    | No       | Baseline revision represented by a short SHA of up to 10 characters. |
| `active`           | Boolean   | No       | Specifies whether the cloned CI Job should be active or inactive.    |

**Note:** Use `baseLineRevision` for the Clone API. The Create and Update APIs use `baselineRevision`.

### **Sample Request 1 – Clone with Mandatory Parameters**

```
{
  "projectName": "Existing_CI_Job",
  "newProjectName": "New_CI_Job"
}
```

When optional parameters are omitted, ARM retains the existing cloning behavior.

### **Sample Request 2 – Clone with Optional Parameters**

```
{
  "projectName": "Existing_CI_Job",
  "newProjectName": "Release_CI_Job",
  "branchName": "release/feature-dev",
  "deployedSFOrg": "QA_Sandbox",
  "baseLineRevision": "55478d9",
  "active": false
}
```

This request clones the existing CI Job with a different branch, destination Salesforce Org, baseline revision, and inactive status.

### **Sample Success Response**

_Illustrative JSON structure:_

```
{
  "projectName": "Release_CI_Job",
  "repositoryName": "Salesforce_Repository",
  "branchName": "release/feature-dev",
  "deployedSFOrg": "QA_Sandbox",
  "baseLineRevision": "55478d9",
  "active": false
}
```

#### **Response Information**

| Information                | Description                                         |
| -------------------------- | --------------------------------------------------- |
| CI Job Name                | Name of the newly created CI Job.                   |
| Repository                 | Repository associated with the cloned CI Job.       |
| Branch                     | Configured branch.                                  |
| Destination Salesforce Org | Configured destination Org.                         |
| Baseline Revision          | Configured baseline revision.                       |
| Active Status              | Indicates whether the CI Job is active or inactive. |

_Screenshot: Clone API request and successful response in Postman._

### **Sample Error Response**

**HTTP Status:** `400 Bad Request`

```
{
  "code": "ARM-CI-API-016",
  "message": "Branch not registered in ARM",
  "details": "Specify a branch registered for the CI Job repository.",
  "help": "https://knowledgebase.autorabit.com/error-codes/ci-job-api-messages/ARM-CI-API-016"
}
```

The error code and HTTP status are documented in the guide; the message and details wording are illustrative.

### **Common Error Codes**

| Error Code     | HTTP Status | Description                                               |
| -------------- | ----------- | --------------------------------------------------------- |
| ARM-CI-API-001 | 404         | CI Job not found.                                         |
| ARM-CI-API-013 | 400         | Source CI Job is inactive.                                |
| ARM-CI-API-014 | 409         | CI Job name already exists.                               |
| ARM-CI-API-015 | 400         | Branch cannot be configured for this job type.            |
| ARM-CI-API-016 | 400         | Branch is not registered.                                 |
| ARM-CI-API-018 | 400         | Destination Org cannot be configured for this job type.   |
| ARM-CI-API-019 | 400         | Salesforce Org is not registered.                         |
| ARM-CI-API-042 | 400         | Baseline revision cannot be configured for this job type. |
| ARM-CI-API-045 | 409         | Another request is creating the same CI Job name.         |
| ARM-CI-API-050 | 403         | Insufficient permissions.                                 |
| ARM-CI-API-060 | 400         | nCino CI Jobs are not supported.                          |
| ARM-CI-API-061 | 409         | Another API request is modifying the CI Job.              |

### **Important Considerations**

* When any optional parameter is provided, the source CI Job must be active.
* When cloning to a different branch, the source job's baseline revision is not carried over.
* Existing schedule configurations are retained.
* Setting `active` to `false` deactivates the cloned CI Job.
* In ARM 26.4.12, a cloned CI Job may briefly remain active before deactivation. Avoid triggering builds during the cloning operation.
* Existing two-parameter Clone API requests remain supported, subject to the updated permission checks.
* nCino CI Jobs are not supported.
* A clone created with `active: false` generates a DEACTIVATED audit entry. The clone operation itself does not generate a separate audit entry.
