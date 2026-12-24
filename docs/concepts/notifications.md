# Notifications

Djangospice provides a notification system for creating, storing, delivering, and managing application notifications.

The system supports:

- In-app notifications stored against recipients.
- Email, SMS, and push notification channels.
- Synchronous and queued notification delivery.
- Actionable notifications with executable actions.
- Real-time notification events through Djangospice Sockets.
- Serializable notification payloads for frontend integration.
- Integration with custom Django user models through `Notifiable`.

Notifications are defined as Python classes. This allows you to keep notification content, delivery configuration, and associated actions together in a reusable application component.

## Creating a notification

Create a notification by extending `Notification`.

A notification class defines the content and delivery behavior for a particular application event.

For example, create a notification when a user receives a friend request:

```python
from djangospice.notification import Notification
from djangospice.notification.messages import DatabaseMessage


class FriendRequest(Notification):

    def to_database(self, user):
        return (
            DatabaseMessage()
            .with_title("New Friend Request")
            .with_body(
                "You have received a new friend request."
            )
        )
```

The `to_database()` method defines the message that will be stored as an in-app notification.

When the notification is sent, Djangospice builds and persists a notification for each recipient.

### Notification properties

A notification can define the following class attributes:

| Attribute | Description |
|---|---|
| `suffix` | Class-name suffix used by executable identity discovery. Defaults to `"Notification"`. |
| `level` | Notification level. Defaults to `NotificationLevel.INFO`. |
| `category` | Optional notification category. |

For example:

```python
class PaymentReceived(Notification):

    level = NotificationLevel.SUCCESS
    category = "payments"

    def to_database(self, user):
        return (
            DatabaseMessage()
            .with_title("Payment Received")
            .with_body("Your payment has been received.")
        )
```

Use notification levels and categories to distinguish different kinds of notifications in your application.

## Sending notifications

Use `Notifier.send()` to send a notification.

```python
from djangospice.notification import Notifier

Notifier.send(
    users=recipient,
    notification=FriendRequest,
)
```

The `users` argument identifies the notification recipients.

You can provide:

- A single user instance.
- A user primary key.
- An iterable of user instances or primary keys.
- A Django user queryset.

For example, send a notification to multiple users:

```python
Notifier.send(
    users=[user1, user2, user3],
    notification=FriendRequest,
)
```

Or send it to a queryset:

```python
Notifier.send(
    users=User.objects.filter(is_active=True),
    notification=FriendRequest,
)
```

Djangospice resolves recipient identifiers against the configured Django user model.

### Passing notification arguments

Notification classes can accept constructor arguments. Pass them using `notification_kwargs`.

```python
class InvoiceIssued(Notification):

    def __init__(self, invoice):
        self.invoice = invoice

    def to_database(self, user):
        return (
            DatabaseMessage()
            .with_title("Invoice Issued")
            .with_body(
                f"Invoice {self.invoice.number} has been issued."
            )
        )
```

Send the notification with its required argument:

```python
Notifier.send(
    users=customer,
    notification=InvoiceIssued,
    notification_kwargs={
        "invoice": invoice,
    },
)
```

You can also pass an already-created notification instance:

```python
notification = InvoiceIssued(invoice)

Notifier.send(
    users=customer,
    notification=notification,
)
```

When passing an instance, do not also provide `notification_kwargs`.

A notification factory can also be supplied when you need to construct the notification yourself:

```python
Notifier.send(
    users=customer,
    notification=lambda: InvoiceIssued(invoice),
)
```

The factory must return a `Notification` instance. Constructor arguments for factory-created notifications belong inside the factory.

### Supplying an actor and target

Notifications can identify the user or object responsible for an event.

```python
Notifier.send(
    users=recipient,
    notification=FriendRequest,
    actor=requester,
    target=friendship,
)
```

The arguments are:

| Argument | Description |
|---|---|
| `users` | Recipient or recipients. |
| `notification` | Notification class, instance, or factory. |
| `actor` | Object responsible for the notification. |
| `target` | Optional object associated with the notification. |
| `notification_kwargs` | Constructor arguments when a notification class is supplied. |

If `actor` is omitted, the recipient is used as the actor.

`Notifier.send()` returns a list of persisted notification records, one for each recipient.

## Sending notifications through a user model

Djangospice provides the `Notifiable` mixin, which adds a convenient `notify()` method to your user model.

Add it to your custom user model:

```python
from django.contrib.auth.models import AbstractUser
from djangospice.notification import Notifiable


class User(AbstractUser, Notifiable):
    pass
```

You can then send notifications directly through a user instance:

```python
user.notify(FriendRequest)
```

This is equivalent to:

```python
Notifier.send(
    users=user,
    notification=FriendRequest,
)
```

The mixin keeps notification sending convenient without requiring application code to call `Notifier.send()` directly.

## Notification delivery channels

Notifications can be delivered through different channels.

Djangospice defines the following channels:

| Channel | Value |
|---|---|
| `Channel.MAIL` | `"mail"` |
| `Channel.PUSH` | `"push"` |
| `Channel.SMS` | `"sms"` |

A notification defines its supported channels through `channels(user)`.

By default, notifications use the mail channel:

```python
def channels(self, user):
    return (Channel.MAIL,)
```

Override this method to select the channels appropriate for a notification.

For example:

```python
from djangospice.notification import Notification
from djangospice.notification.enums import Channel


class AccountAlert(Notification):

    def channels(self, user):
        return (
            Channel.MAIL,
            Channel.PUSH,
        )
```

The method receives the recipient, allowing channel selection to depend on the individual user.

### Checking channel support

Use `supports()` to check whether a notification supports a particular channel for a recipient.

```python
if notification.supports(Channel.MAIL, user):
    # The notification supports email delivery.
    pass
```

### Defining channel messages

A notification can provide a separate message for each delivery channel.

| Method | Purpose |
|---|---|
| `to_database(user)` | Defines the persisted in-app notification message. |
| `to_mail(user)` | Defines the email message. |
| `to_sms(user)` | Defines the SMS message. |
| `to_push(user)` | Defines the push notification message. |

The channel-specific methods return their corresponding message objects or `None` when no message is provided.

`to_message(channel, user)` resolves a channel-specific method dynamically. For example, requesting the mail channel invokes `to_mail(user)`.

The in-app database message is separate from the `Channel` enum. Database persistence is not another delivery channel.

### In-app notifications

Use `DatabaseMessage` to define the in-app notification content.

```python
from djangospice.notification.messages import DatabaseMessage


def to_database(self, user):
    return (
        DatabaseMessage()
        .with_title("Payment Received")
        .with_body("Your payment has been received.")
    )
```

### Email notifications

Use `MailMessage` to define email notification content.

The notification package provides `MailMessage` as its notification-specific message class, built on the Djangospice mail system.

```python
from djangospice.notification import Notification
from djangospice.notification.messages import MailMessage


class WelcomeNotification(Notification):

    def to_mail(self, user):
        return (
            MailMessage(user.email)
            .subject("Welcome to our application")
            .text(
                f"Hello {user.get_full_name()}, "
                "welcome to our application."
            )
        )
```

The `to_mail(user)` method receives the notification recipient and returns a configured mail message.

The `MailMessage` fluent interface supports the existing mail system's capabilities, including:

- `to()` for recipients.
- `cc()` and `bcc()` for additional recipients.
- `reply_to()` for reply addresses.
- `sender()` for the sender.
- `subject()` for the email subject.
- `text()` for plain-text content.
- `html()` for HTML content.
- `template()` for template-based content.
- `attach()`, `attach_file()`, and `attach_data()` for attachments.
- `header()` and `headers()` for email headers.

For example, an HTML email can be configured as follows:

```python
def to_mail(self, user):
    return (
        MailMessage(user.email)
        .subject("Invoice Issued")
        .template(
            "mail/invoices/issued.html",
            context={
                "user": user,
                "invoice": self.invoice,
            },
        )
    )
```

Use the mail system's template and message features to keep email presentation separate from notification definitions.

### SMS and push notifications

Notifications can also provide SMS and push messages through their respective methods:

```python
def to_sms(self, user):
    ...

def to_push(self, user):
    ...
```

Return the appropriate message object for the channel. The delivery system uses the message returned by the corresponding method.

## Queued notification delivery

Notifications are delivered synchronously by default.

For notifications that should be processed in the background, implement `ShouldQueue`.

```python
from djangospice.notification import Notification
from djangospice.notification.messages import DatabaseMessage
from djangospice.queue import ShouldQueue


class WelcomeNotification(Notification, ShouldQueue):

    def to_database(self, user):
        return (
            DatabaseMessage()
            .with_title("Welcome")
            .with_body("Welcome to our application.")
        )
```

When a notification implements `ShouldQueue`, Djangospice dispatches its delivery job to the queue.

Without `ShouldQueue`, delivery is performed synchronously after the database transaction commits.

### Starting the queue worker

For development, start the general queue worker:

```bash
djangospice queue:work
```

For production, run the worker as a supervised background process using your deployment setup.

Queued notification delivery requires the queue infrastructure and dependencies to be configured correctly.

## Actionable notifications

Notifications can expose actions that recipients can execute.

This is useful when a notification requires the recipient to respond to an event.

Examples include:

- Accepting or rejecting a friend request.
- Approving or rejecting a submission.
- Confirming a reservation.
- Responding to an invitation.

To create an actionable notification, combine `Notification` with `Actionable`.

Use `@executable` to register the notification as an executable and `@post` to expose actions.

### Example: Friend request notification

```python
from djangospice.notification import Notification, Actionable, executable, post
from djangospice.notification.messages import DatabaseMessage
from djangospice.queue import ShouldQueue
from djangospice.http.shortcuts import response


@executable
class FriendRequest(Notification, Actionable, ShouldQueue):

    login_required = True

    def to_database(self, user):
        return (
            DatabaseMessage()
            .with_title("New Friend Request")
            .with_body(
                "You have received a new friend request."
            )
        )

    @post
    def confirm(self):
        # Perform the confirmation operation here.
        self.action_completed()

        return response("Confirmed")

    @post
    def reject(self):
        # Perform the rejection operation here.
        self.action_completed()

        return response("Rejected")
```

This notification combines three capabilities:

| Base class | Responsibility |
|---|---|
| `Notification` | Defines the notification and its content. |
| `Actionable` | Provides notification action support. |
| `ShouldQueue` | Enables background delivery. |

The `@executable` decorator registers the notification for executable action handling.

### Defining actions

Methods decorated with `@post` become executable actions.

In the example, the notification exposes two actions:

- `confirm`
- `reject`

Each action can implement application-specific business logic.

For example:

```python
@post
def confirm(self):
    friendship = self.get_friendship()

    friendship.confirm()

    self.action_completed()

    return response("Confirmed")
```

The business operation should be performed before marking the action as completed.

### Completing an action

Call:

```python
self.action_completed()
```

This marks the corresponding notification action as completed for the current user.

Use this after successfully processing the action.

### Requiring authentication

Set:

```python
login_required = True
```

This requires the user to be authenticated before executing the notification's actions.

The executable system also supports staff and permission restrictions through its executable configuration.

**Important:** Action methods should enforce the appropriate application-level authorization before changing business records. Authentication alone does not establish that a user is authorized to approve or modify a particular object.

## Real-time notification events

Djangospice integrates notifications with the socket broadcasting system.

When notification state changes, an event is broadcast to the notification recipient.

The supported events are:

| Event | Description |
|---|---|
| `notification_created` | A notification has been created. |
| `notification_read` | A notification has been marked as read. |
| `notification_unread` | A notification has been marked as unread. |
| `notification_deleted` | A notification has been deleted. |
| `notification_read_all` | The recipient's notifications have been marked as read. |

Events are broadcast to the relevant user through `Broadcast.event()`.

For notification-specific events, the payload is included in the event data.

For example, a created notification produces an event equivalent to:

```python
Broadcast.event(
    event="notification_created",
    user=recipient_id,
    data=notification.to_dict(),
)
```

The read-all event is sent to the recipient without an individual notification payload.


## Notification payloads

Djangospice provides a serializable `Payload` representation of a persisted notification.

The payload is useful for delivering notification information to frontend applications through real-time events and client-facing responses.

Its fields include:

| Field | Description |
|---|---|
| `id` | Notification primary key represented as a string. |
| `recipient_id` | Recipient primary key represented as a string. |
| `verb` | Notification title or verb. |
| `description` | Notification description. |
| `level` | Notification level. |
| `slug` | Notification slug. |
| `text` | String representation of the notification. |
| `unread` | Whether the notification is unread. |
| `public` | Whether the notification is public. |
| `timespan` | Human-readable notification timespan. |


### Example payload

A serialized notification has the following general structure:

```json
{
    "id": "notification-id",
    "recipient_id": "user-id",
    "verb": "New Friend Request",
    "description": "You have received a new friend request.",
    "level": "info",
    "slug": "new-friend-request",
    "text": "New Friend Request",
    "unread": true,
    "public": false,
    "timespan": "just now"
}
```

The values above are illustrative. Actual values are generated from the persisted notification.

## Building an application notification workflow

The following example demonstrates how notification sending can be integrated into an application workflow.

Suppose an application allows students to submit requests for approval. When a student submits a request, the responsible staff member should receive a notification.

First, define the notification:

```python
from djangospice.notification import Notification
from djangospice.notification.messages import DatabaseMessage
from djangospice.queue import ShouldQueue


class RequestSubmitted(Notification, ShouldQueue):

    category = "requests"

    def __init__(self, request):
        self.request = request

    def to_database(self, user):
        return (
            DatabaseMessage()
            .with_title("New Request Submitted")
            .with_body(
                f"{self.request.student} submitted a new request."
            )
        )
```

Then send it after the request has been created:

```python
RequestSubmitted(request).notify(approver)
```

Alternatively, use the notifier directly:

```python
Notifier.send(
    users=approver,
    notification=RequestSubmitted,
    notification_kwargs={
        "request": request,
    },
)
```

Because the notification implements `ShouldQueue`, its delivery is dispatched to the background queue.

The notification is persisted for the recipient, and the notification-created event is broadcast after the transaction commits.

## Recommended practices

### Keep notification definitions focused

Create separate notification classes for distinct application events.

For example:

- `AccountCreated`
- `PasswordChanged`
- `InvoiceIssued`
- `PaymentReceived`
- `RequestSubmitted`
- `RequestApproved`

This keeps notification content and delivery behavior reusable.

### Use the appropriate delivery strategy

Use synchronous delivery when immediate execution is appropriate and the operation is lightweight.

Use `ShouldQueue` for notifications that should be processed in the background, particularly when external delivery services are involved.

### Select channels deliberately

Override `channels(user)` to select the appropriate delivery channels for each recipient.

Avoid assuming that every user should receive every notification through every channel.

### Keep business logic in the application

Notification action methods should coordinate the notification response with the relevant application service or model operation.

Keep domain-specific rules in the appropriate application layer rather than embedding unrelated business logic in notification infrastructure.

### Protect executable actions

Use authentication, permissions, and application-level authorization to ensure that only eligible users can execute notification actions.

### Use real-time events for frontend updates

Use notification events to update the frontend when notifications are created, read, marked unread, or deleted.

The serialized payload provides the information needed to update the corresponding client-side notification representation.

## Operational considerations

For queued notifications, ensure that the general queue worker is running.

For real-time notification updates, ensure that the Djangospice socket infrastructure is configured and running.

Notification broadcasts are scheduled after transaction commits, so successful database commits are required before the corresponding real-time events are emitted.

If notifications are persisted but not delivered through an external channel, check the channel configuration and the corresponding channel-specific message implementation.

If queued deliveries are not being processed, check the queue worker and its connection configuration.

---

**The notification system provides a unified way to define application notifications, persist them, deliver them through supported channels, expose recipient actions, and communicate changes to connected frontend clients.**