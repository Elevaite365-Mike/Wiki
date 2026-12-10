# Create your first flow

This tutorial builds a small flow for an approval process. It runs a scenario that creates a purchase order, checks whether that scenario passed, and runs the approval test only if it did.

Use your own scenario and test. The names here are examples.

**Time needed:** about 10 minutes  
**You need:** one scenario and one test

## 1. Open flows

1. In the top navigation, select **Scenarios**.
2. At the top of the left panel, select the **Flows** tab.
3. Select **New Flow**.

![The Flows tab, with the folder list on the left and the flows in the selected folder on the right.](../assets/img/flows-list.png)

## 2. Name the flow

Fill in the **New flow** window:

| Field | Example | Guidance |
|---|---|---|
| **Name** | `Purchase order approval EU` | Name it after the business process, so your team recognises it. |
| **Folder** | `Procure to pay` | Where the flow appears in the list. |
| **Description** | `Creates and approves an EU purchase order.` | Optional. Helps when several flows have similar names. |
| **Start with** | **From a scenario** | The quickest start when you already have a scenario. |

![The New flow window, with Name, Folder, Description and the two Start with options.](../assets/img/flows-new-flow.png)

The folder defaults to **All Flows**, and **Start with** defaults to **Blank canvas**.

Select **From a scenario**, choose the scenario that creates the purchase order, then select **Create flow**.

!!! note "Blank canvas"
    Choose **Blank canvas** to add every step yourself. The editor opens with only the **Start** card.

## 3. Learn the editor

Read the canvas from **Start** downwards.

![The flow editor has a toolbar, canvas, step cards, add controls and a settings panel.](assets/editor-map.svg)

| Area | What you do there |
|---|---|
| **Toolbar** | See save status, refresh, open more actions, view **Run History**, run the flow, or create another flow. |
| **Canvas** | Follow the lines to see what runs next. Drag to move around. Zoom with the controls at the lower left. |
| **Step card** | Select a card to open its settings. Use **…** for actions such as **Run**, **Duplicate** or **Delete**. |
| **+** | Add the next step. |
| **Step settings** | Choose the library item and options for the selected card. |

Here is a real flow with three tests running in parallel and a fourth after one of them:

![A flow in the editor. The toolbar runs along the top, and test cards hang below Start.](../assets/img/flows-editor.png)

Changes save automatically. Wait for **Saved** in the toolbar before you leave the page.

## 4. Check the scenario step

Select the scenario card. In **Step settings**:

1. Confirm it shows the right scenario.
2. Under **If it fails**, select **Continue flow**.

This matters because the next step is a condition. **Continue flow** lets a failed result reach the condition, which can then send it down the **Failed** path. With **Stop flow**, the run ends at the failure and the **Failed** path never starts.

## 5. Add a condition

1. Select the **+** below the scenario card.
2. Under **Logic**, select **Condition**.

A **Passed or failed?** row appears at the bottom of the scenario card, with **Passed** on the left and **Failed** on the right. Each path has its own **+**.

A condition directly below a scenario or test checks that step's result on its own. There is nothing to configure.

![A condition sends a passed run left and a failed run right.](assets/condition-paths.svg)

## 6. Add the approval test

1. Select the **+** on the **Passed** path.
2. Under **Run**, select **Test**.
3. In the test picker, choose the application and environment, then the approval test.
4. Select **Use Test**.
5. In **Step settings**, choose **Chrome** or **Edge** if it is a browser test.
6. Under **If it fails**, choose **Stop flow**.

Leave the **Failed** path empty. If the scenario fails, the approval test does not run.

## 7. Check the flow is ready

Before the first run, look over each card:

- No card says **Choose a scenario**, **Choose a test** or **Missing from library**.
- The scenario uses **Continue flow**, so its **Failed** path can be reached.
- The test has the right application, environment and browser.
- The toolbar shows **Saved**.

## 8. Run the flow

1. Select **Run** in the toolbar.
2. elevaite365 checks the flow before starting it.
3. If the check finds a problem, select it in the **Run readiness** panel. The card and setting at fault open so you can fix them.
4. Once the flow is ready, its result opens in a new tab.

The run carries on in the background, so you can keep working.

## 9. Read the result

The result has the same layout as the editor, with an outcome on each card.

![A finished flow result. Every test card shows a green Passed badge.](../assets/img/flows-result.png)

- Select the scenario card to see its tests and their results.
- Select the condition to see which path it took.
- Select the **Passed** or **Failed** badge on the approval test to open its test result, and its video when there is one.
- Once the run finishes, use **Export** to download a PDF or Word report.

If the scenario failed, the approval test shows as skipped. That is expected. The flow took the **Failed** path.

## Your finished flow

```text
Start
  └─ Create purchase order (scenario)
       ├─ Passed → Approve purchase order (test)
       └─ Failed → no further action
```

## Try these next

- Add a comment to a card that explains its business purpose.
- Duplicate the test card and point the copy at a different environment.
- Add two independent tests and compare **Series** with **Parallel**.
- Make a decision from business data with a condition on a variable.
- Schedule the flow to run every weekday.

---

Next: [Build and edit a flow](build-and-edit.md)
