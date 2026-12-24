

# Mails

Djangospice provides a simple, fluent API for sending emails in Django applications.

You can use Mail to send account notifications, welcome messages, invoices, password-related emails, reports, and other application communications.

The API supports two ways of composing emails:

- **Direct emails:** Compose and send an email wherever you need it.
- **Mailables:** Create reusable email classes that keep email content and configuration organized.

Both approaches support plain-text and HTML content, templates, multiple recipients, attachments, custom senders, and reply addresses.

## Getting Started

Import the `Mail` facade:

```python
from djangospice.mail import Mail
```

Send a simple email:

```python
Mail.to("john@example.com") \
    .subject("Welcome") \
    .text("Welcome to our platform.") \
    .send()
```

You can also send an email to a user directly:

```python
Mail.to(user) \
    .subject("Welcome") \
    .text(f"Hello, {user.get_full_name()}!") \
    .send()
```

Djangospice accepts email addresses and user-like objects with an `email` attribute as recipients.

## Composing Emails

An email typically consists of recipients, a subject, and message content.

The fluent API allows you to configure these parts in a readable chain.

### Setting Recipients

Use `Mail.to()` to specify the primary recipients.

```python
Mail.to("john@example.com")
```

For multiple recipients:

```python
Mail.to([
    "john@example.com",
    "jane@example.com",
])
```

You can also pass user objects:

```python
Mail.to(user)
```

### Adding CC and BCC Recipients

Use `cc()` to add carbon-copy recipients and `bcc()` to add blind-carbon-copy recipients.

```python
Mail.to(user) \
    .cc("manager@example.com") \
    .bcc("audit@example.com") \
    .subject("Account Update") \
    .text("Your account has been updated.") \
    .send()
```

CC recipients are visible to other recipients. BCC recipients are not.

### Setting the Subject

Use `subject()` to define the email subject.

```python
Mail.to(user) \
    .subject("Your account is ready") \
    .text("You can now access your account.") \
    .send()
```

A subject can also be rendered from a Django template:

```python
Mail.to(user) \
    .subject(
        "emails/subjects/welcome.txt",
        {"user": user},
    ) \
    .template(
        "emails/welcome.html",
        {"user": user},
    ) \
    .send()
```

When the subject filename ends in `.txt` or `.text`, Djangospice renders it as a template. Other subject values are treated as literal text.

### Adding Plain-Text Content

Use `text()` to provide the plain-text version of an email.

```python
Mail.to(user) \
    .subject("Welcome") \
    .text("Welcome to our platform.") \
    .send()
```

Plain-text content is useful for email clients that do not display HTML messages.

### Adding HTML Content

Use `html()` to provide HTML email content.

```python
Mail.to(user) \
    .subject("Welcome") \
    .html("""
        <h1>Welcome!</h1>
        <p>Thank you for joining our platform.</p>
    """) \
    .send()
```

### Sending Both HTML and Plain-Text Content

For better email compatibility, provide both versions.

```python
Mail.to(user) \
    .subject("Welcome") \
    .text("Welcome to our platform.") \
    .html("""
        <h1>Welcome!</h1>
        <p>Thank you for joining our platform.</p>
    """) \
    .send()
```

The recipient's email client can display the appropriate version.

## Using Email Templates

Djangospice integrates with Django's template system, allowing you to keep email presentation separate from application logic.

Use `template()` to render an email template.

### HTML Email

Create a template:

`templates/emails/welcome.html`

```html
<!DOCTYPE html>
<html>
<head>
    <title>Welcome</title>
</head>
<body>
    <h1>Hello {{ user.get_full_name }}!</h1>

    <p>Welcome to {{ application_name }}.</p>

    <p>We are glad to have you with us.</p>
</body>
</html>
```

Render and send it:

```python
Mail.to(user) \
    .subject("Welcome to our platform") \
    .template("emails/welcome.html", {
        "user": user,
        "application_name": "My Application",
    }) \
    .send()
```

### Plain-Text Email

Create a plain-text template:

`templates/emails/welcome.txt`

```text
Hello {{ user.get_full_name }}!

Welcome to {{ application_name }}.

We are glad to have you with us.
```

Use it in your email:

```python
Mail.to(user) \
    .subject("Welcome to our platform") \
    .template("emails/welcome.txt", {
        "user": user,
        "application_name": "My Application",
    }) \
    .send()
```

Djangospice identifies plain-text templates by their `.txt` or `.text` extensions. Other template extensions are treated as HTML.

### Using Different Template Engines

If your Django project has multiple template engines configured, you can specify which one to use.

```python
Mail.to(user) \
    .subject("Welcome") \
    .template(
        "emails/welcome.html",
        {"user": user},
        using="django",
    ) \
    .send()
```

The `using` argument is optional.

## Sending and Queueing Emails

Djangospice supports immediate email delivery and background queueing.

### Sending Immediately

Use `send()` when the email should be sent as part of the current operation.

```python
Mail.to(user) \
    .subject("Profile Updated") \
    .text("Your profile has been updated successfully.") \
    .send()
```

This is suitable for simple messages where immediate delivery is appropriate.

### Queueing for Background Delivery

Use `queue()` when you want an email to be processed in the background.

```python
Mail.to(user) \
    .subject("Your Monthly Report") \
    .template("emails/monthly-report.html", {
        "user": user,
        "report": report,
    }) \
    .queue()
```

Queueing is particularly useful for:

- Bulk notifications.
- Reports and document delivery.
- Account notifications.
- Transactional emails.
- Emails generated during lengthy application operations.

Background delivery requires the appropriate Djangospice queue infrastructure to be configured and running.

## Creating Reusable Mailables

When an email is used in multiple places, define it as a Mailable.

A Mailable is a reusable class that describes an email and its content. It keeps email composition out of views and services.

### Creating a Mailable

Create a class extending `Mailable`:

```python
from djangospice.mail import Mailable


class WelcomeMail(Mailable):

    def __init__(self, user):
        super().__init__()
        self.user = user

    def build(self):
        return (
            self
            .subject("Welcome to our platform", using=None)
            .template("emails/welcome.html", {
                "user": self.user,
            })
            .text(
                f"Hello {self.user.get_full_name()}, "
                "welcome to our platform."
            )
        )
```

The `build()` method defines the email's subject and content. It should return the configured Mailable instance.

### Sending a Mailable

Use `Mail.send()` to send a Mailable immediately.

```python
Mail.send(
    WelcomeMail(user),
    recipients=user.email,
)
```

### Queueing a Mailable

Use `Mail.queue()` to queue a Mailable for background delivery.

```python
Mail.queue(
    WelcomeMail(user),
    recipients=user.email,
)
```

### Organizing Mailables

For larger applications, keep reusable email classes in a dedicated directory.

```text
apps/
└── users/
    ├── emails/
    │   ├── welcome.py
    │   ├── password_changed.py
    │   └── account_verified.py
    └── templates/
        └── emails/
            ├── welcome.html
            ├── password_changed.html
            └── account_verified.html
```

This makes email definitions easy to find, maintain, and reuse.

## Adding Attachments

You can attach existing files or content generated by your application.

### Attaching an Existing File

Use `attach()` with the file path.

```python
Mail.to(user) \
    .subject("Your Report") \
    .text("Please find your report attached.") \
    .attach("/reports/monthly-report.pdf") \
    .send()
```

The file must exist when the attachment is added.

### Attaching Generated Content

If your application generates a file in memory, pass its content directly.

```python
Mail.to(user) \
    .subject("Your Report") \
    .text("Please find your report attached.") \
    .attach(
        "monthly-report.pdf",
        pdf_content,
        "application/pdf",
    ) \
    .send()
```

String content is encoded as UTF-8. Binary content can be supplied directly.

### Using `attach_data()`

For generated files, you can also use `attach_data()`:

```python
Mail.to(user) \
    .subject("Your Report") \
    .text("Please find your report attached.") \
    .attach_data(
        content=pdf_content,
        filename="monthly-report.pdf",
        mimetype="application/pdf",
    ) \
    .send()
```

### Attaching Files to a Mailable

```python
class InvoiceMail(Mailable):

    def __init__(self, invoice):
        super().__init__()
        self.invoice = invoice

    def build(self):
        return (
            self
            .subject("Your Invoice", using=None)
            .template("emails/invoice.html", {
                "invoice": self.invoice,
            })
            .attach(self.invoice.document.path)
        )
```

## Configuring the Sender

Use `sender()` to specify the sender address.

```python
Mail.to(user) \
    .sender("notifications@example.com") \
    .subject("Account Notification") \
    .text("Your account has been updated.") \
    .send()
```

You can also specify a display name:

```python
Mail.to(user) \
    .sender(
        "notifications@example.com",
        "My Application",
    ) \
    .subject("Account Notification") \
    .text("Your account has been updated.") \
    .send()
```

If you do not specify a sender, Djangospice uses Django's `DEFAULT_FROM_EMAIL` setting.

## Configuring Reply-To Addresses

Use `reply_to()` to specify where recipients should send their replies.

```python
Mail.to(user) \
    .sender("notifications@example.com", "My Application") \
    .reply_to("support@example.com") \
    .subject("Account Notification") \
    .text("Contact our support team if you need assistance.") \
    .send()
```

Multiple reply-to addresses are supported:

```python
Mail.to(user) \
    .reply_to([
        "support@example.com",
        "accounts@example.com",
    ]) \
    .subject("Account Notification") \
    .text("Your account has been updated.") \
    .send()
```

## Adding Custom Headers

Use `header()` to add an individual email header.

```python
Mail.to(user) \
    .subject("Account Notification") \
    .text("Your account has been updated.") \
    .header("X-Application", "My Application") \
    .send()
```

Use `headers()` to add multiple headers:

```python
Mail.to(user) \
    .subject("Account Notification") \
    .text("Your account has been updated.") \
    .headers({
        "X-Application": "My Application",
        "X-Notification-Type": "Account",
    }) \
    .send()
```

If a header already exists, setting it again updates its value.

## Working with the MailMessage Class

`MailMessage` is available when you want to create and manage an email message directly.

```python
from djangospice.mail import MailMessage


message = (
    MailMessage("john@example.com")
    .subject("Welcome")
    .text("Welcome to our platform.")
)

message.send()
```

You can use the same message methods described throughout this guide, including recipients, templates, attachments, sender information, and headers.

### Reusing an Email Connection

When sending multiple messages, you can provide an existing Django email connection.

```python
message.send(
    fail_silently=False,
    connection=connection,
)
```

The connection should be an appropriate Django email backend connection.

## Practical Examples

The following examples demonstrate how to use Mail in common application scenarios.

### Account Registration

```python
def notify_registration(user):
    Mail.to(user) \
        .subject("Welcome to My Application") \
        .template("emails/welcome.html", {
            "user": user,
        }) \
        .queue()
```

### Password Change Notification

```python
def notify_password_changed(user):
    Mail.to(user) \
        .subject("Password Changed") \
        .template("emails/password-changed.html", {
            "user": user,
        }) \
        .queue()
```

### Sending an Invoice

```python
def send_invoice(invoice):
    Mail.send(
        InvoiceMail(invoice),
        recipients=invoice.customer.email,
    )
```

### Sending a Report to Multiple Recipients

```python
def send_report(report, recipients):
    Mail.to(recipients) \
        .subject("Monthly Report") \
        .template("emails/monthly-report.html", {
            "report": report,
        }) \
        .attach(report.file.path) \
        .queue()
```

### Sending an Email with CC and BCC

```python
Mail.to("customer@example.com") \
    .cc("manager@example.com") \
    .bcc("audit@example.com") \
    .subject("Payment Confirmation") \
    .template("emails/payment-confirmation.html", {
        "payment": payment,
    }) \
    .send()
```

## API Reference

### Mail

The main facade for composing and delivering emails.

| Method                                                      | Description                                        |
| ----------------------------------------------------------- | -------------------------------------------------- |
| `Mail.to(recipients)`                                       | Starts an email operation with primary recipients. |
| `Mail.cc(recipients)`                                       | Starts an email operation with CC recipients.      |
| `Mail.bcc(recipients)`                                      | Starts an email operation with BCC recipients.     |
| `Mail.send(mailable, recipients=None, fail_silently=False)` | Sends a Mailable immediately.                      |
| `Mail.queue(mailable, recipients=None, **options)`          | Queues a Mailable for background delivery.         |

### Mailable

Base class for reusable email definitions.

| Method                                              | Description                                           |
| --------------------------------------------------- | ----------------------------------------------------- |
| `build()`                                           | Defines the email's content and configuration.        |
| `text(content)`                                     | Sets plain-text content.                              |
| `html(content)`                                     | Sets HTML content.                                    |
| `template(template_name, context=None, using=None)` | Renders an email template.                            |
| `subject(subject, context=None, using=None)`        | Sets a literal subject or renders a subject template. |
| `attach(path_or_name, content=None, mimetype=None)` | Adds a file or in-memory attachment.                  |
| `header(name, value)`                               | Adds a custom header.                                 |
| `headers(headers)`                                  | Adds multiple headers.                                |
| `sender(address, name=None)`                         | Sets the sender address and optional display name.    |
| `reply_to(recipients)`                              | Sets reply-to recipients.                             |
| `to_message()`                                      | Returns the configured email message.                 |

### MailMessage

Fluent email message builder.

| Method                                              | Description                             |
| --------------------------------------------------- | --------------------------------------- |
| `to(recipients)`                                    | Adds primary recipients.                |
| `cc(recipients)`                                    | Adds CC recipients.                     |
| `bcc(recipients)`                                   | Adds BCC recipients.                    |
| `reply_to(recipients)`                              | Adds reply-to recipients.               |
| `sender(address, name=None)`                         | Sets the sender.                        |
| `subject(subject, context=None, using=None)`        | Sets or renders the subject.            |
| `text(content)`                                     | Sets plain-text content.                |
| `html(content)`                                     | Sets HTML content.                      |
| `template(template_name, context=None, using=None)` | Renders a text or HTML template.        |
| `attach(path_or_name, content=None, mimetype=None)` | Attaches a file or content.             |
| `attach_file(path)`                                 | Attaches an existing file.              |
| `attach_data(content, filename, mimetype=None)`     | Attaches in-memory content.             |
| `header(name, value)`                               | Adds or updates a header.               |
| `headers(headers)`                                  | Adds multiple headers.                  |
| `send(fail_silently=False, connection=None)`        | Sends the email.                        |
| `to_dict()`                                         | Converts the message into a dictionary. |
| `from_dict(data)`                                   | Restores a message from a dictionary.   |

## Best Practices

- Use templates for emails with structured or dynamic content.
- Provide both HTML and plain-text versions for better compatibility.
- Use Mailables for emails that are reused across multiple parts of your application.
- Queue emails when delivery should not delay the current application operation.
- Keep email templates separate from application business logic.
- Use meaningful sender names and reply-to addresses.
- Avoid placing sensitive information directly in email content unless the communication requires it.

