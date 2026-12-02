# Compliance

Compliance connects your applications' assessment results and your own policies to compliance standards and frameworks such as SOC 2, ISO/IEC 27001, NIST and DORA. Use it to see whether each framework is audit-ready, which requirements are evidenced and which fail, which rules and change controls support them, which risks need a decision, and to prepare evidence for auditors.

Open it from **Workspaces** → **Compliance** in the sidebar. It opens on [**Overview**](overview.md).

{% hint style="warning" %}
You need a role that can view compliance standards. Creating or changing standards, rule mappings, risk ratings and treatment plans needs a role that can create, edit or delete compliance standards. **Overview**, **Compliance results** and **Policies & procedures** need a role that can view Change Assurance frameworks. **Change controls** belongs to Change Assurance: it needs the **Change Assurance** licence and a role that can view governance controls.
{% endhint %}

<figure><img src="../../../../../.gitbook/assets/comp-workspace.png" alt="Compliance workspace opened on Overview, with its screen tabs and the Are we audit-ready card"><figcaption></figcaption></figure>

## Screens

| Screen                                                | What it is for                                                                                                                                  |
| ----------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| [Overview](overview.md)                               | Whether each framework is audit-ready, what fails now, and your ISMS objectives.                                                                |
| [Standards & Frameworks](standards-and-frameworks.md) | The standards library, ISMS objectives, supplier register and asset register; enable standards, see scores and retain snapshots.                |
| [Compliance Results](compliance-results.md)           | Every requirement of a framework by evidence tier, with its checks, owner and evidence; bring in your own policies and prepare an auditor pack. |
| My actions                                            | Opens the Compliance tab of [Assigned Work](../../assigned-work.md): the evidence, requirements and tasks assigned to you.                      |
| [Policies & Procedures](policies-and-procedures.md)   | The documents behind your requirements, with their owners, review dates and mappings.                                                           |
| [Mapped Rules](mapped-rules.md)                       | The rules that count towards a standard, with their impact and likelihood.                                                                      |
| [Change Controls](change-controls.md)                 | The controls a change must satisfy, and the policy templates behind them.                                                                       |
| [Risk Matrix](risk-matrix.md)                         | Risks by likelihood and impact, the risk register and risk decisions.                                                                           |
| [Treatment Plans](treatment-plans.md)                 | Shared plans that treat or accept a risk for every affected application.                                                                        |
| [Assessment History](assessment-history.md)           | Retained snapshots of a standard's score and evidence.                                                                                          |
| [Scoring Settings](scoring-settings.md)               | The impact and likelihood levels, industry profiles and the vocabularies used for scoring.                                                      |

{% hint style="info" %}
A compliance score is calculated from configured rules. An application with no recorded validation is not evaluated; that does not make it compliant.
{% endhint %}

## Next Steps

* [Overview](overview.md): see whether each framework is audit-ready.
* [Compliance Results](compliance-results.md): bring in your policies and track each requirement.
* [Standards & Frameworks](standards-and-frameworks.md): enable the standards you need.
* [Risk Matrix](risk-matrix.md): find the risks that need a decision.
