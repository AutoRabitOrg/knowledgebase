# AutoRABIT CodeScan - App Installation and Configuration Guide

{% hint style="warning" %}
**Salesforce UI compatibility notice:** The AutoRABIT package is a Second-Generation Managed Package (2GP) designed for Salesforce administrators to perform a one-time setup operation. It is supported exclusively in Salesforce Lightning Experience and is not compatible with Salesforce Classic. Please ensure that your Salesforce org is using Lightning Experience before proceeding with the AutoRABIT package installation and configuration. Customers using Salesforce Classic must switch to Lightning Experience to complete the setup, as supporting Salesforce Classic is not technically feasible for this 2GP package.
{% endhint %}

{% hint style="info" %}
**Purpose:** This guide walks administrators through installing the AutoRABIT Salesforce package, configuring the Salesforce OAuth settings required by the connector, authorizing inbound and outbound connections, enabling licensed products, assigning the AutoRABIT CodeScan permission set, and completing product-side Salesforce org registration for CodeScan.
{% endhint %}

## Process at a glance

<table><thead><tr><th valign="top">Step 1: Install</th><th valign="top">Step 2: Configure Salesforce</th><th valign="top">Step 3: Authorize Connector</th><th valign="top">Step 4: Register Org</th></tr></thead><tbody><tr><td valign="top">AppExchange / AgentExchange</td><td valign="top">OAuth &#x26; External Client App</td><td valign="top">Inbound + outbound</td><td valign="top">Product visibility + permissions</td></tr></tbody></table>

## 1. Before You Begin

Confirm the target Salesforce environment and the user accounts that will be used before starting the installation. This avoids installing into the wrong org or authorizing the connector with an unintended user.

* Choose the installation target: Production/Developer Org or Sandbox.
* Use a Salesforce account with sufficient access to install the package and update Setup settings.
* Identify the Salesforce user that will act as the AutoRABIT integration user.
* Decide which authentication flow you will use for the inbound connection (Client Credentials, Authorization Code and Credentials, or JWT Bearer) — this determines whether the integration user needs the AutoRABIT Setup User permission set or just their existing Profile added to Selected Profiles.
* Confirm that the customer has a valid CodeScan license enabled.

{% hint style="warning" %}
**Environment choice:** The AppExchange flow is different for Production/Developer organizations and Sandboxes. Follow only the path that matches the org you are configuring.
{% endhint %}

## 2. Locate the AutoRABIT Package

#### 1. Open Salesforce AppExchange / AgentExchange

Open the Salesforce marketplace in a browser. Sign in if prompted.

<figure><img src="../../../.gitbook/assets/autorabit-connector-salesforce-appexchange-agentexchange-landing-page-5a8ebc.jpg" alt="Salesforce AppExchange / AgentExchange landing page."><figcaption><p><em>Figure 1. Salesforce AppExchange / AgentExchange landing page.</em></p></figcaption></figure>

#### 2. Search for AutoRABIT

Use the marketplace search field and search for “AutoRABIT”.

<figure><img src="../../../.gitbook/assets/autorabit-connector-searching-marketplace-autorabit-f4dccc.jpg" alt="Searching the marketplace for AutoRABIT."><figcaption><p><em>Figure 2. Searching the marketplace for AutoRABIT.</em></p></figcaption></figure>

#### 3. Open the AutoRABIT listing

Select the AutoRABIT Salesforce DevOps Platform listing from the search results.

<figure><img src="../../../.gitbook/assets/autorabit-connector-autorabit-listing-marketplace-search-results-029657.jpg" alt="AutoRABIT listing in the marketplace search results."><figcaption><p><em>Figure 3. AutoRABIT listing in the marketplace search results.</em></p></figcaption></figure>

## 3. Install in a Production or Developer Org

#### 1. Select Get It Now

From the AutoRABIT listing, choose “Get It Now” to begin the production/developer installation flow.

<figure><img src="../../../.gitbook/assets/autorabit-connector-get-it-now-autorabit-listing-c43c8c.jpg" alt="“Get It Now” on the AutoRABIT listing."><figcaption><p><em>Figure 4. “Get It Now” on the AutoRABIT listing.</em></p></figcaption></figure>

#### 2. Authenticate to Salesforce

Log in with the Salesforce credentials associated with the target Production/Developer org.

<figure><img src="../../../.gitbook/assets/autorabit-connector-salesforce-sign-prompt-launched-from-marketplace-ec15ab.jpg" alt="Salesforce sign-in prompt launched from the marketplace."><figcaption><p><em>Figure 5. Salesforce sign-in prompt launched from the marketplace.</em></p></figcaption></figure>

#### 3. Use the correct Salesforce or business identity

If Salesforce requests account identification, use the Salesforce or business email tied to the intended org.

<figure><img src="../../../.gitbook/assets/autorabit-connector-salesforce-account-identification-screen-44291d.jpg" alt="Salesforce account identification screen."><figcaption><p><em>Figure 6. Salesforce account identification screen.</em></p></figcaption></figure>

#### 4. Select the target org

Choose the Production/Developer organization where the package should be installed. Verify the org before proceeding.

<figure><img src="../../../.gitbook/assets/autorabit-connector-selecting-production-developer-organization-e6f637.jpg" alt="Selecting the Production/Developer organization."><figcaption><p><em>Figure 7. Selecting the Production/Developer organization.</em></p></figcaption></figure>

#### 5. Accept the marketplace terms and confirm installation

Review the installation details, accept the Salesforce AppExchange terms and conditions, and select “Confirm and Install”. Salesforce then redirects you to the package installation page in the selected org.

<figure><img src="../../../.gitbook/assets/autorabit-connector-confirm-installation-details-confirm-install-968c93.jpg" alt="Confirm Installation Details and “Confirm and Install”."><figcaption><p><em>Figure 8. Confirm Installation Details and “Confirm and Install”.</em></p></figcaption></figure>

## 4. Install in a Sandbox

#### 1. Select Try It

For a Sandbox installation, use the “Try It” option on the AutoRABIT listing instead of “Get It Now”.

<figure><img src="../../../.gitbook/assets/autorabit-connector-try-it-option-sandbox-installation-path-bcd40f.jpg" alt="“Try It” option for the Sandbox installation path."><figcaption><p><em>Figure 9. “Try It” option for the Sandbox installation path.</em></p></figcaption></figure>

#### 2. Continue to installation

On the trial setup page, confirm the information shown and select “Continue to Installation”.

<figure><img src="../../../.gitbook/assets/autorabit-connector-sandbox-trial-setup-continue-installation-2e39ac.jpg" alt="Sandbox trial setup and “Continue to Installation”."><figcaption><p><em>Figure 10. Sandbox trial setup and “Continue to Installation”.</em></p></figcaption></figure>

#### 3. Log in and install

Select “Log In & Install”, then authenticate to the Sandbox in which the package will be installed.

<figure><img src="../../../.gitbook/assets/autorabit-connector-log-install-sandbox-installation-908224.jpg" alt="“Log In & Install” for the Sandbox installation."><figcaption><p><em>Figure 11. “Log In & Install” for the Sandbox installation.</em></p></figcaption></figure>

#### 4. Install for Admins Only

When the Salesforce package installation screen opens, select “Install for Admins Only”, then click “Install”.

<figure><img src="../../../.gitbook/assets/autorabit-connector-package-installation-scope-set-install-admins-554b62.jpg" alt="Package installation scope set to “Install for Admins Only”."><figcaption><p><em>Figure 12. Package installation scope set to “Install for Admins Only”.</em></p></figcaption></figure>

#### 5. Approve required third-party access

Salesforce may request approval for access to login.salesforce.com and test.salesforce.com. Select the option to grant access to these third-party sites, then click “Continue”.

<figure><img src="../../../.gitbook/assets/autorabit-connector-approve-third-party-access-prompt-3a663c.jpg" alt="Approve Third-Party Access prompt."><figcaption><p><em>Figure 13. Approve Third-Party Access prompt.</em></p></figcaption></figure>

{% hint style="info" %}
**Why this is required:** The package requires these Salesforce endpoints so the AutoRABIT applications can complete the authentication and connectivity flow shown in this procedure.
{% endhint %}

#### 6. Wait for package installation to complete

Do not begin post-install configuration until Salesforce confirms the package has finished installing.

<figure><img src="../../../.gitbook/assets/autorabit-connector-salesforce-package-installation-progress-110927.jpg" alt="Salesforce package installation in progress."><figcaption><p><em>Figure 14. Salesforce package installation in progress.</em></p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/autorabit-connector-salesforce-may-send-email-if-package-279190.jpg" alt="Salesforce may send an email if the package installation takes longer than expected."><figcaption><p><em>Figure 15. Salesforce may send an email if the package installation takes longer than expected.</em></p></figcaption></figure>

{% hint style="info" %}
**Long-running installation:** If Salesforce reports that the package is taking a long time to install, wait for either the completion screen or the Salesforce completion email before continuing.
{% endhint %}

## 5. Configure Salesforce OAuth and External Client App Settings

After the package is installed, configure the Salesforce OAuth settings required by the AutoRABIT Connector.

#### 1. Open OAuth and OpenID Connect Settings

In Salesforce Setup, search for and open “OAuth and OpenID Connect Settings”.

<figure><img src="../../../.gitbook/assets/autorabit-connector-salesforce-setup-navigation-oauth-openid-connect-fc4b1d.jpg" alt="Salesforce Setup navigation to OAuth and OpenID Connect Settings."><figcaption><p><em>Figure 16. Salesforce Setup navigation to OAuth and OpenID Connect Settings.</em></p></figcaption></figure>

#### 2. Enable the required OAuth settings

Verify that both of the following settings are enabled. If either is disabled, enable it:

* Allow Authorization Code and Credentials Flows
* Require Proof Key for Code Exchange (PKCE) Extension for Supported Authorization Flows

<figure><img src="../../../.gitbook/assets/autorabit-connector-required-oauth-settings-salesforce-setup-591a13.jpg" alt="Required OAuth settings in Salesforce Setup."><figcaption><p><em>Figure 17. Required OAuth settings in Salesforce Setup.</em></p></figcaption></figure>

#### 3. Confirm the Salesforce warning

When Salesforce displays a warning about changing the setting, review it and click “OK” to continue.

<figure><img src="../../../.gitbook/assets/autorabit-connector-salesforce-confirmation-dialog-when-changing-oauth-302070.jpg" alt="Salesforce confirmation dialog when changing OAuth settings."><figcaption><p><em>Figure 18. Salesforce confirmation dialog when changing OAuth settings.</em></p></figcaption></figure>

#### 4. Confirm Session Settings

In Setup, search for and open “Session Settings”. Under “Session Settings”, make sure both of the following are disabled in the org:

* Lock sessions to the IP address from which they originated
* Lock sessions to the domain in which they were first used

<figure><img src="../../../.gitbook/assets/autorabit-connector-session-settings-both-lock-sessions-ip-35dfdc.jpg" alt="Session Settings: both “Lock sessions to the IP address from which they originated” and “Lock sessions to the domain in which they were first used” disabled."><figcaption><p><em>Figure 19. Session Settings: both “Lock sessions to the IP address from which they originated” and “Lock sessions to the domain in which they were first used” disabled.</em></p></figcaption></figure>

{% hint style="info" %}
**Why this is required:** Leaving either setting enabled can cause the AutoRABIT Connector's authorization or ongoing API calls to be rejected if Salesforce detects a change in originating IP address or domain, since the integration doesn't always run from a single fixed location.
{% endhint %}

## 6. Configure and Authorize the Outbound Connection

Before you can select and authorize an inbound connection flow (Section 7), complete the Outbound Connection. The connector requires three values from CodeScan: Subdomain, Client ID, and Client Secret.

#### 1. Open Configuration

From the AutoRABIT Connector home page, click the “Configuration” card, then open “System Connections”. The Outbound Connection fields are shown first — the Inbound Connection section and the flow selection stay locked until the Outbound Connection is authorized.

<figure><img src="../../../.gitbook/assets/autorabit-connector-system-connections-outbound-connection-fields-blank-5f17ca.jpg" alt="System Connections with the Outbound Connection fields blank and the Inbound Connection section locked."><figcaption><p><em>Figure 20. System Connections with the Outbound Connection fields blank and the Inbound Connection section locked.</em></p></figcaption></figure>

#### 2. Sign in to the AutoRABIT product

Open CodeScan and sign in with your AutoRABIT account.

<figure><img src="../../../.gitbook/assets/autorabit-connector-log-codescan-cloud-7efe4d.jpg" alt="Log in to CodeScan Cloud."><figcaption><p><em>Figure 21. Log in to CodeScan Cloud.</em></p></figcaption></figure>

{% hint style="warning" %}
**Credential handling:** Client Secret values are sensitive. Copy them only into the intended connector field and avoid placing them in tickets, chat messages, or documentation.
{% endhint %}

### 6.1 CodeScan – First-Time Configuration

If this is the first time a Salesforce org is being registered with CodeScan, use the following steps.

#### 1. Click Add Project and select Salesforce

In CodeScan, click “Add Project” and choose “Salesforce” from the available connection types.

<figure><img src="../../../.gitbook/assets/autorabit-connector-add-new-project-dialog-codescan-salesforce-f3c12f.jpg" alt="“Add a new project” dialog in CodeScan, with Salesforce selected as the connection type."><figcaption><p><em>Figure 22. “Add a new project” dialog in CodeScan, with Salesforce selected as the connection type.</em></p></figcaption></figure>

#### 2. Open the Salesforce org authorization details

Expand “Authorize Org with AutoRABIT Connector”. CodeScan displays the information needed to authorize the org with AutoRABIT Connector.

<figure><img src="../../../.gitbook/assets/autorabit-connector-authorize-org-autorabit-connector-panel-showing-20e140.jpg" alt="“Authorize Org with AutoRABIT Connector” panel showing the Subdomain, Client ID, and Client Secret to copy into Salesforce."><figcaption><p><em>Figure 23. “Authorize Org with AutoRABIT Connector” panel showing the Subdomain, Client ID, and Client Secret to copy into Salesforce.</em></p></figcaption></figure>

#### 3. Copy the three connector values into Salesforce

Return to AutoRABIT Connector in Salesforce and populate the Outbound Connection fields (Configuration → System Connections → Outbound Connection, shown earlier in Section 6): Subdomain, Client ID, and Client Secret, copied from CodeScan.

<figure><img src="../../../.gitbook/assets/autorabit-connector-outbound-connection-fields-salesforce-populated-values-1077b4.jpg" alt="Outbound Connection fields in Salesforce populated with the values copied from CodeScan."><figcaption><p><em>Figure 24. Outbound Connection fields in Salesforce populated with the values copied from CodeScan.</em></p></figcaption></figure>

#### 4. Authorize the outbound connection

After all three values are entered, click “Authorize”. Confirm that the Outbound Connection changes to an authorized state before moving on.

### 6.2 CodeScan – Adding Another Org Later

If CodeScan has already been configured previously and you are registering an additional Salesforce org, use the following steps.

#### 1. Click Add Project and select Salesforce

In CodeScan, click “Add Project” and choose “Salesforce”.

<figure><img src="../../../.gitbook/assets/autorabit-connector-add-new-project-dialog-codescan-salesforce-f3c12f.jpg" alt="“Add a new project” dialog in CodeScan, with Salesforce selected as the connection type."><figcaption><p><em>Figure 25. “Add a new project” dialog in CodeScan, with Salesforce selected as the connection type.</em></p></figcaption></figure>

#### 2. Click Authorize Org with AutoRABIT Connector

In the Add New Org dialog, click “Authorize Org with AutoRABIT Connector” to expand the connector details.

<figure><img src="../../../.gitbook/assets/autorabit-connector-add-new-org-dialog-authorize-org-7b19ba.jpg" alt="Add New Org dialog, with “Authorize Org with AutoRABIT Connector” collapsed."><figcaption><p><em>Figure 26. Add New Org dialog, with “Authorize Org with AutoRABIT Connector” collapsed.</em></p></figcaption></figure>

#### 3. Copy the connector values

The expanded panel displays the Subdomain, Client ID, and Client Secret. Copy these values into the corresponding Outbound Connection fields in the Salesforce AutoRABIT Connector.

<figure><img src="../../../.gitbook/assets/autorabit-connector-authorize-org-autorabit-connector-panel-showing-20e140.jpg" alt="Add New Org dialog showing the Subdomain, Client ID, and Client Secret to copy into Salesforce."><figcaption><p><em>Figure 27. Add New Org dialog showing the Subdomain, Client ID, and Client Secret to copy into Salesforce.</em></p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/autorabit-connector-outbound-connection-fields-salesforce-populated-values-1077b4.jpg" alt="Outbound Connection fields in Salesforce populated with the values copied from CodeScan."><figcaption><p><em>Figure 28. Outbound Connection fields in Salesforce populated with the values copied from CodeScan.</em></p></figcaption></figure>

#### 4. Authorize

Click “Authorize” in AutoRABIT Connector to complete the outbound connection.

{% hint style="success" %}
**Outbound connection complete:** With the Outbound Connection authorized, continue to Section 7 to select and authorize your inbound connection flow.
{% endhint %}

## 7. Choose an Authentication Flow and Authorize the Inbound Connection

AutoRABIT Connector supports three ways to authorize the inbound connection between AutoRABIT and Salesforce: Client Credentials Flow, Authorization Code and Credentials Flow, and JWT Bearer Flow — listed here in the same left-to-right order they appear in System Connections. The flow toggles below only become available once the Outbound Connection (Section 6) is authorized. Complete the steps below to select a flow, then follow only the subsection for the flow you chose.

#### 1. Choose a connection flow

With the Outbound Connection authorized, open “System Connections” if it isn’t already. Under “Select the connection flow to use with this org,” toggle on the flow you want to use. Only one flow can be active at a time, and the Inbound Connection section changes to match the flow you select.

<figure><img src="../../../.gitbook/assets/autorabit-connector-system-connections-outbound-connection-authorized-no-ab62bd.jpg" alt="System Connections with the Outbound Connection authorized and no authentication flow selected yet."><figcaption><p><em>Figure 29. System Connections with the Outbound Connection authorized and no authentication flow selected yet.</em></p></figcaption></figure>

{% hint style="info" %}
**Choosing a flow**

* **Client Credentials Flow —** a non-interactive, application-level flow. AutoRABIT authenticates using a pre-configured integration user with no sign-in prompt. Review the security note in that section below before using it.
* **Authorization Code and Credentials Flow —** the default, interactive flow. A real Salesforce user signs in and approves access. Best when a person will complete setup and authorization should be tied to that person's login.
* **JWT Bearer Flow —** a non-interactive flow where AutoRABIT authenticates as a specific Salesforce user you choose, using a signed token instead of a login screen.
{% endhint %}

#### 2. Open External Client App Manager

From Setup, open “External Client App Manager”. The External Client App (ECA) itself — selecting the right entry, editing its policies, and enabling the correct flow — is configured per authentication flow in the subsections below.

{% hint style="info" %}
**Name change:** The External Client App is now named “AutoRABIT”. It was previously named “AutoRABIT Connector”, so you may still see the earlier name if you installed the app before this change.
{% endhint %}

<figure><img src="../../../.gitbook/assets/autorabit-connector-external-client-app-manager-salesforce-setup-bf62aa.jpg" alt="External Client App Manager in Salesforce Setup."><figcaption><p><em>Figure 30. External Client App Manager in Salesforce Setup.</em></p></figcaption></figure>

### 7.1 Client Credentials Flow

Use this flow only when you specifically need a non-interactive, application-level connection. Read the security note below before enabling it.

{% hint style="info" %}
**Where do the client ID and client secret come from?:** These values are entered in the Outbound Connection, completed in Section 6 above. Refer to Section 6 if you still need to obtain and enter them before continuing here.
{% endhint %}

#### 1. Enable the flow on the External Client App

In Setup, open External Client App Manager and select the “AutoRABIT” entry.

<figure><img src="../../../.gitbook/assets/autorabit-connector-select-autorabit-entry-external-client-app-manager-b12e51.jpg" alt="Select the “AutoRABIT” entry in External Client App Manager."><figcaption><p><em>Figure 31. Select the “AutoRABIT” entry in External Client App Manager.</em></p></figcaption></figure>

#### 2. Open OAuth Policies and locate Client Credentials Flow

Open the Policies tab, click Edit, expand “OAuth Policies”, and scroll to “OAuth Flows and External Client App Enhancements”. Before you check anything, both flow checkboxes are off.

<figure><img src="../../../.gitbook/assets/autorabit-connector-oauth-flows-external-client-app-enhancements-76c496.jpg" alt="“OAuth Flows and External Client App Enhancements” before Client Credentials Flow is enabled."><figcaption><p><em>Figure 32. “OAuth Flows and External Client App Enhancements” before Client Credentials Flow is enabled.</em></p></figcaption></figure>

#### 3. Set Permitted Users

Under “Plugin Policies,” set “Permitted Users” to “All users can self-authorize”.

#### 4. Enable Client Credentials Flow and set the Run As user

Check “Enable Client Credentials Flow”. A “Run As (Username)” field appears below it — enter the username of the Salesforce user whose permissions this connection should use.

<figure><img src="../../../.gitbook/assets/autorabit-connector-enable-client-credentials-flow-checked-run-0d43ff.jpg" alt="“Enable Client Credentials Flow” checked, with a Run As (Username) value entered."><figcaption><p><em>Figure 33. “Enable Client Credentials Flow” checked, with a Run As (Username) value entered.</em></p></figcaption></figure>

{% hint style="danger" %}
**Security consideration:** Client Credentials Flow uses application-level credentials with no interactive login or MFA challenge for each token request. Any access granted through this flow is tied entirely to the permissions of the Run As user, so choose that user carefully and confirm this trade-off is acceptable for your org before enabling it, especially in production.
{% endhint %}

#### 5. Save

Click “Save” and confirm the success message before moving on.

<figure><img src="../../../.gitbook/assets/autorabit-connector-external-client-app-saved-client-credentials-23422f.jpg" alt="External client app saved with Client Credentials Flow enabled and a Run As user configured."><figcaption><p><em>Figure 34. External client app saved with Client Credentials Flow enabled and a Run As user configured.</em></p></figcaption></figure>

#### 6. Turn on the flow in System Connections

Return to the AutoRABIT Connector app, open Configuration → System Connections, and toggle “Client Credentials Flow” on.

<figure><img src="../../../.gitbook/assets/autorabit-connector-client-credentials-flow-selected-system-connections-fe21e2.jpg" alt="Client Credentials Flow selected in System Connections."><figcaption><p><em>Figure 35. Client Credentials Flow selected in System Connections.</em></p></figcaption></figure>

#### 7. Accept and authorize

Check “I understand that Client Credentials uses application-level credentials without interactive user authentication for each token request, and accept the associated security considerations,” then click “Authorize”. Because this flow is non-interactive, the connection is authorized immediately with no sign-in prompt.

<figure><img src="../../../.gitbook/assets/autorabit-connector-inbound-connection-authorized-under-client-credentials-ef85ec.jpg" alt="Inbound connection authorized under Client Credentials Flow."><figcaption><p><em>Figure 36. Inbound connection authorized under Client Credentials Flow.</em></p></figcaption></figure>

### 7.2 Authorization Code and Credentials Flow

This is the flow most orgs already use, and matches the default behavior of the AutoRABIT Connector. Before you can turn this flow on in System Connections, the AutoRABIT External Client App (ECA) must have Guest User access enabled. Complete the ECA setup steps below first, then continue to the System Connections steps that follow.

{% hint style="info" %}
**Where do the client ID and client secret come from?:** These values are entered in the Outbound Connection, completed in Section 6 above. Refer to Section 6 if you still need to obtain and enter them before continuing here.
{% endhint %}

#### 1. Open the AutoRABIT External Client App

In Setup, open External Client App Manager, select the “AutoRABIT” entry, open the Policies tab, and click “Edit”.

<figure><img src="../../../.gitbook/assets/autorabit-connector-select-autorabit-entry-external-client-app-manager-b12e51.jpg" alt="Select the “AutoRABIT” entry in External Client App Manager."><figcaption><p><em>Figure 37. Select the “AutoRABIT” entry in External Client App Manager.</em></p></figcaption></figure>

#### 2. Enable Code and Credentials Flow for Guest Users

Expand “OAuth Policies” and scroll to “OAuth Flows and External Client App Enhancements.” Check “Enable Code and Credentials Flow for Guest Users.” Leave “Enable Client Credentials Flow” unchecked — this app's Selected Permission Sets and Permitted Users (set to “Admin approved users are pre-authorized”) are already correct and do not need to change for this flow.

<figure><img src="../../../.gitbook/assets/autorabit-connector-enable-code-credentials-flow-guest-users-813aab.jpg" alt="“Enable Code and Credentials Flow for Guest Users” unchecked, before it is enabled."><figcaption><p><em>Figure 38. “Enable Code and Credentials Flow for Guest Users” unchecked, before it is enabled.</em></p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/autorabit-connector-enable-code-credentials-flow-guest-users-195dc1.jpg" alt="“Enable Code and Credentials Flow for Guest Users” checked."><figcaption><p><em>Figure 39. “Enable Code and Credentials Flow for Guest Users” checked.</em></p></figcaption></figure>

#### 3. Save

Click “Save” on the External Client App policies page and confirm the success message before moving on.

<figure><img src="../../../.gitbook/assets/autorabit-connector-external-client-app-saved-code-credentials-740dba.jpg" alt="External client app saved with Code and Credentials Flow for Guest Users enabled."><figcaption><p><em>Figure 40. External client app saved with Code and Credentials Flow for Guest Users enabled.</em></p></figcaption></figure>

#### 4. Select the flow

Return to the AutoRABIT Connector app and open Configuration → System Connections. Toggle “Authorization Code and Credentials Flow” on. The Inbound Connection section shows a single “Authorize” button.

<figure><img src="../../../.gitbook/assets/autorabit-connector-authorization-code-credentials-flow-selected-inbound-220340.jpg" alt="Authorization Code and Credentials Flow selected, inbound connection not yet authorized."><figcaption><p><em>Figure 41. Authorization Code and Credentials Flow selected, inbound connection not yet authorized.</em></p></figcaption></figure>

#### 5. Authorize and sign in

Click “Authorize”. Salesforce opens the familiar “Allow Access?” consent screen. Review the requested permissions and the signed-in user shown, then click “Allow”.

<figure><img src="../../../.gitbook/assets/autorabit-connector-salesforce-allow-access-authorization-screen-49bfa8.jpg" alt="Salesforce “Allow Access?” authorization screen."><figcaption><p><em>Figure 42. Salesforce “Allow Access?” authorization screen.</em></p></figcaption></figure>

{% hint style="warning" %}
**Integration user requirement:** If the currently signed-in Salesforce user is not the intended integration user, use the “Not you?” option on the authorization screen and sign in as the correct user. The user completing this authorization must have the “AutoRABIT Setup User” permission set.
{% endhint %}

#### 6. Confirm the connection

After you click Allow, Salesforce returns you to System Connections and Inbound Connection shows “Authorized as: <username>” with Deauthorize and Re-authorize options.

<figure><img src="../../../.gitbook/assets/autorabit-connector-inbound-connection-authorized-under-authorization-code-0070f6.jpg" alt="Inbound connection authorized under Authorization Code and Credentials Flow."><figcaption><p><em>Figure 43. Inbound connection authorized under Authorization Code and Credentials Flow.</em></p></figcaption></figure>

### 7.3 JWT Bearer Flow

JWT Bearer Flow authorizes AutoRABIT to act as a specific Salesforce user without an interactive sign-in. Before you can turn this flow on in System Connections, the AutoRABIT External Client App (ECA) itself must be configured to permit it. Complete the ECA setup steps below first, then continue to the System Connections steps that follow.

{% hint style="info" %}
**Where do the client ID and client secret come from?:** These values are entered in the Outbound Connection, completed in Section 6 above. Refer to Section 6 if you still need to obtain and enter them before continuing here.
{% endhint %}

{% hint style="warning" %}
**Prerequisite:** Before continuing, identify the Salesforce user you intend to use as the integration user for this connection — the user AutoRABIT will authenticate as under this flow. You will need to know that user's Profile before configuring the External Client App below, and you will use that same username later when completing Inbound Connection.
{% endhint %}

#### 1. Create a Remote Site Setting for the AutoRABIT product

JWT Bearer Flow requires Salesforce to allow an outbound callout to the AutoRABIT product’s domain before the flow can be used. Client Credentials Flow and Authorization Code and Credentials Flow do not need this step — complete it only when you are setting up JWT Bearer Flow, before the steps below.

{% hint style="info" %}
**First-time setup only:** Create this Remote Site Setting only the first time AutoRABIT/AuthHub is configured in this org — before any flow (Client Credentials Flow or Authorization Code and Credentials Flow) has been set up here. If Client Credentials Flow or Authorization Code and Credentials Flow has already been configured in this org, the Remote Site Setting already exists from that earlier setup, and you can skip ahead to Step 2.
{% endhint %}

In Salesforce Setup, use the Quick Find box to search for “Remote Site Settings,” open it, and click “New Remote Site”.

<figure><img src="../../../.gitbook/assets/autorabit-connector-quick-find-box-salesforce-setup-showing-f13bcd.jpg" alt="Quick Find box in Salesforce Setup showing “Remote Site Settings.”"><figcaption><p><em>Figure 44. Quick Find box in Salesforce Setup showing “Remote Site Settings.”</em></p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/autorabit-connector-blank-new-remote-site-page-769166.jpg" alt="Blank “New Remote Site” page."><figcaption><p><em>Figure 45. Blank “New Remote Site” page.</em></p></figcaption></figure>

Enter a Remote Site Name of your choosing (for example, “AUTHUB”) and a Remote Site URL built from three parts: the prefix https://, the AutoRABIT product’s Subdomain, and the suffix .autorabit.com — for example, https://{subdomain}.autorabit.com. The Subdomain portion of that URL is the same Subdomain value shown on CodeScan’s “Add New Org” / “Register New Org” screen (see Section 6 above, where this same value was copied into the Outbound Connection fields).

<figure><img src="../../../.gitbook/assets/autorabit-connector-authorize-org-autorabit-connector-panel-showing-20e140.jpg" alt="CodeScan’s Subdomain value, also used earlier to populate the Outbound Connection in Section 6."><figcaption><p><em>Figure 46. CodeScan’s Subdomain value, also used earlier to populate the Outbound Connection in Section 6.</em></p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/autorabit-connector-remote-site-name-remote-site-url-d36fe1.jpg" alt="Remote Site Name and Remote Site URL entered, ready to save."><figcaption><p><em>Figure 47. Remote Site Name and Remote Site URL entered, ready to save.</em></p></figcaption></figure>

Click “Save”.

<figure><img src="../../../.gitbook/assets/autorabit-connector-remote-site-setting-saved-a9d16d.jpg" alt="Remote Site Setting saved."><figcaption><p><em>Figure 48. Remote Site Setting saved.</em></p></figcaption></figure>

{% hint style="success" %}
**Remote site setting complete:** With the Remote Site Setting saved, Salesforce will allow the outbound callout to the AutoRABIT product’s domain needed for JWT Bearer Flow. Continue with the External Client App configuration below.
{% endhint %}

#### 2. Open the AutoRABIT External Client App

In Setup, open External Client App Manager, select the “AutoRABIT” entry, open the Policies tab, and click “Edit”.

<figure><img src="../../../.gitbook/assets/autorabit-connector-select-autorabit-entry-external-client-app-manager-b12e51.jpg" alt="Select the “AutoRABIT” entry in External Client App Manager."><figcaption><p><em>Figure 49. Select the “AutoRABIT” entry in External Client App Manager.</em></p></figcaption></figure>

#### 3. Review the current OAuth Policies state

Expand “OAuth Policies.” If you configured Client Credentials Flow earlier (see 7.1), “Enable Client Credentials Flow” is still checked here and “Permitted Users” is still set to “All users can self-authorize.” The steps below update both of these for JWT Bearer Flow.

<figure><img src="../../../.gitbook/assets/autorabit-connector-current-oauth-policies-state-before-jwt-a95e79.jpg" alt="Current OAuth Policies state before JWT Bearer Flow setup: Client Credentials Flow still enabled, Permitted Users dropdown open."><figcaption><p><em>Figure 50. Current OAuth Policies state before JWT Bearer Flow setup: Client Credentials Flow still enabled, Permitted Users dropdown open.</em></p></figcaption></figure>

#### 4. Confirm Permitted Users under Plugin Policies

Under “Plugin Policies,” set “Permitted Users” to “Admin approved users are pre-authorized.”

<figure><img src="../../../.gitbook/assets/autorabit-connector-plugin-policies-permitted-users-set-admin-ef2078.jpg" alt="Plugin Policies with Permitted Users set to “Admin approved users are pre-authorized,” shown here before the OAuth flow checkboxes below are disabled."><figcaption><p><em>Figure 51. Plugin Policies with Permitted Users set to “Admin approved users are pre-authorized,” shown here before the OAuth flow checkboxes below are disabled.</em></p></figcaption></figure>

#### 5. Confirm the integration user's Profile

Before selecting anything on the External Client App's policies page, confirm which Profile is assigned to the Salesforce user you intend to authenticate as under this flow. In Setup, open Users, open that user's detail page, and note the value in the Profile field. You will select this same profile in the next step.

<figure><img src="../../../.gitbook/assets/autorabit-connector-salesforce-user-detail-page-confirming-integration-0a3f2b.jpg" alt="Salesforce user detail page confirming the integration user's Profile — here, “TEST Team” has the “Standard User” profile."><figcaption><p><em>Figure 52. Salesforce user detail page confirming the integration user's Profile — here, “TEST Team” has the “Standard User” profile.</em></p></figcaption></figure>

#### 6. Move that Profile into Selected Profiles

Under “App Policies,” find “Select Profiles.” In the Available Profiles list, select the profile you confirmed for the integration user in the previous step (“Standard User” in this example) and move it into Selected Profiles. Leave “Select Permission Sets” empty — no permission set needs to be assigned on this page for JWT Bearer Flow.

<figure><img src="../../../.gitbook/assets/autorabit-connector-select-profiles-integration-user-s-profile-26a20c.jpg" alt="Select Profiles: the integration user's profile selected in Available Profiles, ready to move. Select Permission Sets is left empty."><figcaption><p><em>Figure 53. Select Profiles: the integration user's profile selected in Available Profiles, ready to move. Select Permission Sets is left empty.</em></p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/autorabit-connector-profile-moved-into-selected-profiles-select-b9eb06.jpg" alt="The profile moved into Selected Profiles. Select Permission Sets remains empty."><figcaption><p><em>Figure 54. The profile moved into Selected Profiles. Select Permission Sets remains empty.</em></p></figcaption></figure>

{% hint style="info" %}
**Why profiles, not a permission set:** JWT Bearer Flow authenticates as a specific Salesforce user and relies on that user's own Profile and permissions. Adding the integration user's Profile to Selected Profiles is what authorizes the External Client App to act on behalf of that user; no separate permission set assignment is required on this page for this flow.
{% endhint %}

#### 7. Disable the other OAuth flows for this app

Still under “OAuth Policies,” scroll to “OAuth Flows and External Client App Enhancements.” Make sure “Enable Client Credentials Flow” is unchecked, and uncheck “Enable Code and Credentials Flow for Guest Users” if it is turned on. Both checkboxes must be off before you save, so that JWT Bearer Flow is the only inbound flow this External Client App allows.

<figure><img src="../../../.gitbook/assets/autorabit-connector-enable-client-credentials-flow-enable-code-92d6ae.jpg" alt="“Enable Client Credentials Flow” and “Enable Code and Credentials Flow for Guest Users” both unchecked. (Cropped to the OAuth Flows section; Select Profiles/Select Permission Sets are unchanged from the previous step.)"><figcaption><p><em>Figure 55. “Enable Client Credentials Flow” and “Enable Code and Credentials Flow for Guest Users” both unchecked. (Cropped to the OAuth Flows section; Select Profiles/Select Permission Sets are unchanged from the previous step.)</em></p></figcaption></figure>

{% hint style="info" %}
**Why this matters:** Leaving another flow enabled on the External Client App alongside JWT Bearer Flow widens how this app can be authorized beyond the single pre-authorized user you intend. Disabling the other flows keeps JWT Bearer Flow as the only way this app can be used for the inbound connection.
{% endhint %}

#### 8. Save

Click “Save” on the External Client App policies page and confirm the success message before moving on.

<figure><img src="../../../.gitbook/assets/autorabit-connector-external-client-app-saved-permitted-users-4ff882.jpg" alt="External Client App saved with Permitted Users and flow settings in place. (Cropped to the OAuth Flows section; Select Profiles is unchanged from the previous step.)"><figcaption><p><em>Figure 56. External Client App saved with Permitted Users and flow settings in place. (Cropped to the OAuth Flows section; Select Profiles is unchanged from the previous step.)</em></p></figcaption></figure>

#### 9. Select the flow in System Connections

Return to the AutoRABIT Connector app and open Configuration → System Connections. Toggle “JWT Bearer Flow” on. The Inbound Connection section asks for a Salesforce username instead of showing a consent screen.

#### 10. Choose the Salesforce user

In the Username field, search for and select the SAME Salesforce user whose Profile you added to Selected Profiles in step 6.

<figure><img src="../../../.gitbook/assets/autorabit-connector-searching-selecting-integration-user-under-jwt-d75e36.jpg" alt="Searching for and selecting the integration user under JWT Bearer Flow — the same user (“TEST Team”) whose profile was added to Selected Profiles."><figcaption><p><em>Figure 57. Searching for and selecting the integration user under JWT Bearer Flow — the same user (“TEST Team”) whose profile was added to Selected Profiles.</em></p></figcaption></figure>

{% hint style="info" %}
**About this flow:** JWT Bearer Flow lets AutoRABIT authenticate as the selected Salesforce user without an interactive login, using a signed token in place of a username/password prompt or an OAuth consent screen. AutoRABIT Connector manages the certificate and key pair used to sign these tokens, so no separate certificate upload is required on this screen.
{% endhint %}

{% hint style="info" %}
**Note:** JWT Bearer Flow authentication through AuthHub uses the AutoRABIT-managed certificate. Customers who require authentication using their own certificate should configure and use a local External Client App (ECA) instead of AuthHub.
{% endhint %}

#### 11. Authorize

Click “Authorize”. The connection is established immediately, using the selected user's permissions.

<figure><img src="../../../.gitbook/assets/autorabit-connector-inbound-connection-authorized-under-jwt-bearer-ebf2e4.jpg" alt="Inbound connection authorized under JWT Bearer Flow."><figcaption><p><em>Figure 58. Inbound connection authorized under JWT Bearer Flow.</em></p></figcaption></figure>

{% hint style="warning" %}
**Non-administrator profile requirement:** If the Salesforce user connecting the org to the AutoRABIT product is not a System Administrator, their profile must also include the following permissions: API Enabled, Modify Metadata Through Metadata API Functions, Manage Profiles and Permission Sets, View Setup and Configuration, and Customize Application. This applies regardless of which authentication flow above you used.
{% endhint %}

## 8. Enable Products and Assign Permissions

#### 1. Open Products

After system connection registration is complete, close Configuration and open the “Products” card in AutoRABIT Connector.

<figure><img src="../../../.gitbook/assets/autorabit-connector-products-card-autorabit-connector-8bba37.jpg" alt="Products card in AutoRABIT Connector."><figcaption><p><em>Figure 59. Products card in AutoRABIT Connector.</em></p></figcaption></figure>

#### 2. Review product availability and toggles

For products with valid licenses, the connector displays an enable/disable toggle. Enabled products can see the registered Salesforce org in the related AutoRABIT application. If the toggle is off, that product cannot use the org in its configuration.

<figure><img src="../../../.gitbook/assets/autorabit-connector-example-licensed-product-enabled-its-toggle-9abd12.jpg" alt="Example of a licensed product enabled with its toggle."><figcaption><p><em>Figure 60. Example of a licensed product enabled with its toggle.</em></p></figcaption></figure>

{% hint style="info" %}
**Default behavior:** After the org is registered, available licensed products are enabled by default in the flow shown. Turn off a product only when the org should not be exposed to that application.
{% endhint %}

#### 3. Recognize products without a license

If there is no valid license for a product, the product page displays that no valid licenses are available instead of an active enablement toggle.

<figure><img src="../../../.gitbook/assets/autorabit-connector-example-product-no-valid-licenses-available-bed63c.jpg" alt="Example of a product with no valid licenses available."><figcaption><p><em>Figure 61. Example of a product with no valid licenses available.</em></p></figcaption></figure>

#### 4. Open Licensing & Permissions

Return to the AutoRABIT Connector home page and click “Licensing & Permissions”.

<figure><img src="../../../.gitbook/assets/autorabit-connector-licensing-permissions-card-d61605.jpg" alt="Licensing & Permissions card."><figcaption><p><em>Figure 62. Licensing & Permissions card.</em></p></figcaption></figure>

#### 5. Deploy the product permission sets

Click “Permission Sets” under Licensing & Permissions. Only the base permission sets may be listed at first — if the permission set for your product isn’t shown yet, click “Deploy Permission Sets” in the top right.

<figure><img src="../../../.gitbook/assets/autorabit-connector-permission-sets-tab-under-licensing-permissions-b448ed.jpg" alt="Permission Sets tab under Licensing & Permissions, with “Deploy Permission Sets” highlighted. Only the base permission sets are listed before deployment."><figcaption><p><em>Figure 63. Permission Sets tab under Licensing & Permissions, with “Deploy Permission Sets” highlighted. Only the base permission sets are listed before deployment.</em></p></figcaption></figure>

Salesforce confirms that the deployment has started. This deploys the permission sets for every licensed AutoRABIT product (ARM, CodeScan, Guard, and Vault) to this org — it can take a few minutes to complete.

<figure><img src="../../../.gitbook/assets/autorabit-connector-confirmation-that-permission-set-deployment-has-c1abd8.jpg" alt="Confirmation that permission set deployment has started, after clicking “Deploy Permission Sets”."><figcaption><p><em>Figure 64. Confirmation that permission set deployment has started, after clicking “Deploy Permission Sets”.</em></p></figcaption></figure>

{% hint style="warning" %}
**Wait for deployment to finish:** Give the deployment a few minutes, then refresh the Permission Sets page before continuing. The permission set for your product isn’t available to assign until the deployment completes.
{% endhint %}

#### 6. Assign the required permission sets

Review the listed AutoRABIT permission sets and assign the AutoRABIT CodeScan permission set to the authorized/integration user. The detailed steps for configuring this permission set are in section 8.1 below.

<figure><img src="../../../.gitbook/assets/autorabit-connector-autorabit-permission-sets-available-from-licensing-abe0ce.jpg" alt="AutoRABIT permission sets available from Licensing & Permissions."><figcaption><p><em>Figure 65. AutoRABIT permission sets available from Licensing & Permissions.</em></p></figcaption></figure>

#### 7. Assign the AutoRABIT Setup User permission set

{% hint style="warning" %}
**Non-system-administrator requirement:** This step is required for Client Credentials Flow and Authorization Code and Credentials Flow, whenever the integration user’s profile is not already System Administrator. JWT Bearer Flow uses a different mechanism — see the Profile and Selected Profiles steps in Section 7.3 instead; it does not need this permission set. A System Administrator profile already includes full Setup and Package Logs access — everything the AutoRABIT Setup User permission set grants — so if the integration user is already a System Administrator, this step has no additional effect and can be skipped.
{% endhint %}

The integration user also needs the AutoRABIT Setup User permission set — this is separate from the product-specific permission set assigned in step 6 above. From the Permission Sets list, click “AutoRABIT Setup User.”

<figure><img src="../../../.gitbook/assets/autorabit-connector-autorabit-setup-user-permission-set-permission-ec5c07.jpg" alt="AutoRABIT Setup User permission set in the Permission Sets list."><figcaption><p><em>Figure 66. AutoRABIT Setup User permission set in the Permission Sets list.</em></p></figcaption></figure>

Click “Manage Assignments.”

<figure><img src="../../../.gitbook/assets/autorabit-connector-autorabit-setup-user-permission-set-detail-7f8792.jpg" alt="AutoRABIT Setup User permission set detail page, with Manage Assignments highlighted."><figcaption><p><em>Figure 67. AutoRABIT Setup User permission set detail page, with Manage Assignments highlighted.</em></p></figcaption></figure>

On the Current Assignments page, click “Add Assignment.”

<figure><img src="../../../.gitbook/assets/autorabit-connector-current-assignments-autorabit-setup-user-before-bdc5a2.jpg" alt="Current Assignments for AutoRABIT Setup User, before any user has been assigned."><figcaption><p><em>Figure 68. Current Assignments for AutoRABIT Setup User, before any user has been assigned.</em></p></figcaption></figure>

Select the integration user — the same user set as the Run As user for Client Credentials Flow, or the user who completes authorization for Authorization Code and Credentials Flow — then click Next.

<figure><img src="../../../.gitbook/assets/autorabit-connector-select-users-assign-filtered-admin-users-e0526c.jpg" alt="Select Users to Assign, filtered to Admin Users, with the integration user selected."><figcaption><p><em>Figure 69. Select Users to Assign, filtered to Admin Users, with the integration user selected.</em></p></figcaption></figure>

Leave “No expiration date” selected (or choose an expiration per your org’s policy), then click “Assign.”

<figure><img src="../../../.gitbook/assets/autorabit-connector-expiration-option-assignment-no-expiration-date-daeaea.jpg" alt="Expiration option for the assignment, with “No expiration date” selected."><figcaption><p><em>Figure 70. Expiration option for the assignment, with “No expiration date” selected.</em></p></figcaption></figure>

Confirm the assignment succeeded, then click “Done.”

<figure><img src="../../../.gitbook/assets/autorabit-connector-assignment-summary-confirming-autorabit-setup-user-eb343e.jpg" alt="Assignment Summary confirming the AutoRABIT Setup User permission set was assigned successfully."><figcaption><p><em>Figure 71. Assignment Summary confirming the AutoRABIT Setup User permission set was assigned successfully.</em></p></figcaption></figure>

### 8.1 AutoRABIT CodeScan Permission Set

This section walks through configuring the AutoRABIT CodeScan permission set in Salesforce. Follow each step in order to grant the AutoRABIT CodeScan integration user the access it needs.

#### 1. Open Licensing & Permissions

In Salesforce, open the AutoRABIT Connector app and click Licensing & Permissions.

<figure><img src="../../../.gitbook/assets/autorabit-connector-autorabit-connector-home-page-licensing-permissions-b21468.jpg" alt="AutoRABIT Connector home page, with Licensing & Permissions highlighted."><figcaption><p><em>Figure 72. AutoRABIT Connector home page, with Licensing & Permissions highlighted.</em></p></figcaption></figure>

#### 2. Open Permission Sets

Click Permission Sets.

<figure><img src="../../../.gitbook/assets/autorabit-connector-permission-sets-option-under-licensing-permissions-c1b642.jpg" alt="Permission Sets option under Licensing & Permissions."><figcaption><p><em>Figure 73. Permission Sets option under Licensing & Permissions.</em></p></figcaption></figure>

#### 3. Select the AutoRABIT CodeScan Permission Set

Click AutoRABIT CodeScan to open the permission set.

<figure><img src="../../../.gitbook/assets/autorabit-connector-autorabit-codescan-permission-set-permission-sets-d54f13.jpg" alt="AutoRABIT CodeScan permission set in the Permission Sets list."><figcaption><p><em>Figure 74. AutoRABIT CodeScan permission set in the Permission Sets list.</em></p></figcaption></figure>

#### 4. Open System Permissions

Click System Permissions. This section controls permissions to perform actions that apply across apps, such as “Modify All Data.”

<figure><img src="../../../.gitbook/assets/autorabit-connector-system-permissions-option-autorabit-codescan-permission-bb2bba.jpg" alt="System Permissions option on the AutoRABIT CodeScan permission set."><figcaption><p><em>Figure 75. System Permissions option on the AutoRABIT CodeScan permission set.</em></p></figcaption></figure>

#### 5. Enable editing

Click Edit to make the permission list editable.

<figure><img src="../../../.gitbook/assets/autorabit-connector-edit-action-autorabit-codescan-permission-set-2fe1de.jpg" alt="Edit action on the AutoRABIT CodeScan permission set."><figcaption><p><em>Figure 76. Edit action on the AutoRABIT CodeScan permission set.</em></p></figcaption></figure>

#### 6. Enable Customize Application

Search for Customize Application and select its checkbox if it is not already selected.

<figure><img src="../../../.gitbook/assets/autorabit-connector-searching-enabling-customize-application-33305e.jpg" alt="Searching for and enabling Customize Application."><figcaption><p><em>Figure 77. Searching for and enabling Customize Application.</em></p></figcaption></figure>

#### 7. Enable View All Data

Search for View All Data and select its checkbox if it is not already selected.

<figure><img src="../../../.gitbook/assets/autorabit-connector-searching-enabling-view-all-data-d40f62.jpg" alt="Searching for and enabling View All Data."><figcaption><p><em>Figure 78. Searching for and enabling View All Data.</em></p></figcaption></figure>

#### 8. Enable Modify All Data

Search for Modify All Data and select its checkbox if it is not already selected.

<figure><img src="../../../.gitbook/assets/autorabit-connector-searching-enabling-modify-all-data-552be4.jpg" alt="Searching for and enabling Modify All Data."><figcaption><p><em>Figure 79. Searching for and enabling Modify All Data.</em></p></figcaption></figure>

#### 9. Save the permission set

After selecting all the required checkboxes, click Save at the top of the page.

<figure><img src="../../../.gitbook/assets/autorabit-connector-autorabit-codescan-permission-set-save-highlighted-b1cfc2.jpg" alt="AutoRABIT CodeScan permission set with Save highlighted."><figcaption><p><em>Figure 80. AutoRABIT CodeScan permission set with Save highlighted.</em></p></figcaption></figure>

#### 10. Confirm the save

In the Save Changes confirmation dialog box, click Save again to apply the changes.

<figure><img src="../../../.gitbook/assets/autorabit-connector-save-changes-confirmation-dialog-listing-permission-86f0f5.jpg" alt="Save Changes confirmation dialog listing the permission dependencies."><figcaption><p><em>Figure 81. Save Changes confirmation dialog listing the permission dependencies.</em></p></figcaption></figure>

{% hint style="info" %}
**Alternative — object-by-object permissions:** If you do not want to grant all View All Data and Modify All Data permissions at once, you can go back to step 4 and, instead of System Permissions, open Object Settings. From there, grant the required permissions object by object, based on your specific needs.
{% endhint %}

{% hint style="info" %}
**Note:** Unlike ARM and Guard, the AutoRABIT CodeScan permission set does not require the Manage Users permission. CodeScan's integration user only needs View All Data, Modify All Data, and Customize Application.
{% endhint %}

## 9. Complete Salesforce Org Registration in CodeScan

After the Salesforce-side registration and permissions are complete, return to CodeScan to finish linking the org.

#### 1. Refresh the product-side org list

In CodeScan, click “Refresh” in the Add New Org dialog so the newly authorized org becomes selectable.

<figure><img src="../../../.gitbook/assets/autorabit-connector-refreshing-authorized-salesforce-org-list-codescan-4f772a.jpg" alt="Refreshing the authorized Salesforce org list in the CodeScan Add New Org dialog."><figcaption><p><em>Figure 82. Refreshing the authorized Salesforce org list in the CodeScan Add New Org dialog.</em></p></figcaption></figure>

#### 2. Select the newly authorized Salesforce org

The newly authorized Salesforce org should now appear in the “Select Salesforce Org” list. Choose it to create the product configuration.

<figure><img src="../../../.gitbook/assets/autorabit-connector-selecting-newly-authorized-salesforce-org-codescan-6393f3.jpg" alt="Selecting the newly authorized Salesforce org in CodeScan."><figcaption><p><em>Figure 83. Selecting the newly authorized Salesforce org in CodeScan.</em></p></figcaption></figure>

#### 3. Add the org

With the correct org selected, complete the project configuration and click “Add and Run Now” (or “Add Org”) to finish adding the org.

<figure><img src="../../../.gitbook/assets/autorabit-connector-completing-new-project-configuration-add-org-cd8023.jpg" alt="Completing the new project configuration to add the org in CodeScan."><figcaption><p><em>Figure 84. Completing the new project configuration to add the org in CodeScan.</em></p></figcaption></figure>

{% hint style="info" %}
**Cross-product behavior:** Once the Salesforce org has been configured for one AutoRABIT product, any other AutoRABIT application that has a valid license and is enabled for the org should display that org without repeating the connector configuration steps.
{% endhint %}

## 10. Completion Checklist

Before handing the configuration over for use, verify each item below.

- [ ] AutoRABIT package installation completed successfully in the intended Salesforce org.
- [ ] Required OAuth settings are enabled in Salesforce Setup.
- [ ] “Lock sessions to the IP address from which they originated” and “Lock sessions to the domain in which they were first used” are both disabled in Session Settings.
- [ ] The “AutoRABIT” External Client App (ECA) is selected for configuration.
- [ ] An inbound connection flow has been chosen (Client Credentials, Authorization Code and Credentials, or JWT Bearer) and shows as authorized in System Connections.
- [ ] For Client Credentials or Authorization Code and Credentials Flow: the integration user has the AutoRABIT Setup User permission set. For JWT Bearer Flow: the integration user's Profile has been added to the External Client App's Selected Profiles.
- [ ] Outbound Connection contains the correct Subdomain, Client ID, and Client Secret and shows as authorized.
- [ ] CodeScan is enabled in the Products area.
- [ ] The AutoRABIT CodeScan permission set is configured and assigned to the authorized user.
- [ ] The Salesforce org appears in CodeScan after Refresh.
- [ ] The org was successfully added to the CodeScan product configuration.

{% hint style="info" %}
**If something does not appear:** Recheck the package installation status, OAuth settings, connector authorization state, product license availability, the product enablement toggle, and the permission sets assigned to the integration user. The product-side org list may also need to be refreshed after Salesforce-side changes.
{% endhint %}
