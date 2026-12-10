# Troubleshoot flows

Use this page when a flow will not run, takes a path you did not expect, or gives a strange result. Start from the exact message shown in the editor or the result.

## The Run button is greyed out

**Likely cause:** the flow has nothing in it but **Start**.

**Fix:** add at least one step. A flow needs work to do before it can run.

## Run readiness says a step needs attention

**Likely cause:** a required setting is empty.

**Fix:** select the problem in the **Run readiness** panel. elevaite365 opens the card and puts you in the field that needs fixing. The usual gaps are:

- the scenario or test
- the application or environment
- the browser, or the Windows credentials
- the variable, or its value
- the value a condition compares against
- a **Search & replace** rule, or a step for it to change

## A card says "Missing from library"

**Likely cause:** the item it points at was deleted, moved somewhere you cannot access, or is no longer available.

**Fix:** select the card, then use **Swap** or **Choose** to pick a replacement. Check the application and environment before you run.

## The Failed path never runs

**Likely cause:** the scenario or test above the condition is set to **Stop flow**.

**Fix:** change **If it fails** to **Continue flow**. The failure then reaches the condition, which can send it down the **Failed** path.

## A condition says it needs a step above it

**Likely cause:** the condition is no longer directly below a scenario, test or **Get variable** step.

**Fix:** delete the condition and add it again in the right place, or move the steps around it so the thing being checked sits directly above.

- A condition on a result follows a scenario or test.
- A condition on a variable follows **Get variable**.

## A number comparison is blocked

**Likely cause:** **Is greater than**, **Is less than** or a similar comparison has text that is not a number.

**Fix:** enter a number, or insert a text variable that will hold a number when the flow runs.

## A secret or file cannot be compared

**Likely cause:** protected values cannot be shown or put into text.

**Fix:** use **Is empty** or **Is not empty**. They tell you whether the value is there without revealing it.

## A variable has the wrong value

Work through these:

1. The variable comes from a different environment than the step that uses it.
2. Two parallel paths write to the same variable, and the last one to finish wins.
3. The steps should be in Series, because a later step needs the earlier value.
4. **Set variable** only changes the value for that run. It does not change the value stored in your library.
5. The variable was renamed. The flow still finds it by its ID, but check the reference it shows.

## Search & replace changed nothing

Check that:

- the **Find** text matches the scenario or test input exactly
- the **Search & replace** card sits above a scenario or test
- with **Next step**, the step you want to change is directly below
- with a target further down or on a later path, you chose **Every step below**
- any text variables you inserted have values in the same application and environment
- the Microsoft login user you chose still exists

The finished result shows how many replacements each rule made.

## The flow stopped earlier than expected

Open the result and select the last failed scenario or test.

- If its **If it fails** setting was **Stop flow**, the result shows **Stopped early** and later steps are skipped.
- If someone selected **Stop flow** on the live result, it shows **Cancelled**.
- Steps already running in parallel can finish after the stop.

## A scheduled run says "Not started"

**Likely cause:** the readiness check found a blocking problem at the scheduled time.

**Fix:**

1. Open the **Not started** result.
2. Select each highlighted card to read why.
3. Open the flow and fix the setting or missing item.
4. Run it once by hand to check it is ready.

A repeating schedule tries again at its next run time. A one-off schedule does not retry.

## The flow shows "Save failed"

**Likely cause:** a network problem, lost access, or a save the server rejected.

**Fix:**

1. Keep the tab open.
2. Check your connection, and that you can still access the flow.
3. Make the change again.
4. Wait for **Saved** before you run or close the tab.
5. If someone else saved first, refresh when the outdated message appears.

A change that did not save will not be in the next run.

## The editor asks for a larger window

The editor needs a browser window at least 720 pixels wide.

**Fix:** widen the window, close a side panel, zoom the browser out, or switch to a desktop. The message has a link back to the flows list.

## A result is missing after deleting a flow

Deleting a flow keeps its past results. In **Results**:

1. clear any filter for that flow's run history
2. search for the flow's old name
3. look for the **Deleted Flow** badge

If someone deleted the result itself, it cannot be restored.

## Get more help

If you are still stuck, [contact support](../help/support.md) with:

- the flow name
- roughly when it ran, and in which timezone
- the status shown in **Results**
- the exact message on screen
- a screenshot with passwords, tokens, customer data and personal details removed

Never send secret variable values or credentials.
