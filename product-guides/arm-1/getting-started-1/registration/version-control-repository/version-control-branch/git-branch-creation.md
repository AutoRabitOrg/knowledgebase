# Creating a GIT Branch

### Overview <a href="#overview" id="overview"></a>

Developers can create a branch to work on a new version of an existing application. Changes in the primary or other branches will only affect your branch if you pull the latest changes from those branches.

Creating a new branch for each task is a common practice because it allows others to identify what changes to expect and, for backtracking purposes, to understand why a particular code change is implemented.

### Creating a GIT Branch <a href="#creation-of-a-git-branch" id="creation-of-a-git-branch"></a>

1. Log in to your ARM account.
2.  From the ARM home page, click on the **`Settings`** module and go to the **`Repositories`** tab.<br>

    <figure><img src="../../../../../../.gitbook/assets/vcrepo-01-settings-repositories-menu.png" alt=""><figcaption></figcaption></figure>
3. Select a **GIT** repository for which the branch needs to be created. **Note:** If your GIT repository is **nCino** enabled, the nCino logo will be marked in front of your repository.
4.  Under **`Branches`**, click the **`Create`** button.<br>

    <figure><img src="../../../../../../.gitbook/assets/vcrepo-05-branches-tab.png" alt=""><figcaption></figcaption></figure>
5.  On the **`Create Branch`** screen, give a **`Display Name`** and select **`Parent Branch`** and **`Type`** from the list. If the **`Parent Branch`** configures a metadata folder path, the same configuration will map to the newly created branch.\
    <br>

    <figure><img src="../../../../../../.gitbook/assets/vcrepo-06-create-branch.png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**Point to Note**: The characters **"//" \ , \* ? & ' " < > | \` \~ ( )** and **space** are not allowed in the **`Display Name`** field.
{% endhint %}

6. Click **`Create`** to complete the creation process.

### Registering an existing GIT branch <a href="#registration-of-an-existing-git-branch" id="registration-of-an-existing-git-branch"></a>

1. On the **`Repositories`** page, select a GIT repository from the repositories list.
2.  Click **`Register`**.<br>

    <figure><img src="../../../../../../.gitbook/assets/Screenshot 2025-08-16 at 9.00.25 PM.png" alt="" width="563"><figcaption></figcaption></figure>
3. Select the checkboxes for the branches you need to register and enter the following details:
   * **`Parent Branch:`** Choose its parent branch from the drop-down.
   * **`Last commit date`**: The last commit date is fetched from Salesforce Org in EZ-Commit based on the specified date.
4.  Once done, click **`Register`** to complete the branch registration.\
    <br>

    <figure><img src="../../../../../../.gitbook/assets/vcrepo-07-register-branch.png" alt=""><figcaption></figcaption></figure>

### Registering an nCino-configured GIT branch <a href="#registration-of-ncino-configured-git-branch" id="registration-of-ncino-configured-git-branch"></a>

1. On the **`Repositories`** page, select a GIT repository marked with the **`nCino`** logo.
2.  Click **`Register`**.<br>

    <figure><img src="../../../../../../.gitbook/assets/image (2022).png" alt=""><figcaption></figcaption></figure>
3. Select the checkboxes for the branches you need to register, and select each one's **`Parent Branch`** and last commit date _(the last commit date is used to fetch changes from Salesforce Org in EZ-Commit based on the specified date)._
4.  Click the **`Register`** button to complete the branch registration.<br>

    <figure><img src="../../../../../../.gitbook/assets/image (2026).png" alt="" width="375"><figcaption></figcaption></figure>
