# Review results

Every run of a test, scenario or flow is listed under **Results** in the top navigation. The newest run is at the top.

## Results are deleted after 90 days

!!! warning "Save the results you need"
    Results are deleted automatically after 90 days unless you save them. To keep one, select the star on its row (its tooltip reads **Save result**). Saved results appear under **My Saved Results** and are not auto-deleted.

<!-- CONFIRM: is a result saved by one person kept for everyone, or only shown as saved for that person? -->

## Choose a view

Use the dropdown on the page title.

| View | Shows |
|---|---|
| **All Results** | Everyone's results, newest first. |
| **My Results** | Only the runs you started. |
| **My Saved Results** | Results you have saved. |

## Read the list

| Column | Meaning |
|---|---|
| **Test Name** | The test, scenario or flow, with an icon for each type. |
| **Status** | Passed, failed and skipped counts for a scenario or flow. A single status for a test. |
| **Started At** | When the run started. Select the heading to sort. |
| **Folder**, **Environment**, **Application** | Filled in for single tests. Blank for scenarios and flows. |
| **Duration** | How long the run took. |
| **Run By** | Who started it. A scheduled run shows the person who created the schedule. |
| **Actions** | Save (star) and delete. |

## Filter results

The filter button opens a panel with:

- **Test name**, which matches names that contain the text
- **Status**
- **Row Type**: **All**, **Flows**, **Scenarios** or **Tests**
- **Application**, then **Environment**, then **Folder**. Each needs the one before it.
- **Started at**: **Any time**, **Before**, **After** or **Between**
- **Run by**

Filters are stored in the page address, so you can bookmark or share a filtered view. Select **Clear all filters** to start again.

## Open a result

Select a row to open it. What you see depends on what ran.

- **Scenario:** a table of its tests with status, folder, environment, duration and application. Select a test to open its result.
- **Test:** the steps are listed on the left, each with a pass or fail mark and a time. Expand a step to see its screenshots and log. The video of the run plays on the right, with a **Download** button.
- **Flow:** see [Read the visual result](../flows/run-schedule-results.md#read-the-visual-result).

## Create a report

Select **Create Report**, choose a start and an end date and time, then select **Create Report**. Both the start and the end are included.

<!-- CONFIRM: the report's format and contents. -->

## Download and delete

Tick rows and use **Download** or **Delete** in the toolbar.

<!-- CONFIRM: what Download produces. -->

Anyone in the organisation can delete a result, whoever started it. A deleted result cannot be restored.

## Status definitions

These are the statuses the **Status** filter offers.

| Status | Meaning |
|---|---|
| **Passed** | No test failed. |
| **Failed** | At least one test failed. |
| **Running** | One or more steps are in progress. |
| **Pending** | <!-- CONFIRM --> |
| **Queued** | Waiting to start. |
| **Skip** | <!-- CONFIRM --> |
| **Cancelled** | Someone stopped the live run. |
| **Stopped early** | A step set to **Stop flow** under **If it fails** failed, so later work never started. |
| **Not started** | A scheduled run was blocked by the readiness check. |
| **Error** | elevaite365 could not finish the run because of an execution error. |
| **Timed Out** | <!-- CONFIRM --> |
| **Terminated** | <!-- CONFIRM --> |
| **Recorded Steps** | <!-- CONFIRM --> |

<!-- CONFIRM with dev: the meanings of Terminated, Recorded Steps, Pending, Skip and Timed Out. -->
