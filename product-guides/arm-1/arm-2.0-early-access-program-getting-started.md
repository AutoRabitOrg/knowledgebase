---
description: >-
  Everything you need to set up, try and give feedback on ARM 2.0 during the
  Early Access Program.
---

# ARM 2.0 Early Access Program: Getting Started

Welcome, and thank you for joining the ARM 2.0 Early Access Program (EAP). ARM 2.0 is built on a new platform. It keeps the ARM workflows your team already knows, with a new interface and new features. This page helps you get set up quickly, try the main flows end to end, and share feedback that helps us shape the future of ARM.

**Start here:** watch the 1-minute [ARM 2.0 EAP welcome video](https://www.loom.com/share/2abd79726f2f4443a6f838cec08a18cc).

### How the Early Access Program works

* You get your own ARM 2.0 instance. It is separate from your current ARM, and your users and data stay private to your team.
* Your current ARM keeps working as normal during the program.
* Connect sandboxes only during the program. Do not connect production orgs.
* Share feedback at any time through the [ARM 2.0 EAP feedback form](https://autorabit.atlassian.net/jira/core/form/ce3884d9-4108-44af-be7e-c6830b93fc4c). You can submit it as often as you like.
* At the end of the program, our product team would like to meet with you to hear about your overall experience.

### Finding your way around

The left navigation is the main way to move around ARM 2.0. Use **Create new** at the top of the left navigation to start an EZ-Commit, EZ-Merge, merge request, deployment, CI job and more.

<figure><img src="../../.gitbook/assets/navigating-arm-01-dashboard (1).png" alt=""><figcaption></figcaption></figure>

| What you want to do                  | Where to go in ARM 2.0                          |
| ------------------------------------ | ----------------------------------------------- |
| Commit changes from a Salesforce org | Create new > EZ-Commit                          |
| See all commits and their status     | Version Control > Commit History                |
| Merge one branch into another        | Create new > EZ-Merge                           |
| See merge requests                   | Version Control > Merge Request History         |
| Create a CI job                      | Create new > CI job                             |
| See CI job runs                      | CI Jobs > CI Job History                        |
| Deploy changes                       | Create new > Deployment                         |
| See deployments                      | Deployment > History                            |
| Load data                            | Dataloader > Dataloader Basic or Dataloader Pro |
| Add users and assign roles           | Settings > Users                                |
| Register Salesforce orgs             | Settings > Salesforce Org                       |
| Register repositories and branches   | Settings > Repositories                         |
| Change admin settings                | Settings > Admin settings                       |

### Day 1 setup checklist

#### 1. Check your users

Your ARM 2.0 admin can add users and assign roles in **Settings > Users**. Add the people who will test ARM 2.0 with you.

#### 2. Register a sandbox org

Go to **Settings > Salesforce Org** and click **Register Salesforce org**. Enter a name, choose the type, and choose **Standard**, **OAuth** or **OAuth via ECA** as the access type. Register one sandbox for each stage you want to test.

<figure><img src="../../.gitbook/assets/sforg-03-register-oauth (1).png" alt=""><figcaption></figcaption></figure>

#### 3. Register a repository

Go to **Settings > Repositories** and click **Register repository**. Choose your Git provider, then enter the URL and credentials. We recommend a test repository for the program, not the repository you use for production releases.

<figure><img src="../../.gitbook/assets/vcrepo-03-register-repository (1).png" alt=""><figcaption></figcaption></figure>

#### 4. Create or register your branches

Open the repository and go to the **Branches** tab. Create or register the branches you want to use, for example the branches in the suggested strategy below.

<figure><img src="../../.gitbook/assets/vcrepo-06-create-branch (1).png" alt=""><figcaption></figcaption></figure>

#### 5. Connect your ALM (optional)

If you use Jira or another ALM tool, connect it in **Settings > ALM**. Your work items can then be linked to commits and shown on the Kanban board.

### Suggested branching strategy

You can follow our suggested approach below, or use your own branching strategy. If you use your own, tell us about it in the feedback form so we can see how ARM 2.0 fits the way your team works.

<figure><img src="../../.gitbook/assets/eap-00-branching-strategy.png" alt=""><figcaption></figcaption></figure>

* **feature branches:** one branch for each story. Developers commit to it from their developer sandbox with EZ-Commit.
* **develop:** where the team's work comes together. A CI job deploys it to your Dev or QA sandbox.
* **uat:** where business users test. A CI job deploys it to your UAT sandbox.
* **main:** release-ready changes. During the program, validate against a staging sandbox only.

### Try the full flow, end to end

We suggest you try this flow with a small change, such as one Apex class or one custom field. It shows how the main ARM 2.0 modules work together.

#### Step 1: Commit your change with EZ-Commit

Go to **Create new > EZ-Commit**. Choose the sandbox to retrieve from and the repository and branch to commit to. Fetch your changes, select the components, and commit. You can validate the changes before the commit.

<figure><img src="../../.gitbook/assets/ezcommit-13-new-commit-form (2).png" alt=""><figcaption></figcaption></figure>

#### Step 2: Check the commit in Commit History

Go to **Version Control > Commit History**. Find your commit, check its status, and click **View details** to see the files that changed.

<figure><img src="../../.gitbook/assets/ezcommit-01-commit-history (1).png" alt=""><figcaption></figcaption></figure>

#### Step 3: Merge with EZ-Merge

Go to **Create new > EZ-Merge**. Merge your feature branch into develop. Use **Dryrun** to check the merge first, or **Validate and merge** to validate the changes against the org as part of the merge.

<figure><img src="../../.gitbook/assets/ezmerge-01b-create-new-ezmerge (1).png" alt=""><figcaption></figcaption></figure>

#### Step 4: Deploy with a CI job

Go to **Create new > CI job** and choose a job type, for example **Deploy from version control**. Point it at the develop branch and your Dev or QA sandbox, then run it.

<figure><img src="../../.gitbook/assets/ci-02-ci-job-types (7).png" alt=""><figcaption></figcaption></figure>

Check the result in **CI Jobs > CI Job History**. You can see the build status, the deployment status and the logs for each run.

<figure><img src="../../.gitbook/assets/ci-14-ci-job-history (2).png" alt=""><figcaption></figcaption></figure>

#### Step 5: Review the deployment

Go to **Deployment > History**. Select a deployment to see its status, components, Apex test results and audit log.

<figure><img src="../../.gitbook/assets/deploy-14-history (1).png" alt=""><figcaption></figcaption></figure>

#### Step 6: Check reports and the Kanban board

Open **Reports** to see the Deployment Component Audit report, which shows which components were deployed, where and when. Then open the Kanban board on the Dashboard to see your work items move through each stage.

### What's new in ARM 2.0

* **A new, simpler interface:** one left navigation and a Create new menu for every action.
* **Kanban board:** see your work items and where each one is in your release process.
* **Metadata Inventory:** see the metadata in your registered orgs in one place.
* **Deployment Component Audit report:** see which components were deployed, where and when.
* **Env Provisioning:** set up and prepare your environments from ARM.
* **Dataloader Pro:** run larger and more advanced data loads from ARM.

### What feedback helps us most

* Which modules you tried.
* What was easy, and what was hard to find, slow or missing.
* Anything that did not work as you expected, with the steps you took and the page you were on.
* Screenshots, if they help explain what you saw.

Share it through the [ARM 2.0 EAP feedback form](https://autorabit.atlassian.net/jira/core/form/ce3884d9-4108-44af-be7e-c6830b93fc4c).

### Before you start

* Use sandboxes only during the program.
* Do not include passwords, tokens or sensitive customer data in feedback or screenshots.
* If you need help, contact your Customer Success Manager or AutoRABIT Support.

Thank you for helping us shape the future of ARM.
