# Authentication

Authentication is a fundamental part of most applications. It establishes who a user is, manages their account, and determines whether they can access protected parts of an application.

Djangospice provides an authentication foundation built on Django's authentication system and Django Allauth. It brings together user accounts, email-based authentication, account management, social authentication integration, optional CAPTCHA protection, and reusable access-control utilities.

Rather than introducing a separate authentication system, Djangospice extends Django's existing capabilities. This means applications can use the provided authentication features alongside Django's standard users, permissions, groups, sessions, and authentication APIs.

## User Authentication

Every application that uses authentication needs a user model. This model represents the people who interact with the application and provides the identity used throughout its authentication and authorization workflows.

Djangospice provides `Authenticatable` as the foundation for application user models. It includes UUID-based identification, email-based authentication, optional usernames, first-login tracking, and notification support.

### Defining the User Model

Create an application-specific user model by extending `Authenticatable`:

```python
from djangospice.auth import Authenticatable


class User(Authenticatable):
    pass
```

Register the model with Django:

```python
AUTH_USER_MODEL = "users.User"
```

The custom user model should be configured before creating the initial database migrations. This ensures that Django and other installed applications use the correct user model from the beginning.

The model uses email as its authentication identifier. Usernames remain available as optional account information but are not required for login.

### Extending User Information

Applications often need additional information about their users. For example, an institutional application might need to associate users with departments or employee numbers, while a commerce application might need customer-specific information.

These requirements can be handled by extending the user model:

```python
from django.db import models
from djangospice.auth import Authenticatable


class User(Authenticatable):
    department = models.CharField(
        max_length=150,
        blank=True,
    )

    employee_number = models.CharField(
        max_length=50,
        blank=True,
    )
```

The application retains the authentication capabilities of `Authenticatable` while defining its own user information.

### User Identity and Account Attributes

The user model provides the following commonly used fields:

| Field | Description |
|---|---|
| `id` | UUID primary key identifying the user. |
| `email` | Unique email address and authentication identifier. |
| `username` | Optional username. |
| `first_name` | User's first name. |
| `last_name` | User's last name. |
| `is_first_login` | Indicates whether the user is logging in for the first time. |
| `is_active` | Indicates whether the account is active. |
| `is_staff` | Indicates whether the user has staff access. |
| `is_superuser` | Indicates whether the user has superuser privileges. |
| `date_joined` | Date the account was created. |

The model also provides Django's standard password and authentication-related fields.

### Creating User Accounts

Once the application has its user model, accounts can be created through its manager.

Create a regular user with `create_user()`:

```python
user = User.objects.create_user(
    email="user@example.com",
    password="password",
)
```

Create an administrator with `create_superuser()`:

```python
admin = User.objects.create_superuser(
    email="admin@example.com",
    password="password",
)
```

These methods provide the standard account creation workflow for regular users and administrators.

Djangospice also provides convenient access to active accounts:

```python
# Retrieve active users
users = User.objects.get_active()

# Count active users
count = User.objects.count_active()
```

Since `get_active()` returns a queryset, it can be combined with normal Django queryset operations:

```python
users = (
    User.objects
    .get_active()
    .order_by("email")
)
```

### Authenticating Users

Djangospice uses email as the login identifier. Authentication can be performed through Django's standard authentication API:

```python
from django.contrib.auth import authenticate, login


user = authenticate(
    request,
    email="user@example.com",
    password="password",
)

if user is not None:
    login(request, user)
```

The `authenticate()` function validates the supplied credentials and returns the corresponding user when authentication succeeds. The `login()` function establishes the authenticated session.

Applications can also use Django's `logout()` function to terminate an authenticated session.

## Account Management

User authentication is only one part of account management. Applications also need workflows for registration, login, email verification, password recovery, and other account-related activities.

Djangospice integrates Django Allauth to provide these workflows. Its account configuration and forms establish a consistent email-based authentication experience while retaining Allauth's existing functionality.

### Configuring Account Authentication

Djangospice uses email as the account login method and registration identifier.

The relevant configuration is:

```python
ACCOUNT_LOGIN_METHODS = {"email"}

ACCOUNT_SIGNUP_FIELDS = [
    "email*",
    "password1*",
    "password2*",
]

ACCOUNT_USER_MODEL_USERNAME_FIELD = None
```

This configuration makes email and password the standard registration credentials.

### Managing Registration

Not every application allows public registration. Some applications create accounts through administrators, invitations, admissions processes, or other internal workflows.

Djangospice provides `ACCOUNT_ALLOW_REGISTRATION` to control whether new accounts can be registered:

```python
ACCOUNT_ALLOW_REGISTRATION = True
```

Set it to `False` to prevent new regular and social account registrations.

This setting controls registration availability; it does not disable login for existing accounts.

### Email Verification

Email verification helps establish that users have access to the email addresses associated with their accounts.

Configure the verification requirement through:

```python
ACCOUNT_EMAIL_VERIFICATION = "mandatory"
```

The default configuration requires email verification. The setting can be adjusted according to the application's account verification requirements.

### Login Redirects

After successful authentication, users are redirected to the configured destination:

```python
LOGIN_REDIRECT_URL = "home"
```

The destination can be changed to suit the application's navigation and account workflow.

### Account URLs

Djangospice uses Django Allauth's account routes. The routes are included in the project's URL configuration:

```python
from django.urls import include, path


urlpatterns = [
    path("accounts/", include("allauth.urls")),
]
```

This makes the account workflows available under the `/accounts/` URL prefix.

## Account Forms and CAPTCHA

Account forms provide the interface through which users register, authenticate, and manage their credentials.

Djangospice provides customized account forms for the common Allauth workflows:

| Form | Purpose |
|---|---|
| `SignupForm` | Registers a new user. |
| `SocialSignupForm` | Completes registration through a social account. |
| `LoginForm` | Authenticates an existing user. |
| `ResetPasswordForm` | Handles password reset requests. |
| `RequestLoginCodeForm` | Requests a passwordless login code. |
| `ReauthenticateForm` | Reauthenticates a user during sensitive account workflows. |

These forms can be used through the configured Allauth account workflows without requiring applications to implement their own authentication views.

### CAPTCHA Protection

Public account forms can be exposed to automated submissions and unwanted requests. Djangospice supports optional CAPTCHA validation to provide an additional verification step.

Enable CAPTCHA through:

```python
CAPTCHA_ENABLED = True
```

When enabled, CAPTCHA validation is included in the following forms:

- User registration.
- Social account registration.
- Login.
- Password reset.
- Passwordless login code requests.

The reauthentication form does not include CAPTCHA.

### Configuring CAPTCHA Providers

Djangospice supports Cloudflare Turnstile and hCaptcha.

For Cloudflare Turnstile:

```python
CAPTCHA_ENABLED = True
CAPTCHA_PROVIDER = "turnstile"

TURNSTILE_SITE_KEY = "your-site-key"
TURNSTILE_SECRET_KEY = "your-secret-key"
```

For hCaptcha:

```python
CAPTCHA_ENABLED = True
CAPTCHA_PROVIDER = "hcaptcha"

HCAPTCHA_SITE_KEY = "your-site-key"
HCAPTCHA_SECRET_KEY = "your-secret-key"
```

Keep provider credentials in environment variables rather than committing them to source control.

CAPTCHA is optional. When disabled, the CAPTCHA field is not added to the customized account forms.

## Social Authentication

In addition to regular email-based accounts, Djangospice supports social account registration through Django Allauth.

Social authentication allows applications to integrate supported external identity providers without replacing their existing user model or account management workflows.

Registration availability follows the same `ACCOUNT_ALLOW_REGISTRATION` setting used by regular account registration.

Social account functionality and available providers depend on the corresponding Allauth social account configuration.

## Account Email Delivery

Account management involves several email-based workflows, including email verification and password-related notifications.

Djangospice integrates account email delivery with its mail functionality. This allows account-related messages to use the application's configured mail system and queued delivery.

Applications can therefore use the same mail infrastructure for account notifications and their other application emails.

## Protecting Application Views

Once users can authenticate, applications need to control access to protected functionality.

For example, a dashboard might require authentication, an administrative page might require staff access, and a registration page might only be available to visitors who are not signed in.

Djangospice provides reusable access-control utilities for these common requirements.

### Class-Based Views

For class-based views, Djangospice provides authentication and role-checking mixins.

#### Requiring Authentication

Use `RoleLoginRequiredMixin` when a view should only be available to authenticated users:

```python
from djangospice.auth.mixins import RoleLoginRequiredMixin


class DashboardView(RoleLoginRequiredMixin):
    def get(self, request):
        ...
```

The mixin can also check user attributes when access depends on a particular role or account status.

For example, restrict a dashboard to staff users:

```python
class DashboardView(RoleLoginRequiredMixin):
    allowed_roles = ("is_staff",)

    def get(self, request):
        ...
```

When multiple attributes are specified, the user only needs one of them to evaluate to `True`.

The mixin also provides `get_user()` to retrieve the current request user.

#### Requiring Staff Access

For views that specifically require staff access, use `StaffLoginRequired`:

```python
from djangospice.auth.mixins import StaffLoginRequired


class StaffDashboardView(StaffLoginRequired):
    def get(self, request):
        ...
```

This provides a direct way to protect staff-facing functionality.

#### Redirecting Authenticated Users

Some views, such as login and registration pages, are intended for visitors who are not already authenticated.

Use `RedirectAuthenticated` to redirect signed-in users:

```python
from djangospice.auth.mixins import RedirectAuthenticated


class LoginView(RedirectAuthenticated):
    ...
```

Authenticated users are redirected to the URL named `account_redirect`. Define that URL in the application's URL configuration.

### Function-Based Views

For function-based views, Djangospice provides decorators for common access-control requirements.

#### Staff Access

Use `staff_required` to restrict a view to staff users:

```python
from djangospice.auth.decorators import staff_required


@staff_required
def staff_dashboard(request):
    ...
```

#### Guest Access

Use `guest_required` when a view should only be accessible to unauthenticated visitors:

```python
from djangospice.auth.decorators import guest_required


@guest_required
def registration(request):
    ...
```

#### Authenticated Access

Use `authenticated_required` for views intended to require an authenticated user:

```python
from djangospice.auth.decorators import authenticated_required


@authenticated_required
def profile(request):
    ...
```

### JSON Access Responses

The access-control decorators support a `json_only` option for views that return JSON rather than HTML.

For example:

```python
@staff_required(json_only=True)
def staff_api(request):
    ...
```

This option returns JSON responses when access is denied instead of redirecting to a login page or returning an HTML forbidden response.

The response statuses are:

| Situation | HTTP status |
|---|---:|
| Authentication required | 401 |
| Access forbidden | 403 |

This is useful when protecting endpoints consumed by JavaScript applications or other API clients.

## Working with Django Permissions

Djangospice access-control utilities complement Django's permission system; they do not replace it.

Applications can continue using Django permissions and groups to define more detailed authorization rules.

For example, a view can check a specific model permission:

```python
from django.contrib.auth.decorators import permission_required


@permission_required("billing.view_invoice")
def invoices(request):
    ...
```

This allows authentication and authorization to be handled at the appropriate levels:

- Authentication establishes the user's identity.
- Access-control utilities restrict entry to protected views.
- Django permissions determine whether a user can perform particular operations.

## Putting It Together

A typical application authentication workflow follows a straightforward progression:

1. Define the application's user model by extending `Authenticatable`.
2. Register the model through `AUTH_USER_MODEL`.
3. Configure email-based authentication and account registration.
4. Include the Allauth account URLs.
5. Configure email verification and optional CAPTCHA.
6. Use the account workflows to register and authenticate users.
7. Protect application views using Djangospice access-control utilities and Django permissions.

This gives an application a consistent authentication foundation without requiring it to build account management and access-control functionality from scratch.

## Django Compatibility

Djangospice authentication is designed to work within Django's existing authentication ecosystem.

Applications remain free to use Django's:

- Authentication functions.
- User model relationships.
- Permissions and groups.
- Authentication middleware.
- Sessions.
- Login-required utilities.

Use Djangospice's authentication facilities where they provide convenient application-level functionality, and continue using Django's native APIs wherever appropriate.