---
description: >-
  Connect your Salesforce orgs so IZ Suite can assess their Apex, configuration
  and metadata and monitor their health.
---

# Salesforce

IZ Suite signs in to each Salesforce org with a connected app that uses the OAuth 2.0 JWT bearer flow. Each Salesforce org is an environment of an organization with the source **Salesforce**. Assessment jobs on your agent read the org's Apex, integration configuration and metadata and check them against rules. IZ Suite only reads: it never changes anything in the org, and it never stores the values of secrets it finds.

{% hint style="info" %}
Requires the **Platform Analysis** licence. **Salesforce Apex**, **Salesforce Org Configuration** and **Salesforce Metadata** are licensed separately: each one's assessment type and applications appear only when it is on your licence.
{% endhint %}

## What IZ Suite Does with Salesforce

| Product               | What it does                                                                                                                                                                                                                                     |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Platform Analysis** | Reads each org's Apex classes and triggers, its integration configuration (connected apps, credentials, integration users, guest access, endpoints) and its Visualforce, Lightning, Flow and Agentforce metadata, and checks them against rules. |
| **Code Analysis**     | Scans Salesforce source in your repositories: Apex, Salesforce Metadata, and the JavaScript of Lightning web components and Aura components (see [Supported Languages](supported-languages.md)).                                                 |
| **Service Health**    | A **Salesforce org** monitor reports the org's daily API usage, its instance status and its platform event subscribers.                                                                                                                          |
| **Change Assurance**  | Can record Salesforce changes through its own Salesforce connection, which uses a different connected app (see [Change Assurance Connections](../workspaces/change-assurance/connections.md)).                                                   |

## Before You Start

* A Salesforce user that IZ Suite signs in as, with the API Enabled permission. Each assessment reads only what this user can see; for the org configuration analysis and the org monitor, give it the View Setup and Configuration permission.
* A certificate and its private key, to sign the JWT. You upload the certificate to Salesforce and paste the private key into IZ Suite.
* The org's My Domain URL, for example `https://yourcompany.my.salesforce.com`.
* An agent that can reach the org's My Domain URL (see How Assessments Run).

## Create the Connected App in Salesforce

Do this once per Salesforce org. **Administration** → **Setup** → **Connect Salesforce orgs** shows the same steps.

1. In Salesforce Setup, create a connected app with OAuth settings turned on.
2. Add the `api` OAuth scope.
3. Turn on Use digital signatures and upload your certificate.
4. Save the app. Copy its consumer key.
5. Open the app's policies and set Permitted Users to Admin approved users are pre-authorized.
6. Add the profile or permission set of the user IZ Suite signs in as.
7. Keep the consumer key, the user name and the certificate's private key in PKCS #8 form. A PKCS #8 key starts with `-----BEGIN PRIVATE KEY-----`.

{% hint style="danger" %}
The private key signs in to your org as that user. Keep it out of source control and share it only through IZ Suite, where it is stored encrypted and never shown again.
{% endhint %}

## Add the Salesforce Org to IZ Suite

### Onboard the Organization

1. Open **Administration** → **Organizations** and click **Onboard organization**.
2. Enter the **Organization name**, for example the business unit that owns the orgs.
3. Choose **Salesforce** as the **Source**.
4. Click **Save changes**.

One organization can hold several Salesforce orgs, for example production and its sandboxes: each org is an environment.

### Add an Environment for Each Salesforce Org

1. On the organization's row, click **Manage environments**.
2. Click **Create environment**.
3. Fill in the fields below.
4. Click **Save changes**.

| Field                      | Description                                                                                                                                                                                   |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Environment name**       | Required. For example `Production` or `UAT sandbox`.                                                                                                                                          |
| **Description**            | Optional.                                                                                                                                                                                     |
| **Production environment** | Switch on for a production org.                                                                                                                                                               |
| **Salesforce org ID**      | Optional. The 15- or 18-character org ID, starting with `00D`. Salesforce shows it under Company Information. Change Assurance uses it to recognize the same org. It cannot be changed later. |
| **Instance URL**           | Required. The org's My Domain URL, starting with `https://`.                                                                                                                                  |
| **Client ID**              | Required. The connected app's consumer key.                                                                                                                                                   |
| **User name**              | Required. The Salesforce user IZ Suite signs in as.                                                                                                                                           |
| **Private key**            | Required. The certificate's private key in PEM (PKCS #8) form.                                                                                                                                |

The fields from **Instance URL** down are under **Salesforce connection**. Saving does not test the connection: the agent signs in when the first assessment runs, and a failed sign-in shows in that run's log.

To change the key later, edit the environment and switch on **Replace private key**. Otherwise the saved key is kept and not displayed.

{% hint style="warning" %}
You need a role that can onboard organizations to onboard the organization and create or edit its environments.
{% endhint %}

<figure><img src="../../../../.gitbook/assets/.gitbookassetssf-env.png" alt="Create environment drawer with the Salesforce connection fields Instance URL, Client ID, User name and Private key"><figcaption><p>Salesforce connection of an environment</p></figcaption></figure>

## What Is Assessed

Salesforce has no separate inventory sync: each assessment reads the org when it runs.

| Assessment type                           | Reads from the org                                                                                                      | Rules |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----- |
| **Salesforce Apex Analysis**              | Apex classes and triggers.                                                                                              | 136   |
| **Salesforce Org Configuration Analysis** | The org's integration configuration, as one **Salesforce Org Configuration** application per environment.               | 54    |
| **Salesforce Metadata Analysis**          | Visualforce pages and components, Aura and Lightning web components, Flows, and Agentforce agents and prompt templates. | 41    |

The rule counts are the built-in rules. To see them, open **Operations** → **Quality Control** → **Quality rules** and filter by **Technology**.

### Org Configuration Rules

| Area                                        | Examples of what is checked                                                                                                                |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Connected apps and external client apps     | Self-authorization by any user, refresh tokens that never expire, relaxed IP restrictions, full access scope with refresh tokens.          |
| Remote sites and named credentials          | Callouts over plain HTTP, disabled protocol security, IP or wildcard hosts, one shared external identity for every callout.                |
| Integration users                           | Modify All Data, View All Data, Apex authoring, user or metadata management, passwords that never expire, no IP restriction, not API-only. |
| OAuth tokens                                | Tokens unused for 180 days or more, tokens held by inactive users.                                                                         |
| Guest users and sites                       | Guest access to Apex classes and Visualforce pages, guest create, edit or delete, guest API access.                                        |
| Sharing                                     | Public Read/Write internal defaults and public external defaults.                                                                          |
| Outbound messages and external data sources | Plain HTTP, sending the session ID, stored passwords, shared identities.                                                                   |
| Certificates                                | Expired or expiring within 30 days, keys shorter than 2048 bits, self-signed.                                                              |
| Secrets in configuration                    | Custom labels, custom settings and custom metadata that hold secret-shaped values. Only the shape is recorded, never the value.            |
| Scheduled and asynchronous Apex             | Jobs owned by inactive or all-data users, jobs in error or blocked, classes that fail repeatedly.                                          |
| Org security settings                       | Weak password policy, idle timeout above the baseline, session protection turned off, wide login IP ranges, CORS allowlist, dormant users. |

### Metadata Rules

| Area                              | Examples of what is checked                                                                                                                                                                   |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Visualforce                       | Unencoded merge fields in JavaScript, URLs, CSS or output; plain-HTTP resources; actions on page load; outdated API versions; hard-coded IDs and credentials.                                 |
| Flows                             | System context without sharing, record reads or writes in loops, unfiltered queries and updates, missing fault paths, missing entry conditions.                                               |
| Aura and Lightning web components | Raw HTML rendering, scripts from outside static resources, plain-HTTP resources, exposure to Experience Cloud sites, Aura below API 40.0.                                                     |
| Agentforce                        | Agent actions that change records without confirmation or run without sharing, logging of private conversations, topics without scope or instructions, prompt templates that merge free text. |

## Schedule the Assessments

To schedule all three assessment types for one organization:

1. Open **Administration** → **Organizations**.
2. On the Salesforce organization's row, click **Schedule platform scan**.
3. Choose the environments, the asset types and the timing, then save. See [All Schedules](../operations/schedules/all-schedules.md) for every field.

**Administration** → **Setup** → **Turn on Salesforce assessments** schedules **Salesforce Apex Analysis** only, once or on a recurring interval for each environment.

{% hint style="warning" %}
You need a role that can configure scheduled jobs to schedule assessments.
{% endhint %}

<figure><img src="../../../../.gitbook/assets/.gitbookassetssf-schedule.png" alt="Schedule a platform scan drawer with the Salesforce Apex, Salesforce Metadata and Salesforce Org Configuration asset types"><figcaption><p>Schedule a platform scan</p></figcaption></figure>

## Monitor the Org in Service Health

Once the org configuration analysis has run, the org can be monitored: click **Create monitor**, choose **Salesforce org**, and pick the org. A **Salesforce monitoring policy** collects every org monitor of an organization on a schedule. See [Monitors](../workspaces/service-health/monitors.md) and [Monitoring Coverage](../workspaces/service-health/monitoring-coverage.md).

## Where the Results Appear

| What                                                                      | Where                                                                 |
| ------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| Organizations and their Salesforce orgs                                   | Organizations                                                         |
| Assessed Apex, org configuration and metadata, quality gates and findings | Platform Analysis, with the **Platform** filter set to **Salesforce** |
| Org monitors                                                              | Service Health → Monitors                                             |
| Assessment runs and their logs                                            | Execution History                                                     |

## Next Steps

* [How Assessments Run](how-assessments-run.md): agents, job types and schedules.
* [All Schedules](../operations/schedules/all-schedules.md): review and change the Salesforce schedules.
* [Supported Languages](supported-languages.md): scan Salesforce source in your repositories.
* [Supported Platforms](./): back to the platform overview.
