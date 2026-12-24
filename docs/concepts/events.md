

# Events

Djangospice provides an event-driven architecture that allows different parts of an application to communicate without being tightly coupled.

An event represents something that has happened in an application. Other parts of the application can listen for that event and respond accordingly.

For example, when a student registers, the application might need to:

- Send a welcome notification.
- Create an initial student account.
- Notify the admissions department.
- Record an audit entry.
- Schedule a follow-up task.

Instead of placing all these operations inside the student registration process, you can dispatch an event and let independent listeners handle each responsibility.

This makes applications easier to extend, maintain, and organize.

## Understanding the Event Architecture

The event system consists of four main concepts:

| Concept | Purpose |
|---|---|
| **Event** | Represents something that has happened. |
| **Listener** | Handles a particular event. |
| **EventBus** | Provides methods for registering and dispatching events. |
| **Subscriber** | Groups multiple event registrations into one class. |

The general workflow is:

```mermaid
flowchart TD
    A["Application action"] --> B["Dispatch event"]
    B --> C["EventBus"]
    C --> D["Find registered listeners"]
    D --> E["Listener A"]
    D --> F["Listener B"]
    D --> G["Listener C"]
    E --> H["Perform action"]
    F --> I["Perform action"]
    G --> J["Perform action"]
```

Listeners can execute immediately or be queued for background execution.

## Getting Started

Import the event classes and decorators:

```python
from djangospice.events import EventBus, Event, EventListener
```

The following sections demonstrate how to create and use events.

## Creating Events

An event represents an application occurrence that other components may be interested in.

Djangospice supports structured events and named events.

### Structured Events

Structured events are defined as Python classes extending `Event`.

For example, create a student registration event:

```python
from djangospice.events import Event


class StudentRegistered(Event):

    def __init__(self, student):
        self.student = student
```

The event carries the student associated with the registration.

You can also define additional event data:

```python
class OrderPlaced(Event):

    def __init__(self, order, customer):
        self.order = order
        self.customer = customer
```

By default, Djangospice derives the event name from the class name.

| Event class | Event name |
|---|---|
| `StudentRegistered` | `student_registered` |
| `OrderPlaced` | `order_placed` |
| `PaymentReceived` | `payment_received` |
| `AccountCreated` | `account_created` |

You can override the generated name when you want a specific event identifier:

```python
class StudentRegistered(Event):

    name = "student.registered"

    def __init__(self, student):
        self.student = student
```

Explicit names are useful when establishing consistent event naming conventions across an application.

### Named Events

You do not need to create an event class for every occurrence.

You can dispatch a named event using a string:

```python
EventBus.dispatch(
    "student.registered",
    student,
)
```

Named events are useful for lightweight notifications where a dedicated event class is unnecessary.

You can pass multiple positional and keyword arguments:

```python
EventBus.dispatch(
    "payment.received",
    payment,
    amount=payment.amount,
    reference=payment.reference,
)
```

The listener receives the event name followed by the supplied arguments.

## Creating Listeners

A listener is a class responsible for responding to an event.

Create a listener by extending `EventListener` and implementing its `handle()` method.

### Example

```python
from djangospice.events import EventListener


class SendWelcomeEmail(EventListener):

    def handle(self, event):
        student = event.student

        Mail.to(student) \
            .subject("Welcome to our institution") \
            .template("emails/student-welcome.html", {
                "student": student,
            }) \
            .queue()
```

The `handle()` method contains the action that should happen when the event is dispatched.

### Listening to Named Events

Listeners can also handle named events.

```python
class SendPaymentReceipt(EventListener):

    def handle(self, event_name, payment, **kwargs):
        Mail.to(payment.customer) \
            .subject("Payment Received") \
            .template("emails/payment-receipt.html", {
                "payment": payment,
            }) \
            .queue()
```

When listening to a named event, the handler receives:

1. The event name.
2. Any positional arguments.
3. Any keyword arguments.

This makes named events flexible enough for simple application notifications and integrations.

## Registering Listeners

Djangospice provides the `EventBus` and the `listen` decorator for registering listeners.

### Using EventBus

Register a listener with `EventBus.listen()`.

For a structured event:

```python
EventBus.listen(
    StudentRegistered,
    SendWelcomeEmail,
)
```

For a named event:

```python
EventBus.listen(
    "student.registered",
    SendWelcomeEmail,
)
```

A listener can be registered for multiple events:

```python
EventBus.listen(
    StudentRegistered,
    SendWelcomeEmail,
)

EventBus.listen(
    "student.re_registered",
    SendWelcomeEmail,
)
```

Registering the same listener more than once for the same event does not create duplicate registrations.

### Using the listen Decorator

You can register listeners directly on their classes using `@listen()`.

```python
from djangospice.events import listen, EventListener


@listen(StudentRegistered)
class SendWelcomeEmail(EventListener):

    def handle(self, event):
        print(f"Welcome {event.student}")
```

For a named event:

```python
@listen("student.registered")
class RecordRegistration(EventListener):

    def handle(self, event_name, student):
        print(f"Recording registration for {student}")
```

The decorator is particularly useful when you want event registration to remain close to the listener definition.

## Dispatching Events

Once an event and its listeners are defined and registered, you can dispatch the event from anywhere in your application.

### Dispatching Structured Events

Create the event and pass it to `EventBus.dispatch()`:

```python
event = StudentRegistered(student)

EventBus.dispatch(event)
```

The registered listeners receive the event instance.

Structured events carry their own data, so additional positional or keyword arguments cannot be passed to `dispatch()`.

### Dispatching Named Events

Pass the event name and its arguments:

```python
EventBus.dispatch(
    "student.registered",
    student,
)
```

With keyword arguments:

```python
EventBus.dispatch(
    "payment.received",
    payment,
    amount=payment.amount,
    reference=payment.reference,
)
```

### Dispatching from Application Services

Events are particularly useful in services because they allow the service to announce what happened without knowing which components need to respond.

```python
class StudentService:

    def register(self, data):
        student = Student.objects.create(**data)

        EventBus.dispatch(
            StudentRegistered(student)
        )

        return student
```

The registration service is responsible for registering the student. Other responsibilities can be handled by independent listeners.

## Wildcard Event Listeners

Djangospice supports wildcard patterns when registering listeners for named events.

This is useful when a listener should respond to a group of related events.

For example:

```python
EventBus.listen(
    "student.*",
    RecordStudentActivity,
)
```

The listener can receive events such as:

```python
EventBus.dispatch("student.registered", student)
EventBus.dispatch("student.updated", student)
EventBus.dispatch("student.withdrawn", student)
```

You can also use more specific patterns:

```python
EventBus.listen(
    "payment.*",
    RecordPaymentActivity,
)
```

A wildcard registration can be combined with an exact event registration:

```python
EventBus.listen(
    "student.*",
    RecordStudentActivity,
)

EventBus.listen(
    "student.registered",
    SendWelcomeEmail,
)
```

When `student.registered` is dispatched, both matching listeners are notified.

Wildcard matching uses case-sensitive filename-style patterns. A `*` matches any sequence of characters, including an empty sequence.

## Listener Priority

You can control the order in which listeners are executed by defining a `priority` attribute on the listener class.

```python
class ValidateStudentRegistration(EventListener):

    priority = 10

    def handle(self, event):
        # Validate registration.
        pass
```

Another listener:

```python
class SendWelcomeEmail(EventListener):

    priority = 50

    def handle(self, event):
        # Send welcome email.
        pass
```

Listeners are executed in ascending priority order.

| Listener | Priority | Execution order |
|---|---:|---|
| `ValidateStudentRegistration` | 10 | First |
| `CreateStudentAccount` | 30 | Second |
| `SendWelcomeEmail` | 50 | Third |
| `RecordStudentActivity` | 100 | Fourth |

A lower number means higher priority.

If no priority is specified, the default priority is `100`.

Listeners with the same priority retain their registration order.

## Event Subscribers

When an application has many event listeners, registering each listener independently can become difficult to organize.

A subscriber allows you to group related event registrations into one class.

Create a subscriber by extending `EventSubscriber` and implementing `subscribe()`.

### Creating a Subscriber

```python
from djangospice.events import EventSubscriber, EventBus


class StudentEventSubscriber(EventSubscriber):

    def subscribe(self):
        EventBus.listen(
            StudentRegistered,
            SendWelcomeEmail,
        )

        EventBus.listen(
            StudentRegistered,
            CreateStudentAccount,
        )

        EventBus.listen(
            "student.updated",
            RecordStudentActivity,
        )

        EventBus.listen(
            "student.withdrawn",
            NotifyAdmissions,
        )
```

The subscriber groups all student-related event registrations in one place.

### Registering a Subscriber

Use the `subscribe` decorator:

```python
from djangospice.events import subscribe


@subscribe
class StudentEventSubscriber(EventSubscriber):

    def subscribe(self):
        EventBus.listen(
            StudentRegistered,
            SendWelcomeEmail,
        )

        EventBus.listen(
            "student.updated",
            RecordStudentActivity,
        )
```

The decorator registers the subscriber's event bindings.

Subscribers are useful for organizing event registrations by application domain or feature.

For example:

```text
apps/
└── students/
    ├── events/
    │   ├── student_registered.py
    │   ├── student_updated.py
    │   └── student_withdrawn.py
    ├── listeners/
    │   ├── welcome_email.py
    │   ├── create_account.py
    │   └── record_activity.py
    └── subscribers.py
```

You can group related event registrations into subscribers such as:

- `StudentEventSubscriber`
- `PaymentEventSubscriber`
- `AccountEventSubscriber`
- `AdmissionsEventSubscriber`

## Synchronous and Queued Listeners

Djangospice supports two listener execution modes.

### Synchronous Listeners

By default, listeners execute immediately when their event is dispatched.

```python
class RecordStudentActivity(EventListener):

    def handle(self, event):
        Activity.objects.create(
            description="Student registered",
            student=event.student,
        )
```

Dispatch the event:

```python
EventBus.dispatch(
    StudentRegistered(student)
)
```

The listener runs as part of the current operation.

Use synchronous listeners for operations that should happen immediately and are reasonably lightweight.

### Queued Listeners

For operations that should run in the background, implement the `ShouldQueue` interface from `djangospice.queue`.

```python
from djangospice.events import EventListener
from djangospice.queue import ShouldQueue
from djangospice.mail import Mail


class SendWelcomeEmail(EventListener, ShouldQueue):

    def handle(self, event):
        Mail.to(event.student) \
            .subject("Welcome") \
            .template("emails/welcome.html", {
                "student": event.student,
            }) \
            .send()
```

By implementing `ShouldQueue`, the listener is executed through the Djangospice Queue system instead of running immediately.

Dispatch the event in the usual way:

```python
EventBus.dispatch(
    StudentRegistered(student)
)
```

Queued listeners are useful for:

- Sending emails.
- Sending notifications.
- Generating reports.
- Synchronizing external services.
- Processing large amounts of data.
- Other operations that should not delay the original request.

Background execution requires the Djangospice queue infrastructure to be configured and running.

### Choosing an Execution Mode

| Synchronous | Queued |
|---|---|
| Executes during event dispatch. | Executes through djangospice queue. |
| Suitable for lightweight operations. | Suitable for longer-running operations. |
| The dispatch operation waits for the listener. | The dispatch operation schedules the listener. |
| Exceptions can affect the dispatch operation. | Execution errors occur during queue processing. |

Choose the execution mode according to the responsibility of the listener.

## Managing Listener Registrations

You can inspect and remove listener registrations using `EventBus`.

### Getting Registered Listeners

Use `EventBus.listeners()` to retrieve listeners matching an event.

```python
listeners = EventBus.listeners(
    StudentRegistered
)
```

For named events:

```python
listeners = EventBus.listeners(
    "student.registered"
)
```

The method returns the matching listener classes, including listeners registered through matching wildcard patterns.

### Removing a Listener

Use `EventBus.unlisten()` to unregister a listener.

```python
EventBus.unlisten(
    StudentRegistered,
    SendWelcomeEmail,
)
```

For a named event:

```python
EventBus.unlisten(
    "student.registered",
    SendWelcomeEmail,
)
```

Removing a listener prevents it from responding to subsequent dispatches that would otherwise match that registration.

## Complete Example

The following example demonstrates a student registration workflow using structured events, listeners, a subscriber, and queued email delivery.

### 1. Define the Event

`apps/students/events.py`

```python
from djangospice.events import Event


class StudentRegistered(Event):

    def __init__(self, student):
        self.student = student
```

### 2. Create the Listeners

`apps/students/listeners.py`

```python
from djangospice.events import EventListener
from djangospice.queue import ShouldQueue
from djangospice.mail import Mail


class SendWelcomeEmail(EventListener, ShouldQueue):

    def handle(self, event):
        Mail.to(event.student) \
            .subject("Welcome to our institution") \
            .template("emails/student-welcome.html", {
                "student": event.student,
            }) \
            .send()


class CreateStudentAccount(EventListener):

    priority = 20

    def handle(self, event):
        student = event.student

        # Create the student's initial account.
        print(f"Creating account for {student}")


class RecordRegistration(EventListener):

    priority = 100

    def handle(self, event):
        print(f"Student registered: {event.student}")
```

### 3. Register the Listeners

`apps/students/subscribers.py`

```python
from djangospice.events import EventBus, EventSubscriber, subscribe

from .events import StudentRegistered
from .listeners import (
    SendWelcomeEmail,
    CreateStudentAccount,
    RecordRegistration,
)


@subscribe
class StudentEventSubscriber(EventSubscriber):

    def subscribe(self):
        EventBus.listen(
            StudentRegistered,
            SendWelcomeEmail,
        )

        EventBus.listen(
            StudentRegistered,
            CreateStudentAccount,
        )

        EventBus.listen(
            StudentRegistered,
            RecordRegistration,
        )
```

### 4. Dispatch the Event

`apps/students/services.py`

```python
from djangospice.events import EventBus

from .events import StudentRegistered
from .models import Student


class StudentService:

    def register(self, data):
        student = Student.objects.create(**data)

        EventBus.dispatch(
            StudentRegistered(student)
        )

        return student
```

The registration service creates the student and announces the registration event. The registered listeners then handle their respective responsibilities.

The email listener is queued through `ShouldQueue`, while the other listeners execute synchronously.

## Best Practices

- Use structured events for important application occurrences with clearly defined data.
- Use named events for lightweight notifications where a dedicated event class is unnecessary.
- Keep listeners focused on one responsibility.
- Use subscribers to organize related event registrations.
- Use meaningful event names and consistent naming conventions.
- Use listener priorities only when execution order matters.
- Implement `ShouldQueue` for lengthy operations instead of slowing down the original application request.
- Keep business operations in services and let events communicate that something has happened.
- Ensure event and listener modules are imported during application startup so their registrations are available when events are dispatched.
- Avoid placing unrelated responsibilities in a single listener.

## API Reference

### Event

Base class for structured events.

| Attribute / Method | Description |
|---|---|
| `name` | Event identifier. Automatically derived from the class name unless explicitly defined. |

### EventListener

Base class for event listeners.

| Attribute / Method | Description |
|---|---|
| `handle(event, *args, **kwargs)` | Handles the dispatched event. |
| `priority` | Controls listener execution order. Defaults to `100`. |

### ShouldQueue

Import from `djangospice.queue`.

Implement this interface alongside `EventListener` to execute a listener in the background.

```python
from djangospice.events import EventListener
from djangospice.queue import ShouldQueue


class MyListener(EventListener, ShouldQueue):

    def handle(self, event):
        pass
```

### EventBus

Central API for event registration and dispatch.

| Method | Description |
|---|---|
| `listen(event, listener_cls)` | Registers a listener. |
| `unlisten(event, listener_cls)` | Removes a listener registration. |
| `listeners(event)` | Returns listeners matching an event. |
| `dispatch(event, *args, **kwargs)` | Dispatches a structured or named event. |

### EventSubscriber

Base class for grouping event registrations.

| Method | Description |
|---|---|
| `subscribe()` | Defines the subscriber's event registrations. |

### Decorators

| Decorator | Description |
|---|---|
| `@listen(event)` | Registers a listener class for an event. |
| `@subscribe` | Registers the event bindings defined by a subscriber. |

