# Building a Package from Salesforce

{% hint style="info" %}
The **CI Jobs** screen is best viewed at **80%** zoom in Chrome or Firefox.
{% endhint %}

### Overview <a href="#overview" id="overview"></a>

Create a package from a Salesforce org by collecting metadata changes made after a specified start date and deploy or validate that package in another Salesforce org. This feature is useful when teams need to migrate recently developed changes without manually selecting individual components. The job can also be configured to execute functional test cases stored in version control as part of the deployment process.

Example:\
A development team completes a set of enhancements in a sandbox over a two-week period. By specifying a start date, ARM automatically identifies the metadata changes made during that timeframe, builds a deployment package, and deploys or validates it in a QA environment. This helps streamline releases, reduce manual effort, and ensure that only the intended changes are promoted.

### Procedure <a href="#procedure" id="procedure"></a>

1. Log in to ARM.
2. From the left navigation, select **`Create new > CI job`**.

<figure><img src="../../../../../.gitbook/assets/ci-01-create-new-ci-job-menu (1).png" alt=""><figcaption></figcaption></figure>

1. Click the **Package from Salesforce** tile.

<figure><img src="../../../../../.gitbook/assets/ci-02-ci-job-types (1).png" alt=""><figcaption></figcaption></figure>

1. Enter a descriptive **Job name**.
2. Add a brief **Description**.
3. (Optional) Choose a **Group** to organize the job, or click **`+`** to create a new group.
4. The configuration page has several sections explained below.

#### Build <a href="#build" id="build"></a>

Under **Build**, provide:

1. **Source Salesforce org** – The org to package.
2. **Package type** – How ARM gathers metadata:
   * **Unpackaged mode** – Retrieves metadata changed since the last ARM cycle (or since **Start date**, if set).
   * **Unmanaged package** – Retrieves components from an unmanaged package, so you can edit them.
   * **Managed package** – Retrieves components from a managed package created in a partner dev org.

<figure><img src="../../../../../.gitbook/assets/image (2782).png" alt=""><figcaption></figcaption></figure>

**Additional build options**

<figure><img src="../../../../../.gitbook/assets/image (2783).png" alt=""><figcaption></figcaption></figure>

1. **Auto switch to bulk retrieve service if job hits metadata governor limit** – Automatically uses batch retrieval when a job approaches Salesforce limits. Specify **Batch size** (up to 10,000 items).
2. **Exclude installed (managed) components and changes** – Skip all managed-package components.
   * **Exclude all manually created components** – Also skip custom components in managed packages.
3. **Include picklist modifications** – Always include picklist fields, even if Salesforce did not update the “last modified” date (source = Salesforce org only).
4. **Generate code coverage report** – Include Apex test coverage details.
5.  **Run static analysis report** – Run an SCA tool before the build proceeds.

    * **Apex PMD / Salesforce Scanner** – Choose whether to scan all Apex classes or only those modified after a given date, and set a **Priority** threshold.

    For details on running **static code analysis in CI jobs**, see [this guide](../../../../arm/arm-administration/static-code-analysis-in-ci-cd.md).

<figure><img src="../../../../../.gitbook/assets/image (2784).png" alt=""><figcaption></figcaption></figure>

* **CodeScan / SonarQube** – Choose to scan all supported metadata types or only newly added ones, and set a **Priority** threshold.

<figure><img src="../../../../../.gitbook/assets/image (2785).png" alt=""><figcaption></figcaption></figure>

* **Run on all supported metadata types** – Scan every retrieved component.
*   **Run on newly added supported metadata types** – Scan only components added in the current retrieval.

    <figure><img src="../../../../../.gitbook/assets/image (3730).png" alt="Scope options for supported metadata types"><figcaption><p>Scope options for supported metadata types</p></figcaption></figure>

1. **Additional profile packaging options:**
   * **Remove login IP ranges** – Omit IP-range settings from profiles.
   * **Remove system and user permissions** – Omit profile permissions from deployment.
2. **Exclude metadata types** – Globally omit specific metadata types from all CI jobs.

{% hint style="info" %}
To set global exclusions, open **My Account > My Salesforce Settings**, select **Exclude metadata types**, and choose the types to skip. These settings apply to all future CI jobs.
{% endhint %}

#### Notifications <a href="#notifications" id="notifications"></a>

Send success or failure emails to selected recipients.

<figure><img src="../../../../../.gitbook/assets/image (2786).png" alt=""><figcaption></figcaption></figure>

#### Schedule <a href="#schedule" id="schedule"></a>

Run the job automatically:

* **Daily** – Run every day at the chosen time or interval.
* **Weekly** – Run on selected day(s) and time.
* **No schedule** – Save the job and run it manually when needed.

For credential usage details across CI job types, see the [FAQ](../../../../arm/troubleshoot/arm-faqs/ci-jobs.md).

### What next? <a href="#what-next" id="what-next"></a>

After saving the job, ARM redirects you to the [CI job results](../../../../arm/arm-features/automation-and-ci/ci-job-history.md) page, where you can start the first build.
