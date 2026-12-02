---
description: >-
  Stream sign-in, administration, Change Assurance, findings and compliance
  events to your SIEM.
---

# SIEM Export

**SIEM export** sends security events from your workspace to your own SIEM: sign-ins, administration changes, Change Assurance decisions, findings, compliance state changes, and new and fixed scan findings. Events are sent every minute to Splunk, Microsoft Sentinel, Elastic, Datadog, a signed webhook or a syslog server.

Open it from **Global Settings** → **SIEM export** in the sidebar.

{% hint style="warning" %}
You need a role that can edit global settings. A role that can manage Change Assurance SIEM egress can manage destinations for one organization from **Change Assurance** → **SIEM egress**; those destinations send Change Assurance, findings and compliance events only.
{% endhint %}

<figure><img src="../../../../../.gitbook/assets/.gitbookassetssiem-list.png" alt="SIEM export tab with the Add destination button and the Destinations, Failing, Events delivered and Events failed tiles"><figcaption><p>SIEM export</p></figcaption></figure>

## Destinations

The tiles show the number of **Destinations** and how many are enabled, how many are **Failing**, and the **Events delivered** and **Events failed**. Failed events are kept and retried until the destination accepts them; nothing is skipped. Filter the **SIEM destinations** table by status (**All**, **Enabled**, **Failing**, **Disabled**) and by type.

Each destination receives every event once, in order, about two minutes after it happens. **Change Assurance** → **SIEM egress** shows the same destinations for one organization.

## Add a Destination

1. Click **Add destination**.
2. Enter a **Name** and choose the **Destination type**. The type cannot be changed later.
3. Fill in the connection fields for the type (see below).
4. Choose the **Format**, the **Lowest severity sent** (**Info**, **Low**, **Medium**, **High** or **Critical**) and the **Events** to send.
5. Optionally set **Events per request** (1 to 1000). Leave it blank to use the default.
6. Turn on **Enabled** and click **Add destination**.

<figure><img src="../../../../../.gitbook/assets/.gitbookassetssiem-add.png" alt="Add a SIEM destination drawer for a Splunk HTTP Event Collector destination"><figcaption><p>Add a SIEM destination</p></figcaption></figure>

| Destination type                | Fields                                                                                                                                         | Formats                      |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------- |
| **Splunk HTTP Event Collector** | **HEC URL**, **Index**, **Source type**, **HEC token**                                                                                         | JSON, CEF, OCSF, CloudEvents |
| **Microsoft Sentinel**          | **Data collection endpoint**, **DCR immutable id**, **Stream name**, **Entra tenant id**, **Application (client) id**, **Entra client secret** | JSON, OCSF                   |
| **Elastic**                     | **Elasticsearch URL**, **Index or data stream**, **CA certificate (PEM)** (only for a private or self-signed CA), **API key**                  | JSON, OCSF                   |
| **Datadog Logs**                | **Site**, **Service**, **Tags**, **API key**                                                                                                   | JSON, OCSF, CloudEvents      |
| **Webhook (signed)**            | **Webhook URL**, **Token header**, **HMAC secret**                                                                                             | JSON, OCSF, CloudEvents      |
| **Syslog over TLS**             | **Host**, **Port**, **App name**, **CA certificate (PEM)** (only when the server certificate is not from a public CA)                          | JSON, CEF, OCSF, CloudEvents |

| Event                                           | What is sent                                                     |
| ----------------------------------------------- | ---------------------------------------------------------------- |
| **Sign-ins**                                    | Sign-in events.                                                  |
| **Administration**                              | Administration changes.                                          |
| **Change Assurance**                            | Change Assurance decisions.                                      |
| **Findings**                                    | Findings raised in the workspace.                                |
| **Compliance** and **Compliance state changes** | Compliance events and changes in compliance state.               |
| **Scan findings (new and fixed)**               | Scan findings when they are first found and when they are fixed. |

{% hint style="info" %}
Secrets are encrypted and never shown again; leave a secret blank when editing to keep it. A webhook secret is optional: with it, each request carries `X-IZSuite-Signature: sha256=<HMAC>`, the HMAC-SHA256 of `<timestamp>.<body>`; every request carries `X-IZSuite-Timestamp`. Use a host name, not an IP address, for URLs and hosts: firewalls in front of IZ Suite can block addresses typed as an IP.
{% endhint %}

{% hint style="warning" %}
Turning a destination on starts it from now; earlier events are not replayed.
{% endhint %}

{% hint style="info" %}
A destination added from **Change Assurance** → **SIEM egress** also has **Organisations**: **All organisations** or **This organisation only**. With **This organisation only**, only that organization's Change Assurance events are sent; sign-ins and administration events have no organization and are not sent.
{% endhint %}

## SIEM Content

For Elastic, Microsoft Sentinel and Splunk, the destination drawer offers ready-made **SIEM content** to install in your SIEM before the first event arrives:

| SIEM                   | Content                                                                                                   |
| ---------------------- | --------------------------------------------------------------------------------------------------------- |
| **Elastic**            | **Install guide**, **Field mappings**, **Index template**, **Data stream template**, **Kibana dashboard** |
| **Microsoft Sentinel** | **Install guide**, **Tables and DCR**, **Analytics rules**, **Workbook**                                  |
| **Splunk**             | **Install guide (app files)**                                                                             |

## Test and Follow Delivery

Open a saved destination. **Health** shows its **Status** (**Delivering**, **Waiting for events**, **Failing** or **Disabled**), **Last delivered**, **Last attempt**, **Delivered / failed**, **Failures in a row**, **Next retry** and **Last error**. **Send test event** sends one test event with the saved settings and shows whether it was delivered. Save your changes first.

## Next Steps

* [Settings](settings.md): review the other workspace settings.
* [Export and Import](export-import.md): move configuration to another IZ Suite instance.
* [Change Assurance](../../workspaces/change-assurance/): manage destinations for one organization.
