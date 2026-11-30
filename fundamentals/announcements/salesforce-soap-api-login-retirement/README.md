# Salesforce SOAP API Login Retirement

## Salesforce SOAP API Login Retirement: What AutoRABIT Customers Need to Know

**Published: November 30, 2026**

Salesforce is introducing new authentication security requirements beginning December 1, 2026, as part of the phased retirement of SOAP API login().

AutoRABIT is actively addressing these changes across its product portfolio to maintain compatibility with Salesforce and minimize disruption to customers.

Customers already using supported OAuth authentication methods are not impacted by the December 1 requirement. Customers using legacy authentication should review the guidance below to determine whether action is required.

### Salesforce Enforcement Timeline

| Date              | Salesforce Change                                                                                                        |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------ |
| December 1, 2026  | Use Any API Auth permission required for users authenticating through SOAP API login().                                  |
| December 15, 2026 | Additional security token requirements and disablement of unused SOAP API login() functionality in sandbox environments. |
| January 31, 2027  | Corresponding security requirements enforced in production environments.                                                 |
| Summer ’27        | Full retirement of SOAP API login() across all API versions.                                                             |

For additional information, refer to Salesforce's official announcement: [Platform SOAP API login() Retirement & New Security Requirements](https://help.salesforce.com/s/articleView?id=005132110\&type=1).

### AutoRABIT Product Impact at a Glance

| Product                    | Impact                                              | Customer Action                    |
| -------------------------- | --------------------------------------------------- | ---------------------------------- |
| ARM – SaaS and On-Premises | Standard authentication                             | Required for affected connections  |
| CodeScan – Shared Cloud    | None                                                | None                               |
| CodeScan – Dedicated Cloud | Version dependent                                   | Validate release version           |
| CodeScan – Self-Hosted     | Legacy authentication for Apex unit test analysis   | Upgrade and migrate authentication |
| Vault                      | Editing existing orgs using Standard authentication | Targeted communication             |
| Guard                      | None                                                | None                               |

### Product-Specific Guidance

#### ARM – SaaS and On-Premises

Customers using OAuth or OAuth via External Client Apps (ECA) are not impacted.

Customers with Salesforce orgs registered using the Standard access type must complete one of the following actions by December 1:

* **Recommended:** Re-register affected Salesforce orgs using OAuth via ECA. No upgrade is required on current supported ARM versions.
* **Temporary alternative:** Assign the _Use Any API Auth_ permission to the Salesforce integration user.

Customers remaining on Standard authentication must also ensure their security token configuration meets Salesforce's upcoming requirements where applicable.

**Related documentation:**

* [Registering Your Salesforce Org](https://knowledgebase.autorabit.com/product-guides/arm/registration/salesforce-org)
* [Reauthenticating Your Salesforce Org](https://knowledgebase.autorabit.com/product-guides/arm/registration/salesforce-org/salesforce-org-re-authentication)

#### CodeScan

**Cloud**

Customer Salesforce connections already utilize OAuth. All remaining internal dependencies on SOAP API login() were removed in version 26.0.22, released October 14, 2026.

No customer configuration changes are required. Dedicated customers should ensure they are running version 26.0.22 or later.

**Self-Hosted**

Customers using username and password authentication for Apex unit test analysis will need to upgrade to the upcoming CodeScan release and transition to OAuth.

Until this transition is completed, code analysis will continue to run, but Apex unit test results and code coverage information may be omitted.

Additional authentication migration guidance will be provided with the release.

**Related documentation:**

* [Installing CodeScan Self-Hosted](https://knowledgebase.autorabit.com/product-guides/codescan/system-requirements-and-installation/installing-codescan-self-hosted)
* [CodeScan Self-Hosted Release Notes](https://knowledgebase.autorabit.com/release-notes/release-notes/codescan-release-notes/on-premise-releases)

#### Vault

The impact is limited to editing existing Salesforce org connections that use Standard authentication. New Salesforce org connections are unaffected.

AutoRABIT will contact identified affected SaaS customers directly to coordinate any necessary actions.

#### Guard

No impact or customer action is required. All released versions of Guard utilize OAuth authentication and do not rely on SOAP API login().

### Looking Ahead: Transition to External Client Apps

As part of our continued alignment with Salesforce's authentication standards, AutoRABIT is targeting early 2027 for the retirement of legacy Connected Apps support.

Customers still using legacy Connected Apps will need to migrate to External Client Apps or another supported authentication method.

This is separate from the December 1 SOAP API login() enforcement.

AutoRABIT strongly recommends transitioning to External Client Apps where supported to minimize future authentication-related disruptions.

### Need Assistance?

If you have questions regarding these changes, your current authentication configuration or required upgrades, please contact [AutoRABIT Technical Support](https://support.autorabit.com).

This article will be updated as additional release and migration guidance becomes available.
