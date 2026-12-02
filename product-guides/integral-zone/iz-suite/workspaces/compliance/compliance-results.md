---
description: >-
  See every requirement of a framework by evidence tier, drill into why it
  fails, act on it and prepare an auditor pack.
---

# Compliance Results

**Compliance results** shows the requirements of one framework and how each is evidenced: by passing checks, by attestation, by an accepted gap, or not at all. Use it to find what fails, why, and who owns it, to act on a requirement, and to hand evidence to an auditor.

Open it from **Workspaces** → **Compliance** → **Compliance results** in the sidebar.

{% hint style="warning" %}
You need a role that can view Change Assurance frameworks. **Configure from requirements** and **Bring in a policy** need a role that can manage frameworks.
{% endhint %}

<figure><img src="../../../../../.gitbook/assets/.gitbookassetscomp-results.png" alt="Compliance results with the framework picker, the seven tier tiles and the Policies by evidence tier table"><figcaption><p>Compliance results</p></figcaption></figure>

## Choose a Framework and View

| Control                | Description                                                                                                                                                                                                                        |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Customer framework** | The framework to show. Frameworks you import from your own policies appear here with the supplied ones.                                                                                                                            |
| **Results view**       | **Policy-first** groups requirements by the policy they come from; **Outcome-first** starts from the evidence tiers and lets you drill through the framework's own structure (for example category › criteria series › criterion). |
| **Manage views**       | Save the current filters as a view, share it with your organization, copy a link to it, or describe a view and use **Draft view with AI**.                                                                                         |
| **Refresh now**        | Recalculates the framework's results. **Last updated** shows when they were last calculated.                                                                                                                                       |

The tiles count the framework's requirements per evidence tier (**Evidenced**, **Partially evidenced**, **Attested**, **Accepted gap**, **No passing evidence**, **Not covered**, **Manual process**). Select a tile to list those requirements. The tiers are explained in [Overview](overview.md).

**Policies by evidence tier** lists each policy against the tiers; darker cells hold more of the row. Select a count to open its requirements.

## Requirements

Filter the requirements by **Policy**, **Owner**, **Tier**, **Category** and **Status** (**Failing now**, **Overdue evidence**), or open one by its ID. The table shows each **Requirement**, its **Status**, its **Mapped checks**, its **Owner** and when it was **Last evaluated**.

Open a requirement for its details. **How it was calculated** shows the method and the underlying records behind each number.

| Action                        | Description                                                                                                                  |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **See why it fails**          | Opens the failing checks and their evidence.                                                                                 |
| **Assign an owner**           | Sets the person who owns the requirement.                                                                                    |
| **Create a remediation task** | Opens a new task with the requirement's ID and title filled in. The task appears in [Assigned Work](../../assigned-work.md). |
| **Attest or upload evidence** | Records a person's attestation or evidence for the requirement.                                                              |
| **Set up recurring evidence** | Asks for evidence on a schedule (monthly, quarterly, annual or every N days or months), optionally with a second approver.   |
| **Map a control**             | Maps a check or control to the requirement.                                                                                  |
| **Accept the gap**            | Accepts the gap with a **Reason** and a **Review by** date.                                                                  |

## Prepare an Auditor Pack

1. Click **Auditor pack**.
2. Choose the **Evidence from** and **Evidence through** dates.
3. Click **Preview auditor pack** to check its contents, then **Download auditor pack** for a ZIP of the requirements and their evidence.

**Download results CSV** downloads the results table, and **Record framework snapshot** keeps the current results for later comparison.

{% hint style="warning" %}
Preparing an auditor pack needs a role that can manage Change Assurance reports; downloading also needs a role that can view the Change Assurance dashboard.
{% endhint %}

**Mapping CSV** downloads the framework's requirement-to-check mappings, or imports up to 100 mapping rows.

## Bring In a Policy

**Bring in a policy** turns your own policies, procedures and standards into requirements. AI reads each document, extracts its requirements and proposes the checks that can evidence them. Nothing is set up until you review it.

<figure><img src="../../../../../.gitbook/assets/.gitbookassetscomp-bring-in-policy.png" alt="Bring in a policy drawer with recent imports, the document choice and Import settings"><figcaption><p>Bring in a policy</p></figcaption></figure>

1. Click **Bring in a policy**.
2. Under **Choose policy documents**, add your documents:
   * **Browser files**: PDF, DOCX, XLSX, Markdown, text or a ZIP, or **Or a whole folder**.
   * **Paste text**: paste the policy text.
3. Optionally choose **Add to an existing framework**. Leave it empty to create a new framework from this import.
4. Click **Extract requirements**.
5. Review the extracted requirements. Where a requirement conflicts with an existing one, choose to use the stricter requirement, keep both or merge them. **Send to policy owner** asks the document's owner to review.
6. Accept the import. **Accepted: what was set up** lists the requirements, mappings and rules created; open **Review AI mappings of this import** to approve or reject the proposed mappings.

{% hint style="info" %}
Files are read in your browser: only the extracted text is sent to IZ Suite and your configured AI provider. Large imports run in the background and also appear in [Assigned Work](../../assigned-work.md); **Recent imports and drafts** lets you resume, open or discard them. An accepted import can be undone.
{% endhint %}

{% hint style="warning" %}
AI must be turned on for your workspace (AI & Automation → **Usage & budgets**). Each person has a daily AI spending limit for imports; when it is reached, the import pauses until the next day.
{% endhint %}

### Import Settings

**Import settings** opens **AI import settings**, which set how imports behave for your organization. They need a role that can edit global settings.

| Setting                               | Description                                                                                                                                                                                                                                                                                                                                             |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Enable requirement import**         | Turns importing on or off for the organization. On by default.                                                                                                                                                                                                                                                                                          |
| **Documents per import**              | How many documents one import takes. A folder larger than one request is sent in parts to one background import.                                                                                                                                                                                                                                        |
| **Auto-setup**                        | Off by default. When on, a suggestion at or above the **Minimum confidence** is applied automatically: an existing check is mapped, a template is activated, coverage of other frameworks is recorded and rules are created or tightened from the policy's stated parameters, all in warn mode. Making anything blocking is always a person's decision. |
| **Policy and procedure reviews**      | The default review interval in months (a document can override it), how many days before the due date a review shows as due soon, and whether an overdue review only warns (**Warn**) or fails the document's requirements (**Fail its requirements**).                                                                                                 |
| **Weak source quotes**                | Whether a requirement whose source quote is very short or barely matches its statement is flagged for review (**Flag**) or dropped (**Drop**).                                                                                                                                                                                                          |
| **Minimum suggestion relevance**      | Below this share of a check's words, a keyword suggestion shows as "No good match".                                                                                                                                                                                                                                                                     |
| File limits                           | **File size (MiB)**, **Expanded archive (MiB)**, **Archive entries**, **Expansion ratio (per entry)**, **Time per file (seconds)** and the extracted text limits per document and per import.                                                                                                                                                           |
| **AI model** and **AI mapping judge** | The models used to extract requirements and to choose the check that measures each one. Change them in AI & Automation → **Usage & budgets** → **AI models by task**.                                                                                                                                                                                   |
| **Review table columns**              | The columns shown while you review extracted requirements.                                                                                                                                                                                                                                                                                              |

## Next Steps

* [Policies & Procedures](policies-and-procedures.md): review the documents behind your requirements.
* [Overview](overview.md): see every framework at a glance.
* [Assigned Work](../../assigned-work.md): follow the compliance work assigned to you.
* [Compliance](./): back to the workspace.
