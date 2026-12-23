# GitHub Signed Commits

AutoRABIT Release Management (ARM) supports digitally signed commits for GitHub repositories that enforce signed commit requirements.

With this feature, authorized users can configure commit signing credentials in ARM to generate digitally signed commits during supported version control operations. Once GitHub successfully verifies the commit signature, a **Verified** badge is displayed against the corresponding commit.

This allows organizations to maintain their existing GitHub repository security policies while performing version control operations through ARM.

### Benefits

* Supports GitHub repositories that enforce signed commits.
* Improves commit authenticity, integrity, and traceability.
* Helps organizations comply with repository security and governance policies.
* Eliminates the need to disable existing GitHub signed commit requirements.
* Allows signing credentials to be updated without re-registering the repository.
* Prevents unsigned commits when commit signing is enabled.

### Prerequisites

Before configuring signed commits in ARM, ensure that you have the following:

* A GitHub repository registered in ARM.
* A valid GitHub account with the required repository permissions.
* Valid commit signing credentials compatible with ARM and GitHub.
* A signing identity configured for signature verification in GitHub.
* The required permissions in ARM to configure and manage signing credentials.
* Access to the repository and branches where commit operations will be performed.

> **Note:** Commit signing is optional for GitHub repositories that do not enforce signed commit requirements. Existing repository configurations continue to function without additional configuration when commit signing is disabled.

### Understanding Signed Commits

A signed commit includes a digital signature that allows GitHub to verify the authenticity and integrity of the commit.

GitHub administrators can enforce signed commits through repository rulesets or branch protection rules. When the **Require signed commits** rule is enabled, GitHub checks commit signatures before accepting applicable changes to protected branches. [GitHub Docs](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets?ref=jessehouwing.net\&utm_source=chatgpt.com)

ARM supports generating signed commits using the configured signing credentials.

| Commit Type           | Description                                                                       |
| --------------------- | --------------------------------------------------------------------------------- |
| **Signed Commit**     | A commit generated with a digital signature using configured signing credentials. |
| **Verified Commit**   | A signed commit whose signature has been successfully verified by GitHub.         |
| **Unsigned Commit**   | A commit generated without a digital signature.                                   |
| **Unverified Commit** | A signed commit whose signature GitHub could not successfully verify.             |

### Verify Signed Commit Requirements in GitHub

Before configuring commit signing in ARM, you can verify whether your GitHub repository requires signed commits.

1. Log in to your GitHub account.
2. Navigate to the required repository.
3. Click **Settings**.
4. Navigate to **Rules → Rulesets**.
5. Select the applicable branch ruleset.
6. Verify whether the **Require signed commits** option is enabled.

_📷 \[Insert Screenshot – GitHub Repository Ruleset highlighting Require signed commits]_

If your organization manages repository rulesets centrally, contact your GitHub administrator to confirm the applicable signing requirements.

> **Note:** You do not need to disable or modify existing GitHub security rulesets to use signed commits in ARM.

### Configure Signed Commits in ARM

Authorized users can configure signing credentials for GitHub repositories registered in ARM.

1. Log in to your AutoRABIT account.
2. Navigate to **Settings → Repositories**.
3. Locate the GitHub repository for which you want to configure signed commits.
4. Open the applicable commit signing configuration.
5. Enable commit signing for the repository.

_📷 \[Insert Screenshot – GitHub Repository Configuration highlighting the Signed Commits option]_

6. Configure the required signing identity and signing credentials.
7. Validate the signing configuration.
8. Save the configuration.

_📷 \[Insert Screenshot – Signing Credentials Configuration with sensitive information masked]_

Once the signing configuration is successfully validated and saved, ARM uses the configured credentials to digitally sign commits generated through supported version control operations.

> **Important:** Signing credentials contain sensitive information. Ensure that only authorized users have permission to configure or modify them.

### Perform a Signed Commit Using EZ-Commit

Once commit signing is configured, users can continue performing commit operations through the existing EZ-Commit workflow.

1. Navigate to **Version Control → EZ-Commit**.
2. Select the GitHub repository configured for signed commits.
3. Select the required target branch.
4. Select the Salesforce org and metadata components to be committed.
5. Enter the required commit details and commit message.
6. Complete the remaining EZ-Commit configuration.
7. Initiate the commit operation.

_📷 \[Insert Screenshot – EZ-Commit screen with the configured GitHub repository and target branch]_

ARM uses the configured signing credentials to generate a digitally signed commit and push the changes to GitHub.

Once the operation is completed successfully, review the execution status and commit details in ARM.

_📷 \[Insert Screenshot – Successful EZ-Commit execution showing the Git commit revision]_

> **Note:** When commit signing is enabled, ARM does not fall back to generating an unsigned commit if the signing operation fails.

### Verify Signed Commits in GitHub

After successfully performing a commit operation through ARM, you can verify the commit signature in GitHub.

1. Log in to your GitHub account.
2. Navigate to the corresponding repository.
3. Select the branch where the changes were committed.
4. Click **Commits** to view the commit history.
5. Locate the commit generated through ARM.
6. Verify that the **Verified** badge appears against the commit.
7. Click the **Verified** badge to view additional signature verification details. [GitHub Docs](https://docs.github.com/en/authentication/troubleshooting-commit-signature-verification/checking-your-commit-and-tag-signature-verification-status?utm_source=chatgpt.com)

_📷 \[Insert Screenshot – GitHub Commit History displaying the Verified badge for an ARM-generated commit]_

_📷 \[Insert Screenshot – GitHub Commit Signature Verification Details]_

#### GitHub Signature Verification Status

GitHub displays signature verification statuses based on the result of its verification process.

| Status                    | Description                                                                                                              |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| 🟢 **Verified**           | GitHub successfully verified the commit signature.                                                                       |
| 🟠 **Partially verified** | GitHub verified the signature, but additional verification conditions apply, such as an author's vigilant mode settings. |
| 🔴 **Unverified**         | GitHub could not successfully verify the commit signature.                                                               |

For more information, refer to [About Commit Signature Verification](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification?utm_source=chatgpt.com). [GitHub Docs](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification?utm_source=chatgpt.com)

### Signed Commits in ARM Workflows

When commit signing is enabled, ARM uses the configured signing credentials for supported workflows that generate Git commits.

The following workflows are relevant to commit signing.

| Workflow                      | Signing Behavior                                                                         |
| ----------------------------- | ---------------------------------------------------------------------------------------- |
| **EZ-Commit**                 | Signs commits generated while committing Salesforce metadata changes to GitHub.          |
| **EZ-Merge**                  | Applies signing when the merge operation generates a new Git commit.                     |
| **Merge Conflict Resolution** | Applies signing to new commits generated after resolving merge conflicts.                |
| **Back Sync**                 | Applies signing when synchronizing changes back to the source branch generates a commit. |
| **CI Jobs**                   | Applies signing to supported CI Job operations that generate Git commits.                |
| **API-Based Commits**         | Applies signing to supported commit operations initiated through ARM APIs.               |

> **Note:** Commit signing applies only to supported operations that generate Git commits. Operations that only retrieve, compare, or validate metadata do not require commit signing.

### Update Signing Credentials

Signing credentials may need to be updated when they expire, are revoked, or are replaced as part of your organization's security policies.

Authorized users can update signing credentials without re-registering the GitHub repository.

1. Navigate to **Settings → Repositories**.
2. Locate the GitHub repository configured for signed commits.
3. Open the applicable commit signing configuration.
4. Replace the existing signing credentials with valid credentials.
5. Update the signing identity, if required.
6. Validate the updated configuration.
7. Save the changes.

_📷 \[Insert Screenshot – Update Signing Credentials Configuration]_

After updating the credentials, perform a commit operation and verify that GitHub displays the **Verified** badge for the newly generated commit.

### Error Handling

ARM validates the signing configuration before performing signed commit operations.

If the signing credentials are missing, invalid, expired, or revoked, ARM displays an error message and prevents the unsigned commit from being generated or pushed.

#### Missing or Invalid Signing Credentials

An example error message is shown below.

> Commit failed because the GitHub repository requires verified signed commits. Please configure valid commit signing credentials and retry.

#### Commit Signing Failure

An example error message is shown below.

> Commit signing failed. Please verify the configured signing credentials and try again.

_📷 \[Insert Screenshot – Commit Signing Failure with the corresponding error message]_

> **Important:** When commit signing is enabled, ARM does not automatically retry the operation using an unsigned commit. The signing issue must be resolved before retrying the operation.

### Troubleshooting

| Issue                                                             | Resolution                                                                                                                                            |
| ----------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Feature branch creation succeeds, but the commit operation fails. | Verify whether the target branch enforces signed commits and ensure that signing credentials are configured correctly in ARM.                         |
| Signing credentials are missing.                                  | Configure valid signing credentials for the GitHub repository.                                                                                        |
| Signing credentials are invalid.                                  | Verify the signing identity and credentials configured in ARM.                                                                                        |
| Signing credentials have expired or been revoked.                 | Replace the existing credentials with valid signing credentials and validate the configuration again.                                                 |
| GitHub displays an Unverified badge.                              | Review the signature verification details in GitHub and verify that the signing identity and associated signing credentials are configured correctly. |
| GitHub rejects the signed commit.                                 | Verify the applicable repository rulesets, branch protection requirements, signing configuration, and repository permissions.                         |
| Unable to configure or update signing credentials.                | Contact your ARM administrator to verify the required permissions.                                                                                    |
| Commit signing operation fails.                                   | Review the ARM execution logs, verify the signing configuration, and retry the operation.                                                             |

### Important Considerations

* Signed commit support applies to supported GitHub repositories registered in ARM.
* Commit signing is optional for repositories that do not require signed commits.
* Only authorized users can configure or modify signing credentials.
* Signing credentials are securely managed and must not be exposed in the user interface, execution logs, or API responses.
* Existing GitHub authentication configurations continue to function.
* Signing credentials can be replaced without re-registering the repository.
* ARM does not generate or push unsigned commits when signing is enabled and the signing operation fails.
* GitHub determines the final signature verification status.
* Existing repository security rulesets do not need to be disabled or bypassed.

### Frequently Asked Questions

#### Is commit signing mandatory for all GitHub repositories?

No. Commit signing is optional unless your GitHub repository or branch security policies require signed commits.

#### Do I need to re-register my existing GitHub repository?

No. Authorized users can configure or update signing credentials for an existing registered GitHub repository.

#### Do I need to disable the Require signed commits rule in GitHub?

No. Signed commit support allows ARM to generate digitally signed commits while retaining existing GitHub repository security policies.

#### How can I confirm whether a commit is successfully signed?

Navigate to the commit history in GitHub and verify whether the **Verified** badge appears against the commit. Click the badge to review the signature verification details.

#### What happens if commit signing fails?

ARM stops the commit operation and displays an error message. It does not fall back to an unsigned commit.

#### Will enabling signed commits affect my existing GitHub authentication?

Existing GitHub authentication configurations continue to function. Commit signing provides an additional mechanism for verifying commit authenticity.

#### Can I replace expired signing credentials?

Yes. Authorized users can replace existing signing credentials, validate the updated configuration, and continue performing signed commit operations without re-registering the repository.
