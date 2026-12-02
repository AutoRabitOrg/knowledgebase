---
description: >-
  Model a business process as stages, map each stage to the assets behind it,
  and monitor what puts the process at risk.
---

# Business Processes

**Business processes** shows which customer or business process a degraded service, failing check or vulnerable asset puts at risk. You model a process as stages, map each stage to the governed assets that implement it, and Change Assurance evaluates the process on a schedule and rolls service health, vulnerability and lifecycle matches, failing checks and expiring hand-off reviews up to the stage and the process.

Open it from **Workspaces** → **Change Assurance** → **Assure** in the sidebar, then choose the **Business processes** view.

{% hint style="info" %}
Requires the **Change Assurance** licence.
{% endhint %}

{% hint style="warning" %}
You need a role that can view assets to see business processes. Creating, editing, archiving or restoring a process, applying guidance and overlays, and recording evidence reviews need a role that can manage assets.
{% endhint %}

The page has two tabs: **Monitored processes** (the processes your organization owns) and **Process library** (packs, templates and guidance to start from).

<figure><img src="../../../../../../.gitbook/assets/.gitbookassetsca-bp-list.png" alt="Business processes with the Monitored processes tiles and table"><figcaption><p>Monitored processes</p></figcaption></figure>

## Monitored Processes

| Tile                            | Description                                                                      |
| ------------------------------- | -------------------------------------------------------------------------------- |
| **Active monitored processes**  | Active processes in the selected business scope. Select it to clear the filters. |
| **Service attention**           | Processes on this page with a service that needs attention.                      |
| **Processes with asset issues** | Processes on this page with mapped assets that have issues.                      |
| **Pending manual updates**      | Required hand-offs on this page waiting for a dated update.                      |
| **Monitoring coverage gaps**    | Processes on this page with required stages that have no current observation.    |

Select a tile to narrow the table to the current page. **Do these next** lists the processes that need attention (**Open process**) and monitoring follow-ups such as **Restore failed evaluations**, **Review overdue monitoring** and **Evaluate newly monitored processes** (**Review processes**). **Show all actions** lists every action.

Filters: the business scope and team filters, **State** (**Active processes** or **Archived processes**) and **Needs attention** (**All processes**, **Evaluation failed**, **Awaiting first evaluation**, **Monitoring overdue**).

| Column                    | Description                                                                      |
| ------------------------- | -------------------------------------------------------------------------------- |
| **Process**               | The process name. Select it to open the process.                                 |
| **Business scope / team** | How the process is classified.                                                   |
| **Owner**                 | The accountable owner.                                                           |
| **Technical health**      | **Observed operational**, **Needs attention**, **Unknown** or **Not read**.      |
| **Issues / pending**      | Assets with issues, manual updates pending and coverage gaps.                    |
| **Assets** / **Required** | Mapped assets, and how many of them are required.                                |
| **Releases**              | Linked releases.                                                                 |
| **Notifications**         | **Enabled** or **Muted**.                                                        |
| **Last evaluation**       | When the process was last evaluated; **Unavailable** when the evaluation failed. |
| **Actions**               | **Open process dossier** and **Open full page**.                                 |

{% hint style="info" %}
A stage with no mapped asset, or with no current observation, is shown as a coverage gap, never as healthy. Business completion rates and end-to-end durations are not measured: the page shows **Business outcome: not measured**.
{% endhint %}

## Start From the Process Library

**Process library** → **Process packs & templates** holds the starting points. **Manage providers** opens the provider library (the vendors, internal systems and teams you can choose for a stage).

| Tab                      | What it holds                                                                                                                  |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| **Process packs**        | Versioned process templates by industry, business area and process group. Choose a level in **Process hierarchy** on the left. |
| **Browse all**           | Every template and guidance item.                                                                                              |
| **Vendor guidance**      | Optional requirement prompts for a vendor's implementation, to add to a saved process.                                         |
| **Standards & practice** | Optional requirement prompts from standards and practice, to add to a saved process.                                           |
| **Governance overlays**  | Rule sets with framework mappings that you apply to the mapped assets of monitored processes.                                  |
| **Your templates**       | Process designs your organization offered as templates.                                                                        |

Columns: **Template**, **Kind**, **Business context**, **Version**, **Contents** (stages and requirements) and **Actions** (**Preview**, **Configure** _pack name_, or **Apply guidance** for guidance).

<figure><img src="../../../../../../.gitbook/assets/.gitbookassetsca-bp-library.png" alt="Process library with the process hierarchy and the process packs"><figcaption><p>Process library</p></figcaption></figure>

### Create a Process From a Pack

1. Open **Process library** → **Process packs** and choose an industry, business area and process group in **Process hierarchy**.
2. Click **Configure** on a pack (or **Preview** first). **Configure process pack** opens with the steps **Preview** → **Choose providers** → **Create draft** → **Map assets**.
3. Enter **Your process name**. The supplied template stays unchanged.
4. Select a step on the map to review its role. Under **Providers & teams**, choose the provider or hand-off team for each step and click **Use these choices**.
5. Review **Requirements** (the expected evidence for each step) and **Coverage & setup**.
6. Click **Create configured draft**. The draft opens in the process dossier.
7. Map each stage to its assets (see below) and click **Save process design**.

{% hint style="info" %}
A provider choice is a label: it does not connect a system, discover assets or verify controls. Live assurance comes from the assets you map.
{% endhint %}

### Start a Custom Process

When a business area has no supplied pack, the library says so and offers **Start a custom process**. It opens the same flow with an empty process that you build stage by stage.

### Apply Guidance to a Saved Process

1. In **Vendor guidance** or **Standards & practice**, click **Apply guidance** on an item.
2. Choose the **Existing process design** and the stages under **Apply to stages**.
3. Click **Create design revision**. The guidance adds its requirements as a new revision of the process.

## Monitor an Asset Chain

**Monitor an asset chain** creates a process from the dependencies of one asset instead of a pack.

1. Click **Monitor an asset chain**. **Create business process** opens.
2. **Dependency scope**: choose the **Starting asset**, the direction (**Downstream dependencies**, **Upstream dependencies** or **Both directions**) and the hops, then click **Preview dependencies**. Mark which dependencies are **Required**.
3. **Owners & manual work**: enter the **Process name**, **Business purpose** and **Process owner**. Use **Add manual dependency** for human or partner hand-offs (**Name**, **Owner**, **Linked after**, **Notes**).
4. **Monitoring & releases**: set **Observation freshness (minutes)**, choose whether to notify the process owner and authorizer when new conditions appear, and pick **Linked releases**.
5. **Review**: check the scope and click **Create process**.

## Design the Process

Opening a process from the library or **Monitored processes** opens its dossier. **Edit model** switches to editing; **Return to runtime view** switches back once the design is saved.

<figure><img src="../../../../../../.gitbook/assets/.gitbookassetsca-bp-dossier.png" alt="Process dossier of a business process with Edit model, Version history and what needs attention"><figcaption><p>Process dossier</p></figcaption></figure>

| Button                                     | Description                                                                                                                                                                           |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Monitored processes**                    | Back to the list.                                                                                                                                                                     |
| **Process instructions**                   | Opens the walkthrough of the process, when it has instructions.                                                                                                                       |
| **Edit process details**                   | **Process name**, **Customer or business outcome**, **Accountable owner**, **Process instructions**, **Customer journey entry URL** and **Maximum health observation age (minutes)**. |
| **Save process design** / **Save changes** | Opens **Review process changes**, which lists each change before and after. **Confirm save** saves a new revision.                                                                    |
| **Version history**                        | Saved revisions (see below).                                                                                                                                                          |
| **Archive design** / **Restore design**    | Archiving pauses scheduled monitoring. Restore an archived process from **Monitored processes** → **State** → **Archived processes**.                                                 |

When you save, you can turn on **Notify me when this process needs attention** and **Offer this design in my organisation’s template library**.

### Stages and Subprocesses

<figure><img src="../../../../../../.gitbook/assets/.gitbookassetsca-bp-map.png" alt="Process map with steps, a manual hand-off and the legend of concerns"><figcaption><p>Process map</p></figcaption></figure>

In **Process map**, **Add stage**, **Add requirement** and **Add path** extend the model. Select a stage for its actions: **Add substep**, **Change component**, **View requirements**, **Group into subprocess**, **Add exception path** and **Insert stage between**.

| Field                                        | Description                                                                                      |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| **Component name**                           | The stage's name.                                                                                |
| **Business capability**                      | What the stage does for the business.                                                            |
| **Dependency type**                          | **System or service**, or **Human or partner hand-off**.                                         |
| **Provider or implementation**               | A suggestion from the provider library, or any vendor, internal system or custom implementation. |
| **Map applications or assets to this stage** | The assets that implement the stage (see below).                                                 |
| **Component owner**                          | Defaults to the process owner.                                                                   |
| **Depends on**                               | The preceding stages.                                                                            |
| **Step instructions**                        | The operating procedure or evidence review for the step.                                         |

**Group into subprocess** groups existing steps under a **Subprocess name**. On the map, expand a subprocess in place or focus on one level; **Collapse all subprocesses** closes them. **Show layers** turns on **Mapped assets**, **Exception paths** and **Assurance concerns**.

Requirements (**What must be true?**, **Applies to components**, **What evidence would establish this?**) belong to the process: changing a stage's provider keeps them. **Review evidence** records a dated human review with an **Evidence outcome** (**Unknown — insufficient evidence**, **Gap — requirement not satisfied** or **Satisfied — based on the evidence described**) and **Evidence and review rationale**. Changing a relevant stage or requirement makes the review stale.

### Map Stages to Assets

1. In the stage, under **Map applications or assets to this stage**, click **Browse assets**.
2. In **Choose process applications and assets**, search and filter by platform, asset type and confirmed stage, and select the assets.
3. For each application choose **Follow confirmed chain** (it follows the application across its confirmed environment stages) or **This instance only** (**Pin this instance only**).
4. Save the process design. Saving starts scheduled evaluations for the mapped assets.

{% hint style="warning" %}
A lower-stage copy is not a substitute for Production. When a followed application has no confirmed Production member, the dossier says **Production coverage missing**: confirm its Production counterpart in Assure → **Environment progression**.
{% endhint %}

## Monitor the Process

The dossier tabs show the current evidence.

| Tab                    | What it shows                                                                                                                                                                                                    |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Process map**        | The stages, with mapped assets, exception paths and concerns per stage. Select a stage for its step dossier (**Step details**, **Checks & coverage**, **Mapped assets**, **Requirements**, **Exception paths**). |
| **Evidence & actions** | The evidence behind the process, in **Checks & coverage**, **Findings & controls**, **Platform Analysis**, **Vulnerabilities & lifecycle** and **Monitoring & alerts**.                                          |
| **End-to-end graph**   | The process as a graph (see below).                                                                                                                                                                              |
| **Incidents**          | Incidents linked to the process.                                                                                                                                                                                 |
| **Mapped assets**      | Every mapped asset with its evidence.                                                                                                                                                                            |

In **Monitoring & alerts**, **Process alerts** lists each alert with **Alert**, **Environment**, **State**, **Evidence**, **Observed** and **Actions**. Filter by environment (**All environments**, **Production and process-wide**, **Pre-production**) and state (**Needs attention**, **Resolved**, **All states**). Review the source evidence, **Acknowledge** the alert, then **Evaluate now** after the fix. **Refresh monitoring** reloads the view. **Related releases** and **Human and partner hand-offs** (with **Review / update**) follow.

When notifications are on, the owner and the person who saved the process get in-app notifications when a Production or pre-production alert opens, returns or escalates.

## End-to-End Graph

**End-to-end graph** draws the process stages, their mapped assets and the confirmed technical relationships between those assets. Choose the **Process scope** (**Entire process** or one stage) and an **Issue type**, and turn layers on or off (**Mapped assets and technical links**, **Asset mapping lines**, **Exception paths**). Select a node to see its path and actions. **Affected assets** lists the mapped assets with concerns in the selected scope, each with **Review asset evidence**.

## Version History

**Version history** opens **Process version history**: each saved revision with **Revision**, **Change**, **By** and **Saved**. Open a revision for a read-only snapshot of its stages, mapped assets and requirements. **Restore as new revision** checks the old revision against today's assets and owners, shows the differences and, after **Confirm restore**, saves it as a new revision. Save or discard your edits before restoring.

## Governance Overlays

**Process library** → **Governance overlays** lists rule sets you can apply to monitored processes. **Preview** an overlay, choose **Processes for this overlay**, and click **Preview scope** to see:

* **Automatically matched stages**: the process stages and Production assets the overlay applies to.
* **Rules supplied by this version**: each rule and its status.
* **Framework mappings**: which standard requirement each rule supplies partial evidence for.

Click **Apply and enable rules** or **Apply without enabling**, and **Apply framework mappings** to add the mappings. When an older version of the overlay is installed, review your existing controls before adopting the newer one.

## Next Steps

* [Assure](./): decide on approval requests and plan the releases linked to a process.
* [Environment Progression](./) (in Assure): confirm Production counterparts for the applications a process follows.
* [Policy](../policy.md): manage the gate policies and rules that overlays add.
* [Detect](../detect.md): investigate the changes behind a process alert.
