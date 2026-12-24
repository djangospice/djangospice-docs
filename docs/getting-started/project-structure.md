# Project Structure

A Djangospice project follows a structured layout built around Django's project architecture and extended with Djangospice application conventions.

The structure separates application code, configuration, frontend assets, templates, deployment scripts and supporting resources. This makes projects easier to maintain as they grow.

## Overview

A newly generated Djangospice project has the following structure:

```text
myproject/
├── apps/
│   ├── users/
│   └── home/
├── assets/
├── bin/
│   ├── stubs/
│   ├── service/
│   │   ├── app.sh
│   │   ├── queue.sh
│   │   ├── schedule.sh
│   │   └── scheduler.sh
│   ├── manage.sh
│   └── deploy.sh
├── config/
│   ├── settings/
│   │   ├── __init__.py
│   │   ├── api.py
│   │   ├── apps.py
│   │   ├── base.py
│   │   ├── local.py
│   │   ├── production.py
│   │   └── test.py
│   ├── __init__.py
│   ├── asgi.py
│   ├── routes.py
│   ├── tasks.py
│   └── wsgi.py
├── errors/
│   ├── __init__.py
│   ├── exceptions.py
│   ├── handlers.py
│   └── middleware.py
├── media/
├── requirements/
│   ├── base.txt
│   ├── development.txt
│   └── production.txt
├── static/
├── templates/
├── .env
├── .env-example
├── .gitignore
├── .editorconfig
├── .gitattributes
├── manage.py
├── server.py
├── package.json
├── vite.config.js
└── README.md
```

## Applications

The `apps/` directory contains the applications that make up your project.

A generated project includes two default applications:

- `users` — provides the user application foundation.
- `home` — provides the initial home application.

Djangospice applications use the Djangospice package registration system.

### Application Registration

Djangospice applications inherit from:

```python
from djangospice.package import AppConfig
```

Applications using the Djangospice `AppConfig` are discovered and registered automatically through the package registration mechanism.

This means you do not need to manually register every Djangospice application in `config/settings/apps.py`.

### Application Structure

A typical Djangospice application follows a feature-oriented structure:

```text
apps/example/
├── __init__.py
├── apps.py
├── urls.py
├── schedule.py
├── api/
│   └── __init__.py
├── models/
│   └── __init__.py
├── views/
│   └── __init__.py
├── forms/
│   └── __init__.py
├── tables/
│   └── __init__.py
├── filters/
│   └── __init__.py
├── widgets/
│   └── __init__.py
├── components/
│   └── __init__.py
├── events/
│   └── __init__.py
├── listeners/
│   └── __init__.py
├── jobs/
│   └── __init__.py
├── notifications/
│   └── __init__.py
├── mails/
│   └── __init__.py
└── templates/
    ├── views/
    ├── widgets/
    ├── components/
    └── mails/
```

Each directory groups related application functionality.

| Directory | Responsibility |
|---|---|
| `api/` | Application API functionality. |
| `models/` | Application data models. |
| `views/` | Application views. |
| `forms/` | Form definitions and handling. |
| `tables/` | Data table definitions. |
| `filters/` | Filtering functionality. |
| `widgets/` | Reusable application widgets. |
| `components/` | Application components. |
| `events/` | Application events. |
| `listeners/` | Event listeners. |
| `jobs/` | Background jobs. |
| `notifications/` | Application notifications. |
| `mails/` | Email-related functionality. |
| `templates/` | Templates belonging to the application. |
| `schedule.py` | Application scheduling definitions. |

The generator can create applications with a minimal structure where appropriate. Additional directories and files can be introduced as the application grows.

## Project Configuration

The `config/` directory contains the Django project configuration and runtime entry points.

### Settings

Djangospice organizes settings into separate modules under `config/settings/`.

| File | Responsibility |
|---|---|
| `base.py` | Shared project settings. |
| `apps.py` | Application registration configuration. |
| `api.py` | API-specific settings. |
| `local.py` | Local development settings. |
| `production.py` | Production settings. |
| `test.py` | Automated testing settings. |

The active settings module is selected using the `DJANGO_SETTINGS_MODULE` environment variable.

### Runtime Entry Points

| File | Responsibility |
|---|---|
| `asgi.py` | ASGI application entry point. |
| `wsgi.py` | WSGI application entry point. |
| `routes.py` | Project route configuration. |
| `tasks.py` | Project task configuration. |

### Django Management

The `manage.py` file is the standard Django management entry point.

You can continue using Django management commands:

```bash
python manage.py migrate
python manage.py runserver
python manage.py createsuperuser
```

Djangospice also provides additional management commands through the same entry point.

## Frontend Assets

The project separates frontend source assets from generated and collected static files.

| Directory or file | Responsibility |
|---|---|
| `assets/` | Frontend source assets. |
| `static/` | Static files and collected assets. |
| `package.json` | Frontend dependencies and scripts. |
| `vite.config.js` | Vite configuration. |
| `templates/` | Project-level Django templates. |

Djangospice provides an asset management subsystem for discovering, building, watching and cleaning application assets.

Its management commands include:

```bash
djangospice assets discover
djangospice assets build
djangospice assets watch
djangospice assets clean
```

For production builds:

```bash
djangospice assets build --production
```

See the Frontend documentation for more information about asset discovery and compilation.

## Templates

The project-level `templates/` directory contains templates shared across the project.

Applications can also maintain their own templates within their respective application directories.

This keeps application-specific presentation close to the functionality it belongs to while allowing shared layouts and templates to remain at project level.

## Error Handling

The `errors/` directory provides a central location for project-level error handling.

| File | Responsibility |
|---|---|
| `exceptions.py` | Custom exception definitions. |
| `handlers.py` | Error handling functions. |
| `middleware.py` | Request and response middleware. |

This separates project-wide error handling from individual application implementations.

## Dependencies

The `requirements/` directory organizes Python dependencies.

| File | Responsibility |
|---|---|
| `base.txt` | Shared Python dependencies. |
| `development.txt` | Development dependencies and shared requirements. |
| `production.txt` | Production dependencies and shared requirements. |

This provides separate dependency definitions for development and production environments.

## Deployment and Service Management

The `bin/` directory contains scripts used for deployment and service management.

```text
bin/
├── stubs/
├── service/
│   ├── app.sh
│   ├── queue.sh
│   ├── schedule.sh
│   └── scheduler.sh
├── manage.sh
└── deploy.sh
```

The directory contains:

- `stubs/` — Supervisor configuration templates.
- `service/` — scripts for the application and background services.
- `manage.sh` — service management support.
- `deploy.sh` — deployment automation.

The project also includes `server.py`, which provides a unified entry point for production deployment and service management.

See the Deployment documentation for details.

## Environment Files

The project includes two environment files:

| File | Purpose |
|---|---|
| `.env` | Active project environment configuration. |
| `.env-example` | Example environment configuration. |

The project generator creates `.env` automatically, including an initial Django secret key and database name.

Keep environment-specific secrets out of source control.

## Summary

A Djangospice project combines familiar Django conventions with an organized application structure and additional framework capabilities.

The project layout provides clear separation between:

- Applications and their functionality.
- Project configuration and runtime entry points.
- Frontend source assets and generated static files.
- Shared and application-specific templates.
- Error handling.
- Dependencies.
- Deployment and background services.

Continue to [Configuration](configuration.md) to learn how to configure your Djangospice project.