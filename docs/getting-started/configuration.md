# Configuration

Djangospice uses environment variables to configure Django applications and their supporting services.

The generated project includes a `.env` file containing the initial configuration. These settings control application behavior, security, database connectivity, authentication, email delivery, Redis and other integrations.

This approach allows you to maintain different configurations for local development, testing and production without changing application code.

## Environment File

The project generator automatically creates `.env` and `.env-example`.

- `.env` contains the active environment configuration.
- `.env-example` provides a reference for the available configuration variables.

The generator also initializes a Django secret key and database name when creating the project.

Keep `.env` out of source control, especially when it contains passwords, secret keys or external service credentials.

## Application Configuration

These variables control the main Django application settings.

```dotenv
DJANGO_READ_DOT_ENV_FILE=True
DJANGO_SETTINGS_MODULE=config.settings.local
DJANGO_SECRET_KEY=your-secret-key
DJANGO_ADMIN_URL=admin/
DJANGO_HOST=localhost
DJANGO_PORT=8000
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1
DJANGO_DEBUG=True
```

| Variable | Description |
|---|---|
| `DJANGO_READ_DOT_ENV_FILE` | Controls whether the application reads configuration from the `.env` file. |
| `DJANGO_SETTINGS_MODULE` | Specifies the active Django settings module. |
| `DJANGO_SECRET_KEY` | Secret key used by Django for cryptographic signing and security-related functionality. |
| `DJANGO_ADMIN_URL` | URL path used to access the Django administration interface. |
| `DJANGO_HOST` | Host address used by the application configuration. |
| `DJANGO_PORT` | Port used by the application configuration. |
| `DJANGO_ALLOWED_HOSTS` | Comma-separated list of hostnames permitted to access the application. |
| `DJANGO_DEBUG` | Enables or disables Django debug mode. |

### Settings Modules

Djangospice separates project settings by environment.

| Settings module | Purpose |
|---|---|
| `config.settings.base` | Shared configuration. |
| `config.settings.local` | Local development configuration. |
| `config.settings.production` | Production configuration. |
| `config.settings.test` | Automated testing configuration. |
| `config.settings.api` | API-specific configuration. |

For local development:

```dotenv
DJANGO_SETTINGS_MODULE=config.settings.local
DJANGO_DEBUG=True
```

For production:

```dotenv
DJANGO_SETTINGS_MODULE=config.settings.production
DJANGO_DEBUG=False
```

The production environment should use a secure secret key, appropriate allowed hosts and properly configured external services.

### Allowed Hosts

`DJANGO_ALLOWED_HOSTS` accepts a comma-separated list of hostnames.

For local development:

```dotenv
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1
```

For production, specify the actual domains serving your application:

```dotenv
DJANGO_ALLOWED_HOSTS=example.com,www.example.com
```

Do not use unrestricted host configuration in production.

## CORS Configuration

Cross-Origin Resource Sharing (CORS) controls which external origins are permitted to make browser requests to your application.

```dotenv
CORS_ALLOWED_ORIGINS=http://localhost:3000,http://localhost:5173
```

The variable accepts a comma-separated list of allowed origins.

For example:

```dotenv
CORS_ALLOWED_ORIGINS=https://app.example.com,https://portal.example.com
```

During development, the configuration commonly includes local frontend development servers.

In production, specify only the origins that should be allowed to communicate with your application.

## Redis Configuration

Djangospice uses Redis for supporting background processing and real-time functionality.

```dotenv
REDIS_URL=redis://localhost:6379/0
```

| Variable | Description |
|---|---|
| `REDIS_URL` | Redis connection URL. |

The default local configuration connects to Redis on port `6379`, using database `0`.

A typical Redis URL follows this format:

```text
redis://[:password@]host:port/database
```

For production, configure the URL to point to your actual Redis service and protect the connection with appropriate credentials and network restrictions.

Ensure Redis is running and accessible before starting services that depend on it.

## Superuser Credentials

The project includes configuration variables for initial superuser credentials.

```dotenv
SUPERUSER_EMAIL=admin@example.com
SUPERUSER_PASSWORD=your-secure-password
```

| Variable | Description |
|---|---|
| `SUPERUSER_EMAIL` | Email address configured for the initial superuser. |
| `SUPERUSER_PASSWORD` | Password configured for the initial superuser. |

These values should be treated as sensitive credentials.

Use strong, unique credentials and do not publish real passwords in source control or documentation.

## Authentication Configuration

Authentication-related settings control account registration and email verification behavior.

```dotenv
ACCOUNT_ALLOW_REGISTRATION=True
ACCOUNT_EMAIL_VERIFICATION=optional
```

| Variable | Description |
|---|---|
| `ACCOUNT_ALLOW_REGISTRATION` | Controls whether account registration is permitted. |
| `ACCOUNT_EMAIL_VERIFICATION` | Defines the email verification policy during account registration. |

The email verification setting supports the configured authentication integration's verification policies.

For example, `optional` allows registration without requiring email verification as a mandatory step.

Review these settings before deploying an application where account registration or verified email addresses are security requirements.

## Database Configuration

Djangospice projects support PostgreSQL as the recommended database configuration.

```dotenv
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=myproject
DATABASE_USER=postgres
DATABASE_PASSWORD=your-database-password
```

| Variable | Description |
|---|---|
| `DATABASE_HOST` | Database server hostname or IP address. |
| `DATABASE_PORT` | Database server port. |
| `DATABASE_NAME` | Name of the application database. |
| `DATABASE_USER` | Database username. |
| `DATABASE_PASSWORD` | Database user's password. |

The default PostgreSQL port is `5432`.

For local development, the database may run on the same machine as the application.

For production, configure the connection using the credentials and network address provided by your database environment.

After configuring the database, apply migrations:

```bash
python manage.py migrate
```

## Email Configuration

Email settings control outgoing email delivery.

```dotenv
EMAIL_HOST=
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=
EMAIL_HOST_PASSWORD=
DEFAULT_FROM_EMAIL=
```

| Variable | Description |
|---|---|
| `EMAIL_HOST` | SMTP server hostname. |
| `EMAIL_PORT` | SMTP server port. |
| `EMAIL_USE_TLS` | Controls whether TLS is used for the SMTP connection. |
| `EMAIL_HOST_USER` | SMTP authentication username. |
| `EMAIL_HOST_PASSWORD` | SMTP authentication password. |
| `DEFAULT_FROM_EMAIL` | Default sender address for outgoing emails. |

Example configuration:

```dotenv
EMAIL_HOST=smtp.example.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=notifications@example.com
EMAIL_HOST_PASSWORD=your-smtp-password
DEFAULT_FROM_EMAIL=notifications@example.com
```

Replace the example values with credentials provided by your email service.

Keep SMTP credentials private and use an appropriate secure connection for production email delivery.

## CAPTCHA Configuration

Djangospice projects include configuration variables for CAPTCHA integration.

CAPTCHA can be enabled or disabled depending on application requirements.

```dotenv
CAPTCHA_ENABLED=False
CAPTCHA_PROVIDER=turnstile
```

| Variable | Description |
|---|---|
| `CAPTCHA_ENABLED` | Enables or disables CAPTCHA functionality. |
| `CAPTCHA_PROVIDER` | Selects the configured CAPTCHA provider. |

The supplied configuration supports the following providers.

### Cloudflare Turnstile

```dotenv
CAPTCHA_PROVIDER=turnstile

TURNSTILE_SITE_KEY=
TURNSTILE_SECRET_KEY=
```

| Variable | Description |
|---|---|
| `TURNSTILE_SITE_KEY` | Public site key provided by Cloudflare Turnstile. |
| `TURNSTILE_SECRET_KEY` | Private secret key used for server-side verification. |

### hCaptcha

```dotenv
CAPTCHA_PROVIDER=hcaptcha

HCAPTCHA_SITE_KEY=
HCAPTCHA_SECRET_KEY=
```

| Variable | Description |
|---|---|
| `HCAPTCHA_SITE_KEY` | Public site key provided by hCaptcha. |
| `HCAPTCHA_SECRET_KEY` | Private secret key used for server-side verification. |

To enable CAPTCHA, configure the provider and its corresponding credentials:

```dotenv
CAPTCHA_ENABLED=True
CAPTCHA_PROVIDER=turnstile
TURNSTILE_SITE_KEY=your-site-key
TURNSTILE_SECRET_KEY=your-secret-key
```

Keep secret keys private. Only enable a provider after configuring its required credentials.

## Development Configuration

A typical local development configuration uses:

```dotenv
DJANGO_READ_DOT_ENV_FILE=True
DJANGO_SETTINGS_MODULE=config.settings.local
DJANGO_DEBUG=True

DJANGO_HOST=localhost
DJANGO_PORT=8000
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1

REDIS_URL=redis://localhost:6379/0

DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=myproject
DATABASE_USER=postgres
DATABASE_PASSWORD=your-database-password
```

You can adjust the remaining settings according to the services your application uses.

## Production Configuration

Production environments should use the production settings module:

```dotenv
DJANGO_READ_DOT_ENV_FILE=True
DJANGO_SETTINGS_MODULE=config.settings.production
DJANGO_DEBUG=False

DJANGO_SECRET_KEY=your-production-secret-key
DJANGO_ALLOWED_HOSTS=example.com,www.example.com
```

You must also configure:

- Production database credentials.
- Production Redis connection.
- SMTP credentials, if email delivery is required.
- CORS allowed origins.
- CAPTCHA credentials, if CAPTCHA is enabled.
- Superuser credentials, where applicable.
- Other external service credentials required by the application.

Never reuse development credentials in production.

Store production secrets securely and restrict access to the environment configuration.

## Applying Configuration Changes

After changing environment variables, restart the application and any affected background services so that they load the updated configuration.

For Django management commands, use:

```bash
python manage.py check
```

To apply database changes:

```bash
python manage.py migrate
```

## Next Steps

Continue to [Application Structure](application-structure.md) to learn about Djangospice application structure.