# UI Components

Djangospice includes built-in UI components for common application interactions.

They allow developers to create interactive interfaces without installing a separate JavaScript UI library or writing custom JavaScript for every interaction.

Most components use ordinary HTML elements enhanced through `data-*` attributes. The markup defines the structure, while Djangospice manages the interaction.

## Available components

| Component | Purpose |
|---|---|
| Dropdown | Contextual menus and actions |
| Collapse | Expandable and collapsible content |
| Modal | Dialogs and overlay interfaces |
| Offcanvas | Slide-in panels |
| Sidebar | Application side navigation |
| Tabs | Switching between related content panels |
| Tooltip | Short contextual information |
| Popover | Contextual content panels |
| Toast | Temporary notifications and feedback |

## Dropdown

A dropdown displays a menu when a user activates its trigger.

The dropdown uses three main parts:

- A trigger identified by `data-toggle="dropdown"`.
- A menu identified by `data-dropdown`.
- A target selector connecting the trigger to its menu.

### Basic usage

```html
<div class="relative">
    <button
        type="button"
        data-toggle="dropdown"
        data-target="#account-menu">

        Account
    </button>

    <div
        id="account-menu"
        data-dropdown
    >

        <a href="/profile/">Profile</a>
        <a href="/settings/">Settings</a>
        <button type="button">Sign out</button>
    </div>
</div>
```

The `data-target` value identifies the menu element.

The target can also be resolved from the trigger's `href`. When neither is provided, Djangospice can resolve the menu from the trigger's next sibling or its nearest `[data-dropdown]` wrapper.

### Dropdown attributes

| Attribute | Element | Purpose |
|---|---|---|
| `data-toggle="dropdown"` | Trigger | Identifies the dropdown trigger |
| `data-target` | Trigger | Identifies the associated menu |
| `data-dropdown` | Menu | Identifies the dropdown menu |
| `data-toggle-target` | Menu | Explicitly identifies its trigger |
| `data-dropdown-chevron` | Trigger child | Identifies an icon that rotates when toggled |
| `data-chevron` | Trigger child | Alternative dropdown chevron selector |

A menu can be initially open by setting `data-open="true"`. Otherwise, it starts closed.

Djangospice updates the menu's visibility and accessibility attributes when its state changes.

### Dropdown behaviour

Dropdowns support:

- Closing when the user clicks outside the menu.
- Closing when the user presses Escape.
- Closing other open dropdowns when a new dropdown is opened.
- Keyboard navigation through menu items.
- Focus restoration to the trigger when Escape closes the menu.

Keyboard controls include:

| Key | Behaviour |
|---|---|
| Arrow Down | Move to the next menu item |
| Arrow Up | Move to the previous menu item |
| Home | Focus the first menu item |
| End | Focus the last menu item |
| Escape | Close the menu |
| Enter / Space | Open the menu from its trigger |

### Dropdown with a Django form

A dropdown can contain forms and other server-rendered content.

```django
<div class="relative">
    <button
        type="button"
        data-toggle="dropdown"
        data-target="#filter-dropdown">

        Filters
    </button>

    <div
        id="filter-dropdown"
        data-dropdown>

        <form
            hx-post="{% url 'reports:filter' %}"
            hx-target="#report-results"
            hx-swap="innerHTML">

            {% csrf_token %}

            {% for field in form %}
                <div>
                    {{ field.label_tag }}
                    {{ field }}
                    {{ field.errors }}
                </div>
            {% endfor %}

            <button type="submit">
                Apply filters
            </button>
        </form>
    </div>
</div>
```

This combines the dropdown interaction with Django form processing and HTMX updates.

### Dropdown events

The dropdown dispatches the following bubbling DOM events on its menu element:

- `dropdown:shown`
- `dropdown:hidden`

For example:

```javascript
const menu = document.querySelector("#account-menu");

menu.addEventListener("dropdown:shown", (event) => {
    console.log("Dropdown opened:", event.detail);
});
```

The event detail includes the menu, its trigger and the reason for the state change.

## Collapse

Collapse displays or hides a section of content.

It is useful for expandable sections, nested menus, FAQs and accordion interfaces.

### Basic usage

```html
<div>
    <button
        type="button"
        data-toggle="collapse"
        data-target="#account-details"
        aria-expanded="false">

        Account details
    </button>

    <div
        id="account-details"
        data-collapse>

        <p>Account information goes here.</p>
    </div>
</div>
```

The trigger identifies the content through `data-target`. The content element is identified by `data-collapse`.

### Collapse attributes

| Attribute | Element | Purpose |
|---|---|---|
| `data-toggle="collapse"` | Trigger | Identifies the collapse trigger |
| `data-target` | Trigger | Identifies the content to toggle |
| `data-collapse` | Content | Identifies the collapsible content |
| `data-open` | Content | Defines the initial open state |
| `data-toggle-target` | Content | Explicitly identifies the associated trigger |
| `data-collapse-chevron` | Trigger child | Identifies an icon that rotates when toggled |


Djangospice synchronizes the content visibility, `aria-hidden` and the trigger's `aria-expanded` attribute.

### Accordion

Use `data-accordion` to group collapsible sections into an accordion.

By default, opening one section closes the other open sections in the same accordion.

```html
<div data-accordion>
    <section>
        <button
            type="button"
            data-toggle="collapse"
            data-target="#section-one">

            Section one
        </button>

        <div
            id="section-one"
            data-collapse>

            Section one content.
        </div>
    </section>

    <section>
        <button
            type="button"
            data-toggle="collapse"
            data-target="#section-two">

            Section two
        </button>

        <div
            id="section-two"
            data-collapse>

            Section two content.
        </div>
    </section>
</div>
```

To allow multiple sections to remain open, set `data-allow-multiple="true"` on the accordion:

```html
<div
    data-accordion
    data-allow-multiple="true">

    <!-- Collapse sections -->
</div>
```

### Collapse events

Collapse dispatches two bubbling DOM events on the collapsible content element:

- `collapse:shown`
- `collapse:hidden`

The event detail includes the content element, trigger and reason for the state change.

## Modal

A modal displays content in a dialog overlay.

A modal is identified by `data-modal`. Its trigger uses `data-toggle="modal"` and points to the modal through `data-target`.

### Basic usage

```html
<button
    type="button"
    data-toggle="modal"
    data-target="#edit-profile">

    Edit profile
</button>

<div
    id="edit-profile"
    data-modal
>

    <div>
        <h2>Edit profile</h2>

        <p>Update your profile information.</p>

        <button
            type="button"
            data-dismiss="modal">

            Close
        </button>
    </div>
</div>
```

### Modal attributes

| Attribute | Purpose |
|---|---|
| `data-modal` | Identifies a modal dialog |
| `data-toggle="modal"` | Identifies a modal trigger |
| `data-target` | Identifies the modal to open |
| `data-dismiss="modal"` | Closes the containing modal |
| `data-backdrop="static"` | Prevents closing by clicking the backdrop |
| `data-keyboard="false"` | Prevents closing with Escape |
| `data-auto-open="true"` | Opens a modal inserted through an HTMX swap |

The trigger can also use an `href` containing the modal selector.

### Modal behaviour

Djangospice manages modal visibility, focus and page scrolling.

The component supports:

- Opening and closing through triggers.
- Dismiss buttons.
- Closing through backdrop clicks.
- Closing with Escape.
- Focus management within the dialog.
- Returning focus to the original trigger when closed.
- Managing multiple active modal dialogs.
- Opening modal markup returned through HTMX when `data-auto-open="true"` is set.

Backdrop closing and Escape closing are enabled by default.

Use `data-backdrop="static"` when the dialog should remain open after a backdrop click. Use `data-keyboard="false"` when Escape should not close it.

### Modal events

A modal dispatches the following bubbling DOM events:

- `modal:shown`
- `modal:hidden`

Listen on the modal element:

```javascript
const modal = document.querySelector("#edit-profile");

modal.addEventListener("modal:shown", (event) => {
    console.log("Modal opened:", event.detail);
});

modal.addEventListener("modal:hidden", (event) => {
    console.log("Modal closed:", event.detail);
});
```

## Offcanvas

Offcanvas provides a panel that slides into view from one side of the screen.

It is useful for mobile navigation, filters, contextual details and secondary application panels.

### Basic usage

```html
<button
    type="button"
    data-toggle="offcanvas"
    data-target="#filter-panel">

    Open filters
</button>

<aside
    id="filter-panel"
    data-offcanvas
    data-placement="right">

    <h2>Filters</h2>

    <button
        type="button"
        data-dismiss="offcanvas">

        Close
    </button>

    <!-- Panel content -->
</aside>
```

### Offcanvas attributes

| Attribute | Purpose |
|---|---|
| `data-offcanvas` | Identifies an offcanvas panel |
| `data-toggle="offcanvas"` | Identifies an offcanvas trigger |
| `data-target` | Identifies the panel to open |
| `data-dismiss="offcanvas"` | Closes the containing panel |
| `data-placement` | Sets the panel's entry direction |
| `data-backdrop="static"` | Prevents closing through the backdrop |
| `data-keyboard="false"` | Prevents closing with Escape |
| `data-auto-open="true"` | Opens a panel inserted through an HTMX swap |
| `data-backdrop-target` | Selects a custom backdrop element |

Supported placement values are:

- `left`
- `right`
- `top`
- `bottom`

The default placement is `right`.

### Offcanvas behaviour

Djangospice manages the panel's visibility, animation, backdrop, focus and page scrolling.

Only one offcanvas panel is active at a time. Opening another panel closes the currently active panel.

Backdrop closing and Escape closing are enabled by default.

### Offcanvas events

The panel dispatches:

- `offcanvas:shown`
- `offcanvas:hidden`

These are bubbling DOM events and can be handled directly on the panel element.

## Sidebar

The Sidebar component provides an application navigation sidebar.

It is designed for application layouts with a fixed or responsive side navigation area.

A sidebar can be identified using `data-sidebar` or an `aside` element with an ID.

### Basic usage

```html
<button
    type="button"
    data-toggle="sidebar"
    data-target="#app-sidebar">

    Toggle navigation
</button>

<aside
    id="app-sidebar"
    data-sidebar
    class="-translate-x-full">

    <nav>
        <a href="/dashboard/">Dashboard</a>
        <a href="/reports/">Reports</a>
        <a href="/settings/">Settings</a>
    </nav>
</aside>
```

### Sidebar attributes

| Attribute | Element | Purpose |
|---|---|---|
| `data-sidebar` | Sidebar | Identifies a sidebar |
| `data-toggle="sidebar"` | Trigger | Identifies the sidebar trigger |
| `data-target` | Trigger | Identifies the sidebar to toggle |

The trigger can also use an `href` containing the sidebar selector.

### Sidebar behaviour

The Sidebar component:

- Opens and closes the selected sidebar.
- Closes an active sidebar when another sidebar is opened.
- Creates and manages a shared backdrop.
- Closes the active sidebar when the user clicks outside it.
- Restores focus to the trigger when closing.

The component uses the following CSS classes to control the horizontal transition:

- `-translate-x-full` for the closed state.
- `translate-x-0` for the open state.

Your layout and CSS determine the sidebar's dimensions and overall appearance.

### Sidebar events

The sidebar dispatches:

- `sidebar:shown`
- `sidebar:hidden`

These events bubble from the sidebar element.

## Tabs

Tabs allow users to switch between related content panels without navigating to another page.

A tab trigger is identified by `data-toggle="tab"`. A tab group can use either `data-tabs` or `role="tablist"`.

### Basic usage

```html
<div data-tabs>
    <div>
        <button
            type="button"
            data-toggle="tab"
            data-target="#overview"
            data-state="active">

            Overview
        </button>

        <button
            type="button"
            data-toggle="tab"
            data-target="#activity">

            Activity
        </button>

        <button
            type="button"
            data-toggle="tab"
            data-target="#settings">

            Settings
        </button>
    </div>

    <section id="overview">
        Overview content.
    </section>

    <section id="activity" hidden>
        Activity content.
    </section>

    <section id="settings" hidden>
        Settings content.
    </section>
</div>
```

Each tab trigger identifies its corresponding panel using `data-target`. An `href` containing the panel selector can also be used.

The initially active tab can be identified with `data-state="active"` or `aria-selected="true"`. If no tab is marked active, the first enabled tab is selected.

### Tabs attributes

| Attribute | Element | Purpose |
|---|---|---|
| `data-tabs` | Tab group | Identifies a tab group |
| `role="tablist"` | Tab group | Alternative tab group identifier |
| `data-toggle="tab"` | Tab trigger | Identifies a tab |
| `data-target` | Tab trigger | Identifies the associated panel |
| `data-state="active"` | Tab trigger | Marks the initially active tab |
| `data-disabled="true"` | Tab trigger | Disables a tab |
| `data-sync-hash="true"` | Tab or group | Enables URL hash synchronisation |

The component updates tab and panel accessibility attributes when a tab is activated.

### Keyboard navigation

Tabs support keyboard navigation.

For horizontal tab groups:

- Arrow Left and Arrow Right move between tabs.
- Home selects the first enabled tab.
- End selects the last enabled tab.

For vertical tab groups, Arrow Up and Arrow Down move between tabs. Set `aria-orientation="vertical"` on the tab group.

### URL hash synchronisation

Use `data-sync-hash="true"` on a tab or its group to synchronise the selected panel with the browser URL hash.

```html
<div
    data-tabs
    data-sync-hash="true">

    <!-- Tab triggers and panels -->
</div>
```

Selecting a tab updates the URL hash, and browser hash changes can activate the corresponding tab.

### Tab events

The activated tab dispatches the bubbling DOM event:

- `tab:shown`

The event detail includes the selected tab, its panel, the previously selected tab and panel, the group and the activation reason.

## Tooltip

A tooltip displays a short text description when a user points to or focuses an element.

Use `data-tooltip` on the element that should display the tooltip.

```html
<button
    type="button"
    data-tooltip="Create a new report"
    data-tooltip-placement="top">

    Create report
</button>
```

### Tooltip attributes

| Attribute | Purpose |
|---|---|
| `data-tooltip` | Tooltip text |
| `data-tooltip-placement` | Tooltip position |

Supported placement values are `top`, `bottom`, `left` and `right`. The default is `top`.

Tooltips appear on pointer hover and keyboard focus. Djangospice manages the tooltip element and the trigger's accessibility description.

## Popover

A popover displays a contextual content panel when a user activates a trigger.

Unlike a tooltip, a popover can contain a title and a larger content area.

### Basic usage

```html
<button
    type="button"
    data-toggle="popover"
    data-popover-title="Report information"
    data-popover-content="This report contains the latest monthly statistics."
    data-popover-placement="bottom">

    About this report
</button>
```

### Popover attributes

| Attribute | Purpose |
|---|---|
| `data-toggle="popover"` | Identifies the popover trigger |
| `data-popover-title` | Popover heading |
| `data-popover-content` | Popover body text |
| `data-popover` | Alternative popover body text |
| `data-popover-placement` | Popover position |
| `data-popover-template` | Selector for a template or element to clone |

Supported placement values are `top`, `bottom`, `left` and `right`. The default is `bottom`.

The popover closes when the user clicks outside it or presses Escape.

### Popover with a template

Use a template when the popover needs richer HTML content.

```html
<button
    type="button"
    data-toggle="popover"
    data-popover-template="#report-help"
    data-popover-placement="right">

    Help
</button>

<template id="report-help">
    <div>
        <h3>Report help</h3>
        <p>
            Select a reporting period to view the corresponding results.
        </p>

        <a href="/help/reports/">
            Read documentation
        </a>
    </div>
</template>
```

Djangospice clones the selected template into the popover.

## Toast notifications

Toast notifications provide temporary feedback without interrupting the user's current workflow.

The application layout should contain a `<spice-toast>` element.

```html
<spice-toast></spice-toast>
```

The element provides a default toast template when no custom template is supplied.

### Displaying a toast

The Toast component listens for a `show-alert` event on the document body.

Dispatch the event with the notification details:

```javascript
document.body.dispatchEvent(
    new CustomEvent("show-alert", {
        detail: {
            message: "Record saved successfully.",
            type: "success",
            duration: 5000
        }
    })
);
```

Supported options:

| Option | Purpose | Default |
|---|---|---|
| `message` | Notification text | Empty string |
| `type` | Notification type | `info` |
| `duration` | Display duration in milliseconds | `5000` |

A positive duration automatically dismisses the toast after the specified time. Use `duration: 0` when the notification should not be automatically dismissed.

The `type` value is written to the toast's `data-type` attribute, allowing your CSS to style different notification types.

### Custom toast template

You can provide your own template inside `<spice-toast>`.

```html
<spice-toast>
    <template>
        <div
            data-toast
            role="alert"
            class="toast">

            <span data-toast-message></span>

            <button
                type="button"
                data-dismiss="toast"
                aria-label="Dismiss notification">

                &times;
            </button>
        </div>
    </template>
</spice-toast>
```

The template must contain an element identified by `data-toast`. The message is inserted into the element identified by `data-toast-message`.

The dismiss button uses `data-dismiss="toast"`.

### Server-rendered notifications

Toast notifications can also be included in server-rendered or HTMX-inserted content using the same `data-toast` structure.

Djangospice initializes these elements and handles their dismissal.

## Alerts

The Toast component also supports dismissible alert elements.

Use `data-alert` to identify an alert and `data-dismiss="alert"` on its dismiss button.

```html
<div data-alert role="alert">
    Your changes have been saved.

    <button
        type="button"
        data-dismiss="alert">

        Dismiss
    </button>
</div>
```

## Styling UI components

Djangospice provides interaction behaviour, while the application's HTML and CSS define the appearance.

Use your existing CSS classes and stylesheets to control:

- Dimensions and positioning.
- Colours and backgrounds.
- Borders and shadows.
- Transitions and animations.
- Responsive behaviour.
- Typography and spacing.

This allows components to fit the visual design of the application without requiring a separate UI framework.

## Dynamic content

The UI components support content inserted through HTMX.

Dropdowns, collapsible sections, modals, offcanvas panels, tabs, toasts and tooltip/popover triggers are initialized or handled as content is inserted.

This allows Django views to return HTML fragments containing interactive elements without requiring each page to implement its own initialization code.