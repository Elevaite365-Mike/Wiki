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

- at least one [test](../tests/create-test-script.md), and often a [scenario](../scenarios/index.md)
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
| You need to run it from Azure DevOps. | Flows cannot be run from Azure DevOps yet. |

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
| **Comment pin** | Notes and photos attached to one step. Shows the commenter's initials. |

For what each step does, see [Build and edit a flow](build-and-edit.md). For decisions, variables and **Search & replace**, see [Conditions, variables and replacements](logic-variables-replacements.md).

## Where to go next

Work through the pages in this order:

1. [Create your first flow](create-your-first-flow.md)
2. [Build and edit a flow](build-and-edit.md)
3. [Conditions, variables and replacements](logic-variables-replacements.md)
4. [Run, schedule and review results](run-schedule-results.md)
5. [Collaborate and manage flows](collaborate-and-manage.md)
6. [Troubleshoot flows](troubleshoot-flows.md)
7. [Review results](../results/index.md)
