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

## 3. Find your way around the editor

![A flow in the editor. The toolbar runs along the top, and test cards hang below Start.](../assets/img/flows-editor.png)

Read the canvas from **Start** downwards. [Build and edit a flow](build-and-edit.md) covers every part of the editor.

## 4. Check the scenario step

Select the scenario card. In **Step settings**:

1. Confirm it shows the right scenario.
2. Under **If it fails**, select **Continue flow**.

**If it fails** defaults to **Stop flow**.

With **Stop flow**, a failure ends the run and the condition's **Failed** path never starts. See [Continue or stop after a failure](build-and-edit.md#continue-or-stop-after-a-failure).

## 5. Add a condition

1. Select the **+** below the scenario card.
2. Under **Logic**, select **Condition**.

A **Passed or failed?** row appears at the bottom of the scenario card, with **Passed** on the left and **Failed** on the right. Each path has its own **+**.

![A scenario card with a Passed or failed? row, and a + under each of the Passed and Failed paths.](../assets/img/flows-condition-result.png)

## 6. Add the approval test

1. Select the **+** on the **Passed** path.
2. Under **Run**, select **Test**.
3. In the test picker, choose the application and environment, then the approval test.
4. Select **Use Test**.
5. In **Step settings**, choose **Chrome** or **Edge** if it is a browser test.
6. Leave **If it fails** on **Stop flow**.

Leave the **Failed** path empty. If the scenario fails, the approval test does not run.

## 7. Run the flow

1. Select **Run** in the toolbar.
2. elevaite365 checks the flow before starting it.
3. If the check finds a problem, select it in the **Run readiness** panel. The card and setting at fault open so you can fix them.
4. Once the flow is ready, its result opens in a new tab.

The run carries on in the background, so you can keep working.

## 8. Read the result

The result has the same layout as the editor, with an outcome on each card.

![A finished flow result. Every test card shows a green Passed badge.](../assets/img/flows-result.png)

- Select the scenario card to see its tests and their results.
- Select the condition to see which path it took.
- Select the **Passed** or **Failed** badge on the approval test to open its test result, and its video when there is one.
- Once the run finishes, use **Export** to download a PDF or Word report.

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
