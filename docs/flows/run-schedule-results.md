# Run, schedule and review results

Run a flow now, run one section while you build, or put it on a schedule. Every run produces a visual result that records the flow, its settings, its comments and every outcome as they were at that moment.

## Before a run starts

elevaite365 checks the flow first. This is the **Run readiness** check, and it looks for things like:

- a scenario, test, variable, application, environment or Microsoft login user that is missing or that you cannot access
- a step with a required setting left empty
- a condition in the wrong place
- a **Search & replace** step with no rules, or nothing below it to change
- a file or secret that is not available
- a variable taken from the wrong application or environment
- parallel paths that write to the same variable

![Every run passes a readiness check before it is queued, runs, and is recorded in Results.](assets/run-lifecycle.svg)

### Problems and warnings

| Type | Meaning | What happens |
|---|---|---|
| **Fix before running** | The flow cannot run safely or completely. | The run is blocked. Select the item to jump to the step and field at fault. |
| **Warning** | The flow can run, but the result may depend on timing or scope. | Read the warning. You can still run if nothing is blocking. |
| **Ready to run** | Every step passed the check. | The run can be queued. |

The warning you will see most is two parallel paths writing to the same variable. The last one to finish wins.

## Run the whole flow

From the editor:

1. Wait for **Saved** in the toolbar.
2. Select **Run**.
3. Fix anything **Run readiness** blocks on.
4. Once the flow is ready, it is queued and the result opens in a new tab.

From the flows list, select the green play button beside a flow. If the check finds a problem, open the flow in the editor to fix it.

You can start the same flow more than once. Each run is separate, with its own copy of the variables and its own result.

## Run part of a flow

Open a step's **…** menu, then **Run**.

- **Run step** runs only that card.
- **Run from here** runs that card and everything below it.

A condition cannot run on its own. If the step needs setup or variable values from earlier in the flow, run from an earlier step.

A **Search & replace** step set to **Next step** directly above the selected step is included automatically.

## Stop a run

Open a live result and select **Stop flow**.

!!! note "Two things called Stop flow"
    This button stops a run that is already going. The **Stop flow** option under **If it fails** is a step setting that ends the run when that step fails. They are separate controls.

When you stop a run:

- no new work starts
- work already running is allowed to finish
- work that never started is marked skipped or cancelled
- finished results are kept
- the flow result shows **Cancelled**

Stopping a run does not delete its result.

## Schedule a flow

Start a schedule from either place:

- the calendar button beside the flow in the flows list
- **More actions** in the editor toolbar, then **Schedule this flow**

Fill in the **Schedule a run** window, then select **Create schedule**:

| Field | Options |
|---|---|
| **What to run** | A flow or a scenario, when you start from the **Scheduled** page. The current flow, when you start from its editor. |
| **Frequency** | **Once**, **Hourly**, **Daily**, **Weekly** or **Monthly**. |
| **On** | One or more weekdays, for a weekly schedule. |
| **Date** / **Starting** | The date of a one-off run, or the first date of a repeating one. |
| **Time** / **First run at** | The time of day, or the minute past each hour for an hourly schedule. |
| **Timezone** | The timezone used to work out run times. |

Before you save, the summary shows the repeat pattern and the next run time, for example **Every Mon at 9:00**.

![The Schedule a run window set to weekly on Mondays at 9:00, with the next run shown underneath.](../assets/img/flows-schedule.png)

!!! tip "Pick the timezone on purpose"
    The schedule keeps the timezone you choose. That matters when your team and the system you are testing are in different regions, or when daylight saving starts or ends.

### View and manage schedules

1. In the **Scenarios** area, select **Scheduled**.
2. In the left panel, choose **All Schedules**, **Flows** or **Scenarios**.
3. Search by schedule name, or by the person who created it.
4. Use the row actions to edit, pause, resume or delete a schedule.

Active schedules come first, soonest next run at the top. Paused and finished schedules follow.

- A paused schedule creates no runs until you resume it.
- A one-off schedule finishes after it runs.
- A repeating schedule stays active until you pause or delete it.
- Runs can overlap. If the previous run is still going, the next one starts anyway as a separate run.

A scheduled run is recorded as run by the person who created the schedule.

### If a scheduled flow is not ready

The readiness check also runs at the scheduled time. If it finds a blocking problem:

- the result is recorded as **Not started**, and no step runs
- the reasons are shown on the steps at fault
- a repeating schedule stays active and tries again next time
- a one-off schedule finishes

A scheduled flow with no steps records **Nothing to run**, with the same rules for repeating and one-off schedules.

## Find flow results

Select **Results** in the top navigation. Flow runs show a flow icon and the flow's name.

From the editor, **Run History** opens **Results** filtered to that flow.

Each row shows:

- the flow name
- the status, with passed, failed and skipped counts
- when it started
- how long it took
- who ran it
- buttons to star or delete the result

If the flow has since been deleted, its results stay and show **Deleted Flow**.

## Result statuses

| Status | Meaning |
|---|---|
| **Queued** | Waiting to start. |
| **Running** | One or more steps are in progress. |
| **Passed** | No test failed. |
| **Failed** | At least one test failed. |
| **Stopped early** | A step set to **Stop flow** under **If it fails** failed, so later work never started. |
| **Cancelled** | Someone stopped the live run. |
| **Error** | elevaite365 could not finish the run because of an execution error. |
| **Not started** | A scheduled run was blocked by the readiness check. |

The passed and failed counts are per test, not per step. A scenario with three tests adds three outcomes.

## Read the visual result

Select a row to open the result. It shows the flow as it was when the run started, so later edits to the flow do not change it.

![A finished result. Each test card has a Passed badge and shows its application, environment and browser.](../assets/img/flows-result.png)

Select any card for its details. The **Passed** or **Failed** badge on a test card opens that test's own result.

### Scenario or test

- the outcome and how long it took
- which library item ran, and where it lives
- the browser or Windows platform
- the **If it fails** setting
- each test result, with a link to the full result or video when there is one

### Condition

- the comparison used
- the value that was checked, unless it is protected
- the path the run took

### Set or get variable

- whether it was a set or a get
- the variable's name, scope and type
- the value at run time, masked for a secret, or the file details for a file

### Search & replace

Each rule, its scope, and how many replacements it made.

### Comments

A result keeps the comments as they were when the run started. Deleting a comment from the flow later does not remove it from past results.

## Refresh a live result

Select the refresh button in the result to fetch the latest statuses. Cards update as steps finish.

## Export a report

Once the run has finished:

1. Open the result.
2. Select **Export**.
3. Choose **PDF** or **Word**.

The report follows the flow as it ran, with each step's result. Protected values stay masked or are left out.

## Star a result

Select the star on a row to add the result to your **Starred** view, the same as for scenario results. Stars are personal.

## Delete a result

Anyone in your organisation can delete a flow run, whoever started it.

Deleting a result does not delete the flow. Deleting a flow works the other way round: its schedules are deleted, but its past results stay.

---

Next: [Collaborate and manage flows](collaborate-and-manage.md)
