# Apex Test Execution

When ARM deploys to a Salesforce org, it also tells Salesforce which Apex tests to run. This choice is called the **Apex test level**.

Salesforce compiles your changes, runs the tests, and checks code coverage. In production, a deployment with Apex classes or triggers needs at least 75% code coverage. A deployment with only configuration, such as custom fields or page layouts, needs no tests.

This guide explains each test level in ARM, when to use it, and how to avoid coverage failures.

### Key terms

| Term                  | Meaning                                                                                                                        |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Apex class            | Code written in Apex, Salesforce's programming language.                                                                       |
| Apex trigger          | Apex code that runs automatically when a record is created, updated or deleted.                                                |
| Apex test class       | A class marked with @IsTest. It runs other Apex code to check it works. Test classes do not count toward the code they cover.  |
| Code coverage         | The share of executable lines in a class or trigger that ran during tests. Comments and blank lines are not counted.           |
| Local tests           | All tests in the org, except tests from installed managed and unlocked packages.                                               |
| Managed package tests | Tests that come with an app installed from AppExchange or another managed package.                                             |
| Validation            | A deployment that runs all checks and tests but does not save the changes. Use it to find failures before the real deployment. |
| Test level            | The setting that tells Salesforce which tests to run in a deployment.                                                          |

Salesforce works out code coverage for each class and trigger like this:

<figure><img src="../../../../.gitbook/assets/image (889).png" alt=""><figcaption></figcaption></figure>

Example: a class has 80 lines covered and 20 lines not covered. Its coverage is 80 ÷ (80 + 20) × 100 = 80%.

### What needs tests in production

Sandboxes have no coverage rule. In production, the rule depends on what you deploy.

| What you deploy to production                                                                                                             | Tests and coverage needed                                                                                                                                                                                        |
| ----------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Configuration only: custom fields, objects, page layouts, validation rules, profiles, permission sets, reports                            | No tests and no coverage. With Use Salesforce Defaults, Salesforce runs no tests.                                                                                                                                |
| Apex classes or Apex triggers                                                                                                             | Tests must pass, and each class and trigger needs at least 75% coverage. With Use Salesforce Defaults, Salesforce runs all local tests.                                                                          |
| Active autolaunched flows or processes, when **Deploy processes and flows as active** is turned on in Setup → Process Automation Settings | Apex tests must cover your flow test coverage percentage, which your Salesforce admin sets. Salesforce measures it across all active autolaunched flows and processes in the org. Screen flows are not included. |
| Flows when that setting is off                                                                                                            | No coverage needed. The flow deploys as inactive, and someone activates it in production.                                                                                                                        |
| A mix of configuration and Apex                                                                                                           | The Apex rule applies.                                                                                                                                                                                           |

How Salesforce checks the 75% depends on the test level. When all local tests run, the whole org needs 75% coverage, and every trigger needs some coverage. When only selected tests run, each class and trigger in the deployment needs 75% on its own.

### Apex test levels in ARM

ARM shows seven test levels. Each row gives the Salesforce definition, then when to use it.

| ARM test level             | What runs (Salesforce definition)                                                                                                                                | Production | When to use                                                                                                |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ---------------------------------------------------------------------------------------------------------- |
| Use Salesforce Defaults    | Salesforce decides. In a sandbox, no tests run. In production, all local tests run if the deployment has Apex classes or triggers. If it has none, no tests run. | Yes        | You are not sure which level to pick, or the deployment is configuration only. This is the default in ARM. |
| No Test Run                | No tests run. Salesforce allows this only in development environments, such as sandboxes, Developer Edition and trial orgs.                                      | No         | Fast deployments to a sandbox, such as a QA or UAT sandbox.                                                |
| Run Specified Tests        | Only the test classes you name run. Each class and trigger in the deployment must reach 75% coverage from these tests.                                           | Yes        | A small change or a hotfix, when you know which tests cover it.                                            |
| Run Local Tests            | All tests in the org run, except tests from installed managed and unlocked packages.                                                                             | Yes        | A full release to production or UAT. It is the safest choice for production.                               |
| Run All Tests In Org       | All tests in the org run, including managed package tests.                                                                                                       | Yes        | After a managed package upgrade, or when you need proof that the whole org works.                          |
| Run Tests Based On Changes | An ARM level. ARM picks the tests from what is in the deployment and your test class mappings, then sends them to Salesforce as Run Specified Tests.             | Yes        | Regular CI builds and validations, once your test class mappings are set up.                               |
| Run Relevant Tests         | Salesforce picks the tests by looking at the deployment and what it depends on. Each class and trigger must reach 75% coverage.                                  | Yes        | Large orgs where running all local tests takes too long. Try it in a sandbox first.                        |

If any test that runs fails, the deployment fails.

### Where you set the test level in ARM

The **Apex test level** field shows the same seven levels everywhere. Each place keeps its own setting.

| Where in ARM               | When it applies                                                           |
| -------------------------- | ------------------------------------------------------------------------- |
| CI job, Deploy section     | Every time the CI job deploys or validates                                |
| Deployment                 | A manual deployment between orgs, from an ARM build or from a package.xml |
| EZ-Commit, validation step | The validation before a commit                                            |
| EZ-Merge                   | The validation of a merge                                                 |
| Org sync                   | The deployment that syncs two orgs                                        |
| Environment provisioning   | The deployment step of a provisioning template                            |

When you pick **Run Specified Tests**, select the Salesforce org first. Then type the test class names, or paste a comma-separated list, and press Enter. You can also click **Fetch apex test classes** to pick from the org.

You can use different levels at each step. For example, EZ-Commit validation runs two named tests, the CI job to QA runs Run Tests Based On Changes, and the production deployment runs Run Local Tests.

### Run Tests Based On Changes

With this level, ARM picks the tests for you. It looks at the Apex in the deployment and at your test class mappings. A **test class mapping** links a test class to the Apex class or trigger it covers.

| The deployment contains       | ARM runs                                                       |
| ----------------------------- | -------------------------------------------------------------- |
| Only test classes             | Those test classes                                             |
| Only Apex classes or triggers | The test classes mapped to them                                |
| Both                          | The mapped test classes and the test classes in the deployment |

ARM can also add your **default test classes**, such as a regression suite, to every run. Turn this on in **Settings → My Account → Salesforce Settings → Packaging and Deployment Settings** with **Include default apex tests for run tests based on changes**. When it is on, the default test classes run even when the deployment has no Apex.

When this setting is on, every selected org needs default test classes. If one does not, ARM shows a message naming the org and switches the test level back to Use Salesforce Defaults.

| Example                                                                         | What ARM runs                                                   |
| ------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| AccountService changes. AccountServiceTest and RegressionTest are mapped to it. | AccountServiceTest and RegressionTest                           |
| CommonUtility changes. Three test classes are mapped to it.                     | All three test classes                                          |
| AccountService changes. RegressionTest and SmokeTest are default test classes.  | AccountServiceTest, RegressionTest and SmokeTest                |
| The deployment has AccountService and AccountServiceTest.                       | AccountServiceTest and any other tests mapped to AccountService |
| Only a custom field changes, and default test classes are on.                   | RegressionTest and SmokeTest                                    |

### Configure default apex test classes

Set up test class mappings and default test classes for each Salesforce org. Go to **Settings → Salesforce Org**, open the org, and select the **Configure default apex test classes** tab.

Before you start, run all Apex tests in the org, so Salesforce has fresh coverage data. Run them again after a sandbox refresh, then refresh the org in ARM.

1. **Fetch current set.** Loads the test classes and the classes they cover from the org. Select the mappings you want to keep.
2. **Auto populate.** ARM runs the local tests and builds the mappings from code coverage. If no mappings appear, go to Salesforce Setup → Apex Test Execution → Options and clear **Store Only Aggregated Code Coverage**. Then click Auto populate again.
3. **Add manually.** Enter a test class and the Apex class or trigger it covers. Mark it as **Default** if it should run with every deployment.
4. **Export** and **Import.** Export the mappings to a CSV file, edit it, and import it. An import replaces all mappings, so export first. The CSV has three columns: row number, test class, and Apex class or trigger.
5. **Keep mappings up to date from CI.** In a CI job, select **Do you want us to update the test classes?** ARM then adds new test classes to the mappings after each build.

### When Run Tests Based On Changes finds no tests

If default test classes are turned on, ARM runs them. If they are off and nothing matches, ARM lets Salesforce decide:

| Where in ARM                                                 | Sandbox      | Production                                                                   |
| ------------------------------------------------------------ | ------------ | ---------------------------------------------------------------------------- |
| Deployment, CI job deployment, rollback, EZ-Merge validation | No tests run | All local tests run if the deployment has Apex. No tests run if it has none. |
| CI job post-deployment step that runs tests                  | No tests run | All local tests run                                                          |

Example: NewInvoiceCalculator is a new class with no test class mapping, and default test classes are off. In a sandbox, no tests run. In production, all local tests run, and the org must still reach 75% coverage overall with the new class added. Add a mapping before you deploy, so the right test runs every time.

### Run Relevant Tests

With this level, Salesforce picks the tests. It looks at the classes and triggers in the deployment and at what they depend on, then runs only the related tests. ARM sends the level to Salesforce and shows the results.

Developers can guide the selection with two settings on a test class. Both need Salesforce API version 66.0 or later.

| Setting on the test class                                              | What it does                                                                            |
| ---------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| @IsTest(critical=true)                                                 | This test class runs in every deployment, whatever is in it. Use it for smoke tests.    |
| @IsTest(testFor='ApexClass:AccountService,ApexTrigger:AccountTrigger') | This test class runs whenever the deployment includes AccountService or AccountTrigger. |

Each class and trigger in the deployment still needs 75% coverage.

### Use cases

| Scenario                                                                                                  | Test level to pick                                                                | Why                                                                     |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Deploy a custom field, page layout or permission set to production                                        | Use Salesforce Defaults                                                           | No Apex, so Salesforce runs no tests and needs no coverage.             |
| Deploy an Apex class or trigger to production                                                             | Run Local Tests                                                                   | Runs every local test, so you know the whole org still works.           |
| Hotfix for one Apex class in production                                                                   | Run Specified Tests                                                               | Runs only the tests for that class. The class still needs 75% coverage. |
| Deploy an active record-triggered flow to production, with Deploy processes and flows as active turned on | Run Local Tests, or Run Specified Tests with the Apex tests that cover your flows | Apex tests must meet your org's flow test coverage percentage.          |
| Deploy a screen flow to production                                                                        | Use Salesforce Defaults                                                           | Screen flows need no test coverage.                                     |
| Daily CI build to a QA sandbox                                                                            | Run Tests Based On Changes                                                        | Runs only the tests related to the change, so builds stay fast.         |
| Configuration-only deployment to a sandbox                                                                | No Test Run                                                                       | Nothing to test, and the deployment finishes sooner.                    |
| EZ-Commit validation of a story                                                                           | Run Specified Tests                                                               | The developer runs the tests for their own change.                      |
| EZ-Merge validation into a release branch                                                                 | Run Tests Based On Changes, with default test classes on                          | Runs the tests for the change plus your regression tests.               |
| Release validation before go-live                                                                         | Run Local Tests                                                                   | Finds coverage and test failures days before the production deployment. |
| Large org where all local tests take hours                                                                | Run Relevant Tests or Run Tests Based On Changes                                  | Runs fewer tests. Try it in a sandbox first.                            |
| After a managed package upgrade                                                                           | Run All Tests In Org                                                              | Includes the package's own tests.                                       |

### Common coverage errors and how to fix them

| Error                                                                                                     | What it means                                                     | How to fix it                                                                                                   |
| --------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Your organization has a code coverage of 65%. In order to complete the deployment, you need 75% coverage. | All local tests ran, and the org's overall coverage is below 75%. | Add or fix tests for classes with low coverage. Run all tests in a sandbox to check coverage before you deploy. |
| Test coverage of selected Apex Trigger is 0%, at least 1% test coverage is required                       | A trigger in the deployment has no tests at all.                  | Write a test that fires the trigger, and include it in the deployment.                                          |
| A class in the deployment has less than 75% coverage                                                      | Selected tests ran, and a class in the deployment is below 75%.   | Add the right test class to Run Specified Tests, or add a test class mapping for Run Tests Based On Changes.    |
| A test class fails                                                                                        | A test that ran did not pass. The deployment stops.               | Fix the test or the code it tests, then deploy again.                                                           |

Adding new classes changes the org's coverage. For example, an org at 79% coverage with 500 classes can drop below 75% after you add 200 classes with little coverage. Check coverage with the new classes included, not before.

To check coverage in Salesforce, go to Setup → Apex Classes and click **Estimate your organization's code coverage**.
