# Connections

Connections are how Change Assurance learns about change. Each connection reads one source system (a source-control workspace, a cloud account, an integration platform, a ticket tracker) on a schedule and records its assets and events.

Open it from **Workspaces** → **Change Assurance** → **Connections** in the sidebar, or with **Connections** at the top right of the Change Assurance stages. **Back to Overview** returns to the Change Assurance overview; the switcher next to it opens **Connections** and **Collection coverage**.

{% hint style="info" %}
Requires the **Change Assurance** licence. **Connections** needs a role that can view connections; **Collection coverage** needs a role that can view the Change Assurance dashboard.
{% endhint %}

## Connections

<figure><img src="../../../../../.gitbook/assets/v2-ca-connections-list (1).png" alt="Connections list with health tiles"><figcaption></figcaption></figure>

Filters: **CONNECTOR** and **STATUS**. **Save filters** keeps the current filters under a name; **Saved filters** brings them back.

| Tile                                  | Description                                                                           |
| ------------------------------------- | ------------------------------------------------------------------------------------- |
| **Connections**                       | Connections configured in this organization.                                          |
| **Reported connected**                | Connections whose last reported status is connected, and the oldest good sync.        |
| **In error**                          | Connections reporting an error.                                                       |
| **Connected but no sync in 24 hours** | Connections not in error or paused whose last success is over 24 hours ago, or never. |
| **Organization assets**               | Assets from all sources in this organization.                                         |
| **Events, last 7 days**               | Events recorded by all connections.                                                   |

Columns: **Connection** (name, connector and address), **Status**, **Schedule**, **Last success**, **Assets**, **Events (7d)** and **Sync**. The **Sync** column pauses or resumes a connection's sync.

**Import** loads connection configurations from a JSON file; credentials are not imported, so edit each imported connection to enter them before it syncs. **Export** above the table downloads the list.

{% hint style="info" %}
A reported status is not proof of complete or continuous collection. Check **Collection Coverage** below for what each connection substantiates.
{% endhint %}

### Connection Details

Select a connection to open its details.

<figure><img src="../../../../../.gitbook/assets/v2-ca-connections-detail.png" alt="Connection details drawer"><figcaption></figcaption></figure>

The details show **Connector**, **Points at**, **Schedule**, **Last successful sync**, **Last attempt**, **Assets contributed**, **Events, last 7 days** and **Sync job**.

| Button             | Description                                                  |
| ------------------ | ------------------------------------------------------------ |
| **Open dashboard** | Opens the connection's dashboard.                            |
| **Sync history**   | Lists past sync runs.                                        |
| **Edit**           | Changes the connection's settings.                           |
| **Sync now**       | Starts a sync.                                               |
| **Reconnect**      | Signs in to the source system again.                         |
| **Full refresh**   | Forces a full re-sync of everything the connection collects. |
| **Delete**         | Removes the connection.                                      |

**Evidence from this connection** links to **Assets it contributed** and **Events it reported**.

{% hint style="danger" %}
Deleting a connection cannot be undone.
{% endhint %}

### Add a Connection

{% hint style="warning" %}
You need a role that can manage connections.
{% endhint %}

1. Click **Add connection**. The steps open on their own page; **Cancel** leaves without creating anything.
2. **Choose connector**: select the system to bring into assurance and click **Continue**.
3. **Connection details**: enter the address and credentials, or sign in for connectors that use OAuth.
4. **Collection settings**: choose what to collect and how often.
5. **Review & create**: check the settings and create the connection.

| Connector                      | Collects                                                                                                                                                                                                                     |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Amazon Web Services**        | AWS resources across selected regions, and CloudTrail write activity as attributable change evidence.                                                                                                                        |
| **Azure DevOps**               | Repository commits, completed pull requests and completed pipeline runs.                                                                                                                                                     |
| **Azure Integration Services** | API Management services and APIs, Logic Apps and Function Apps.                                                                                                                                                              |
| **BitBucket**                  | Commits and merged pull requests across a workspace's repositories. Uses OAuth.                                                                                                                                              |
| **CodeScan**                   | Static-analysis projects with their quality-gate verdict and issue counts.                                                                                                                                                   |
| **Confluence**                 | Document-control evidence: each page's owner, approval and review evidence, version history, restrictions and attachment metadata, for the spaces you list. Page bodies are never stored.                                    |
| **Elastic**                    | Elasticsearch and Kibana security configuration (detection and alerting rules, lifecycle and snapshot policies, templates, pipelines, roles and API key metadata) with who changed it, plus log sources and security alerts. |
| **GitHub**                     | Commits and merged pull requests across an organization's repositories. Uses OAuth.                                                                                                                                          |
| **Jira**                       | Projects and issues, with each issue's key and title.                                                                                                                                                                        |
| **Microsoft Sentinel**         | Analytics and automation rules, playbooks, watchlists, data connectors and workbooks, with who changed them, plus incidents and open incidents by severity.                                                                  |
| **MuleSoft Anypoint Platform** | API management, specs and contracts, runtime deployments and access management.                                                                                                                                              |
| **Salesforce**                 | Change, security configuration, integration surface and Agentforce metadata activity.                                                                                                                                        |

### Jira Release Timing

A Jira connection can record when versions are released. Its settings include **Capture issue release membership history** and **Receive signed Jira release actions**.

To receive release actions:

1. Edit the Jira connection, turn on **Capture issue release membership history** and **Receive signed Jira release actions**, and save it.
2. Sync the selected projects.
3. Copy the **Jira webhook URL** shown on the connection, and generate the **Webhook signing secret**.
4. In Jira, a Jira administrator opens **Jira administration** → **System** → **Webhooks** and adds an enabled webhook with that URL. Paste the signing secret into the webhook's **Secret** field and keep the request body included.
5. Select only the events `jira:version_released` and `jira:version_unreleased`.

{% hint style="danger" %}
Never put the signing secret in the URL. Rotating the secret stops the existing Jira webhook from authenticating until you update its **Secret** field.
{% endhint %}

Only deliveries received after setup are recorded; missed or earlier release actions stay unknown.

### Confluence

Use a read-only Atlassian API token for an account that can view the spaces to cover.

| Field                                             | Description                                                                                      |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| **Confluence site URL**                           | Your Confluence Cloud site, for example `https://example.atlassian.net`.                         |
| **Login email**                                   | The Atlassian account email that owns the API token.                                             |
| **API token**                                     | The Atlassian API token. Stored encrypted and never shown again.                                 |
| **Token type**                                    | `classic` for a standard API token, or `scoped` for a token created with scopes.                 |
| **Spaces**                                        | Space keys to collect. Nothing is collected until you list at least one space.                   |
| **Page tree root (page id)** / **Include labels** | Optional: collect only one page tree, or only pages with these labels.                           |
| **Approval evidence sources**                     | Where approval is read from: page properties, labels, comments or status.                        |
| **Documents from**                                | What is judged as a document: pages, attachments or both. Attachments are read as metadata only. |

Approval, owner and review dates are read from page properties such as **Approved by**, **Approval date**, **Next review** and **Owner**; the property names are configurable.

### Microsoft Sentinel

Use a Microsoft Entra app registration with the read-only roles **Microsoft Sentinel Reader** and **Log Analytics Reader** on the workspace's resource group (and **Reader** on the playbooks' resource group to read playbooks).

| Field                                                         | Description                                                |
| ------------------------------------------------------------- | ---------------------------------------------------------- |
| **Directory (tenant) id**                                     | The Entra tenant of the app registration.                  |
| **Application (client) id**                                   | The app registration.                                      |
| **Client secret**                                             | A client secret of the app registration. Stored encrypted. |
| **Subscription id** / **Resource group** / **Workspace name** | The Log Analytics workspace Microsoft Sentinel runs on.    |

Each item it collects has its own switch, all on by default: **Collect analytics rules**, **Collect automation rules**, **Collect playbooks**, **Collect watchlists**, **Collect data connectors**, **Collect workbooks**, **Collect incidents**, **Collect open incidents by severity**, **Collect configuration changes** and **Name the actor from the Activity Log**. Anything the app cannot read is reported as unavailable; the rest is still collected.

### Elastic

Use a dedicated read-only API key, or a read-only user.

| Field                      | Description                                                                      |
| -------------------------- | -------------------------------------------------------------------------------- |
| **Elasticsearch endpoint** | For example `https://host:9200`, or the endpoint of an Elastic Cloud deployment. |
| **Kibana URL**             | Needed for detection and alerting rules. Leave it blank to skip them.            |
| **Kibana space**           | The space the rules are read from.                                               |
| **CA certificate (PEM)**   | Only for a cluster whose certificate is signed by your own CA.                   |
| **API key (encoded)**      | The encoded API key. Or use **Username** and **Password** instead.               |

Each item it collects has its own switch, all on by default, from **Collect log sources** to **Collect open alerts by severity** and **Name the actor from the audit log**.

### Amazon Web Services Options

An Amazon Web Services connection also has these switches, on by default:

| Option                                                   | Description                                                                                                                                   |
| -------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **Governance: Inspector vulnerability findings**         | Per region: Inspector scan status for EC2, ECR and Lambda, open findings by severity and the most severe open findings.                       |
| **Governance: Macie sensitive-data discovery status**    | Per region: Macie and automated discovery status, classification jobs and sensitive-data findings by severity.                                |
| **Governance: Organizations SCPs and account inventory** | Organization membership and SCP enablement; the account inventory and SCP list only from the management account or a delegated administrator. |

Each needs its read permission on the connector identity; without it, that item is reported as unavailable.

### Salesforce Sign-In

A Salesforce connection signs in with the **Authentication type** you choose: `client_credentials` (**Consumer key** and **Consumer Secret (Connected App)**) or `jwt`, the JWT bearer flow Platform Analysis uses:

| Field                       | Description                                                                    |
| --------------------------- | ------------------------------------------------------------------------------ |
| **Instance URL**            | The My Domain URL of the org, for example `https://example.my.salesforce.com`. |
| **Consumer key**            | The consumer key of the connected app or external client app.                  |
| **Sign-in user (JWT only)** | The read-only integration user the connector signs in as.                      |
| **Private key (JWT only)**  | The private key whose certificate is uploaded to the app. Stored encrypted.    |

When Platform Analysis already signs in to the org, connect it from **Administration** → **Setup** → **Connect change sources to Change Assurance**: under **Already set up in Platform Analysis?**, tick **Use the Salesforce details from Platform Analysis** (choose **Which one** when there are several). A later change in Platform Analysis is not copied again by itself. The same option is offered for Amazon Web Services, MuleSoft Anypoint Platform, Azure Integration Services and GitHub when Platform Analysis holds their details.

## Collection Coverage

Which connection substantiates which assets. The page reads stored data live; that does not mean the source systems are streaming. It uses the selected organization, not the platform or activity-window filters.

**Collection status** lists **Connection**, **Organization**, **Reported status**, **Last successful collection**, **Assets substantiated**, **Sole source for** and **Relationships**. The **This IZ Suite** row is built in: it reads the applications IZ Suite already holds, in every organization. Connection timestamps are watermarks, not a completeness guarantee. **Manage connections** opens the **Connections** tab. **Refresh evidence** reloads the view and **Export this view** downloads it.

## Next Steps

* [Detect](detect.md): the changes your connections recorded.
* [Policy](policy.md): set each connection's lifecycle role.
* [Change Assurance](./): how the stages fit together.
