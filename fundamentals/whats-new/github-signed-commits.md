# GitHub Signed Commits

AutoRABIT Release Management (ARM) supports digitally signed Git commits using GNU Privacy Guard (GPG) keys.

This feature allows users to generate digitally signed commits through ARM for repositories that enforce signed commit requirements. Once the Git provider successfully verifies the commit signature, a **Verified** badge is displayed against the corresponding commit.

Signed commits help organizations maintain commit authenticity, traceability, and compliance with their repository security policies.

### Supported Git Providers

ARM supports GPG-based commit signing for the following Git providers:

* GitHub
* Bitbucket Cloud
* GitLab

### How Git Signed Commits Work

GPG commit signing uses a pair of cryptographic keys consisting of a public key and a private key.

The public key is configured in your Git provider account, while the private key and its associated passphrase are configured in ARM.

| Component       | Where to Configure                         | Purpose                                                 |
| --------------- | ------------------------------------------ | ------------------------------------------------------- |
| **Public Key**  | GitHub, Bitbucket Cloud, or GitLab account | Allows the Git provider to verify the commit signature. |
| **Private Key** | ARM Credentials or My Profile              | Allows ARM to digitally sign commits.                   |
| **Passphrase**  | ARM Credentials or My Profile              | Unlocks the private key during commit signing.          |

When a commit is initiated through ARM, the configured private key is used to generate a digital signature. The Git provider verifies the signature using the corresponding public key.

> **Important:** The committer email address used by ARM must match an email address associated with the GPG key. The same email address must also be verified on the Git provider account for the commit to receive the Verified badge.

### Prerequisites

Before configuring signed commits in ARM, ensure that you have the following:

* An active ARM account with the required permissions.
* A supported Git repository registered in ARM.
* Access to the Git provider account associated with the repository credentials.
* GnuPG installed on your local machine.
* The email address used by ARM when generating commits.
* The same email address added and verified in your Git provider account.

### Step 1. Install GnuPG

GnuPG is required to generate and export GPG keys.

Open a terminal or command prompt and execute the following command to verify whether GnuPG is installed.

```
gpg --version
```

If GnuPG is already installed, the command displays the installed version details.

Otherwise, follow the installation instructions based on your operating system.

#### macOS

Install GnuPG using Homebrew.

```
brew install gnupg
```

#### Windows

Download and install [Gpg4win](https://www.gpg4win.org/).

#### Linux

For Ubuntu or Debian-based distributions, execute the following command.

```
sudo apt install gnupg
```

Once the installation is complete, execute `gpg --version` again to verify the installation.

### Step 2. Generate a GPG Key

1. Open a terminal or command prompt.
2. Execute the following command.

```
gpg --full-generate-key
```

3. Provide the required information when prompted.

| Parameter         | Recommended Value                     | Description                                               |
| ----------------- | ------------------------------------- | --------------------------------------------------------- |
| **Kind of Key**   | RSA and RSA                           | Specifies the key algorithm.                              |
| **Key Size**      | 4096                                  | Specifies the RSA key length.                             |
| **Expiration**    | `1y` or as per organizational policy  | Determines the validity period of the key.                |
| **Real Name**     | Your name or integration user name    | Identifies the owner of the signing key.                  |
| **Email Address** | Email address used by ARM for commits | Associates the signing key with the committer's identity. |
| **Passphrase**    | A strong passphrase                   | Protects the private key.                                 |

4. Confirm the entered information and complete the key generation process.

_📷 \[Insert Screenshot – GPG Key Generation showing RSA key selection, key size, expiration, and email configuration]_

> **Note:** RSA 4096 is the key type tested with ARM's commit signing functionality. Compatibility with other key types has not been confirmed.

#### Retrieve the GPG Key ID

Once the key is generated, execute the following command to list the available private keys.

```
gpg --list-secret-keys --keyid-format=long
```

**Sample Output**

```
sec   rsa4096/3AA5C34371567BD2 2026-12-14 [SC]
uid   ARM Integration <integration@example.com>
```

The value displayed after the forward slash (`/`) represents the GPG Key ID.

In this example, the Key ID is `3AA5C34371567BD2`.

Copy the Key ID for use in the following steps.

_📷 \[Insert Screenshot – GPG Key listing highlighting the Key ID]_

### Step 3. Export the GPG Keys

After generating the GPG key, export the public and private keys into separate files.

Replace the sample Key ID in the following commands with your generated GPG Key ID.

#### Export the Public Key

Execute the following command.

```
gpg --armor --export 3AA5C34371567BD2 > public-key.asc
```

This generates a file named `public-key.asc`.

The public key contains the following format.

```
-----BEGIN PGP PUBLIC KEY BLOCK-----

<Public Key Content>

-----END PGP PUBLIC KEY BLOCK-----
```

The public key must be added to your Git provider account.

#### Export the Private Key

Execute the following command.

```
gpg --armor --export-secret-keys 3AA5C34371567BD2 > private-key.asc
```

Enter the passphrase associated with the GPG key when prompted.

This generates a file named `private-key.asc`.

The private key contains the following format.

```
-----BEGIN PGP PRIVATE KEY BLOCK-----

<Private Key Content>

-----END PGP PRIVATE KEY BLOCK-----
```

The private key must be configured in ARM.

| File              | Configuration Location | Sharing Restrictions       |
| ----------------- | ---------------------- | -------------------------- |
| `public-key.asc`  | Git provider account   | Can be shared publicly.    |
| `private-key.asc` | ARM                    | Must be kept confidential. |

> **Important:** Export only one GPG key per file. ARM does not accept multiple keys in a single private key configuration.
>
> Never share the private key or passphrase through email, chat, support tickets, or screenshots.

### Step 4. Configure the Public Key in Your Git Provider

Add the exported public key to the Git provider account associated with the credentials or OAuth connection used by ARM.

Copy the complete contents of `public-key.asc`, including the **BEGIN** and **END** lines.

Follow the instructions applicable to your Git provider.

#### GitHub

1. Log in to your GitHub account.
2. Click your profile picture and select **Settings**.
3. Navigate to **SSH and GPG keys**.
4. Click **New GPG key**.
5. Enter a title for the GPG key, if prompted.
6. Paste the complete contents of `public-key.asc`.
7. Click **Add GPG key**.

_📷 \[Insert Screenshot – GitHub SSH and GPG Keys screen highlighting New GPG key]_

For more information, refer to [Adding a GPG Key to Your GitHub Account](https://docs.github.com/en/authentication/managing-commit-signature-verification/adding-a-gpg-key-to-your-github-account?utm_source=chatgpt.com). [GitHub Docs](https://docs.github.com/en/authentication/managing-commit-signature-verification/adding-a-gpg-key-to-your-github-account?utm_source=chatgpt.com)

#### Bitbucket Cloud

1. Log in to your Bitbucket Cloud account.
2. Click the **Settings** icon.
3. Navigate to **Personal Bitbucket settings**.
4. Under **Security**, select **GPG keys**.
5. Click **Add key**.
6. Paste the complete contents of `public-key.asc`.
7. Save the GPG key.

_📷 \[Insert Screenshot – Bitbucket Cloud GPG Keys configuration]_

For more information, refer to [Use GPG Keys to Sign Commits in Bitbucket Cloud](https://support.atlassian.com/bitbucket-cloud/docs/use-gpg-keys-to-sign-commits/?utm_source=chatgpt.com). [Atlassian Support](https://support.atlassian.com/bitbucket-cloud/docs/use-gpg-keys-to-sign-commits/?utm_source=chatgpt.com)

#### GitLab

1. Log in to your GitLab account.
2. Click your profile picture.
3. Select **Edit profile**.
4. Navigate to **GPG keys**.
5. Click **Add new key**.
6. Paste the complete contents of `public-key.asc`.
7. Save the GPG key.

_📷 \[Insert Screenshot – GitLab GPG Keys configuration]_

For more information, refer to [Sign Commits with GPG in GitLab](https://docs.gitlab.com/user/project/repository/signed_commits/gpg/?utm_source=chatgpt.com). [GitLab Docs](https://docs.gitlab.com/user/project/repository/signed_commits/gpg/?utm_source=chatgpt.com)

> **Important:** Ensure that the email address associated with the GPG key is added and verified in the same Git provider account. A valid signature may still appear as Unverified if the email addresses do not match.

### Step 5. Configure the Private Key in ARM

The configuration of GPG signing credentials in ARM depends on the authentication method used to connect to the Git repository.

| Authentication Method | Configuration Location                   |
| --------------------- | ---------------------------------------- |
| Username and Password | Settings → Credentials                   |
| Personal Access Token | Settings → Credentials                   |
| SSH Key               | Settings → Credentials                   |
| OAuth                 | My Profile → My Version Control Mappings |
| CA Certificate        | GPG signing configuration is unavailable |

#### Option 1. Configure GPG Keys for Standard Credentials

For repositories connected using username and password, tokens, or SSH credentials, configure the GPG key within the associated ARM credential.

1. Log in to your AutoRABIT account.
2. Navigate to **Settings → Credentials**.
3. Create a new credential or edit the existing credential associated with the Git repository.
4. Locate the following fields.

| Field                  | Description                                               |
| ---------------------- | --------------------------------------------------------- |
| **GPG Private Key**    | Complete contents of the exported `private-key.asc` file. |
| **GPG Key Passphrase** | Passphrase configured during GPG key generation.          |

5. Paste the complete private key into the **GPG Private Key** field, including the BEGIN and END lines.
6. Enter the corresponding passphrase in the **GPG Key Passphrase** field.
7. Click **Save**.

_📷 \[Insert Screenshot – Settings → Credentials highlighting GPG Private Key and GPG Key Passphrase fields with sensitive information masked]_

ARM validates the GPG key and passphrase before saving the credential.

Once successfully configured, ARM uses the GPG key to sign commits generated using that credential.

> **Note:**
>
> * Both GPG fields are optional when configuring a credential that does not require commit signing.
> * Leave the passphrase empty only if the private key is not passphrase-protected.
> * When editing an existing credential, leaving the GPG Private Key field blank retains the previously configured key.
> * GPG signing fields are unavailable for CA certificate credentials.

#### Option 2. Configure GPG Keys for OAuth Repositories

For repositories connected using OAuth authentication, users can configure their GPG signing key through their individual version control mappings.

1. Log in to your AutoRABIT account.
2. Navigate to **My Profile**.
3. Open **My Version Control Mappings**.
4. Locate the required OAuth repository.
5. Click the **Key** icon associated with the repository.

The following tooltip is displayed when you hover over the icon.

> Add a GPG key to sign commits

_📷 \[Insert Screenshot – My Version Control Mappings highlighting the GPG Key icon against an OAuth repository]_

6. In the **GPG Key** dialog, enter the following details.

| Field                  | Description                                           |
| ---------------------- | ----------------------------------------------------- |
| **GPG Private Key**    | Paste the complete contents of `private-key.asc`.     |
| **GPG Key Passphrase** | Enter the passphrase associated with the private key. |

7. Click **Save**.

_📷 \[Insert Screenshot – GPG Key dialog displaying GPG Private Key and GPG Key Passphrase fields]_

Upon successful configuration, ARM displays the following confirmation message.

> GPG key saved. Commits to this repository will be signed with it.

The Key icon appears filled once a GPG key has been successfully configured.

_📷 \[Insert Screenshot – Successfully configured GPG Key with the filled Key icon]_

> **Important:** For OAuth repositories, the configured GPG key applies only to commits performed by the respective user against that repository through their OAuth connection. Other users must configure their own signing keys as required.

### Step 6. Perform a Signed Commit

Once the public key is configured in the Git provider and the corresponding private key is configured in ARM, users can continue performing their existing commit operations.

For example, to perform a signed commit using EZ-Commit:

1. Navigate to **Version Control → EZ-Commit**.
2. Select the repository associated with the configured GPG key.
3. Select the required destination branch.
4. Select the Salesforce org and metadata components.
5. Enter the commit message.
6. Complete the remaining commit configuration.
7. Initiate the commit operation.

ARM automatically signs the commit using the configured GPG private key.

_📷 \[Insert Screenshot – Successful EZ-Commit execution displaying the commit revision]_

> **Important:** When a GPG key is configured and signing fails, ARM stops the commit operation. It does not fall back to generating an unsigned commit.

### Step 7. Verify the Signed Commit

After successfully performing a commit through ARM, verify the commit signature in your Git provider.

1. Log in to your Git provider account.
2. Open the corresponding repository.
3. Navigate to the target branch.
4. Open the commit history.
5. Locate the commit generated through ARM.
6. Verify that the **Verified** badge appears against the commit.
7. Click the badge to review the signature verification details, where available.

_📷 \[Insert Screenshot – GitHub Commit History displaying the Verified badge for an ARM-generated commit]_

_📷 \[Insert Screenshot – Commit Signature Verification Details]_

#### Understanding Commit Verification Status

| Status           | Description                                                                    | Recommended Action                                                                        |
| ---------------- | ------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| **Verified**     | The Git provider successfully verified the commit signature.                   | No action required.                                                                       |
| **Unverified**   | A signature is present, but the Git provider could not successfully verify it. | Verify the public key and committer email address.                                        |
| **No Signature** | The commit was generated without a digital signature.                          | Verify that the credential or OAuth mapping used for the commit has a GPG key configured. |

#### Verify a Commit Locally

You can also verify the latest commit signature using Git after importing the corresponding public key into your local GPG keyring.

Execute the following command from the local repository.

```
git log --show-signature -1
```

The output displays the latest commit details and the associated GPG signature verification information.

### GPG Key Validation

ARM validates the GPG private key when the credential is saved and again when a signed commit is initiated.

The configured GPG key must meet the following requirements:

* The key must be a valid GPG private key.
* Only one private key must be provided.
* The key must support digital signing.
* The key must not be expired.
* The key must not be revoked.
* The private key must contain the required private key material.
* The correct passphrase must be provided for a passphrase-protected key.

If any of these validations fail, ARM displays an appropriate error message.

_📷 \[Insert Screenshot – GPG Key Validation Error displaying an invalid key or passphrase message]_

### Troubleshooting

The following table describes the validation messages displayed by ARM and the recommended corrective actions.

| Error Message                                                                                               | Possible Cause                                                         | Resolution                                                                              |
| ----------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| The GPG key is not a private key. Paste the block that starts with `-----BEGIN PGP PRIVATE KEY BLOCK-----`. | A public key or invalid content was provided.                          | Export and paste the correct private key.                                               |
| The GPG key holds more than one key. Export a single key and paste it again.                                | Multiple GPG keys were provided.                                       | Export a single key using its specific Key ID.                                          |
| The GPG key is protected by a passphrase. Enter the passphrase.                                             | The passphrase field is empty.                                         | Enter the passphrase associated with the private key.                                   |
| The passphrase does not unlock the GPG key.                                                                 | An incorrect passphrase was provided.                                  | Verify the passphrase and check for additional spaces.                                  |
| The GPG key has expired.                                                                                    | The configured key or its primary key has expired.                     | Extend the key validity or generate a new key and update both ARM and the Git provider. |
| The GPG key has been revoked.                                                                               | The configured key is revoked.                                         | Generate and configure a new GPG key.                                                   |
| The GPG key has no key that can sign. Export the full private key, including its signing key.               | The key does not support signing, or the signing component is missing. | Export the complete private key using `--export-secret-keys`.                           |
| The GPG key has no private part. Export the private key and paste it again.                                 | The exported key does not contain the required private key material.   | Export the key again from the machine containing the original private key.              |
| The GPG key could not be encrypted, so it was not saved.                                                    | ARM could not securely store the private key.                          | Retry the operation and contact AutoRABIT Support if the issue persists.                |

#### Commit Displayed as Unverified

If a commit is successfully generated through ARM but appears as **Unverified** in the Git provider, verify the following:

* The corresponding public key is added to the correct Git provider account.
* The email address associated with the GPG key matches the committer email address used by ARM.
* The email address is verified in the Git provider account.
* The public and private keys belong to the same GPG key pair.

#### Commit Generated Without a Signature

If a commit does not contain a signature, verify that the GPG private key is configured against the credential used for the commit.

For OAuth repositories, verify that the GPG key is configured against the correct repository under **My Profile → My Version Control Mappings**.

#### Commit Fails After the GPG Key Expires

ARM validates the GPG key at commit time. If a previously configured key expires, ARM prevents the commit from being created and displays an error identifying the affected credential.

Replace or renew the expired key before retrying the commit.

### Update or Replace a GPG Key

Administrators and authorized users can replace existing signing keys without re-registering the Git repository.

#### Replace a GPG Key for Standard Credentials

1. Generate a new GPG key pair.
2. Export the new public and private keys.
3. Add the new public key to your Git provider account.
4. Navigate to **Settings → Credentials** in ARM.
5. Edit the existing credential.
6. Paste the new private key into the **GPG Private Key** field.
7. Enter the corresponding **GPG Key Passphrase**.
8. Click **Save**.

#### Replace a GPG Key for OAuth Repositories

1. Add the new public key to your Git provider account.
2. Navigate to **My Profile → My Version Control Mappings**.
3. Locate the required repository.
4. Click the filled **Key** icon.
5. Enter the new GPG private key and passphrase.
6. Click **Save**.

After replacing the key, perform a commit and verify that the Git provider displays the **Verified** badge.

> **Important:** Add the new public key to your Git provider before replacing the private key in ARM to avoid signature verification failures during key rotation.

### Security Best Practices

* Use a dedicated GPG key for ARM to simplify credential management and key rotation.
* Protect the GPG private key using a strong passphrase.
* Store private keys and passphrases securely.
* Remove the exported `private-key.asc` file from your local machine after successfully configuring it in ARM, while retaining an appropriate secure backup according to your organization's policies.
* Never include private keys or passphrases in support tickets, screenshots, emails, or chat messages.
* Monitor GPG key expiration dates and rotate keys before they expire.
* Retain previous public keys in the Git provider where appropriate to preserve historical signature verification, subject to your organization's security policies.
* Replace compromised or revoked keys immediately.

ARM encrypts the configured GPG private key and passphrase before storing them. Once saved, these values are not displayed again or returned to the browser.

### Frequently Asked Questions

#### Is GPG commit signing mandatory?

No. GPG commit signing is optional unless your Git repository enforces signed commit requirements. Credentials without a configured GPG key continue to generate unsigned commits.

#### Which Git providers support GPG signed commits?

ARM supports GitHub, Bitbucket Cloud, and GitLab.

#### Which GPG key type should I use?

RSA 4096 is the key type tested with ARM's commit signing functionality. Other key types have not been confirmed.

#### Can I use my existing GPG key?

Yes, provided the key meets ARM's validation requirements and the associated email address matches the committer email used by ARM.

Using a dedicated GPG key for ARM is recommended.

#### Do I need to re-register my existing Git repository?

No. You can configure the GPG key through the associated credential or your OAuth repository mapping.

#### Can I configure GPG signing for an OAuth repository?

Yes. Navigate to **My Profile → My Version Control Mappings** and click the Key icon associated with the OAuth repository.

#### Can I configure GPG signing for CA certificate credentials?

No. GPG signing fields are unavailable for CA certificate credentials.

#### Can I configure multiple GPG keys in a single credential?

No. ARM accepts only one GPG private key per configuration.

#### What happens if I leave the GPG Private Key field blank while editing an existing credential?

ARM retains the previously configured GPG private key.

#### What happens if the GPG key expires?

ARM prevents the signed commit from being created and displays an error identifying the affected credential. Replace or renew the key before retrying the operation.

#### Will ARM generate an unsigned commit if signing fails?

No. When a signing key is configured, ARM stops the operation if the key cannot be used to sign the commit.

#### Is GitHub App JWT authentication the same as GPG commit signing?

No. GitHub App JWT authentication establishes repository access, while GPG signing provides a digital signature for individual Git commits. These capabilities serve different purposes.
