# Queues

The Djangospice Queue System provides a simple way to execute tasks synchronously or in the background. It allows you to move time-consuming operations out of the request-response cycle, track execution progress, handle failures, and retry unsuccessful jobs.

The queue system is built around **Queueable** jobs. A job defines the work to perform, while the queue determines how that work is executed.

## Overview

Djangospice provides two primary ways to define executable jobs:

- **Queueable:** A base class for defining executable tasks. By default, these jobs execute synchronously unless they implement `ShouldQueue`.
- **Job:** A convenient base class for background jobs. It already includes `ShouldQueue` and progress reporting capabilities.

The main components you will work with are:

| Component | Purpose |
|---|---|
| `Queueable` | Base class for executable jobs. |
| `Job` | Base class for background jobs. |
| `Queue` | Dispatches jobs for execution. |
| `JobHandle` | Tracks and controls a dispatched job. |
| `Reportable` | Provides progress reporting. |
| `ShouldQueue` | Indicates that a job should execute in the background. |
| `JobResult` | Wraps a job's return value when needed. |

A typical job workflow looks like this:

1. Configure the queue infrastructure.
2. Start a queue worker.
3. Create a job class.
4. Implement its `handle()` method.
5. Dispatch the job.
6. Monitor its status or progress.
7. Retrieve its result when execution completes.

## Setting Up the Queue Worker

Background jobs require a running queue worker. The worker continuously processes jobs that have been dispatched to the queue.

Djangospice uses Celery for background execution and Redis as its message broker.

### Requirements

Before starting a worker, ensure that:

- Redis is installed and running.
- Redis connection settings are configured for your Djangospice project.
- Project dependencies are installed.
- The Django application can load its settings successfully.

Redis must be available to the application and worker. If Redis is unavailable or incorrectly configured, background jobs cannot be processed normally.

The exact service name may differ depending on your operating system and Redis installation.

### Starting the queue worker

From the project directory, run:

```bash
djangospice queue:work
```

This starts the Djangospice queue worker.

Keep the worker running while your application needs to process background jobs. The worker should normally run as a separate process from the Django development server.

For local development, open another terminal for the worker:

```bash
# Terminal 1: Start the application
python manage.py runserver
```

```bash
# Terminal 2: Start the queue worker
djangospice queue:work
```

You can now dispatch background jobs from your application.

### Understanding the worker

The queue worker is a long-running process. It waits for available jobs and executes them as they are dispatched.

The worker is responsible for processing background jobs, including:

- Executing the job's `handle()` method.
- Reporting execution progress.
- Handling job failures.
- Applying configured retry behavior.
- Recording execution outcomes.

Starting the Django development server does not automatically start the queue worker. Both processes must be running when your application relies on background execution.

## Creating Jobs

### Using the Job class

The recommended approach for background tasks is to extend `Job`.

```python
from djangospice.queue import Job


class SendWelcomeEmail(Job):

    def __init__(self, user_id: str):
        super().__init__()
        self.user_id = user_id

    def handle(self):
        user = User.objects.get(pk=self.user_id)

        send_welcome_email(user)

        return {
            "success": True,
            "user_id": self.user_id,
        }
```

Every job must implement the `handle()` method. This method contains the actual work to execute.

Because `Job` implements `ShouldQueue`, instances are dispatched for background execution.

### Using Queueable

You can also extend `Queueable` directly.

```python
from djangospice.queue import Queueable, ShouldQueue


class GenerateReport(Queueable, ShouldQueue):

    def handle(self):
        return {"generated": True}
```

Implementing `ShouldQueue` tells Djangospice to execute the job in the background.

A `Queueable` that does not implement `ShouldQueue` executes synchronously when dispatched.

This distinction is useful when you want to define executable tasks that can run immediately or in the background.

## Dispatching Jobs

There are two ways to dispatch a job.

### Using the Queue facade

Use `Queue.push()` to dispatch a job.

```python
from djangospice.queue import Queue

job = SendWelcomeEmail(user_id="123")

handle = Queue.push(job)
```

The method returns a `JobHandle` that you can use to monitor the execution.

You can also specify execution options:

```python
handle = Queue.push(
    GenerateReport(),
    queue="reports",
    priority=5,
    countdown=30,
)
```

| Option | Description |
|---|---|
| `queue` | Name of the queue to use. |
| `priority` | Job priority. |
| `countdown` | Delay execution by the specified number of seconds. |
| `eta` | Schedule execution for a specific date and time. |

### Using the job's dispatch method

Every `Queueable` instance provides a convenient `dispatch()` method.

```python
job = SendWelcomeEmail(user_id="123")

handle = job.dispatch()
```

This is equivalent to:

```python
handle = Queue.push(job)
```

Use `dispatch()` when you want a concise way to dispatch a job.

## Configuring Jobs

You can configure job behavior using class attributes.

```python
from djangospice.queue import Job


class GenerateMonthlyReport(Job):

    name = "reports.monthly"
    priority = 5

    max_retries = 3
    retry_backoff = 60
    retry_jitter = 1

    time_limit = 300
    soft_time_limit = 240

    def handle(self):
        ...
```

### Available configuration attributes

| Attribute | Default | Description |
|---|---:|---|
| `name` | `None` | Explicit job identifier. |
| `priority` | `None` | Default job priority. |
| `countdown` | `None` | Default execution delay in seconds. |
| `eta` | `None` | Default scheduled execution time. |
| `retry_on` | `(Exception,)` | Exception types that qualify for retry. |
| `max_retries` | `3` | Maximum number of retries. |
| `retry_backoff` | `60` | Retry delay configuration in seconds. |
| `retry_jitter` | `1` | Retry delay variation factor. |
| `time_limit` | `60` | Job execution time-limit setting. |
| `soft_time_limit` | `60` | Soft job execution time-limit setting. |

### Job names

Djangospice automatically derives a job identifier from its class when you do not provide an explicit name.

You can define a custom name:

```python
class GenerateReport(Job):

    name = "reports.generate"

    def handle(self):
        ...
```

The name is useful for identifying jobs in monitoring and execution records.

### Overriding dispatch options

You can override class-level options when dispatching:

```python
handle = Queue.push(
    GenerateMonthlyReport(),
    queue="reports",
    priority=10,
    countdown=120,
)
```

Dispatch options allow you to reuse a job class while choosing different execution settings for individual dispatches.

## Scheduling Delayed Jobs

You can delay a job using `countdown` or schedule it using `eta`.

### Countdown

The `countdown` option specifies how many seconds to wait before execution.

```python
handle = Queue.push(
    SendWelcomeEmail(user_id="123"),
    countdown=60,
)
```

The job is scheduled for execution after the specified delay.

### ETA

Use `eta` to specify the date and time at which a job should become eligible for execution.

```python
from datetime import timedelta
from django.utils import timezone

handle = Queue.push(
    GenerateMonthlyReport(),
    eta=timezone.now() + timedelta(hours=2),
)
```

Use `countdown` for relative delays and `eta` when you have a specific execution time.

## Working with Job Results

A job can return a value from its `handle()` method.

```python
class CalculateInvoice(Job):

    def __init__(self, invoice_id: str):
        super().__init__()
        self.invoice_id = invoice_id

    def handle(self):
        invoice = Invoice.objects.get(pk=self.invoice_id)

        return {
            "invoice_id": self.invoice_id,
            "total": invoice.total,
        }
```

When execution succeeds, the returned value can be retrieved through the job handle.

```python
handle = Queue.push(
    CalculateInvoice(invoice_id="INV-001")
)
```

For background jobs, the result becomes available after execution completes.

### JobResult

`JobResult` is an optional wrapper for returning an explicit result object.

```python
from djangospice.queue import JobResult


class GenerateReport(Job):

    def handle(self):
        report = create_report()

        return JobResult({
            "report_id": report.id,
            "status": "generated",
        })
```

Ordinary return values are also supported. You do not need to use `JobResult` for every job.

## Monitoring Jobs with JobHandle

Every dispatch operation returns a `JobHandle`.

The handle provides a convenient interface for checking the execution state, retrieving results, and requesting cancellation.

```python
handle = Queue.push(GenerateMonthlyReport())
```

### Job identifier

```python
job_id = handle.id
```

Each job execution has a unique identifier.

You can retain this identifier and use it to associate an execution with a user interface, API response, or other application workflow.

### Checking job status

```python
status = handle.status
```

The handle exposes several convenience properties.

| Property | Description |
|---|---|
| `is_pending` | Job is waiting to execute. |
| `is_running` | Job is currently executing or reporting progress. |
| `is_done` | Job has reached a terminal state. |
| `is_successful` | Job completed successfully. |
| `is_failed` | Job execution failed. |
| `is_cancelled` | Job was cancelled. |
| `is_cancelling` | Cancellation has been requested. |
| `is_retrying` | Job is waiting for a retry. |

Example:

```python
if handle.is_successful:
    print("Job completed successfully.")

elif handle.is_failed:
    print("Job execution failed.")

elif handle.is_running:
    print("Job is still running.")

elif handle.is_pending:
    print("Job is waiting to execute.")
```

`is_done` includes successful, failed, cancelled, and dispatch-failed executions. `is_failed` specifically identifies the `FAILURE` state.

### Retrieving the result

The `result` property retrieves the result when it is available without waiting for execution.

```python
if handle.is_successful:
    result = handle.result
```

If the job has not completed successfully, `result` returns `None`.

### Waiting for completion

Use `wait()` when you need to wait for a job to finish.

```python
result = handle.wait()
```

You can specify a timeout:

```python
result = handle.wait(timeout=30)
```

By default, execution exceptions are propagated to the caller.

You can disable exception propagation:

```python
result = handle.wait(
    timeout=30,
    propagate=False,
)
```

**Important:** `wait()` blocks the calling process. Avoid using it in normal web request handling for long-running background jobs. Instead, return the job identifier and allow the client to check execution status separately.

### Retrieving error information

When a job fails, you can inspect its traceback:

```python
if handle.is_failed:
    error = handle.traceback
```

This is useful when building administrative monitoring interfaces or diagnosing failed executions.

### Inspecting progress information

When a job reports progress, the handle exposes its progress metadata through `running_info`.

```python
if handle.is_running:
    progress = handle.running_info
```

This allows an application to retrieve progress information while a job is executing.

## Reporting Job Progress

The `Job` base class includes progress reporting through `Reportable`.

Use `progress()` to report how much work has been completed.

```python
from djangospice.queue import Job


class ImportStudents(Job):

    def __init__(self, file_path: str):
        super().__init__()
        self.file_path = file_path

    def handle(self):
        students = load_students(self.file_path)

        total = len(students)

        for index, student in enumerate(students, start=1):
            import_student(student)

            self.progress(
                current=index,
                total=total,
                message=f"Importing student {index} of {total}",
            )

        return {"imported": total}
```

### Progress method

```python
self.progress(
    current=10,
    total=100,
    message="Processing records",
)
```

| Argument | Description |
|---|---|
| `current` | Number of completed units of work. |
| `total` | Total number of units of work. |
| `message` | Optional description of the current operation. |
| `**extra` | Additional progress metadata. |

Progress values must be non-negative. When `total` is greater than zero, `current` cannot exceed `total`.

### Reporting additional metadata

You can attach additional information to a progress update.

```python
self.progress(
    current=50,
    total=100,
    message="Importing students",
    imported=50,
    skipped=2,
)
```

This is useful when the user interface needs more than a percentage to describe the current operation.

### Accessing the percentage

A job exposes its calculated progress percentage through `percent`.

```python
percentage = job.percent
```

The percentage is calculated from `current` and `total`.

If the total is zero, the percentage is `0.0`.

## Cancelling Jobs

A job can be cancelled through its handle.

```python
handle.abort()
```

This requests cancellation of the job.

You can also inspect cancellation state:

```python
if handle.is_cancelling:
    print("Cancellation requested.")

if handle.is_cancelled:
    print("Job has been cancelled.")
```

### Cooperative cancellation

A running job should periodically check whether cancellation has been requested.

Use `check_cancelled()` inside the `handle()` method.

```python
class ProcessRecords(Job):

    def handle(self):
        records = get_records()

        for record in records:
            self.check_cancelled()

            process_record(record)

        return {"processed": len(records)}
```

If cancellation has been requested, `check_cancelled()` raises `JobCancelled`.

This allows a long-running job to stop at an appropriate point rather than continuing unnecessary work.

### Cancelling before execution

If a pending job is cancelled before execution begins, it can be marked as cancelled without running its `handle()` method.

### Forcing cancellation

You can request termination:

```python
handle.abort(terminate=True)
```

This asks the execution system to terminate the running task rather than relying only on cooperative cancellation.

Use forced termination carefully. A job that is interrupted may not complete its cleanup operations.

For most application jobs, cooperative cancellation with `check_cancelled()` is preferable.

## Handling Failed Jobs and Retries

Background jobs can fail because of temporary network problems, unavailable services, database errors, or other exceptions.

Djangospice supports automatic retries for eligible background jobs.

### Default retry behavior

The default configuration is:

```python
retry_on = (Exception,)
max_retries = 3
retry_backoff = 60
retry_jitter = 1
```

This means that exceptions are eligible for retry by default, with up to three retries.

Retries apply to background execution. Synchronous jobs propagate exceptions directly and are not automatically retried.

### Configuring retryable exceptions

You can restrict retries to specific exception types.

```python
class SynchronizeRecords(Job):

    retry_on = (
        ConnectionError,
        TimeoutError,
    )

    max_retries = 5

    def handle(self):
        synchronize_records()
```

Only exceptions matching the configured types qualify for retry.

### Configuring retry delay

Use `retry_backoff` to configure the retry delay and `retry_jitter` to introduce variation in that delay.

```python
class SendNotification(Job):

    max_retries = 5
    retry_backoff = 120
    retry_jitter = 0.5

    def handle(self):
        send_notification()
```

The actual delay may vary according to the configured retry settings.

### Inspecting retry state

You can check whether a job is waiting for another attempt:

```python
if handle.is_retrying:
    print("Job will be retried.")
```

Design jobs to tolerate retries. For example, avoid creating duplicate invoices, sending duplicate notifications, or repeating irreversible operations without checking whether they have already been completed.

## Preventing Duplicate Jobs with Idempotency

Sometimes the same operation may be dispatched more than once.

For example:

- A user submits a form multiple times.
- An API client retries a request.
- An application event is delivered more than once.
- A scheduled operation is triggered repeatedly.

Djangospice supports idempotency keys to help prevent duplicate executions.

### Setting an idempotency key

Set the job's `key` before dispatching it.

```python
job = GenerateMonthlyReport()

job.key = "monthly-report-2026-12"

handle = job.dispatch()
```

The key is evaluated together with the job's scope.

By default, a job's scope is its identifier.

### Customizing the scope

You can override the `scope` property when you need a different idempotency namespace.

```python
class GenerateMonthlyReport(Job):

    @property
    def scope(self):
        return "monthly-reports"

    def handle(self):
        ...
```

### Idempotency behavior

When a key and scope are supplied:

- Dispatching the same job with the same key and equivalent payload returns the existing execution.
- Reusing the same key and scope with a different payload raises `IdempotencyConflict`.

If no key is provided, each dispatch creates a new execution.

Use idempotency keys for operations that must not be duplicated.

## Associating Jobs with Users

A job can be associated with a user by passing `user_id` to its constructor.

```python
class GenerateStudentReport(Job):

    def __init__(self, student_id: str, user_id: str):
        super().__init__(user_id=user_id)
        self.student_id = student_id

    def handle(self):
        ...
```

Dispatch it as usual:

```python
handle = Queue.push(
    GenerateStudentReport(
        student_id="STU-001",
        user_id=str(request.user.pk),
    )
)
```

The user association allows job-related updates to be associated with the relevant user.

This is particularly useful when building interfaces where users need to monitor their own background operations.

## Listening to Job Lifecycle Events

Djangospice exposes Django signals for important job lifecycle events.

These signals allow your application to react to job execution without placing all related behavior inside the job itself.

Available signals include:

| Signal | Purpose |
|---|---|
| `job_dispatched` | Job dispatch notification. |
| `job_started` | Job execution started. |
| `job_progressed` | Job reported progress. |
| `job_retrying` | Job is scheduled for another attempt. |
| `job_completed` | Job completed successfully. |
| `job_failed` | Job execution failed. |
| `job_cancelled` | Job cancellation notification. |
| `job_dispatch_failed` | Job dispatch failed. |

### Connecting a receiver

You can connect a receiver using Django's signal mechanism.

```python
from django.dispatch import receiver
from djangospice.queue.signals import job_completed


@receiver(job_completed)
def handle_job_completed(sender, job, **kwargs):
    print(f"Job completed: {job.identifier}")
```

The sender is the job class, and the receiver receives the job instance.

### Accessing event-specific information

Some lifecycle signals provide additional keyword arguments.

For example, a progress receiver can access the message and additional metadata:

```python
from django.dispatch import receiver
from djangospice.queue.signals import job_progressed


@receiver(job_progressed)
def handle_job_progress(sender, job, message="", **extra):
    print(job.identifier)
    print(message)
    print(extra)
```

A failure receiver can access the exception:

```python
from django.dispatch import receiver
from djangospice.queue.signals import job_failed


@receiver(job_failed)
def handle_job_failed(sender, job, exception, **kwargs):
    logger.error(
        "Job %s failed: %s",
        job.identifier,
        exception,
    )
```

A completion receiver can access the result:

```python
from django.dispatch import receiver
from djangospice.queue.signals import job_completed


@receiver(job_completed)
def handle_job_completed(sender, job, result=None, **kwargs):
    logger.info("Job %s completed.", job.identifier)
```

Lifecycle receivers are executed robustly. An exception in a receiver is logged and does not interrupt the job's execution.

Register signal receivers through your application's normal Django signal-registration mechanism.

## Synchronous and Background Execution

Djangospice supports both synchronous and background execution.

### Synchronous execution

A `Queueable` that does not implement `ShouldQueue` executes immediately when dispatched.

```python
from djangospice.queue import Queueable


class CalculateTotal(Queueable):

    def handle(self):
        return sum([100, 200, 300])
```

Dispatching the job executes its `handle()` method synchronously:

```python
handle = CalculateTotal().dispatch()

if handle.is_successful:
    print(handle.result)
```

This is useful for small tasks that should execute immediately while still using the queue system's job interface.

### Background execution

A `Job` automatically implements `ShouldQueue`.

```python
from djangospice.queue import Job


class GenerateLargeReport(Job):

    def handle(self):
        generate_report()
```

Dispatching this job schedules it for background execution:

```python
handle = GenerateLargeReport().dispatch()
```

The application can continue without waiting for the report to finish.

### Choosing the right approach

| Use case | Recommended approach |
|---|---|
| Small immediate operation | `Queueable` |
| Long-running task | `Job` |
| File imports and exports | `Job` |
| Sending bulk notifications | `Job` |
| Report generation | `Job` |
| Operations requiring progress tracking | `Job` |
| Work that should be retried | `Job` |

## Practical Example: Importing Students

The following example combines job creation, progress reporting, cancellation, and result handling.

```python
from djangospice.queue import Job


class ImportStudents(Job):

    name = "students.import"

    max_retries = 3
    retry_backoff = 60

    def __init__(self, file_path: str, user_id: str | None = None):
        super().__init__(user_id=user_id)

        self.file_path = file_path

    def handle(self):
        students = read_student_file(self.file_path)

        total = len(students)
        imported = 0
        skipped = 0

        for index, student_data in enumerate(students, start=1):

            self.check_cancelled()

            try:
                import_student(student_data)
                imported += 1

            except DuplicateStudent:
                skipped += 1

            self.progress(
                current=index,
                total=total,
                message=f"Importing student {index} of {total}",
                imported=imported,
                skipped=skipped,
            )

        return {
            "total": total,
            "imported": imported,
            "skipped": skipped,
        }
```

Dispatch the job:

```python
handle = ImportStudents(
    file_path="/tmp/students.csv",
    user_id=str(request.user.pk),
).dispatch()
```

Return the identifier to the client:

```python
return JsonResponse({
    "job_id": handle.id,
    "status": str(handle.status),
})
```

Your application can use the job identifier to associate the request with its execution and provide a monitoring experience.

Once execution completes, the result can be retrieved through the handle.

```python
if handle.is_successful:
    result = handle.result
```

This pattern is useful for imports, exports, bulk processing, and other operations that should not keep a web request waiting.

## Best Practices

### Keep jobs focused

Each job should perform a clearly defined operation. Split large workflows into smaller jobs when doing so makes them easier to maintain and monitor.

### Make jobs safe to retry

A job may execute more than once when retries are enabled. Use idempotency keys or application-level checks to avoid duplicate side effects.

### Report progress for long-running work

Use `progress()` for operations that involve multiple records or stages. Meaningful progress messages make monitoring interfaces easier to understand.

### Check for cancellation

Call `check_cancelled()` periodically in long-running jobs, particularly inside loops.

### Avoid waiting inside web requests

Do not use `wait()` for lengthy background jobs in ordinary request handling. Return the job identifier and let the client monitor execution.

### Handle failures explicitly

Configure `retry_on` and `max_retries` according to the nature of the operation. Not every exception should necessarily trigger another attempt.

### Pass serializable job data

Pass identifiers and simple data into jobs rather than relying on request objects, open files, database connections, or other transient resources. Retrieve the required application data inside `handle()`.

### Keep user association explicit

Pass `user_id` when job updates need to be associated with a particular user.

### Keep the worker running

A dispatched background job requires an available worker to execute it. In development, start `djangospice queue:work` in a separate terminal. In production, use the managed queue service so the worker can be monitored and restarted.

The Queue System provides a consistent interface for executing application tasks, whether they need to run immediately or in the background. By combining jobs, progress reporting, retries, cancellation, and execution tracking, Djangospice makes background processing a natural part of Django application development.