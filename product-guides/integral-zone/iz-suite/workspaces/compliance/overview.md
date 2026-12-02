---
description: >-
  See at a glance whether each framework is audit-ready, what is failing now and
  how your ISMS objectives stand.
---

# Overview

**Overview** is the landing page of Compliance. It answers "are we audit-ready?" for every framework you track: how many requirements are covered, how well they are evidenced, what is failing now and what changed since last month.

Open it from **Workspaces** → **Compliance** → **Overview** in the sidebar.

{% hint style="warning" %}
You need a role that can view Change Assurance frameworks, and a Change Assurance organization selected. The **ISMS objectives** card also needs a role that can view compliance standards.
{% endhint %}

<figure><img src="../../../../../.gitbook/assets/.gitbookassetscomp-overview.png" alt="Are we audit-ready card with one framework&#x27;s evidence tier bar, failing now and overdue evidence"><figcaption><p>Are we audit-ready?</p></figcaption></figure>

## Are We Audit-Ready?

The card shows one panel per framework. Each panel shows:

| Item                 | Description                                                                                                   |
| -------------------- | ------------------------------------------------------------------------------------------------------------- |
| **N of M covered**   | How many of the framework's requirements have something mapped to them.                                       |
| **fully evidenced**  | How many requirements are fully evidenced by passing checks.                                                  |
| **failing now**      | How many requirements have a mapped check that fails today.                                                   |
| Tier bar             | The framework's requirements split by evidence tier (see [Evidence Tiers](overview.md#evidence-tiers) below). |
| **Failing now**      | Requirements that fail now.                                                                                   |
| **Overdue evidence** | Requirements whose recurring evidence is past due.                                                            |
| **Since last month** | How each tier changed since a month ago. It appears once a month of results has been kept.                    |

Every number is a link: select it to open those requirements in [Compliance Results](compliance-results.md).

{% hint style="info" %}
Results are calculated in the background. A framework that is still being calculated shows **Being prepared · ready in about a minute**; the rest are shown as soon as they are ready.
{% endhint %}

### Evidence Tiers

| Tier                    | Meaning                                                               |
| ----------------------- | --------------------------------------------------------------------- |
| **Evidenced**           | Passing checks fully evidence the requirement.                        |
| **Partially evidenced** | Some of the requirement is evidenced by passing checks.               |
| **Attested**            | A person attested the requirement or uploaded evidence for it.        |
| **Accepted gap**        | The gap was accepted, with a reason and a review date.                |
| **No passing evidence** | Checks are mapped to the requirement, but none of them passes.        |
| **Not covered**         | Nothing is mapped to the requirement.                                 |
| **Manual process**      | The requirement is met by a manual process that no check can measure. |

## ISMS Objectives

The **ISMS objectives** card shows your information security objectives against their targets: **Misses target**, **Near target**, **Meets target**, **No data** and **Measured live**. Select a chip to list those objectives. Objectives are set up in [Standards & Frameworks](standards-and-frameworks.md) → **ISMS objectives**.

## Value of Policy Imports

**Value of policy imports** summarises what importing your policies produced: documents ingested, requirements captured, how many are measured automatically and how many are left to a person, checks and rules set up, mappings approved automatically or corrected by a person, document reviews current and overdue, and an estimate of the effort saved.

## Next Steps

* [Compliance Results](compliance-results.md): drill into the requirements behind a number.
* [Policies & Procedures](policies-and-procedures.md): review the documents behind your requirements.
* [Standards & Frameworks](standards-and-frameworks.md): set up ISMS objectives and frameworks.
* [Compliance](./): back to the workspace.
