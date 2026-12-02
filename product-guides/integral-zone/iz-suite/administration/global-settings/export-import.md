---
description: >-
  Move your organization's configuration to another IZ Suite instance as one
  bundle, preview the import row by row and undo it if needed.
---

# Export / Import

**Export / Import** moves your organization's configuration between IZ Suite instances as one checksummed bundle file: frameworks, compliance documents, mappings, controls, policies, notifications, reporting, roles and settings. Use it to promote configuration from a test instance to production, or to start a new instance from an existing one. An import is previewed row by row before anything is written, and can be undone.

Open it from **Global Settings** → **Export / Import** in the sidebar.

{% hint style="warning" %}
You see and can export the sections your role can read, and import the sections your role can write. The **Access** column shows **can read** / **can write** for each section. A Change Assurance organization must be set for your account.
{% endhint %}

<figure><img src="../../../../../.gitbook/assets/.gitbookassetsconfig-bundle-list.png" alt="Export / Import tab with the Export and Import buttons and the section count per feature"><figcaption><p>Export / Import</p></figcaption></figure>

## What a Bundle Contains

The tiles count the sections and rows in your organization per feature; select a tile to show only that feature's sections.

| Feature              | Sections                                                                                                                                                                                                                               |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Scan**             | Custom rules and quality profiles.                                                                                                                                                                                                     |
| **Compliance**       | Frameworks and standards, requirements, requirement owners, compliance documents and the links between them, evidence schedules, requirement-to-check and document mappings, cross-framework coverage, and compliance and AI settings. |
| **Change Assurance** | Controls, policy templates, governance rules, policies and gates, business processes and their assets, anomaly rules, environments and lifecycle stages, connections, change freeze windows, and event subscriptions.                  |
| **Notifications**    | Notification channels and routing.                                                                                                                                                                                                     |
| **Reporting**        | Shared dashboards, scheduled reports, saved dashboard views, shared compliance views and public saved filters.                                                                                                                         |
| **Access**           | Custom roles and teams (members by email).                                                                                                                                                                                             |
| **Settings**         | Tenant settings.                                                                                                                                                                                                                       |

{% hint style="info" %}
A bundle contains no credentials or secrets. Connections are exported without their credentials: re-enter them on the target instance after the import. A bundle does contain your policy text and configuration, so store it as confidential.
{% endhint %}

## Export

1. Click **Export**.
2. Choose the sections to export (**Select all** or **Clear**). For a section, you can pick its rows; archived and test rows start unchecked.
3. Optionally choose **Frameworks to export** to export only what belongs to those frameworks.
4. Click **Download bundle**. The bundle downloads as a JSON file.

If a chosen section depends on one you did not choose, a message names it: the target instance must already have those rows, or the rows that reference them are skipped on import.

## Import

1. On the target instance, click **Import**.
2. Choose the **Configuration bundle file**. The drawer shows the bundle's source version, when and by whom it was exported, and its rows.
3. Under **Options**, set the defaults:
   * **Rows that differ**: **Replace with the bundle's** or **Keep this server's (add only)**.
   * **Conflicts**: **Keep this server's** or **Take the bundle's**.
   * **Sections to import**: the sections in the bundle that your role can write.
4. Review the preview (see below), and change the action of any section or row.
5. Click **Apply import**. A progress bar follows the import.

### Preview

The preview counts every row by action and lists them per section.

| Action                 | Meaning                                                                     |
| ---------------------- | --------------------------------------------------------------------------- |
| **Create**             | The row is new on this instance and will be created.                        |
| **Replace**            | The row differs from this instance's and will be replaced by the bundle's.  |
| **Already imported**   | The row is already the same here.                                           |
| **Keep this server's** | The row differs, and this instance's copy is kept.                          |
| **Skip**               | The row is not imported, for example because something it needs is missing. |

**Apply to all** sets the action for all new rows or all differing rows of a section; a row's own **Action** overrides it. Filter the rows by section or action, or show **Conflicts and skipped only**. Expand a row to compare each field (**This server** and **Bundle**), and, for business processes, to see how each asset in the bundle is matched on this instance.

## Recent Imports and Undo

**Recent imports** lists the imports on this instance, newest first, with their **Status** and **Outcome**. **Open** an import for its results by section and the rows that were created, updated, replaced, kept, skipped or failed.

* If an import stopped, **Retry** continues it. Importing the same file again also continues where it stopped.
* **Undo this import** puts every changed row back to its previous values and removes every row the import created.

{% hint style="danger" %}
Undoing an import cannot be redone. Import the bundle again to restore it.
{% endhint %}

## Next Steps

* [Settings](settings.md): review the other workspace settings.
* [Standards & Frameworks](../../workspaces/compliance/standards-and-frameworks.md): set up the frameworks you export.
* [SIEM Export](siem-export.md): stream security events to your SIEM.
