# GitHub App JWT Authentication

AutoRABIT Release Management (ARM) supports GitHub App authentication using **JSON Web Tokens (JWT)**, allowing organizations to connect GitHub repositories without requiring Personal Access Tokens (PATs), service accounts, or individual user authorization.

With this authentication method, ARM connects to GitHub using the GitHub App's identity and obtains short-lived installation access tokens to perform repository operations.

ARM automatically renews installation access tokens when required, including during long-running CI Jobs and deployment operations.

### Benefits

* Eliminates the dependency on Personal Access Tokens (PATs).
* Eliminates the need for dedicated GitHub service accounts.
* Does not require individual users to authorize repository access.
* Supports fine-grained repository permissions through GitHub Apps.
* Automatically renews short-lived installation access tokens.
* Allows administrators to update authentication credentials without re-registering the repository.
* Maintains existing GitHub authentication configurations.

### How GitHub App JWT Authentication Works

When a GitHub repository is registered using GitHub App JWT authentication, ARM performs the following operations automatically:

1. Generates a JSON Web Token (JWT) using the configured GitHub App identity and private key.
2. Authenticates with GitHub using the generated JWT.
3. Obtains a short-lived installation access token for the configured GitHub App installation.
4. Uses the installation access token to perform authorized repository operations.
5. Automatically renews the installation access token before it expires.

GitHub installation access tokens expire after one hour. ARM manages token renewal automatically, allowing long-running operations to continue without manual intervention. [GitHub Docs](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-as-a-github-app-installation?utm_source=chatgpt.com)

> **Note:** GitHub App JWT authentication uses the application identity to access repositories. Individual users are not required to complete an OAuth authorization process.

### Prerequisites

Before registering a GitHub repository using JWT authentication, ensure that you have the following:

* A GitHub account with the required permissions to create, configure, and install a GitHub App, or assistance from your GitHub administrator.
* A GitHub App configured with the required repository permissions.
* The GitHub App installed on the organization containing the required repository.
* A valid GitHub App ID.
* The GitHub App installation details.
* A valid GitHub App private key.
* The HTTPS clone URL of the GitHub repository.
* The required permissions to register or manage repositories in ARM.

### Configure a GitHub App

Before configuring JWT authentication in ARM, you must create and install a GitHub App in your GitHub organization.

If you already have a GitHub App configured with the required permissions and repository access, you can use the existing application.

#### Step 1. Create a GitHub App

1. Log in to your GitHub account.
2. Navigate to the required GitHub organization.
3. Click **Settings**.
4. Navigate to **Developer settings → GitHub Apps**.
5. Click **New GitHub App**.
6. Enter the required application details.

| Field                                       | Description                                                                           |
| ------------------------------------------- | ------------------------------------------------------------------------------------- |
| **GitHub App name**                         | Enter a unique name to identify the application, such as `AutoRABIT ARM Integration`. |
| **Homepage URL**                            | Enter the URL of your ARM instance or the appropriate application homepage.           |
| **Description**                             | Enter a description of the application's purpose.                                     |
| **Webhook**                                 | Configure webhook settings if required for your ARM integration.                      |
| **Repository permissions**                  | Configure the permissions required for GitHub repository operations.                  |
| **Where can this GitHub App be installed?** | Select the appropriate installation scope based on your organization's requirements.  |

7. Configure the required repository permissions.
8. Click **Create GitHub App**.

_📷 \[Insert Screenshot – GitHub App registration screen highlighting application details and installation scope]_

For more information, refer to [Registering a GitHub App](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/registering-a-github-app).

#### Step 2. Configure Repository Permissions

The GitHub App must have the appropriate permissions to perform repository operations initiated through ARM.

1. Navigate to **Developer settings → GitHub Apps**.
2. Select the GitHub App created for ARM.
3. Navigate to **Permissions & events**.
4. Expand **Repository permissions**.
5. Configure the permissions required for your ARM workflows.

The following table provides guidance on permissions commonly associated with repository operations.

| Repository Permission | Access Level                   | Purpose                                                                               |
| --------------------- | ------------------------------ | ------------------------------------------------------------------------------------- |
| **Contents**          | Read and write                 | Clone repositories, retrieve files, create branches, commit, merge, and push changes. |
| **Metadata**          | Read-only                      | Retrieve repository information.                                                      |
| **Pull requests**     | Read and write                 | Create, retrieve, and manage pull requests.                                           |
| **Commit statuses**   | Read and write, where required | Retrieve and update commit statuses.                                                  |
| **Webhooks**          | Read and write, where required | Create and manage repository webhooks.                                                |

6. Click **Save changes**.
7. Complete any required permission approvals for the GitHub App installation.

_📷 \[Insert Screenshot – GitHub App Repository Permissions configuration]_

> **Important:** Grant only the permissions required for your ARM workflows. Insufficient permissions may prevent specific repository operations from completing successfully.

#### Step 3. Obtain the GitHub App ID

1. Navigate to **Developer settings → GitHub Apps**.
2. Select the GitHub App configured for ARM.
3. Navigate to the **General** section.
4. Locate and copy the **App ID**.

_📷 \[Insert Screenshot – GitHub App General Settings highlighting the App ID]_

You will need the App ID when registering the GitHub repository in ARM.

> **Note:** The GitHub App ID and Client ID are different identifiers. Use the **App ID** for the ARM GitHub App JWT configuration.

#### Step 4. Generate a Private Key

A private key is required for ARM to generate and sign JWTs when authenticating with GitHub.

1. Navigate to the GitHub App's **General** settings.
2. Scroll down to the **Private keys** section.
3. Click **Generate a private key**.
4. GitHub downloads the generated private key in `.pem` format.
5. Store the downloaded private key securely.

_📷 \[Insert Screenshot – GitHub App Private Keys section highlighting Generate a private key]_

The generated private key will be used when configuring JWT authentication in ARM.

> **Important:** The private key is a sensitive credential. Do not share it through email, support tickets, screenshots, or unsecured communication channels.

For more information, refer to [Managing Private Keys for GitHub Apps](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/managing-private-keys-for-github-apps?utm_source=chatgpt.com).

#### Step 5. Install the GitHub App

The GitHub App must be installed on the GitHub organization containing the repository you want to register in ARM.

1. Navigate to **Developer settings → GitHub Apps**.
2. Select the GitHub App configured for ARM.
3. Click **Install App**.
4. Select the required GitHub organization.
5. Click **Install**.
6. Select one of the available repository access options.

| Option                       | Description                                                                                                                |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **All repositories**         | Grants the application access to all repositories within the selected organization, subject to its configured permissions. |
| **Only select repositories** | Grants the application access to specific repositories selected during installation.                                       |

7. If you select **Only select repositories**, choose the repositories that ARM needs to access.
8. Review the requested permissions.
9. Click **Install** to complete the installation.

_📷 \[Insert Screenshot – GitHub App Installation highlighting organization and repository access selection]_

Make a note of the GitHub organization and installation details. These will be required when configuring the repository in ARM.

> **Note:** Installing the GitHub App grants the application access to the selected repositories. Individual ARM users do not need to authorize the application separately.

### Register a GitHub Repository Using JWT Authentication

Once the GitHub App is configured and installed, register the repository in ARM.

#### Step 1. Configure Repository Details

1. Log in to your AutoRABIT account.
2. Navigate to **Settings → Repositories**.
3. Click **Register Repository**.
4. Select **GIT** from the **Version control system** dropdown.
5. Select **GitHub** from the **Git provider** dropdown.
6. Under **Access type**, select **GitHub App (JWT)**.

_📷 \[Insert Screenshot – Register Repository screen highlighting GitHub App (JWT) Access Type]_

7. Enter the following repository and authentication details.

| Field                           | Description                                                                                     |
| ------------------------------- | ----------------------------------------------------------------------------------------------- |
| **Display name**                | Enter a name to identify the repository in ARM.                                                 |
| **URL**                         | Enter the HTTPS clone URL of the GitHub repository.                                             |
| **App ID**                      | Enter the GitHub App ID obtained from the application's General settings.                       |
| **Installation (Organization)** | Specify the GitHub App installation associated with the organization containing the repository. |
| **Private key**                 | Provide the private key generated for the GitHub App.                                           |

**Example Repository URL**

```
https://github.com/example-organization/salesforce-project.git
```

_📷 \[Insert Screenshot – GitHub App JWT configuration displaying App ID, Installation, and masked Private Key]_

> **Note:** GitHub App JWT authentication does not require a username, password, PAT, or individual OAuth authorization.

#### Step 2. Validate the Connection

1. Verify that the App ID, GitHub App installation, repository URL, and private key are correct.
2. Click **Validate**.
3. ARM authenticates with GitHub using the configured GitHub App credentials.
4. Upon successful validation, ARM retrieves the repository's default branch information.

_📷 \[Insert Screenshot – Successful GitHub App JWT connection validation with the default branch populated]_

Unlike the GitHub OAuth authentication workflow, users are not redirected to GitHub to complete an **Authorize** step.

#### Step 3. Save the Repository

1. Select or confirm the **Default branch**.
2. Select the appropriate **Default branch type**.
3. Enable any additional repository options, such as **Enable SFDX** or **Enable nCino**, if applicable.
4. Click **Save**.

The repository is registered successfully and becomes available for supported ARM operations.

_📷 \[Insert Screenshot – Registered GitHub repository displaying GitHub App JWT authentication under Access Type]_

### Switch an Existing Repository to JWT Authentication

Administrators can update an existing GitHub repository to use GitHub App JWT authentication without re-registering the repository.

1. Navigate to **Settings → Repositories**.
2. Locate the GitHub repository you want to update.
3. Open the repository for editing.
4. Change the **Access type** to **GitHub App (JWT)**.
5. Configure the following details:
   * App ID
   * Installation (Organization)
   * Private key
6. Click **Validate**.
7. Verify that the connection is successful and the default branch is retrieved.
8. Click **Save**.

_📷 \[Insert Screenshot – Edit Repository screen showing the change to GitHub App JWT authentication]_

Once the configuration is updated, ARM uses the GitHub App installation to authenticate subsequent repository operations.

> **Note:** Existing GitHub repositories are not automatically migrated to JWT authentication. Administrators can continue using their existing authentication methods or switch individual repositories as required.

### Supported Version Control Operations

GitHub repositories registered using JWT authentication support the following ARM operations.

| Operation               | Description                                              |
| ----------------------- | -------------------------------------------------------- |
| **Clone**               | Clone the registered GitHub repository.                  |
| **Fetch**               | Retrieve the latest repository changes.                  |
| **Commit**              | Commit metadata changes to the repository.               |
| **Push**                | Push committed changes to GitHub.                        |
| **Branch Creation**     | Create branches in the registered repository.            |
| **Merge**               | Merge changes between branches.                          |
| **Pull Requests**       | Create and manage GitHub pull requests.                  |
| **Pull Request Status** | Retrieve and track pull request statuses.                |
| **Webhooks**            | Support repository webhook-based integrations.           |
| **EZ-Commit**           | Commit Salesforce metadata changes through ARM.          |
| **EZ-Merge**            | Perform supported merge operations through ARM.          |
| **CI Jobs**             | Execute CI Jobs using the registered GitHub repository.  |
| **Deployments**         | Deploy metadata from version control to Salesforce orgs. |

All supported repository operations use the configured GitHub App authentication and are subject to the permissions granted to the application.

### Automatic Token Renewal

GitHub App JWT authentication uses short-lived installation access tokens to perform repository operations.

ARM automatically manages the token lifecycle, including token generation and renewal.

* Installation access tokens are generated when required.
* ARM automatically renews access before expiration.
* Long-running CI Jobs and deployments continue without requiring manual reauthentication.
* Users do not need to manually generate, maintain, or replace installation access tokens.
* ARM does not require a long-lived Personal Access Token.

For example, if a CI Job runs for more than one hour, ARM automatically obtains renewed access when required, allowing subsequent GitHub operations to continue.

> **Note:** Automatic token renewal requires a valid GitHub App configuration, an active installation, and a valid private key.

### Update GitHub App Credentials

Administrators can update the GitHub App ID or replace the private key without re-registering the repository.

This is useful when rotating private keys or updating GitHub App configurations to meet organizational security requirements.

#### Replace a Private Key

1. Generate a new private key from the GitHub App's **General → Private keys** section.
2. Log in to ARM.
3. Navigate to **Settings → Repositories**.
4. Locate the GitHub repository configured with JWT authentication.
5. Open the repository for editing.
6. Replace the existing private key with the newly generated private key.
7. Click **Validate**.
8. Verify that the connection is successful.
9. Click **Save**.

_📷 \[Insert Screenshot – Edit Repository screen highlighting the masked Private Key field]_

After confirming that all applicable connections using the previous private key have been updated successfully, remove the previous private key from GitHub according to your organization's key rotation policy.

> **Important:** ARM stores the configured private key in encrypted form and masks it in the user interface. The private key is not exposed in execution logs or API responses.

### GitHub OAuth vs. GitHub App JWT Authentication

ARM supports both GitHub OAuth and GitHub App JWT authentication methods.

The following table explains the differences between GitHub App authentication through OAuth and JWT.

| Feature                            | GitHub App – OAuth                             | GitHub App – JWT                                              |
| ---------------------------------- | ---------------------------------------------- | ------------------------------------------------------------- |
| **Authentication identity**        | Authorized GitHub user                         | GitHub App installation                                       |
| **Individual user authorization**  | Required                                       | Not required                                                  |
| **GitHub App installation**        | Required for applicable repositories           | Required                                                      |
| **Personal Access Token**          | Not required                                   | Not required                                                  |
| **Dedicated service account**      | Not inherently required                        | Not required                                                  |
| **Access dependency**              | User authorization and application permissions | Application installation and permissions                      |
| **Token management**               | Managed through the OAuth authorization flow   | Automatically managed through installation access tokens      |
| **Dependency on authorizing user** | Yes                                            | No                                                            |
| **User authorization redirect**    | Required during authorization                  | Not required                                                  |
| **Recommended use case**           | User-authorized repository access              | Application-based repository access for enterprise automation |

For information about the existing GitHub OAuth authentication method, refer to [OAuth Support for GitHub](https://knowledgebase.autorabit.com/product-guides/arm-1/arm-features/version-control/introduction-to-version-control/oauth-support-for-github?utm_source=chatgpt.com).

### Troubleshooting

ARM displays an appropriate error message when GitHub App authentication or repository access fails.

| Issue                                | Possible Cause                                                                                | Recommended Action                                                                |
| ------------------------------------ | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| GitHub App is not installed          | The application is not installed on the required organization.                                | Install the GitHub App on the correct organization.                               |
| Repository access denied             | The repository is excluded from the GitHub App installation.                                  | Update the installation settings to include the required repository.              |
| Invalid App ID                       | The configured App ID is incorrect.                                                           | Verify the App ID against the GitHub App's General settings.                      |
| Invalid private key                  | The private key is incorrect, revoked, or associated with another GitHub App.                 | Configure a valid private key associated with the specified App ID.               |
| Invalid installation                 | The configured installation does not correspond to the application or organization.           | Verify the GitHub App installation details.                                       |
| Insufficient repository permissions  | The GitHub App does not have the permissions required for the requested operation.            | Review and update the GitHub App's repository permissions.                        |
| Default branch is not retrieved      | ARM cannot retrieve the repository information.                                               | Verify the repository URL, installation access, and application permissions.      |
| Commit or push operation fails       | The application lacks write permissions or the branch has additional protection rules.        | Verify Contents permissions and applicable branch protection requirements.        |
| Pull request operation fails         | Required pull request permissions are unavailable.                                            | Verify the GitHub App's Pull requests permissions.                                |
| Authentication fails during a CI Job | The private key has been revoked, the installation has been suspended, or access has changed. | Verify the GitHub App configuration and validate the repository connection again. |

_📷 \[Insert Screenshot – GitHub App validation error identifying missing installation or insufficient permissions]_

### Important Considerations

* GitHub App JWT authentication is applicable only to supported GitHub repositories.
* The GitHub App must be installed on the organization containing the repository.
* The application must have access to the required repository.
* Repository operations are governed by GitHub App permissions and applicable repository security policies.
* Individual users do not need to authorize the GitHub connection.
* Existing GitHub authentication methods remain unaffected.
* The private key and App ID can be updated without re-registering the repository.
* GitHub App JWT authentication does not bypass branch protection rules or repository rulesets.
* JWT authentication and GitHub signed commits are separate capabilities. Enabling JWT authentication alone does not guarantee a **Verified** commit signature.

### Frequently Asked Questions

#### Do I need a Personal Access Token to configure GitHub App JWT authentication?

No. ARM uses the GitHub App ID, installation details, and private key to obtain short-lived installation access tokens.

#### Do I need a dedicated GitHub service account?

No. ARM authenticates using the GitHub App installation, eliminating the need for a dedicated service account.

#### Do individual users need to authorize GitHub access?

No. Once the GitHub App is installed and configured in ARM, individual users do not need to complete an OAuth authorization process.

#### What happens if the administrator who configured the repository leaves the organization?

The repository connection is independent of the administrator's personal GitHub authorization. It continues to function as long as the GitHub App, installation, permissions, and private key remain valid.

#### What happens when the installation access token expires?

ARM automatically renews access when required. Users do not need to manually generate a new token or re-authenticate the repository.

#### Can CI Jobs run for more than one hour?

Yes. ARM automatically renews installation access tokens during long-running operations, allowing CI Jobs to continue without manual intervention.

#### Can I use the same GitHub App for multiple repositories?

Yes. The GitHub App can be used for multiple repositories, provided its installation includes those repositories and has the required permissions.

#### Can I replace the private key without re-registering the repository?

Yes. Administrators can update the private key from the existing repository configuration.

#### Will my existing GitHub repositories be affected?

No. Existing repositories configured using username/PAT, SSH Key, SSH Certificate, or OAuth authentication continue to function without additional configuration.

#### Does JWT authentication support GitLab, Bitbucket, or Azure DevOps?

No. This enhancement applies specifically to GitHub App authentication.
