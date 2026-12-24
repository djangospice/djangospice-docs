# SpiceJS

SpiceJS is the JavaScript application runtime used by Djangospice.

It provides the browser-side foundation for Djangospice applications, coordinating application startup, lifecycle management, frontend services and integrations.

SpiceJS is designed to work alongside Django and HTMX. It does not require developers to build a separate JavaScript application or replace Django's server-rendered approach.

## Application instance

The Djangospice frontend bundle creates the application instance and exposes it globally as:

```javascript
const app = globalThis.djangospice;
```

The application instance is available to the project's frontend entry point and other JavaScript modules.

The generated project entry point uses this instance to register project libraries and start the application.

## Frontend entry point

The generated project uses `static/js/app.js` as its frontend entry point.

A typical entry point looks like this:

```javascript
import "@/css/app.css";
import "@fortawesome/fontawesome-free/js/all";

import { Libraries } from "./libs.js";

const app = globalThis.djangospice;

app.initializers.register("libraries", Libraries);

app.start().catch((error) => {
    console.error(
        "Project application failed to start:",
        error
    );
});

export default app;
```

The entry point is responsible for loading project assets, registering project-specific frontend setup and starting the Djangospice application.

Keep application startup in this entry point rather than starting the runtime independently from individual page scripts.

## Registering frontend libraries

The generated project provides a `libs.js` module for configuring browser libraries used by the application.

For example, the generated setup registers HTMX and Alpine.js:

```javascript
import htmx from "htmx.org";
import Alpine from "alpinejs";

export const Libraries = {
    initialize(app) {
        globalThis.htmx = htmx;
        globalThis.Alpine = Alpine;

        app.libraries = {
            htmx,
            Alpine,
        };

        this.configureAlpine(app);
        this.configureHTMX(app);
    },

    configureAlpine(app) {
        const Alpine = app.libraries?.Alpine;

        if (!Alpine) {
            throw new Error("Alpine.js has not been registered.");
        }

        if (Alpine._started) return;

        Alpine.start();
    },

    configureHTMX(app) {
        const htmx = app.libraries?.htmx;

        if (!htmx) {
            throw new Error("HTMX has not been registered.");
        }

        const handler = (event) => {
            const csrfToken = document
                .querySelector('meta[name="csrf-token"]')
                ?.getAttribute("content");

            if (csrfToken) {
                event.detail.headers["X-CSRFToken"] = csrfToken;
            }
        };

        document.addEventListener(
            "htmx:configRequest",
            handler
        );
    },
};
```

This setup makes HTMX and Alpine available to the application and configures HTMX requests to include Django's CSRF token when the page provides the corresponding meta tag.

The generated base template includes the CSRF meta tag.

## Using HTMX

HTMX handles communication between the browser and Django views.

For example, a form can submit asynchronously and update a specific page section:

```html
<form
    hx-post="/reports/filter/"
    hx-target="#report-results"
    hx-swap="innerHTML">

    <!-- Form fields -->

    <button type="submit">
        Apply filters
    </button>
</form>

<div id="report-results">
    <!-- Server-rendered results -->
</div>
```

Django remains responsible for validating the request and rendering the response.

The HTMX attributes determine how the request is sent and where the returned content is placed.

## Using Alpine.js

Alpine.js can be used for small interactions that are local to the browser and do not require a server request.

For example:

```html
<div x-data="{ expanded: false }">
    <button
        type="button"
        @click="expanded = !expanded">

        Toggle details
    </button>

    <div x-show="expanded">
        Additional information
    </div>
</div>
```

Use Alpine when local reactive behaviour is useful. For server-driven interactions, prefer HTMX and the built-in Djangospice components where they already provide the required behaviour.

## Application lifecycle

The frontend application is started through the project entry point.

The generated setup registers its frontend initialization before calling `app.start()`.

This gives the application a central place to prepare its frontend dependencies and start the runtime.

## Writing custom JavaScript

Custom JavaScript can be organized into separate project modules and imported from the frontend entry point.

For example:

```javascript
import "./modules/dashboard.js";
import "./modules/forms.js";
import "./modules/notifications.js";
```

Keep custom scripts focused on application-specific behaviour.

Prefer the following approaches:

- Django templates for page structure.
- HTMX for server communication.
- Spice Elements for navigation and application behaviour.
- Built-in UI components for common interactions.
- Alpine.js for small local reactive interactions.
- Custom JavaScript for functionality specific to your application.

This keeps frontend code small, maintainable and closely integrated with the Django application.