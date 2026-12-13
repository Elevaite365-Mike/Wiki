# Understand flows

A **flow** connects your existing scenarios and tests into one business process. It can make a decision from a result, change a variable such as the legal entity partway through, and run independent work at the same time.

You build a flow by adding cards to a canvas. The lines between them show what runs next.

<div class="video">
  <iframe src="https://www.youtube-nocookie.com/embed/j120usqNAR4" title="elevaite365 demo: Flows" loading="lazy" allow="accelerometer; clipboard-write; encrypted-media; picture-in-picture" allowfullscreen></iframe>
</div>

![A flow in the editor, with three tests running in parallel below Start and a fourth after one of them.](../assets/img/flows-editor.png)

Reach for a flow when a process is more than a single list of tests. An order-to-cash flow could:

1. Create a sales order in Dynamics 365.
2. Run invoicing and a warehouse check at the same time.
3. Take a **Passed** or **Failed** path depending on the result.
4. Switch the legal entity and run the same tests again.
5. Record one result for the whole process.

## Before you begin

A flow reuses what is already in your library. You will normally need:

- at least one [test](../tests/create-test-script.md), and often a [scenario](../quickstart/create-scenarios.md)
- the applications and environments those tests use
- any [variables](../commands/variables.md) those tests use

Every role (Owner, Admin and Member) can create, edit, run and delete flows. See [Roles](../quickstart/setup-your-team.md#roles).

## Flow or scenario?

Both run more than one test. They suit different jobs.

| Use a scenario when | Use a flow when |
|---|---|
| Tests run as one list, top to bottom. | The process branches, or some work can run in parallel. |
| You want a quick end-to-end run. | You need to change a variable, such as the legal entity, partway through. |
| Every run uses the tests exactly as they are. | You need different data or a different Microsoft login user on one path. |
| One pass or fail for the list is enough. | You want to see the outcome of every decision and branch. |

A flow can include a whole scenario as one step. That is usually the easiest way to extend a process you already have.

!!! tip "Start from a scenario"
    If your process is already a scenario, choose **From a scenario** when you create the flow. Add decisions, variables or parallel work later.

## The canvas at a glance

Every flow begins with **Start**. Use the **+** below a card or branch to add the next step.

| Part | What it means |
|---|---|
| **Start** | The beginning of the flow. It cannot be deleted. |
| **Step card** | One action, such as running a scenario or reading a variable. |
| **Connecting line** | What can run next. |
| **Series** | Sibling steps start in numbered order. |
| **Parallel** | Sibling steps can start together. |
| **Passed / Failed** | The two paths after a condition on a scenario or test. |
| **True / False** | The two paths after a condition on a variable. |
| **Step settings** | The panel where you choose the library item and its options. |
| **Comment pin** | Notes and photos attached to one step. |

## What a flow can do

### Run existing work

Add a **Scenario** or **Test** step to reuse work from your library. A browser test step also lets you choose Chrome or Edge.

### Choose a path

Add a **Condition** directly after a scenario, test or **Get variable** step.

- After a scenario or test, the paths are **Passed** and **Failed**.
- After **Get variable**, the paths are **True** and **False**.

Only the matching path runs. The other is shown as skipped in the result.

### Change variables partway through

Your tests already share variables, so a value one test saves is there for the next. A flow adds **Set variable**, which changes a value mid-run so you can run the same test with another legal entity or test user, and **Get variable**, which reads a value for a condition.

### Change inputs without changing the library

Put a **Search & replace** step before a scenario or test. It can swap text, insert a variable's value, or pick a different Microsoft login user for the steps it covers.

### Run independent work together

When a card has two or more child steps, switch the group between **Series** and **Parallel**. Use Parallel only when the steps do not depend on each other.

!!! warning "Keep dependent steps in Series"
    A test that needs an order number created by an earlier test must not start beside it in Parallel.

## How saving works

Flows save after every change. The toolbar shows **Saving…**, **Saved** or **Save failed**.

- Wait for **Saved** before you close the tab.
- If saving fails, keep the page open, check your connection, and make sure the change saves before you run.
- If someone else saves a newer version while you are editing, your canvas locks. Select **Refresh flow** to load their changes.

## When a library item changes

A flow keeps references to the scenarios, tests, variables, applications and environments it uses.

- Renaming a variable is safe. The flow still points at the same item.
- A scenario step keeps its own copy of the scenario's test setup.
- Choosing a scenario again replaces that step's setup, so review the step afterwards.
- If a referenced item is deleted or you lose access to it, the card shows **Missing from library**. The flow cannot run until you choose a replacement.

## Where to go next

Work through the pages in this order:

1. [Create your first flow](create-your-first-flow.md)
2. [Build and edit a flow](build-and-edit.md)
3. [Conditions, variables and replacements](logic-variables-replacements.md)
4. [Run, schedule and review results](run-schedule-results.md)
5. [Collaborate and manage flows](collaborate-and-manage.md)
6. [Troubleshoot flows](troubleshoot-flows.md)
