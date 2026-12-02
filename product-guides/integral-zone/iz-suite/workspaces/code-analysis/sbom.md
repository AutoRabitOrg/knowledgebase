# SBOM

The **SBOM** tab of Code Analysis holds the software bills of materials (SBOMs) of your applications: the components each release contains, their licences, their known vulnerabilities and where each release runs. Use it to answer "which of our applications ship this package?", to hand an SBOM to a customer or auditor, and to see what changed between two releases.

Open it from **Workspaces** → **Code Analysis** → **SBOM** in the sidebar. Each application's own SBOMs are also on the **SBOM** tab of its dossier.

{% hint style="info" %}
Requires the **Code Analysis** licence.
{% endhint %}

<figure><img src="../../../../../.gitbook/assets/.gitbookassetscode-sbom-list.png" alt="SBOM tab with the OSV matching badge, Settings and Upload SBOM buttons, the Source filter and the SBOMs table"><figcaption><p>SBOM tab</p></figcaption></figure>

## Where SBOMs Come From

| Source                  | How it is created                                                                                                                                |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Generated from scan** | Every scan that records dependencies creates an SBOM for the branch it scanned: repository scans, the command-line scanner and the Maven plugin. |
| **Uploaded**            | You upload an SBOM produced by your own build (see [Upload an SBOM](sbom.md#upload-an-sbom)).                                                    |

A scan records dependencies from these files in the project: `package-lock.json`, `npm-shrinkwrap.json`, `composer.lock`, and CycloneDX or SPDX files (`bom.json`, `*.cdx.json`, `*.spdx.json`). A scan that records no dependencies creates no SBOM.

{% hint style="success" %}
For a Maven project, generate a CycloneDX file before the scan so its dependencies are included:

```bash
mvn org.cyclonedx:cyclonedx-maven-plugin:makeBom
```

The plugin writes `target/bom.json`, which the next scan picks up.
{% endhint %}

## SBOMs List

The list shows the newest SBOMs first. Search by name or release label, and use the **Source** filter to show **All sources**, **Generated from scan** or **Uploaded** SBOMs.

| Column              | Description                                                                                                                                                                    |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **SBOM**            | The release label (or branch name) and the SBOM's format. Click it to open the SBOM.                                                                                           |
| **Application**     | The application and branch the SBOM belongs to. Shown in the workspace tab only.                                                                                               |
| **Source**          | **Generated from scan** or **Uploaded**.                                                                                                                                       |
| **Deployment**      | **Running (digest match)** when a deployed AWS Lambda function or ECS service runs this release, **Source only** for an SBOM generated from source, or **Deployment unknown**. |
| **Components**      | The number of components. **Partial** means the SBOM was larger than IZ Suite stores, so only part of it is shown.                                                             |
| **Licence issues**  | Components with a disallowed licence (**N disallowed**) or no recognised licence (**N unknown**).                                                                              |
| **Vulnerabilities** | Known vulnerabilities in the SBOM's components, by severity.                                                                                                                   |
| **Created**         | When the SBOM was generated or uploaded.                                                                                                                                       |

The header shows whether vulnerability matching is on (**OSV matching on** or **OSV matching off**). **Refresh**, **Columns** and **Export** work as in every table.

## Open an SBOM

Click an SBOM to open it in a drawer. The top of the drawer shows its **Release label**, **Supplier**, **Application**, **Created** date and **Artifact digests**, and four tiles: **Components**, **Disallowed licences**, **Unknown licences** and **Vulnerable components**. Click a tile to filter the components table.

<figure><img src="../../../../../.gitbook/assets/.gitbookassetscode-sbom-drawer.png" alt="SBOM drawer with its details, action buttons and the four tiles"><figcaption><p>SBOM drawer</p></figcaption></figure>

| Action                    | Description                                                                                                             |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **Download CycloneDX**    | Downloads the SBOM as CycloneDX 1.5 JSON.                                                                               |
| **Download SPDX**         | Downloads the SBOM as SPDX 2.3 JSON.                                                                                    |
| **Check vulnerabilities** | Checks the components against the OSV advisory database now.                                                            |
| **Compare**               | Compares this SBOM with another one of the same application (see [Compare Two Releases](sbom.md#compare-two-releases)). |
| **Edit**                  | Changes the **Release label**, **Supplier** and **Artifact digests** (one per line, up to 20).                          |
| **Delete**                | Deletes the SBOM after you confirm with **Delete SBOM**.                                                                |

{% hint style="danger" %}
Deleting an SBOM cannot be undone.
{% endhint %}

### Components

The **Components** table lists every component with its **Name**, **Version**, **Ecosystem**, **Licence**, **Vulnerabilities** and **Package URL / path** (the package URL and the file it was read from). Filter by **Ecosystem**, **Licence** or **Vulnerabilities** (for example **Vulnerable (any severity)**, **Clean** or **Not assessed**), or search by name or package URL.

<figure><img src="../../../../../.gitbook/assets/.gitbookassetscode-sbom-components.png" alt="Components table filtered to vulnerable components"><figcaption><p>Components filtered to vulnerable ones</p></figcaption></figure>

The **Vulnerabilities** column shows:

| Value                 | Meaning                                                                   |
| --------------------- | ------------------------------------------------------------------------- |
| **Clean**             | No known vulnerability for this version.                                  |
| **N, worst Severity** | N known vulnerabilities; the highest severity among them.                 |
| **Not assessed**      | Vulnerability matching is off, or the component has not been checked yet. |
| **Partly assessed**   | Only some of the component's records could be checked.                    |
| **Not supported**     | The ecosystem is not covered by the advisory database.                    |
| **Check failed**      | The last check did not complete. Run **Check vulnerabilities** again.     |

### Component Details

Click a component to open it. The drawer shows its ecosystem, licence, package URL and path, and two tables:

* **Vulnerabilities**: each **Advisory** (with its CVE), its **Severity** and score, a **Summary** and the versions it is **Fixed in**. Open an advisory for its publisher and licence.
* **Where deployed**: every SBOM that contains this version of the component, its **Deployment** state and the **Targets** that run it.

<figure><img src="../../../../../.gitbook/assets/.gitbookassetscode-sbom-component.png" alt="Component drawer with its vulnerabilities and the versions they are fixed in"><figcaption><p>Component vulnerabilities</p></figcaption></figure>

## Turn On Vulnerability Matching

Vulnerability matching checks your SBOM components against [OSV.dev](https://osv.dev/), the public Open Source Vulnerabilities database. It is **off by default**: while it is off, every component shows **Not assessed**.

1. Open **Workspaces** → **Code Analysis** → **SBOM**.
2. Click **Settings**.
3. In **SBOM settings**, turn on **OSV vulnerability matching**.

{% hint style="warning" %}
When matching is on, the package names and versions in your SBOMs are sent to `api.osv.dev`. No source code or other data is sent. You need a role that can edit global settings to change this setting.
{% endhint %}

## Upload an SBOM

1. Click **Upload SBOM**.
2. Choose the **SBOM file**: CycloneDX 1.4–1.6 or SPDX 2.2–2.3, in JSON, up to 8 MB.
3. Optionally choose the **Application** it belongs to, and enter a **Release label** and **Supplier**.
4. Click **Upload**.

To show where an uploaded release runs, add the digests of its build artifacts with **Edit** → **Artifact digests**. IZ Suite matches them with the AWS Lambda functions and ECS services that Platform Analysis collects, and the SBOM shows **Running (digest match)**.

## Compare Two Releases

When an application has more than one SBOM, click **Compare SBOMs** on its dossier's **SBOM** tab (or **Compare** in an SBOM's drawer). Choose the two SBOMs to compare. The tiles **Added**, **Removed**, **Upgraded**, **Downgraded** and **Changed** count the differences; click a tile to list those components.

## Download an Assessment's SBOM

On an application's dossier, the **Assessments** table has a **Download SBOM** action on each assessment. It downloads the SBOM of that scan as CycloneDX.

## Next Steps

* [Branches & Baselines](branches-and-baselines.md): open an application's dossier and its SBOM tab.
* [Command-Line Scanner](../../ci-cd-integration/command-line-scanner.md): generate SBOMs from your pipeline scans.
* [Dependency Insights](../dependency-insights/): follow vulnerable dependencies across your applications.
* [Code Analysis](./): back to the workspace.
