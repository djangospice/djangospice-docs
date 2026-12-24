# Asset Management

Djangospice uses Vite to manage frontend development and asset compilation.

The frontend asset workflow supports JavaScript and CSS development, application asset discovery, development watching and production builds.

Generated Djangospice projects include the Vite configuration and frontend package setup.

## Frontend structure

The generated project includes the following frontend directories and files:

| Path | Purpose |
|---|---|
| `assets/` | Frontend source assets |
| `static/` | Static files |
| `static/js/app.js` | Frontend application entry point |
| `package.json` | Frontend dependencies and scripts |
| `vite.config.js` | Vite configuration |

The project entry point loads the application stylesheet, project JavaScript modules and Djangospice runtime.

## Base template integration

The generated base template loads the Djangospice bundle and Vite assets.

```django
{% load static %}
{% load django_vite %}

<!DOCTYPE html>
<html lang="{{ LANGUAGE_CODE|default:'en' }}">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="csrf-token" content="{{ csrf_token }}">

    <title>{% block title %}{{ app_title }}{% endblock %}</title>

    {% djangospice_bundle %}
    {% vite_hmr_client %}
    {% vite_asset "static/js/app.js" %}

    {% block extra_head %}{% endblock %}
</head>

<body>
    {% block body %}
        {% block content %}{% endblock %}
    {% endblock body %}

    {% block extra_body %}{% endblock %}
</body>
</html>
```

The template tags provide the Djangospice bundle and Vite-managed frontend assets.

The CSRF meta tag is used by the generated HTMX configuration to include Django's CSRF token in requests.

## Install frontend dependencies

Install the project's frontend dependencies:

```bash
npm install
```

Run this after creating the project or whenever frontend dependencies change.

## Development

Start the Vite development process:

```bash
npm run dev
```

This starts the frontend development workflow, including the configured development server and hot module replacement support.

Run the Django development server separately:

```bash
python manage.py runserver
```

The Django and Vite development processes work together: Django serves the application while Vite provides the frontend development assets.

## Asset management command

Djangospice also provides an `assets` management command.

Run it through Djangospice CLI:

```bash
djangospice assets
```

The command provides four operations:

| Command | Purpose |
|---|---|
| `discover` | Discovers application frontend assets |
| `build` | Compiles frontend assets |
| `watch` | Watches frontend assets during development |
| `clean` | Removes generated frontend assets |

### Discover assets

Use `discover` to inspect the frontend assets discovered across Djangospice applications.

```bash
djangospice assets discover
```

The command reports discovered JavaScript and CSS entry points and the public application module.

### Build assets

Use `build` to compile the frontend assets:

```bash
djangospice assets build
```

The build command supports development and production modes.

Development build:

```bash
djangospice assets build --development
```

Production build:

```bash
djangospice assets build --production
```

The `--development` and `--production` options are mutually exclusive.

The build reports the generated JavaScript bundle, application module, CSS, participating applications and manifest.

### Watch assets

Use `watch` to monitor frontend assets during development:

```bash
djangospice assets watch
```

The watcher supports the frontend development workflow and hot module replacement.

### Clean generated assets

Use `clean` to remove generated frontend assets:

```bash
djangospice assets clean
```

Use this when you need to clear generated output before rebuilding.

## Production builds

The generated project provides an npm build script for compiling frontend assets for production.

```bash
npm run build
```

The Djangospice asset management command also supports production compilation:

```bash
djangospice assets build --production
```

These are separate entry points in the frontend workflow. Use the one appropriate to your project's build and deployment process.

## Recommended workflow

During development:

```bash
npm install
npm run dev
```

In another terminal:

```bash
python manage.py runserver
```

To inspect discovered application assets:

```bash
djangospice assets discover
```

To compile frontend assets for production:

```bash
npm run build
```

Or use the Djangospice asset command:

```bash
djangospice assets build --production
```

Use the asset workflow appropriate to your project and deployment process.