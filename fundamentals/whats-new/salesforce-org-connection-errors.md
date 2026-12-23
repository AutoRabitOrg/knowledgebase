# Salesforce Org Connection Errors

AutoRABIT Release Management (ARM) provides detailed error messages when a connection to a registered Salesforce org fails.

The error message identifies the affected Salesforce org, associated username, and the specific reason for the connection failure, when available. It also provides recommended actions to help users resolve the issue.

Depending on the authentication method and the reason for the failure, users may need to re-authenticate the org, update credentials, review Salesforce permissions, or contact their Salesforce administrator.

This helps users identify and resolve connection issues without unnecessarily re-authenticating multiple Salesforce orgs.

### Understanding Salesforce Org Connection Errors

When ARM encounters a Salesforce org connection failure, the error message displays the following information.

| Field                   | Description                                                               |
| ----------------------- | ------------------------------------------------------------------------- |
| **Salesforce Org Name** | Name of the affected Salesforce org registered in ARM.                    |
| **Username**            | Salesforce username associated with the affected org.                     |
| **Failure Reason**      | Specific reason for the connection failure, when available.               |
| **Recommended Action**  | Instructions to resolve the connection issue based on the failure reason. |

ARM provides connection error messages for the following authentication methods:

* **OAuth Authentication**
* **Standard Authentication (Username and Password)**

### Identify the Affected Salesforce Org

When performing operations involving multiple Salesforce orgs, such as Org-to-Org deployments, ARM identifies the specific org experiencing the connection failure.

For example, consider a deployment with the following configuration.

| Configuration       | Salesforce Org |
| ------------------- | -------------- |
| **Source Org**      | UAT            |
| **Destination Org** | Production Org |

If the destination org's authentication token has expired, ARM displays the following error message.

> Production Org ([integration@example.com](mailto:integration@example.com)): The saved Salesforce login expired or was revoked. Re-authenticate the org in Settings > Salesforce Org.

_📷 \[Insert Screenshot – Create Deployment screen displaying the connection error for the destination org]_

In this scenario, you only need to re-authenticate the **Production Org**. The UAT org does not require re-authentication.

Similarly, if the source org experiences a connection failure, the error message identifies the source org and its associated username.

### OAuth Authentication Errors

The following errors may occur when ARM attempts to connect to a Salesforce org registered using OAuth authentication.

#### 1. Access or Refresh Token Expired or Revoked

This error occurs when the saved Salesforce authentication token has expired or Salesforce has revoked the authorization.

**Error Message**

> Production Org ([integration@example.com](mailto:integration@example.com)): The saved Salesforce login expired or was revoked. Re-authenticate the org in Settings > Salesforce Org.

**Resolution**

1. Navigate to **Settings → Salesforce Org**.
2. Locate the affected Salesforce org.
3. Re-authenticate the org using the appropriate Salesforce credentials.
4. Retry the operation.

_📷 \[Insert Screenshot – Expired or Revoked Salesforce Authentication Token Error]_

#### 2. Salesforce User Is Inactive

This error occurs when the Salesforce user associated with the registered org has been deactivated.

**Error Message**

> Production Org ([integration@example.com](mailto:integration@example.com)): The Salesforce user is inactive. Ask your Salesforce admin to reactivate the user, or connect ARM with another authorized user.

**Resolution**

* Contact your Salesforce administrator to reactivate the user.
* Alternatively, reconnect the Salesforce org using another authorized Salesforce user.
* Retry the operation once access has been restored.

#### 3. Login Blocked by an IP Restriction

This error occurs when Salesforce blocks the connection because the originating IP address is outside the permitted IP ranges.

**Error Message**

> Production Org ([integration@example.com](mailto:integration@example.com)): Salesforce blocked the login because of an IP restriction. Ask your Salesforce admin to review the allowed IP ranges.

**Resolution**

1. Contact your Salesforce administrator.
2. Review the applicable Salesforce login IP restrictions.
3. Verify that the ARM connection originates from an approved IP address.
4. Retry the operation after the required configuration changes are completed.

#### 4. Login Outside Allowed Hours

This error occurs when ARM attempts to connect to Salesforce outside the login hours configured for the associated user.

**Error Message**

> Production Org ([integration@example.com](mailto:integration@example.com)): Salesforce blocked the login outside the user’s allowed login hours. Try again during those hours or contact your Salesforce admin.

**Resolution**

* Retry the operation during the permitted Salesforce login hours.
* Contact your Salesforce administrator to review the configured login hours, if required.

#### 5. Salesforce Application Access Not Approved

This error occurs when the Salesforce user has not been authorized to access the application used by ARM to establish the OAuth connection.

**Error Message**

> Production Org ([integration@example.com](mailto:integration@example.com)): The Salesforce user hasn’t approved the app ARM uses to connect. Ask your Salesforce admin to confirm app access, then re-authenticate the org.

**Resolution**

1. Contact your Salesforce administrator.
2. Verify that the Salesforce user has access to the application configured for ARM.
3. Complete the required authorization or approval process.
4. Re-authenticate the Salesforce org in ARM.
5. Retry the operation.

#### 6. Invalid Application Credentials

This error occurs when Salesforce rejects the application credentials used by ARM to establish the OAuth connection.

**Error Message**

> Production Org ([integration@example.com](mailto:integration@example.com)): Salesforce rejected the app credentials ARM uses to connect. Ask your Salesforce admin to verify the app configuration.

**Resolution**

1. Contact your Salesforce administrator.
2. Verify the configured application and its associated OAuth credentials.
3. Ensure that the application credentials are valid and active.
4. Update the configuration, if required.
5. Re-authenticate the Salesforce org and retry the operation.

> **Note:** Salesforce may return different technical errors for invalid application credentials. ARM displays a consistent user-friendly message for these failures.

#### 7. Salesforce Password Expired

This error occurs when the password associated with the Salesforce user has expired.

**Error Message**

> Production Org ([integration@example.com](mailto:integration@example.com)): The Salesforce user’s password has expired. Reset the password in Salesforce, then reconnect the org in ARM.

**Resolution**

1. Reset the affected user's password in Salesforce.
2. Navigate to **Settings → Salesforce Org** in ARM.
3. Reconnect the affected Salesforce org.
4. Retry the operation.

#### 8. Invalid Salesforce Session

This error occurs when the Salesforce session used by ARM is no longer valid.

**Error Message**

> Production Org ([integration@example.com](mailto:integration@example.com)): The Salesforce session is no longer valid. Re-authenticate the org in Settings > Salesforce Org.

**Resolution**

Re-authenticate the affected Salesforce org from **Settings → Salesforce Org** and retry the operation.

#### 9. Salesforce Login Rejected

This error occurs when Salesforce rejects the authentication request without providing a recognized failure reason.

**Error Message**

> Production Org ([integration@example.com](mailto:integration@example.com)): Salesforce rejected the login. Re-authenticate the org in Settings > Salesforce Org. If the issue continues, contact Support.

**Resolution**

1. Re-authenticate the affected Salesforce org.
2. Retry the operation.
3. If the issue persists, contact AutoRABIT Support with the error details.

#### 10. Unable to Reach Salesforce

This error occurs when ARM cannot establish a connection to Salesforce because of a network or connectivity issue.

**Error Message**

> Production Org ([integration@example.com](mailto:integration@example.com)): ARM couldn’t reach Salesforce. Check the connection and try again. If the issue continues, contact Support.

The possible causes include:

* Connection timeout
* DNS resolution failure
* Connection refusal
* Proxy connection failure

**Resolution**

1. Verify the connectivity between ARM and Salesforce.
2. Review the network and proxy configuration, where applicable.
3. Retry the operation.
4. If the issue persists, contact AutoRABIT Support.

> **Note:** Re-authenticating the Salesforce org may not resolve network-related connection failures.

### Standard Authentication Errors

The following errors may occur when ARM attempts to connect to a Salesforce org registered using Standard authentication with a username and password through Salesforce SOAP API login.

#### 1. Invalid Login Credentials

This error occurs when Salesforce rejects the username and password authentication request.

**Error Message**

> Production Org ([integration@example.com](mailto:integration@example.com)): Salesforce rejected the login. Check the username, password, and security token. If they’re correct, ask your Salesforce admin to check SOAP login settings and the Use Any API Auth permission.

**Resolution**

1. Verify the Salesforce username and password configured in ARM.
2. Verify the Salesforce security token, if applicable.
3. Ensure that SOAP API login is enabled and available for the Salesforce org.
4. Contact your Salesforce administrator to verify the **Use Any API Auth** permission.
5. Update the required configuration and retry the operation.

_📷 \[Insert Screenshot – Standard Authentication Invalid Login Error]_

#### 2. Missing Use Any API Auth Permission

This error occurs when the Salesforce user does not have the required **Use Any API Auth** permission for SOAP API login.

**Error Message**

> Production Org ([integration@example.com](mailto:integration@example.com)): The Salesforce user lacks the Use Any API Auth permission required for SOAP login. Ask your Salesforce admin to review the user’s permissions.

**Resolution**

1. Contact your Salesforce administrator.
2. Request a review of the permissions assigned to the Salesforce user.
3. Ensure that the **Use Any API Auth** permission is assigned in accordance with your organization's security policies.
4. Retry the connection in ARM.

Salesforce requires the **Use Any API Auth** permission for users authenticating through SOAP API `login()`. [Salesforce Help](https://help.salesforce.com/s/articleView?id=005132110\&language=en_US\&type=5\&utm_source=chatgpt.com)

#### 3. Salesforce Security Token Required

This error occurs when Salesforce requires a security token to authenticate the user.

**Error Message**

> Production Org ([integration@example.com](mailto:integration@example.com)): Salesforce requires a security token for this login. Update the security token for the org in Settings > Salesforce Org and try again.

**Resolution**

1. Obtain a valid security token from Salesforce.
2. Navigate to **Settings → Salesforce Org** in ARM.
3. Locate the affected Salesforce org.
4. Update the security token associated with the org.
5. Save the configuration and verify the connection.
6. Retry the operation.

_📷 \[Insert Screenshot – Salesforce Org Configuration highlighting the Security Token field with sensitive information masked]_

#### 4. Salesforce SOAP Login Unavailable

This error occurs when Salesforce SOAP API login is unavailable for the configured connection.

**Error Message**

> Production Org ([integration@example.com](mailto:integration@example.com)): Salesforce SOAP login is unavailable for this connection. Switch the org to OAuth using an External Client App (ECA).

**Resolution**

1. Contact your Salesforce administrator to configure an **External Client App (ECA)**.
2. Navigate to **Settings → Salesforce Org** in ARM.
3. Locate the affected Salesforce org.
4. Configure OAuth authentication using the External Client App.
5. Complete the Salesforce authorization process.
6. Verify the connection and retry the operation.

_📷 \[Insert Screenshot – Salesforce Org OAuth Authentication using External Client App]_

> **Important:** Salesforce is retiring SOAP API `login()` authentication. Customers using Standard authentication are encouraged to migrate their Salesforce org connections to OAuth using an External Client App (ECA). [Salesforce Help](https://help.salesforce.com/s/articleView?id=005132110\&language=en_US\&type=5\&utm_source=chatgpt.com)

For more information, refer to [Salesforce SOAP API Login Retirement and Security Requirements](https://help.salesforce.com/s/articleView?id=005132110\&language=en_US\&type=5\&utm_source=chatgpt.com).

### Re-authenticate a Salesforce Org

If the error message recommends re-authentication, follow the steps below to restore the Salesforce org connection.

1. Log in to your AutoRABIT account.
2. Navigate to **Settings → Salesforce Org**.
3. Locate the Salesforce org identified in the error message.
4. Verify that the org name and username match the details displayed in the error message.
5. Select the **Re-Authenticate** option for the affected Salesforce org.

_📷 \[Insert Screenshot – Salesforce Org screen highlighting the Re-Authenticate option]_

6. Complete the authentication process using the configured authentication method.
7. Verify that the connection is successful.
8. Return to the previous workflow and retry the operation.

_📷 \[Insert Screenshot – Successful Salesforce Org Re-authentication]_

> **Note:** If the connection failure is caused by an inactive user, insufficient permissions, IP restrictions, or invalid application credentials, resolve the underlying issue before re-authenticating the Salesforce org.

### Understanding Connection Error Logs

ARM records additional technical details associated with Salesforce connection failures in the application or execution logs to assist with troubleshooting.

While the user interface displays a user-friendly error message, the corresponding log retains the Salesforce error response or connection exception.

#### Sample Error Message and Log

**Error displayed in ARM**

> Production Org ([integration@example.com](mailto:integration@example.com)): The saved Salesforce login expired or was revoked. Re-authenticate the org in Settings > Salesforce Org.

**Corresponding Log**

```
Production Org (integration@example.com): The saved Salesforce login expired or was revoked. Re-authenticate the org in Settings > Salesforce Org.

{"error":"invalid_grant","error_description":"expired access/refresh token"}
```

_📷 \[Insert Screenshot – Execution Log displaying the Salesforce connection failure and technical error details]_

#### Salesforce Connection Error Reference

The following table lists the Salesforce error responses and their corresponding failure reasons handled by ARM.

| Authentication Type | Error Code or Log Response                                | Failure Reason                                           |
| ------------------- | --------------------------------------------------------- | -------------------------------------------------------- |
| OAuth               | `expired access/refresh token`                            | Access or refresh token expired or revoked               |
| OAuth               | `inactive user`                                           | Salesforce user is inactive                              |
| OAuth               | `ip restricted`                                           | Login blocked by IP restrictions                         |
| OAuth               | `invalid login hours`                                     | Login attempted outside permitted hours                  |
| OAuth               | `user hasn't approved this consumer`                      | Application access has not been approved                 |
| OAuth               | `invalid client credentials`                              | Invalid application credentials                          |
| OAuth               | `client identifier invalid`                               | Invalid application identifier                           |
| OAuth               | `invalid_client_id`                                       | Invalid application client ID                            |
| OAuth               | `INVALID_OPERATION_WITH_EXPIRED_PASSWORD`                 | Salesforce password expired                              |
| OAuth               | `INVALID_SESSION_ID`                                      | Salesforce session is no longer valid                    |
| OAuth               | `invalid_grant` without a recognized description          | Salesforce rejected the authentication request           |
| OAuth               | `SocketTimeoutException` or other connectivity exceptions | ARM could not reach Salesforce                           |
| Standard            | `INVALID_LOGIN`                                           | Salesforce rejected the login request                    |
| Standard            | `INSUFFICIENT_ACCESS` during SOAP login                   | ARM identifies a missing Use Any API Auth permission     |
| Standard            | `TOKEN_REQUIRED`                                          | Salesforce security token required                       |
| Standard            | `LOGIN_MUST_USE_SECURITY_TOKEN`                           | Login requires a Salesforce security token               |
| Standard            | `UNSUPPORTED_API_VERSION` during SOAP login               | SOAP login is unavailable for the configured API version |

> **Note:** Error codes must be interpreted in the context of the Salesforce operation being performed. Some Salesforce error codes can have additional causes outside authentication workflows.

### Supported ARM Workflows

Enhanced Salesforce org connection error messages are applicable across the following ARM modules and workflows.

| Module                       | Applicable Operations                               |
| ---------------------------- | --------------------------------------------------- |
| **Deployments**              | Create Deployment and Deployment Comparison         |
| **EZ-Commit**                | Commit and Pre-Validation                           |
| **EZ-Merge**                 | Merge Pre-Validation                                |
| **CI Jobs**                  | CI Job Execution, CI Job APIs, and Rollback         |
| **Org Sync**                 | Org Synchronization and Metadata Comparison         |
| **Profile Manager**          | Profile Retrieval and Updates                       |
| **Post-Deployment**          | Post-Deployment Activities and Custom Settings      |
| **Apex Tests**               | Apex Test Execution and Code Coverage Reports       |
| **Bulk Retrieve**            | Metadata Retrieval                                  |
| **Dataloader**               | Salesforce Data Operations                          |
| **Feature Migration**        | Feature Migration Operations                        |
| **Environment Provisioning** | Environment Provisioning Operations                 |
| **SFDX**                     | Scratch Orgs, Modularization, and Unlocked Packages |
| **Salesforce Org**           | Org Registration and Connection Verification        |

### Frequently Asked Questions

#### Do I need to re-authenticate all Salesforce orgs when a connection fails?

No. ARM identifies the affected Salesforce org and its associated username. Re-authenticate only the affected org when the error message recommends it.

#### Why does my Salesforce org connection fail even after re-authentication?

The issue may be related to Salesforce user permissions, inactive accounts, IP restrictions, login hours, application configuration, or network connectivity. Review the failure reason displayed in the error message and follow the recommended action.

#### What happens if Salesforce does not provide a specific failure reason?

ARM displays a general error message identifying the affected Salesforce org and username, along with the recommended troubleshooting steps.

#### Can I re-authenticate the Salesforce org directly from the error message?

No. Navigate to **Settings → Salesforce Org** to re-authenticate the affected org.

#### Does this enhancement apply to both OAuth and Standard authentication?

Yes. ARM provides authentication-specific error messages and recommended actions for both OAuth and Standard Salesforce org connections.

#### Are Salesforce credentials displayed in error messages?

No. Sensitive information, including passwords, security tokens, access tokens, and client secrets, is not displayed in connection error messages.

#### Do I need to enable any additional settings?

No additional configuration is required to use the enhanced Salesforce org connection error messages.
