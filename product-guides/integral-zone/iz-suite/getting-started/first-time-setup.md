---
description: >-
  The pages to follow, in order, to set up the IDE extensions, scan in your
  CI/CD pipeline and connect Anypoint Platform.
---

# First-Time Setup

### 1. Set Up the IDE

Developers see findings in VS Code or Anypoint Studio while they write code.

1. [IDE Keys](https://knowledgebase.autorabit.com/product-guides/integral-zone/iz-suite/administration/global-settings/ide-keys): an administrator assigns an IDE key to each developer.
2. [Security Credentials](https://knowledgebase.autorabit.com/product-guides/integral-zone/iz-suite/administration/my-account/security-credentials): each developer creates the access token the extension signs in with.
3. Install and connect the extension:
   * [VS Code Extension](https://knowledgebase.autorabit.com/product-guides/integral-zone/iz-suite/ide-extensions/vs-code-extension), then [Analyze and Fix in VS Code](https://knowledgebase.autorabit.com/product-guides/integral-zone/iz-suite/ide-extensions/analyze-and-fix-in-vs-code).
   * [Anypoint Studio Plugin](https://knowledgebase.autorabit.com/product-guides/integral-zone/iz-suite/ide-extensions/anypoint-studio-plugin), then [Analyze and Fix in Anypoint Studio](https://knowledgebase.autorabit.com/product-guides/integral-zone/iz-suite/ide-extensions/analyze-and-fix-in-anypoint-studio).

### 2. Scan in Your CI/CD Pipeline

1. [Pipeline Access Tokens](https://knowledgebase.autorabit.com/product-guides/integral-zone/iz-suite/ci-cd-integration/pipeline-access-tokens): create the token your pipeline uses.
2. [Download the Command-Line Scanner](https://knowledgebase.autorabit.com/product-guides/integral-zone/iz-suite/ci-cd-integration/download-the-command-line-scanner), or use the [Maven Plugin](https://knowledgebase.autorabit.com/product-guides/integral-zone/iz-suite/ci-cd-integration/maven-plugin).
3. [Pipeline Examples](https://knowledgebase.autorabit.com/product-guides/integral-zone/iz-suite/ci-cd-integration/pipeline-examples): add the scan step to Bitbucket Pipelines, GitHub Actions, GitLab CI or Jenkins.
4. [Break the Build on a Quality Gate](https://knowledgebase.autorabit.com/product-guides/integral-zone/iz-suite/ci-cd-integration/break-the-build-on-a-quality-gate): fail the build when the gate fails.

The [Command-Line Scanner](https://knowledgebase.autorabit.com/product-guides/integral-zone/iz-suite/ci-cd-integration/command-line-scanner) page lists every option.

### 3. Connect Anypoint Platform

IZ Suite brings in your business groups, environments, Mule applications and APIs, and assesses them in Platform Analysis.



1. [MuleSoft Anypoint Platform](https://knowledgebase.autorabit.com/product-guides/integral-zone/iz-suite/supported-platforms/mulesoft-anypoint-platform): create the connected app, save it in IZ Suite and turn on assessments.
2. [All Schedules](https://knowledgebase.autorabit.com/product-guides/integral-zone/iz-suite/operations/schedules/all-schedules): check the sync and assessment schedules.
3. [Applications](https://knowledgebase.autorabit.com/product-guides/integral-zone/iz-suite/workspaces/platform-analysis/applications) and [Findings](https://knowledgebase.autorabit.com/product-guides/integral-zone/iz-suite/workspaces/platform-analysis/findings): review the results.

### Next Steps

* [Quality Gates](https://knowledgebase.autorabit.com/product-guides/integral-zone/iz-suite/operations/quality-control/quality-gates): change the conditions that pass or fail a scan.
* [Quality Profiles](https://knowledgebase.autorabit.com/product-guides/integral-zone/iz-suite/operations/quality-control/quality-profiles): choose the rules your IDE and pipeline scans use.
* [Navigating IZ Suite](https://knowledgebase.autorabit.com/product-guides/integral-zone/iz-suite/getting-started/navigating-iz-suite): find your way around the workspace.
