# Spice Elements

Spice Elements are custom HTML elements provided by Djangospice to make common frontend functionality easier to use directly in HTML.

They integrate with the Djangospice frontend runtime and HTMX, allowing developers to add application configuration, navigation and request feedback without writing JavaScript for every page.

Spice Elements are used directly in Django templates.

## Application element

The `<spice-app>` element defines an application context for its descendant elements.

It provides a scope for frontend configuration and allows navigation and HTMX settings to be inherited by elements within the application.

```html
<spice-app>
    <h1>Dashboard</h1>

    <div>
        Application content
    </div>
</spice-app>
```

### Configuration attributes

The application element observes the following attributes:

| Attribute | Purpose |
|---|---|
| `target` | Default request target |
| `select` | Default response selection |
| `swap` | Default response swap behaviour |
| `transition` | Transition configuration |
| `preload` | Preload configuration |
| `push-url` | Browser URL history configuration |
| `hx-target` | HTMX target configuration |
| `hx-select` | HTMX response selection |
| `hx-swap` | HTMX swap configuration |
| `hx-push-url` | HTMX browser history configuration |
| `hx-boost` | HTMX boost configuration |
| `hx-sync` | HTMX request synchronisation |
| `hx-indicator` | HTMX loading indicator |
| `hx-confirm` | HTMX confirmation configuration |

These attributes provide a common place to configure request behaviour for an application area.

### Application events

The application element dispatches events when its connection state or configuration changes.

| Event | When it occurs |
|---|---|
| `spice:app:connected` | The element connects to the document |
| `spice:app:disconnected` | The element disconnects from the document |
| `spice:app:config-changed` | An observed configuration attribute changes while connected |

The event detail includes the element and relevant configuration information.

## Spice navigation

The `<spice-nav>` element enhances eligible descendant anchors with navigation behaviour and active-link tracking.

```html
<spice-nav>
    <a href="/dashboard/">Dashboard</a>
    <a href="/reports/">Reports</a>
    <a href="/settings/">Settings</a>
</spice-nav>
```

The links remain ordinary HTML anchors. Djangospice enhances them without requiring a special link element for every navigation item.

Use this element for application menus and other groups of navigation links.

## Spice link

The `<spice-link>` element provides a navigation link with configurable active-link behaviour.

```html
<spice-link to="/dashboard/">
    Dashboard
</spice-link>
```

Supported attributes:

| Attribute | Purpose |
|---|---|
| `to` | Destination URL |
| `exact` | Enables exact path matching |
| `active-class` | CSS class applied when active |
| `match-query` | Includes the query string in active-link matching |

The default destination is `#` when `to` is not supplied.

## Spice button

The `<spice-button>` element creates a native button enhanced with HTMX request behaviour.

```html
<spice-button to="/reports/">
    Open reports
</spice-button>
```

Supported attributes:

| Attribute | Purpose |
|---|---|
| `to` | Request destination |
| `method` | Request method |
| `push-url` | Controls browser URL history behaviour |
| `type` | Native button type |

The default request method is `GET`, and the default button type is `button`.

URL history updates are enabled by default for GET requests. Other request methods require `push-url` to be explicitly enabled.

Other HTML attributes supplied to the custom element are copied to the generated native button.

## Automatic link enhancement

The `<spice-boost>` element enhances eligible descendant anchors for HTMX navigation.

```html
<spice-boost>
    <a href="/dashboard/">Dashboard</a>
    <a href="/reports/">Reports</a>
</spice-boost>
```

The element applies inherited navigation configuration to eligible links.

When links are added dynamically, its `process()` method can be called to process the new content. The method returns the number of links processed.

Unlike `<spice-nav>`, `<spice-boost>` does not provide active-link tracking.

## Loading indicator

The `<spice-loading>` element provides a loading indicator for requests.

```html
<spice-loading></spice-loading>
```

It listens to the HTMX request lifecycle and displays while matching requests are active.

Supported attributes:

| Attribute | Purpose |
|---|---|
| `scope` | CSS selector identifying the request trigger or its ancestor |
| `target` | CSS selector identifying the request target |

The element applies the `loading` and `active` CSS classes while visible.

For example:

```html
<spice-loading
    scope="#report-form"
    target="#report-results">
</spice-loading>
```

This associates the loading indicator with requests originating from the specified form and targeting the specified result element.

## Toast container

The `<spice-toast>` element provides the container used by the toast notification component.

```html
<spice-toast></spice-toast>
```

The element prepares the container and provides a default toast template when one has not been supplied.

You can also provide a custom `<template>` inside the element. The template should contain:

- An element identified by `data-toast`.
- A message element identified by `data-toast-message`.
- A dismiss button identified by `data-dismiss="toast"`.

See [UI Components](components.md#toast-notifications) for displaying notifications and customizing toast markup.

## Using Spice Elements in Django templates

Spice Elements work naturally with Django template inheritance.

A common application layout places the loading and toast elements before the main application context:

```django
{% extends "base.html" %}

{% block body %}
    <main>
        <spice-loading></spice-loading>
        <spice-toast></spice-toast>

        <spice-app>
            {% block content %}{% endblock %}
        </spice-app>
    </main>
{% endblock %}
```

The application context can wrap the content area while shared layout elements such as the header and sidebar remain outside it.

## Custom elements and data attributes

Not every Djangospice frontend feature is a custom HTML element.

For example:

- `<spice-app>` is a custom element.
- `<spice-nav>` is a custom element.
- `<spice-link>` is a custom element.
- `<spice-button>` is a custom element.
- `<spice-boost>` is a custom element.
- `<spice-loading>` is a custom element.
- `<spice-toast>` is a custom element.
- Dropdowns and Collapse use ordinary HTML elements enhanced through `data-*` attributes.
- Modal, Offcanvas, Sidebar, Tabs, Tooltip and Popover also use ordinary HTML elements and declarative attributes.

Use the markup conventions documented for each component rather than creating custom elements where the framework expects ordinary HTML.