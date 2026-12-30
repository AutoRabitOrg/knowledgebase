# About IZ Suite

## Introduction

**IZ Eye** continuously monitors configured environments and reports whether the deployed applications are identical. This helps organizations see whether the code in promoted environments is consistent and the DevSecOps process is working as expected.

### Continuous Runtime Monitoring

A runtime code analyzer tool like **IZ Eye** fills this gap by continuously scanning any changes to all the environments based on the configuration and can intelligently determine when new code or API has been deployed to any of the servers.

It can identify whether the same code in a dev environment has been promoted to Staging and Production environments or whether it's a modified/new code deployed to the environments. It analyzes newly deployed code and sends alerts about new vulnerabilities introduced with the deployment. This gives an up-to-date view of the organization even if static code analysis did not capture the issues or the process was bypassed.

This helps make sure that the organization can have a reliable way to check the runtime state of the estate, rather than assuming that the process works or missing unauthorized deployments or changes.

### Keep Compliance Current (KCC)

When we have deployed hundreds of APIs/Applications that utilized various Java packages or modules, in-built connectors, custom connectors, and libraries, we encountered two main types of changes to the security profile:

1. Critical vulnerabilities like Log4j vulnerability are discovered very frequently, and as part of company policy, they want to make sure that such vulnerabilities are quickly identified and fixed both in standard components and custom components.
2. If a company guideline changes (for example: allowed authentication methods or connectivity methods to a specific API/system changed from earlier policy to a new one or API specification guidelines are changed), one would like to identify the technical debt easily.

Whenever guidelines change like this, and you have hundreds of applications and APIs, the usual way of scanning each and every application/API is a huge, laborious process. How do we get around this issue?

With a tool like IZ Runtime Analyzer, whenever a company adds or modifies their policy guideline, this will trigger a complete re-analysis of the entire affected infrastructure applications/APIs, so that an organization readily obtains an updated report on the compliance of the organization. Any application that was compliant under the old guideline or rule set could be either compliant, partially compliant, or noncompliant according to the new set of guidelines. This reduces the huge overhead on the DevSecOps team to re-trigger analysis of the entire application code base to analyze things, as well as capture rogue/bypassed applications according to the new guidelines to always keep the compliance current. In summary, IZ Runtime Analyzer provides the ability to re-scan the entire application infrastructure so that compliance of the organization remains current, no matter the frequency or type of guideline change.

### Coverage Analysis

In **IZ Eye**, component-level code and specifications are scanned, and issues and metrics are captured. IZ Eye can also link the assets across the entire estate. You can then analyze the compliance data in one place, at component level, summary level, or by custom tag.

This enables a true compliance dashboard specific to whatever level of data you desire and analyzes the risk associated with issues discovered by the tool.
