# IZ Analyzer Configuration

{% hint style="warning" %}
Before installing the plugin, make sure you have:

* Purchased a valid license for [IZ Scan Anypoint Studio Plugin](../installation/).
* For on-premises or hybrid instances, please use your organization-specific service URL.
{% endhint %}

### Connection Setup

1. Go to **`Window`** -> **`Preferences`** -> **`IZ Preferences`** (**`Anypoint Studio`** -> **`Settings`** -> **`IZ Preferences`** in Mac)
   1. Choose **`IZ Analyzer`** plugin type
   2. `Service Url` - Provide the organization-specific IZ Analyzer URL provided by the support team.
   3.  Log in to the IZ Analyzer web application. Click on your Profile icon and navigate to **`My Account`**. Select the **`Security`** tab and generate a new token by providing a token name. Use this generated token in the **`Access Token`** field.<br>

       <figure><img src="../../../../../../.gitbook/assets/sonar-cloud-generate-token.png" alt=""><figcaption></figcaption></figure>
2. Use the **`Developer Token`** shared as part of the license details
3. Click on **`Test Connection`** to ensure the connection is successful.
4. Click on **`Sync Metadata`** to sync the available `Quality Profiles` and corresponding rules -
   1. `Quality Profiles` -> Choose the required Quality Profile to sync the rules from the server
   2.  Choose the **`Enable Clean Code Severity`** to display the Severities based on Clean Code Severity attributes (i.e., HIGH, MEDIUM, LOW). Ensure to click on **`Sync Metadata`** button when this option is toggled. The subsequent scans will start displaying the updated Severities in **`On The Fly Results`**.<br>

       <figure><img src="../../../../../../.gitbook/assets/iz-analyzer-preferences-v2.png" alt=""><figcaption></figcaption></figure>
   3. **`CLI Scanner Path`** -> Specify the path to the downloaded SonarScanner CLI. Provide the full path to the executable, which will be used to run the analysis and upload the project to the configured server.
   4. Choose **`Apply`** and Select **`Apply and Close`**

### See Also

* [Configure IZ Scan Plugin](iz-suite-configuration.md)
* [Source Code Analysis - On The Fly Results](../source-code-analysis/anypoint-studio-analysis.md)
