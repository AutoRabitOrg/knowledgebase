# Cloud Release Notes 26.0

<figure><img src="../../../../.gitbook/assets/CodeScan_1920x1080.png" alt=""><figcaption></figcaption></figure>

{% @mailchimp/mailchimpSubscribe cta="Sign up to receive CodeScan updates!" listId="a085e26e7e" %}

## CodeScan Release Notes 26.0.27

**Release Date:** 20 December 2026

#### Summary

CodeScan 26.0.27 is comprised of the following components:

* **3** New Features
* **2** Application Enhancements
* **0** New Rules
* **0** Rule Enhancements
* **0** Rule Deprecations
* **1** Fix

Component details are listed in their corresponding sections within this document.

### New Features

##### 1. Slack Integration for Analysis Failures and Quality Gate Results

Organization administrators can connect a Slack workspace and route CodeScan analysis notifications to Slack channels, so teams can monitor results without signing in to CodeScan.

**Behavior**

* A new **Slack Integration** page is available under Organization Administration.
* Administrators connect the AutoRABIT Slack App, see the workspace connection status, and can reconnect or disconnect as needed.
* Channels can be added with a project scope of **All Projects** or one specific project. Multiple channels can be configured in the same organization.
* Notifications are sent for **analysis failures** and **quality gate results** (Passed or Failed), for both branch and pull request analyses. Both notification types are always on.
* Each message includes the project name, branch or pull request, analysis or quality gate status, analysis time, and a link to the results in CodeScan.
* CodeScan joins a selected public channel automatically when the configuration is saved. Private channels must have the app invited first.
* Existing email notifications and ALM status checks are unchanged.

For more details, please refer to [Slack Integration: User Guide](https://knowledgebase.autorabit.com/product-guides/codescan/ai-interfaces/slack-integration-user-guide).

##### 2. CodeScan Starter Set Quality Profiles

New built-in **CodeScan Starter Set** quality profiles are available for supported languages. They are designed for high security coverage with low noise, so new teams can start with immediately actionable findings and expand rule coverage later.

**Profiles**

* **CodeScan Starter Set:** Apex, Visualforce, Salesforce Metadata, JavaScript, TypeScript, CSS, and Web/HTML
* **CodeScan nCino Starter Set:** Apex and Salesforce Metadata

**Behavior**

* The profiles are additive. Existing built-in profiles are not modified, replaced, or removed.
* Assigned project profiles are unchanged by this release.
* Each Starter Set profile can be selected for a project, or copied into a custom derived profile.

##### 3. Retain Fixed Issues for Historical Reporting

Organizations can retain **Fixed** issues beyond the standard 30-day period, including issues from deleted branches and pull requests, and export that history for reporting.

**Organization Setting**

* A new **Retain Fixed Issues** toggle is available under Administration → Organization Settings. It is **off by default**.
* When enabled, Fixed issues are kept with no expiry until the associated project is deleted. History is captured from both manual status changes and background tasks.
* When disabled, newly Fixed issues follow the standard 30-day retention. Records already retained stay available in the UI and CSV export until the project is deleted.
* Deleting a project permanently removes its retained historical issue records.

**CSV Issues Export**

* **More → CSV Issues Export** now includes an **Issue Data** selector:
  * **Existing Issues:** current issue records (default; existing export flow unchanged)
  * **Deleted Fixed on PR/Branch:** current Fixed issues plus retained Fixed records after branch or pull request deletion, or after the standard retention period
* For historical Fixed exports, users choose a target branch and an export scope: selected branch only, selected branch plus related branches and PRs, custom selection, or the entire project.
* The export includes a Branch column. Duplicate records are not produced when live and retained data are combined.
* Large whole-project exports download as **one CSV per branch**, with a message before the download starts. Duplicate branch names are numbered (`release_1.csv`, `release_2.csv`). Smaller exports still download as a single file.

### Application Enhancements

##### 1. Quality Profile Detail Page Lists Associated Projects

The Quality Profile detail page now lists the projects that use the profile, including both explicitly assigned projects and those using it as the default. Previously, default profiles showed only a static message and no project list.

##### 2. IP Allowlist Warning for External Integrations

The IP Allowlist page now warns that CI pipelines, release tools such as Copado, and IDE plugins are blocked unless their public IP addresses are on the list. The wording changes depending on whether the allowlist is currently off or on.

Internal AutoRABIT ARM calls remain allowed when the allowlist is enabled.

### Fixes

##### 1. Password Manager Support on the Login Page

Fixed an issue where password managers, including JumpCloud Password Manager, did not appear on the login page. Credentials can now be filled as expected.

***

## CodeScan Release Notes 26.0.26

**Release Date:** 06 December 2026

### Summary

CodeScan 26.0.26 is comprised of the following components:

* **3** New Features
* **2** Application Enhancements
* **43** New Rules
* **1** Rule Enhancement
* **0** Rule Deprecations
* **4** Fixes

Component details are listed in their corresponding sections within this document.

### New Features

##### 1. Organization IP Allowlist

Introduced an IP Allowlist capability that lets organization administrators restrict access to CodeScan to approved IP addresses only. When enabled, all connections from outside the allowed ranges are blocked — including web logins, Personal Access Tokens, analysis tokens, CI pipelines, scanners, IDE plugins, and MCP integrations.

**Key Capabilities**

* A new **IP Allowlist** page under Organization Administration allows admins to add, edit, and delete up to 10 IP ranges in CIDR notation.
* An **Enable IP Allowlist** switch activates enforcement. The switch cannot be turned on while the list is empty.
* An **Apply to organization administrators** checkbox optionally includes admins in the restriction. When enabled, a lockout warning is displayed. The admin's current IP address is shown with an "In the list" / "Not in the list" indicator.
* Blocked web users see a clear "Access blocked by IP allowlist" page.
* Git provider webhooks and OAuth callbacks (GitHub, Bitbucket, GitLab, Azure DevOps) are **not** blocked — pull request analysis continues to work.
* Internal AutoRABIT ARM integration calls are automatically whitelisted and are unaffected by the allowlist.

##### 2. Organization Personal Access Token Management

Organization administrators can now view and revoke Personal Access Tokens (PATs) for all users in their organization from a new management screen in Organization Administration.

**Key Capabilities**

* Lists all tokens across the organization, including tokens created from the CodeScan UI and IDE plugins, and tokens with no expiration.
* Each token displays the user, creation time, and expiration date (when set).
* Admins can revoke any token in their organization, including tokens older than 30 days and tokens with no expiration.
* An admin cannot see or revoke tokens belonging to another organization.
* Non-admin users can still only view and revoke their own tokens.

##### 3. Resolution Proliferation Across Branches

Introduced automatic propagation of issue markings (Exception, Accepted, False Positive) across all branches within a project. When a user marks an issue on one branch, CodeScan automatically applies the same marking to matching issues on every other branch in the same project.

**Behavior**

* Controlled by a new project-level setting: **Proliferate Issue Markings Across Branches** (disabled by default).
* Matching is based on **File, Line, Rule, and Message** — all four must match exactly.
* The same status and timestamp are applied to matched issues. For Exception markings, the expiry date is also propagated.
* Branches with no matching issue are unaffected.
* When the setting is off, marking behavior remains scoped to the single branch only (existing behavior unchanged).
* Proliferated markings are visible and auditable in each affected branch's issue history.

### Application Enhancements

##### 1. Resolution Transfer — Confirmation Alert for Main Branch Destination

Added a confirmation alert when a user selects the **main or reference branch** as the destination in Resolution Transfer. The alert warns that the transfer will update resolutions of matching issues on the main branch and asks the user to confirm before proceeding.

**Behavior**

* Displayed whenever the main branch is selected as the destination, for both same-project and cross-project transfers.
* **Proceed** retains the selection and continues configuration. **Cancel** clears the destination branch selection.
* The alert does not appear when a non-main branch is selected.

##### 2. Salesforce Analysis — Graceful Handling of Unsupported Metadata Types

The analysis now gracefully skips unsupported metadata types with a warning and continues with the remaining types.

Previously, the analysis reported the failure as a login error, which was misleading. Genuine login failures (expired token, revoked access) continue to be reported accurately.

### New Rules

##### 1. JavaScript Security Rules

Added **43 new JavaScript security rules**, expanding CodeScan's JavaScript vulnerability detection.

| Rule Name                                       | Rule Key                                |
| ----------------------------------------------- | --------------------------------------- |
| Indirectly Uncontrolled Command Line            | `cs-js:indirect-command-line-injection` |
| Failure to Abandon Existing Session             | `cs-js:session-fixation`                |
| System-Level Prompt Injection                   | `cs-js:system-prompt-injection`         |
| Clear-Text Logging of Sensitive Information     | `cs-js:clear-text-logging`              |
| Sensitive Information Stored in Build Artifacts | `cs-js:build-artifact-leak`             |

| Rule Name                                          | Rule Key                                      |
| -------------------------------------------------- | --------------------------------------------- |
| CORS Misconfiguration Allowing Credential Transfer | `cs-js:cors-misconfiguration-for-credentials` |
| Loop Boundary Injection                            | `cs-js:loop-bound-injection`                  |
| Absence of Rate Limiting                           | `cs-js:missing-rate-limiting`                 |
| Resource Exhaustion Vulnerability                  | `cs-js:resource-exhaustion`                   |
| Polynomial Regular Expression on Uncontrolled Data | `cs-js:polynomial-redos`                      |

| Rule Name                                           | Rule Key                                               |
| --------------------------------------------------- | ------------------------------------------------------ |
| Sensitive File Download over an Insecure Connection | `cs-js:insecure-download`                              |
| Resources Exhaustion from Deep Object Traversal     | `cs-js:resource-exhaustion-from-deep-object-traversal` |
| Server Crash                                        | `cs-js:server-crash`                                   |
| Unvalidated Dynamic Method Call                     | `cs-js:unvalidated-dynamic-method-call`                |
| XML Internal Entity Expansion                       | `cs-js:xml-bomb`                                       |
| Use of Externally-Controlled Format String          | `cs-js:tainted-format-string`                          |
| Sensitive Data Read from GET Request                | `cs-js:sensitive-get-query`                            |
| Stored Cross-Site Scripting                         | `cs-js:stored-xss`                                     |
| Shell Command Built from Environment Values         | `cs-js:shell-command-injection-from-environment`       |
| Improper Code Sanitization                          | `cs-js:bad-code-sanitization`                          |
| Client-Side URL Redirect                            | `cs-js:client-side-unvalidated-url-redirection`        |
| Unsafe HTML Constructed from Library Input          | `cs-js:html-constructed-from-input`                    |
| Incomplete HTML Attribute Sanitization              | `cs-js:incomplete-html-attribute-sanitization`         |
| Prototype-Polluting Merge Call                      | `cs-js:prototype-pollution`                            |
| Prototype-Polluting Function                        | `cs-js:prototype-pollution-utility`                    |
| Unsafe Expansion of Self-Closing HTML Tag           | `cs-js:unsafe-html-expansion`                          |
| Clear-Text Storage of Sensitive Information         | `cs-js:clear-text-storage-of-sensitive-data`           |

| Rule Name                                             | Rule Key                                  |
| ----------------------------------------------------- | ----------------------------------------- |
| Unsafe jQuery Plugin                                  | `cs-js:unsafe-jquery-plugin`              |
| Exception Text Reinterpreted as HTML                  | `cs-js:xss-through-exception`             |
| Information Exposure Through a Stack Trace            | `cs-js:stack-trace-exposure`              |
| Sensitive Server Cookie Exposed to the Client         | `cs-js:client-exposed-cookie`             |
| User-Controlled Bypass of Security Check              | `cs-js:user-controlled-bypass`            |
| Potential File System Race Condition                  | `cs-js:file-system-race`                  |
| Remote Property Injection                             | `cs-js:remote-property-injection`         |
| File Data in Outbound Network Request                 | `cs-js:file-access-to-http`               |
| Network Data Written to File                          | `cs-js:http-to-file-access`               |
| Log Injection                                         | `cs-js:log-injection`                     |
| Unsafe Code Constructed from Library Input            | `cs-js:unsafe-code-construction`          |
| Client-Side Request Forgery                           | `cs-js:client-side-request-forgery`       |
| Sensitive Cookie Without SameSite Restrictions        | `cs-js:samesite-none-cookie`              |
| Comparison of User-Controlled Data of Different Kinds | `cs-js:different-kinds-comparison-bypass` |
| Untrusted Data Passed to External API                 | `cs-js:untrusted-data-to-external-api`    |
| User Prompt Injection                                 | `cs-js:user-prompt-injection`             |

**Outcome**

* Provides comprehensive JavaScript security analysis covering injection, XSS, SSRF, session management, prototype pollution, sensitive data exposure, resource exhaustion, and other OWASP categories.
* All 43 rules include CVSS scoring for consistent vulnerability prioritization.

### Rule Enhancements

##### 1. `sfmeta:FlowNullHandler` — Accept "Is Empty" and "Is Blank" as Valid Null Checks

Enhanced the Flow Null Handler rule to recognize **Is Empty** and **Is Blank** operators — in addition to **Is Null** — as valid null-check conditions for Get Records results in Salesforce Flows.

Previously, the rule only accepted `Is Null` in a Decision element as a valid null check. If a Flow used `Is Empty` or `Is Blank` (which Salesforce now recommends), the rule incorrectly reported a false violation.

### Fixes

##### 1. SAML Authentication — Token Signature Validation Hardening

Strengthened the SAML authentication flow to fully validate identity tokens before granting access. The OAuth callback now verifies the token's cryptographic signature, issuer, audience, and expiration before accepting it. Unsigned or tampered tokens are rejected.

##### 2. AI Code Assistant — API Endpoint Authentication Hardening

Hardened authentication on internal AI CodeFix service callback endpoints. The authentication filter now operates within the Spring Security chain and matches on decoded URL paths, closing a path-encoding bypass. Endpoints are additionally restricted by role, and the fixed file URL is validated against the configured S3 bucket.

##### 3. `sfmeta:FlowNullHandler` — False Positive with Manually Assigned Output Variables

Fixed a false positive where the rule reported a violation even when the output of a Get Records element was stored in a manually assigned variable (via `outputReference`) and that variable was properly null-checked before use. The rule now recognizes the relationship between a Get Records element and its manually assigned output variable.

##### 4. Users API — Missing `sonarQubeLastConnectionDate` for Non-Current Users

Fixed an issue where the `GET /api/v2/users-management/users` endpoint returned the `sonarQubeLastConnectionDate` and `sonarLintLastConnectionDate` fields only for the currently logged-in user, even when the caller had Administer System permission. These fields are now returned for all users as documented.

***

## CodeScan Release Notes 26.0.25

**Release Date:** 22 November 2026

### Summary

CodeScan 26.0.25 is comprised of the following components:

* 0 New Features
* 0 Application Enhancements
* 0 New Rules
* 0 Rule Enhancements
* 0 Rule Deprecations
* 2 Fixes
* 0 Revenue Org Improvements

Component details are listed in their corresponding sections within this document.

### Fixes

**1. Analysis Failure in Azure DevOps Pipelines During JavaScript/Visualforce Scanning**

Resolved an issue where CodeScan analysis failed during the JavaScript and Visualforce analysis phase in Azure DevOps pipelines. The bundled language-analysis engine encountered a runtime compatibility error, causing the scanner process to terminate unexpectedly.

This fix ensures that the language-analysis engine initializes and executes correctly across supported Azure DevOps agent environments.

**2. Analysis Failure in Copado Integration During JavaScript/Visualforce Scanning**

Resolved an issue where CodeScan analysis failed during the Copado–CodeScan integration when scanning Visualforce pages and JavaScript static resources. The language-analysis engine encountered a native library compatibility error on the scanner runtime environment, causing the analysis to fail.

This fix restores reliable analysis execution within the Copado integration and ensures that scan results accurately reflect the actual analysis outcome.

***

## CodeScan Release Notes 26.0.24

**Release Date:** 15 November 2026

### Summary

CodeScan 26.0.24 is comprised of the following components:

* 1 New Feature
* 7 Application Enhancements
* 20 New Rules
* 2 Rule Enhancements
* 0 Rule Deprecations
* 10 Fixes

Component details are listed in their corresponding sections within this document.

### New Features

**1. AI Custom Rules**

Introducing AI Custom Rules: an AI-powered capability that lets users create custom CodeScan rules by describing the desired code pattern in natural language, without writing XPath manually.

Users enter a plain-language description of what they want to detect, and the AI generates the corresponding XPath expression. The generated rule can be reviewed, regenerated, and edited before saving.

{% hint style="info" %}
AI Custom Rules is currently available as a Pilot feature. To learn more or request access, please contact your AutoRABIT Customer Success representative.
{% endhint %}

**How It Works**

1. Navigate to Rules → Custom Rules → open an SF XPath template rule → Create Custom Rule → "Create with AI".
2. Enter a natural language description of the code pattern you want to detect.
3. The AI generates an XPath expression based on your description.
4. Review the generated expression, optionally validate, regenerate, or edit it, then save the rule.

**Example Prompts**

* "Find custom fields that are missing a description or help text"
* "Detect validation rules that contain hardcoded Salesforce record IDs instead of custom labels or custom settings"
* "Find custom objects that don't have any sharing rules defined"

**Current Limitations**

* Rule generation is currently limited to Salesforce metadata (SFMeta XPath) rules.
* AI-generated XPath expressions should be reviewed before activation, as complex patterns may require manual refinement.
* Each generation and regeneration consumes AI credits from the organization's shared AI credit pool.

**Licensing & Configuration**

* Requires an active AI Custom Rules license add-on and an AI credits allocation in the organization's subscription.
* A Root Admin feature flag controls availability across all organizations (disabled by default).
* An organization-level toggle must also be enabled for the feature to be accessible.
* AI credits consumed by custom rule generation are tracked per invocation.

### Application Enhancements

**1. Resolution Transfer for Exception Issues**

Enhanced the Resolution Transfer functionality to support transferring issues marked with an Exception status. Exception is now available as a selectable resolution/status option in the Resolution Transfer UI. When selected, the transfer carries over the exception status and the associated exception date.

**Outcome**

* Enables consistent exception management when transferring issue resolutions across branches or projects.
* Preserves exception date context during resolution transfer.

**2. AI Code Assistant — Expanded Salesforce Security Rule Coverage**

Added AI Code Assistant remediation support for 10 additional Salesforce and Visualforce security rules, enabling AI-assisted fix generation for a broader range of security violations.

Newly supported rules:

| Rule Name                                                  | Rule Key                      |
| ---------------------------------------------------------- | ----------------------------- |
| Field Level Security Vulnerabilities                       | `sf:FieldLevelSecurity`       |
| Class Variable Fields should not have Public Accessibility | `sf:AvoidPublicFields`        |
| Avoid calling System.debug()                               | `sf:SystemDebug`              |
| Avoid Untrusted/Unescaped Variables in DML Query           | `sf:SOQLInjection`            |
| Resource Injection                                         | `sf:ResourceInjection`        |
| URL Redirection to Untrusted Site                          | `sf:OpenRedirect`             |
| Server Side Request Forgery (SSRF)                         | `sf:ServerSideRequestForgery` |
| Unescaped Value Could Cause XSS                            | `vf:UnescapedAttributes`      |
| Unencoded Formulas in Script Tags XSS                      | `vf:UnencodedScript`          |
| URL Parameters should be Escaped/Sanitized                 | `sf:UnescapedSource`          |

**Behavior**

* Each rule uses a tailored AI prompt and source-code snippet size determined during spike analysis to optimize remediation accuracy and minimize AI credit consumption.
* Generated fixes are validated against low-, medium-, and high-complexity code samples.
* Existing AI Code Assistant supported rules continue to function as expected.

**3. AI Code Assistant — Updated `sf:FieldLevelSecurity` Prompt for API 67+**

Updated the AI CodeFix prompt for `sf:FieldLevelSecurity` to correctly handle API 67+ behavior, where `WITH SECURITY_ENFORCED` is no longer valid because user mode applies by default.

**Behavior**

* For API 67+, the AI prompt now removes `WITH SECURITY_ENFORCED` instead of treating it as a valid fix.
* No replacement is added, because user mode applies by default at API 67+.
* FLS fix behavior for API versions below 67 remains unchanged.

**4. AI Custom Rules — Root Admin Feature Flag & Billing Integration**

Introduced a root-level feature flag for AI Custom Rules under Root Administration to control feature availability across organizations.

**Behavior**

* The feature flag is disabled (OFF) by default.
* When disabled, all AI Custom Rules settings, UI options, and API access are hidden and inaccessible.
* When enabled, AI Custom Rules functionality becomes available based on existing permissions and licensing.
* Only Root Administrators can enable or disable the feature flag.
* Disabling the flag does not delete existing AI Custom Rules or configurations.

**5. CVSS Scoring for New JavaScript Rules**

Added standardized CVSS (Common Vulnerability Scoring System) scoring — including Base Score, Temporal Score, Environmental Score, and Vector String — to all new JavaScript security rules introduced in this release.

**Outcome**

* Users can clearly understand the severity, impact, and exploitability of each JavaScript security finding.
* CVSS scores are visible in the rule details view and work with existing CVSS filters.
* Consistently applied across the platform, matching existing rule CVSS behavior.

**6. Suppressed "Exceeded License" Emails for Non-Production Servers**

Stopped the "Exceeded License" notification emails from being generated on non-production server instances.

**Outcome**

* Eliminates noisy and misleading license-exceeded alerts from test, staging, and preview environments.

**7. SonarJS Plugin Updated to 13.6**

Updated the engine that powers JavaScript and TypeScript analysis to version 13.6. No action is needed on your end.

{% hint style="info" %}
Please note that you may notice changes in the issues reported for **JS/TS code** — new issues might be detected, and some of the previously flagged ones no longer appear, as rule accuracy has improved.

Apex, Visualforce, and metadata analysis are unaffected.
{% endhint %}

### New Rules

**1. JavaScript Security Rules**

Added 19 new JavaScript security rules, significantly expanding CodeScan's JavaScript vulnerability detection capabilities.

| Rule Name                               | Rule Key                       |
| --------------------------------------- | ------------------------------ |
| Uncontrolled Input in Command Lines     | `cs-js:command-line-injection` |
| Dynamic Code Injection                  | `cs-js:code-injection`         |
| Server-Side Request Forgery             | `cs-js:request-forgery`        |
| Deserialization of User-Controlled Data | `cs-js:unsafe-deserialization` |
| XML External Entity (XXE) Expansion     | `cs-js:xxe`                    |

| Rule Name                                  | Rule Key                                           |
| ------------------------------------------ | -------------------------------------------------- |
| Host Header Poisoning in Email Generation  | `cs-js:host-header-forgery-in-email-generation`    |
| Type Confusion Through Parameter Tampering | `cs-js:type-confusion-through-parameter-tampering` |
| XPath Injection                            | `cs-js:xpath-injection`                            |
| Template Object Injection                  | `cs-js:template-object-injection`                  |
| Unsafe Dynamic Method Access               | `cs-js:unsafe-dynamic-method-access`               |

| Rule Name                                       | Rule Key                                     |
| ----------------------------------------------- | -------------------------------------------- |
| DOM Text Interpreted as HTML                    | `cs-js:xss-through-dom`                      |
| Database Query Built from User-Controlled Input | `cs-js:sql-injection`                        |
| Unsafe Shell Command Built from Library Input   | `cs-js:shell-command-constructed-from-input` |
| Reflected Cross-Site Scripting                  | `cs-js:reflected-xss`                        |
| Uncontrolled Data in Path Expressions           | `cs-js:path-injection`                       |

| Rule Name                            | Rule Key                                        |
| ------------------------------------ | ----------------------------------------------- |
| Regular Expression Pattern Injection | `cs-js:regex-injection`                         |
| Client-Side Cross-Site Scripting     | `cs-js:xss`                                     |
| Server-Side URL Redirection          | `cs-js:server-side-unvalidated-url-redirection` |
| Second-Order Command Injection       | `cs-js:second-order-command-line-injection`     |

**Outcome**

* Provides broad JavaScript security analysis covering injection, XSS, SSRF, deserialization, path traversal, and other OWASP categories.
* All 19 rules include CVSS scoring for consistent vulnerability prioritization.

**2. Avoid Visualforce Page Actions on Load**

Added a new Salesforce Metadata rule to flag Visualforce pages whose `<apex:page>` tag has an `action` attribute without CSRF protection on GET requests.

**Rule Details**

* Rule Key: `sfmeta:AvoidVfPageActionOnLoad`
* Type: Vulnerability
* Default Severity: Major
* Tags: security, csrf, visualforce, cwe-352, owasp-a01

**Detection Criteria**

* Flags `<apex:page action="{!methodName}">` when the matching `.page-meta.xml` file does not set `<isConfirmationTokenRequired>true</isConfirmationTokenRequired>`.
* Flags any non-empty `action` value, including formula expressions and redirects.
* Does not flag `<apex:page>` with no `action` attribute or with `action=""`.
* Does not flag the page when CSRF protection on GET requests is enabled in metadata.
* Does not flag `action` attributes on user-initiated components (`apex:commandButton`, `apex:commandLink`, `apex:actionFunction`, `apex:actionSupport`, `apex:actionPoller`).

**Outcome**

* Detects a common CSRF exposure in Visualforce at scan time.
* Cuts findings from Salesforce security reviews and penetration tests by surfacing unprotected page-load actions early.

### Rule Enhancements

**1. Enhanced `sf:CouplingBetweenObjects` — Display Coupling Count and Contributing Locations**

Enhanced the Coupling Between Objects rule to display the calculated coupling count in the issue message and identify the code locations contributing to that count.

**Behavior**

* The issue message now includes the actual calculated coupling count/score when the rule is violated.
* Contributing code locations are highlighted as secondary issue locations in the CodeScan issue view.
* Existing rule detection logic, thresholds, and backward compatibility are fully preserved.

**2. `sf:DMLWithoutSharingEnabled` — Independent Evaluation for Nested Classes**

Fixed the rule to evaluate each nested class based on its own sharing declaration, rather than inheriting the sharing context of the outer (top-level) class.

Previously, if the outer class was declared `with sharing`, nested classes without their own sharing declaration would not be flagged, even if they performed DML without sharing.

### Fixes

**1. Global Search Missing Projects with Browse Permission**

Fixed an issue where projects did not appear in global search results for users with Browse permission but without the Administer permission. The project was visible on the Projects page but not through the global search bar.

**2. Web API v2 Documentation Page Returns HTTP 500**

Fixed an issue where navigating to `/api/v2/api-docs` returned an HTTP 500 error instead of rendering the API documentation page.

**3. UI Terminology — "tokens" Replaced with "AI credits"**

Corrected legacy references to "tokens" in the CodeScan UI that should display "AI credits" to maintain consistency with the current billing and feature terminology.

**4. `cs-js:unsafe-deserialization` Not Flagging `yaml.load()` with Extended Schema**

Fixed an issue where the rule did not flag `yaml.load()` calls when a schema was extended by `[types.function]` and passed through an options variable, rather than as a direct argument.

**5. `cs-js:xss-through-dom` Not Flagging `insertAdjacentHTML()`**

Fixed an issue where the rule did not flag DOM text insertion performed via `insertAdjacentHTML()`.

**6. API Analyzer Rule A00018 — URISyntaxException on RAML URI Parameters**

Fixed an issue where API Analyzer rule A00018 threw a `URISyntaxException` and was not evaluated when the RAML `baseUri` contained a URI parameter in curly braces (e.g., `{version}`), which is valid RAML syntax.

The rule now handles RAML URI parameters gracefully without logging errors or skipping evaluation.

**7. `sfmeta:AvoidVfPageActionOnLoad` — Message and Severity Corrections**

Fixed the new `AvoidVfPageActionOnLoad` rule to display the action expression correctly in the issue message and to apply the correct default severity. Also corrected the rule's help text so the described fix actually resolves the finding.

**8. `sf:AvoidMethodsBeforeInitializers` — False Positives**

Fixed false positives where the rule incorrectly fired when a constructor reads a property or method of another object of the same class (e.g., `other.status`).

**9. Duplicate "Disable Invite Users" Toggle on Admin Page**

Fixed a UI issue where a duplicate "Disable Invite Users" setting toggle card was displayed on the Organization Administration page.

**10. WAF Blocking XPath Rule Creation and Other Flows**

Fixed Web Application Firewall (WAF) rules that were incorrectly blocking legitimate CodeScan operations, including:

* Creating AI custom XPath rules with descriptions.
* Adding issue comments containing file path patterns.
* Creating project links with URLs containing relative path segments.

***

## CodeScan 26.0.23

**Release date:** 4 November 2026

### Summary

CodeScan 26.0.23 is comprised of the following components:

* 3 New Features
* 3 Application Enhancements
* 1 Rule Enhancement
* 5 Fixes

Component details are listed in their corresponding sections within this document.

### New features

#### Resolution Transfer

**Description**

Resolution Transfer enables administrators to carry issue resolutions from an origin project or branch to a destination project or branch, avoiding repetitive manual updates when similar issues are analyzed in multiple locations.

{% hint style="info" %}
Exercise caution when transferring resolutions to the main branch of your project. Your main branch typically serves as the baseline for all other branches and quality gates. Transferring incorrect or outdated resolutions to it may affect issue visibility and quality reporting across your entire project.
{% endhint %}

{% hint style="info" %}
Resolution Transfer assumes that the source and target projects contain the same codebase. Before proceeding, please verify that both projects share the same code. Transferring resolutions between projects with different codebases may result in mismatched or incorrectly applied issue statuses.

Please proceed with caution and review the results after transfer.
{% endhint %}

**Behavior**

* Open Administration > Resolution Transfer. If no jobs exist, select Create Resolution Transfer; otherwise use New Transfer to add another configuration.
* Select the origin and destination project and branch, then choose at least one resolution status: False Positive and/or Accepted.
* Run a transfer on demand or configure a recurring schedule. Scheduled transfers use GMT.
* The management page lists all configured transfers with their origin, destination, statuses, schedule, last run, and Edit/Delete actions. Updates and confirmed deletions are reflected in the list.
* Review the last 10 executions with trigger type or user, start time, duration, transferred issue count, and execution status. Successful runs provide a CSV of the transferred issues.

**Outcome**

Teams can apply consistent issue dispositions across projects and branches, automate routine transfers, and review execution history and results in one place.

<figure><img src="../../../../.gitbook/assets/image (5498).png" alt="" width="218"><figcaption><p align="center"><em>Administration menu: Resolution Transfer access.</em></p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (5499).png" alt=""><figcaption><p align="center"><em>Empty-state page: create the first Resolution Transfer.</em></p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (5500).png" alt=""><figcaption><p align="center"><em>New Transfer: select origin, destination, issue statuses, and scheduling.</em></p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (5501).png" alt=""><figcaption><p align="center"><em>Resolution Transfer: scheduled job management and recent execution history.</em></p></figcaption></figure>

#### AI Users & Billing Management

**Description**

A new AI Users & Billing administration page provides visibility into AI credit consumption and user-level controls for token limits and AI feature licensing.

**Behavior**

* Administrators open Administration > AI Users & Billing to view licensed users, users approaching their allowance, and monthly AI credits. The available-credits view also shows the total allocated entitlement (for example, 7,500 / 10,000).
* Search users by name or email and sort by user name or balance used. Per-user consumption is displayed as a color-coded progress bar and percentage of that user’s configured limit; credit usage can also be viewed against the organization’s monthly pool.
* Edit an individual token limit directly, using a preset option or a custom value. The initial limit is 200 unless changed, and saved limits are applied to that user.
* Use the + action to assign AI Code Assistant or AI Custom Rules licensing. Current assignments appear as labeled tags in the user table.
* The AI usage indicator on the Home page reflects the signed-in user’s credit consumption rather than only organization-level usage.

**Outcome**

Administrators can monitor high-consumption users, allocate AI access and limits at the individual level, and manage their shared monthly credit entitlement more predictably.

<figure><img src="../../../../.gitbook/assets/Screenshot 2026-11-04 at 4.59.00 PM.png" alt=""><figcaption><p align="center"><em>AI Users &#x26; Billing: consumption summary, user limits, and license assignments.</em></p></figcaption></figure>

#### AutoRABIT Mule and API Analyzers

**Description**

CodeScan expands the existing MuleSoft add-on with two analyzers: AutoRABIT Mule Analyzer 3.0 for application-level Mule analysis and AutoRABIT API Analyzer 26.4.1 for API specification analysis. Existing MuleSoft Rules for Mule 3.x and Mule 4.x remain available.

**Behavior**

* AutoRABIT Mule Analyzer 3.0: 166 rules for Mule application-level analysis; optional auto-fix and Mule metrics.
* AutoRABIT API Analyzer 26.4.1: 51 rules for RAML 0.8/1.0, OpenAPI 3.0.0, and Swagger 2.0 specifications in YAML or JSON; optional auto-fix.
* Existing MuleSoft Rules: 28 Mule 4 and 18 Mule 3 file-level rules remain unchanged.

**Quality Profiles:** From Quality Profiles, select the AutoRABIT Mule profile (166 rules) for Mule application analysis, or the API profile (51 rules) for API specification analysis. The API profile is built in and is the default for the API language. The AutoRABIT Mule profile is built in but does not automatically replace the existing MuleSoft default; it may show DEFAULT after an organization selects it as its default.

<figure><img src="../../../../.gitbook/assets/image (5503).png" alt=""><figcaption><p align="center"><em>Quality Profiles > Mule: AutoRABIT Mule profile with 166 rules (shown as the organization default in this example).</em></p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (5504).png" alt=""><figcaption><p align="center"><em>Quality Profiles > API: built-in default API profile with 51 rules.</em></p></figcaption></figure>

#### Configuration for AutoRABIT Mule

<table><thead><tr><th valign="top">Goal</th><th width="171" valign="top">Quality Profile</th><th valign="top">sonar.mule.file.suffixes</th><th width="188" valign="top">sonar.armule.file.suffixes</th></tr></thead><tbody><tr><td valign="top"><strong>Keep MuleSoft Rules (no change)</strong></td><td valign="top">MuleSoft Rules for Mule 4.x / 3.x</td><td valign="top">.xml</td><td valign="top">leave default</td></tr><tr><td valign="top"><strong>Switch to AutoRABIT Mule (new)</strong></td><td valign="top">AutoRABIT Mule</td><td valign="top">.txml (matches nothing; not blank)</td><td valign="top">.xml,.properties</td></tr></tbody></table>

1. Enable the CodeScan MuleSoft add-on for the organization, if it is not already enabled. In the project, select the AutoRABIT Mule quality profile.
2. Under Project Settings > General Settings > Mule, add .xml and .properties to AutoRABIT Mule File Suffixes (sonar.armule.file.suffixes).
3. At the same time, set the legacy Mule file suffix setting (sonar.mule.file.suffixes) to .txml. Do not leave it blank: an empty value falls back to .xml and can cause a double-measure clash.
4. Ensure that mule-artifact.json (Mule 4) or mule-project.xml (Mule 3) is present at the scan base directory, and run the analysis.

<figure><img src="../../../../.gitbook/assets/image (5505).png" alt=""><figcaption><p align="center"><em>Project Settings > General Settings > Mule: AutoRABIT Mule File Suffixes showing .properties and .xml.</em></p></figcaption></figure>

Recommended scanner overrides: sonar.mule.file.suffixes=.txml and sonar.armule.file.suffixes=.xml,.properties.

For API specifications, use the API quality profile. The default API suffixes are .raml and .yaml; add .json to sonar.api.file.suffixes when analyzing JSON-formatted OpenAPI or Swagger files.

**Important Notes**

**Configure .xml in Only One Mule Suffix Setting**

The suffix configuration must match the selected quality profile:

* **AutoRABIT Mule profile**: Set sonar.armule.file.suffixes=.xml,.properties and configure sonar.mule.file.suffixes with a file extension that your project does not use, such as .txml.
* **MuleSoft Rules profile**: Keep sonar.mule.file.suffixes=.xml and leave sonar.armule.file.suffixes at its default value (.properties,.arxml,.arjson).

**Important**: If .xml is configured in both settings, the scan stops before analysis and reports a conflicting Mule file suffixes error. Do not leave sonar.mule.file.suffixes blank, as a blank value is treated as .xml and causes the same error.

**A Mismatched Profile and Suffix Configuration Returns No Mule Issues**

If .xml is configured in only one setting but does not match the selected quality profile, the scan completes successfully with zero Mule issues. A warning is logged indicating that .xml is configured in one of the Mule file suffix settings.

**One Mule Application per Scan Base**

The AutoRABIT Mule Analyzer supports one Mule application per scan base. For repositories containing multiple applications, retain the existing MuleSoft Rules profile.

**Existing Projects Do Not Require Changes**

Existing MuleSoft Rules projects continue to work without changes. However, when migrating from the earlier IZ analyzer, existing issue and profile identities are not automatically carried over.

**Availability**

These analyzers are available only for hosted AutoRABIT CodeScan with the MuleSoft add-on.

**Outcome**

Customers gain broader Mule application and API specification coverage through AutoRABIT CodeScan while retaining the existing MuleSoft rules and a single add-on entitlement.

### Enhancements

#### AI Code Assistant support for Bitbucket Cloud Pull Requests

**Description**

AI Code Assistant can now create pull requests in Bitbucket Cloud repositories, extending the existing GitHub and GitLab workflow.

**Behavior**

* CodeScan creates a branch, commits the AI-generated fix, and opens a Bitbucket Cloud pull request for review. Both automatic and manual pull-request paths are supported.
* Existing Bitbucket Cloud connections do not need to be reconnected.
* Permission-related failures identify the affected repository and likely cause. Re-running a job does not overwrite an existing pull-request description after comments have been added.

**Outcome**

Bitbucket Cloud users can review AI-generated fixes through their normal pull-request workflow instead of applying fixes manually.

#### AI Code Assistant Support for Three Additional Rules

**Description**

AI Code Assistant now provides assistance for three additional Apex security and code-quality rules.

**Behavior**

* Avoid Untrusted/Unescaped Variables in DML Query — sf:SOQLInjection.
* Class Variable Fields Should Not Have Public Accessibility — sf:AvoidPublicFields.
* URL Parameters Should Be Escaped/Sanitized — sf:UnescapedSource.

**Outcome**

Developers can use AI-assisted remediation for more detected Apex findings directly within their existing CodeScan workflow.

#### AI Credit Usage Threshold Notifications

**Description**

CodeScan now notifies organization administrators when monthly AI credit consumption reaches defined usage thresholds.

**Behavior**

* Organization-level notification emails are sent at 80% and 100% of the monthly AI credit entitlement.
* Each email includes a usage summary and a link to the AI Credit Usage Dashboard.

**Outcome**

Administrators receive timely visibility into approaching or exhausted AI credit entitlements without needing to check usage manually.

### Rule enhancements

#### Salesforce Flow Naming Convention Rule (sfmeta:FlowNaming)

**Description**

The Flow Naming rule now more closely follows the SFXD Flow Naming Conventions, including flow type codes, record-triggered contexts, and case handling.

**Behavior**

* Screen (SCR), Event (EVT), and Scheduled (SCH) flows follow \<Domain/Object>\_\<FLOWTYPECODE>\_\<Description>. The flow type code must be uppercase.
* Record-triggered flows follow \<Domain/Object>\_\<Context>\_\<Description>. The context can use any letter case.
* The domain/object segment starts with an uppercase letter. Descriptions can use any letter case.
* Improved trigger-context validation prevents incorrectly structured names; record-triggered names do not require an additional TRG prefix.

**Valid naming examples**

* Account\_SCR\_CreateContact (Screen flow)
* Opportunity\_EVT\_NotifyOwner (Event flow)
* Account\_SCH\_ArchiveInactiveRecords (Scheduled flow)
* Account\_beforeDelete\_PreventDeletion (Record-triggered; lowercase context allowed)

**Outcome**

Flow analyses now accept compliant naming patterns more consistently and flag malformed context or flow-type segments, reducing unnecessary naming violations.

### Fixes

#### Salesforce Metadata Retrieval for Large Organizations

**Description**

Large metadata retrieves could repeatedly exceed the Salesforce retrieve-size limit and eventually appear as a generic start-job timeout.

**Behavior**

When a retrieve batch hits LIMIT\_EXCEEDED, CodeScan reduces its batch size and retries within a defined limit. If retries are exhausted, it reports the actual size-limit error.

**Outcome**

Metadata-heavy organizations get more resilient retrievals and clearer failure information.

#### Clearer Cloud Analysis Timeout and Token Expiration Errors

**Description**

Analysis jobs previously displayed generic errors when a CodeScan service request timed out or an analysis authentication token expired.

**Behavior**

Timeout errors now report “AutoRABIT CodeScan analysis failed because the request timed out.” Expired-token errors explain that the token expired and advise increasing the project analysis timeout before rerunning.

**Outcome**

Users can distinguish request timeouts from token expiration and take corrective action more quickly.

#### Metadata File Suffix Recognition

**Description**

Metadata files with uppercase characters in their configured suffixes, including validationRule-meta.xml, could be skipped during analysis.

**Behavior**

File suffix matching now recognizes uppercase characters correctly. Validation rule files are included in scans and visible in the Code view when matched by the default suffix configuration.

**Outcome**

Applicable Salesforce Metadata rules can analyze these files without manual suffix workarounds.

#### Exception Comments Saved to Issue Activity

**Description**

Comments entered when changing an issue to Exception with an expiry date were not retained in the Activity tab.

**Behavior**

The comment is now saved and shown in issue activity when the Exception transition is applied.

**Outcome**

Issue resolution history retains the comment entered during the transition.

#### Dynamic SOQL Bind Variables No Longer Incorrectly Flagged as Unused

**Description**

Apex variables referenced as bind variables in dynamic SOQL, including queries constructed through fflib QueryFactory, could be incorrectly reported as unused.

**Behavior**

sf:UnusedLocalVariable and sf:DUDataflowAnomalyAnalysis now recognize bind-variable usage in dynamic queries executed with Database.query(...).

**Outcome**

False positives are reduced for variables that are genuinely used in dynamic SOQL.

***

## CodeScan 26.0.22

**Release date:** 14 October 2026

### Summary

CodeScan 26.0.22 is comprised of the following components:

* 1 New Feature
* 4 Application Enhancements
* 0 New Rules
* 5 Rule Enhancements
* 0 Rule Deprecations
* 7 Fixes

Component details are listed in their corresponding sections within this document.

### New features

#### Salesforce Static Resource Scanning

Introduced the ability to extract and analyze the contents of Salesforce Static Resource files. Supported file types within archives (JS, CSS, HTML, JSON, etc.) are routed to their existing language analyzers, with findings reported against the original resource name and internal file path.

**Behavior**

* Supported archive formats (ZIP/JAR) are detected, extracted, and their contents analyzed using existing language analyzers.
* Findings preserve the original resource/archive name and internal file path.
* The capability extends beyond Salesforce-specific `.resource` files to other supported archive formats discovered through CodeScan integrations.
* Temporary extracted content is cleaned up after analysis.

{% hint style="info" %}
Please note that files within static resource archives that exceed 500 KB in size are automatically skipped during analysis to ensure performance and stability.
{% endhint %}

**Configuration Controls**

* A new instance-level feature flag (`Enable Static Resource Scanning`) controls availability of the feature.
* A new project-level switch (`Scan Static Resources`) allows individual projects to enable or disable archive scanning.
* The feature must be enabled at both levels to take effect.
* Existing analysis behavior remains unchanged when the feature is disabled.

**Outcome**

* Enables visibility into vulnerabilities and code quality issues hidden inside archive resources.
* Provides granular control at both instance and project levels.
* No impact to existing analysis when the feature is not enabled.

### Enhancements

#### Rebranded to AutoRABIT CodeScan

Updated branding throughout the product from "CodeScan" to "AutoRABIT CodeScan."

**Behavior**

* Login page updated with new AutoRABIT CodeScan branding.
* Application UI logo updated across all pages.
* Logo and product name updated in PDF reports, emails, and other generated assets.
* Auth0 callback error page logo corrected (was previously truncated).

**Outcome**

* Consistent AutoRABIT CodeScan branding across all customer-facing surfaces.

#### Quality Profiles Page Displays Actual Profile Name

Updated the project-level Quality Profiles page to show the actual profile name instead of the generic "Instance default" label.

**Behavior**

* The "Current Quality Profile" column now displays the real profile name for every language (e.g., "CodeScan Core (Instance default)").
* A visual indicator (badge/tag) still shows when the profile is the instance default, so the distinction is preserved.
* No change for languages that already have a specific (non-default) profile assigned.

**Outcome**

* Eliminates the need to navigate to Administration > Quality Profiles to identify which profile is applied.
* Improves usability of the project settings page.

#### AI Code Assistant Hidden from Assignee Dropdown for Unlicensed Users

Updated the assignee dropdown to display the AI Code Assistant option only for organizations with an active AI Code Assistant license.

**Outcome**

* Prevents confusion for users whose organization does not have an AI Code Assistant license.
* Ensures the UI accurately reflects available functionality per subscription.

#### Migrated from Deprecated SOAP Login to OAuth

Migrated the on-prem SonarQube plugin's Salesforce authentication from the deprecated SOAP `login()` call (pinned at API v41.0) to an OAuth JWT Bearer flow, ahead of Salesforce's announced full retirement of SOAP `login()` by mid-2027.

**Behavior**

* The connected-unit-test runner and metadata retrieval now authenticate using OAuth JWT Bearer instead of SOAP username/password `login()`.
* All CodeScan OAuth flows have been cross-checked for reliance on the retiring username-password (ROPC) grant.

**Outcome**

* Future-proofs on-prem customer deployments against the Salesforce SOAP login retirement (Winter 27 Release).
* Aligns authentication with Salesforce's recommended OAuth patterns.

### Rule enhancements

#### Added `usePreviousVersion` Support for `sf:FieldLevelSecurity`

Applied the `usePreviousVersion` parameter to the `sf:FieldLevelSecurity` rule following the versioning framework introduced in 26.0.21.

Customers can set `usePreviousVersion = true` to continue using the prior version of the FLS rule behavior while transitioning to the latest enhancements.

#### Updated Class Sharing Rules for Salesforce API 67+

Updated `sf:OuterClassExplicitSharing`, `sf:DMLWithoutSharingEnabled`, and `sf:ClassExplicitSharing` to account for the default `with sharing` behavior introduced in Salesforce API 67.

**Behavior**

* The rules now recognize that Salesforce enforces `with sharing` by default starting at API 67.
* Classes targeting API 67+ are no longer incorrectly flagged for missing explicit sharing declarations.

**Outcome**

* Eliminates false violations for customers on API 67+.
* Aligns rule behavior with current Salesforce platform defaults.

#### Updated Field-Level Security Rule for Salesforce API 67+

Updated the `sf:FieldLevelSecurity` rule to align with API 67+ changes to field-level security enforcement behavior.

**Outcome**

* Ensures FLS rule accuracy for customers targeting Salesforce API 67 and above.

#### Extended `sf:TrackSuppressWarnings` to Detect NOPMD Comments

Extended the `sf:TrackSuppressWarnings` rule to also detect `NOPMD` comment annotations, which serve a similar suppression purpose to `@SuppressWarnings`.

**Outcome**

* Ensures all code-analysis suppression mechanisms are tracked consistently.

#### Updated API-Version Rule-Floor Defaults

Bumped the default minimum API version thresholds for `OldApiVersionRule`, `OldFlowApiRule`, and `OldLWCApiRule` to reflect current Salesforce release levels.

**Outcome**

* Customers using default rule configurations are alerted to outdated API versions in line with current Salesforce recommendations.

### Fixes

#### Analysis Failure on Large Salesforce Profiles During PR Scans

Fixed an issue where CodeScan analysis failed when processing very large Salesforce Profile metadata files during pull request scans. SARIF file size generation has been increased to handle high-volume profile data.

Customers with large Profile metadata files will no longer experience analysis failures.

#### Field-Level Security Rule Not Raised for Switch Cases and Enum Fields

Fixed an issue where the `sf:FieldLevelSecurity` rule was not raised correctly when secured fields were accessed inside `switch` statement conditions or through enum values.

Outcome: FLS violations in `switch`/`enum` patterns are now detected consistently.

#### `sfmeta:ExternalCredentialPlainTextValue` False Positive on Dynamic Merge Fields

Fixed a false violation where the rule incorrectly flagged dynamic merge field references as plain-text credential values.

#### CVSS Score Breakdown Missing in Rules Module

Fixed an issue where the CVSS Score Breakdown button was missing from vulnerability rules in the CodeScan GUI portal.

#### `sf:AuraControllerNaming` False Positives for DTO Classes

Fixed false positives where non-controller Apex classes with `@AuraEnabled` properties (used as Data Transfer Objects) were incorrectly flagged. The rule now triggers only on classes with `@AuraEnabled` methods, not just any class containing `@AuraEnabled`.

DTO classes are no longer incorrectly reported as Aura controllers.

#### `sf:CommentRequired` Misfired When Annotation Precedes Method Comment

Fixed a false positive where the rule did not recognize method comments when an annotation declaration appeared between the comment and the method signature.

Methods with annotations before their comment blocks are now recognized correctly.

#### JavaScript Parser for ES Module Syntax

Fixed an issue where JavaScript files using ES module `export {}` syntax were incorrectly parsed as CommonJS scripts (`sourceType: "script"`), causing parser errors (`cs-js:exception`).

JavaScript files using standard ES module export syntax are now analyzed without errors.

***

## CodeScan 26.0.21

**Release date:** 20 September 2026

### Summary

CodeScan 26.0.21 is comprised of the following components:

* 0 New Features
* 3 Application Enhancements
* 0 New Rules
* 1 Rule Enhancement
* 0 Rule Deprecations
* 1 Fix

Component details are listed in their corresponding sections within this document.

### Enhancements

#### Rule Version Rollback Support

Added a new `usePreviousVersion` boolean parameter to rules, allowing customers to continue using the previous version of a rule when a rule enhancement is released, while new customers and customers who do not opt in automatically receive the latest rule behavior.

**Behavior**

* A new rule parameter `usePreviousVersion` (default: `false`) is available on enhanced rules.
* When `usePreviousVersion = false`, the rule executes the current/latest version.
* When `usePreviousVersion = true`, the rule executes the previous version.
* Only two versions of a rule are maintained at any time: Current and Previous.
* When a rule receives a new enhancement:
  * The new implementation becomes the Current Version.
  * The existing Current Version becomes the Previous Version.
  * `usePreviousVersion` is automatically reset to `false` for all customers, so everyone receives the new Current Version by default.
  * Customers who wish to use the Previous Version must explicitly set `usePreviousVersion = true`.

**Example**

* Release 1: V2 = Current, V1 = Previous. Customer sets `usePreviousVersion = true` → gets V1.
* Release 2: V3 = Current, V2 = Previous. Parameter is reset to `false` → customer gets V3. Customer can opt into V2 by setting `usePreviousVersion = true:`

<figure><img src="../../../../.gitbook/assets/Screenshot 2026-09-18 102121.png" alt=""><figcaption></figcaption></figure>

**Outcome**

* Provides customers with a controlled migration path when rule behavior changes.
* Ensures new enhancements are adopted by default while preserving an opt-out mechanism.
* Reduces disruption when rule logic evolves across releases.

#### AI Credit Usage Tracking for Accurate Billing

Enhanced AI credit tracking to persist the exact credit cost at the time of each AI feature execution, ensuring accurate historical billing even when credit pricing changes.

**Behavior**

* A new `credits_used` column is added to the `ai_call_log` table, recording the number of credits consumed for each AI invocation at execution time.
* Credit values are captured at execution time and are not derived dynamically from the current admin configuration.
* Changes to feature credit costs in Admin Settings apply only to future executions; existing records remain unchanged.
* The AI Billing page now calculates total and per-user credit consumption using the persisted `credits_used` values rather than current feature pricing.

**Outcome**

* Ensures billing accuracy when AI feature credit costs are adjusted over time.
* Preserves historical billing integrity for audit and reconciliation.
* Provides transparent, per-invocation credit tracking.

#### Salesforce Metadata File-Suffix Coverage Gaps

Expanded the SFMeta language registration to include previously missing Salesforce metadata file types that existing rules already parse, closing coverage gaps between file discovery and rule execution.

**Behavior**

* Added missing suffixes for Custom Metadata Types, PermissionSetGroup, Layout, and CustomLabels to the SFMeta language registration. Previously, only 10 file suffixes were registered (`.settings`, `.object`, `.profile`, `.flow`, `.workflow`, `.permissionset`, `.profileSessionSetting`, `.sharingRules`, `.profilePasswordPolicy`, `.network`), even though individual rules (e.g., `PageLayoutNamingRule`, `RequireDescriptionComponentRule`) already parse these file types' XML content.
* Documented the LWC-via-ESLint pipeline (`@lwc/eslint-plugin-lwc`, `eslint-plugin-sfdx`, `@salesforce/core`) as an intentional secondary pipeline and confirmed its dependency versions are included in the version-unification cadence.

**Outcome**

* Ensures consistent file discovery for all Salesforce metadata types that rules already support.
* Eliminates scenarios where rules could silently miss files due to unregistered suffixes.
* Clarifies the LWC analysis architecture for maintenance and update purposes.

### Rule enhancements

#### Enhanced FLS Query Detection for Dynamic and Static Patterns

Enhanced the FLS (Field-Level Security) query detection rules to resolve dynamic and static SOQL query strings passed to `Database.getQueryLocator()`, improving detection of missing security enforcement clauses.

**Resolution Algorithm — Query String**

When the rule encounters `Database.getQueryLocator(q)`, it now:

1. Finds the last assignment of the query variable before the call site.
2. Inspects the right-hand side right-to-left (most recently appended fragment first) and evaluates each fragment:
   * String literal containing `WITH USER_MODE` or `WITH SECURITY_ENFORCED` → no violation.
   * String literal containing `WITH SYSTEM_MODE` → violation.
   * Variable reference → recursively traces to its assignment.
   * Method call → inspects the method's return statement(s) for the clause.
   * Method parameter → traces all callers of the enclosing method and resolves the argument at each call site.
3. If a fragment contains `FROM` or `WHERE` and no clause has been found → emits a violation.
4. If recursion depth exceeds 5 without resolving → assumes no violation (conservative behavior to prevent infinite recursion on circular references).

**Resolution Algorithm — AccessLevel Parameter**

For the two-argument form `Database.getQueryLocator(q, mode)`:

| Pattern                                    | Outcome                                            |
| ------------------------------------------ | -------------------------------------------------- |
| `AccessLevel.USER_MODE` (direct literal)   | Compliant                                          |
| `AccessLevel.SYSTEM_MODE` (direct literal) | Violation                                          |
| Local variable                             | Traces to its last assignment before the call site |
| Method parameter                           | Finds all callers and resolves the argument        |
| Method call (e.g. `getMode()`)             | Inspects the method's return statement(s)          |
| Chain > 5 hops                             | No Violation (depth limit)                         |

**Outcome**

* Significantly improves detection accuracy for dynamically constructed SOQL queries.
* Catches hidden `SYSTEM_MODE` usage across variable assignments, method returns, and call chains.
* Reduces false negatives for FLS enforcement violations.

### Fixes

#### AI Code Assistant Indicator Restricted to Supported Integrations

Fixed an issue where the "AI Fix Available" indicator was displayed for issues across all integration types, including Salesforce, Bitbucket, and Webhook repositories. AI Code Fix currently supports only GitHub and GitLab integrations.

**Behavior**

* The "AI Fix Available" indicator is now displayed only for projects connected through GitHub or GitLab.
* The indicator is hidden for unsupported integrations (Salesforce, Bitbucket, Webhook).

**Outcome**

* Prevents user confusion about AI Code Fix availability for unsupported repository types.
* Ensures the UI accurately reflects feature compatibility per integration.

***

## CodeScan 26.0.20

**Release date:** 6 September 2026

### Summary

CodeScan 26.0.20 is comprised of the following components:

* 0 New Features
* 1 Application Enhancement
* 0 New Rules
* 0 Rule Enhancements
* 0 Rule Deprecations
* 2 Fixes

Component details are listed in their corresponding sections within this document.

### New features

There are no New Features in this release.

### Enhancements

#### AI Code Assistant Prompt Quality Improvement

Improved AI CodeFix prompts to prevent the LLM from injecting prose, reasoning, or explanatory text into the generated code output. The worker expects only the fixed code from the AI model, but in some cases the model would include its reasoning alongside the code, which could get merged into the fixed file as if it were source code.

**Behavior**

* Prompts have been tightened to instruct the model to return code-only output without explanatory text.
* Reduces cases where AI-generated fixes contain non-code content that could break compilation.

**Outcome**

* Improves the reliability of AI-generated code fixes.
* Reduces manual cleanup of AI output before Pull Request creation.

### Fixes

#### Username Whitespace Validation on Signup

Fixed an issue where users could sign up by entering only whitespace characters in the Username field. Although the field is required, the validation did not prevent whitespace-only values in production instances.

**Behavior**

* Username validation now rejects whitespace-only input during signup.
* Consistent behavior is enforced across all environments.

**Outcome**

* Prevents creation of user accounts with invalid, whitespace-only usernames.
* Ensures consistent signup validation across production and lower environments.

#### New Code Highlighting Accuracy for Salesforce Metadata

Resolved an issue where new code highlighting could misalign with the actual changed lines in Salesforce metadata files during Pull Request analysis. When an object permission block was added, the system would incorrectly display new code markers on other, unchanged object permission blocks.

**Behavior**

* Diff generation for Salesforce metadata files (`.sfmeta`) now uses native Git CLI instead of the JGit Myers diff algorithm, which produces more accurate line-level change detection for structured XML metadata.
* Apex classes (`.cls`) and Visualforce pages (`.vf`) continue to use the existing diff method.
* The Git CLI diff mode is controlled by a feature flag that can be toggled per project.

**Outcome**

* Eliminates false new code highlighting on unchanged metadata blocks.
* Improves accuracy of PR-based analysis results for Salesforce metadata files.
* Ensures reported violations align with the actual changed lines.

***

## CodeScan 26.0.19

**Release date:** 23 August 2026

### Summary

CodeScan 26.0.19 is comprised of the following components:

* 1 New Feature
* 0 Application Enhancements
* 0 New Rules
* 0 Rule Enhancements
* 0 Rule Deprecations
* 0 Fixes

Component details are listed in their corresponding sections within this document.

### New features

#### Self-Service Trial Experience (PLG)

Added a self-service trial experience that allows new users to sign up for a time-limited CodeScan trial directly from a dedicated trial URL, without requiring manual provisioning or sales involvement.

**Signup Flow**

* A dedicated trial signup URL routes new users through Auth0 Universal Login.
* Personal email domains (e.g., gmail, hotmail, etc.) are blocked via Auth0 validation rules.
* Upon successful signup and email verification, a trial organization is automatically provisioned, and the user is assigned as Org Admin.
* Signup information (e.g., name, email, company, phone) is sent to Salesforce to create a lead with source "CodeScan Cloud Trial."
* Users must accept the AutoRABIT EULA during signup via a required checkbox, followed by an in-app EULA acceptance pop-up upon first login.

**Trial Organization Configuration**

* Trial organizations are provisioned with configurable constraints:
  * Default duration: 14 days
  * Default maximum users: 3
* Trial settings are configurable at the instance level by super admins through the Billing page:
  * Trial duration (in weeks)
  * Integration user count
  * Standard user count
  * Feature/plugin access toggles
* Trial organizations do not have access to nCino, Audit Logging, MuleSoft, or AI features by default.
* Salesforce integration is disabled for trial organizations—the Salesforce project type is removed from the Create Project dialog, and the Salesforce Connections administration menu is hidden.
* The Billing page is hidden for non-root users in trial organizations.

**Trial User Experience**

* A persistent banner at the top of the screen displays the remaining trial time ("Trial - X days left" or "Trial - ends today").
* Users can invite others to their trial organization. Invited users are added to the inviting organization only — no personal organizations are created for invited users.
* User licensing limits (standard and platform users) are enforced during invitations and member management.

**Trial Expiry & Cleanup**

* Automated email notifications are sent at three milestones:
  * 7 days before trial expiration
  * 1 day before trial expiration
  * On the day the trial ends
* After the trial period ends, the organization is archived for 30 days, then permanently deleted.
* Trial users are permanently disabled after cleanup. Their email addresses are stored to prevent re-creation of trial accounts using the same email.

**Outcome**

* Enables product-led growth by removing friction from the trial onboarding process.
* Provides configurable, time-limited trial access with clear expiry communication.
* Prevents the platform performance issues previously caused by mass personal organization creation.

***

## CodeScan 26.0.18

**Release date:** 16 August 2026

### Summary

CodeScan 26.0.18 is comprised of the following components:

* 0 New Features
* 0 Application Enhancements
* 0 New Rules
* 0 Rule Enhancements
* 0 Rule Deprecations
* 1 Fix

Component details are listed in their corresponding sections within this document.

### Fix

#### GitHub App Authentication and Token Refresh Improvements

Resolved multiple issues where GitHub App integration analyses would fail with authentication errors after the initial access token expired, affecting both Pull Request analysis and manual analysis runs.

a. Unauthorized Status After 24 Hours

Fixed an issue where GitHub Pull Request analysis reported "Unauthorized" status with "Bad credentials" (HTTP 401) errors when analyses were triggered more than 24 hours after the initial GitHub App connection. Re-creating the GitHub App temporarily resolved the issue, but the failure would recur.

b. Refresh Token Expiry After \~8 Hours

Fixed an issue where both Manual Analysis and Pull Request Analysis failed with "The refresh token passed is incorrect or expired" after approximately 8 hours following a successful analysis. The access token refresh mechanism has been corrected to automatically obtain new tokens when existing tokens expire.

**Outcome**

* Restores reliable, long-running GitHub App integration without requiring re-authorization.
* Ensures consistent authentication for both Pull Request and manual analyses regardless of elapsed time.
* Eliminates the need to re-create GitHub App connections as a workaround.

***

## CodeScan 26.0.17

**Release date:** 2 August 2026

### Summary

AutoRABIT CodeScan 26.0.17 is comprised of the following 3 components:

* 3 New Features
* 0 Application Enhancements
* 0 New Rules
* 0 Rule Enhancements
* 0 Rule Deprecations
* 0 Fixes

Component details are listed in their corresponding sections within this document.

### New features

#### AI Code Assistant (Pilot)

Introducing the AI Code Assistant: an AI-powered code remediation capability built directly into CodeScan. The AI Code Assistant can generate fixes for common Apex rule violations, present changes in a side-by-side diff view for your review, and deliver approved fixes through automatically created Pull Requests.

{% hint style="info" %}
The AI Code Assistant is currently available as a Pilot feature. To learn more or request access, please contact your AutoRABIT Customer Success representative.
{% endhint %}

#### AI Credits, Usage Monitoring & Billing

Added AI credit management capabilities to support AI features consumption tracking and governance.

Key highlights:

* AI credits integrated with subscription billing for accurate consumption tracking
* Real-time AI usage indicator in the top navigation bar with color-coded thresholds (Healthy, Low, Critical) and hover tooltip showing exact credit counts
* New AI Billing administration page (Administration → AI Billing) with a summary bar and searchable per-user consumption table with color-coded progress bars
* Organization-level daily execution limits with clear notifications when limits are reached
* Bulk assignment governance — maximum 10 issues per bulk action

{% hint style="info" %}
The AI Billing page is visible only to organizations with licensed AI features.
{% endhint %}

#### CodeScan MCP (Pilot)

Introducing the CodeScan MCP Server: a hosted endpoint that brings CodeScan analysis data directly into the AI coding assistants developers already use, such as GitHub Copilot, Cursor, and Claude Desktop.

Once connected, you can stay in your editor and query CodeScan conversationally:

* Check which projects are passing or failing their quality gate
* Drill into issues, security hotspots, rules, and measures without opening the web UI
* Look up organizations, projects, branches, pull requests, and analysis job details as you code
* Pull CodeScan data into your own reporting or review workflow on demand

{% hint style="info" %}
The CodeScan MCP Server is currently available as a Pilot feature. To learn more or request access, please contact your AutoRABIT Customer Success representative.
{% endhint %}

***

## CodeScan 26.0.16

**Release date:** 19 July 2026

### Summary

AutoRABIT CodeScan 26.0.16 is comprised of the following 4 components:

* 0 New Features
* 1 Application Enhancement
* 0 New Rules
* 0 Rule Enhancements
* 0 Rule Deprecations
* 3 Fixes

Component details are listed in their corresponding sections within this document.

### Enhancements

1. **Added Support for Salesforce Refresh Token Rotation (RTR)**

Enhanced the Salesforce integration to support Refresh Token Rotation (RTR) for OAuth authentication.

Salesforce now enables Refresh Token Rotation by default for newly created External Client Applications (ECAs). With RTR enabled, refresh tokens are rotated after use instead of remaining static. This enhancement updates the CodeScan Salesforce integration to correctly manage rotating refresh tokens, ensuring uninterrupted authentication for new and existing Salesforce connections.

**Behavior**

The Salesforce integration now:

* Supports refresh token rotation for OAuth-based Salesforce connections.
* Automatically manages refresh token updates during token renewal.
* Maintains connection health across successive token refresh cycles.
* Supports both RTR-enabled and non-RTR Salesforce External Client Applications.
* Continues to use existing authentication flows for previously configured Salesforce connections.

**Compatibility Improvements**

The enhancement provides compatibility with:

* Salesforce Production organizations
* Salesforce Sandbox organizations
* Newly created External Client Applications with Refresh Token Rotation enabled
* Existing External Client Applications with Refresh Token Rotation disabled

Support is available across Salesforce analysis workflows, including:

* Main branch analysis
* Comparison branch analysis
* Scheduled analyses

**Outcome**

* Ensures compatibility with Salesforce's latest OAuth security model.
* Prevents unnecessary reauthorization for long-lived Salesforce connections.
* Improves the reliability of Salesforce project analysis across repeated authentication cycles.
* Maintains backward compatibility with existing Salesforce integrations while supporting new Salesforce security defaults.

### Fixes

1. **Improved SOQL in Loops Rule Accuracy**

Resolved an issue where the Avoid SOQL in Loops rule (_sf:AvoidSoqlInLoops_) could incorrectly report violations for certain method invocation patterns, resulting in false positives.

Previously, the rule could identify SOQL or DML operations as being executed within a loop based solely on nested method call analysis, even when the queried method was not actually invoked from a looping execution path. In some scenarios, method calls originating from Apex test classes could also be included in the analysis, contributing to incorrect findings.

**Behavior**

The rule has been enhanced to improve analysis accuracy by validating the actual execution path before reporting nested-call violations.

Improvements include:

* Reduced false positives for SOQL and DML operations that are not executed within loop constructs.
* Improved evaluation of nested method invocation chains.
* Improved validation to ensure nested-call violations are reported only when a genuine loop execution path exists.

**Improved Diagnostics**

The rule now provides more accurate reporting by distinguishing between nested method calls and actual SOQL/DML execution within loops, reducing misleading violations for valid code.

**Outcome**

* Reduces false positives reported by the Avoid SOQL in Loops rule.
* Improves accuracy of data flow and nested-call analysis.
* Provides developers with more reliable and actionable rule findings.
* Improves confidence in SOQL and DML loop detection for complex Apex applications.

2. **Clarified Configuration Limits for SOQL/DML Inside Loops Rule**

Updated the documentation for the Avoid SOQL/DML Inside Loops rule (_sf:AvoidSoqlInLoops_) to clearly communicate the supported configuration limits for method traversal depth.

Previously, the rule parameter documentation did not specify the recommended maximum value for the maxMethodTraversalDepth parameter, which could lead to unsupported or excessive configuration values being entered.

**Documentation Improvements**

The parameter description has been updated to clearly indicate the supported range for method traversal depth, helping administrators configure the rule appropriately.

The updated default guidance:

* MaxMethodTraversalDepth = 5
* MaxMethodVisitedCount = 200

**Outcome**

* Provides clearer guidance for configuring method traversal depth.
* Helps administrators understand the recommended operating limits for the rule.
* Improves usability of Quality Profile configuration.
* Reduces the likelihood of unsupported rule parameter configurations.

3. **Updated Guidance for Custom Field Requirement Configuration Rule**

Updated the documentation and messaging for the Custom Field Security in Standard Object rule (_sfmeta:CustomFieldSecurityInStandardObject_) to provide clearer guidance on the recommended approach for configuring required custom fields on Salesforce standard and shared objects.

Previously, the rule messaging did not clearly explain why marking custom fields as required at the schema level could have unintended consequences across different data entry mechanisms.

The following rule metadata has been updated:

* Title: Use the Page Layout to mark the custom field as required.
* Message: Use the Page Layout to mark the custom field as required.
* Description: Expanded to clarify that custom fields on standard and shared objects should be marked as required through page layouts rather than at the schema (system) level.

The updated guidance explains that using page layouts limits the requirement to users interacting through the Salesforce UI, while avoiding unintended impacts on other data entry points, such as:

* APIs
* Data Loader
* Apex
* Integrations

**Outcome**

* Provides clearer remediation guidance for Salesforce administrators.
* Encourages Salesforce best practices for configuring required custom fields.
* Helps prevent unintended validation issues across integrations and automated processes.
* Improves the usability and clarity of rule findings.

***

## CodeScan 26.0.15

**Release date:** 5 July 2026

### Summary

CodeScan 26.0.15 is comprised of the following 5 components:

* 1 New Feature
* 1 New Rule
* 1 Rule Enhancement
* 3 Fixes

Component details are listed in their corresponding sections within this document.

### New features

1. **CodeScan now has “salesforce-project-only” tags for Rules with SF queries**

**Description**

Several CodeScan rules perform queries directly against Salesforce to execute their analysis. These rules require an active Salesforce project connection and cannot be used in a standard static analysis context. To improve discoverability and filterability, the tag salesforce-project-only should be added to each of these rules.

The following rules require this tag:

* sfmeta:NcinoDuplicateLabels
* sfmeta:NcinoComponentNamingDuplicate
* sfmeta:NcinoIntUserConfig
* sfmeta:NcinoDeprecatedFields
* sfmeta:NcinoDuplicateLookupKeys
* sfmeta:NcinoFeeTemplateScreenSection
* sfmeta:NcinoNullLookupKeys
* sfmeta:NcinoProductFeatureNotExist
* sfmeta:NcinoProductFeatureSharing
* sfmeta:NcinoNullCollateral
* sfmeta:ExcessivePageLayout
* sfmeta:CheckSystemAdministrator
* sfmeta:CustomProfilesPermission

**Value**

Users working in non-Salesforce-connected environments are exposed to rules that will never produce valid results for their project type. By tagging these rules with salesforce-project-only, users can quickly filter them in or out of their rule sets, reducing noise and improving the overall rule browsing experience. It also makes it clearer to new users why certain rules may not be firing.

**Acceptance Criteria**

* The tag salesforce-project-only is added to all 13 rules listed above.
* The tag appears on the rule detail page for each affected rule in the CodeScan UI.
* Users can filter the rules list by the tag salesforce-project-only and only the 13 listed rules (and any others previously tagged) are returned.
* No existing tags on any of the affected rules are removed or modified.
* The tag is consistent in formatting (lowercase, hyphenated) with salesforce-project-only across all rules.
* A smoke test has been performed to confirm the tag is visible and filterable in a non-production environment before release.

We have verified that the tag "salesforce-project-only" has been added to all 13 rules, and that the tag is visible, consistent, and filterable in the CodeScan UI.

#### Test Scenarios Validated:

1: Tag presence — All 13 rules have "salesforce-project-only" tag

* sfmeta:NcinoDuplicateLabels
* sfmeta:NcinoComponentNamingDuplicate
* sfmeta:NcinoIntUserConfig
* sfmeta:NcinoDeprecatedFields
* sfmeta:NcinoDuplicateLookupKeys
* sfmeta:NcinoFeeTemplateScreenSection
* sfmeta:NcinoNullLookupKeys
* sfmeta:NcinoProductFeatureNotExist
* sfmeta:NcinoProductFeatureSharing
* sfmeta:NcinoNullCollateral
* sfmeta:ExcessivePageLayout
* sfmeta:CheckSystemAdministrator
* sfmeta:CustomProfilesPermission

<img src="../../../../.gitbook/assets/unknown (135).png" alt="" height="386" width="594">

2: Tag visible on rule detail page for each affected rule

<img src="../../../../.gitbook/assets/unknown (136).png" alt="" height="312" width="624">

3: Filter by "salesforce-project-only" returns all 13 rules

<img src="../../../../.gitbook/assets/unknown (141).png" alt="" height="365" width="562">

4: No existing tags removed or modified on any of the 13 rules

5: Issue got triggered for a random rule, working as expected. Hence closing this user story.

<img src="../../../../.gitbook/assets/unknown (142).png" alt="" height="320" width="578">

### New rules

1. **New CodeScan Metadata Rule: “Communities With Guest Access”**

{Rule ID: sfmeta:CommunityGuestUserAccess}

**Description**

Identify Salesforce Experience Cloud communities (Network metadata) that allow guest user access and correlate them with associated Guest User Profile metadata to detect excessive permissions (object, field, or Apex access). The rule flags communities where unauthenticated users may access or modify sensitive data.

**Hypothesis**

If a community allows guest access and the associated guest user profile has elevated permissions, then sensitive data or functionality may be exposed to unauthenticated users, leading to potential data breaches or unauthorized actions.

#### EXACT CONDITIONS TO FLAG

A. Object-Level Permissions

From:

\<objectPermissions>

Flag if ANY of the following:

* allowRead = true on standard objects:
* Account
* Contact
* Lead
* User
* OR any custom object (\_\_c)

OR

* Any of these are true:
* allowCreate = true
* allowEdit = true
* allowDelete = true

B. Field-Level Access (Sensitive Data Exposure)

From:

\<fieldPermissions>

Flag if:

* readable = true for sensitive fields like:
* Contact.Email
* Contact.Phone
* Lead.Email
* Any field matching patterns:
* \*Email\*
* \*Phone\*
* \*SSN\*
* \*Password\*

This is your PII exposure condition

C. Apex Class Access (Public Logic Exposure)

From:

\<classAccesses>

Flag if:

\<enabled>true\</enabled>

Especially risky if:

* Classes expose:
* @AuraEnabled
* REST endpoints

Parameters should be displayed as shown below:

<img src="../../../../.gitbook/assets/unknown (143).png" alt="" height="165" width="624">

Note: Regarding fields, the functionality should work as PII rule.

**Value / Purpose**

* Detects real-world data exposure risks from misconfigured guest access
* Prevents unauthenticated access to sensitive objects and fields
* Ensures secure configuration of Experience Cloud communities
* Reduces risk of public data leaks and compliance violations
* Provides context-aware, high-confidence vulnerability detection

**Acceptance Criteria**

Name: Community Guest User Has Excessive Permissions\
Key: CommunityGuestUserAccess

\
**Description**: This rule identifies Salesforce Experience Cloud communities that allow guest access and where the associated Guest User Profile has elevated permissions such as object-level permissions (read, create, edit, delete), field-level access to sensitive data, or Apex class access. This may expose sensitive data to unauthenticated users.

Type: Vulnerability\
Severity: Critical\
Message: Guest user profile has elevated permissions in a community, which may expose sensitive data or allow unauthorized actions.

\
Tags: salesforce, security

CWE : 732

Remediation: 15 Minutes

{% hint style="info" %}
NOTE: This is a project-level rule.
{% endhint %}

**Verification**: We have verified the new Salesforce Metadata rule "CommunityGuestUserAccess" (Communities With Guest Access) and have validated via the following scenarios:

* Rule correctly detects communities with guest access enabled.

<img src="../../../../.gitbook/assets/unknown (144).png" alt="" height="405" width="624">

* Flags guest user profiles with elevated object-level permissions (read, create) on standard objects.

<img src="../../../../.gitbook/assets/unknown (145).png" alt="" height="350" width="624">

* Flags guest user profiles with elevated object-level permissions (read, create) on custom objects.

<img src="../../../../.gitbook/assets/unknown (146).png" alt="" height="343" width="624">

* Identifies sensitive/PII field-level access (Email, Phone, SSN patterns) on guest profiles.

<img src="../../../../.gitbook/assets/unknown (147).png" alt="" height="344" width="624">

* Detects enabled Apex class access on guest profiles.

<img src="../../../../.gitbook/assets/unknown (148).png" alt="" height="345" width="624">

* Configurable parameters (Sensitive Fields, Include Custom Objects) work as expected.

<img src="../../../../.gitbook/assets/unknown (149).png" alt="" height="346" width="624">

&#x20;

<img src="../../../../.gitbook/assets/unknown (150).png" alt="" height="344" width="624">

* Rule severity correctly classified as Critical Vulnerability.

<img src="../../../../.gitbook/assets/unknown (151).png" alt="" height="318" width="624">

* Above scenarios verified with Comparison branch as well, work as expected.

<img src="../../../../.gitbook/assets/unknown (152).png" alt="" height="341" width="624">

* Re-run & Run manual verified regarding the new changes, both work as expected.

**Notes**:

* To get the rule triggered correctly, make sure to add “Network” in codescan.cloud.packageTypes and “network” & “profile” in sonar.sfmeta.file.suffixes in project settings.
* To give guest users access to the site's APIs, enable “Allow guest users to access public APIs” in Salesforce> Setup > all Sites > Workspaces > Administration > Preferences (or Builder > Settings > Public access)

<img src="../../../../.gitbook/assets/unknown (153).png" alt="" height="314" width="624">

* To take away guest users access to the site's APIs, disable “Allow guest users to access public APIs” in Salesforce> Setup > all Sites > Workspaces > Administration > Preferences (Also verify Builder > Settings > Public access is disabled)
* For custom sensitive/PII field-level access, configure “Filed Name” in the rule parameters. (Field name and Field label can be different, get field name from sf org)

All verification use cases passed successfully, the rule is working as expected, and no issues were reported during verification.

### Rule enhancements

1. **Enhanced logic in CodeScan Apex rule “Unused Formal Parameter” to address common false positives {Rule ID: sf:UnusedFormalParameter}**

**Description**

Several customers had reported false positives associated with this rule. Upon analysis, we determined that at the Salesforce level, when parameters are consumed as SOQL bind variables inside a dynamically built query string, these parameters are generally used (and resolved from local scope at runtime).\
\
CodeScan was flagging them because its bind-detection only covers the IN :var form passed as a direct argument — not as strings built through the QueryFactory chain.

As such, we enhanced the rule logic to ensure that the rule (sf:UnusedFormalParameter) will not raise a violation when a method parameter is referenced as a SOQL bind variable within a string passed to dynamic SOQL execution.

The rule shall recognize bind variable usage for operators such as =, !=, >, <, >=, <=, and IN.

Existing support for IN :variable patterns shall remain unchanged.

A violation shall still be reported when a method parameter is genuinely unused.

We have verified that the rule sf:UnusedFormalParameter no longer raises false positives for formal parameters consumed as SOQL/SOSL bind variables (:var) in dynamic query patterns including fflib\_QueryFactory and Database.query().

### Fixes

1. **Fixed grammatical error in CodeScan Project Summary Report**

**Description of issue:** Misspelling in Project Report

**Details**: When users access the second page of a CodeScan Project report, there was a grammatical error in the error message: "There is no any issues in the project analysis yet."

We have updated the error message to now display: “There are currently no issues in the project analysis.”

We have verified that the error messages have been properly updated to “There are currently no issues in the project analysis.” in the project reports. All reports are working as expected.

* Verified in the new project’s report

<img src="../../../../.gitbook/assets/unknown (154).png" alt="" height="349" width="452">

* Verified in the old project’s report

<img src="../../../../.gitbook/assets/unknown (155).png" alt="" height="312" width="399">

* Verified in the scheduled cron job reports

<img src="../../../../.gitbook/assets/unknown (156).png" alt="" height="412" width="416">

2. **Fixed issue with CSV Export where the "Status Marked By" Column was empty for Bulk Operations**

**Summary**

The "Status Marked By" column in the CSV Issue Export is empty when issue statuses are changed via bulk operations (api/issues/bulk\_change). The column works correctly when statuses are changed via single-issue operations (api/issues/do\_transition).

**Expected Result**

The "Status Marked By" column should display the name of the user who performed the bulk status change for all affected issues.

We analyzed the "Status Marked By” population logic and found that bulk status change records were being skipped due to a startsWith() check. Updated the logic to correctly process bulk change entries and populate the user information. With this logic change, this issue has been fully remediated.

**Scenarios Validated:**

1. Bulk status change to CONFIRMED – "Status Marked By" column correctly populated with the user name
2. Bulk status change to EXCEPTION – Column populated as expected
3. Bulk status change to FALSE\_POSITIVE – Column populated as expected
4. Bulk status change to ACCEPTED – Column populated as expected
5. Mixed bulk + single-issue transitions in same CSV export – Both reflect correct user names

<img src="../../../../.gitbook/assets/unknown (157).png" alt="" height="486" width="624">

6. Multiple bulk operations by different users – Each row shows the respective user who performed the action

<img src="../../../../.gitbook/assets/unknown (158).png" alt="" height="69" width="624">

&#x20;

<img src="../../../../.gitbook/assets/unknown (159).png" alt="" height="52" width="624">

&#x20;

<img src="../../../../.gitbook/assets/unknown (160).png" alt="" height="72" width="624">

7. Single-issue regression – No regression, column still works correctly for single transitions

<img src="../../../../.gitbook/assets/unknown (161).png" alt="" height="104" width="624">

8. Re-transition after bulk change – "Status Marked By" updates to the latest user

<img src="../../../../.gitbook/assets/unknown (158).png" alt="" height="69" width="624">

&#x20;

<img src="../../../../.gitbook/assets/unknown (159).png" alt="" height="52" width="624">

&#x20;

<img src="../../../../.gitbook/assets/unknown (160).png" alt="" height="72" width="624">

9. Issues with no status change – "Status Marked By" appropriately empty only for untouched issues - OPEN Status

<img src="../../../../.gitbook/assets/unknown (165).png" alt="" height="173" width="624">

Verified the same scenarios with Root-level admin, working as expected.\
Verified the same scenarios with PR, working as expected.

<img src="../../../../.gitbook/assets/unknown (166).png" alt="" height="122" width="624">

3. **Fixed issue of user experiencing 500 error when using the api/rules/create endpoint**

**Summary**

When creating a custom rule using the `api/rules/create` endpoint, the user would receive a 500 error even when providing all the documented required fields from the API documentation.

**Expected Result**

The API is expected to give a 200 response and return the details of the created rule. The user should immediately be able to see their custom rule in the rule list on the CodeScan Cloud platform.

**Scenarios Validated**

* Reproduced the original 500 internal server error when calling the Create Rule API

<figure><img src="../../../../.gitbook/assets/image (2) (1).png" alt="" width="375"><figcaption></figcaption></figure>

* Post-fix, the API call executes successfully — able to create custom rules via the API without errors.

<figure><img src="../../../../.gitbook/assets/image (1) (1).png" alt="" width="375"><figcaption></figcaption></figure>

* Verified the created custom rule is functional — issues are triggered as expected when the custom rule is activated.

<figure><img src="../../../../.gitbook/assets/image (5662).png" alt=""><figcaption></figcaption></figure>

***

## CodeScan 26.0.14

**Release date:** 28 June 2026

### Summary

CodeScan 26.0.14 is comprised of the following components:

* 1 Fix

Component details are listed in their corresponding sections within this document.

### Fixes

1. **Resolved CI Jobs Analyzing Entire Codebase Instead of Delta Changes**

Fixed an issue where CodeScan CI jobs could analyze the entire repository instead of only the files modified in the current pull request or commit.

Previously, delta analysis was not consistently applied in certain CI execution scenarios, causing CodeScan to process all files in the repository. This could result in longer analysis times, increased resource consumption, and findings unrelated to the current code changes.

**Behavior**

* CI jobs now correctly analyze only the files included in the current delta (changed files).
* Delta analysis is consistently applied across supported CI integrations.
* Unmodified files are excluded from analysis when delta scanning is enabled.
* Analysis execution time and resource utilization are reduced for incremental scans.
* Results are focused on issues introduced or affected by the current changes.

**Outcome**

Improves CI pipeline performance and ensures analysis results remain relevant to the code changes being reviewed.

***

## CodeScan 26.0.13

**Release date:** 21 June 2026

### Summary

CodeScan 26.0.13 is comprised of the following 6 components:

* 0 New Features
* 1 Application Enhancement
* 1 New Rule
* 2 Rule Enhancements
* 0 Rule Deprecations
* 2 Fixes

Component details are listed in their corresponding sections within this document.

### Enhancements

1. **Enhanced CSV Export Reporting for Issues and Security Hotspots**

Enhanced CSV export reporting for both Issues and Security Hotspots to provide additional information for ownership tracking, exception management, auditing, and compliance reporting.

Previously, CSV exports contained limited information, requiring users to manually retrieve assignment, severity, and exception details from within the CodeScan application.

**New Export Fields**

Issue and Security Hotspot CSV exports now include:

* Severity
* Assigned To
* Assigned Date
* Exception Expiry Date
* Exception Reason

Exported data reflects the current state of issues and hotspots at the time of export.

**Exception Reason Tracking Improvements**

Issue exception reasons are now stored separately from standard issue comments, improving traceability and reporting accuracy.

Previously, exception reasons for Issues were stored using the same change type as standard comments, making it difficult to distinguish exception justifications from normal discussion history.

**Reporting Improvements**

The enhanced exports provide greater visibility into:

* Severity classification
* Ownership and assignment history
* Exception lifecycle management
* Expiring exceptions
* Compliance and audit reporting activities

Issue CSV exports now clearly distinguish between:

* Issue Comments
* Exception Reasons

Fields are clearly labeled and consistently formatted within the generated CSV files.

The updated exports provide users with improved visibility into severity, ownership, exception status, and exception lifecycle details, making it easier to perform external analysis, compliance reviews, and governance activities.

**Outcome**

* Improves auditability and compliance reporting.
* Provides greater visibility into issue and hotspot ownership.
* Simplifies exception tracking and lifecycle management.
* Reduces the need to manually gather information from multiple areas of the platform.
* Enhances offline analysis and reporting workflows.

### New rules

1. **Connected App Missing Description**

Added a new Salesforce Metadata rule to identify Connected Apps that do not have a defined description in metadata.

Connected Apps without descriptions can be difficult to govern because administrators may not have enough context about the app’s purpose, ownership, or access usage.

**Rule Details**

* Rule key: _ConnectedAppMissingDescription_
* Type: Code Smell
* Default Severity: Major
* Remediation effort: 2 minutes
* Tags: salesforce

**Behavior**

The rule raises a violation when a Connected App metadata file does not contain a valid description.

Violations are raised when the description is:

* Missing
* Empty
* Self-closing
* Commented out
* Whitespace-only
* Defined only in an unrelated nested location

The rule does not raise a violation when a valid description is present, including descriptions with multiline text or special characters.

**Message**

_Connected App does not have a description defined. Add a description for better governance and traceability._

**Outcome**

* Improves governance and documentation of Salesforce Connected Apps.
* Helps identify orphaned, unmanaged, or poorly documented integrations.
* Supports security audits and compliance reviews.
* Provides better visibility into app purpose and ownership.

### Rule enhancements

**1. Improved Rule Engine Stability and Error Handling**

Improved the stability and resilience of Apex rule execution by addressing multiple edge cases that could result in internal exceptions being exposed in analysis logs.

Previously, certain rule evaluation scenarios could generate internal exceptions during analysis, resulting in Java stack traces being written to logs. Although analysis often completed successfully, these errors could lead to incomplete rule evaluation and reduced confidence in results.

Edge cases addressed:

* _SOQL Injection Rule Stability_

Improved handling of Apex data-flow analysis scenarios that could previously result in internal type-casting exceptions during rule evaluation.

* _LocaleInOldApiRule Stability_

Improved handling of chained method invocations such as DateTime.now().format() to prevent internal rule execution errors while analyzing valid Apex code.

* _Defensive Null Handling Across Rule Execution_

Enhanced null-safety handling for multiple Apex rules, including:

* Unescaped Output
* SOQL Injection
* Avoid SOQL in Loops

Additional validation and defensive checks were introduced to ensure rule execution can safely handle unresolved AST and semantic-analysis paths without exposing internal exceptions.

**Outcome**

* Improves overall rule engine stability.
* Prevents internal implementation details from appearing in analysis logs.
* Reduces the risk of incomplete rule evaluation.
* Provides more reliable and professional analysis output.
* Improves confidence in analysis results for Apex projects.

2. **Enhanced Documentation for Sensitive PII Field Detection Rule**

Updated the documentation and guidance for the Identify Potential Sensitive PII Fields rule (sf:SecurePIIFields) to provide clearer information about the types of data covered by the rule and how organizations can extend detection coverage.

**Documentation Improvements**

The updated rule description now clarifies that certain standard Salesforce objects may contain sensitive personal information, including:

* Contact
* Lead
* User
* Account
* Person Account
* Opportunity

Examples of potentially sensitive data include:

* Names
* Email addresses
* Phone numbers
* Physical addresses
* Birth dates
* Other personal identifiers

The documentation also highlights the importance of protecting this information in accordance with privacy and security regulations such as:

* GDPR
* CCPA
* HIPAA

**Configuration Guidance**

Organizations can define additional sensitive field names through rule parameters, including:

* SSN
* Social\_Security\_Number
* Credit\_Card
* Passport

and other organization-specific fields that may contain regulated personal information.

**Outcome**

* Improves understanding of the rule's purpose and scope.
* Provides clearer guidance for identifying and protecting sensitive data.
* Helps organizations extend detection coverage to custom fields.
* Supports privacy, security, and compliance initiatives through improved rule documentation.

### Fixes

1. **Resolved SAML Login Issue with Uppercase Organization Domains**

Fixed an issue where users could be unable to log in when the organization's domain name contained uppercase letters.

Previously, the SAML login flow treated organization domains as case-sensitive. As a result, valid domains entered with uppercase or mixed-case characters could fail authentication, even though domain names should be handled case-insensitively.

**Behavior**

* Organization domain matching is now handled case-insensitively during SAML login.
* SAML connection creation now stores organization domain names consistently in lowercase.
* Domains entered in lowercase, uppercase, or mixed case are handled correctly.
* Leading and trailing spaces in domain input are handled safely.
* Invalid domains continue to be rejected as expected.

**Outcome**

* Improves SAML login reliability for organizations using mixed-case or uppercase domain entries.
* Aligns organization domain handling with standard case-insensitive domain behavior.
* Prevents valid users from being blocked due to domain capitalization differences.

2. **Resolved Salesforce Integration Error When Using Previous Test Run Results**

Fixed an issue that could prevent Salesforce integrations from running successfully when configured to use unit test results from a previous execution.

Previously, analyses configured with the _Use previous run_ option could fail while attempting to retrieve historical test execution data.

**Behavior**

* Corrected the retrieval of previous unit test execution results.
* Improved handling of Salesforce test coverage queries and historical test result lookups.
* Analysis now successfully reuses previously executed unit test results when available.
* Organizations without prior test execution history are handled gracefully.

**Outcome**

* Improves the reliability of Salesforce integrations using previously executed unit tests.
* Prevents failures caused by test result retrieval errors.
* Reduces unnecessary test execution by allowing the successful reuse of historical test results.
* Provides more resilient handling of organizations with limited or no prior test execution history.

***

## CodeScan 26.0.12

**Release date:** 7 June 2026

### Summary

CodeScan 26.0.12 is comprised of the following 8 components:

* 3 Application Enhancements
* 1 New Rule
* 1 Rule Enhancement
* 3 Fixes

Component details are listed in their corresponding sections within this document.

### Enhancements

1. **Instance-Level Severity Masking**

{% hint style="info" %}
NOTE: This feature is only available to customers who have a dedicated instance. It is not available for customers who are deployed on our SaaS multi-tenant instances.
{% endhint %}

Added support for instance-level severity masking, allowing CodeScan Administrators to centrally customize how severity labels are displayed across the platform while preserving underlying severity values, analysis behavior, and reporting logic.

Previously, severity labels were displayed using the default values throughout CodeScan and could not be customized at the instance level. This enhancement introduces centralized severity masking that is consistently applied across the Web UI, reports, exports, APIs, and IDE plugins.

**Behavior**

* Administrators can configure severity label mappings through the Admin UI.
* Severity masking settings are stored and managed at the instance level.
* Severity mappings are exposed through secure APIs and applied consistently across the platform.
* Custom severity labels are displayed throughout:
* Web UI
* Reports
* CSV exports
* SARIF exports
* IDE plugins
* Default severity labels are automatically used when no severity masking configuration exists.
* Changes are applied immediately without requiring a refresh.

<img src="../../../../.gitbook/assets/unknown (115).png" alt="" height="308" width="624">

**Supported Default Severity Labels**

* Blocker
* Critical
* Major
* Minor
* Info

**Validation**

* Validation is enforced at both API and UI levels.
* Invalid severity mappings are rejected with clear error messages.
* Only administrators can modify severity masking settings.
* Unauthorized users are restricted from making configuration changes.

**Functional Integrity**

Severity masking affects display labels only. The following behaviors remain unchanged:

* Underlying severity values
* Issue counts and metrics
* Quality Gate evaluations
* Severity-based sorting
* Severity-based filtering
* Analysis processing
* Reporting calculations
* Export generation
* SARIF standards compliance
* IDE plugin workflows
* Downstream integrations

**Outcome**

* Provides consistent severity representation across the entire CodeScan platform.
* Enables centralized governance of severity terminology.
* Reduces inconsistencies between Web UI, reports, exports, and IDE plugins.
* Preserves existing functionality and compatibility with integrations.

2. **Exception Expiry Notifications**

Added subscription-based exception expiry notifications for Issues and Security Hotspots, enabling users to receive automated reminders before approved exceptions reach their expiry date.

**Subscription Management**

Users can now manage exception expiry notification preferences through:

Profile → My Account → Notifications

Notification options are available in:

* Overall Notifications
* Project Notifications
* Project-level notification settings

Users can enable or disable exception expiry notifications based on their preferences.

**Reminder Notifications**

Subscribed users receive automated email reminders for Issues and Security Hotspots with approved exceptions.

Notifications are sent:

* One week before expiry
* One business day before expiry

Business-day scheduling is automatically applied.

**Notification Controls**

Notifications respect:

* User notification preferences
* Project notification settings
* User permission settings

Notifications are not sent for:

* Archived organizations
* Deleted projects
* Unsubscribed users

**Outcome**

* Helps teams proactively review exceptions before they expire.
* Reduces the risk of unnoticed expired exceptions.
* Improves compliance and governance processes.
* Provides users direct control over exception-related notifications.

3. **Rules Evaluation Export Report**

Added a new Rules Evaluation Export Report that provides visibility into all rules evaluated during a scan, including scans where no issues are detected.

**Behavior**

A new export option, CSV Rules Evaluation Report, is available from the More menu.

Users can select:

* Project
* Branch

and export a report containing all rules evaluated during the selected scan.

**Report Contents**

The report includes:

* rule\_key
* rule\_name
* rule\_language
* rule\_category
* rule\_severity
* issues\_found

Rules are included regardless of whether violations were detected.

**Outcome**

* Improves auditability and compliance reporting.
* Provides visibility into scan coverage.
* Allows users to validate rule execution even when no issues are found.
* Preserves historical accuracy based on the quality profiles used during the scan.

### New rules

1. **Connected App Uses High-Risk OAuth Scopes**

Added a new Salesforce Metadata security rule to identify Connected Apps configured with high-risk OAuth scopes that may grant excessive or persistent access to organizational data and APIs.

**Rule Details**

* Rule key: _ConnectedAppHighRiskScopes_
* Type: Vulnerability
* Default Severity: Major
* CWE: CWE-272
* Remediation effort: 10 minutes

**Behavior**

The rule analyzes Salesforce Connected App metadata and raises a violation when high-risk OAuth scopes are detected within the Connected App configuration.

The following OAuth scopes are currently identified as high-risk:

* full
* api
* refresh\_token

When one or more of these scopes are present, the rule reports the detected values in the violation message.

**Message**

_Connected App contains high-risk OAuth scopes: {scopes}. Review and restrict access._

**Outcome**

* Helps security teams identify over-privileged Salesforce integrations.
* Improves visibility into Connected Apps that may expose organizational data through excessive OAuth permissions.
* Encourages implementation of least-privilege access principles.
* Reduces the risk of unauthorized or persistent access through overly permissive OAuth scope configurations.

### Rule enhancements

1. **Enhanced Avoid Calling SOQL and DML Inside Loops Rule**

Enhanced the _sf:AvoidSoqlInLoops_ rule to optionally detect Salesforce platform methods that consume SOQL queries internally when executed within loops.

**New Parameter**

| Parameter         | Default | Description                                                          |
| ----------------- | ------- | -------------------------------------------------------------------- |
| checkInternalSoql | false   | Checks for methods with internal SOQL consumption used within loops. |

**Behavior**

When enabled, the rule identifies supported platform methods that may consume hidden SOQL queries inside loops, for example:

* Messaging APIs
* UserInfo APIs
* FeatureManagement APIs
* Approval APIs
* Flow invocation APIs
* ConnectApi operations
* Visualforce content APIs

Outcome

* Improves detection of governor limit risks.
* Identifies hidden SOQL consumption.
* Helps developers avoid query-limit violations.
* Preserves existing behavior unless explicitly enabled.

### Fixes

1. **GitHub Enterprise Integration Improvements**

Resolved multiple GitHub App integration issues affecting project creation, Pull Request analysis, and commit status reporting.

a. GitHub App Installation Flow

* Fixed an issue where organization members could receive a 404 error during GitHub App installation and project creation workflows.

b. Pull Request Analysis Scope

* Fixed an issue where PR analysis could process unrelated base branch files when the GitHub App lacked required permissions to retrieve changed PR files.
* Required permission (PR): Read

c. Commit Status Reporting

* Fixed an issue where CodeScan could not publish analysis status updates to GitHub Pull Requests due to insufficient GitHub App permissions.
* Required permission (Commit statuses): Read & Write

Outcome

* Improves GitHub project onboarding.
* Ensures PR analysis processes only changed files.
* Restores CodeScan status reporting on Pull Requests.
* Improves support for all types of environments.

{% hint style="info" %}
**GitHub App Permission Update**

As part of this release, we have updated the permissions required by the CodeScan GitHub App. GitHub will send a permission update request to any account or organization that has the CodeScan GitHub App installed.

\
The account or organization Owner should review and approve this request in GitHub:\
Settings → GitHub Apps

(or Applications → Installed GitHub Apps → CodeScan → Review Request)

\
Once the request is approved, no further action is required.
{% endhint %}

2. **Resolved User Invitation and Group Assignment Issues**

Fixed issues in the user invitation workflow where invited or re-created users were not being assigned correctly to organizations and default groups.

Previously:

* Users invited from an organization were not always added to that organization after signup.
* Users who were deleted or deactivated from the UI and later re-created were not added back to the default Members group.
* This could prevent invited users from accessing the expected organization context after completing signup.

**Behavior**

* New users now follow the invite link flow correctly after signup and are added to the intended organization.
* Email verification handling was updated so first-time signup flows redirect users through the invite workflow as expected.
* Re-created users are now added back to the default Members group after activation.
* Invite validation and post-login handling were improved to ensure organization and group membership are applied correctly.

**Outcome**

* Ensures invited users are added to the correct organization after signup.
* Restores default group assignment for users who are re-created after deletion or deactivation.
* Improves reliability of onboarding and access management workflows.

3. **Analysis Permission Validation Improvements**

Fixed an issue where users with valid scan permissions could receive unauthorized errors when executing analyses.

**Behavior**

* Improved user-level scan permission validation.
* Improved group-level scan permission validation.
* Corrected effective permission evaluation during analysis startup.

**Outcome**

* Prevents false authorization failures.
* Improves the reliability of project analysis execution.
* Ensures consistent permission enforcement across user and group access models.

***

## CodeScan 26.0.11

**Release date:** 24 May 2026

### Summary

CodeScan 26.0.11 is comprised of the following 10 components:

* 1 Application Enhancement
* 1 New Rule
* 8 Fixes

Component details are listed in their corresponding sections within this document.

### Enhancements

**1. Severity Selection for Custom Security Hotspots**

Added support for assigning severity levels when creating or editing custom Security Hotspot rules.

Previously, severity levels were available for standard Security Hotspot rules, but custom Security Hotspots did not provide a severity selection option. This created inconsistency in rule configuration and made it harder for users to prioritize custom hotspot findings.

**Behavior**

* Severity selection is now available during custom Security Hotspot rule creation.
* Severity can also be configured when editing custom Security Hotspots.
* Supported severity values include:
  * Blocker
  * Critical
  * Major
  * Minor
  * Info
* Custom Security Hotspots now follow the same severity flow as standard rules.
* Severity filters on the Rules page correctly return matching custom Security Hotspots.

**Outcome**

* Provides consistent severity configuration across standard and custom Security Hotspot rules.
* Improves risk prioritization for custom security findings.
* Enhances filtering accuracy and rule management usability.

{% hint style="info" %}
NOTE: Severity selection wasn’t available for custom Security Hotspots. To ensure consistency across standard and custom rules, we expanded functionality, and users can now select and assign a severity level during the creation and editing of custom Security Hotspots.
{% endhint %}

### New rules

**1. Avoid Plain Text Values in External Credential Parameters**

Added a new Salesforce Metadata security rule to detect plain text values in External Credential parameter values.

**Rule Details**

* Rule key: _sfmeta:ExternalCredentialPlainTextValue_
* Type: Vulnerability
* Default Severity: Critical
* CWE: CWE-798
* Remediation effort: 5 minutes

**Behavior**

The rule raises a violation when an External Credential metadata file contains a static plain text value in a _parameterValue_ field.

The rule does not raise a violation when:

* parameterValue uses a dynamic merge field reference.
* The sibling parameterName is Content-Type.
* The file does not contain any parameterValue fields.

**Message**

_Plain text value detected in parameterValue field. Use a dynamic merge field reference instead to avoid exposing sensitive credentials._

**Outcome**

Helps prevent sensitive credentials such as API keys, client IDs, and authentication tokens from being exposed in source control.

### Fixes

1. **Improved Handling for Invalid Base Branches in Comparison and Pull Request Analysis**

Fixed an issue where analyses configured with branch comparison or pull request parameters could create invalid comparison branches and display unclear errors when the specified base branch did not exist.

**Affected Parameters**

Comparison Analysis:

* sonar.comparison.base
* sonar.comparison.branch

Pull Request Analysis:

* sonar.pullRequest.branch
* sonar.pullRequest.key
* sonar.pullRequest.base

Previously, when an invalid or nonexisting base branch was provided:

* Analysis did not fail immediately.
* A 404 error appeared later in analysis logs.
* Invalid comparison or PR branches could still appear in the dashboard.
* Users received limited visibility into the root cause.

**Behavior**

* Analysis now validates base branch existence before proceeding.
* Comparison and PR branches are no longer created when the base branch is invalid or missing.
* Analysis fails gracefully with clear and verbose error messaging in logs.
* Failure occurs earlier in the analysis lifecycle whenever possible.

**Validation**

Validated across multiple integrations and analysis entry points, including:

* Sonar Scanner
* SFDX Scanner
* GitHub Analysis
* GitLab Analysis
* Salesforce Integration
* Bitbucket
* GitHub Actions
* Copado Integration
* Azure DevOps Pipelines
* IDE Plugin workflows

**Outcome**

* Prevents invalid branch artifacts from being created in the dashboard.
* Improves troubleshooting with clearer failure visibility.
* Provides more reliable branch comparison and pull request analysis behavior across integrations.

2. **Improved Validation for Comparison Branch Analysis Without Main Branch Baseline**

Fixed an issue in Salesforce Integration where comparison branch analysis could complete successfully even when the configured main branch had not been analyzed.

Previously, users could create and analyze comparison branches without a valid analyzed baseline branch. This resulted in inconsistent behavior where:

* The analysis appeared as successfully completed.
* Quality Gate and metric calculations could not be computed.
* The UI displayed the error:
  * _metric.level.NOT\_COMPUTED_

**Behavior**

* Comparison branch creation and analysis validation was improved to ensure a valid analyzed main branch exists before processing.
* Users are now prevented from creating comparison branches when the main branch analysis is incomplete or interrupted.
* Improved user-facing messaging was added for incomplete analysis states.
* Instead of displaying technical metric computation errors, the UI now shows a clearer status message:
  * _Branch is not yet analyzed_

**Validation**

Validated through Salesforce Integration workflows using scenarios where:

* Main branch analysis was not executed.
* Main branch analysis was interrupted.
* Comparison branch analysis was interrupted.

Confirmed that:

* Comparison branch analysis no longer proceeds without a valid baseline.
* Invalid comparison states are blocked correctly.
* User-facing messages are displayed consistently without metric computation errors.

**Outcome**

* Prevents inconsistent comparison analysis states.
* Improves reliability of branch comparison workflows.
* Provides clearer and more user-friendly error handling for missing baseline scenarios.

3. **Support for Special Characters in Salesforce Organization Names**

Fixed an issue where project creation could fail when Salesforce Organization Names contained special characters such as registered trademark (®) or trademark (™) symbols.

Previously, organizations using special characters in the Salesforce Organization Name could encounter the following error during project creation:

_Error attempting to apply attribute converter_

This could result in partially created projects with missing associated data such as issues, code, and analysis information.

**Behavior**

* Special characters in Salesforce Organization Names are now properly supported.
* UTF-8 safe handling was added for organization name processing and database conversion logic.
* Attribute conversion handling was improved to prevent failures during project creation.
* Input validation and sanitization were enhanced while preserving expected functionality.

**Validation**

Validated using Salesforce organizations containing special characters including:

* ®
* ™
* Other UTF-8 supported characters

Verified successful project creation without attribute converter failures or data inconsistencies.

**Outcome**

* Prevents project creation failures caused by special characters in organization names.
* Eliminates incomplete project records and reduces manual database cleanup.
* Improves onboarding reliability and overall customer experience.

4. **Resolved Salesforce Connection Deletion Issue with Special Characters in Connection Names**

Fixed an issue where creating a Salesforce connection using special characters in the connection name could trigger attribute converter errors and unexpectedly remove existing Salesforce connections from the application.

Previously, when users created a Salesforce connection with characters such as ® in the connection name:

* The create request failed with an attribute converter error.
* Existing Salesforce connections could disappear from the UI.
* The new connection was not created correctly.

**Behavior**

* Salesforce connection names now properly support special characters and UTF-8 input handling.
* Existing Salesforce connections remain unaffected during new connection creation.
* Attribute converter handling was improved to prevent unintended data impact.
* Validation and persistence behavior were stabilized for connection management workflows.

**Validation**

Validated by creating Salesforce connections using special characters including:

* ®
* ™
* Other supported UTF-8 characters

Confirmed that:

* New connections are created successfully.
* Existing Salesforce connections remain intact.
* No attribute converter errors occur in API or UI flows.

**Outcome**

* Prevents accidental removal of existing Salesforce connections.
* Improves reliability of Salesforce connection management.
* Enhances support for organizations using special characters in naming conventions.

5. **Resolved Duplicate Email Notifications and Organization Deletion Exceptions**

Fixed issues related to organization deletion workflows where duplicate email notifications and unexpected exceptions could occur during archive cleanup processing.

Previously, under specific conditions involving missing Quality Gate associations:

* Organizations could become inaccessible from the UI while still remaining in the database.
* Both success and exception notification emails could be triggered for the same deletion event.
* Instance Admin users were unable to fully remove affected organizations through the UI or API.
* Exceptions could occur during cleanup processing when Quality Gate data was missing.

The issue was identified in the Delete Archive Job flow, where:

* Exception emails were incorrectly triggered for all organizations instead of only failed deletions.
* Missing presence validation for Quality Gate data caused runtime exceptions during processing.

**Behavior**

* Email notifications are now triggered correctly based on actual deletion outcomes.
* Exception notifications are sent only for failed deletion scenarios.
* Additional validation checks were added before accessing Quality Gate data.
* Organization cleanup handling was improved to prevent inconsistent deletion states.

**Validation**

Validated organization deletion workflows under scenarios involving missing or invalid Quality Gate associations.

Confirmed that:

* Organizations are removed cleanly without residual inaccessible records.
* Duplicate email notifications no longer occur.
* No exceptions are triggered during archive cleanup processing.
* Instance Admin deletion workflows behave correctly.

**Outcome**

* Improves reliability of organization deletion workflows.
* Prevents inconsistent organization states between UI and database records.
* Reduces unnecessary exception notifications and administrative overhead.

6. **Resolved Stack Overflow Issue in Field Level Security Rule Analysis**

Fixed an issue where project analysis could become stuck or fail due to a stack overflow error in the Field Level Security rule during Apex analysis.

Previously, specific Apex files containing deeply nested or recursive method call patterns could trigger repeated recursive evaluation within the _FieldLevelSecurityRule_, resulting in:

* Stack overflow exceptions during analysis.
* Excessively long analysis execution times.
* Analysis workflows appearing stuck or unresponsive.

**Behavior**

* Improved handling of recursive and nested method traversal within the Field Level Security rule.
* Added safeguards to prevent stack overflow conditions during rule evaluation.
* Analysis now completes successfully for previously failing customer scenarios.

**Validation**

Validated using customer-reported files and additional large project analysis scenarios.

Confirmed that:

* Stack overflow errors no longer occur during analysis.
* Analysis workflows complete successfully without interruption.
* Existing Field Level Security rule detection behavior continues to function correctly.

**Outcome**

* Improves stability and reliability of Apex security analysis.
* Prevents analysis failures caused by recursive execution paths.
* Reduces risk of stalled or incomplete project analysis workflows.

7. **Fix for Incorrect "No Scan Access for Project" Error During Analysis Execution**

Fixed an issue where analysis jobs were failing to proceed and displaying the error message: **"No scan access for project"**.\
The access validation logic for analysis jobs was updated to correctly verify user scan permissions before initiating the scan process.

**Previous Behavior**

When users attempted to run an analysis on certain projects, the scan would not progress further and would fail with a **"No scan access for project"** error, even in scenarios where valid access should have been permitted.

**Validation**

* Verified analysis execution for users with valid scan permissions.
* Confirmed that the access validation logic correctly handles project-level scan authorization.
* Tested scenarios for both authorized and unauthorized users to ensure expected behavior.
* Ensured analysis jobs now proceed successfully when appropriate access is available.

**Outcome**

Users with valid project scan access can now successfully start and complete analysis jobs without encountering the erroneous **"No scan access for project"** failure. The fix improves reliability and accuracy of permission validation during scan execution.

8. Resolved “No Scan Access for Project” Error During Analysis Execution

Fixed an issue where project analysis could fail to start and remain stuck while displaying the error:

_No scan access for project_

**Previous Behavior**

When users attempted to run an analysis on certain projects, the scan would not progress further and would fail with a "No scan access for project" error, even in scenarios with valid access.

**Validation**

* Verified analysis execution for users with valid scan permissions.
* Confirmed that the access validation logic correctly handles project-level scan authorization.
* Tested scenarios for both authorized and unauthorized users to ensure expected behavior.
* Ensured analysis jobs now proceed successfully when appropriate access is available.

**Outcome**

Users with valid project scan access can now successfully start and complete analysis jobs without encountering the "No scan access for project" error. The fix improves reliability and accuracy of permission validation during scan execution.

***

## CodeScan 26.0.10

**Release date:** 17 May 2026

### Summary

CodeScan 26.0.10 is comprised of the following 2 components:

* 2 Fixes

Component details are listed in their corresponding sections within this document.

### Fixes

#### Resolved “No Scan Access for Project” Errors Caused by Expired Salesforce Tokens

Fixed an issue where users could encounter a “No scan access for project”/ “expired access/refresh token” error when running scans against Salesforce-connected projects after Salesforce authentication token expiration.

The issue affected environments using Salesforce connected app integrations where expired or invalid access/refresh tokens prevented scan authorization and project access validation.

**Outcome**

* Improved handling of expired Salesforce authentication tokens
* Restored scan access reliability for affected projects
* Reduced scan interruptions caused by token validation failures
* Improved compatibility with Salesforce authentication changes introduced in May 2026

#### Resolved Intermittent Delays in PR-Scoped EZ-Commit Analysis Jobs

Fixed an issue where PR-scoped EZ-Commit analysis jobs could intermittently remain in the preparing state for an extended period during the “Compute new coverage” step.

In affected scenarios, jobs scanning only a small number of Salesforce metadata files could take significantly longer than expected to complete, eventually resulting in a Start Job Timeout from AutoRABIT ARM™.

**Outcome**

PR-scoped EZ-Commit analysis jobs now complete the new coverage computation step reliably and within the expected processing time.

***

## CodeScan 26.0.9

**Release date:** 10 May 2026

### Summary

CodeScan 26.0.9 is comprised of the following 12 components:

* 1 New Feature
  * NOTE: This New Feature consists of 2 components
* 4 Application Enhancements
  * NOTE: 1 of the Application Enhancements consists of 2 components
* 2 Rule Enhancements
* 3 Fixes

Component details are listed in their corresponding sections within this document.

### New features

**1. Cross-File Analysis in IDE**

**a. Configurable Cross-File Analysis in IDE Extensions**

Introduced configurable Cross-File Analysis support in the IDE extension to improve rule accuracy for scenarios where analysis depends on context across multiple files.

Previously, the IDE extension performed file-wise analysis only, which could miss issues where logic was split across classes, triggers, or dependent files.

**Behavior**

When Cross-File Analysis is enabled:

* The engine traverses relevant files required by cross-file rules.
* Only issues related to the currently opened file are displayed in the IDE.
* Issues found in other files during traversal are used for context but not shown in the IDE panel.
* Traversal is rule-aware and profile-aware to avoid unnecessary scanning.

**Optimization**

* If a class file is opened, class files are prioritized first.
* If no cross-file rules are active in the Quality Profile, full traversal is skipped.
* Cross-file analysis is disabled by default to preserve performance.

**Outcome**

* More accurate detection for interdependent rules.
* Reduced missed violations in IDE analysis.
* Focused developer feedback without showing unrelated issues.

**b. Cross-File Analysis Controls in UI**

Added UI controls to enable or disable Cross-File Analysis from project-level settings.

**Project-Level Control**

Users can enable Cross-File Analysis for individual projects through:

Project Settings → General Settings → CodeScan → CodeScan Lang → Cross-file Analysis Control

**Outcome**

* Project teams can enable the feature only where needed.
* Improves usability and configurability of Cross-File Analysis.

### Enhancements

**1. Issue Exceptions Enhancements**

**a. Manual Expiry Date for Exception Issues**

Enhanced Exception issue handling by allowing users to manually set an expiry date when marking an issue as an Exception.

**Behavior**

Users can:

* Select any future expiry date.
* Leave expiry unselected, resulting in No Expiry.
* Override admin-configured default expiry duration.

**System Behavior**

* When the selected expiry date is reached, the issue transitions from Exception → Open.
* Issues with No Expiry remain in Exception status.
* Admin expiry setting changes do not affect issues with manually selected expiry dates.

**Validation**

Validated across UI, API, functional behavior, admin configuration interaction, auto-transition behavior, and bulk issue transitions.

**Outcome**

Improves flexibility and aligns Exception handling with existing hotspot expiry workflows.

**b. Auto-Assign Expiry Dates for Issue Exceptions**

Enhanced Exception issue handling by allowing Admins to configure automatic expiry dates based on issue severity.

**Admin Configuration**

Instance Admins can enable or disable auto-expiry and configure default expiry duration by severities:

* Blocker
* Critical
* Major
* Minor
* Info

**Behavior**

When enabled:

* Expiry date is calculated as current date plus configured severity duration.
* Expiry is assigned automatically when an issue is moved to Exception.
* Auto-assigned expiry is not editable at project or user level.
* Existing issues are not affected by later admin configuration changes.

**Validation**

Validated through UI, API, workflow transitions, invalid input handling, permissions, bulk assignment, time zone behavior, and regression testing.

**Outcome**

Standardizes SLA handling for exceptions and reduces manual administrative effort.

**2. Showing Invited Users in Members List with pending status**

We have enhanced user management by showing invited users in the Members list immediately after an invitation is sent:

<figure><img src="../../../../.gitbook/assets/image (4848).png" alt=""><figcaption></figcaption></figure>

Previously, invited users did not appear in the Members tab until they accepted the invitation, making it difficult for admins to track pending invites.

**Behavior**

* Invited users appear under Pending Invitations.
* Status is shown as Invited.
* Once accepted, status changes from Invited → Active Member.
* Empty state displays:\
  “No pending invitations. Invite new members to collaborate.”

**Validation**

Validated at organization level, including multiple invites, invite cleanup after 7 days, DB record creation, UI consistency, and status transition.

**Outcome**

Improves administrator visibility, reduces duplicate invite confusion, and provides clearer user management.

**3. Improved Error Messaging in Invite Module for Existing Users**

Enhanced flow where inviting a user who already exists in the organization displayed a generic error message:

_“An unknown error occurred”_

**Behavior**

The UI now displays the actual backend validation message, such as:

_“This email already exists in the organization”_

**Outcome**

Provides clearer feedback and reduces confusion during user invitations.

**4. Add Default Salesforce Metadata file suffixes to CodeScan for customers running DX projects**

**Description**

Previously, we only had default settings for files and projects using the metadata type.

This enhancement ensures that CodeScan defaults now cover all types in both metadata and source format.

**The new defaults are now:**

settings

object

profile

flow

workflow

permissionset

profileSessionSetting

sharingRules

profilePasswordPolicy

settings-meta.xml

object-meta.xml

field-meta.xml

profile-meta.xml

flow-meta.xml

workflow-meta.xml

permissionset-meta.xml

profileSessionSetting-meta.xml

sharingRules-meta.xml

profilePasswordPolicy-meta.xml

<figure><img src="../../../../.gitbook/assets/image (4849).png" alt=""><figcaption></figcaption></figure>

### Rule enhancements

**1. Added CVSS Scoring for Security Rules**

Enhanced selected security rules by adding standardized CVSS scoring.

**Rules Updated:**

* Avoid Using Unfiled Public Folders
* GitLeaks Secret Detection in Apex Files
* GitLeaks Secret Detection in Salesforce Metadata Files
* GitLeaks Secret Detection in Visualforce & Lightning Files
* Identify Potential Sensitive PII Fields
* Resource Injection
* Server Side Request Forgery
* Validate Flow Run Context Mode

**CVSS Details Added**

* Base Score
* Temporal Score
* Environmental Score
* Severity Rating
* Vector String, where applicable

**Validation**

Validated in rule details view and CVSS filters. No impact was observed on rule execution or detection logic.

**Outcome**

Improves severity visibility and helps users prioritize remediation more effectively.

**2. Enhanced AvoidDMLInLoops Rule with Interprocedural Analysis**

Rule key: sf:AvoidSoqlInLoops

Enhanced the Avoid DML/SOQL Inside Loops rule to detect violations across method calls, files, and nested execution paths.

Previously, some violations were missed when DML or SOQL was executed indirectly through methods called inside loops.

**Scenarios Now Supported**

* Recursive call paths
* Deep and nested method chains
* Cross-class traces
* Cross-file scenarios
* While-loop scenarios
* Transitive call chains such as A → B → C → SOQL/DML

**Outcome**

Improves rule accuracy and helps detect governor-limit risks that were previously missed.

### Fixes

**1. Resolved Tag Filter Issue on CodeScan Rules Page**

Fixed an issue where searching for a custom tag on the Rules page returned no results and showed a count of 0 unless additional filters were applied.

**Resolution**

Corrected tag filtering behavior, so matching rules appear immediately when searching by tag.

**Outcome**

* Accurate tag counts.
* Correct rule results.
* No need for extra filtering steps.

**2. UI Now Displays Actual Duplicate Project Key Message During Project Creation instead of Generic “Unknown Error” Message**

**Description**

While creating a project, if the entered project key already exists, the UI displays a generic error message: “An unknown error occurred”.

However, the actual API response in the Network tab contains a meaningful validation message stating: _“Could not create Project with key: ‘gitleaks’. A similar key already exists: ‘gitleaks’”_.

As such, we have enhanced the UI to now display the backend validation message instead of the generic error so users can clearly understand the reason for the failure.

<figure><img src="../../../../.gitbook/assets/image (4850).png" alt=""><figcaption></figcaption></figure>

**3. Resolved Blank Edit Project Settings Page for S3 Integration Projects**

Fixed an issue where the Edit Project Settings page appeared blank for S3 integration projects, and console errors were shown.

**Outcome**

Users can now open and update settings for S3-based projects, including memory allocation, without errors.

***

## CodeScan 26.0.8

**Release date:** 26 April 2026

### Summary

CodeScan 26.0.8 is comprised of the following 6 components:

* 2 Application Enhancements
* 4 Fixes
* 4 New GitLeaks specific rules introduced

Component details are listed in their corresponding sections within this release document.

### Enhancements

1. **Updated Bitbucket Integration to Use Workspace-Scoped Repository APIs**

Bitbucket integration was updated to replace deprecated repository APIs with workspace-scoped APIs.

Now CodeScan fetches repositories by:

1. Retrieving user workspaces
2. Fetching repositories per workspace
3. Aggregating results

**Outcomes:**

* Continued compatibility with Bitbucket API changes
* Failures due to deprecated endpoints prevented
* Improved reliability of repository fetching

**Validation:**

Verified the Bitbucket project analysis. Users are able to see the repos as expected, and the Project analysis and PR analysis are working as expected.

2. **Enhanced Parsing for Methods Named “void”**

Previously, the CodeScan parser wouldn’t process Apex methods named **void**.

**This enhancement:**

* Ensures accurate parsing of valid Apex code
* Improves analysis reliability

The parser enhancement to support Apex methods named void has been thoroughly validated by QA across multiple scenarios on the Preview instance.

**Positive Validation Scenarios:**

The following valid Apex patterns were tested and are now parsed correctly:

* Basic Cases
  * public void void() {}

Method with body statements

* Access Modifiers
  * private void void() {}
  * protected void void() {}
  * global void void() {}
* Modifiers & Combinations
  * public static void void() {}
  * public final static void void() {}
* Parameterized Methods
  * public void void(String name, Integer count) {}
* Annotations

@AuraEnabled public static void void() {}

* Exception Handling

Method containing throw statements

* Constructor + Method Coexistence

Class containing both constructor and method named void

* Multiple Methods

Classes with multiple methods including one named void

* Method Overloading

Multiple overloaded methods named void with different parameters

* Nested Structures

Method inside inner classes

* Test Classes

@IsTest classes with method named void

* Interface & Implementation Context

Class implementing interface along with method named void

* Formatting Variations

Extra spacing in declaration

Multiline method signatures

Inline and line comments within method declaration

**Negative Validation (Expected to Fail – Parser Strictness Maintained)**

The following invalid syntaxes were tested and correctly rejected:

* Missing method name
  * public void () {} → Parse error
* Duplicate return type
  * public void void void() {} → Parse error
* Missing parentheses
  * public void void {} → Parse error
* Invalid keyword as method name
  * public void class() {} → Parse error

These failures are expected and confirm that parser strictness is preserved.

**Conclusion**

* Parser now correctly supports void as a valid method name in Apex.
* All valid usage patterns are successfully parsed across different contexts.
* Invalid syntax continues to be rejected as expected.
* No regressions observed in parsing behavior.

### Fixes

1. **Improved Validation for Salesforce User Permissions During ECA Authentication**

Fixed an issue where users with insufficient Salesforce permissions could authenticate Salesforce successfully but encountered failures later during analysis.

**Resolution:**

* Permissions are now validated immediately after authentication
* Users without required permissions are blocked early with a clear error message

2. **Resolved 403 Error When Activating Rules in US Instance**

Fixed an issue where rule activation failed with a 403 Forbidden error in the US instance.

**Result:**

Rule activation now works consistently across environments

3. **Resolved “Component cannot be null” Error in Cross Object Formula Overuse Rule**

Fixed a runtime error occurring during PR and subset analyses when related metadata files were not included in the scan.

**Result:**

* Improved stability of rule execution
* Graceful handling of missing metadata

QA verified the fix in the Preview environment:

* Re-ran the same reproduction steps after the fix deployment
* Confirmed that the analysis completes successfully without any errors
* Overuse Rule now handles the scenario correctly when the parent .object-meta.xml is not part of analyzed sources

4. **Resolved False Positives in Field Level Security Rule for USER\_MODE Queries**

Fixed an issue where queries executed in USER\_MODE were incorrectly flagged.

**Result:**

* Eliminates false positives
* Aligns rule behavior with Salesforce FLS enforcement

The fix for handling AccessLevel.USER\_MODE has been validated across multiple scenarios on the preview Instance.

The following cases were tested and are no longer flagged, as expected:

* Direct usage of AccessLevel.USER\_MODE
* USER\_MODE via variable assignment
* USER\_MODE passed through method parameters
* USER\_MODE returned from methods
* USER\_MODE used in ternary expressions
* Formatting variations of USER\_MODE usage

This confirms that the rule now correctly recognizes USER\_MODE across different usage patterns and does not raise false positives when FLS is enforced by Salesforce.

#### New GitLeaks Rules in CodeScan

CodeScan has implemented new logic within the Rules Engine that can detect GitLeaks vulnerabilities. GitLeaks is a tool for detecting secrets like passwords, API keys, and tokens. We have extended this logic to cover Salesforce-specific languages and components.

The following rules are introduced:

1. **Rule Name:** GitLeaks Secret Detection in Apex Files\
   **Rule ID:** sf:ApexGitLeaksSecrets\
   This rule runs GitLeaks on Apex source files to detect hardcoded secrets such as API keys, passwords, OAuth tokens, and private keys. All standard and custom GitLeaks rules are applied, and detected issues are surfaced in CodeScan.
2. **Rule Name:** GitLeaks Secret Detection in Salesforce Metadata Files\
   **Rule ID:** sfmeta:MetadataGitLeaksSecrets\
   **Description:** GitLeaks Secret Detection in Salesforce Metadata Files: This rule runs GitLeaks on Salesforce Metadata files to detect hardcoded secrets such as API keys, passwords, OAuth tokens, and private keys. All standard and custom GitLeaks rules are applied, and detected issues are surfaced in CodeScan.
3. **Rule Name:** GitLeaks Secret Detection in Visualforce & Lightning Files\
   **Rule ID:** vf:VFLightningGitLeaksSecrets\
   **Description:** This rule runs GitLeaks on Visualforce source files to detect hardcoded secrets such as API keys, passwords, OAuth tokens, and private keys. All standard and custom GitLeaks rules are applied, and detected issues are surfaced in CodeScan.
4. **Rule Name:** GitLeaks Secret Detection in Javascript\
   **Rule ID:** cs-js:javascript-gitLeaks-secrets\
   **Description:** This rule runs GitLeaks on JavaScript files to detect hardcoded secrets such as API keys, passwords, OAuth tokens, and private keys. All standard and custom GitLeaks rules are applied, and detected issues are surfaced in CodeScan.

**Summary**\
These rules run GitLeaks on Salesforce source files to detect hardcoded secrets such as API keys, passwords, OAuth tokens, and private keys. All standard and custom GitLeaks rules are applied, and detected issues are surfaced in CodeScan.

**Availability:**\
This feature is currently available on **AUS and EU instances**.<br>

***

## CodeScan 26.0.7

**Release date:** 12 April 2026

### Summary

CodeScan 26.0.7 is comprised of the following 8 components:

* 3 New Features
* 1 Application Enhancement
* 4 Fixes

Component details are listed in their corresponding sections within this document.

### New features

**1. GitHub Apps Integration for GitHub Enterprise in CodeScan**

**Description**

Users of GitHub Enterprise can now connect their GitHub Enterprise organization to CodeScan using a GitHub App. This allows CodeScan to securely access repositories, receive webhook events, and perform code analysis without relying on personal access tokens or user-owned credentials.

**Benefit**

Because CodeScan can now integrate with GitHub Enterprise via a GitHub App, authentication is now more secure, scalable, and enterprise compliant. This reduces credential management issues while enabling reliable multi-repo and multi-org analysis.

**Value / Purpose**

* Enables enterprise-grade authentication aligned with GitHub’s recommended model.
* Supports secure, scalable access across multiple organizations and repositories.
* Improves compliance, auditability, and long-term maintainability of CodeScan’s GitHub integrations.

We have validated the GitHub Enterprise flow in CodeScan for the following scenarios and verify that all are working as expected:

* Main branch analysis
* Pull Request analysis
* Merge request analysis
* Run manual analysis
* Re-run analysis
* Schedule jobs analysis
* Delete analysis
* Rename analysis

For creating a GitHub App for an Enterprise account, users need to follow the steps outlined in the documentation [CodeScan GitHub Apps Integration (Technical Approach)](https://app.gitbook.com/o/vIHQCTOOUDcNoPic3AQi/s/9vAxMuDrkUkB4OXlH9CL/product-guides/codescan/codescan-integration/codescan-github-apps-integration-for-github-enterprise). Once completed, users need to create an ALM connection in the CodeScan application by providing the following details:

* App ID
* Client ID
* Client Secret

After successfully creating the connection with the GitHub Enterprise account, users will be able to run the analysis.

<figure><img src="../../../../.gitbook/assets/image (4817).png" alt=""><figcaption></figcaption></figure>

Please note these important TECHNICAL details:

1\. GitHub Apps Authentication Flow Change:

After implementing the GitHub Apps feature, the flow of authorization has changed for the user. First-time users will be navigated to the GitHub Apps installation page, where they need to Authorize and Install the app. Then, the user will be navigated to the CodeScan GitHub Integration pop-up to run the analysis.

2\. GitHub Apps - Token Refresh:

How it works:

* Before API calls, check if token expired
  * If expired, automatically refresh (generate new JWT → get new token)
* NOTE: We have updated all API call methods to support both OAuth and GitHub Apps, and verified that OAuth continues to work (it is backward compatible).
* Additionally, analysis execution was verified after 8 hours, confirming that the token refresh mechanism (every 8 hours) is functioning as designed.

**2. Added a new {Resolution} Status for Issues – “Exception”**

**Description**

We have introduced a new **Exception** status in the issue lifecycle that allows users to mark an issue as an approved exception when the organization decides not to remediate it due to valid business or technical reasons.

When an issue is moved to the **Exception** status, CodeScan captures and stores the justification for auditing and tracking purposes. The status appears alongside existing issue statuses and is visible in issue details, filters, and reports.

NOTE: The following description has been added to the Exception status: “The issue has an approved exception and will be re-reviewed until mitigated or upon exception expiry.“

**Benefit**\
Users are provided with a dedicated **Exception** status, allowing them to clearly differentiate between resolved issues and intentionally accepted risks. This improves issue tracking, compliance transparency, and auditability.

**Value / Purpose**

* Enables teams to formally document and track approved risk exceptions.
* Improves visibility and governance over issues that are intentionally not fixed.

Validated this new feature via the following scenarios and have verified that all scenarios are working as expected.

1.  Exception status is available in the status list in issues page.<br>

    <figure><img src="../../../../.gitbook/assets/image (4819).png" alt=""><figcaption></figcaption></figure>
2.  Issue status changed to Exception (through single assign and bulk assign).<br>

    <figure><img src="../../../../.gitbook/assets/image (4820).png" alt=""><figcaption></figcaption></figure>
3.  Issue status changed from Exception to Open (Rollback) (through single assign and bulk assign).<br>

    <figure><img src="../../../../.gitbook/assets/image (4821).png" alt=""><figcaption></figcaption></figure>
4.  Able to view the Exception status in CSV Issues export (in list and downloaded CSV).<br>

    <figure><img src="../../../../.gitbook/assets/image (4823).png" alt=""><figcaption></figcaption></figure>

    <figure><img src="../../../../.gitbook/assets/image (4824).png" alt=""><figcaption></figcaption></figure>
5.  Status visible in a single rule.<br>

    <figure><img src="../../../../.gitbook/assets/image (4825).png" alt=""><figcaption></figcaption></figure>
6.  Comments in Activity.<br>

    <figure><img src="../../../../.gitbook/assets/image (4825).png" alt=""><figcaption></figcaption></figure>

    Comments in the activity section for Exception can be deleted by the user (after these issues are moved into exception).<br>

    Also, users already assigned to issues will remain assigned, even when the issues are moved to exception (if they were assigned before or while moving the issues to exception).

**3. New Email Notifications alert admins when (Pre & Post) Project Analysis Errors occur**

**Description**

Currently, users receive email notifications primarily for Quality Gate results, but failures occurring during the **project analysis lifecycle** are not communicated. This enhancement aims to include **pre-analysis and post-analysis errors** via email subscriptions, so users can be proactively informed when analysis fails.

The scope includes:

* **Pre-Analysis Errors**
  * Queue setup failures
  * Branch does not exist
  * Salesforce authentication issues
  * Authorization token (Auth token) failures
* **Post-Analysis Errors**
  * Compute Engine (CE) job timeout
  * Cleanup job delays or long-running failures

When such errors occur, an email notification is triggered (based on user subscription preferences), providing high-level error details and guidance for resolution.

**Benefit**

Users are notified about analysis failures (both pre and post stages) via email, enabling them to quickly identify and resolve issues, reducing failed analysis cycles, improving system trust, and decreasing support dependency.

**Value / Purpose**

* Improves visibility into analysis failures beyond Quality Gate results
* Reduces turnaround time for issue resolution

Validated that users are able to receive the email notifications for pre/post analysis errors, and verified that these users are able to receive notifications as expected. Several examples have been provided below for illustrative purposes.

<figure><img src="../../../../.gitbook/assets/image (4827).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (4828).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (4829).png" alt=""><figcaption></figcaption></figure>

Please note these important TECHNICAL details:

1\. We have included the ability for users to Enable / Disable Subscription for Analysis Failure Notifications so that users can manage whether they need to receive failure alerts based on chosen preferences.

The system will leverage the **existing subscription-specific UI,** i.e., _**Profile > My Account > Notifications > Overall Notifications,**_ to allow users to opt in or opt out of analysis failure notifications.

<figure><img src="../../../../.gitbook/assets/image (4830).png" alt=""><figcaption></figcaption></figure>

User preferences will be persisted using APIs, and any changes will be applied immediately when resolving notification recipients for analysis failures.

**Benefit**

End users can independently manage their own subscriptions for analysis failure notifications,\
then notifications will be **more relevant at an individual level**, reducing alert fatigue while ensuring the right users stay informed.

**Value / Purpose**

* Empowers **all end users** to manage their own notification preferences.
* Reduces **unwanted or noisy alerts** from intermittent analysis failures.

**Acceptance Criteria**

* The **“Project analysis execution failures”** checkbox is available under **Overall Notifications** for all users.
* Users can **enable or disable** the checkbox to manage their personal subscription.
* The checkbox state **reflects the user’s current saved preference** on page load.
* Any change to the checkbox is **persisted immediately** via the notification subscription APIs.
* Subscription changes take effect **without page refresh**.
* Only users with the checkbox **enabled receive email notifications** when a project analysis execution failure occurs.
* Users with the checkbox **disabled do not receive** analysis execution failure notifications.
* Changes to the subscription are **applied immediately** during notification recipient resolution.
* Users subscribed to get the notification should receive emails for only the projects to which they have access. Users should not get mail notification for projects they are not part of.

The ticket “Enable / Disable Subscription for Analysis Failure Notifications” has been verified successfully.

* The user is able to view the option “Project analysis execution failure on my administered projects.”
* A checkbox is available alongside this option.
* The user can enable and disable the checkbox as expected without any issues.

Functionality is working as expected.

<figure><img src="../../../../.gitbook/assets/image (4831).png" alt=""><figcaption></figcaption></figure>

2\. Triggered Email Notifications are immediately sent to Subscribed Users on Analysis Failure, so they can be promptly informed and subsequently take action without waiting for manual checks or follow-up runs.

When an intermittent project analysis failure is detected, the system will **trigger notifications in real time**, resolve recipients using the **Notification Subscribers module**, and send **email notifications containing relevant project context and failure details**.

**Benefit**

Subscribed users are notified immediately when intermittent analysis failures occur; teams can **identify and address failures faster**, reducing downtime, re-runs, and uncertainty around analysis results.

**Value / Purpose**

* Provides **timely visibility** into intermittent analysis failures
* Ensures notifications are sent **only to subscribed users**
* Enables **faster troubleshooting and recovery**

### Enhancements

**1. Track Cursor IDE Usage in the VS Code Extension**

**Description**

In our previous release (CodeScan 26.0.6), we delivered a new CodeScan feature that captures the Cursor IDE usage details (User Name, IDE Type = Cursor, Timestamp) within CodeScan Cloud. This allows customers to track IDE adoption, user activity, and engagement trends alongside existing usage data. (You can find more details under “Track Cursor IDE Usage on CodeScan 'IDE USAGE' Page” within those release notes as well as our Knowledge Base.)

In this release, we have enhanced this capability within the IDE plug-in, which allows us to more precisely determine whether the user is currently on Cursor or VS Code. We then send this value to CodeScan Cloud.

1. Verified the Cursor plugin using the provided VSIX file across multiple file types: .cls, .page, .java, .js, .trigger, .css, .ts, and .cmp. Violations are displayed as expected.
2. Also verified the IDE Usage page, where Cursor usage is correctly reflected. We have tested and validated with multiple users and verified cross-user usage visibility is working as expected on the IDE Usage page.
3. Additionally, verified the VS Code plugin using the same VSIX file. Violations are displayed correctly for all supported file types, e.g., .cls, .page, .java, .js, .trigger, .css, .ts, .cmp, in the PREVIEW environment.
4. Confirmed that VS Code usage is accurately shown on the IDE Usage page and validated that cross-user usage visibility is also functioning as expected.

<figure><img src="../../../../.gitbook/assets/image (4832).png" alt=""><figcaption></figcaption></figure>

### Fixes

**1. Fixed issue with rule “Unescaped Error Message XSS” {Rule ID: sf:UnescapedOutput}**

**Summary**

Several customers were reporting a StackOverflowError for the rule “Unescaped Error Message XSS” {Rule ID: sf:UnescapedOutput}

Earlier, the Unescaped Output Rule was able to trace data flow through methods but not through assignment chains effectively. Due to missing/inefficient assignment data flow handling, the rule repeatedly re-entered isSanitized while resolving sanitization status for variables passed through assignments. This resulted in deep recursive calls and ultimately a StackOverflowError, instead of reporting a violation.

**Reproduction Analysis:**\
Initial attempts with small assignment chains did not reproduce the issue. The issue was successfully reproduced only with very deep assignment chains (\~5,000 assignments).

This indicates that:

* The problem is related to **depth of assignment traversal**
* Recursive evaluation of isSanitized leads to stack overflow at large depths

**Validation**

✔ Rule evaluation now terminates correctly without recursion overflow\
→ Verified. No StackOverflowError observed even for deep assignment chains.

✔ isSanitized now handles edge cases without re-entering indefinitely\
→ Verified. Deep assignment chains no longer cause recursive overflow.

As such, we confirm that the issue has been successfully remediated. The rule now handles deep assignment chains correctly and avoids infinite recursion in isSanitized, without causing a StackOverflowError.

<figure><img src="../../../../.gitbook/assets/image (4833).png" alt=""><figcaption></figcaption></figure>

**2. Fixed issue with rule “Avoid Cleartext Transmission of Sensitive Information”**

{Rule ID: sf:InsecureEndpoint}

**Summary**

Previously, the rule InsecureEndpointRule was throwing a ClassCastException due to an invalid cast from ClassNameDeclaration to VariableNameDeclaration when analyzing endpoint expressions involving enum/class references (e.g., MODE.ERASE).

**After the fix:**

* Proper type checking has been implemented before casting symbol table declarations.
* The rule now safely handles enum and class references without making incorrect assumptions.
* No runtime exceptions are observed during analysis.

**Result:**

* No ClassCastException observed.
* Rule executes as expected across all tested scenarios.

**3. Fixed issue with rule “Field Level Security Vulnerabilities” {Rule ID: sf:FieldLevelSecurity}**

**Summary**

Previously, the rule FieldLevelSecurityRule was throwing a NullPointerException when analyzing DML operations (Database.update) inside a trigger body due to the absence of an enclosing ASTMethodDeclaration. The failure was a NullPointerException caused by attempting to invoke findChildNodesWithXPath on a null methodDeclaration object within FieldLevelSecurityRule.

**After the fix:**

* Proper null handling for methodDeclaration has been implemented.
* The rule no longer assumes the presence of a method context.
* Trigger-based DML scenarios are now handled gracefully without runtime exceptions.

**Result**:

* No NullPointerException observed.
* Rule behaves as expected.

**4. Fixed issue with rule “Resource Injection”** {Rule ID: sf:ResourceInjection}

**Description**

Several customers were reporting a StackOverflowError for the rule “Resource Injection” {Rule ID: sf:ResourceInjection}. Based on the analysis of logs and review of implementation, we uncovered an infinite recursive call in the isSanitized method in the UrlSanitization.java and determined that this is the reason for the StackOverflowError.

Previously, the analysis stayed in Running state and logs showed a StackOverflowError for the mutual-recursion flow (methodA -> methodB -> methodA) with no exit condition, ending in req.setEndpoint(url) with the Rule Resource Injection. After the fix, the same code analyzes successfully, completes normally, and no StackOverflowError is observed in logs.

**Validation after fix:**

* Ran analysis on CodeScan
* Analysis completed successfully
* Analysis no longer remained in Running state
* StackOverflowError was no longer seen in logs

As such, we are reporting that this issue has been fully remediated.

***

## CodeScan 26.0.6

**Release date:** 29 March 2026

### Summary

CodeScan 26.0.6 is comprised of the following 5 components:

* 1 New Feature
* 4 Application Enhancements
* 1 Fix

Component details are listed in their corresponding sections within this document.

### New features

**1. CodeScan Audit Logs API**

**Description**

Currently, the Audit Logging API is available only for internal use by AutoRABIT. This new feature enables our customers to access audit logs via a secure, user-facing API (which is restricted to organization-level administrators with _Administer System_ permissions).

The API will allow these authorized org admins to view system and user activity events related to their organization, ensuring appropriate access controls and data isolation.

**Hypothesis**

If organization administrators are given access to audit logs for their organization, they will be better equipped to monitor platform usage, investigate issues, and meet internal governance or compliance requirements, reducing reliance on CodeScan support for routine operational visibility.

**Value / Purpose**

* Provides greater transparency and trust for enterprise and security-conscious customers.
* Empowers org admins to self-serve audit and usage insights without support intervention.
* Supports compliance, security reviews, and internal audits.<br>

**Audit log API**

For more details, refer to the [CodeScan API Documentation.](../../../../product-guides/codescan/codescan-api-documentation/)

### Enhancements

**1. Configurable Default User Role for SSO-Provisioned Users**

**Description**

Currently, users created via SSO are **always provisioned as CodeScan Standard Users**. This creates manual overhead for admins who need certain users to be assigned **Platform User** roles after login.

This new feature allows organization admins to configure the default CodeScan user role (Standard User or Platform User) for users provisioned via SSO, including UI updates in SSO setup, back-end role assignment logic, data model impacts, security considerations, and backward compatibility with existing SSO configurations.

**How It Works**

User type selection directly in the SSO/SAML configuration page to select either Platform Integration Users or Standard users.

<figure><img src="../../../../.gitbook/assets/image (45).png" alt=""><figcaption></figcaption></figure>

The following scenarios have been verified and are working as expected:

* **SAML Connection Creation (New Org)**
  * Created a SAML connection on a new organization.
  * Verified login with a user.
  * Result: User was able to log in successfully.
* **Platform User Login Validation**
  * Updated the user type to **Platform User**.
  * Logged in using a newly created user.
  * Result: Login was successful, and the user could access **only the My Account page**, as expected for Platform users.
* **Standard User Login Validation**
  * Updated the user type to **Standard User.**
  * Logged in using the new user.
  * Result: Login was successful as a **Standard User**.

Further, we verified the behavior for the previous user also, and it is working as expected via SAML authentication.

**2. Track Cursor IDE Usage on CodeScan 'IDE USAGE' Page**

**Description**

This CodeScan feature captures the Cursor IDE usage details (User Name, IDE Type = Cursor, Timestamp) within CodeScan Cloud, allowing customers to track IDE adoption, user activity, and engagement trends alongside existing usage data.

Additional details regarding the Cursor IDE usage data:

* Stored consistently with existing IDE usage records
* Viewable using existing filters:
  * Individual user
  * All users
  * Last X days
* Can be exported as CSV for reporting and analysis

Verified the Cursor IDE Usage on CodeScan in the page 'IDE USAGE' of the Administration and confirmed users are able to see the added Cursor symbol through the API call in the UI of the application. We also verified that existing behavior for VS Code and IntelliJ is working as expected.

<figure><img src="../../../../.gitbook/assets/image (46).png" alt=""><figcaption></figcaption></figure>

**3. Updated Filter Message for Security Hotspot CSV Export**

**Description**

When exporting Security Hotspots, if the user chooses a list of filters that do not match any security hotspots, the message displayed was: **"Security Hotspots not found."**

We have updated the message to provide greater clarity: **"No Security Hotspots have been found with the current filters."**

Verified the updated Security Hotspot export filter message.

* The message displayed is **“No Security Hotspots have been found with the current filters,”** instead of **“Security hotspot is not found.”**
* Validated exporting Security Hotspots by changing the status to **Acknowledged, Exception, Fixed, and Safe** — the exported count matches the respective status correctly.
* Validated exporting Security Hotspots with status **To Review** — the export shows the exact count of items currently in the **To Review** state.

All the above scenarios are working as expected.

<figure><img src="../../../../.gitbook/assets/image (47).png" alt=""><figcaption></figcaption></figure>

**4. Automatically generate Callback URL when adding ECA in Salesforce Org**

**Description**

Currently, while adding an ECA in Salesforce Org, the application does not provide a dynamically generated Callback URL for External Client App (ECA) configuration.

* Users are required to manually construct and enter the Callback URL in Salesforce during ECA setup. The system does not display the exact instance-specific Callback URL within the application, nor does it provide a copy-to-clipboard option.
* Users will assume the Callback URL as https://**\{{hostname\}}**.codescan.io, but the actual Callback URL that needs to be given while creating the ECA could be different.

This manual process increases the risk of:

* Typographical errors
* Missing or incomplete URL entries
* Configuration failures due to incorrect Callback URL
* Increased onboarding/support effort

**As such, we decided to enhance this feature by:**

* Automatically generating the Callback URL.
* Dynamically constructing it based on the selected/connected instance/environment (e.g., test, preview).
* Ensure correct and consistent formatting.
* Clearly display the generated Callback URL on the “Add Salesforce Org” screen.
* Make it visible at the point of ECA configuration.
* Provide a **“Copy”** button next to the generated URL.
* Allow one-click copying of the exact URL.
* Prevent manual typing errors.

Steps Taken

Implemented Callback URL button in the UI.

Added a custom tooltip, copy icon and copied label when user copies the URL

We have verified that **Callback URL** is displayed correctly, and the **Copy** button is working as expected.

<figure><img src="../../../../.gitbook/assets/image (48).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**NOTE:** When hovering over the Callback URL button, the notes are displayed. The notes do not disappear when clicking on the Callback URL. They only disappear when clicking anywhere else on the page. This is the expected behavior.
{% endhint %}

### Fixes

**Custom Rule creation validation update:**

1. Resolved an inconsistency between custom rule creation and update workflows. Previously, the update flow enforced stricter validation on the description field, restricting certain formats (e.g., descriptions containing HTTP/HTTPS protocols).\
   With this fix, the additional validation has been removed from the update flow. Users can now update rule descriptions with any valid content, including URLs or HTTP/HTTPS references, ensuring consistency with the rule creation behavior.

***

## CodeScan 26.0.5

**Release date:** 15 March 2026

### Summary

CodeScan 26.0.5 is comprised of the following 8 components:

* 4 Application Enhancements
* 1 New Rule
* 2 Rule Enhancements
* 1 Fix

Component details are listed in their corresponding sections within this document.

### Enhancements

**1. CSV ISSUE EXPORT – Added Issue Status User**

**Description**

Enhanced the Issues CSV export to include a separate column called “**Status Marked By**” that shows the user name of the person who marked the current status of an issue, so that auditors and users can clearly understand who last set or changed the issue’s status when reviewing exported data.

**Hypothesis**

If the CSV export includes the “Status Marked By” column with the corresponding username (or left empty when no status exists), then users will have better traceability and accountability when analyzing issues outside the platform, reducing ambiguity about ownership and status changes.

<figure><img src="../../../../.gitbook/assets/image (49).png" alt=""><figcaption></figcaption></figure>

**Value / Purpose**

* Improves transparency and auditability of issue status changes in exported reports.
* Enables teams and managers to identify responsibility and follow up more effectively.

Verified the following scenarios and confirmed that all are working as expected.

* Verified with multiple users, users getting updated as expected.
* Verified with root user - status marked by updated as administrator.
* Verified by removing org user, name is still shown in CSV - working as expected.
* Verified with deactivated user, name is still shown in CSV - working as expected.
* Verified with deleted user, the status marked by field is empty.

**2. CSV HOTSPOT EXPORT – Added Hotspot Status User**

**Description**

Enhanced the Security Hotspot CSV export to include a separate column called “**Status Marked By**” that shows the user name of the person who marked the current status of a hotspot, so that auditors and users can clearly understand who last set or changed the hotspot’s status when reviewing exported data.

**Hypothesis**

If the Hotspot CSV export includes the “Status Marked By” column with the corresponding username (or left empty when no status exists), then users will have better traceability and accountability when analyzing hotspots outside the platform, reducing ambiguity about ownership and status changes.

<figure><img src="../../../../.gitbook/assets/image (49).png" alt=""><figcaption></figcaption></figure>

**Value / Purpose**

* Improves transparency and auditability of hotspot status changes in exported reports.
* Enables teams and managers to identify responsibility and follow up more effectively.

Verified the following scenarios are all working as expected.

* Verified with multiple users, users getting updated as expected.
* Verified with root user - status marked by updated as administrator.
* Verified by removing org user, name is still shown in CSV - working as expected.
* Verified with deactivated user, name is still shown in CSV - working as expected.
* Verified with deleted user, the status marked by field is empty.
* Issues:
  * Also, verified that if user clicked on export after selecting the project and branch - only those security hotspots that are available for review are getting download (not the reviewed ones)
  * Also, if the user selects only certain reviewed options, all the reviewed getting downloaded.

**3. Enhanced CSV Export with Detailed Security Hotspot Statuses**

**Description**

Enhanced the CSV export for Security Hotspots to include the full set of hotspot statuses—**TO\_REVIEW, SAFE, FIXED, EXCEPTION, ACKNOWLEDGED**—so that the exported data accurately reflects the current review and remediation state instead of the simplified **To\_Review** and **Reviewed** statuses.

**Hypothesis**

If the CSV Security Hotspots export includes granular and accurate hotspot statuses, users will be able to perform better reporting, auditing, and compliance tracking without relying on the UI or manual interpretation.

**Value / Purpose**

* Provides **accurate and actionable data** in exports for security reviews and audits.
* Enables **better integration** with external reporting, GRC, and compliance tools.

Validated the CSV Security Hotspot Export with Detailed Statuses; below is the validation summary of the Exports:

* Verified CSV includes each of the listed statuses when present in results.
* Verified status values are exported accurately.
* Verified export remains consistent with UI status for the same hotspot set.
* Confirmed export works for mixed-status datasets and filters/sorting do not alter status values.

<figure><img src="../../../../.gitbook/assets/image (51).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (52).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (53).png" alt=""><figcaption></figcaption></figure>

**4. Added Closed Issue Statuses to CSV Reports**

**Description**

Currently, CSV reports do not clearly distinguish closed issue statuses, such as **Closed** and **Removed**. As such, we have enhanced the CSV export functionality to include these closed statuses explicitly in the Status column. The exported CSV now accurately reflects the latest lifecycle state of each issue, including closed states, ensuring consistency with what users see in the UI.

**Hypothesis:**

If CSV reports include detailed closed statuses (Closed, Removed), users will gain better visibility into issue resolution outcomes, enabling more accurate reporting, compliance tracking, and stakeholder communication. This will reduce manual effort in categorizing closed issues after export.

**Value / Purpose:**

* Improves reporting accuracy and transparency.
* Supports audit and compliance requirements with clear issue disposition tracking.

The enhancement for including closed issue statuses in CSV reports has been validated successfully.

1. **Status: FIXED**
   * When an issue status is manually changed to **FIXED** in the Issues view, the exported CSV report correctly displays the status as **FIXED** in the **Status** column.
2. **Status: CLOSED**
   * When the source code is modified to resolve the issue and a **new analysis is executed**, the issue is automatically transitioned to **CLOSED**.
   * The exported CSV report correctly reflects the status as **CLOSED**.
3. **Status: REMOVED**
   * When the **Quality Profile is modified** such that the rule generating the issue is removed or disabled, and a new **analysis is executed**, the issue status changes to **REMOVED**.
   * The exported CSV report correctly displays **REMOVED** in the **Status** column.

Concluding that the CSV export now accurately reflects the issues, including closed statuses (**FIXED, CLOSED, REMOVED**), ensuring consistency with the UI.

<figure><img src="../../../../.gitbook/assets/image (54).png" alt=""><figcaption></figcaption></figure>

### New Rule

**1. New Rule: “Locale Formats in API Versions pre-v45.0” {Rule ID: sf:LocaleInOldApi}**

**Description**

This rule finds locale methods in Apex classes with API versions below v45.0. Locale formats before Salesforce API v45.0 default to JDK format. Now, locale formats default to ICU. It is recommended to update all components using API versions prior to v45.0 or use locale-neutral methods.

Failure to upgrade to API v45.0 or above could result in date and time formatting issues, affecting user experience and functionality.

* **Issue Type**: Bug
* **Severity**: Major
* **Message**: Avoid Using JDK Locale Formats
* **Tags**: retired
* **Remediation**: 30 minutes

Please also refer to the following documentation on Salesforce Help:

[JDK Locale Format Retirement and the Enable ICU Locale Formats Salesforce Release Update](https://help.salesforce.com/s/articleView?id=000380618\&type=1) –

[Use Locale-Neutral Methods in Code](https://help.salesforce.com/s/articleView?id=xcloud.admin_locales_code_methods.htm\&type=5)

The rule sf:LocaleInOldApi was validated for the following methods:

* Date.format
* Datetime.format
* Date.parse
* Datetime.parse
* Date.toStartOfWeek

1. **Positive Validation (API Version < 45.0)**
   * Created Apex classes with API version 44.0 and used the above locale-dependent methods.
   * These cases are expected to be flagged since API versions prior to v45.0 rely on JDK locale formatting.
2. **Negative Validation (API Version ≥ 45.0)**
   * Created Apex classes with API version 45.0 and above using the same methods.
   * These cases are not expected to be flagged, since API v45.0+ uses ICU locale formatting by default.
3. **Verification Outcome**
   * The rule behavior was validated against the defined conditions.
   * Classes with API versions prior to v45.0 and using locale-dependent methods are considered for detection, while classes with API v45.0+ are treated as compliant.

<figure><img src="../../../../.gitbook/assets/image (55).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (56).png" alt=""><figcaption></figcaption></figure>

### Rule enhancements

1\. Enhanced data flow analysis logic in rule “Avoid Untrusted/Unescaped Variables in DML Query” {Rule ID: sf:SOQLInjection}

**Description**

**Scenario 1: Sanitized parameter still flagged**

* When a variable comes from a method parameter, the rule sometimes reports SOQL Injection **even if the variable is sanitized or overwritten later**.
* This happens because the rule uses **DataFlowNode**, which tracks where the variable originally came from.

**Scenario 2: “At least once” assignment not detected**

* DataFlowNode can detect whether an assignment is inside a condition.
* However, in some cases assignments happen **inside loops**, where the variable is still assigned at least once.
* DataFlowNode wasn’t originally designed to reliably confirm this loop behavior.
* Because of this limitation, these cases could not be properly handled and would likely result in producing false positives.

We remediated these issues with this fix, greatly improving the value of the data flow logic in tracing the vulnerability from sink to source.

Verified the following scenarios and confirmed that they are all working as expected.

* Verified error duplications are thrown - resolved (earlier)
* Verified whether a parameter is sanitized using escapeSingleQuotes but still flagged or not - after sanitized, no issue was thrown.

<figure><img src="../../../../.gitbook/assets/image (57).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (58).png" alt=""><figcaption></figcaption></figure>

* Verified when a variable is reassigned multiple times - the issue will be thrown based on the last assigned value.

<figure><img src="../../../../.gitbook/assets/image (59).png" alt=""><figcaption></figcaption></figure>

* Verified when a variable is sanitized first and later overwritten with random function. - error thrown.
* In a condition, Verified when a variable is sanitized first and later overwritten with random function. - error thrown.

<figure><img src="../../../../.gitbook/assets/image (60).png" alt=""><figcaption></figcaption></figure>

* Verified when a variable is assigned inside a loop before being used in the query. If the loop has non-sanitized parameters, then an issue is thrown.
* Verified when a user input flows through multiple helper methods before reaching the query. - trace throws error up to 5 params.

<figure><img src="../../../../.gitbook/assets/image (61).png" alt=""><figcaption></figcaption></figure>

**2. Added a new parameter to the rule “Test Class Names Should Include Test”** {Rule ID: sf:TestClassNaming}

**Description**

Several customers had reported that the CodeScan rule “Sf:testclassnaming” was producing false positives for classes containing “test”.

We verified the rule expression, and confirmed that we did not support the naming pattern PR\_TestClassName.

Instead, the rule supported only the following naming convention:\
TestClassName - prefix\
ClassNameTest - suffix\
ClassName\_Test - Underscore

As such, we enhanced this rule by adding a new parameter to Sf:testclassnaming to define allowed naming conventions.

The parameter is called allowedPatterns.

The description of the parameter is:

“A comma separated string of regular expressions matching allowed naming conventions for test classes.”

The default of this parameter is to use the preexisting current functionality of the rule.

Further, we decided that the parameter field should never be empty.

The value of this parameter is providing customers with the flexibility to add any patterns that they allow as acceptable naming conventions without restriction to our logic.

Validated the fix for the Sf:testclassnaming rule by verifying the following scenarios:

* Able to see the configurable parameter allowedPatterns (comma-separated regex list) to support custom naming conventions.
* Default behavior remains unchanged.
* Validation ensures parameter cannot be empty.
* Particular regular expressions given in the allowed parameters skip the violations accordingly.

<figure><img src="../../../../.gitbook/assets/image (62).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (63).png" alt=""><figcaption></figcaption></figure>

### Fixes

**1. Set default value to “false” for “is\_archived” column in organizations table.**

**Summary of Issue**: Several customers were reporting an issue where users were unable to log in via SAML after their instance was upgraded to 26.0.3\
\
**Cause of Issue**: During our analysis, we identified that, as part of the upgrade process, a database field was unintentionally set to NULL instead of the defined default value. This disrupted the login via SAML.

**What was done to resolve**: A query was run to update the Null value to the default value.

**What we did to prevent it from happening again**: We have documented the corrective measures required to prevent this scenario in future upgrades. These improvements will be incorporated in an upcoming release to further strengthen the reliability of the upgrade process

Verified the database for the orgs table, confirming that the “is\_archived field” is not NULL, and that DBAs are able to see the value set as **false** for all organizations in the environment.

Also verified that users who login with SAML are unblocked, which we confirmed by creating a new SAML connection on a new organization. All users are able to log in successfully without any issues.

***

## CodeScan 26.0.4

**Release date:** 1 March 2026

{% hint style="info" %}
As of release 26.0.4, CodeScan has adopted the External Client App (ECA) flow for Salesforce, replacing our existing Connected Apps flow.

Key points:

1. If you have an existing Salesforce org registered, you are using the existing Connected App flow. No action is required at this time, and your analyses will run as expected.
2. Please note that any new Salesforce org you wish to register in CodeScan must use the new [local ECA flow](../../../../product-guides/codescan/getting-started/connection-to-salesforce-with-eca.md).
3. Please note that if your existing Salesforce orgs need to be reattached, if your tokens expire, or after Sandbox refresh, your Connected App flow will no longer work, and you will need to re-register your org using the[ local ECA flow](https://knowledgebase.autorabit.com/product-guides/codescan/getting-started/connection-to-salesforce-with-eca). Please note that in these circumstances, your comparison branches in Salesforce will need to be set up again.
{% endhint %}

### Summary

CodeScan 26.0.4 is comprised of the following 2 components:

* 1 Application Enhancement
* 1 Fix

Component details are listed in their corresponding sections within this document.

### New features

There are no New Features in this release.

### Enhancements

**1. Salesforce External App Connection**

**Description**

To align with Salesforce Spring ’26 security requirements, CodeScan now offers an authentication flow for External Client Apps (ECA).

What’s changed:

* CodeScan now supports Salesforce’s updated authentication standards for External Client Apps.
* Connectivity remains seamless once authentication is configured.

Customer Action Required:

* When adding new Salesforce orgs via External Client Apps, the following needs to be provided:
* Client ID
* Client Secret

What stays the same:

* No changes to core CodeScan functionality.
* No changes to user workflows after successful authentication.

This update ensures continued secure and compliant integration with Salesforce orgs under updated platform security requirements.

For more detailed information, please review AutoRABIT’s published article “Salesforce OAuth External Client App (ECA) Transition” at [https://knowledgebase.autorabit.com/fundamentals/announcements/salesforce-oauth-external-client-app-eca-transition](https://knowledgebase.autorabit.com/fundamentals/announcements/salesforce-oauth-external-client-app-eca-transition)

### New rules

There are no New Rules in this release.

### Rule enhancements

There are no Rule Enhancements in this release.

### Rule Deprecations

There are no Rule Deprecations in this release.

### Fixes

1\. Fixed issue with data flow analysis logic in rule “Avoid Untrusted/Unescaped Variables in DML Query” {Rule ID: sf:SOQLInjection}

**Description**

We identified an issue in CodeScan with the Data Flow Trace for a SOQL injection rule, where the trace repeatedly shows the same assignment instead of a clean, non-duplicated trace.

<figure><img src="../../../../.gitbook/assets/image (101).png" alt=""><figcaption></figcaption></figure>

We determined the root cause of the issue and updated the rule logic accordingly. With this fix, this issue is now fully remediated.

Verified the following scenarios and report that the rule is now working as expected.

* Verified for duplicated traces: verified along with test instance\
  in preview: no duplicated traces

<figure><img src="../../../../.gitbook/assets/image (102).png" alt=""><figcaption></figcaption></figure>

***

## CodeScan 26.0.3

**Release date:** 15 February 2026

### Summary

CodeScan 26.0.3 is comprised of the following 5 components:

* 1 New Feature
* 2 Application Enhancements
* 1 New Rule
* 1 Fix

Component details are listed in their corresponding sections within this document.

### New features

**1. Expiry Dates for Exception Status on Security Hotspots**

**Description**

The Exception Status has previously been added to the CodeScan Security hotspots.

This new feature allows for configurable expiry dates for the Status.

The user wants to add the status with an expiry date so when changing the hotspot status, they can supply a date when the issue will reopen as “To review”.

Default will be no expiry. It will stay in the Exception Status until it is moved manually or given an expiry date.

**Acceptance Criteria**

* The ability to add an expiry date to the Security Hotspot resolution
* The HotSpot needs to return to “to review” status when the expiry date is reached.
* The expiry is optional and configurable; further, it can be any date in the future.
* The Expiry date selector can be the same style as found in the issues page under creation date

Verified the Security Hotspot Exception expiry behavior from the CodeScan UI on Staging Environment.

* Users can optionally set an expiry date while changing a hotspot status to **Exception**.
* Hotspots without an expiry remain in **Exception** status.
* Hotspots with an expiry date automatically reappear in “**To review**” after the expiry is reached.

<figure><img src="../../../../.gitbook/assets/image (4773).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (4774).png" alt=""><figcaption></figcaption></figure>

Also verified the scheduled job functionality for the Security Hotspots.

* Security Hotspots marked as **Exception** remain unchanged when no expiry date is provided.
* When an expiry date is set, the scheduled job automatically transitions the hotspot back to “**To review**” after the expiry is reached.

<figure><img src="../../../../.gitbook/assets/image (4775).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (4777).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (4778).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (4779).png" alt=""><figcaption></figcaption></figure>

### Enhancements

**1. CVSS Metrics: Advanced Calculations**

**Description**

The current descriptions of our vulnerabilities do not contain the metrics for CVSS. There are multiple variables that determine a CVSS score and with this update, users will now be able to see this level of detail.

Use the following vulnerability rule values in CodeScan to provide all necessary inputs for calculating the CVSS score.

Vulnerability Rule Details

Rule Title: Array is Stored Directly

Rule Name: sf:ArrayIsStoredDirectly

Type: Vulnerability

Language: Apex

Description:

Constructors and methods receiving arrays should clone objects and store the copy.

This prevents future changes from the user affecting the internal functionality.

See

MITRE, CWE-374 - Passing Mutable Objects to an Untrusted Method

CERT, OBJ06-J. - Defensively copy mutable inputs and mutable internal components

CERT, OBJ13-J. - Ensure that references to mutable objects are not exposed

Rule Message: (Not specified)

Severity Level: Major

Example:

public class Foo {

private String \[] x;

public void foo (String \[] param) {

this.x=param; //Bad: don't do this, make a copy of the array at least.

}

}

Tags: cwe, cert, unpredictable

Remediation Effort: 5min-constant\_issue

**Additional Information**:

Meaning of severity in CodeScan, use this to calculate CIA:

BLOCKER has a value of 1

CRITICAL 2

MAJOR 3

MINOR 4

INFO has a value of 5

With this completed, we now provide the following values in tabular form, specify the vector and give the CVSS score:

**Base Score Metrics**

* Attack Vector (AV) (specify)
* Attack Complexity (AC) (specify)
* Privileges Required (PR) (specify)
* User Interaction (UI) (specify)
* Scope (S) (specify)
* Confidentiality Impact (C) (specify)
* Integrity Impact (I) (specify)
* Availability Impact (A) (specify)

**Temporal Score Metrics**

* Exploit Code Maturity (E) (specify)
* Remediation Level (RL) (specify)
* Report Confidence (RC) (specify)

**Environmental Score Metrics**

* Modified Attack Vector (MAV) (specify)
* Modified Attack Complexity (MAC) (specify)
* Modified Privileges Required (MPR) (specify)
* Modified User Interaction (MUI) (specify)
* Modified Scope (MS) (specify)
* Modified Confidentiality Impact (MC) (specify)
* Modified Integrity Impact (MI) (specify)
* Modified Availability Impact (MA) (specify)
* Confidentiality Requirement (CR) (specify)
* Integrity Requirement (IR) (specify)
* Availability Requirement (AR) (specify)

**CVSS Descriptions UI/UX Update**

**2. CVSS: UI/UX Update**

**Description**

Per the enhancement above, all the CVSS rules are now updated with CVSS score values in the CVSS Break Down tab UI provided (below Metric category specific tabs).

<figure><img src="../../../../.gitbook/assets/image (4780).png" alt=""><figcaption></figcaption></figure>

All the below Vector Metric names and values of score table are now visible in above UI

<figure><img src="../../../../.gitbook/assets/image (4781).png" alt=""><figcaption></figcaption></figure>

Verified the CVSS UI/UX update via the following scenarios:

* The CVSS Breakdown tab correctly shows Base, Temporal, and Environmental score sections.
* All vector metric names and values are displayed as per the updated CVSS v3.1 table for CodeScan vulnerability rules (VF, SF, Apex).
* Update is visible and working as expected.

<figure><img src="../../../../.gitbook/assets/image (4782).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (4783).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (4784).png" alt=""><figcaption></figcaption></figure>

### New rules

**1. New Rule: “Avoid Using Unfiled Public Folders” {Rule ID: sf-meta:AvoidUnfiledPublic}**

**Description**

This rule detects when Salesforce records are stored in unfiled public folders (identified by the path "unfiled$public").

Unfiled public folders pose several security and governance risks:

* **Lack of Organization**: Records in unfiled public folders are difficult to manage, locate, and maintain, leading to poor data governance
* **Excessive Access**: Public folders are accessible to all users in the organization by default, potentially exposing sensitive data to unauthorized users
* **No Access Controls**: Unfiled public folders typically lack granular permission settings, making it impossible to restrict access based on role or profile
* **Compliance Risk**: Storing records in unsecured, publicly accessible locations may violate data privacy regulations (GDPR, HIPAA, etc.)
* **Audit Trail Issues**: Unfiled public folders make it difficult to track who accessed or modified records

Best practices recommend organizing all Salesforce records into properly structured folders with:

* Clear naming conventions
* Appropriate sharing settings
* Role-based access controls
* Regular audits and cleanup processes

Moving metadata from unfiled public folders to dedicated folders with restricted access aligns with business requirements and the principle of least privilege.

**Type**: Vulnerability

**Message**: Metadata should not be stored in unfiled public folders

**Tags**: **CWE**: 732\
**Remediation**: 5 minutes

Verified the newly added CodeScan rule **sf-meta:AvoidUnfiledPublic (Avoid Using Unfiled Public Folders**) via the following scenarios:

* The rule description is visible in CodeScan and correctly explains the security and governance risks associated with storing Salesforce metadata in unfiled public folders.
* The rule is working as expected and consistently raises violations whenever Salesforce metadata is stored under a file path containing /unfiled$public/.
* This behavior is expected, as metadata placed in unfiled public folders can lead to unrestricted access, lack of proper organization, and potential compliance concerns.
* No issues were observed with the rule configuration or behavior.

<figure><img src="../../../../.gitbook/assets/image (4785).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (4786).png" alt=""><figcaption></figcaption></figure>

### Fixes

**1. Fixed issue with rule “Sf:fieldlevelsecurity” where user mode subquery false positive was reported**

**Description**

If code is running in the user mode, it should not need to check FLS, since user mode already does that. As such, CodeScan should not flag the rule/violation if it is in user mode. Only if it is not in user mode should the rule be triggered. However, several customers have reported that this behavior is not occurring properly.

We have determined the root cause, and have concluded that there is an edge case that was not accounted for in our logic. Specifically, when the mode is defined via AccessLevel in the return statement, the rule incorrectly flags it as a violation, resulting in a false positive.

For further reference, please see Salesforce Developers - Accesslevel Class [Salesforce Developers](https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_class_System_AccessLevel.htm)

This scenario wasn’t handled by the rule logic but has been addressed with a logic update.

The issue has now been fully remediated with this release.

Verified the Sf:fieldlevelsecurity – USER\_MODE subquery false positive via several scenarios and confirm that the rule now correctly skips FLS violations when AccessLevel.USER\_MODE is provided via **direct assignment**, including:

* Inline usage in Database.getQueryLocator
* Simple variable assignment (AccessLevel mode = AccessLevel.USER\_MODE)

which resolves the originally reported false positive.

<figure><img src="../../../../.gitbook/assets/image (4787).png" alt=""><figcaption></figcaption></figure>

***

## CodeScan 26.0.2

**Release date:** 1 February 2026

### Summary

CodeScan 26.0.2 is comprised of the following 10 components:

* 1 New Feature
* 3 Application Enhancements
* 1 New Rule
* 5 Rule Enhancements

Component details are listed in their corresponding sections within this document.

### New features

**1. Data Flow Analysis**

In our CodeScan 25.1.17 release (Jan 04, 2026), we announced that CodeScan had implemented new logic in some of our rules that detect vulnerabilities. This advanced logic provides precise visibility into where unsafe data originates and how it propagates, helping developers fix vulnerabilities at their source rather than applying superficial patches at the output stage.

In that first release, we added this advanced “source to sink” logic in 3 rules:

* Unescaped Error Message XSS {Rule ID: sf:UnescapedOutput}
* URL Parameters should be Escaped/Sanitized {Rule ID: sf:UnescapedSource}
* Avoid Calling SOQL and DML Inside Loops {Rule ID: sf:AvoidSoqlInLoops}

In this current CodeScan 26.0.2 release (Feb 01, 2026), we added this advanced “source to sink” logic to 3 additional rules:

* Avoid Untrusted/Unescaped Variables in DML Query {Rule ID: sf:SOQLInjection}
* JavaScript Reflected XSS {Rule ID: vf:CrossSiteScriptingReflected}
* Flow DML Should Not Be Called In Loops {Rule ID: sfmeta:DmlInFlowLoop}

You can find specific details about each of these 3 newly updated rules in the “Rule Enhancements” section of these release notes.

### Enhancements

**1. Updated the UI for the CVSS Filter**

**Description**

We updated the CVSS filter to a slider (for the values), allowing users to select a single value (pushing both sliders to a single value) or a range of values (pushing both sliders to either end of the required scale).

Default should be 0 - 10 (sliders at each end of the scale)

We verified the CVSS UI enhancement and have validated that users are able to see the updated Slider in the UI.

* CVSS filter is displayed as a slider.
* Default range is 0–10.
* Supports both single-value and range-based selection.
* Results are filtered correctly based on selected values.

No functional or UI issues were encountered or reported during testing.

<figure><img src="../../../../.gitbook/assets/image (4730).png" alt=""><figcaption></figcaption></figure>

**2. Added the ability to Download/Export IDE Usage Data from the IDE Usage page**

**Description**

On the IDE Usage page, an “Export CSV” feature has been added. Based on the date filter, the connection list will be downloadable as CSV.

Testing was done with 18,000 records to validate performance standards.

**Acceptance Criteria**

* On hovering over the download button, the application displays “Download the IDE usage history based on current filters.“
* On clicking the download button, download of a CSV file commences and respects the filters the user has selected.

<figure><img src="../../../../.gitbook/assets/image (4731).png" alt=""><figcaption></figcaption></figure>

**3. Enhanced our logic for Queries in JavaScript to only contain fields that are used**

**Description**

By including only the necessary fields in queries, developers can optimize the performance of their LWC components. When a query includes only the required fields, the amount of data retrieved from the Salesforce database is minimized, resulting in faster query execution times and reduced network overhead.

**Hypothesis:**

By limiting the fields in the queries to only those that are required for our LWC components, we expect to observe a significant reduction in query execution times and a decrease in network overhead.

Example 1: Retrieve the name of an Account and its owner's Name via getRecord

<figure><img src="../../../../.gitbook/assets/image (4732).png" alt=""><figcaption></figcaption></figure>

**Value/Purpose:**

The main purpose of this user story is to enhance the performance of LWC components and streamline the data retrieval process from the Salesforce database. By implementing this optimization, the benefits we expect to achieve are faster query execution and improved load times for LWC components.

[Drive Consistency and Grow Developer Skills with a Developer Best Practices Checklist](https://developer.salesforce.com/blogs/2022/01/drive-consistency-and-grow-developer-skills-with-a-developer-best-practices-checklist)

**Acceptance Criteria**

Name: Avoid Querying Fields That Aren’t Used\
Key: cs-js:unused-query-field\
Description: By including only the necessary fields in queries, developers can optimize the performance of their LWC components.

Including only required fields reduces the amount of data retrieved from the Salesforce database, resulting in faster query execution times and reduced network overhead.

Type: Code Smell\
Severity: Minor\
Message: Avoid using the queries with unused fields\
Tags: performance

Validated the newly added CodeScan rule UnusedQueryField via the following scenarios:

* Verified that the rule “Avoid Querying Fields That Aren’t Used” is successfully added and visible in CodeScan with correct metadata (rule key, severity, type and tags).
* Validated rule behavior using both positive (no-violation) and negative (violation) LWC test cases.
* Confirmed that CodeScan correctly flags violations when unused fields are queried and does not report issues when all queried fields are used.

<figure><img src="../../../../.gitbook/assets/image (4733).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (4734).png" alt=""><figcaption></figcaption></figure>

### New rules

**1. New Rule that validates the runInMode (or equivalent context property) of a Flow**

**Description**

We have created a new rule for Flow metadata that validates the runInMode (or equivalent context property of a Flow). This rule inspects whether the flow is executing in DefaultMode, SystemModeWithSharing, or SystemModeWithoutSharing. If configured to DefaultMode, the rule produces a violation as the default behavior of the rule. The rule ensures that flows explicitly check access permissions and don’t unintentionally run with improper privilege elevation. The developer should be able to override or configure the rule to allow certain modes as exceptions.

**Hypothesis:**\
We believe that enforcing stricter validation on Flow execution context will prevent developers from inadvertently exposing sensitive operations or data access when Flows run under unclear or unsafe privilege assumptions. If CodeScan alerts developers when unsafe Flow run modes are used, developers will configure the correct context mode and explicitly handle permissions, leading to fewer security vulnerabilities in customer orgs.

_Note_: The runInMode of the flow in Default Mode violations should be given for all the below mentioned flows except Screen Flows, which will include an additional parameter to reduce false positives.

<figure><img src="../../../../.gitbook/assets/image (4735).png" alt=""><figcaption></figcaption></figure>

**Value/Purpose:**

* Prevent improper access to protected Salesforce objects and records.
* Detect misconfigurations where a Flow runs unintentionally in elevated or ambiguous context.

**Rule Details**

Name: Validate Flow Run Context Mode\
Key: FlowRunContextValidation\
Description: This rule checks the execution context (runInMode) of a Salesforce Flow to ensure that it is not unintentionally configured to run with elevated privileges. Flows running in DefaultMode or SystemModeWithoutSharing can grant broad data access or excessive privileges to users who would normally not have such permissions. This rule enforces that flows explicitly use appropriate run contexts and encourages proper access validation to avoid unauthorized access to protected records or sensitive operations.\
See

* [Determining the Flow Running User and Its Execution Context](https://admin.salesforce.com/blog/2022/your-guide-to-determining-the-flow-running-user-and-its-execution-context) - Salesforce
* [CWE-282](https://cwe.mitre.org/data/definitions/282.html) - Improper Ownership Management
* [CWE-284](https://cwe.mitre.org/data/definitions/284.html) - Improper Access Control

Type: Vulnerability\
Severity: Major\
Message: This flow’s execution mode may grant unintended access. Use explicit access checks or adjust the run mode.\
Tags: salesforce, owasp-a1, owasp-a2

Remediation: 5 Minutes

Parameter:

Name: ignoreScreenFlows\
Description: If enabled, the rule will _ignore_ Screen flows using runInMode in DefaultMode. Default: false

We validated this newly added CodeScan rule “Validate Flow Run Context Mode (FlowRunContextValidation)” via the following scenarios:

* Verified that the rule is successfully added and visible in CodeScan with correct metadata:
  * Type: Vulnerability
  * Severity: Major
  * Parameter: ignoreScreenFlows (default = false)
* Validated rule behavior using Flow metadata:
  * Flows running in Default execution context (identified via environments=Default or equivalent) are correctly flagged with a Major vulnerability.
  * The violation message and rule key are displayed as expected.
  * The reported issue correctly points to the affected Flow metadata file.

<figure><img src="../../../../.gitbook/assets/image (4736).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (4737).png" alt=""><figcaption></figcaption></figure>

### Rule enhancements

**1. New Parameter added to rule “Outer Class Explicit Sharing” allowing configurable enforcement of the rule for abstract and virtual classes**

**{Rule ID: sf:OuterClassExplicitSharing }**

**Description**

We have updated the rule sf:OuterClassExplicitSharing to provide a configurable parameter that controls whether violations are raised for abstract and virtual outer classes. With this new parameter, users can avoid false positives in framework or base classes while still having the option to enforce explicit sharing when required by the security standards.

**Hypothesis**:\
Introducing a configurable parameter to disable rule enforcement for abstract and virtual outer classes by default will reduce noise in scan results while preserving flexibility for teams that require strict sharing enforcement across all Apex class types.

**Value / Purpose:**

* Reduces false positives for commonly used base and framework classes
* Improves rule adoption and trust by making enforcement intentional

**Acceptance Criteria**

**Parameter Name: EnableForAbstractAndVirtual**

**Description**:\
The violation will be skipped for abstract and virtual outer classes in sf:OuterClassExplicitSharing if marked as false. Default is false.

**Default Value:**\
false

Verified the newly added parameter via the following scenarios:

BEFORE the parameter was added, the rule sf:OuterClassExplicitSharing enforced explicit sharing declarations as follows:

1. Classes declared with with sharing → No violation
2. Classes declared with inherited sharing → No violation
3. Classes without any sharing keyword → Violation raised

NOW, a new configurable parameter has been added:

**Parameter Name: EnableForAbstractAndVirtual**\
**Default Value**: false

This parameter allows users to control whether the rule should enforce explicit sharing on abstract and virtual outer classes\
\
\
Current Behavior (After Fix):

<figure><img src="../../../../.gitbook/assets/unknown (71).png" alt=""><figcaption></figcaption></figure>

This behavior aligns with the intended design:

* Reduces noise and false positives by default
* Allows stricter enforcement when required by security standards

<figure><img src="../../../../.gitbook/assets/image (4738).png" alt=""><figcaption></figcaption></figure>

**Parameter set to False:**

<figure><img src="../../../../.gitbook/assets/image (4739).png" alt=""><figcaption></figcaption></figure>

**Parameter set to True:**

<figure><img src="../../../../.gitbook/assets/image (4740).png" alt=""><figcaption></figcaption></figure>

**2. Added Data Flow Tracking for SOQL Injection Detection to rule “Avoid Untrusted/Unescaped Variables in DML Query” {Rule ID: sf:SOQLInjection}**

**Description**

Enhanced the sf:SOQLInjection rule to trace variable origins used in dynamic SOQL queries.\
For example,

String field1 = getFilter();

String field2 = 'SELECT Id FROM Account WHERE ';

Database.query(field2 + field1);

Variables like field1 should be tracked from input to query construction, identifying whether proper escaping or validation occurred before concatenation.

We also updated the issue description to show the source of untrusted input, transformations, and the exact sink (query line).

**Hypothesis:**\
If the rule details how an input variable flows into a dynamic query without proper sanitization, developers can quickly locate injection vectors and remediate them effectively.

**Value/Purpose:**\
Improves developer trust in reported SOQL injection issues by offering context-rich, data flow–backed explanations and reducing guesswork in identifying the unsafe variable.

Verified the enhancement for sf:SOQLInjection via the following scenarios:

* The rule correctly triggers for Apex code where untrusted input flows into dynamically constructed SOQL queries.
* The issue message now includes an updated Data Flow Trace, clearly showing:
* the origin/source of the untrusted input,
* intermediate assignments / concatenations, and
* the exact sink where the query is executed (Database.query).

<figure><img src="../../../../.gitbook/assets/image (4741).png" alt=""><figcaption></figcaption></figure>

**3. Enhancement to Cross-Site Scripting (Reflected) Detection with Data Flow Tracing logic**

**{Rule ID: vf:CrossSiteScriptingReflected}**

**Description**

Implemented data flow tracking for the vf:CrossSiteScriptingReflected rule to trace how untrusted input propagates from sources like location.href, location.search, document.location, and window.location to sinks such as document.write, .innerHTML, or eval().

We also updated the issue description to display the complete source → propagation → sink path, highlighting the flow of potentially malicious data through intermediate variables and functions.

**Hypothesis:**\
If the rule can visualize how untrusted user input moves from sources to sinks through variable assignments and transformations, developers will more easily understand and remediate reflected XSS vulnerabilities.

**Value/Purpose:**\
This enhancement improves clarity and confidence in issue results, reduces false positives, and empowers developers to identify the exact vulnerable flow within Visualforce pages for faster and more accurate remediation.

Verified the enhancement logic of Cross-Site Scripting (Reflected) Detection with Data Flow Tracing via the following scenarios:

* Validated that the rule correctly detects reflected XSS vulnerabilities involving untrusted user input.
* Validated that the updated issue message now includes a Data Flow Trace that clearly indicates:
* The source of untrusted input
* Intermediate variable propagation
* The final sink where the vulnerability occurs

**4. Implemented Data Flow Tracking Logic for rule “Flow DML in Loops”**

**{Rule ID: sfmeta:DmlInFlowLoop}**

**Description**

Enhanced the sfmeta:DmlInFlowLoop rule to include **data flow tracking** that identifies how DML operations (Create, Update, Delete Records) are executed within loop elements in Flows.\
This enhancement should trace data variables flowing from loop iterators to DML elements.

We also updated the issue description accordingly to clearly indicate the source and flow of data.

Updated Message:\
DML element UPD should not be called in loop loop\_one. Data Flow Trace -\
LOOPS (Loops loop\_one line: 15) →\
DECISION (decisions DEC line: 4) →\
RECORD UPDATES (recordUpdates UPD line: 29)

**Hypothesis:**\
If we add data flow tracking to detect DML operations triggered inside loops, developers will gain better visibility into where and how loop data is used in DML actions, helping them refactor Flows for better performance.

**Value/Purpose:**\
Improves the accuracy and clarity of Flow DML-in-loop detections, helping developers understand performance risks, prevent governor limit issues, and optimize Flow design.

Verified the enhancement of the rule **sfmeta:DmlInFlowLoop** via the following scenarios:

* Validated that the rule correctly detects DML operations (Create/Update/Delete) executed inside Flow loops.
* Validated that the rule reports a clear **Data Flow Trace** from the loop through intermediate elements (e.g., Decision) to the DML element.

<figure><img src="../../../../.gitbook/assets/image (4742).png" alt=""><figcaption></figcaption></figure>

**5. Added New Parameters for rule “Flow DML Should Not Be Called In Loops”**

**{Rule ID: sfmeta:DmlInFlowLoop}**

**Description**

The rule is enhanced to flag DML operations inside Salesforce Flows as violations across all flow types. However, some flow types (e.g., Scheduled Flows, Record-Triggered Flows configured for specific contexts) may legitimately require DML operations and should not be treated as violations.\
To provide flexibility and prevent unnecessary noise, we have introduced a series of configurable parameters that allow admins to **enable or disable specific Flow Types** for which DML-in-Flow should **not** generate a violation.

This configuration is part of rule settings, which allows users to choose which flow types are exempt (e.g., Screen Flow, Record-Triggered Flow, Subflow, Scheduled Flow).

**Hypothesis**

If users can configure flow types to be excluded from DML-in-Flow violations, then:

* False positives will be reduced.
* Teams will have better control over enforcing governance rules based on their architecture.
* Developers will get cleaner, more relevant issue reports.

**Value / Purpose**

* Reduces unnecessary violations for legitimate flow designs.
* Provides team-level customization aligned with their Salesforce practices

**Acceptance Criteria**

**Parameter Name: IgnoreRecordTriggeredFlow**

**Description**: The violation for DML operations inside the flow will be skipped for _Record-Triggered Flows_ if marked as false. Default is false.\
**Default Value**:\
false

***

**Parameter Name: IgnoreScreenFlow**

**Description**: The violation for DML operations inside the flow will be skipped for _Screen Flows_ if marked as false. Default is false.\
**Default Value:**\
false

***

**Parameter Name: IgnoreAutolaunchedFlow**

**Description**: The violation for DML operations inside the flow will be skipped for _Autolaunched Flows_ if marked as false. Default is false.\
**Default Value**:\
false

***

**Parameter Name: IgnoreScheduleTriggered Flow**

**Description**: The violation for DML operations inside the flow will be skipped for _Schedule Triggered Flows_ if marked as false. Default is false.\
**Default Value**:\
false

***

**Parameter Name: IgnorePlatformEventTriggeredFlow**

**Description**: The violation for DML operations inside the flow will be skipped for _Platform Event–Triggered Flows_ if marked as false. Default is false.\
**Default Value**:\
false

Verified the new, configurable **Ignore parameters** for the **sfmeta:DmlInFlowLoop** rule, allowing selective exclusion of specific Salesforce Flow types from DML-in-loop violations via the following scenarios:

* All the parameters that are mentioned are added and are default to **false** supporting the correct behavior.
* The rule was tested using Flow metadata containing DML operations executed inside loops across different Flow types
* When an **Ignore** parameter is set to **false** (default), the rule correctly reports DML-in-loop violations.
* When the corresponding **Ignore** parameter is set to **true**, violations are correctly skipped for that Flow type.
* Flow types are correctly identified by the rule.
* Violations are conditional based on rule configuration.

<figure><img src="../../../../.gitbook/assets/image (4743).png" alt=""><figcaption></figcaption></figure>

***

## CodeScan 26.0.1

**Release date:** 18 January 2026

### Summary

CodeScan 26.0.1 is comprised of the following 4 components:

* 1 New Feature
* 1 Application Enhancement
* 2 Fixes

Component details are listed in their corresponding sections within this document.

### New features

1\. CodeScan extension for Cursor

With this release, CodeScan introduces first-class support for Cursor, a rapidly adopted AI-focused IDE used heavily by both our customers and internal teams. By bringing CodeScan capabilities directly into Cursor, we strengthen our AI value proposition and ensure we’re present where modern development workflows are shifting.

Since Cursor is built on top of VS Code, this integration can leverage existing extension architecture—making it a natural, efficient expansion of our current IDE support. The goal is to deliver seamless scanning, issue insights, and AI-driven assistance within Cursor, enabling a smooth, intelligent coding experience for our users.

**Feature Description**

Developers who use Cursor as their primary IDE can now run CodeScan in it.

What Problem Are We Solving?

Guardrails for AI coding

Less security reviews and less rework

Faster time to market with business requirements

**User Benefits**

* Improves release management productivity
* Integrated seamlessly with CICD workflows
* Delivers on the Cursor promise of “making developers extraordinarily productive”

<figure><img src="../../../../.gitbook/assets/image (134).png" alt=""><figcaption></figcaption></figure>

### Enhancements

**1. Include Issue Comments in CSV Issues Export**

**Description**

When exporting Issues to CSV, the file should include an additional column that captures all comments associated with each issue. Each entry in this column must list every comment along with the commenter’s user name, the date/time the comment was made, and the comment text, formatted in a readable, consistent manner.

**Hypothesis**\
If issue comments are included in the CSV export with clear attribution & timestamps, then users will be able to review, audit, and share issue context offline without needing to revisit the application UI.

_The image below illustrates the new format for comments added into CSV exports:_

<figure><img src="../../../../.gitbook/assets/image (135).png" alt=""><figcaption></figcaption></figure>

**Value / Purpose**

* Enables complete issue context in offline analysis and reporting.
* Reduces dependency on the UI for reviews, audits, and stakeholder sharing.
* Improves collaboration by preserving discussion history in exported data.

Verified Issue Comments column in CSV export via the following Scenarios:\
\
Member Comment Export

* Added a comment as an existing project member.
* Exported the Issues CSV and verified that the comment is correctly displayed in the _Issue Comments_ column along with user name and timestamp.
* Invited Organization Member Comment
* Invited a new member to the organization and added a comment from that user.
* Exported the CSV and confirmed the comment appears correctly.
* Multiple Comments from Different Members
* Added multiple comments from different organization members on the same issue.
* Verified that all comments are present in the CSV export and are displayed in a readable, consistent format.
* Deleted User Comment Handling (Expected Behavior)
* Invited a user, added a comment from that user, and then deleted the user.
* Verified that the comment remains in the CSV export with a “Deleted” tag.
* Confirmed that no additional user information is shown for the deleted user, which matches the expected behavior.

### Fixes

**1. Fixed three issues with CodeScan User Licenses**

Several customers reported that they were not able to activate all their team members, even though they had proper licensing. It appears that CodeScan was consuming 1 license spot.

Upon detailed research, we identified 3 issues that needed to be fixed:

1. There were some “hangin&#x67;_”_ user entries in organization\_members table, where there were entries for users present in organization\_members table, which did not have a mapped corresponding user in users table.
2. Member count query was not taking into account inactive users.
3. When AutoRABIT SRO creates a new org, the root admin user used to create the org was being automatically added to that organization as a member. Thus, the root user was taking up a standard user slot in customer’s license limit (unless explicitly removed).

We have addressed all of these issues in this release.

We have verified all the fixes related to user license counting and orphan member cleanup via the following scenarios

1. Inactive SonarQube Users Excluded from License Count
   1. Created SonarQube users and added them to CodeScan organizations.
   2. Upon deactivating users in Administration page verified:
      1. User is excluded from member/license count.
      2. Corresponding license is freed immediately.
      3. A new user can be added without encountering license limit errors.
   3. Verified for both Standard users and Platform Integration users.
2. Immediate License Release on User Removal/Deactivation
   1. Removed/deactivated active users from the organization.
   2. Confirmed license count updates instantly on:
      1. Organization → Members page
      2. Administration → Billing page
3. Orphan (Hanging) organization\_members Entries Cleanup
   1. Identified orphan entries in organization\_members table (no corresponding users\_table entry).
   2. Executed dev-provided cleanup SQL query.
   3. Confirmed Orphan entries were successfully deleted.

<figure><img src="../../../../.gitbook/assets/image (136).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (137).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (138).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (139).png" alt=""><figcaption></figcaption></figure>

**2. Fixed an issue with “Issues” assignment and status update, where filters are not working (as "Bulkchange and Bulkassign" API returns 500 Internal error)**

Several customers reported issue with “Bulk Issue Assignments.” We identified 2 main causes:

* Issue 1: Main Branch – Unable to Roll Back Issue Status to Open
* Issue 2: PR Branch – Unable to Assign Issues

We fully remediated these issues in this release by adding a logic fix for the bulk api (for pr analysis) by correctly fetching the projectuuid.

Verified the following issues have been remediated and are now working as expected.

* Regarding Issue 1: Main Branch
* Users able to revert the issue status back to Open (on the main branch).
* API able to assign/unassign multiple issues to org user
* Regarding Issue 2: PR Branch
* Issues in PR branches should be assignable to users through Bulk Issues, similar to main branch behavior.
