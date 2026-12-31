# Switch Quality Profiles

In this section, we will learn about using different **`Quality Profiles`** for each project or a group of projects. By default, the **`Quality Profile`** marked as default will be used for analysis of the projects.

{% hint style="warning" %}
Refer to the [Activate Rules](activate-rules.md) section to create multiple **`Quality Profiles`** with appropriate rules based on the requirement.
{% endhint %}

### In Server:

1. Select the project which requires a different **`Quality Profile`** than the default one.
2.  Navigate to **`Administration`** -> **`Quality Profiles`** and choose the appropriate quality profile required by the project based on the language.<br>

    <figure><img src="../../../../.gitbook/assets/switch_quality_profile_server.png" alt=""><figcaption></figcaption></figure>
3. The subsequent analysis of the project will use the selected quality profile.

### In Anypoint Studio Plugin:

1. Navigate to **`Window`** -> **`Preferences`** -> **`IZ Preferences`**.
2.  Click on **`Sync Metadata`** and choose the appropriate quality profile.<br>

    <figure><img src="../../../../.gitbook/assets/switch_quality_profile_studio.png" alt=""><figcaption></figcaption></figure>
3. Click on **`Apply and Close`**

### See Also

* For creating custom rules - [Custom Rules](custom-rules.md)
* For Deactivating custom rules - [Deactivate Rules](deactivate-rules.md)

***

[SonarQube™](https://www.sonarqube.org) is a trademark belonging to SonarSource SA. For further information, please visit [www.sonarqube.org](https://www.sonarqube.org).
