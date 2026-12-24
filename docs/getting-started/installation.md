# Installation

Djangospice can be installed using Python's package manager, pip.

The main `djangospice` package includes the Djangospice command-line interface (`djangospice-cli`) as a dependency. This means that installing Djangospice provides both the framework runtime and the CLI tools required to create projects and generate application boilerplates.

## Requirements

Before installing Djangospice, ensure your development environment meets the following requirements:

| Requirement | Version / Description |
|---|---|
| Python | 3.12 or later |
| Node.js | Required for frontend development |
| npm | Required for frontend dependency management |
| PostgreSQL | Recommended database, or another supported database |
| Redis | Required for background jobs and real-time features |

## Installing Djangospice

Install Djangospice using pip:

```bash
pip install djangospice
```

This installs:

- Djangospice framework runtime.
- Djangospice CLI.
- Required Python dependencies declared by the packages.

You can now use the `djangospice` command to access the framework's command-line tools.

## Installing the CLI Independently

The Djangospice CLI can also be installed independently:

```bash
pip install djangospice-cli
```

This option is useful when you only need the command-line tools for generating projects and application boilerplates without explicitly installing the framework runtime as a separate package.

## Verifying the Installation

Verify that Djangospice is installed:

```bash
pip show djangospice
```

Verify that the CLI is available:

```bash
djangospice --help
```

The CLI displays the available framework commands and their usage.

## Updating Djangospice

To upgrade Djangospice to the latest available version:

```bash
pip install --upgrade djangospice
```

This also updates the CLI dependency according to the package's declared dependency requirements.

To upgrade the CLI independently:

```bash
pip install --upgrade djangospice-cli
```

## Uninstalling Djangospice

To uninstall Djangospice:

```bash
pip uninstall djangospice
```

If you installed the CLI independently and no longer need it:

```bash
pip uninstall djangospice-cli
```

## Next Steps

With Djangospice installed, you are ready to create your first project.

[Create Your First Project](create-project.md) to learn how to generate a project using the Djangospice CLI and its available boilerplates.