# Creating Your First Project

Djangospice provides a project generator that creates a ready-to-use Django project with a predefined application structure, environment configuration, frontend directories and deployment scripts.

You can create a project in a new directory or generate it directly inside an existing directory.

## Creating a Project

### Create a New Project Directory

Run the `new` command followed by your project name:

```bash
djangospice new myproject
```

The generator creates a new directory named `myproject` and populates it with the Djangospice project scaffold.

Navigate into the project:

```bash
cd myproject
```

### Create a Project in the Current Directory

You can also generate a project inside your current working directory:

```bash
mkdir myproject
cd myproject
djangospice new .
```

Using `.` tells the generator to create the project in the current directory instead of creating a separate project directory.

## What Gets Generated?

The project generator creates the foundational structure required to develop and run a Djangospice application.

### Default Applications

Every generated project includes two applications:

| Application | Purpose |
|---|---|
| `users` | Provides the project's user application foundation. |
| `home` | Provides the initial home application. |


### Environment Configuration

The generator automatically creates:

- `.env` containing the initial project environment configuration.
- `.env-example` as an environment configuration reference.
- A newly generated Django secret key.
- An initial database name derived from the project name.

Review `.env` and configure the database, Redis, allowed hosts and other environment-specific values before running the application.

### Project Directories

The generator creates the required project directories, including:

- `apps/`
- `templates/`
- `static/`
- `media/`
- `assets/`

It also generates the project's deployment and service management scripts into `bin/`.

## Project Structure

A generated project follows this structure:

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

## Installing Dependencies

Before running the project, create and activate a Python virtual environment:

```bash
python -m venv .venv
```

On Windows:

```powershell
.venv\Scripts\activate
```

On Linux and macOS:

```bash
source .venv/bin/activate
```

Install the development dependencies:

```bash
djangospice install:dev
```

For production environments, install:

```bash
djangospice install:prod
```

Install frontend dependencies:

```bash
npm install
```

Build djangospice assets:

```bash
djangospice assets build
```

## Configuring the Environment

Open the generated `.env` file and review its configuration.

In particular, ensure that:

- The appropriate Django settings module is selected.
- The database connection is correct.
- Redis is configured and accessible.
- Allowed hosts are configured for the environment.
- Any required external service credentials are provided.

The default local settings module is:

```dotenv
DJANGO_SETTINGS_MODULE=config.settings.local
```

For production:

```dotenv
DJANGO_SETTINGS_MODULE=config.settings.production
```

## Preparing the Database

Once the database connection is configured, apply migrations:

```bash
djangospice migrate
```

This creates the database tables required by Django and the installed applications.

## Running the Application

Start the frontend development process:

```bash
npm run dev
```

In a separate terminal, start the Django development server:

```bash
djangospice runserver
```

Open your browser at:

```text
http://localhost:8000
```

For production frontend assets, run:

```bash
npm run build
```

## Generating Applications

With your project created, you can start building its functionality.

For example, generate a `products` application:

```bash
djangospice make:app products
```

The CLI also provides generators for models, views, forms, tables, filters, widgets, components, events, jobs, listeners, notifications and other supported artifacts.

See the [Command-Line Interface](../../cli/index.md) documentation for the available commands.

## Next Steps

Your Djangospice project is now generated and ready for development.

Continue to [Project Structure](project-structure.md) to understand the project architecture, configuration, application registration and how Djangospice extends Django.