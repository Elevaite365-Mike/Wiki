# Glossary

**Application**
: A system you test, most web applications, or one of the supported Windows desktop applications. Added to your instance by elevaite365, then selected from the applications dropdown on the Library page. See [Adding applications](../quickstart/adding-applications.md).

**Command**
: The action a step performs, Click, Fill, Verify Field, Loop and so on. See the [command reference](../commands/index.md).

**Component**
: A reusable group of steps that can be dropped into any test. Tests always run the latest version of a component. See [Create components](../quickstart/create-components.md).

**Condition**
: A flow step that picks one of two paths. After a scenario or test the paths are **Passed** and **Failed**. After **Get variable** they are **True** and **False**. Not the same as a conditional inside a test. See [Conditions](../flows/logic-variables-replacements.md#conditions).

**Conditional**
: A branch added to a verify step, so the test runs one set of steps when the check passes and another when it does not, instead of failing. To branch between scenarios and tests, use a flow **condition** instead. See [Conditionals](../tests/conditionals.md).

**Environment**
: A single deployment of an application, defined by an ID and a base URL. One application can have many environments, `UAT`, `Sandbox`, and so on. See [Adding environments](../quickstart/adding-environments.md).

**Field label**
: How a step identifies the element to act on. The most common parameter across commands.

**Flow**
: A visual business process built from your scenarios and tests, with conditions, variables and replacements. Steps can run in series or in parallel, and each run records one visual result. See [Understand flows](../flows/index.md).

**Flow run**
: One run of a flow. Each run has its own copy of the variables, and its result keeps the flow, comments and outcomes as they were when it started.

**Flow step**
: One card on a flow's canvas, such as a scenario, test, **Set variable**, **Get variable**, **Search & replace** or condition. Not the same as a test step.

**Force**
: An advanced click option used to override an event that is blocking the click.

**Instance**
: Your organisation's elevaite365 tenancy, its users, applications, environments and tests. Set up by elevaite365 in one region, and reached at that region's sign-in URL. See [Setup your team](../quickstart/setup-your-team.md).

**Library**
: The page where applications, environments, test cases and authentication live.

**Not started**
: The status of a scheduled flow run that the readiness check blocked. No step ran. A repeating schedule tries again next time. See [If a scheduled flow is not ready](../flows/run-schedule-results.md#if-a-scheduled-flow-is-not-ready).

**Parallel**
: A flow setting that lets sibling steps start together. They can finish in any order. See [Series and Parallel](../flows/build-and-edit.md#series-and-parallel).

**Parameter (component)**
: A value passed into a component at run time, so the same steps can run with different data, a login component taking a username and password, for example.

**Recorder**
: The built-in tool that captures clicks and keystrokes as test steps. See [Using the test recorder](../tests/test-recorder.md).

**Run readiness**
: The check elevaite365 makes before a flow starts. Problems block the run. Warnings point out things to review. See [Before a run starts](../flows/run-schedule-results.md#before-a-run-starts).

**Scenario**
: A group of tests that can be run in one click or scheduled. Other tools call these test plans or run sheets. See [Create scenarios](../quickstart/create-scenarios.md).

**Series**
: A flow setting that starts sibling steps one after another, in numbered order. Use it when a later step depends on an earlier one.

**Step**
: One command plus its parameters, the smallest unit of a test. For the cards in a flow, see **Flow step**.

**Template**
: A pre-built test script used as a starting point. **Internal templates** are private to your instance and appear in the Create Test dialog; **marketplace templates** are published by partners for any customer to install. See [Templates](../tests/templates.md).

**Template marketplace**
: [templates.elevaite365.com](https://templates.elevaite365.com), where partners publish templates for elevaite365 customers to install as blueprints for quick development.

**Test script**
: A single automated test, made up of steps.

**Test user**
: A dedicated dummy account the automation uses to log in. Never a real person. See [Setup test users](../quickstart/setup-test-users.md).

**Timeout**
: The maximum time a step waits for a field before failing the test.

**Variable**
: A named value stored during a run, set from the page or by a command. Flows read and set the same variables. See [Variables](../commands/variables.md) and [Variables in a flow](../flows/logic-variables-replacements.md#variables-in-a-flow).
