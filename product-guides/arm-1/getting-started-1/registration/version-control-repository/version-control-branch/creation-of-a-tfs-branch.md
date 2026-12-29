# Creating a TFS Branch

### Creating a Team Foundation Server (TFS) Branch <a href="#creation-of-a-tfs-branch" id="creation-of-a-tfs-branch"></a>

1. Log in to your ARM account.
2. Go to the **`Repositories`**` `` ``tab. `
3. Select a TFS repository for which the branch needs to be created.
4.  Click the **`Create`** button.<br>

    <figure><img src="../../../../../../.gitbook/assets/image (2022).png" alt=""><figcaption></figcaption></figure>
5. In the **`Create Branch`** screen, enter a branch name in the **`Display Name`**&#x66;ield.Point to Note:The characters **"//" \ , \* ? & ' " < > | \` \~ ( )** and **space** are not allowed in the **`Display Name`** field.
6. Select your **`Credential`** from the drop-down field.
7. Under the **`Target URL`** field, do the following:
   1. The **`Repository`** field is auto-filled.
   2. Enter your **`Project Name`**.
   3. Enter your **`Branch`** name.
8. Under the **`Parent URL`** field, do the following:
   1. The **`Repository`** field is auto-filled.
   2. Enter the **`Project Name`** from which data is to be fetched.
   3. Enter your **`Branch`** name.
9.  Click **`Create`**.<br>

    <figure><img src="https://cdn.document360.io/8711f4e7-c040-4616-aac9-d947f87e4619/Images/Documentation/image-1677743479516.png" alt="" width="563"><figcaption></figcaption></figure>

### Registering an existing TFS branch <a href="#registration-of-an-existing-tfs-branch" id="registration-of-an-existing-tfs-branch"></a>

1. On the **`Repositories`** page, select a TFS repository from the **`Repository List`**.
2.  Click on **`Register`**.<br>

    <figure><img src="../../../../../../.gitbook/assets/Screenshot 2025-08-16 at 9.00.25 PM.png" alt="" width="563"><figcaption></figcaption></figure>
3. On the next screen, enter the **`Display Name`** of the branch that you want to register in ARM. **Point to Note:** The characters **"//" \ , \* ? & ' " < > | \` \~ ( )** and **space** are not allowed in the **`Display Name`** field.
4. The **`Repository`** field is auto-filled with the URL entered when registering the repository.
5. Select the **`Last Commit Date`**. The last commit date fetches changes from the Salesforce org in EZ-Commit based on the specified date.
6.  Click **`Register`** to complete the registration of the branch.<br>

    <figure><img src="https://cdn.document360.io/8711f4e7-c040-4616-aac9-d947f87e4619/Images/Documentation/image-1677743591460.png" alt=""><figcaption></figcaption></figure>
