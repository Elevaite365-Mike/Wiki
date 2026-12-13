# Create scenarios

A scenario groups tests into one ordered list that you can run in one click, or on a schedule. Other tools sometimes call these **test plans** or **run sheets**.

Key points:

- Scenarios can contain multiple tests from any environment or application
- They're most useful for grouping cross-application tests, like integration tests
- Scenarios can be scheduled
- Scenarios can be connected to Azure DevOps for [execution](../integrations/azure-devops.md) and [results](../integrations/azure-devops-test-plans.md)

!!! tip "Need decisions or parallel work?"
    Use a [flow](../flows/index.md) when the process branches on a result, changes a variable partway through, or runs independent work side by side. A flow can use this whole scenario as one step.

## Create a scenario

Navigate to the **Scenarios** page by clicking the Scenarios tab at the top of your browser.

<!-- TODO screenshot: The scenarios page (was create-scenarios-scenario.png; the source file is private on the old wiki) -->

From here you can see a list of your scenarios. To create your first, click the orange **Create Scenario** button in the top right and enter a name, for example `Order to cash` or `Procure to pay`.

Once your scenario is created, click into it.

Scenarios can be sorted into folders in the left panel.

## Add tests and delays

<!-- TODO screenshot: Scenario controls (was create-scenarios-scenariocontrols.png; the source file is private on the old wiki) -->

Inside a scenario, the controls are:

| Control | Purpose |
| --- | --- |
| **Run** | Runs the whole scenario |
| **Refresh** | Reloads the scenario |
| **Delete** | Removes the ticked tests from the scenario |
| **Schedule** | Opens **Schedule a run** for this scenario |
| **Add** → **Add Test** | Opens your test library |
| **Add** → **Add Delay** | Adds a fixed wait between tests |

A delay can be 5, 10, 15, 30, 60, 90, 120, 150 or 180 minutes.

!!! note "Adding the same test twice"
    If you need the same test in a scenario multiple times, add it one at a time.

## Order and configure tests

- Drag the handle at the left of a row to reorder the tests.
- Select the gear on a test to choose its browser, **Chrome** or **Edge**. The choice shows in the **Configuration** column.
- Select the run button on a row to run only that test.
- Select the bin on a row to remove that test from the scenario.

A test also has its own browser setting. See [Choose the browser for a test](../tests/create-test-script.md#choose-the-browser-for-a-test).

<!-- CONFIRM: what the gear shows for a Windows test. -->
<!-- CONFIRM: how the browser chosen in a scenario (gear) relates to the test's own choice. Do not describe the relationship until confirmed. -->

## Run a scenario

Select **Run** inside the scenario, or the green play button on its row in the scenarios list. The scenario runs one test at a time, in the background. Follow its progress under [Results](../results/index.md).

## Manage scenarios

Each row in the scenarios list has **Edit** (rename), **Duplicate**, **Schedule** and **Delete**.

<!-- CONFIRM: what a duplicate copies. -->

<!-- TODO screenshot: Scenario list controls (was create-scenarios-scenario-control1.png; the source file is private on the old wiki) -->

To act on several scenarios, tick them and open **More** (⋮) in the toolbar:

<!-- TODO screenshot: Scenario toolbar and its More menu (was create-scenarios-schdule.png; the source file is private on the old wiki) -->

| Option | Purpose |
| --- | --- |
| **Export YAML (Azure)** | Exports the selection for an Azure DevOps pipeline. See [Azure DevOps pipelines](../integrations/azure-devops.md). |
| **Create Schedule** | Schedules the ticked scenario. Greyed out until something is ticked. |
| **Run Selection** | Runs the ticked scenarios in sequence. |

<!-- CONFIRM: whether Create Schedule works with more than one scenario ticked. On the flows list it is greyed out with two ticked. -->

The bin in the toolbar deletes the ticked scenarios.

## Scheduling

Start a schedule from the **Schedule** button inside the scenario, the calendar button on its row, **More** → **Create Schedule**, or the **Scheduled** page.

The fields are the same as for a flow. See [Schedule a flow](../flows/run-schedule-results.md#schedule-a-flow).

<!-- TODO screenshot: One-off and recurring schedule options (was create-scenarios-recurring.png; the source file is private on the old wiki) -->

!!! tip "Trigger scenarios from your own systems"
    Scenarios can also be run through the [External API](../api/index.md), which is how CI/CD pipelines and partner integrations kick off a run and collect results.

!!! tip "Use recurring for end-to-end tests"
    Recurring is highly recommended for your full end-to-end tests. It means you can just come in and check results every now and then to confirm your tests are still working.

---

Next: [Create a test script](../tests/create-test-script.md) · [Understand flows](../flows/index.md)
