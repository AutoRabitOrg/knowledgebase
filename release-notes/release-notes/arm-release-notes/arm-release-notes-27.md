# ARM Release Notes 27

<figure><img src="../../../.gitbook/assets/image (969).png" alt=""><figcaption></figcaption></figure>

## ARM 27.1.1

**Release date:** 3 Jan 2027

#### Updated CodeScan Authentication Error Handling <a href="#id-1.-updated-codescan-authentication-error-handling" id="id-1.-updated-codescan-authentication-error-handling"></a>

ARM now displays the appropriate connection failure notification across applicable modules when the CodeScan plugin connection fails due to an expired authentication key, instead of displaying the unrelated baseline analysis notification.

#### Updated Pull Request and Validation Handling in EZ-Merge <a href="#id-2.-updated-pull-request-and-validation-handling-in-ez-merge" id="id-2.-updated-pull-request-and-validation-handling-in-ez-merge"></a>

ARM now prevents unnecessary revalidation after successful Pull Request creation in Azure DevOps repositories.

Additionally, existing Pull Requests are correctly tracked when the **Create Pull Request Before Merge Validations** option is enabled, preventing duplicate Pull Request creation while retaining automatic revalidation for new changes.

#### Updated Repository Last Modified Date Tracking <a href="#id-3.-updated-repository-last-modified-date-tracking" id="id-3.-updated-repository-last-modified-date-tracking"></a>

The **Last Modified Date** is now consistently updated when repository configuration changes are successfully saved across Standard, OAuth, and GitHub App with JWT authentication types.

This includes authentication details, repository URLs, and Pull Request or nCino configuration changes.

#### Updated Package.xml Synchronization in Branching Baseline <a href="#id-4.-updated-package.xml-synchronization-in-branching-baseline" id="id-4.-updated-package.xml-synchronization-in-branching-baseline"></a>

Branching Baseline now synchronizes the root `package.xml`, maintaining consistency with EZ-Commit and EZ-Merge operations.

This prevents previously missing manifest entries from appearing as unrelated changes in subsequent commits and Pull Requests.

#### Updated Report Destructive Change Handling in EZ-Commit <a href="#id-5.-updated-report-destructive-change-handling-in-ez-commit" id="id-5.-updated-report-destructive-change-handling-in-ez-commit"></a>

Deleted Salesforce Reports are now consistently displayed under the **Deleted** tab in both Auto Draft and Select Manually workflows across Classic and New UI.

Users can select deleted Reports and commit the corresponding destructive changes to their repositories.

#### Updated Rollback Option Visibility in CI Jobs (New UI) <a href="#id-6.-updated-rollback-option-visibility-in-ci-jobs-new-ui" id="id-6.-updated-rollback-option-visibility-in-ci-jobs-new-ui"></a>

For unlocked and managed package CI Jobs (9th and 10th job types), ARM now hides the rollback initiation option upon completion of the rollback operation and displays only the corresponding rollback status (**Succeeded** or **Failed**), consistent with the Classic UI.
