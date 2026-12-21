# Slack Integration: User Guide

| Status                                                                                                                                                                                                                      | Who can use it                                                         | Time required    |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------- |
| <p><strong>Beta</strong></p><p>Available from 26.0.27 CodeScan release. </p><p></p><p>The Slack app is <strong>not yet listed on the Slack Marketplace</strong> and is installed <strong>locally</strong> during setup.</p> | Organization administrators (notifications) and individual users (MCP) | About 10 minutes |

CodeScan Slack Integration covers two parts, both using the same AutoRABIT Slack App:

| Feature           | Who sets it up                      | What it does                                                                  |
| ----------------- | ----------------------------------- | ----------------------------------------------------------------------------- |
| **Notifications** | An organization administrator, once | CodeScan posts quality gate results and analysis failures into Slack channels |
| **MCP**           | Each user, self-service             | Ask CodeScan questions from Slack in plain English                            |

A single organization setting governs both. You can run either, both, or neither.

{% hint style="info" %}
**Beta**

The AutoRABIT Slack App is not published on the Slack Marketplace yet. During Connect Slack, you can install and enable the app locally in your workspace.&#x20;

Marketplace listing will follow; the setup in CodeScan does not change.
{% endhint %}

### Part 1 — Setting up notifications in CodeScan UI

Notifications are configured once per organization. Developers do not see this page.

#### Step 1 — Open your organization

Sign in to CodeScan and open the organization you want to connect.

<figure><img src="../../../.gitbook/assets/Screenshot 2026-12-21 at 1.12.21 PM.png" alt=""><figcaption></figcaption></figure>

#### Step 2 — Administration → Slack Integration

Open the **Administration** menu and choose **Slack Integration**. This entry is visible only to organization administrators.

<figure><img src="../../../.gitbook/assets/Screenshot 2026-12-21 at 12.39.18 PM.png" alt=""><figcaption></figcaption></figure>

#### Step 3 — Connect the Slack workspace and enable the bot

The page opens on the **AutoRABIT Slack App** panel: a unified Slack app for CodeScan notifications and MCP.

<figure><img src="../../../.gitbook/assets/Screenshot 2026-12-21 at 12.39.32 PM.png" alt=""><figcaption></figcaption></figure>

1. Click **Connect Slack**.
2.  Slack opens its installation screen. Pick the workspace, review the permissions (posting messages, listing public channels and private channels the bot is already in, joining public channels), then click **Allow**.<br>

    <figure><img src="../../../.gitbook/assets/Screenshot 2026-12-21 at 12.54.30 PM.png" alt=""><figcaption></figcaption></figure>
3. This installs and enables the CodeScan bot in that workspace. You are returned to CodeScan.

The panel then shows the connected workspace with a **Connected** badge. Enabling the bot is a one-time step per workspace.

<figure><img src="../../../.gitbook/assets/Screenshot 2026-12-21 at 12.55.00 PM.png" alt=""><figcaption></figcaption></figure>

Other states:

* **Needs reconnecting** — the connection is no longer valid. Click **Connect** again.
* **Slack is not configured on this deployment** — Slack has not been enabled for this environment. This cannot be fixed from the UI.

#### Step 4 — Choose channels

**Configured channels** starts empty: _No channels receive notifications yet._

Click **Add a channel**, then:

1. Pick a Slack channel. The list shows public channels, plus private channels the bot has already been invited to. **Refresh** re-reads the list from Slack.
2. Choose **All Projects**, or select specific projects.
3. Tick **Quality gate**, **Analysis failure**, or both.
4. Click **Add channel**. You should see: _Channel added — CodeScan will post notifications there._

<figure><img src="../../../.gitbook/assets/Screenshot 2026-12-21 at 1.20.55 PM.png" alt=""><figcaption></figcaption></figure>

For a **public** channel, the bot joins by itself. For a **private** channel, invite the bot in Slack first — channels it cannot see are not offered.

#### Step 5 — Managing channels afterwards

<figure><img src="../../../.gitbook/assets/Screenshot 2026-12-21 at 1.00.17 PM.png" alt=""><figcaption></figcaption></figure>

The table lists **Channel**, **Projects**, **Notifications**, and **Actions**. You can:

* Edit a channel’s projects or notification types
* Remove a channel
* Disconnect the workspace entirely

A channel shown as **Disabled** includes the reason — usually it was archived or the bot was removed. Only that channel stops. Analysis and other channels are unaffected.

Each message names the project, the branch or pull request, the result, the time, and links back to CodeScan.

* A **quality gate** message reports Passed or Failed.
* An **analysis failure** message says the analysis failed and points at the logs. The raw failure output is **never** posted, because it can contain source code.

<figure><img src="../../../.gitbook/assets/Screenshot 2026-12-21 at 1.31.34 PM.png" alt=""><figcaption></figcaption></figure>

If a notification cannot be delivered, the analysis itself still succeeds.

### Part 2 — Using our MCP from Slack

This half is self-service. An administrator does not connect on anyone’s behalf.

1.  In Slack, open **Apps** in the sidebar and open the **CodeScan** app.<br>

    <figure><img src="../../../.gitbook/assets/Screenshot 2026-12-21 at 1.25.15 PM.png" alt=""><figcaption></figcaption></figure>
2.  Select the MCP connector for the CodeScan instance (codescan\_us, codescan\_eu, codescan\_aus) you have access to, then click **Connect to CodeScan**. CodeScan opens in the browser.<br>

    <figure><img src="../../../.gitbook/assets/Screenshot 2026-12-21 at 1.02.56 PM (1).png" alt=""><figcaption></figcaption></figure>
3. Sign in as normal, then review the consent screen. It names the CodeScan instance being connected.
4. Click **Allow**. You are returned to Slack, connected.
5. Enable the connector: in the Slack AI sidebar, open the apps list and switch on the CodeScan connector you just connected.

You can then ask questions in the Slack AI sidebar, for example:

* What projects do we have in this organization?
* What is the quality gate status for a given project? Show coverage, bugs and vulnerabilities.
* Show me the blocker issues in a project.
* Are there any security hotspots?
* Show me the open pull requests and their quality gate status.

Answers are limited to what that user can already see in CodeScan — connecting grants no extra access. Every available action is **read-only**: nothing can be created, changed, or deleted, and no source code is exposed.

<figure><img src="../../../.gitbook/assets/Screenshot 2026-12-21 at 1.34.09 PM.png" alt=""><figcaption></figcaption></figure>

To disconnect, use **Apps → CodeScan → Disconnect** in Slack. Access stops immediately.
