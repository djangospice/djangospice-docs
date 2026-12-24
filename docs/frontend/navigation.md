# Navigation

Djangospice provides enhanced navigation for Django applications through SpiceJS, HTMX and Spice Elements.

The navigation system supports SPA-like page transitions while keeping Django responsible for rendering pages and processing requests.

You can use ordinary HTML links and menus. Djangospice enhances eligible navigation elements to provide asynchronous navigation, browser history integration and active-link tracking.

## Navigation with ordinary links

The simplest way to create navigation is to use standard HTML anchors.

```html
<a href="/dashboard/">Dashboard</a>
<a href="/reports/">Reports</a>
<a href="/settings/">Settings</a>
```

To enable navigation enhancement and active-link tracking, place links inside `<spice-nav>`:

```html
<spice-nav>
    <a href="/dashboard/">Dashboard</a>
    <a href="/reports/">Reports</a>
    <a href="/settings/">Settings</a>
</spice-nav>
```

The links remain standard anchors. The navigation element enhances eligible links.

## Active navigation links

SpiceJS tracks the current location and updates active navigation links.

The default active CSS class is:

```text
active
```

The active link also receives:

```html
aria-current="page"
```

When a link is no longer active, the active class and `aria-current` attribute are removed.

### Active-link attributes

The following attributes can be used on navigation links:

| Attribute | Purpose |
|---|---|
| `data-spice-active-class` | Sets the CSS class used for active state |
| `data-spice-exact` | Requires an exact path match |
| `data-spice-match-query` | Includes the query string when matching |

For example:

```html
<spice-nav>
    <a
        href="/reports/"
        data-spice-active-class="active font-semibold">

        Reports
    </a>

    <a
        href="/settings/"
        data-spice-exact="true">

        Settings
    </a>
</spice-nav>
```

By default, path matching recognises nested paths. For example, a link to `/reports/` can remain active while navigating to `/reports/monthly/`.

Set `data-spice-exact="true"` when the link should only be active for an exact path match.

## Spice Link

Use `<spice-link>` when you want to declare a navigation destination and active-link behaviour through a custom element.

```html
<spice-link
    to="/reports/"
    active-class="active"
    exact="false">

    Reports
</spice-link>
```

Available attributes:

| Attribute | Purpose |
|---|---|
| `to` | Destination URL |
| `exact` | Enables exact path matching |
| `active-class` | CSS class applied when active |
| `match-query` | Includes the query string in active-link matching |

## Spice Button

Use `<spice-button>` when a request should be initiated through a button rather than an anchor.

```html
<spice-button to="/reports/">
    Open reports
</spice-button>
```

The element supports a request method and browser URL history configuration.

GET requests use URL history updates by default. Other methods require `push-url` to be explicitly enabled.

See [Spice Elements](elements.md#spice-button) for its attributes and defaults.

## Automatic link enhancement

Use `<spice-boost>` when you want eligible descendant anchors to receive HTMX navigation enhancement.

```html
<spice-boost>
    <a href="/dashboard/">Dashboard</a>
    <a href="/reports/">Reports</a>
</spice-boost>
```

Spice Boost applies inherited navigation configuration to eligible links.

Unlike `<spice-nav>`, it does not provide active-link tracking.

When links are added dynamically, call `process()` to process the new content. The method returns the number of links processed.

## Navigation configuration

Navigation elements can inherit configuration from an enclosing `<spice-app>` element.

For example:

```html
<spice-app
    target="#main-content"
    swap="innerHTML"
    push-url="true">

    <spice-nav>
        <a href="/dashboard/">Dashboard</a>
        <a href="/reports/">Reports</a>
    </spice-nav>

    <main id="main-content">
        <!-- Page content -->
    </main>
</spice-app>
```

This provides a common place to configure navigation and request behaviour for the application interface.

## Django application menus

Django-generated menus can use ordinary anchors inside `<spice-nav>`.

For example:

```django
<spice-nav class="space-y-2">
    {% for item in app_menu %}
        {% if item.url %}
            <a href="{{ item.url }}">
                {% if item.icon %}
                    <i class="{{ item.icon }}"></i>
                {% endif %}

                <span>{{ item.title }}</span>
            </a>
        {% endif %}
    {% endfor %}
</spice-nav>
```

Nested menu items can use the Collapse interaction to show and hide submenu content.

```django
<div data-accordion>
    <button
        type="button"
        data-toggle="collapse"
        data-target="#submenu-{{ item.id }}"
        aria-expanded="false">

        {{ item.title }}

        <svg data-collapse-chevron>
            <!-- Chevron icon -->
        </svg>
    </button>

    <div
        id="submenu-{{ item.id }}"
        data-collapse-content
        data-open="false"
        class="hidden">

        {% for subitem in item.children %}
            <a href="{{ subitem.url }}">
                {{ subitem.title }}
            </a>
        {% endfor %}
    </div>
</div>
```

This allows Django to generate the menu structure while Djangospice handles navigation and collapse interactions.

## Browser history

Enhanced navigation integrates with browser history.

When navigation updates the browser location, active navigation links are refreshed to reflect the current page. Browser back and forward navigation are also supported.

This provides an SPA-like navigation experience while retaining normal URLs and Django views.

## Django views and URLs

Navigation continues to use Django's URL configuration and views.

You do not need to create a separate client-side route definition for every Django page.

Create your Django URL patterns and views as usual. Use the navigation elements and attributes to enhance how links are handled in the browser.

## Choosing a navigation element

| Element | Use it when |
|---|---|
| `<spice-nav>` | You need enhanced links with active-link tracking |
| `<spice-link>` | You need an individual enhanced navigation link |
| `<spice-button>` | You need to initiate a request through a button |
| `<spice-boost>` | You need to enhance eligible descendant anchors without active-link tracking |

Use ordinary anchors whenever enhanced navigation is not required. This keeps the markup simple and preserves standard browser navigation.