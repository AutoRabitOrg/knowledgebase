# Supported Languages

Code Analysis detects the languages of every project it scans and runs each language's rules. The same detection and rules apply wherever the scan runs: a scheduled repository scan, a Design Center scan, the CLI or Maven plugin in your pipeline, or an IDE extension.

{% hint style="info" %}
Requires the **Code Analysis** licence. Each language is licensed separately: a language you do not license is not scanned and has no menu entry.
{% endhint %}

## Languages

| Language                | What is scanned                                                                                                                                                                       | How a project is recognized                                                                                                                                                                                                                                                                                                                                                  |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Mule**                | Mule 4 and Mule 3 applications: the XML configuration under the source and test folders.                                                                                              | A `mule-artifact.json` file at the project root (Mule 4), or a `mule-project.xml` file (Mule 3).                                                                                                                                                                                                                                                                             |
| **API**                 | RAML and OpenAPI (OAS) API specifications.                                                                                                                                            | `.raml`, `.yaml` or `.json` files that are API specifications. Files in a `build` folder are skipped.                                                                                                                                                                                                                                                                        |
| **Java**                | Java source, including Spring and Spring Boot applications, and their `application` and `bootstrap` configuration files.                                                              | A build file at the project root: `pom.xml`, `build.gradle`, `build.gradle.kts`, `settings.gradle`, `settings.gradle.kts` or `build.xml`. Build output and generated folders are skipped.                                                                                                                                                                                    |
| **Python**              | Python source (`.py` files).                                                                                                                                                          | A `requirements.txt`, `pyproject.toml` or `poetry.lock` file at the project root.                                                                                                                                                                                                                                                                                            |
| **PySpark**             | Python source that uses Spark.                                                                                                                                                        | The same files as Python, and at least one `.py` file that mentions `pyspark` or `databricks.koalas`.                                                                                                                                                                                                                                                                        |
| **CSharp**              | C# source (`.cs` files).                                                                                                                                                              | A `.csproj` or `.sln` file at the project root.                                                                                                                                                                                                                                                                                                                              |
| **Kubernetes**          | Kubernetes manifests.                                                                                                                                                                 | `.yaml` or `.yml` files whose documents have both `apiVersion` and `kind`.                                                                                                                                                                                                                                                                                                   |
| **CloudFormation**      | CloudFormation and SAM templates.                                                                                                                                                     | A `template.yaml`, `template.yml`, `template.json` or `cfn.project` file at the project root. `.git`, `node_modules`, `.aws-sam` and `cdk.out` folders are skipped.                                                                                                                                                                                                          |
| **Lambda**              | AWS Lambda function definitions.                                                                                                                                                      | A `lambda-function-definition.json` (or `.yaml` / `.yml`) file at the project root. Other `lambda-*` files next to it are scanned with it.                                                                                                                                                                                                                                   |
| **Logic App**           | Azure Logic Apps workflows.                                                                                                                                                           | A `host.json` file for Logic Apps, with `workflow.json`, `definition.json`, `connections.json` or `*logicapp.json` files.                                                                                                                                                                                                                                                    |
| **API Management**      | Azure API Management policies.                                                                                                                                                        | Policy files (`policy.xml`, `inbound.xml`, `outbound.xml`, `backend.xml`, `on-error.xml`) at the root and in `global`, `products` and `apis` folders.                                                                                                                                                                                                                        |
| **Function App**        | Azure Function Apps.                                                                                                                                                                  | A `host.json` file for Azure Functions, with the Function App's definition and function files.                                                                                                                                                                                                                                                                               |
| **Apex**                | Salesforce Apex classes (`.cls`) and triggers (`.trigger`).                                                                                                                           | An `sfdx-project.json` file at the project root, or a `package.xml` file at the root or in `src`. Apex is found in any sub-folder; `.sfdx`, `.sf`, `node_modules` and `.git` are skipped.                                                                                                                                                                                    |
| **Salesforce Metadata** | Visualforce pages and components, Aura and Lightning web component markup, Flows, and Agentforce agents, actions and prompt templates.                                                | Any of: `.page` files in a `pages` folder, `.component` files in a `components` folder, `.cmp`, `.app`, `.evt`, `.intf` or `.design` files in an `aura` bundle, `.html` files in an `lwc` bundle, Flow files in a `flows` folder, or files in Agentforce folders (`genAiPlanners`, `genAiPlannerBundles`, `genAiPlugins`, `genAiFunctions`, `genAiPromptTemplates`, `bots`). |
| **JavaScript**          | JavaScript and TypeScript source (`.js`, `.jsx`, `.mjs`, `.cjs`, `.ts`, `.tsx`, `.mts`, `.cts`), including the JavaScript of Salesforce Lightning web components and Aura components. | At least one source file; no `package.json` is needed. Type declarations (`.d.ts`), minified files, files of 1 MB or more, and dependency, build-output and Salesforce static resource folders are skipped.                                                                                                                                                                  |
| **PHP**                 | PHP source (`.php`, `.phtml`, `.inc`, `.module`, `.install`, `.theme`, including Blade templates) and Twig templates.                                                                 | At least one `.php` or `.phtml` file; no `composer.json` is needed. `vendor`, `node_modules`, `cache` folders and compiled Laravel views are skipped.                                                                                                                                                                                                                        |
| **Dockerfile**          | Dockerfiles and Containerfiles.                                                                                                                                                       | A file named `Dockerfile` or `Containerfile`, `Dockerfile.<name>`, `Dockerfile-<name>` or `<name>.dockerfile`. Templates such as `Dockerfile.tmpl` are skipped.                                                                                                                                                                                                              |

One project can match more than one language. A Spark project, for example, is also a Python project, so it is scanned with both rule sets and its results appear under both.

A Salesforce DX project usually matches three languages: **Apex** for its classes and triggers, **Salesforce Metadata** for its Visualforce, Lightning markup, Flows and Agentforce files, and **JavaScript** for its Lightning web component and Aura controllers.

{% hint style="info" %}
**Apex** and **Salesforce Metadata** can also be assessed straight from a Salesforce org. See [Salesforce](salesforce.md).
{% endhint %}

{% hint style="info" %}
The Lambda, Logic App, API Management and Function App definitions are the same files the platform assessments collect from AWS and Azure. Keep them in a repository to check them before you deploy. See [Amazon Web Services](amazon-web-services.md) and [Azure Integration Services](azure-integration-services.md).
{% endhint %}

## Rules for Each Language

Each language has its own built-in quality profile, metric profile and quality gate. To see a language's rules and how many there are, open **Operations** → **Quality Control** → **Quality rules** and filter by **Technology** (see [Quality Rules](../operations/quality-control/quality-rules.md)). To change which rules run, edit or clone the language's [quality profile](../operations/quality-control/quality-profiles.md).

Built-in rule counts for the Salesforce Metadata, JavaScript, PHP and Dockerfile languages:

| Language                | Built-in rules                                             |
| ----------------------- | ---------------------------------------------------------- |
| **Salesforce Metadata** | 41                                                         |
| **JavaScript**          | 118, of which 36 are for Lightning web components and Aura |
| **PHP**                 | 64                                                         |
| **Dockerfile**          | 60                                                         |

## Change How a Language Is Recognized

Detection is controlled by the **Language Identifier Settings** setting. It holds one entry per language: the entry's key is the language ID (for example `mule`, `api`, `java`, `python`, `pyspark`, `csharp`, `kubernetes`, `cfn`, `lambda`, `logicapp`, `apimgmt`, `functionapp`, `apex`, `sfmeta`, `javascript`, `php` or `dockerfile`), and its value is a Groovy script that looks at the project folder and decides whether the project is that language and which files to scan.

1. Open **Administration** → **Global Settings** → **Settings**.
2. Search for **Language Identifier Settings** and click the edit icon.
3. Change the script of the language you want to adjust.
4. Click **Save changes**.

<figure><img src="../../../../.gitbook/assets/v2-plat-languages.png" alt="Edit setting drawer for Language Identifier Settings showing the mule entry and its detection script"><figcaption></figcaption></figure>

The change applies to the next scan everywhere: repository scans, Design Center scans, the CLI, the Maven plugin and the IDE extensions.

{% hint style="warning" %}
A wrong script can stop a language from being detected, so its projects are no longer scanned. Copy the current script before you change it. You need a role that can edit global settings.
{% endhint %}

## Next Steps

* [Source Repositories](source-repositories.md): scan your Bitbucket and GitHub repositories.
* [CI/CD Integration](../ci-cd-integration/): scan in your pipeline.
* [Quality Profiles](../operations/quality-control/quality-profiles.md): choose the rules each language runs.
* [Supported Platforms](./): back to the platform overview.
