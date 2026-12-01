# Release Notes 26.1.4 Eagle 11.0

**Release date:** 30 November 2026

## Summary

CodeScan Self-hosted 26.1.4 is comprised of the following components:

* 0 New Features
* 1 Application Enhancement
* 0 New Rules
* 0 Rule Enhancements
* 0 Rule Deprecations
* 0 Fixes

Component details are listed in their corresponding sections within this document.

## Application Enhancements

### 1. Salesforce OAuth Client Credentials Authentication for the On-Premise Connector

The on-premise connector now supports authenticating to Salesforce using the OAuth Client Credentials flow, replacing the legacy SOAP `login()` username/password method.

Salesforce is retiring the SOAP `login()` call. New SOAP `login()` calls are already blocked on API v65.0 and above (Winter '26), and the call will be switched off for all API versions in the Summer '27 release (1 June 2027). Any CodeScan self-hosted instance still authenticating with a username and password will be unable to connect to Salesforce after that date.

Impact on Existing Customers

* No immediate action required. Existing `salesforce.username` / `salesforce.password` configurations continue to work exactly as before.
* Instances still using username/password authentication now log a deprecation warning advising migration to a Connected App or OAuth file.
* Customers should plan to migrate ahead of the 1 June 2027 Salesforce deadline.

{% hint style="info" %}
See the migration guide below for step-by-step instructions.
{% endhint %}

***

## Migration Guide: Moving Salesforce Authentication to an ECA

### Why This Is Changing

Salesforce is retiring the SOAP `login()` call that CodeScan has traditionally used to authenticate. New SOAP `login()` calls are already blocked on API v65.0 and above (Winter '26), and Salesforce will switch the call off for all API versions in the Summer '27 release (1 June 2027).

After that date, any instance still authenticating with a username and password will be unable to connect to Salesforce.

### What Replaces It

An External Client App in your Salesforce org issues a secure token instead. You stay in control of the app, the permissions, and the user it runs as — and there is no password or security token to rotate.

If you already have an External Client App (ECA) that you use to connect to your Salesforce org, you can reuse its Consumer Key and Consumer Secret — there is no need to create a new one.

### Who Needs to Do This

Anyone whose CodeScan analysis currently sets `salesforce.username` and `salesforce.password` — that is, anyone using CodeScan to run Apex unit tests and collect code coverage.&#x20;

If you do not use those settings, no action is needed.

### Before You Start

| Prerequisite            | Comment                                                                                                                                                                                                                                                                                                                                                            |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 26.1.4+ (Self-Hosted)   | Earlier versions do not support the new method. Check with your administrator before starting.                                                                                                                                                                                                                                                                     |
| Your existing ECA       | You will need the Consumer Key and Consumer Secret. If you do not have an app yet, see <a href="vscode-file://vscode-app/c:/Users/YanaBabanska/AppData/Local/Programs/cursor/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html#creating-a-new-connected-app-optional" target="_blank">Creating a New Connected App</a> at the end of this guide. |
| Salesforce admin access | Editing app policies requires the _Customize Application_ permission.                                                                                                                                                                                                                                                                                              |

### Step 1 — Verify the Run As User

{% hint style="info" %}
This is the most common cause of failure.
{% endhint %}

Your ECA must have a Run As user configured for the Client Credentials flow.

1. In Salesforce, go to **Setup** → **App Manager**, find your app, and choose Manage from the dropdown.
2. Click **Edit Policies.**
3. Under **Client Credentials Flow**, confirm that **Run As** is set to an appropriate user. This user needs permission to run Apex tests and read test and coverage results — the same access your current `salesforce.username` has.
4. If **Run As** is not set, **select the user** and click **Save**.

Also confirm that **Enable Client Credentials Flow** is ticked on the app. Without these, CodeScan's connection is rejected with:

`no client credentials user enabled`

### Step 2 — Locate Your Consumer Key and Secret

1. In App Manager, open your app and click Manage Consumer Details.
2. Salesforce will ask you to verify your identity, then show:
   * Consumer Key — you will use this as `salesforce.clientId`
   * Consumer Secret — you will use this as `salesforce.clientSecret`

If you already have these values stored from your existing integration, you can reuse them directly.

{% hint style="info" %}
Treat the Consumer Secret like a password. See the section below on <a href="vscode-file://vscode-app/c:/Users/YanaBabanska/AppData/Local/Programs/cursor/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html#keeping-the-secret-out-of-your-repository" target="_blank">keeping it out of your repository</a>.
{% endhint %}

### Step 3 — Copy Your My Domain URL

1. Go to **Setup** → **My Domain** and copy the Current My Domain URL.

It would look like: https://mycompany.my.salesforce.com.

You can also check it from your browser's address bar while logged in to the org.

{% hint style="info" %}
Important: This must be your org's own My Domain address. The generic `login.salesforce.com` and `test.salesforce.com` addresses do not work with the Client Credentials flow.
{% endhint %}

### Step 4 — Update Your Project Configuration

In your project's `sonar-project.properties` file, replace the username and password settings with the three new ones:

Remove/comment out:

`salesforce.username=your-username@example.com`

`salesforce.password=your-password-and-token`

Add:

`salesforce.myDomain=CUSTOM_URL`

`salesforce.clientId=<consumer key from step 2>`

`salesforce.clientSecret=<consumer secret from step 2>`

{% hint style="info" %}
**CUSTOM\_URL** refers to your Production or Sandbox Salesforce URL.
{% endhint %}

### Step 5 — Verify the Migration

Run your analysis as normal, then confirm all three of the following:

| What to check | Expected outcome                                                                                                                                                       |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Analysis log  | The line: `Salesforce authentication: OAuth client credentials`. If it instead names a user, the old method is still being used — see the troubleshooting table below. |
| Your project  | Coverage and Unit Tests show figures rather than a dash, as they did before.                                                                                           |
| Salesforce    | Setup → Identity → Login History shows a recent entry for your Run As user, attributed to your Connected App.                                                          |

### Keeping the Secret Out of Your Repository

Because `sonar-project.properties` normally lives in the repository being analysed, we recommend supplying the secret from your build system instead of committing it. Most CI tools let you store it as a protected variable and pass it on the command line:

`sonar-scanner -Dsalesforce.clientSecret=$CODESCAN_SF_SECRET`

Command-line values override the file, so you can leave `salesforce.clientSecret` out of the file entirely.

### Troubleshooting guidance

| Error message                                                        | Possible reason/Next steps                                                                                                                                                                                                                                                                              |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `no client credentials user enabled`                                 | No Run As user is set on the Connected App. Return to <a href="vscode-file://vscode-app/c:/Users/YanaBabanska/AppData/Local/Programs/cursor/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html#step-1--verify-the-run-as-user" target="_blank">Step 1</a>.                             |
| `client_credentials grant type not enabled`                          | _Enable Client Credentials Flow_ is not ticked on your app. Edit the app in App Manager and enable it.                                                                                                                                                                                                  |
| `invalid_client_id` or `invalid_client`                              | The Consumer Key or Consumer Secret is wrong. Copy them again from Manage Consumer Details. Note that Salesforce can take a few minutes to activate changes.                                                                                                                                            |
| `invalid_grant` with `login.salesforce.com` or `test.salesforce.com` | You have used a generic login endpoint. Use your org's own My Domain address — <a href="vscode-file://vscode-app/c:/Users/YanaBabanska/AppData/Local/Programs/cursor/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html#step-3--copy-your-my-domain-url" target="_blank">Step 3</a>.   |
| `Unexpected characters after the domain`                             | Remove anything after the domain name. The setting should end at `.my.salesforce.com`.                                                                                                                                                                                                                  |
| `Connection refused` or `UnknownHostException`                       | CodeScan could not reach the address at all. Check the My Domain URL is spelled correctly and that your build server can reach Salesforce — a proxy or firewall rule may be blocking it.                                                                                                                |
| `Falling back to username/password authentication`                   | One of the three new settings is missing or empty, so CodeScan fell back to the old method. Check all three are present and spelled correctly.                                                                                                                                                          |
| No Salesforce messages at all, and coverage is missing               | The test runner was skipped before it tried to connect. See <a href="vscode-file://vscode-app/c:/Users/YanaBabanska/AppData/Local/Programs/cursor/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html#when-to-turn-on-debug-logging" target="_blank">When to Turn On Debug Logging</a>. |
| Everything succeeds but coverage and test figures are still missing  | Check that the Run As user has permission to run Apex tests and read test and coverage results. A user that can sign in but cannot read results produces exactly this symptom.                                                                                                                          |
| Your new settings appear to be ignored entirely                      | If a file named `StoredCredential` exists in a `.oauth` folder where you run the scanner, it takes priority over these settings. Delete it and run again.                                                                                                                                               |

### Known Exception

These steps cover analysing Salesforce source that you check out from version control, which is how most customers run CodeScan.

If instead you use the supplied Ant task to download metadata directly from your org as part of the analysis, that step is not yet covered by this change. Keep your existing `salesforce.username` and `salesforce.password` settings for that workflow, and please contact CodeScan support so we can advise you before the June 2027 deadline.

### Creating a New ECA (Optional)

If you do not yet have a Connected App or ECA, follow these steps to create one:

[Set Up External Client Apps](https://developer.salesforce.com/docs/platform/accsdk/guide/acc-sdk-setup-auth-external.html)

Then continue from <a href="vscode-file://vscode-app/c:/Users/YanaBabanska/AppData/Local/Programs/cursor/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html#step-1--verify-the-run-as-user" target="_blank">Step 1</a> above.

### Need Help?

Contact AutoRABIT CodeScan support with your analysis log and the name of the ECA you used.

{% hint style="info" %}
Please do not include your Consumer Secret in support communications.
{% endhint %}
