# Socket Communication

Djangospice provides built-in realtime communication through WebSockets. The realtime system allows the browser to communicate with the Django application, receive server-side events, and update parts of the page without requiring a full page reload.

SpiceJS integrates realtime communication into the application through a built-in socket service and event services for sockets, jobs, and notifications.

## Overview

The realtime system provides:

- WebSocket connection management.
- Automatic reconnection when a connection is lost.
- Sending and receiving structured messages.
- Event-based message subscriptions.
- Integration with the SpiceJS application event system.
- Built-in handling of socket, job, and notification events.
- HTMX integration for refreshing page content in response to events.

The application exposes its instance globally as `window.djangospice`, making its registered services and event system accessible to application scripts.

## WebSocket Connection

Djangospice uses the browser's native WebSocket API through its built-in `socket` service.

The service establishes a connection automatically when the SpiceJS application initializes. The default WebSocket endpoint is:

```text
/ws/realtime/
```

The connection protocol is selected automatically based on the current page:

- `ws://` when the page uses HTTP.
- `wss://` when the page uses HTTPS.

The connection service also supports automatic reconnection when the connection is interrupted.

### Connection status

The socket service exposes its current connection status through the `status` property.

| Status | Description |
|---|---|
| `disconnected` | No active connection. |
| `connecting` | A connection is being established. |
| `connected` | The WebSocket connection is established. |
| `reconnecting` | The service is attempting to reconnect. |

You can check the current connection status:

```javascript
const socket = window.djangospice.services.get("socket");

console.log(socket.status);
console.log(socket.connected);
console.log(socket.connecting);
```

The `connected` and `connecting` properties provide convenient boolean checks.

## Accessing the Socket Service

Retrieve the built-in socket service through the SpiceJS application service collection:

```javascript
const socket = window.djangospice.services.get("socket");
```

The socket service provides methods for configuring the connection, managing its lifecycle, sending messages, and subscribing to events.

### Connection configuration

The socket service supports the following configuration options:

| Option | Default | Description |
|---|---|---|
| `path` | `/ws/realtime/` | WebSocket endpoint path. |
| `host` | `null` | Optional WebSocket hostname. |
| `port` | `null` | Optional WebSocket port. |
| `protocol` | Automatic | WebSocket protocol (`ws:` or `wss:`). |
| `reconnect` | `true` | Enables automatic reconnection. |
| `reconnectDelay` | `1000` | Initial reconnection delay in milliseconds. |
| `maxReconnectDelay` | `30000` | Maximum reconnection delay in milliseconds. |
| `maxRetries` | `Infinity` | Maximum reconnection attempts. |

Use `configure()` to update connection options:

```javascript
socket.configure({
    path: "/ws/realtime/",
    reconnect: true,
    reconnectDelay: 1000,
    maxReconnectDelay: 30000,
    maxRetries: 10,
});
```

Passing `null` for `maxRetries` restores unlimited reconnection attempts.

### Connection methods

| Method | Description |
|---|---|
| `connect()` | Establishes a WebSocket connection. Returns a Promise that resolves when connected. |
| `disconnect(code, reason)` | Closes the connection and stops automatic reconnection. |
| `configure(options)` | Updates connection options. |
| `getUrl()` | Returns the resolved WebSocket URL. |

Example:

```javascript
socket.connect()
    .then(() => {
        console.log("Connected to the realtime server.");
    })
    .catch((error) => {
        console.error("Connection failed:", error);
    });
```

The socket service already connects during application initialization. Calling `connect()` while it is connected returns an already-resolved Promise.

## Sending Messages

Use `send()` to send an event and its associated data to the server.

```javascript
socket.send("notification_read", {
    notification_id: 123,
});
```

The service serializes messages using the following structure:

```json
{
    "event": "notification_read",
    "data": {
        "notification_id": 123
    }
}
```

The method returns:

- `true` when the message is successfully sent.
- `false` when the socket is not connected or sending fails.

Always check the return value when sending messages:

```javascript
const sent = socket.send("notification_read", {
    notification_id: 123,
});

if (!sent) {
    console.warn("Message could not be sent.");
}
```

## Receiving Messages

Messages received from the server are processed by the socket service.

A structured server message uses the following format:

```json
{
    "event": "notification_created",
    "data": {
        "id": 123,
        "title": "New notification"
    }
}
```

When a message contains an event name, the socket service:

1. Dispatches the event to listeners registered directly on the socket.
2. Publishes the event and its data to the SpiceJS application event system.

This allows developers to subscribe to realtime events using either the socket service or the application event system.

Unstructured messages that cannot be parsed as JSON are emitted through the socket's `message` event.

## Listening for Socket Events

The socket service provides three methods for managing event listeners: `on()`, `once()`, and `off()`.

### Subscribe to an event

Use `on()` to listen for an event:

```javascript
socket.on("notification_created", (data) => {
    console.log("New notification:", data);
});
```

The callback receives the event's `data` value.

### Listen once

Use `once()` when a callback should execute only the first time an event occurs:

```javascript
socket.once("job_completed", (data) => {
    console.log("Job completed:", data);
});
```

### Remove an event listener

Use `off()` to remove a specific listener:

```javascript
const handleNotification = (data) => {
    console.log(data);
};

socket.on("notification_created", handleNotification);

// Remove the listener.
socket.off("notification_created", handleNotification);
```

Calling `off()` without a callback removes all listeners registered for the specified event:

```javascript
socket.off("notification_created");
```

The socket methods are chainable:

```javascript
socket
    .on("job_started", handleJobStarted)
    .on("job_completed", handleJobCompleted);
```

## Socket Lifecycle Events

The socket service emits events describing connection activity.

| Event | Description |
|---|---|
| `status` | Emitted when the connection status is updated. |
| `connecting` | Emitted when the connection enters the connecting state. |
| `connected` | Emitted when the connection becomes established. |
| `disconnected` | Emitted when the connection enters the disconnected state. |
| `reconnecting` | Emitted when an automatic reconnection attempt is scheduled. |
| `open` | Emitted when the underlying WebSocket connection opens. |
| `close` | Emitted when the underlying WebSocket connection closes. |
| `error` | Emitted when a socket error occurs. |
| `reconnected` | Emitted when a connection is successfully restored after a reconnection. |
| `reconnect_failed` | Emitted when the configured reconnection limit is reached. |
| `message` | Emitted when a message is received. |

The `status` event provides an object containing the current status, previous status, and additional details:

```javascript
socket.on("status", (event) => {
    console.log("Current status:", event.status);
    console.log("Previous status:", event.previousStatus);
    console.log("Details:", event.details);
});
```

You can also subscribe to individual connection events:

```javascript
socket.on("connected", () => {
    console.log("Realtime connection established.");
});

socket.on("disconnected", () => {
    console.log("Realtime connection lost.");
});

socket.on("reconnected", () => {
    console.log("Realtime connection restored.");
});
```

## Built-in Event Services

In addition to the underlying socket transport, SpiceJS registers three built-in event services:

| Service | Responsibility |
|---|---|
| `socketEvents` | Handles socket connection and error notifications. |
| `jobEvents` | Integrates job lifecycle events with HTMX. |
| `notificationEvents` | Integrates notification events with HTMX. |

These services are initialized automatically as part of the SpiceJS application. Developers do not need to register them manually.

### Socket events

The `socketEvents` service listens for the following socket events:

- `connected`
- `disconnected`
- `reconnect_failed`
- `error`

It provides basic connection and error logging.

The `socketEvents` service is separate from the underlying `socket` service. Use `socket` when you need to send messages, inspect connection status, or subscribe to application-specific socket events.

### Job events

The `jobEvents` service listens for job lifecycle events published through the application event system:

| Event | Description |
|---|---|
| `job_pending` | A job is pending execution. |
| `job_started` | A job has started. |
| `job_progressed` | A job has reported progress. |
| `job_retried` | A job has been retried. |
| `job_completed` | A job has completed successfully. |
| `job_failed` | A job has failed. |

When one of these events occurs, the service triggers the following HTMX event on `document.body`:

```text
refresh-jobs
```

This allows page elements to respond to job updates using standard HTMX event handling.

For example:

```html
<div
    hx-get="/jobs/"
    hx-trigger="refresh-jobs from:body"
    hx-swap="innerHTML"
>
    <!-- Job information -->
</div>
```

Whenever a relevant job event is received, HTMX requests the configured URL and updates the element.

### Notification events

The `notificationEvents` service listens for:

| Event | Description |
|---|---|
| `notification_created` | A notification has been created. |
| `notification_read` | A notification has been marked as read. |
| `notification_read_all` | All notifications have been marked as read. |

When one of these events occurs, the service triggers the following HTMX event on `document.body`:

```text
refresh-notifications
```

A notification area can listen for this event:

```html
<div
    hx-get="/notifications/"
    hx-trigger="refresh-notifications from:body"
    hx-swap="innerHTML"
>
    <!-- Notification information -->
</div>
```

This allows notification interfaces to refresh automatically when notification events are received.

## Handling Built-in Events in JavaScript

The built-in event services publish job and notification events through the SpiceJS application event system.

You can subscribe to these events directly in JavaScript to implement custom browser-side behaviour, such as displaying messages, updating counters, changing interface states, or responding to completed background operations.

Access the application event system through the global application instance:

```javascript
const app = window.djangospice;
```

### Handling job events

Subscribe to individual job lifecycle events using `app.events.on()`:

```javascript
const app = window.djangospice;

app.events.on("job_pending", (data) => {
    console.log("Job pending:", data);
});

app.events.on("job_started", (data) => {
    console.log("Job started:", data);
});

app.events.on("job_progressed", (data) => {
    console.log("Job progress:", data);
});

app.events.on("job_retried", (data) => {
    console.log("Job retried:", data);
});

app.events.on("job_completed", (data) => {
    console.log("Job completed:", data);
});

app.events.on("job_failed", (data) => {
    console.error("Job failed:", data);
});
```

The callback receives the event data published by the server.

You can use these events to implement application-specific behaviour:

```javascript
const app = window.djangospice;

app.events.on("job_completed", (data) => {
    console.log("Background operation completed.", data);

    // Perform application-specific actions.
});

app.events.on("job_failed", (data) => {
    console.error("Background operation failed.", data);

    // Handle the failed operation.
});
```

### Handling notification events

Notification events can also be handled directly:

```javascript
const app = window.djangospice;

app.events.on("notification_created", (data) => {
    console.log("New notification:", data);
});

app.events.on("notification_read", (data) => {
    console.log("Notification read:", data);
});

app.events.on("notification_read_all", (data) => {
    console.log("All notifications marked as read:", data);
});
```

This allows you to implement custom notification behaviour without depending exclusively on HTMX refreshes.

### Handling multiple events

You can register several event listeners in the same application script:

```javascript
const app = window.djangospice;

app.events.on("job_completed", handleJobCompleted);
app.events.on("job_failed", handleJobFailed);
app.events.on("notification_created", handleNotificationCreated);

function handleJobCompleted(data) {
    console.log("Job completed:", data);
}

function handleJobFailed(data) {
    console.error("Job failed:", data);
}

function handleNotificationCreated(data) {
    console.log("Notification created:", data);
}
```

### Combining JavaScript and HTMX

JavaScript event listeners and the built-in HTMX refresh integration can be used together.

For example, when a notification is created, the built-in notification event service triggers `refresh-notifications` on `document.body`. At the same time, your own JavaScript listener can perform additional actions:

```javascript
const app = window.djangospice;

app.events.on("notification_created", (data) => {
    console.log("New notification received:", data);

    // Custom browser-side behaviour.
});
```

The HTMX refresh and your JavaScript listener are independent responses to the same application event.

## Application Event Integration

Incoming structured socket messages are also published to the SpiceJS application event system.

This means application scripts can listen for server events without subscribing directly to the socket service.

For example:

```javascript
const app = window.djangospice;

app.events.on("notification_created", (data) => {
    console.log("Notification received:", data);
});
```

The built-in job and notification event services use this same application event system.

Use the socket service when you need direct access to the WebSocket transport. Use the application event system when you want to respond to events at the application level.

## Django and HTMX Integration

Realtime communication works particularly well with Django-rendered pages and HTMX.

Instead of building a separate client-side rendering system, Django can continue to generate HTML responses while HTMX updates the relevant page sections.

For example, a job list can refresh when a job event is received:

```django
<div
    id="job-list"
    hx-get="{% url 'jobs:list' %}"
    hx-trigger="refresh-jobs from:body"
    hx-swap="innerHTML"
>
    {% include "jobs/partials/list.html" %}
</div>
```

A notification list can use the same approach:

```django
<div
    id="notification-list"
    hx-get="{% url 'notifications:list' %}"
    hx-trigger="refresh-notifications from:body"
    hx-swap="innerHTML"
>
    {% include "notifications/partials/list.html" %}
</div>
```

The server remains responsible for retrieving data and rendering the updated HTML. SpiceJS and HTMX handle the browser-side communication and updates.

## Disconnecting

Use `disconnect()` when the application needs to close the WebSocket connection:

```javascript
socket.disconnect();
```

The method accepts an optional WebSocket close code and reason:

```javascript
socket.disconnect(1000, "Leaving page");
```

A manual disconnect disables automatic reconnection. Calling `connect()` again can establish a new connection.

## Summary

Djangospice provides realtime communication as part of its frontend runtime. The built-in socket service manages WebSocket communication, while the event services connect socket, job, and notification events to application behaviour.

Developers can respond to these events directly through JavaScript using the application event system, or use the built-in HTMX integration to refresh server-rendered page content.

Combined with Django templates and HTMX, this provides realtime page updates without requiring a separate frontend framework or a client-side rendering architecture.