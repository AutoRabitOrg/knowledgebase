# Static Code Analysis in VS Code

The AutoRABIT (ARM) VS Code Extension allows developers to perform Static Code Analysis (SCA) during pre-validation using the analysis tools configured in their ARM account.

The extension dynamically retrieves the supported Static Code Analysis tools from the connected ARM account's plug-in configuration. Developers can select CodeScan, Apex PMD/Lint, or other supported analysis tools based on their organization's configuration.

This allows developers to identify code quality issues before committing changes to version control while maintaining consistency with their organization's code quality standards.

### Prerequisites

Before performing Static Code Analysis through the ARM VS Code Extension, ensure that you have the following:

* Visual Studio Code installed on your local system.
* The ARM VS Code Extension installed and connected to your ARM instance.
* Access to the required Salesforce org and version control repository.
* A configured local repository, destination branch, and source org.
* At least one supported Static Code Analysis tool enabled and available in your ARM account.

### Configure Static Code Analysis Tools in ARM

The Static Code Analysis tools available in the VS Code Extension depend on the plug-in configuration of the connected ARM account.

1. Log in to your AutoRABIT account.
2. Navigate to **Settings → Plugins**.
3. Locate the required Static Code Analysis tool, such as **CodeScan**.
4. Enable the required plug-in.
5. Configure the required connection details.
6. Click **Test Connection** to verify the connectivity, where applicable.
7. Save the configuration.

_📷 \[Insert Screenshot – ARM Plug-in Configuration highlighting CodeScan and successful Test Connection]_

Once the plug-in is successfully configured and enabled, the supported analysis tool becomes available for selection during pre-validation in the ARM VS Code Extension.

> **Note:** Only supported Static Code Analysis tools enabled and available to the connected ARM account are displayed in the VS Code Extension.

### Perform Static Code Analysis Using the VS Code Extension

#### Step 1. Connect to ARM

1. Open Visual Studio Code.
2. Open the local Salesforce project.
3. Access the **AutoRABIT ARM Extension**.
4. Connect to your ARM instance using the configured authentication method.
5. Verify that the extension is connected to the required ARM account.

_📷 \[Insert Screenshot – VS Code Extension displaying the connected ARM instance]_

#### Step 2. Configure Pre-Validation

1. Open the pre-validation form in the ARM VS Code Extension.
2. Configure the required repository and Salesforce org details.

| Field                  | Description                                                              |
| ---------------------- | ------------------------------------------------------------------------ |
| **Local Repository**   | Local version control repository containing the changes to be validated. |
| **Destination Branch** | Target branch against which the changes are validated.                   |
| **Source Org**         | Salesforce org associated with the source changes.                       |

3. Select the required metadata components for pre-validation.
4. Enable **Static Code Analysis**.

_📷 \[Insert Screenshot – Pre-Validation form highlighting the Static Code Analysis option]_

#### Step 3. Select a Static Code Analysis Tool

Once Static Code Analysis is enabled, the extension retrieves the available analysis tools from the connected ARM account.

1. Click the **Analysis Tool** dropdown.
2. Select the required Static Code Analysis tool from the available options.

_📷 \[Insert Screenshot – Analysis Tool dropdown displaying CodeScan and Apex PMD/Lint]_

The available tools depend on the plug-in configuration in ARM.

| ARM Plug-in Configuration                                   | Available Analysis Tools in VS Code                       |
| ----------------------------------------------------------- | --------------------------------------------------------- |
| Only CodeScan is enabled and available                      | CodeScan                                                  |
| Only Apex PMD/Lint is enabled and available                 | Apex PMD/Lint                                             |
| Both CodeScan and Apex PMD/Lint are enabled and available   | CodeScan and Apex PMD/Lint                                |
| Multiple supported analysis tools are enabled and available | All supported and available analysis tools                |
| No supported analysis tools are available                   | A message indicating that no analysis tools are available |

3. Complete any additional configuration required for the selected analysis tool.
4. Review the pre-validation details.

> **Note:** Disabled or unavailable Static Code Analysis tools cannot be submitted for analysis. The extension does not automatically select Apex PMD/Lint when the configured tools are unavailable.

#### Step 4. Submit the Pre-Validation Request

1. Verify the selected repository, destination branch, source org, and Static Code Analysis tool.
2. Submit the pre-validation request.
3. The extension sends the request to ARM, including the selected Static Code Analysis tool.
4. ARM executes the analysis using the selected tool.

_📷 \[Insert Screenshot – Pre-Validation request with CodeScan selected before submission]_

For example, if **CodeScan** is selected, ARM performs Static Code Analysis using the configured CodeScan integration.

### View Static Code Analysis Results

Once the pre-validation request has completed, users can review the Static Code Analysis results through the reporting options available for the request.

1. Locate the completed pre-validation request.
2. Open the associated validation results.
3. Navigate to the Static Code Analysis results.
4. Verify the analysis tool used for the request.
5. Review the reported code quality issues and violations, where applicable.

_📷 \[Insert Screenshot – Pre-Validation results displaying CodeScan as the analysis tool and associated violations]_

Resolve the identified code quality issues and submit another pre-validation request, if required.

### Error Handling

The ARM VS Code Extension displays an appropriate message when the configured Static Code Analysis tools cannot be retrieved or are unavailable.

#### No Static Code Analysis Tools Available

This occurs when no supported Static Code Analysis tools are enabled or available in the connected ARM account.

**Resolution**

1. Verify the plug-in configuration in ARM.
2. Ensure that at least one supported Static Code Analysis tool is enabled.
3. Verify the connection to the configured analysis tool, where applicable.
4. Reopen the pre-validation form and select the required analysis tool.

_📷 \[Insert Screenshot – Pre-Validation message when no analysis tools are available]_

#### Unable to Retrieve Static Code Analysis Tools

This occurs when the VS Code Extension cannot retrieve the plug-in configuration from ARM.

**Resolution**

1. Verify that the VS Code Extension is connected to the correct ARM instance.
2. Check the connectivity between Visual Studio Code and ARM.
3. Verify that your ARM authentication is active.
4. Retry the pre-validation operation.
5. If the issue persists, contact your ARM administrator or AutoRABIT Support.

> **Important:** If the extension cannot retrieve the configured analysis tools, it displays an error message instead of silently proceeding with Apex PMD/Lint.

### Troubleshooting

| Issue                                                    | Recommended Action                                                                                                 |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| CodeScan is not displayed in the Analysis Tool dropdown. | Verify that CodeScan is enabled and available in the connected ARM account and that Test Connection is successful. |
| Only Apex PMD/Lint is displayed.                         | Verify whether additional supported analysis tools are configured and available in ARM.                            |
| No analysis tools are displayed.                         | Ensure that at least one supported Static Code Analysis tool is enabled and available.                             |
| Unable to retrieve the analysis tools.                   | Verify ARM connectivity and authentication, and retry the operation.                                               |
| The required analysis tool is disabled.                  | Contact your ARM administrator to enable and configure the required plug-in.                                       |
| Static Code Analysis execution fails.                    | Review the pre-validation execution details and verify the selected tool's configuration in ARM.                   |
| Analysis results are unavailable.                        | Verify that the pre-validation request and Static Code Analysis execution have completed successfully.             |

### Important Considerations

* The available Static Code Analysis tools are dynamically retrieved from the connected ARM account.
* Users can select any supported analysis tool that is enabled and available to their account.
* Separate scanner configuration within the VS Code Extension is not required for tools managed through ARM's plug-in configuration.
* Disabled or unavailable tools cannot be submitted for analysis.
* ARM executes the analysis using the tool selected during pre-validation.
* Analysis results identify the scanner used for the request.
* The extension does not automatically fall back to Apex PMD/Lint when configuration retrieval fails or no supported tools are available.

