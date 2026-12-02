---
description: >-
  What to check and change when you try out your new IZ Suite >=26.4.2 instance
  next to your current one.
---

# Moving to the New Instance

## Moving to the New Instance

IZ Suite >=26.4.2 bring a new user interface and many new features. To make the move easy, AutoRABIT gives every existing customer on IZ Suite 26.4.1 or earlier a **new instance** that runs the latest release with a copy of your own data. Your current instance keeps running unchanged, so you can try the new one at your own pace and tell us about anything that does not work as you expect.

The new instances also has a new address. IZ Suite is moving from `*.integralzone.com` to `*.autorabit.com`: The new address is the one you keep using after the move.

{% hint style="info" %}
Your data was copied on the date AutoRABIT gave you. Anything you change in your current instance after that date (new users, rules, schedules, scans) is not copied to the new one, and the other way round.&#x20;

When you are happy with the new version, AutoRABIT takes a final copy of your current instance's data and upgrades it to the new version. Your new instance then starts from your latest data, so nothing you did in the meantime is lost.
{% endhint %}

### Before You Start

Most settings that name your IZ Suite address have to be updated for the new address. Use this checklist, and the sections below for details.

| Area                                  | What to do                                                                                                                                            |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Bookmarks and links                   | Use the new address, for example `https://customer.autorabit.com`.                                                                                    |
| Server address                        | Check **Administration** → **Setup** → **Set the address people use to reach this server**. Invitation, password-reset and pull-request links use it. |
| Single sign-on                        | Add the new redirect URL to each sign-in app (Microsoft Entra ID, MuleSoft Anypoint, Google).                                                         |
| Source repositories                   | Add the new callback URL to your Bitbucket or GitHub OAuth app, and add the new webhook URL to your repositories.                                     |
| Command-line scanner and Maven plugin | Use version 26.4.3 and the new address in your pipelines.                                                                                             |
| VS Code and Anypoint Studio           | Update to 26.4.3 and connect to the new address.                                                                                                      |
| Network access                        | Allow the new address and `https://artifacts.integralzone.com` through your firewall and proxy.                                                       |
| Duplicate work                        | Decide which instance runs schedules during the trial.                                                                                                |

### Sign-In and Single Sign-On

Sign in with the same email address and password as on your current instance. People who sign in with single sign-on need the new redirect URL registered with your identity provider first, or the provider refuses the sign-in.

1. On the new instance, open **Administration** → **Setup** → **Let people sign in with single sign-on**. Each sign-in app shows its redirect URL, built from the new address.
2. In your identity provider, **add** that redirect URL to the existing app registration:
   * **Microsoft Entra ID**: the app registration → **Authentication** → **Redirect URIs** (type **Web**).
   * **MuleSoft Anypoint**: the connected app → **Redirect URIs**.
   * **Google**: the OAuth client → **Authorized redirect URIs**.
3. Sign in on the new instance with the single sign-on button to check it.

{% hint style="success" %}
Add the new redirect URL next to the old one instead of replacing it. Both instances then keep working during the trial. Remove the old URL after the move.
{% endhint %}

### Source Repositories

Repository sign-in and pull-request scanning use URLs that contain your IZ Suite address.

* **OAuth app**: open **Administration** → **Setup** → **Connect your source repositories** on the new instance and copy the callback URL it shows (it ends in `/oauth/bitbucket/callback` or `/oauth/github/callback`). Bitbucket allows one callback URL per OAuth consumer and GitHub one per OAuth app, so register a **separate** OAuth consumer or app for the new instance and enter its key and secret there. Then connect your repositories again.

{% hint style="warning" %}
Do not reuse the current instance's OAuth consumer or app on the new instance. When both instances share one sign-in, one of them can stop reaching your repositories.
{% endhint %}

### IDE Extensions

* Update the **VS Code extension** and the **Anypoint Studio plugin** to **26.4.3**.
* In the connection settings, change the **Server URL** (VS Code) or **Service URL** (Anypoint Studio) to the new address, save, and run **Sync Metadata**.
* Your security token and IDE key were copied with your data. If either is refused, create a new one under **Administration** → **My Account** on the new instance.
* Like the scanner, the extensions download the scan engine from `https://artifacts.integralzone.com`.



### Avoid Doing the Same Work Twice

Your schedules, notification subscriptions and webhooks were copied with your data, so both instances can run the same work:

* **Schedules**: both instances can scan the same platforms and repositories. During the trial, pause the schedules you do not need on one of them under **Administration** → **Schedules**.
* **Notifications**: people can receive the same email, Slack or in-app updates from both instances. Review **Operations** → **Notifications**.



### Other Things to Update

* **MCP integration**: change the server address in your AI assistant's MCP configuration. **Administration** → **Global Settings** → **MCP integration** on the new instance shows the configuration with the new address.
* **Links in documents and tickets**: links to your current instance keep working while it runs, but they open the current instance, not the new one.

### Tell Us What You Find

Use the new instance for your day-to-day work during the trial. If something looks different from what you expect, or does not work, contact AutoRABIT support with the page, what you did and what you saw. We will plan the final move with you once you are comfortable with the new instance.
