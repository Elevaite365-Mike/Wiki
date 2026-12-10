# Conditions, variables and replacements

Three kinds of step let a flow make decisions and change its configuration as it runs:

- **Condition** picks which path runs.
- **Set variable** changes a variable partway through a run. **Get variable** reads one so a condition can branch on it.
- **Search & replace** changes a scenario's or test's inputs for this run.

Start from the business rule you want to express, then use the simplest step that does it.

## Conditions

A condition checks the step directly above it and sends the flow down one of two paths.

!!! info "Not the same as a test conditional"
    This page is about branching between scenarios and tests in a flow. To branch inside a single test, see [Conditionals](../tests/conditionals.md).

![Conditions on a scenario or test branch on Passed or Failed. Conditions on a variable branch on True or False.](assets/condition-types.svg)

### Condition on a result

Add a condition directly after a **Scenario** or **Test**. It gives two paths:

- **Passed**: the scenario or test finished successfully.
- **Failed**: a test or result failed.

The condition appears at the bottom of that card as **Passed or failed?**. There is no comparison to enter.

![A scenario card with a Passed or failed? row, and a + under each of the Passed and Failed paths.](../assets/img/flows-condition-result.png)

!!! warning "Let the failure reach the condition"
    In the scenario or test settings, choose **Continue flow** under **If it fails**. With **Stop flow**, nothing new starts after the failure, so the **Failed** path never runs.

```text
Create invoice (test)
  ├─ Passed → Verify ledger posting
  └─ Failed → Capture diagnostic data
```

### Condition on a variable

Add a condition directly after **Get variable**. It compares the variable's value at that point in the run and gives two paths:

- **True**: the comparison matched.
- **False**: it did not.

The condition appears at the bottom of the **Get variable** card, for example **If value = empty**. Choose the comparison in the settings panel.

![A Get variable card reading a variable, with an If value row and True and False paths.](../assets/img/flows-condition-variable.png)

| Comparison | Example use |
|---|---|
| **Equals** / **Does not equal** | Is the status `Approved`? |
| **Contains** / **Does not contain** | Does the error message mention `credit limit`? |
| **Starts with** / **Ends with** | Does the document number follow a pattern? |
| **Is greater than** / **Is greater than or equal to** | Compare an amount or a count. |
| **Is less than** / **Is less than or equal to** | Is stock below a threshold? |
| **Is empty** / **Is not empty** | Does a value, secret or file exist? |

For a number comparison, enter a number or insert a text variable that will hold a number when the flow runs.

```text
Get variable: Order total
  ├─ True  when value ≥ 10,000 → Run manager approval
  └─ False                      → Continue standard process
```

### Add steps to a path

Select the **+** under the path label and add a step as usual. Either path can be left empty.

Only the chosen path runs. Steps on the other path are recorded as skipped, so the result shows why they did not run.

To move the first step of a path to the other side, use its **…** menu.

### Remove a condition

Select **Remove conditional** from the condition's menu. elevaite365 warns you that both paths will run once the condition is gone. Check their Series or Parallel order before the next run.

## Variables in a flow

Variables are already shared between your tests. If a *Create customer* test saves the customer number to a variable, and a *Create sales order* test uses the same variable, the two are linked wherever they run. A flow does not change that, and you do not need a flow step to hand a value from one test to the next. See [Variables](../commands/variables.md) for how tests set and use them.

Flows add two steps on top:

- **Set variable** changes a variable's value partway through a run, so the tests after it run with a different configuration.
- **Get variable** reads a variable so a condition can choose a path from its value.

### Where variables live

Each variable belongs to one environment within an application. When you pick a variable in a flow, you choose the application, then the environment, then the variable.

The flow stores the variable's ID, not its name, so renaming a variable does not break the flow.

### Each run gets its own copy

Every flow run works on a temporary copy of its variables.

- **Set variable** changes the value for that run only.
- Later steps in the same run see the new value.
- Parallel steps share the same copy.
- The value stored in your library is not changed.

Two runs of the same flow therefore cannot change each other's starting data.

## Set variable

Use **Set variable** to switch configuration in the middle of a flow, so you can run the same test more than once with different settings. Legal entity and test user are the most common: set the variable, run the test, set it again, run the test again. See [Run one test for two legal entities](#run-one-test-for-two-legal-entities).

1. Add **Set variable**.
2. Select **Choose a variable**.
3. Choose the application and environment, then the variable.
4. Enter or choose the value.

The card then reads as a sentence, such as **Set** `Float variable` **to** `123`.

![A Set variable card that sets Float variable to 123.](../assets/img/flows-set-variable.png)

A variable holds either free text or a file. A secret, such as a password, is free text that stays masked.

### Text value

Type the text, or insert another text variable into it:

```text
PO-{{Regional sequence}}
```

When the flow runs, the reference is replaced with that variable's value.

### File value

Choose **File**, then upload the file the later steps need. Use the file link in the settings to check you picked the right upload.

### Secret value

A secret cannot be typed or shown in a flow. Choose **Copy value from** and pick an existing secret variable from the same application and environment.

The secret is masked everywhere in the flow: the editor, logs, results, exports, conditions and **Search & replace**.

!!! warning "Keep sensitive data out of text variables"
    Use a secret variable for passwords, access tokens and other protected values. Text variables are visible in step settings and results.

## Get variable

**Get variable** is for conditions. It reads a variable's value at that point in the run, and the condition on it picks the **True** or **False** path. See [Condition on a variable](#condition-on-a-variable).

1. Add **Get variable**.
2. Select the variable.
3. Add a condition to it, then choose the comparison.

Once **Get variable** has a condition below it, you cannot switch it to **Set** until you remove the condition.

Secrets stay masked. For a file, results show only safe details such as the file name.

## Insert a variable reference

Some text fields let you insert a variable instead of typing its name. A reference looks like this:

```text
{{Customer number}}
```

The flow stores a link to the variable itself, not just its name. If someone renames the variable, the flow still finds it and shows a warning with the new name.

You can insert text variables into:

- **Set variable** text values
- comparison values on a condition
- the **Find** and **Replace with** fields of **Search & replace**

Secret and file variables cannot be inserted into text. To check whether one is available, use a condition with **Is empty** or **Is not empty**.

## Search & replace

**Search & replace** changes inputs just before a scenario or test runs. Use it when the same library test needs different data on different paths, in different environments, or for different business cases.

![Search & replace can affect only the next step, or every scenario and test below it.](assets/search-replace-scope.svg)

### Replace text or insert a variable

1. Add **Search & replace** above the scenario or test you want to change.
2. In **Find**, enter the text to look for, or insert a text variable.
3. In **Replace with**, enter the new text, or insert a text variable.
4. Select **Add rule** for each extra replacement.
5. Under **Applies to**, choose **Next step** or **Every step below**.

Every match in the affected scenario and test inputs is replaced. The card lists each rule and its scope, for example **All occurrences, in the next step**.

![A Search & replace card with two rules, above the test it changes.](../assets/img/flows-search-replace.png)

| Find | Replace with |
|---|---|
| `DEFAULT-CUSTOMER` | `{{Customer account}}` |
| `USMF` | `DEMF` |

### Change the Microsoft login user

A rule can switch the Microsoft login user without putting credentials in the flow.

1. In **Find**, switch the source type to **Microsoft Login User**.
2. Under **Replace with**, choose one of your test users.
3. Choose the scope.

The rule updates both [Microsoft Login and Microsoft Login With MFA](../commands/login.md) commands in the affected scenarios and tests. The credentials stay with the test user and are never copied into the flow.

### Choose the scope

| Scope | Use it when |
|---|---|
| **Next step** | Only the scenario or test directly below should change. |
| **Every step below** | The same change should apply to the rest of the path, including both sides of any later condition. |

If there is no scenario or test in scope below the step, **Run readiness** blocks the run and asks you to add one.

## Common patterns

### Run one test for two legal entities

```text
Set variable: Legal entity = USMF
  └─ Create sales order (test)
       └─ Set variable: Legal entity = DEMF
            └─ Create sales order (test)
```

The test reads the **Legal entity** variable as it always does. The flow just changes the value between the two runs.

### Branch on an amount

```text
Get variable: Invoice total
  ├─ True when value > 5000 → Manager approval
  └─ False                  → Automatic posting
```

### Use a different test user on one path

```text
Get variable: Region
  └─ Condition: equals EU
       ├─ True  → Search & replace: Microsoft login user → EU user
       │            └─ EU scenario
       └─ False → Standard scenario
```

## Rules to remember

- Never type a password or token into an ordinary text field.
- Keep steps that depend on a variable in Series.
- If parallel steps write to the same variable, the last one to finish wins.
- Choose variables from the same environment as the step that uses them.
- Secret and file values cannot appear as text or in **Search & replace**.
- A missing variable blocks the run until you replace it.

---

Next: [Run, schedule and review results](run-schedule-results.md)
