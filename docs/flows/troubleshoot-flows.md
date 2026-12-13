# Troubleshoot flows

Find the message or symptom you are seeing. Each entry gives the likely cause, the fix, and where to read more.

## The Run button is greyed out

**Cause:** the flow has nothing in it but **Start**.

**Fix:** add at least one step. See [Add a step](build-and-edit.md#add-a-step).

## Run readiness says a step needs attention

**Cause:** a required setting is empty, such as the test, environment, browser, Windows credentials or variable.

**Fix:** select the problem in the **Run readiness** panel to jump to the field. See [Before a run starts](run-schedule-results.md#before-a-run-starts).

## A card says "Missing from library"

**Cause:** the item it points at was deleted, or you can no longer access it.

**Fix:** use **Swap** or **Choose** on the card to pick a replacement. See [Missing library items](build-and-edit.md#missing-library-items).

## The Failed path never runs

**Cause:** the step above the condition is set to **Stop flow**, which is the default.

**Fix:** change **If it fails** to **Continue flow**. See [Continue or stop after a failure](build-and-edit.md#continue-or-stop-after-a-failure).

## A condition says it needs a step above it

**Cause:** the condition is no longer directly below a scenario, test or **Get variable** step.

**Fix:** delete the condition and add it again in the right place. See [Condition step](build-and-edit.md#condition-step).

## A number comparison is blocked

**Cause:** **Is greater than**, **Is less than** or a similar comparison has text that is not a number.

**Fix:** enter a number, or insert a text variable that will hold one. See [Condition on a variable](logic-variables-replacements.md#condition-on-a-variable).

## A secret or file cannot be compared

**Cause:** protected values cannot be shown or put into text.

**Fix:** use **Is empty** or **Is not empty**. See [Insert a variable reference](logic-variables-replacements.md#insert-a-variable-reference).

## A variable has the wrong value

Check that:

1. the variable comes from the same environment as the step that uses it
2. two parallel paths are not writing to the same variable, since the last one to finish wins

See [Variables in a flow](logic-variables-replacements.md#variables-in-a-flow).

## Search & replace changed nothing

Check that:

- the scenario or test actually uses the variable, environment or authentication chosen in **Find**
- the **Search & replace** card sits above a scenario or test
- with **Next step**, the step you want to change is directly below
- with a target further down or on a later path, you chose **Every step below**
- the Microsoft login user you chose still exists

The finished result shows how many replacements each rule made. See [Search & replace](logic-variables-replacements.md#search-replace).

## The flow stopped earlier than expected

**Cause:** a step set to **Stop flow** failed, which shows as **Stopped early**, or someone stopped the live run, which shows as **Cancelled**.

**Fix:** open the result and select the last failed step. See [Status definitions](../results/index.md#status-definitions).

## A scheduled run says "Not started"

**Cause:** the readiness check found a blocking problem at the scheduled time.

**Fix:** open the result, read the reason on each highlighted card, fix the flow, then run it once by hand. See [If a scheduled flow is not ready](run-schedule-results.md#if-a-scheduled-flow-is-not-ready).

## The flow shows "Save failed"

**Fix:**

1. Check your connection.
2. Make the change again and wait for **Saved**.

See [Saving and refreshing](build-and-edit.md#saving-and-refreshing).

## The editor asks for a larger window

**Cause:** the editor needs a browser window at least 720 pixels wide.

**Fix:** widen the window or switch to a desktop. See [Move around the canvas](build-and-edit.md#move-around-the-canvas).

## A result is missing after deleting a flow

Past results stay, marked **Deleted Flow**. A deleted result cannot be restored.

Results that were not saved are also removed automatically after 90 days. See [Review results](../results/index.md#results-are-deleted-after-90-days).

## Get more help

If you are still stuck, [contact support](../help/support.md) with:

- the flow name
- roughly when it ran, and in which timezone
- the status shown in **Results**
- the exact message on screen
- a screenshot with passwords, tokens, customer data and personal details removed

Never send secret variable values or credentials.
