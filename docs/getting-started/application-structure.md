# Application Structure

Djangospice applications are the primary building blocks of a Djangospice project.

Each application encapsulates a particular area of functionality and can contain its own models, views, forms, tables, filters, widgets, components, events, jobs, notifications and other resources.

Djangospice extends Django's application architecture with automatic application discovery, application metadata and runtime integration.

## Creating an Application

Use the Djangospice CLI to generate an application:

```bash
djangospice make:app products
```

The application is created inside the project's `apps/` directory.

```text
apps/
├── users/
├── home/
└── products/
```

You can create as many applications as your project requires.

For example, an education management system might contain:

```text
apps/
├── users/
├── students/
├── admissions/
├── academics/
├── finance/
├── human_resources/
└── reports/
```

Each application can be developed independently while participating in the same project runtime.

## Application Configuration

Djangospice applications use the framework's `AppConfig` class:

```python
from djangospice.package import AppConfig


class ProductsConfig(AppConfig):
    pass
```

This extends Django's native application configuration and provides additional Djangospice application capabilities.

You can configure your application using its `apps.py` file.

### Application Metadata

Djangospice applications support metadata that identifies the application and describes its purpose.

```python
from djangospice.package import AppConfig


class ProductsConfig(AppConfig):
    name = "apps.products"

    app_key = "products"
    app_name = "Product Management"
    app_version = "1.0.0"
    app_description = "Manage products and product catalogues."
    app_author = "Development Team"
    app_homepage = "https://example.com/products"
```

The available attributes include:

| Attribute | Description |
|---|---|
| `name` | Python import path of the application. |
| `label` | Django application label. |
| `verbose_name` | Human-readable application name. |
| `namespace` | Application namespace. |
| `app_key` | Application identifier. |
| `app_name` | Application display name. |
| `app_version` | Application version. |
| `app_package` | Application package identifier. |
| `app_description` | Application description. |
| `app_author` | Application author. |
| `app_icon` | Application icon. |
| `app_url` | Application URL. |
| `app_homepage` | Application homepage. |

Djangospice provides defaults for several attributes, so you only need to declare values you want to customize.

### Application Namespaces

Each application has a namespace used to identify it within the project.

You can explicitly configure it:

```python
class ProductsConfig(AppConfig):
    namespace = "products"
```

When omitted, Djangospice derives the namespace from the application configuration.

Namespaces are particularly useful when organizing application URLs and identifying application resources.

### Application URLs

Djangospice supports application URL prefixing and namespacing.

Both are enabled by default:

```python
class ProductsConfig(AppConfig):
    prefix_urls = True
    namespace_urls = True
```

You can also configure the application's URL:

```python
class ProductsConfig(AppConfig):
    app_url = "/products"
```

When no URL is provided, Djangospice derives a default from the application namespace.

### Application Icons

Applications can define an icon for use in application interfaces, menus and dashboards.

```python
class ProductsConfig(AppConfig):
    app_icon = "products.png"
```

By default, Djangospice uses the following static path:

```text
/static/products/icon.png
```

You can retrieve the resolved icon URL using:

```python
icon_url = ProductsConfig.get_icon_url()
```

### Application Permissions

Applications can declare their own permissions through `app_permissions`.

```python
from djangospice.package import AppConfig, Permission


class ProductsConfig(AppConfig):
    app_key = "products"
    app_name = "Product Management"

    app_permissions = (
        Permission(
            codename="view_products",
            name="Can view products",
        ),
        Permission(
            codename="manage_products",
            name="Can manage products",
        ),
    )
```

Djangospice also provides a default application management permission.

You can retrieve the complete permission collection using:

```python
permissions = ProductsConfig.get_permissions()
```

### Application Dependencies

Applications can declare dependencies using `app_dependencies`.

```python
class ProductsConfig(AppConfig):
    app_dependencies = (
        # Application dependency declarations
    )
```

Dependencies are represented using Djangospice's `Dependency` definition.

## Application Structure

Djangospice applications follow a modular directory structure.

A typical application may look like this:

```text
products/
├── __init__.py
├── apps.py
├── urls.py
├── schedule.py
├── api/
├── models/
├── views/
├── forms/
├── tables/
├── filters/
├── widgets/
├── components/
├── events/
├── listeners/
├── jobs/
├── notifications/
├── mails/
└── templates/
    ├── views/
    ├── widgets/
    ├── components/
    └── mails/
```

Each directory provides a place for a particular application resource.

| Directory | Purpose |
|---|---|
| `api/` | API resources. |
| `models/` | Application data models. |
| `views/` | Application views. |
| `forms/` | Form definitions. |
| `tables/` | Table definitions. |
| `filters/` | Filtering definitions. |
| `widgets/` | Reusable application widgets. |
| `components/` | Reusable application components. |
| `events/` | Application events. |
| `listeners/` | Event listeners. |
| `jobs/` | Background jobs. |
| `notifications/` | Notification definitions. |
| `mails/` | Mail-related resources. |
| `templates/` | Application templates. |
| `schedule.py` | Application scheduling definitions. |
| `urls.py` | Application URL configuration. |
| `apps.py` | Application configuration. |

Not every application needs every resource. Start with the functionality your application requires and add other resources as the application grows.

## Automatic Application Registration

Djangospice automatically discovers and registers applications that follow its application architecture.

You do not need to manually maintain a list of every Djangospice application in `INSTALLED_APPS`.

Create an application using the CLI, configure its `AppConfig`, and let Djangospice handle application discovery and registration.

This keeps project configuration manageable as the number of applications increases.

You can still use ordinary Django applications through the project's standard application configuration.

## Automatic Runtime Integration

Registered Djangospice applications participate in the project's runtime through centralized framework integration.

This includes HTTP routing, API routing, WebSocket routing and background task discovery.

### HTTP and API Routes

Djangospice provides centralized HTTP and API route integration.

Applications can define their own URL configurations, while the project incorporates the routes through Djangospice:

```python
from djangospice.urls import api_urlpatterns, http_urlpatterns
```

The project URL configuration integrates them into Django:

```python
urlpatterns += [
    *api_urlpatterns(),
]

urlpatterns += i18n_patterns(
    *http_urlpatterns(),
)
```

This means developers do not need to manually include every application route in the project URL configuration.

### WebSocket Routes

Djangospice integrates application WebSocket routing with Django Channels.

The project ASGI configuration obtains WebSocket patterns through:

```python
from djangospice.urls import websocket_urlpatterns
```

These patterns are connected to the ASGI application:

```python
ws_patterns = websocket_urlpatterns()

application = ProtocolTypeRouter({
    "http": asgi_application,
    "websocket": AuthMiddlewareStack(
        URLRouter(ws_patterns)
    ),
})
```

This provides a unified entry point for HTTP and WebSocket connections.

### Background Task Discovery

Djangospice integrates application background tasks with Celery.

The project Celery configuration enables automatic task discovery:

```python
app.autodiscover_tasks()
```

Celery discovers task modules associated with registered Django applications.

This allows applications to organize their own background tasks without requiring manual imports into the project-level Celery configuration.

For example:

```text
products/
└── tasks.py
```

Tasks defined in supported application task modules can participate in the project's Celery task processing.

## Django Compatibility

Djangospice applications remain Django applications.

You can continue using Django's:

- Models and ORM.
- Views and URL patterns.
- Forms and templates.
- Middleware.
- Authentication and permissions.
- Management commands.
- Third-party applications.

Djangospice adds capabilities around the existing Django architecture without preventing you from using Django directly.

## Best Practices

- Keep applications focused on a particular business or functional area.
- Keep application-specific resources inside their respective applications.
- Declare application metadata where it adds value.
- Use application permissions to describe application-level access requirements.
- Declare dependencies where an application relies on other packages.
- Avoid placing unrelated functionality in a single application.

## Summary

Djangospice applications provide a modular way to organize project functionality.

With the Djangospice application architecture, you can:

- Generate applications using the CLI.
- Configure application identity and metadata.
- Organize models, views, forms and other resources.
- Declare application URLs, icons and permissions.
- Use automatic application discovery and registration.
- Integrate HTTP, API and WebSocket routes.
- Discover background tasks through Celery.
- Continue using Django's native application capabilities.

The result is a structured application development experience built on Django.
