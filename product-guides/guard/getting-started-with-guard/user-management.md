# User Management

## User Management

AutoRABIT’s Guard provides flexible role-based access control to ensure security and efficiency when managing Salesforce orgs and users. This article outlines the available roles, their permissions, and the actions they can perform.

### Roles Overview

AutoRABIT Guard supports these roles:

1. **Tenant Manager**
   1. Can use everything in Guard and CodeScan 2.0 (if enabled).
   2. Manages user access and permissions for the workspace.
   3. Is the only role that can use [Feature Controls](feature-controls.md) and Support Login Access.
2. **Guard Admin**
   1. Can use and configure Guard features, including Salesforce orgs, policies, Notification Groups and API keys. Cannot use Feature Controls or Support Login Access.
   2. Can see and manage notification users only, not other users.
3. **Guard User**
   1. Has limited access, primarily focused on using Guard’s features without altering settings and configurations.
   2. Cannot manage other users or delete Salesforce orgs.
4. **Notification user**
   1. Receives Guard notifications and can open the notification detail page for notifications sent to them.
   2. Cannot see or use any other part of Guard. See [Notification Center](../features/notification-center.md) for what they see.

Where our Guard guides say "Admins", they mean both Tenant Managers and Guard Admins. Where only one of these roles can do something, the guide names that role.

### Access Levels & Permissions

| **Action**                                                       | **Tenant Manager** | **Guard Admin**         | **Guard User** | **Notification user** |
| ---------------------------------------------------------------- | ------------------ | ----------------------- | -------------- | --------------------- |
| Register and Edit Salesforce Orgs                                | ✅                  | ✅                       | ❌              | ❌                     |
| Delete Salesforce Orgs                                           | ✅                  | ✅                       | ❌              | ❌                     |
| Create Users                                                     | ✅                  | Notification users only | ❌              | ❌                     |
| Activate / Deactivate Users                                      | ✅                  | Notification users only | ❌              | ❌                     |
| Unblock Users                                                    | ✅                  | ❌                       | ❌              | ❌                     |
| Delete Users                                                     | ✅                  | Notification users only | ❌              | ❌                     |
| Change a Tenant Manager's role                                   | ✅                  | ❌                       | ❌              | ❌                     |
| View a user's change history and login audit                     | ✅                  | ❌                       | ❌              | ❌                     |
| Use Feature Controls                                             | ✅                  | ❌                       | ❌              | ❌                     |
| Use Support Login Access                                         | ✅                  | ❌                       | ❌              | ❌                     |
| View Guard features (analysis and results)                       | ✅                  | ✅                       | ✅              | ❌                     |
| Manage and configure Guard features (run scans, receive exports) | ✅                  | ✅                       | ❌              | ❌                     |
| View notification details for notifications sent to them         | ✅                  | ✅                       | ✅              | ✅                     |

### Notification users

Create notification users for people who need Guard notifications but should not have access to the rest of Guard.

#### Create a notification user

1. Open User Management.
2. Create a new user in the usual way.
3. Choose the Notification user role.
4. Save.

The user now appears in policy recipient lists alongside Guard users and Notification Groups.

#### Add notification users in bulk

Tenant Managers and Guard Admins can add many notification users at once by uploading a CSV file in User Management. Names in the file must follow the rules given in the Create User form. Rows that do not meet them are rejected.

### Blocked and Deactivated Users

#### When a User is Blocked

* Typical Scenarios:
  * Suspicious activity detected on the account.
  * Security breach or compromised credentials.
  * Temporary restriction.
* Impact:
  * The user is temporarily prevented from accessing Guard.
  * Their account remains active in the system and can be unblocked later.
* Tenant Manager Actions:
  * Review the reason for blocking.
  * If safe, unblock the user in User Management to restore access.

#### When a User is Deactivated

* Typical Scenarios:
  * Employee leaves the organization.
  * Team members no longer need access.
  * Role change makes Guard access unnecessary.
* Impact:
  * The user is permanently removed from active use of Guard.
  * Their access cannot be restored unless reactivated by a Tenant Manager. Guard Admins can reactivate notification users only.
* Tenant Manager Actions:
  * If needed again, reactivate the user instead of creating a new account.
  * Otherwise, keep the account deactivated for compliance and auditing.

#### Quick Reference

| **Action** | **Use Case**                               | **Tenant Manager Can…**    |
| ---------- | ------------------------------------------ | -------------------------- |
| Block      | Temporary suspension (e.g., security risk) | Unblock to restore access  |
| Deactivate | Long-term or permanent removal             | Reactivate if needed later |

### Example Scenarios

* Scenario 1: Adding a New Salesforce Org
  * A Tenant Manager or Guard Admin logs in, registers the org, and assigns access to specific users.
  * Standard Guard Users can then interact with that org but cannot register or delete it.
* Scenario 2: Managing a Team Member
  * If a user leaves the team, a Tenant Manager can deactivate or delete their Guard account.
  * Standard Guard Users have no visibility into these actions.
* Scenario 3: Keeping an app owner informed
  * A Tenant Manager or Guard Admin creates a notification user for the owner of a key integration and adds them to a Change Monitoring Policy.
  * The owner receives an email when the policy fires and opens the detail page from the View details link, without having access to the rest of Guard.
