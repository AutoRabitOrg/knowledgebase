# AutoRABIT Connector

## Salesforce Org Registration with AutoRABIT Connector

AutoRABIT Connector allows administrators to securely connect Salesforce orgs to AutoRABIT Release Management (ARM) through a centralized authentication and credential management process.

With AutoRABIT Connector, administrators can configure Salesforce authentication, manage product access, and authorize Salesforce org connections directly from Salesforce.

Once configured, ARM automatically manages Salesforce authentication through AuthHub for supported operations, including metadata retrieval, deployments, validations, CI Jobs, Dataloader, and nCino operations.

Existing Salesforce org registrations continue to function using their current authentication configurations.

### Availability and Compatibility

| Configuration                                     | Details                                                        |
| ------------------------------------------------- | -------------------------------------------------------------- |
| **ARM Release**                                   | 26.4.13                                                        |
| **Certified AutoRABIT Connector Package Version** | 1.13                                                           |
| **Salesforce Interface**                          | Lightning Experience                                           |
| **ARM New UI**                                    | Registration and management supported                          |
| **ARM Classic UI**                                | Read-only access to existing AutoRABIT Connector registrations |
| **Feature Availability**                          | Enabled upon request                                           |
| **Existing Salesforce Org Registrations**         | Unaffected                                                     |

> **Important:** AutoRABIT Connector integration is disabled by default. Contact AutoRABIT Support to request enablement for your account before proceeding with the configuration.

### Benefits

* Centralized Salesforce authentication and credential management.
* Automatic Salesforce access token management.
* Support for multiple OAuth authentication flows.
* Reusable Salesforce org connections across licensed AutoRABIT products.
* Support for interactive and non-interactive authentication.
* Compatibility with existing Salesforce org registrations.
* Reduced dependency on maintaining separate authentication configurations for individual AutoRABIT products.

### Prerequisites

Before configuring AutoRABIT Connector, ensure that you have the following:

* An active AutoRABIT ARM license.
* AutoRABIT Connector integration enabled for your ARM account.
* AutoRABIT Connector package version **1.13**, certified for ARM 26.4.13.
* Access to Salesforce Lightning Experience.
* Salesforce administrator permissions to install managed packages and configure Salesforce settings.
* An active Salesforce integration user with the required permissions.
* Access to Salesforce AppExchange.
* The required permissions to register and manage Salesforce orgs in ARM.
* Access to the ARM New UI.

> **Note:** The AutoRABIT Salesforce package is a Second-Generation Managed Package (2GP) and supports Salesforce Lightning Experience only. Salesforce Classic is not supported.

### Supported Authentication Flows

AutoRABIT Connector supports the following three inbound authentication flows.

| Authentication Flow                         | Description                                                                                     | Authentication Type |
| ------------------------------------------- | ----------------------------------------------------------------------------------------------- | ------------------- |
| **Client Credentials Flow**                 | Authenticates using application-level credentials and a configured Salesforce integration user. | Non-interactive     |
| **Authorization Code and Credentials Flow** | Allows a Salesforce user to sign in and authorize application access.                           | Interactive         |
| **JWT Bearer Flow**                         | Authenticates as a specified Salesforce user using a digitally signed JSON Web Token.           | Non-interactive     |

All three authentication flows have been validated with AutoRABIT Connector package version 1.13 for ARM 26.4.13.

### Configuration Overview

Complete the following steps to register a Salesforce org using AutoRABIT Connector.

| Step | Configuration                                   | Application         |
| ---- | ----------------------------------------------- | ------------------- |
| 1    | Install the AutoRABIT Connector package         | Salesforce          |
| 2    | Configure OAuth and Session Settings            | Salesforce          |
| 3    | Initiate Salesforce org registration            | ARM                 |
| 4    | Configure and authorize the outbound connection | AutoRABIT Connector |
| 5    | Configure and authorize the inbound connection  | AutoRABIT Connector |
| 6    | Enable ARM product access                       | AutoRABIT Connector |
| 7    | Configure and assign permission sets            | Salesforce          |
| 8    | Complete Salesforce org registration            | ARM                 |
| 9    | Verify the Salesforce org connection            | ARM                 |

### Step 1. Install the AutoRABIT Connector Package

The AutoRABIT Connector package must be installed in the Salesforce org that you want to register with ARM.

#### Install Through Salesforce AppExchange

1. Navigate to Salesforce **AppExchange** or **AgentExchange**.
2. Search for **AutoRABIT**.
3. Select the **AutoRABIT Salesforce DevOps Platform** application from the search results.

Follow the installation procedure based on your Salesforce environment.

#### Install in a Production or Developer Org

1. Click **Get It Now**.
2. Sign in using the Salesforce credentials associated with the target Production or Developer org.
3. Select the Salesforce org where you want to install the package.
4. Review the installation details.
5. Accept the Salesforce AppExchange terms and conditions.
6. Click **Confirm and Install**.

#### Install in a Sandbox

1. Click **Try It** on the AutoRABIT application listing.
2. Click **Continue to Installation**.
3. Select **Log In & Install**.
4. Sign in using the credentials of the target Salesforce Sandbox.

#### Install Using the Direct Package Installation URL

Alternatively, administrators can install the certified AutoRABIT Connector package using the following installation URL.

**AutoRABIT Connector Package v1.13**

```
${mydomain}/packaging/installPackage.apexp?p0=04tV1000001ePjtIAE
```

Replace `${mydomain}` with the complete My Domain URL of your target Salesforce org, including `https://`.

#### Complete the Package Installation

1. On the Salesforce package installation screen, select **Install for Admins Only**.
2. Click **Install**.
3. If prompted, review and approve access to the following Salesforce endpoints:
   * `login.salesforce.com`
   * `test.salesforce.com`
4. Click **Continue**.
5. Wait for the package installation to complete.

Once installation is complete, verify the installed package version under **Salesforce Setup → Installed Packages**.

> **Note:** If Salesforce indicates that the installation is taking longer than expected, wait for the installation completion screen or confirmation email before proceeding.

### Step 2. Configure Salesforce OAuth and Session Settings

After installing the AutoRABIT Connector package, configure the Salesforce settings required to establish the connection.

#### Configure OAuth Settings

1. Log in to your Salesforce org.
2. Navigate to **Setup**.
3. In the **Quick Find** box, search for **OAuth and OpenID Connect Settings**.
4. Open **OAuth and OpenID Connect Settings**.
5. Ensure that the following options are enabled:
   * **Allow Authorization Code and Credentials Flows**
   * **Require Proof Key for Code Exchange (PKCE) Extension for Supported Authorization Flows**
6. Review any confirmation message displayed by Salesforce and click **OK**.

#### Configure Session Settings

1. Navigate to **Setup**.
2. Search for **Session Settings** in the **Quick Find** box.
3. Review the following settings.

| Setting                                                    | Required Configuration |
| ---------------------------------------------------------- | ---------------------- |
| Lock sessions to the IP address from which they originated | Disabled               |
| Lock sessions to the domain in which they were first used  | Disabled               |

4. Save the changes.

These settings can affect AutoRABIT Connector authentication and subsequent API requests when the originating IP address or domain changes.

> **Important:** These are Salesforce org-level security settings. Review the impact with your Salesforce security administrator before disabling them, particularly in Production environments.

### Step 3. Initiate Salesforce Org Registration in ARM

1. Log in to your AutoRABIT account using the **New UI**.
2. Navigate to **Settings → Salesforce Org**.
3. Click **Register Salesforce Org**.
4. Under **Registration method**, select **AutoRABIT Connector**.
5. Click the **Select Salesforce Org** dropdown.

The dropdown displays Salesforce orgs that have already been authorized through AutoRABIT Connector and are available to ARM.

#### If the Salesforce Org Is Already Authorized

1. Select the required Salesforce org from the **Select Salesforce Org** dropdown.
2. Verify that the correct Salesforce org is selected.
3. Click **Add Org**.

If the required connector configuration, product access, and permissions are already in place, no additional connector setup is necessary.

#### If the Salesforce Org Is Not Listed

1. Expand **Authorize Org with AutoRABIT Connector**.
2. Locate the following connection details.

| Field             | Description                                                               |
| ----------------- | ------------------------------------------------------------------------- |
| **Subdomain**     | Identifies the AutoRABIT product instance associated with the connection. |
| **Client ID**     | Identifies the application used to establish the outbound connection.     |
| **Client Secret** | Credential used to authenticate the outbound connection.                  |

3. Copy the required values for configuring the outbound connection in Salesforce.

> **Important:** The Client Secret is sensitive information. Copy it only into the intended AutoRABIT Connector field. Do not include it in screenshots, support tickets, emails, or documentation.

### Step 4. Configure the Outbound Connection

The outbound connection establishes communication between the Salesforce AutoRABIT Connector and ARM.

1. Log in to the Salesforce org where the AutoRABIT Connector package is installed.
2. Open the **App Launcher**.
3. Search for and open **AutoRABIT Connector**.
4. Click **Configuration**.
5. Navigate to **System Connections**.
6. Under **Outbound Connection**, enter the connection details copied from ARM.
   * Subdomain
   * Client ID
   * Client Secret
7. Click **Authorize**.
8. Verify that the outbound connection is successfully authorized.

Once the outbound connection is authorized, the authentication flow selection and **Inbound Connection** configuration become available.

> **Note:** The inbound connection cannot be configured until the outbound connection is successfully authorized.

### Step 5. Configure the Inbound Connection

The inbound connection allows ARM to authenticate and perform operations against the Salesforce org.

Navigate to **AutoRABIT Connector → Configuration → System Connections** and select the required authentication flow.

> **Note:** Only one inbound authentication flow can be active at a time. Follow the configuration steps applicable to your organization's authentication requirements.

#### Option 1. Client Credentials Flow

Client Credentials Flow allows ARM to authenticate using application-level credentials without requiring an interactive Salesforce login for each token request.

##### Configure the External Client App

1. Navigate to **Salesforce Setup → External Client App Manager**.
2. Select the **AutoRABIT** External Client App.
3. Navigate to the **Policies** tab.
4. Click **Edit**.
5. Expand **OAuth Policies**.
6. Under **Plugin Policies**, set **Permitted Users** to **All users can self-authorize**.
7. Navigate to **OAuth Flows and External Client App Enhancements**.
8. Select **Enable Client Credentials Flow**.
9. In the **Run As (Username)** field, enter the Salesforce integration username.
10. Click **Save**.

##### Authorize the Inbound Connection

1. Open the **AutoRABIT Connector** application.
2. Navigate to **Configuration → System Connections**.
3. Enable **Client Credentials Flow**.
4. Review and accept the security acknowledgment displayed on the screen.
5. Click **Authorize**.
6. Verify that the inbound connection is successfully authorized.

> **Important:** Client Credentials Flow uses the permissions assigned to the configured Run As user and does not require an interactive login or MFA challenge for each token request. Ensure that the integration user has appropriate permissions and that this authentication method complies with your organization's security policies.

#### Option 2. Authorization Code and Credentials Flow

Authorization Code and Credentials Flow allows users to authenticate with Salesforce through an interactive sign-in and authorization process.

##### Configure the External Client App

1. Navigate to **Salesforce Setup → External Client App Manager**.
2. Select the **AutoRABIT** External Client App.
3. Navigate to **Policies → Edit**.
4. Expand **OAuth Policies**.
5. Enable **Enable Code and Credentials Flow for Guest Users**.
6. Ensure that **Enable Client Credentials Flow** is disabled.
7. Verify that **Permitted Users** is set to **Admin approved users are pre-authorized**.
8. Retain the required preconfigured permission set selections.
9. Click **Save**.

##### Authorize the Inbound Connection

1. Open **AutoRABIT Connector**.
2. Navigate to **Configuration → System Connections**.
3. Enable **Authorization Code and Credentials Flow**.
4. Under **Inbound Connection**, click **Authorize**.
5. Sign in using the intended Salesforce integration user.
6. Review the permissions displayed on the **Allow Access?** screen.
7. Click **Allow**.

If the currently signed-in Salesforce user is different from the intended integration user, select **Not you?** and sign in using the correct account.

8. Once authorization is successful, verify that the Inbound Connection displays **Authorized as: `<username>`**.

> **Note:** Non-System Administrator users completing this authorization must have the **AutoRABIT Setup User** permission set assigned before authorization.

#### Option 3. JWT Bearer Flow

JWT Bearer Flow allows ARM to authenticate as a specified Salesforce user using a digitally signed JSON Web Token (JWT), without requiring an interactive Salesforce login or OAuth consent screen.

##### Configure Remote Site Settings

For first-time JWT Bearer Flow configuration, verify that a Remote Site Setting exists for your ARM instance.

1. Navigate to **Salesforce Setup → Remote Site Settings**.
2. Click **New Remote Site**, if the required entry does not already exist.
3. Enter the following details.

| Field                | Example                             |
| -------------------- | ----------------------------------- |
| **Remote Site Name** | `AUTHUB`                            |
| **Remote Site URL**  | `https://<subdomain>.autorabit.com` |

Use the Subdomain value displayed under **Authorize Org with AutoRABIT Connector** in ARM.

4. Click **Save**.

##### Configure the External Client App

1. Navigate to **Salesforce Setup → Users**.
2. Locate the Salesforce integration user and identify the assigned **Profile**.
3. Navigate to **External Client App Manager**.
4. Select the **AutoRABIT** External Client App.
5. Navigate to **Policies → Edit**.
6. Expand **OAuth Policies**.
7. Under **Plugin Policies**, set **Permitted Users** to **Admin approved users are pre-authorized**.
8. Under **App Policies → Select Profiles**, move the integration user's profile from **Available Profiles** to **Selected Profiles**.
9. Leave **Select Permission Sets** empty for this authentication flow.
10. Ensure that the following options are disabled:
    * Enable Client Credentials Flow
    * Enable Code and Credentials Flow for Guest Users
11. Click **Save**.

##### Authorize the Inbound Connection

1. Open **AutoRABIT Connector**.
2. Navigate to **Configuration → System Connections**.
3. Enable **JWT Bearer Flow**.
4. In the **Username** field, search for and select the Salesforce integration user whose profile was configured in the External Client App.
5. Click **Authorize**.
6. Verify that the inbound connection is successfully authorized.

> **Important:** JWT Bearer Flow through AuthHub uses an AutoRABIT-managed certificate. Customers who require authentication using their own certificate must configure and use a local External Client App (ECA) instead of AuthHub.

### Step 6. Enable ARM Product Access

Once the inbound and outbound connections are successfully authorized, verify that the Salesforce org is enabled for ARM.

1. Open the **AutoRABIT Connector** application.
2. Navigate to **Products**.
3. Locate **ARM** in the list of available products.
4. Verify that the ARM product toggle is enabled.

Products with valid licenses are enabled by default in the documented registration workflow. Administrators can disable products that should not have access to the Salesforce org.

If a valid license is unavailable, the corresponding product displays a licensing message instead of an active enablement toggle.

> **Note:** If the ARM product toggle is disabled, the Salesforce org will not be available for selection in ARM.

### Step 7. Configure and Assign Permission Sets

The Salesforce integration user must have the required permissions to perform ARM operations.

#### Deploy Product Permission Sets

1. Open **AutoRABIT Connector**.
2. Navigate to **Licensing & Permissions**.
3. Click **Permission Sets**.
4. If the **AutoRABIT ARM** permission set is unavailable, click **Deploy Permission Sets**.
5. Wait for the permission set deployment to complete.
6. Refresh the **Permission Sets** page.

The deployment makes the permission sets available for licensed AutoRABIT products, including ARM, CodeScan, Guard, and Vault.

#### Configure the AutoRABIT ARM Permission Set

1. Navigate to **Licensing & Permissions → Permission Sets**.
2. Select **AutoRABIT ARM**.
3. Click **System Permissions**.
4. Click **Edit**.
5. Review and configure the following permissions according to your organization's requirements.

| Permission                | Purpose                                                     |
| ------------------------- | ----------------------------------------------------------- |
| **View All Data**         | Provides visibility into records across the Salesforce org. |
| **Modify All Data**       | Provides broad access to modify Salesforce data.            |
| **Customize Application** | Allows Salesforce application customization activities.     |
| **Manage Users**          | Allows applicable user management operations.               |

6. Click **Save**.
7. Confirm the changes by clicking **Save** again.

> **Important:** View All Data and Modify All Data provide extensive access across the Salesforce org. Where appropriate, configure object-level permissions through **Object Settings** according to your integration requirements and security policies.

#### Assign the AutoRABIT ARM Permission Set

1. Open the **AutoRABIT ARM** permission set.
2. Click **Manage Assignments**.
3. Click **Add Assignment**.
4. Select the authorized Salesforce integration user.
5. Click **Next**.
6. Configure the expiration date according to your organization's policies.
7. Click **Assign**.
8. Click **Done**.

#### Assign the AutoRABIT Setup User Permission Set

The requirement for the **AutoRABIT Setup User** permission set depends on the selected authentication flow and the integration user's profile.

| Authentication Flow                     | AutoRABIT Setup User Permission Set                                                                         |
| --------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Client Credentials Flow                 | Required for non-System Administrator users                                                                 |
| Authorization Code and Credentials Flow | Required for non-System Administrator users                                                                 |
| JWT Bearer Flow                         | Not required. The integration user's profile must be added to Selected Profiles in the External Client App. |

For authentication flows requiring this permission set:

1. Navigate to **Licensing & Permissions → Permission Sets**.
2. Select **AutoRABIT Setup User**.
3. Click **Manage Assignments → Add Assignment**.
4. Select the Salesforce integration user.
5. Click **Next**.
6. Configure the assignment expiration, if required.
7. Click **Assign → Done**.

> **Note:** The AutoRABIT Setup User permission set is separate from the AutoRABIT ARM permission set. Complete this assignment before inbound authorization when required by your selected authentication flow.

#### Additional Permissions for Non-Administrator Users

If the Salesforce integration user does not have a System Administrator profile, ensure that the user's profile includes the following permissions:

* API Enabled
* Modify Metadata Through Metadata API Functions
* Manage Profiles and Permission Sets
* View Setup and Configuration
* Customize Application

These requirements apply across all three supported authentication flows.

### Step 8. Complete Salesforce Org Registration in ARM

Once the Salesforce-side configuration, authorization, product enablement, and permission assignments are complete, return to ARM.

1. Navigate to **Settings → Salesforce Org**.
2. Click **Register Salesforce Org**.
3. Select **AutoRABIT Connector** as the registration method.
4. Click the **Refresh** icon next to the **Select Salesforce Org** dropdown.
5. Select the newly authorized Salesforce org from the dropdown.
6. Click **Add Org**.
7. Verify that the registered Salesforce org is available under **Settings → Salesforce Org**.

The Salesforce org is now available for supported ARM operations.

> **Note:** Once a Salesforce org has been configured through AutoRABIT Connector, other licensed AutoRABIT products enabled for that org can use the existing connector configuration without repeating the entire setup.

### Step 9. Verify the Salesforce Org Connection

After successfully registering the Salesforce org, verify that ARM can establish a connection.

1. Navigate to **Settings → Salesforce Org**.
2. Locate the newly registered Salesforce org.
3. Verify that the connection type is **AutoRABIT Connector**.
4. Perform the available connection verification operation.
5. Confirm that the connection is successful.

### Re-authorize a Salesforce Org

If the authorization associated with a Salesforce org becomes invalid or requires renewal, users can re-authorize the connection.

1. Open the **AutoRABIT Connector** application in Salesforce.
2. Navigate to **Configuration → System Connections**.
3. Review the authorization status of the inbound and outbound connections.
4. Select the available reauthorization option for the affected connection.
5. Complete the authorization process according to the configured authentication flow.
6. Verify that the connection is successfully authorized.
7. Return to ARM and verify the Salesforce org connectivity.
8. Retry the affected operation.

> **Note:** Reauthorization does not require changing the existing ARM connection type or re-registering the Salesforce org.

### Scratch Org Configuration

When a scratch org is created through the ARM UI using an AuthHub-enabled Dev Hub, additional configuration is required to establish the AutoRABIT Connector connection.

After the scratch org is created, ARM displays a **Setup required** status next to the scratch org name.

The scratch org creator also receives an email containing the required setup instructions.

#### Complete the Scratch Org Setup

1. Navigate to the Scratch Org listing in ARM.
2. Locate the newly created scratch org displaying **Setup required**.
3. Review the setup instructions displayed next to the scratch org name.
4. Select **Connect to AutoRABIT Connector App**.
5. Install the AutoRABIT Connector package in the scratch org.
6. Complete the Salesforce-side configuration described in this article.
7. Configure and authorize the required inbound and outbound connections.
8. Enable ARM product access and assign the required permission sets.
9. Complete the connection process and verify the scratch org status.

Once the required configuration is completed, the scratch org can be used for supported scratch org and deployment operations.

> **Important:** The **Setup required** status remains until the scratch org is successfully connected through AutoRABIT Connector.

### Supported Workflows

Salesforce orgs registered through AutoRABIT Connector support the following operations.

| Module                       | Supported Operations                                                      |
| ---------------------------- | ------------------------------------------------------------------------- |
| **Salesforce Org**           | Registration, reauthorization, and connection verification                |
| **Metadata Retrieval**       | Retrieve metadata from Salesforce orgs                                    |
| **Deployments**              | Deploy metadata to Salesforce orgs                                        |
| **Validations**              | Validate metadata changes against Salesforce orgs                         |
| **CI Jobs**                  | Execute CI Jobs requiring Salesforce connectivity                         |
| **Salesforce Queries**       | Execute supported Salesforce queries                                      |
| **Dataloader**               | Supported Salesforce data operations                                      |
| **nCino**                    | Supported nCino operations                                                |
| **Dev Hub and Scratch Orgs** | Scratch org creation, connector setup, and supported deployment workflows |

ARM automatically retrieves Salesforce access tokens through AuthHub when performing these operations.

### New UI and Classic UI Compatibility

AutoRABIT Connector registration and management are supported through the ARM New UI.

| Operation                                             | New UI                                   | Classic UI    |
| ----------------------------------------------------- | ---------------------------------------- | ------------- |
| Register using AutoRABIT Connector                    | Supported                                | Not supported |
| View existing AutoRABIT Connector registrations       | Supported                                | Supported     |
| Modify AutoRABIT Connector registrations              | Supported, subject to available settings | Read-only     |
| Manage AutoRABIT Connector authentication through ARM | Supported                                | Not supported |

> **Important:** Salesforce orgs registered through AutoRABIT Connector are available in read-only mode in the Classic UI. Use the ARM New UI to register and manage these connections.

### Connection Type Restrictions

Once a Salesforce org is registered using AutoRABIT Connector, its ARM connection type cannot be changed to another authentication type.

Similarly, existing Salesforce orgs registered using Standard or OAuth authentication cannot be directly switched to AutoRABIT Connector.

| Existing Connection Type | Target Connection Type | Supported |
| ------------------------ | ---------------------- | --------- |
| AutoRABIT Connector      | OAuth                  | No        |
| AutoRABIT Connector      | Standard               | No        |
| OAuth                    | AutoRABIT Connector    | No        |
| Standard                 | AutoRABIT Connector    | No        |

> **Important:** Choose the appropriate connection type during Salesforce org registration. Contact AutoRABIT Support if you have a requirement to migrate an existing Salesforce org to AutoRABIT Connector.

### Existing Salesforce Org Registrations

Salesforce orgs registered before AutoRABIT Connector integration is enabled continue to use their existing authentication configurations.

| Configuration                                    | Existing Salesforce Orgs             | AutoRABIT Connector-Managed Orgs |
| ------------------------------------------------ | ------------------------------------ | -------------------------------- |
| Authentication management                        | Existing ARM configuration           | AuthHub                          |
| Credential management                            | ARM                                  | AuthHub                          |
| Access token management                          | ARM                                  | AuthHub                          |
| Token renewal                                    | Existing ARM mechanism               | AuthHub                          |
| Automatic migration                              | No                                   | Not applicable                   |
| Existing ARM workflows                           | Supported                            | Supported                        |
| Direct conversion to another registration method | Subject to existing ARM restrictions | Not supported                    |

> **Note:** Existing Salesforce orgs are not automatically migrated to AutoRABIT Connector. Customers do not need to delete, re-register, or re-authenticate existing Salesforce orgs as part of this enhancement.

### Troubleshooting

| Issue                                                  | Recommended Action                                                                                                                                         |
| ------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AutoRABIT Connector registration method is unavailable | Verify that you are using the ARM New UI and contact AutoRABIT Support to confirm feature availability for your account.                                   |
| AutoRABIT package installation fails                   | Verify that Salesforce Lightning Experience is enabled and the installation user has the required permissions.                                             |
| AutoRABIT Connector application is unavailable         | Verify that the managed package installation has completed successfully.                                                                                   |
| Outbound Connection authorization fails                | Verify the Subdomain, Client ID, and Client Secret copied from ARM.                                                                                        |
| Inbound Connection is disabled                         | Complete the Outbound Connection authorization before selecting an authentication flow.                                                                    |
| Client Credentials Flow authorization fails            | Verify the Run As username, External Client App policies, and integration user permissions.                                                                |
| Authorization Code and Credentials Flow fails          | Verify Guest User flow settings and the AutoRABIT Setup User permission set, where required.                                                               |
| JWT Bearer Flow authorization fails                    | Verify Remote Site Settings, Selected Profiles, integration username, and External Client App policies.                                                    |
| ARM is unavailable under Products                      | Verify that a valid ARM license is available.                                                                                                              |
| AutoRABIT ARM permission set is unavailable            | Click Deploy Permission Sets, wait for deployment completion, and refresh the page.                                                                        |
| Salesforce org is unavailable in ARM                   | Verify both connections are authorized, ARM product access is enabled, and the required permission sets are assigned. Refresh the Salesforce org dropdown. |
| Scratch org displays Setup required                    | Complete the AutoRABIT Connector installation and configuration in the scratch org.                                                                        |
| Unable to edit an AuthHub-registered org in Classic UI | Switch to the ARM New UI.                                                                                                                                  |
| Unable to change the Salesforce org connection type    | Direct conversion between AutoRABIT Connector and OAuth or Standard authentication is unsupported.                                                         |
| Salesforce operations fail after registration          | Verify the integration user's Salesforce permissions and connector authorization status. Re-authorize the affected connection if required.                 |

### Frequently Asked Questions

#### Is AutoRABIT Connector enabled by default?

No. AutoRABIT Connector integration requires account-level enablement. Contact AutoRABIT Support to request activation.

#### Which AutoRABIT Connector package version is certified for ARM 26.4.13?

AutoRABIT Connector package version **1.13** has been validated and certified for ARM 26.4.13.

#### Is Salesforce Classic supported?

No. The AutoRABIT managed package supports Salesforce Lightning Experience only.

#### Can I register a Salesforce org through AutoRABIT Connector using the ARM Classic UI?

No. New AutoRABIT Connector registrations must be completed through the ARM New UI. Existing connector-managed registrations are available in read-only mode in the Classic UI.

#### Can I migrate an existing OAuth or Standard connection to AutoRABIT Connector?

Direct conversion of existing OAuth or Standard connections to AutoRABIT Connector is currently unsupported.

#### Can I change an AutoRABIT Connector registration to OAuth or Standard authentication?

No. Once a Salesforce org is registered using AutoRABIT Connector, its connection type cannot be changed to OAuth or Standard authentication.

#### Can existing Salesforce orgs and AutoRABIT Connector-managed orgs coexist?

Yes. Existing Salesforce org connections and AutoRABIT Connector-managed connections can operate within the same ARM account.

#### Do I need to install the AutoRABIT Connector package in every Salesforce org?

Yes. Each Salesforce org being configured through AutoRABIT Connector requires the package installation and applicable connector configuration.

#### Can I use multiple inbound authentication flows simultaneously?

No. Only one inbound authentication flow can be active for a Salesforce org at a time.

#### Can I use my own certificate for JWT authentication?

AuthHub uses an AutoRABIT-managed certificate. Customers requiring their own certificate must configure a local External Client App (ECA).

#### Why does my newly created scratch org display Setup required?

Scratch orgs created through the ARM UI using an AuthHub-enabled Dev Hub require additional AutoRABIT Connector configuration. Follow the instructions provided in the email or displayed next to the scratch org name.

#### Do I need to configure the connector separately for ARM, CodeScan, Guard, and Vault?

No. Once the Salesforce org is configured through AutoRABIT Connector, it can be made available to other licensed AutoRABIT products by enabling the corresponding product access and configuring the required permissions.

#### Does AutoRABIT Connector support Dataloader and nCino?

Yes. AuthHub-registered Salesforce orgs have been validated for supported ARM, Dataloader, and nCino operations.

#### Do I need to manually refresh Salesforce access tokens?

No. AuthHub manages Salesforce access tokens for connector-managed orgs.
