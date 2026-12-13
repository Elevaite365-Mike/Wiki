# Create a test script

To create a test script you first need [an application](../quickstart/adding-applications.md) and [an environment](../quickstart/adding-environments.md). Once those are set up, you'll have access to the **Create Test** button on the Library page.

Clicking it opens the test creation form.

## The test creation form

| Field | Notes |
| --- | --- |
| **Test Name** | What the test does |
| **Test Description** | Why it exists and what it proves |
| **Folder Selection** | Where it lives in the library |
| **Test User** | Microsoft applications only, see below |
| **Template** | If internal templates exist for this application, see [Templates](templates.md) |

### Test User

Many Microsoft applications include a **Test User** dropdown. This is part of elevaite365's login logic, which is automatically added to the beginning of the test.

Set up test users first on the [Setup test users](../quickstart/setup-test-users.md) page.

### Templates

If templates are available for your application, you'll also see a **Template** dropdown. Templates are pre-built test scripts you can use as a starting point.

The dropdown lists your **internal templates**, the ones private to your instance. Templates published by partners live on the [template marketplace](https://templates.elevaite365.com) and appear here once installed.

See [Templates](templates.md) for the difference between the two.

## Choose the browser for a test

In the test editor, the browser dropdown sits beside **Run**. Choose **Chrome** or **Edge**.

The choice is saved with the test. It stays after a refresh and applies for everyone who opens the test.

It is independent of the application's default browser. Changing the default does not change a test that has its own choice. See [Set the default browser](../quickstart/adding-applications.md#set-the-default-browser).

<!-- CONFIRM: a new test starts on the application's default browser. -->
<!-- CONFIRM: what the dropdown shows for a Windows desktop test. -->

## Copy, paste and duplicate steps

1. Tick the checkbox beside each step you want.
2. Right-click a step and choose **More** → **Copy Selection**. A **Steps copied to clipboard** message confirms it.
3. Right-click where you want them and choose **More** → **Paste**.

<!-- CONFIRM: where pasted steps land relative to the step you right-click, and whether Paste works across tests. -->

To copy a step in place, right-click it and choose **Duplicate**.

After **Copy Selection** or **Duplicate**, the ticks are cleared, so the next action does not apply to the old selection. This also applies to steps inside components, conditionals and loops.

!!! tip "Run it three times before you call it ready"
    A test that passes once has proved very little. Run a new test three times and only sign it off when all three pass. Most flakiness shows up on the second or third run, and it is far cheaper to find now than in a nightly run. See [Tips & best practices](../help/tips.md#run-a-new-test-three-times-before-you-call-it-ready).

---

Next: [Using the test recorder](test-recorder.md)
