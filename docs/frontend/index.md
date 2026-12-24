# Frontend

Djangospice provides a lightweight frontend environment for building interactive Django applications without requiring a large JavaScript framework.

It combines Django templates, HTMX, SpiceJS, Spice Elements and built-in UI components to provide a consistent way to build responsive, interactive application interfaces.

The approach is server-driven: Django remains responsible for rendering pages and processing application logic, while HTMX and SpiceJS enhance the browser experience with asynchronous requests, navigation and client-side interactions.

You can build dashboards, administration interfaces, forms, navigation systems and other interactive applications using familiar HTML and Django templates.

## Frontend philosophy

Djangospice follows a simple principle:

**HTML first. Django handles the application. HTMX handles communication. SpiceJS handles browser behaviour.**

Instead of requiring developers to build an independent frontend application, Djangospice enhances the traditional Django development workflow.

- Use Django templates to render application interfaces.
- Use HTMX to communicate with Django views and update parts of a page.
- Use SpiceJS for application lifecycle and browser-side functionality.
- Use Spice Elements to add navigation and application behaviour to HTML.
- Use built-in UI components for common interface interactions.
- Use Vite to develop and compile frontend assets.

## Frontend technologies

| Technology | Purpose |
|---|---|
| Django Templates | Page rendering, layouts and reusable templates |
| HTMX | Asynchronous requests and partial page updates |
| SpiceJS | Frontend application runtime and browser-side coordination |
| Spice Elements | HTML elements enhanced with application behaviour |
| Spice UI | Built-in interactive UI components |
| Vite | Frontend asset development and compilation |

## What you can build

The Djangospice frontend supports common application interface requirements, including:

- SPA-like navigation with browser history support.
- Server-driven forms and partial page updates.
- Reusable page layouts and navigation menus.
- Dropdown menus and collapsible sections.
- Modals, offcanvas panels, sidebars and tabs.
- Loading indicators and toast containers.
- Interactive tables and lookup interfaces.
- Realtime interfaces using WebSockets.

These capabilities allow developers to build rich application interfaces while keeping most application logic in Django.

## How the frontend works

A typical Djangospice page follows this workflow:

1. Django renders the initial HTML using templates.
2. SpiceJS and HTMX provide browser-side functionality.
3. Navigation and interactive elements initiate requests when appropriate.
4. Django processes requests and returns responses.
5. HTMX updates the relevant page content.
6. SpiceJS and the built-in UI functionality continue working with the updated interface.

This provides an SPA-like experience without turning the application into a separately maintained client-rendered frontend.

## Frontend documentation

- **[SpiceJS](spicejs.md):** Frontend runtime and application usage.
- **[UI Components](components.md):** Built-in interactive components.
- **[Spice Elements](elements.md):** Custom HTML elements and declarative interactions.
- **[Navigation](navigation.md):** Enhanced links, menus and SPA-style navigation.
- **[Realtime Communication](realtime.md):** WebSocket communication from the browser.
- **[Asset Management](assets.md):** Developing, discovering and compiling frontend assets.

## Getting started

Djangospice project scaffolds include the frontend setup and Vite configuration.

Install frontend dependencies:

```bash
npm install
```

Start the frontend development process:

```bash
npm run dev
```

Start the Django development server separately:

```bash
python manage.py runserver
```

For production, compile the frontend assets:

```bash
npm run build
```

You can then build your application using ordinary Django templates enhanced by Djangospice.