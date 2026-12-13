# Build and edit a flow

The flow editor turns a business process into connected step cards. This page covers each step type, how steps are ordered, and what you can do with a card while you build.

## Add a step

Select the **+** below **Start**, below another step, or on a condition path. The menu groups steps by purpose.

| Group | Step | What it does |
|---|---|---|
| **Run** | **Scenario** | Runs a copy of an existing scenario and its tests. |
| **Run** | **Test** | Runs one test from a chosen application and environment. |
| **Variables** | **Set variable** | Changes a variable's value partway through the run. |
| **Variables** | **Get variable** | Reads a variable so a condition can branch on it. |
| **Variables** | **Search & replace** | Replaces a variable, environment, authentication or Microsoft login user in the scenario or test steps below it. |
| **Logic** | **Condition** | Picks one of two paths, from a result or a variable comparison. |

![The add step menu, grouped into Run, Variables and Logic.](../assets/img/flows-add-step-menu.png)

Finish each step in the **Step settings** panel. A half-configured step still saves, but the flow will not run until every required setting is filled in.

## Scenario step

Use a scenario step to reuse a whole group of tests.

1. Add **Scenario**.
2. Choose a scenario from your library.
3. Under **If it fails**, choose **Continue flow** or **Stop flow**. **Stop flow** is the default.

![Step settings for a scenario: the chosen scenario with a Swap link, the If it fails choice, and Delete step.](../assets/img/flows-scenario-settings.png)

The card shows how many tests the scenario holds, for example **Show 3 tests**. Select it to see them. A scenario set to **Stop flow** also shows a **Stops on failure** badge.

### Continue or stop after a failure

| Setting | What happens |
|---|---|
| **Continue flow** | Later steps can still run. A condition below can use its **Passed** and **Failed** paths. |
| **Stop flow** | Nothing new starts after this step fails. Work already running in parallel is allowed to finish. |

!!! warning "Stop flow means the Failed path never runs"
    If a condition follows this step and you need its **Failed** path, choose **Continue flow**.

### Scenario copies and library changes

A flow keeps its own copy of the scenario's test setup, so later changes to the scenario in your library do not affect it. Choosing the scenario again with **Swap** takes a fresh copy and replaces any changes you made to that step in the flow.

## Test step

Use a test step when you need one test rather than a whole scenario.

1. Add **Test**.
2. In the picker, choose the application and environment.
3. Choose a test, then select **Use Test**.
4. For a browser test, choose **Chrome** or **Edge**.
5. Choose **Continue flow** or **Stop flow**. **Stop flow** is the default.

To pick a different test later, use **Swap** in **Step settings**.

A test also has its own browser setting. See [Choose the browser for a test](../tests/create-test-script.md#choose-the-browser-for-a-test).

<!-- CONFIRM: how the browser chosen in a flow step relates to the test's own choice. Do not describe the relationship until confirmed. -->

![Step settings for a test: the chosen test with a Swap link, the browser choice, If it fails, and Delete step.](../assets/img/flows-test-settings.png)

The step is linked to the test, application and environment by ID, so renaming them does not break it. The card shows the application, environment, browser or Windows platform, and whether a failure stops the flow.

A Windows test needs credentials before it can be added. When you pick one, the **Configure Windows Test Credentials** window opens. Choose the credentials for each Windows test, for example `Windows VM`.

## Variable steps

- **Set variable** changes a variable's value partway through the run.
- **Get variable** reads a variable so a condition can branch on it.

See [Variables in a flow](logic-variables-replacements.md#variables-in-a-flow).

## Search & replace step

Put **Search & replace** directly above the scenario or test you want to change. It replaces a variable, environment, authentication or Microsoft login user, not arbitrary text. One step holds up to 50 rules. Under **Applies to**, choose:

- **Next step**: only the scenario or test directly below it.
- **Every step below**: every later scenario and test, on every path.

A **Next step** rule collapses into the top of the card below it. See [Search & replace](logic-variables-replacements.md#search-replace) for the rest.

## Condition step

A condition must sit directly below one of these:

- a **Scenario** or **Test**, which gives **Passed** and **Failed** paths
- a **Get variable** step, which gives **True** and **False** paths after a comparison

It cannot follow **Start**, **Set variable**, **Search & replace** or another condition.

If the step already has steps below it when you add a condition, the menu asks what to do with them:

- **Gate existing steps on Passed/True** moves them onto the left path.
- **Gate existing steps on Failed/False** moves them onto the right path.
- **Add as a separate branch** leaves them where they are and adds an empty condition.

See [Conditions](logic-variables-replacements.md#conditions) for the rest.

## Series and Parallel

When a card has two or more steps directly below it, the connecting line shows which mode they use, **Series** or **Parallel**.

### Series

Choose **Series** when order matters. Number badges show which step starts first.

<!-- TODO screenshot: sibling steps in Series, showing the Series label and the number badges -->

Typical uses:

- create a customer, then place an order for that customer
- post an invoice, then check the posted document
- set the legal entity, then run the test that uses it

### Parallel

Choose **Parallel** when the steps do not depend on each other and can safely start together.

![The Parallel label on the line below Start.](../assets/img/flows-parallel.png)

Typical uses:

- test the same read-only dashboard in Chrome and Edge
- check two separate applications after a shared setup step
- run regional checks that do not share changing data

!!! warning "Parallel steps can finish in any order"
    Do not use Parallel when one path needs another path's output. If two parallel paths write to the same variable, the editor warns you. Whichever finishes last sets the value for the rest of the run.

## Add, insert, move and duplicate steps

Open a card's **…** menu, or right-click the card.

![The menu on a test card: Insert before, Insert after, Run, Add comment, Change test, Open test, Duplicate and Delete.](../assets/img/flows-step-menu.png)

| Action | What it does |
|---|---|
| **Insert before** | Inserts a new step between this card and the one above. |
| **Insert after** | Inserts a new step between this card and the steps below it. |
| **Run** | Runs this step, or everything from here down. See [Run part of a flow](run-schedule-results.md#run-part-of-a-flow). |
| **Add comment** | Pins a note to the card. Becomes **View comments** once the step has one. See [Add a comment to a step](collaborate-and-manage.md#add-a-comment-to-a-step). |
| **Change test…** / **Change scenario…** | Picks a different test or scenario. The ⇄ button on the card and **Swap** in **Step settings** do the same. |
| **Open test** / **Open scenario** | Opens it in your library in a new tab. |
| **Change variable** | On a **Set variable** or **Get variable** card, picks a different variable. |
| **Move to … branch** | Moves the first step of a condition path to the other path. |
| **Duplicate** | Places a copy beside the original. Comments are not copied. |
| **Delete** | Removes the card and reconnects the steps below it. You can also use **Delete step** at the bottom of **Step settings**. |

Deleting a condition, or a step with work below it, asks for confirmation first. For eight seconds afterwards you can select **Undo**, or press ++ctrl+z++ on Windows or ++cmd+z++ on macOS.

!!! note "Deleting a condition joins both paths"
    The confirmation reads **Removing this condition runs both branches**. The steps from both paths become part of the main flow, so check their Series or Parallel order before the next run.

## Select and delete several steps

Hold ++ctrl++, ++cmd++ or ++shift++ while you select cards. Then either press ++delete++ or ++backspace++, or open **More actions** in the toolbar and select **Delete selected**.

**Start** cannot be selected or deleted.

## Move around the canvas

- Drag empty canvas to move around.
- Use the controls at the lower left to zoom and to fit the flow on screen.
- Select a card to open its settings. Select empty canvas to close the settings or **Run readiness** panel.
- The editor needs a browser window at least 720 pixels wide. If you see **A larger window is required**, widen the window or switch to a desktop.

## Saving and refreshing

Every change to the canvas saves automatically.

| Message | Meaning | What to do |
|---|---|---|
| **Saving…** | Changes are on their way. | Keep the page open. |
| **Saved** | Your latest change has saved. | Carry on, or leave the page. |
| **Save failed** | A change did not save. | Check your connection and try again before you run or close. |

**Refresh flow** in the toolbar reloads the saved version from the server.

If someone else saves newer changes, you see **This flow is outdated** and the canvas locks, so you cannot overwrite their work. Select **Refresh flow**.

## Missing library items

If a scenario, test, variable, application, environment or Microsoft login user that the flow uses is removed or becomes unavailable:

- the card shows **Missing from library**
- the flow stays saved, so you can repair it
- **Run readiness** blocks the flow until you use **Swap** or **Choose** to pick a replacement

---

Next: [Conditions, variables and replacements](logic-variables-replacements.md)
