# Adding applications

An **application** is the system you're testing.

## What we support

| Type | Coverage |
| --- | --- |
| **Web applications** | Most web-based applications, including the Dynamics 365 apps |
| **Windows desktop applications** | Selected applications. The list is growing, so [ask us](mailto:help@elevaite365.com) about yours |

!!! question "Is my desktop application supported?"
    We add Windows desktop applications regularly, so the supported list changes. Rather than publish a list that goes stale, email **[help@elevaite365.com](mailto:help@elevaite365.com)** with the application you want to test and we'll tell you where it stands, including whether it's already on the way.

!!! info "Applications are added by elevaite365"
    Applications are licensed, so they can only be added by elevaite365 staff. You can't add one yourself from the Library page.

    To have an application added to your instance, email **[help@elevaite365.com](mailto:help@elevaite365.com)**.

## Requesting an application

Include the following in your request and we can usually set it up without coming back to you:

- [ ] The **application name**. For example, `Dynamics 365 Finance & Operations`, `Business Central`, `Salesforce`
- [ ] Whether it's a **web** or **Windows desktop** application
- [ ] The **version** you're on, if you know it, this is just a label
- [ ] Which **instance** it's for, if your organisation has more than one
- [ ] Who should be notified once it's ready

Once it's added, the application appears in the applications dropdown on the **Library** page, and you can get on with [adding environments](adding-environments.md) yourself.

## Set the default browser

1. On the **Library** page, open the **Application** dropdown.
2. Hover the application and select **⋮**, then **Application Details**.
3. Under **Default Browser**, choose **Chrome** or **Edge**.
4. Select **Save**.

Only admins can change the default browser. A test can still have its own browser, see [Choose the browser for a test](../tests/create-test-script.md#choose-the-browser-for-a-test).

<!-- CONFIRM: which roles count as admin here (Owner, Admin, or both), and what "organisation or instance" means for a customer with several instances. -->
<!-- CONFIRM: Application Details also shows three checkboxes (web-based application, External Integration, Supported Application) and the menu has Delete Application. The page currently says applications are managed by elevaite365 staff. Do not document these controls unless told to. -->

## Licensing

Each application on your instance is covered by your licence. If you need to test something new (a different D365 module, a non-Microsoft system, or a Windows desktop application) talk to us first. It may already be covered, and if not we'll tell you what changes.

---

Next: [Adding environments](adding-environments.md)
