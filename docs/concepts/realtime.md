# Realtime Communication

Djangospice provides a unified realtime communication interface for sending and receiving messages between Django applications and connected clients.

The Realtime API supports:

- Global broadcasts.
- User-specific messages.
- Group messaging.
- Channel messaging.
- Structured application events.
- User presence notifications.
- Custom WebSocket consumers.
- Authentication and permission enforcement.
- Bidirectional client-server communication.

The two primary public interfaces are:

| Interface | Responsibility |
|---|---|
| `Broadcast` | Sending realtime messages from Django applications. |
| `BaseConsumer` | Implementing custom WebSocket endpoints and handling client messages. |

Developers should use these public interfaces rather than interacting directly with the underlying messaging infrastructure.

## Message Structure

Djangospice recommends a standard event envelope for application messaging:

```json
{
  "event": "notification.created",
  "data": {
    "id": 123,
    "title": "New notification",
    "message": "Your application has been received."
  }
}
```

| Property | Description |
|---|---|
| `event` | Identifies the application event. |
| `data` | Contains the event payload. |

Use descriptive, namespaced event names, for example:

```text
notification.created
notification.read
application.submitted
application.status_changed
invoice.created
payment.received
chat.message.created
presence.online
presence.offline
```

The event envelope is a recommended application convention. The lower-level messaging methods also accept arbitrary serializable payloads.

---

This section describes how Django applications publish realtime messages and how developers create custom WebSocket consumers.

## Sending Messages from Django

Use the `Broadcast` service for server-side realtime messaging.

### Importing Broadcast

```python
from djangospice.socket import Broadcast
```

### Broadcasting to everyone

Use `Broadcast.everyone()` to send a message to the global broadcast destination.

```python
Broadcast.everyone({
    "event": "system.announcement",
    "data": {
        "message": "The system will undergo maintenance."
    }
})
```

Signature:

```python
Broadcast.everyone(
    data,
    method_name="broadcast_message"
)
```

| Argument | Description |
|---|---|
| `data` | Message payload. |
| `method_name` | Consumer handler used to process the message. |

**Important:** A connection must be subscribed to the global broadcast destination to receive this message. The supplied `DefaultConsumer` does not automatically subscribe all connections to it.

### Sending to a specific user

Use `Broadcast.user()` to send a message to an individual user.

```python
Broadcast.user(
    user=request.user,
    data={
        "event": "notification.created",
        "data": {
            "title": "New notification",
            "message": "Your application has been received."
        }
    }
)
```

You can supply either a Django user instance or a user ID:

```python
Broadcast.user(
    user=25,
    data={
        "event": "notification.created",
        "data": {
            "message": "You have a new notification."
        }
    }
)
```

Signature:

```python
Broadcast.user(
    user,
    data,
    method_name="user_message"
)
```

### Sending to a group

Use `Broadcast.group()` to send messages to a logical group of connected clients.

Potential group names include:

- `administrators`
- `admissions`
- `finance`
- `academic-staff`
- `examinations`

Example:

```python
Broadcast.group(
    group="admissions",
    data={
        "event": "application.submitted",
        "data": {
            "application_id": 1001
        }
    }
)
```

Signature:

```python
Broadcast.group(
    group,
    data,
    method_name="group_message"
)
```

Group membership must be established by the relevant WebSocket consumer. Sending to a group does not automatically subscribe users based on their Django roles.

### Sending to a channel

Use `Broadcast.channel()` to target a named application channel.

```python
Broadcast.channel(
    channel="notifications",
    data={
        "event": "notification.created",
        "data": {
            "message": "A new notification is available."
        }
    }
)
```

Signature:

```python
Broadcast.channel(
    channel,
    data,
    method_name="channel_message"
)
```

Channels can be used to organize application-specific realtime communication. As with groups, connections must subscribe to the corresponding destination to receive messages.

## Sending to Multiple Destinations

Use `Broadcast.send()` when the same message must be delivered to multiple destinations.

```python
Broadcast.send(
    data={
        "event": "application.submitted",
        "data": {
            "application_id": 1001
        }
    },
    user=applicant,
    group="admissions",
    channel="applications"
)
```

All supplied destinations are processed independently.

Signature:

```python
Broadcast.send(
    data,
    user=None,
    group=None,
    channel=None
)
```

At least one destination should be supplied. If none is supplied, no message is dispatched.

## Structured Application Events

For application development, `Broadcast.event()` is the recommended messaging interface. It constructs the standard event envelope.

```python
Broadcast.event(
    event="invoice.created",
    data={
        "invoice_id": "INV-001",
        "amount": 250000
    },
    user=customer
)
```

The resulting payload is:

```json
{
  "event": "invoice.created",
  "data": {
    "invoice_id": "INV-001",
    "amount": 250000
  }
}
```

### Sending an event to multiple destinations

```python
Broadcast.event(
    event="application.submitted",
    data={
        "application_id": 1001,
        "status": "submitted"
    },
    user=applicant,
    group="admissions",
    channel="applications"
)
```

This dispatches the same event to the applicant, admissions group, and applications channel.

### Event naming conventions

| Module | Example event |
|---|---|
| Notifications | `notification.created` |
| Admissions | `application.submitted` |
| Applications | `application.approved` |
| Finance | `invoice.created` |
| Finance | `payment.received` |
| Chat | `chat.message.created` |
| Workflow | `workflow.task.assigned` |
| Approvals | `approval.completed` |
| Reports | `report.generated` |

Event names should describe what happened rather than prescribe what the client must do.

## User Presence

Djangospice provides convenience methods for dispatching presence events.

### Online

```python
Broadcast.online(user)
```

This dispatches the following event to the user's personal destination:

```json
{
  "event": "presence.online"
}
```

### Offline

```python
Broadcast.offline(user)
```

This dispatches:

```json
{
  "event": "presence.offline"
}
```

These methods send events to the respective user's personal messaging destination.

**Note:** These methods dispatch presence notifications; they do not independently monitor active connections or maintain an online-user registry. Applications requiring actual online-user tracking should implement presence state management separately.

## Building Custom WebSocket Consumers

The default consumer is suitable for basic realtime connections. For application-specific communication, create custom consumers by extending `BaseConsumer`.

### Creating a consumer

```python
from djangospice.socket import BaseConsumer


class ChatConsumer(BaseConsumer):

    async def on_connect(self):
        await self.accept()

    async def receive_data(self, data):
        if not isinstance(data, dict):
            return

        if data.get("event") == "chat.message":
            message = data.get("data", {})
            await self.handle_chat_message(message)

    async def handle_chat_message(self, message):
        # Validate and process the message.
        pass
```

The consumer provides lifecycle hooks and reusable messaging methods.

### Consumer lifecycle hooks

| Hook | Description |
|---|---|
| `on_connect()` | Called when a connection is initialized. |
| `on_disconnect(close_code)` | Called when a connection is terminated. |
| `receive_data(data)` | Called when a client sends a message. |
| `has_permission(user)` | Checks the configured Django permission. |

Developers should normally override these hooks rather than replace the base connection and disconnection handlers.

When overriding `on_connect()`, explicitly call `await self.accept()` when the connection should be accepted.

### Accessing the connected user

Inside a consumer:

```python
user = self.user
```

The property returns the authenticated user associated with the connection, or the anonymous user when authentication is unavailable.

### Accessing the session

```python
session = self.session
```

The session property provides access to the connection's Django session when session support is enabled.

## Authentication and Permissions

Consumers can declare their authentication and permission requirements.

### Require authentication

```python
class PrivateConsumer(BaseConsumer):

    authentication_required = True

    async def on_connect(self):
        await self.accept()
```

Unauthenticated connections are rejected with WebSocket close code `4401`.

### Require a Django permission

```python
class AdmissionsConsumer(BaseConsumer):

    authentication_required = True
    permission_required = "admissions.view_application"

    async def on_connect(self):
        await self.accept()
```

A user without the required permission is rejected with close code `4403`.

### Permission configuration

The `permission_required` attribute accepts a Django permission string:

```python
permission_required = "app_label.permission_codename"
```

The default implementation uses Django's asynchronous permission-checking interface.

Applications can override `has_permission()` when they need custom authorization rules.

## Managing Subscriptions

Custom consumers can subscribe to and unsubscribe from messaging destinations.

### Subscribe

```python
await self.subscribe(group_name)
```

### Unsubscribe

```python
await self.unsubscribe(group_name)
```

The consumer prevents duplicate subscriptions and tracks its active subscriptions. All tracked subscriptions are automatically discarded when the connection is closed.

Subscriptions allow applications to implement dynamic communication scenarios, such as:

- Joining a conversation.
- Leaving a conversation.
- Joining an application-specific realtime workspace.
- Receiving updates associated with a particular activity.

The subscription destination must correspond to the destination used by the server when publishing messages.

**API limitation:** `subscribe()` and `unsubscribe()` currently accept resolved destination names. The public `Broadcast.group()` and `Broadcast.channel()` methods accept logical names. A public logical-name subscription helper would make these APIs easier to use together without requiring application developers to access internal destination-generation utilities.

## Sending Messages from a Consumer

Use `send_data()` to send data to the currently connected client.

```python
await self.send_data({
    "event": "chat.message",
    "data": {
        "message": "Hello!"
    }
})
```

The method supports:

| Data type | Transmission |
|---|---|
| Dictionary | JSON text frame |
| List | JSON text frame |
| String | Text frame |
| Bytes or bytearray | Binary frame |
| Other objects | String representation |

## Default Consumer

Djangospice provides `DefaultConsumer` for applications that need basic realtime communication without implementing a custom consumer.

| Feature | Supported |
|---|---|
| Anonymous connections | Yes |
| Authenticated connections | Yes |
| Automatic personal subscription | Yes, for authenticated users |
| Incoming ping messages | Yes |
| Pong responses | Yes |
| Custom application message handling | Requires a custom consumer |
| Custom permission enforcement | Requires custom consumer configuration |

Use the default consumer when the application primarily needs server-to-client notifications. Use custom consumers when the application requires additional client-to-server communication or application-specific subscriptions.

## Backend Integration Examples

### Notifications module

```python
from djangospice.socket import Broadcast


def notify_user(notification):
    Broadcast.event(
        event="notification.created",
        data={
            "id": notification.pk,
            "title": notification.title,
            "message": notification.message,
        },
        user=notification.user
    )
```

### Admissions module

```python
from djangospice.socket import Broadcast


def application_submitted(application):
    Broadcast.event(
        event="application.submitted",
        data={
            "application_id": str(application.pk),
            "reference": application.reference,
            "status": application.status,
        },
        user=application.applicant,
        group="admissions"
    )
```

### Finance module

```python
from djangospice.socket import Broadcast


def payment_received(payment):
    Broadcast.event(
        event="payment.received",
        data={
            "payment_id": str(payment.pk),
            "amount": str(payment.amount),
            "reference": payment.reference,
        },
        user=payment.customer
    )
```

### Workflow module

```python
from djangospice.socket import Broadcast


def task_assigned(task):
    Broadcast.event(
        event="workflow.task.assigned",
        data={
            "task_id": str(task.pk),
            "title": task.title,
        },
        user=task.assigned_to
    )
```

### Background tasks

Realtime messages can also be dispatched from Celery tasks.

```python
from celery import shared_task
from djangospice.socket import Broadcast


@shared_task
def report_generated(user_id, report_id):
    Broadcast.event(
        event="report.generated",
        data={
            "report_id": report_id,
            "status": "completed",
        },
        user=user_id
    )
```

## Backend API Reference

### Broadcast

| Method | Parameters | Purpose |
|---|---|---|
| `everyone()` | `data`, `method_name` | Global broadcast |
| `user()` | `user`, `data`, `method_name` | User-specific messaging |
| `group()` | `group`, `data`, `method_name` | Group messaging |
| `channel()` | `channel`, `data`, `method_name` | Channel messaging |
| `send()` | `data`, `user`, `group`, `channel` | Multiple destinations |
| `event()` | `event`, `data`, `user`, `group`, `channel` | Structured event messaging |
| `online()` | `user` | Online presence notification |
| `offline()` | `user` | Offline presence notification |

### BaseConsumer

| Method or property | Purpose |
|---|---|
| `on_connect()` | Connection initialization hook |
| `on_disconnect(close_code)` | Disconnection hook |
| `receive_data(data)` | Incoming message handler |
| `send_data(event)` | Send data to connected client |
| `subscribe(group)` | Subscribe to a destination |
| `unsubscribe(group)` | Unsubscribe from a destination |
| `has_permission(user)` | Permission verification |
| `user` | Connected user |
| `session` | Connected session |

---


## Connecting to Djangospice

### Default WebSocket endpoint

Connect to the WebSocket endpoint registered by your Djangospice project. For example:

```javascript
const socket = new WebSocket("ws://localhost:8000/ws/realtime/");
```

For production, use secure WebSockets:

```javascript
const socket = new WebSocket("wss://your-domain.com/ws/realtime/");
```

The supplied `DefaultConsumer` allows anonymous and authenticated connections. Authenticated users are automatically subscribed to their personal realtime destination.

**Note:** `/ws/realtime/` is the endpoint used in these examples. The actual endpoint depends on the WebSocket routes registered by the project.

### Connection lifecycle

```javascript
const socket = new WebSocket("ws://localhost:8000/ws/realtime/");

socket.onopen = () => {
    console.log("Connected to Djangospice");
};

socket.onclose = (event) => {
    console.log("Connection closed:", event.code);
};

socket.onerror = (error) => {
    console.error("WebSocket error:", error);
};
```

## Receiving Messages

All incoming WebSocket messages are delivered through the browser's `message` event.

```javascript
socket.onmessage = (event) => {
    const message = JSON.parse(event.data);
    console.log(message);
};
```

## Handling Application Events

For larger applications, use a centralized event dispatcher instead of implementing independent WebSocket handlers throughout the application.

```javascript
function handleSocketMessage(message) {
    switch (message.event) {
        case "notification.created":
            handleNotification(message.data);
            break;

        case "application.status_changed":
            handleApplicationUpdate(message.data);
            break;

        case "payment.received":
            handlePayment(message.data);
            break;

        case "presence.online":
            handleUserOnline(message.data);
            break;

        case "presence.offline":
            handleUserOffline(message.data);
            break;

        default:
            console.log("Unhandled event:", message.event);
    }
}

socket.onmessage = (event) => {
    handleSocketMessage(JSON.parse(event.data));
};
```

## Sending Messages to the Server

Clients can send JSON messages to a custom WebSocket consumer.

```javascript
socket.send(JSON.stringify({
    event: "chat.message",
    data: {
        conversation_id: 100,
        message: "Hello!"
    }
}));
```

The corresponding custom consumer receives the parsed message through its `receive_data()` hook.

The default consumer only handles the `ping` event. Other application-specific messages require a custom consumer.

## Connection Health Checks

The default consumer supports a simple ping/pong mechanism.

### Send ping

```javascript
socket.send(JSON.stringify({
    event: "ping",
    data: {}
}));
```

### Receive pong

The server responds with:

```json
{
  "event": "pong",
  "data": {}
}
```

This can be used to verify that the default WebSocket connection is responsive.

## Client Developer Best Practices

- Register connection lifecycle handlers.
- Handle connection closures and reconnect when appropriate.
- Parse incoming JSON messages before processing them.
- Use a centralized event dispatcher for application events.
- Validate data received from the server before using it.
- Send structured messages using the `event` and `data` convention.
- Handle unknown event names gracefully.
- Do not assume that a successful WebSocket connection means the user is authorized for every application operation.

## Client Quick Start

### Open the connection

```javascript
const socket = new WebSocket("ws://localhost:8000/ws/realtime/");
```

### Listen for messages

```javascript
socket.onmessage = (event) => {
    const message = JSON.parse(event.data);
    console.log(message.event, message.data);
};
```

### Handle a notification event

```javascript
socket.onmessage = (event) => {
    const message = JSON.parse(event.data);

    if (message.event === "notification.created") {
        console.log(message.data.message);
    }
};
```

### Send a message

```javascript
socket.send(JSON.stringify({
    event: "ping",
    data: {}
}));
```

---

# Important Usage Notes

- The default consumer automatically subscribes authenticated users to their personal destination.
- The default consumer does not automatically subscribe every connection to the global broadcast destination.
- Group and channel membership must be configured by the relevant consumer.
- A custom consumer must be registered in the application's WebSocket routing configuration before clients can connect to it.
- The WebSocket URL depends on the routes registered by the project.
- Presence methods dispatch events; they do not provide connection-state tracking.
- Broadcast methods are synchronous from the Django caller's perspective.
- Realtime delivery should not replace persistent database records for important business transactions.

