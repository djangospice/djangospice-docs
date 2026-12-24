# Task Scheduling

Djangospice provides a task scheduling system for running application tasks automatically at defined intervals or times.

You can use scheduling to automate recurring operations such as:

- Generating daily, weekly, or monthly reports.
- Sending reminders and notifications.
- Processing pending records.
- Synchronizing data with external systems.
- Cleaning up expired or obsolete records.
- Running periodic maintenance operations.
- Executing Django management commands.
- Running custom Python functions.

The scheduler integrates with the Djangospice queue system. It allows you to define when work should run independently of how that work is executed.

This guide covers how to define, configure, organize, and operate scheduled tasks in a Djangospice application.

## How Scheduling Works

Scheduling involves three separate processes:

| Process | Command | Responsibility |
|---|---|---|
| Schedule publisher | `djangospice schedule:beat` | Runs Celery Beat, which periodically triggers the publishing of due schedules. |
| Schedule worker | `djangospice schedule:work` | Consumes and executes tasks published to the `schedule` queue. |
| General queue worker | `djangospice queue:work` | Consumes and executes ordinary background jobs from the general queue. |

The overall workflow is:

1. Define scheduled tasks in your application.
2. Djangospice discovers the application's schedule definitions.
3. Celery Beat periodically triggers schedule publishing.
4. Due schedules are published to the dedicated `schedule` queue.
5. The schedule worker consumes and executes the published tasks.

The general queue remains separate. Background jobs dispatched directly by your application are handled by `queue:work`.

**Important:** Starting Celery Beat does not replace the schedule worker. Both processes must be running for scheduled tasks to be published and executed.

## Where to Define Schedules

Define schedules in a file named `schedule.py` inside the Django application that owns the scheduled functionality.

For example:

```text
project/
├── apps/
│   ├── students/
│   │   ├── __init__.py
│   │   ├── models.py
│   │   ├── jobs.py
│   │   └── schedule.py
│   │
│   ├── reports/
│   │   ├── __init__.py
│   │   ├── jobs.py
│   │   └── schedule.py
│   │
│   └── users/
│       ├── __init__.py
│       └── models.py
│
└── manage.py
```

Each application can have its own `schedule.py` file.

This keeps scheduling definitions close to the application functionality they belong to.

### The register function

Every scheduling module must expose a function named `register` that accepts a schedule object.

```python
# apps/students/schedule.py

def register(schedule):
    ...
```

Use the supplied `schedule` object to define the application's scheduled tasks.

Djangospice discovers these modules automatically. You do not need to manually import every application's `schedule.py` file or register each task individually.

### Example: Student application

```python
# apps/students/schedule.py

from .jobs import (
    ProcessStudentRecords,
    GenerateAttendanceReports,
)


def register(schedule):

    schedule.job(ProcessStudentRecords) \
        .daily() \
        .name("Process student records")

    schedule.job(GenerateAttendanceReports) \
        .weekly() \
        .name("Generate attendance reports")
```

### Example: Reports application

```python
# apps/reports/schedule.py

from .jobs import (
    GenerateDailyReports,
    GenerateMonthlyReports,
)


def register(schedule):

    schedule.job(GenerateDailyReports) \
        .daily() \
        .name("Generate daily reports")

    schedule.job(GenerateMonthlyReports) \
        .monthly() \
        .name("Generate monthly reports")
```

Each application manages its own schedules, while Djangospice handles discovery and registration.

## Scheduling Background Jobs

The recommended approach for application work is to define a Djangospice job and register it with the scheduler.

A job encapsulates the work to be performed. The schedule determines when that job should run.

### Step 1: Create a job

Define the job in your application's `jobs.py` file.

```python
# apps/reports/jobs.py

from djangospice.queue import Job


class GenerateDailyReports(Job):

    def handle(self):
        # Generate the required reports.
        ...
```

A `Job` is a queueable background task. It is suitable for work that should execute outside the normal HTTP request.

### Step 2: Register the job

In the application's `schedule.py` file:

```python
# apps/reports/schedule.py

from .jobs import GenerateDailyReports


def register(schedule):

    schedule.job(GenerateDailyReports) \
        .daily() \
        .name("Generate daily reports") \
        .description("Generates the daily institutional reports.")
```

Djangospice discovers the definition and makes it available to the scheduler.

### Step 3: Start the scheduler processes

Run the Celery Beat process and the schedule worker:

```bash
djangospice schedule:beat
djangospice schedule:work
```

When the schedule becomes due, it is published to the `schedule` queue and executed by the schedule worker.

### Scheduling multiple jobs

You can register as many scheduled jobs as necessary in one application.

```python
def register(schedule):

    schedule.job(ProcessStudentRecords) \
        .daily() \
        .name("Process student records")

    schedule.job(GenerateAttendanceReports) \
        .weekly() \
        .name("Generate attendance reports")

    schedule.job(ArchiveOldRecords) \
        .monthly() \
        .name("Archive old records")

    schedule.job(SynchronizeExternalData) \
        .hourly() \
        .name("Synchronize external data")
```

Each task has its own schedule configuration.

## Scheduling Django Management Commands

Use `command()` when you want to execute an existing Django management command on a recurring basis.

This is useful when an operation is already implemented as a management command and does not need to be rewritten as a job.

For example, to schedule Django's session cleanup command:

```python
# apps/core/schedule.py

def register(schedule):

    schedule.command("clearsessions") \
        .daily() \
        .name("Clear expired sessions")
```

You can also schedule commands belonging to your own applications:

```python
def register(schedule):

    schedule.command("rebuild_search_index") \
        .daily() \
        .name("Rebuild search index")
```

The command must be available to Django's management command system.

Use `command()` for existing management commands. Use `job()` when you want to implement the scheduled operation as a Djangospice background job.

## Scheduling Python Functions

Use `call()` to schedule a Python callable.

This is useful for small operations that do not require a dedicated job class or management command.

### Using a function

```python
# apps/reports/tasks.py

def refresh_statistics():
    # Refresh application statistics.
    ...
```

Register it in `schedule.py`:

```python
# apps/reports/schedule.py

from .tasks import refresh_statistics


def register(schedule):

    schedule.call(refresh_statistics) \
        .daily() \
        .name("Refresh statistics")
```

### Using a dotted import path

You can also provide the callable as a dotted import path:

```python
def register(schedule):

    schedule.call("apps.reports.tasks.refresh_statistics") \
        .daily() \
        .name("Refresh statistics")
```

The callable must be importable by the application when the scheduled task executes.

### Choosing between job, command, and call

| Method | Use it when |
|---|---|
| `job()` | The operation is implemented as a Djangospice background job. |
| `command()` | The operation already exists as a Django management command. |
| `call()` | The operation is implemented as a Python callable. |

For substantial application operations, prefer `job()` because it gives you the structure and capabilities of the Djangospice job system.

## Configuring Schedule Frequency

Every scheduled task needs a frequency configuration.

Djangospice provides predefined frequency methods for common recurring operations.

| Frequency | Typical use |
|---|---|
| `every_minute()` | Frequent lightweight processing. |
| `hourly()` | Periodic synchronization and monitoring. |
| `daily()` | Daily reports and reminders. |
| `weekly()` | Weekly summaries and maintenance. |
| `monthly()` | Monthly reports and billing operations. |
| `quarterly()` | Quarterly reporting and reviews. |
| `yearly()` | Annual processing and reporting. |

For example:

```python
def register(schedule):

    schedule.job(SendReminders) \
        .daily()

    schedule.job(SynchronizeRecords) \
        .hourly()

    schedule.job(GenerateWeeklyReport) \
        .weekly()

    schedule.job(GenerateMonthlyReport) \
        .monthly()
```

Use the frequency that matches the actual business requirement.

### Custom execution times

When a task needs to run at a particular time, use the appropriate time-specific scheduling method.

For example, a daily report may need to run in the early morning rather than at an arbitrary point during the day.

```python
def register(schedule):

    schedule.job(GenerateDailyReports) \
        .daily_at("06:00") \
        .name("Generate morning reports")
```

Use the time-specific methods supported by the scheduling API to configure the required execution time.

### Cron expressions

For more advanced recurring patterns, use cron-based scheduling.

Cron expressions are useful when a schedule cannot be expressed conveniently through the predefined frequency methods.

Examples of common cron patterns:

| Requirement | Cron expression |
|---|---|
| Every minute | `* * * * *` |
| Every hour | `0 * * * *` |
| Every day at midnight | `0 0 * * *` |
| Every day at 06:00 | `0 6 * * *` |
| Every Monday at 08:00 | `0 8 * * 1` |
| First day of every month at midnight | `0 0 1 * *` |

Use the cron configuration method provided by `ScheduledTask` to apply a custom expression.

Choose either a predefined frequency or a custom cron expression according to the scheduling requirement.

## Configuring Days and Calendar Restrictions

Some tasks should only run on particular days.

Djangospice supports calendar-related schedule configuration, including weekday and weekend restrictions.

For example, a task that should only run during the working week can be configured using the weekday-related scheduling methods.

```python
def register(schedule):

    schedule.job(ProcessWorkingDayReports) \
        .daily() \
        .weekdays()
```

Similarly, use the weekend-related configuration when a task should run on weekends.

Calendar restrictions are useful for:

- Institutional working-day operations.
- Business-day reporting.
- Weekend maintenance.
- Periodic administrative processing.

Use the appropriate calendar configuration methods together with the task's frequency.

## Configuring Timezones

A scheduled task may need to follow the local time of an institution, organization, or application rather than the server's timezone.

Use the task's `timezone()` configuration method to specify the timezone.

For example:

```python
def register(schedule):

    schedule.job(GenerateDailyReports) \
        .daily() \
        .timezone("Africa/Blantyre") \
        .name("Generate daily reports")
```

Timezone configuration is particularly important when:

- The application serves users in different regions.
- Reports must be generated according to institutional local time.
- Scheduled operations are tied to business opening or closing times.
- The server runs in a different timezone from the application.

Use valid timezone identifiers supported by the application's timezone environment.

## Naming and Describing Scheduled Tasks

Give scheduled tasks meaningful names and descriptions.

This makes schedules easier to identify when reviewing application configuration and diagnosing operational problems.

Use `name()` to specify a task name and `description()` to explain its purpose.

```python
def register(schedule):

    schedule.job(GenerateMonthlyReports) \
        .monthly() \
        .name("Monthly reports") \
        .description(
            "Generates the monthly reports for all active departments."
        )
```

Choose names that describe the business operation rather than the implementation class.

For example, `Monthly reports` is more meaningful to an administrator than `GenerateMonthlyReports`.

## Conditional Scheduling

Sometimes a task should only execute when a particular application condition is satisfied.

Djangospice provides `when()` and `skip()` for this purpose.

### Using when()

Use `when()` to specify a condition that must be satisfied before a task is eligible for execution.

```python
def should_generate_reports():
    # Return whether reports should be generated.
    ...


def register(schedule):

    schedule.job(GenerateReports) \
        .daily() \
        .when(should_generate_reports)
```

The condition allows application rules to determine whether the task should proceed.

### Using skip()

Use `skip()` to specify a condition under which the task should be skipped.

```python
def is_maintenance_period():
    # Return whether the application is in a maintenance period.
    ...


def register(schedule):

    schedule.job(SynchronizeRecords) \
        .hourly() \
        .skip(is_maintenance_period)
```

This is useful when a task should normally execute but must be excluded under certain conditions.

### Practical uses

Conditional scheduling is useful for:

- Preventing report generation when there is no reporting data.
- Skipping synchronization during maintenance.
- Restricting processing to active institutional periods.
- Avoiding operations when required application conditions are not met.

Keep conditions focused on application business rules.

## Configuring Queues and Priority

Scheduled tasks are published to the dedicated `schedule` queue for execution by `schedule:work`.

You can also configure task queue and priority options through the scheduling API.

### Configuring a queue

Use `on_queue()` to specify the queue configuration for a task.

```python
def register(schedule):

    schedule.job(GenerateReports) \
        .daily() \
        .on_queue("reports")
```

### Configuring priority

Use `with_priority()` to configure the task's execution priority.

```python
def register(schedule):

    schedule.job(ProcessImportantRecords) \
        .daily() \
        .with_priority(5)
```

You can combine queue and priority configuration:

```python
def register(schedule):

    schedule.job(GenerateReports) \
        .daily() \
        .on_queue("reports") \
        .with_priority(5)
```

Use these options to express the execution requirements of your scheduled work.

The schedule worker and general queue worker remain separate processes.

## Passing Custom Payloads

Use `with_payload()` to attach custom data to a scheduled task.

Payloads are useful when the scheduled operation needs additional configuration.

For example:

```python
def register(schedule):

    schedule.job(GenerateReports) \
        .daily() \
        .with_payload({
            "report_type": "daily",
            "include_archived": False,
        })
```

A payload can contain application-specific information required by the scheduled operation.

Keep payloads limited to the data needed by the task.

## Enabling and Disabling Schedules

You can configure a schedule to be enabled or disabled.

Use `enable()` to enable a schedule and `disable()` to disable it.

For example:

```python
def register(schedule):

    schedule.job(GenerateReports) \
        .daily() \
        .name("Daily reports") \
        .disable()
```

This allows you to keep a schedule definition in your application while disabling its execution.

You can enable it again through the corresponding configuration method:

```python
def register(schedule):

    schedule.job(GenerateReports) \
        .daily() \
        .name("Daily reports") \
        .enable()
```

This is useful when a scheduled operation should be temporarily excluded without removing its definition.

## Organizing Schedules by Application

Keep scheduled tasks in the application responsible for their functionality.

For example:

| Application | Typical scheduled operations |
|---|---|
| Students | Student record processing and attendance reports. |
| Finance | Billing, payment reconciliation, and financial reports. |
| Users | Account maintenance and notification reminders. |
| Reports | Daily, weekly, and monthly report generation. |
| Notifications | Scheduled reminders and notification delivery. |

A single application can define multiple schedules in its `schedule.py` module.

Djangospice automatically assigns discovered schedules to an application namespace.

You can also create a `Schedule` with an explicit namespace when defining schedules programmatically:

```python
schedule = Schedule(namespace="reports")
```

The default namespace is `default`.

## Complete Application Example

The following example demonstrates a practical scheduling setup for a reports application.

### Project structure

```text
apps/
└── reports/
    ├── __init__.py
    ├── jobs.py
    ├── tasks.py
    └── schedule.py
```

### Define the jobs

```python
# apps/reports/jobs.py

from djangospice.queue import Job


class GenerateDailyReports(Job):

    def handle(self):
        # Generate daily reports.
        ...


class GenerateMonthlyReports(Job):

    def handle(self):
        # Generate monthly reports.
        ...


class ArchiveOldReports(Job):

    def handle(self):
        # Archive reports that are no longer required.
        ...
```

### Define a callable

```python
# apps/reports/tasks.py

def refresh_report_statistics():
    # Refresh report statistics.
    ...
```

### Register the schedules

```python
# apps/reports/schedule.py

from .jobs import (
    GenerateDailyReports,
    GenerateMonthlyReports,
    ArchiveOldReports,
)

from .tasks import refresh_report_statistics


def register(schedule):

    # Generate reports every day.
    schedule.job(GenerateDailyReports) \
        .daily() \
        .name("Daily reports") \
        .description("Generates daily institutional reports.")

    # Generate monthly reports.
    schedule.job(GenerateMonthlyReports) \
        .monthly() \
        .name("Monthly reports")

    # Archive old reports.
    schedule.job(ArchiveOldReports) \
        .weekly() \
        .name("Archive old reports")

    # Refresh report statistics.
    schedule.call(refresh_report_statistics) \
        .daily() \
        .name("Refresh report statistics")
```

No manual discovery or registration is necessary. Djangospice discovers the application's `schedule.py` module and registers its definitions.

Once the scheduler processes are running, the configured tasks are evaluated and executed according to their schedules.

## Starting the Scheduler

The scheduler requires three independently running processes for scheduled and ordinary background work.

### Start Celery Beat

```bash
djangospice schedule:beat
```

This starts Celery Beat, which periodically triggers the schedule publishing process.

Keep it running so that due schedules continue to be published.

### Start the schedule worker

```bash
djangospice schedule:work
```

This worker consumes tasks from the dedicated `schedule` queue and executes them.

### Start the general queue worker

```bash
djangospice queue:work
```

This worker handles ordinary background jobs dispatched by the application.

### Development setup

During development, run each process in its own terminal.

**Terminal 1 — Django application**

```bash
python manage.py runserver
```

**Terminal 2 — General background jobs**

```bash
djangospice queue:work
```

**Terminal 3 — Scheduled task execution**

```bash
djangospice schedule:work
```

**Terminal 4 — Celery Beat**

```bash
djangospice schedule:beat
```

Ensure that the application's configured queue infrastructure, including Redis where required, is available before starting the workers.

### Production setup

In production, run the application server, queue worker, schedule worker, and Celery Beat as separate supervised processes.

| Process | Command |
|---|---|
| Django application server | Your configured application server command. |
| General queue worker | `djangospice queue:work` |
| Schedule worker | `djangospice schedule:work` |
| Celery Beat | `djangospice schedule:beat` |

Use a process supervisor or service manager to:

- Start the processes automatically.
- Restart processes when they exit unexpectedly.
- Monitor process health.
- Capture standard output and error logs.
- Manage application deployments and restarts.

Run only one active Celery Beat instance for a given scheduler configuration unless your deployment provides coordination to prevent duplicate publishing.

## Troubleshooting

### Scheduled tasks are not executing

Check the following:

1. Confirm that the application is installed in Django.
2. Confirm that its `schedule.py` module exists.
3. Confirm that the module exposes a callable `register(schedule)` function.
4. Confirm that the task has a valid frequency configuration.
5. Confirm that Celery Beat is running through `djangospice schedule:beat`.
6. Confirm that the schedule worker is running through `djangospice schedule:work`.
7. Check the application and worker logs for errors.

### Ordinary background jobs are not executing

Confirm that the general queue worker is running:

```bash
djangospice queue:work
```

The general queue worker does not replace the schedule worker.

### Scheduled tasks are published but not executed

Confirm that the schedule worker is running and that the queue infrastructure is available.

Remember that Celery Beat publishes scheduled work, while the schedule worker executes it.

### A schedule is not being discovered

Check the module location and registration function.

Correct:

```python
# apps/students/schedule.py

def register(schedule):
    ...
```

Incorrect:

```python
# apps/students/schedule.py

def configure(schedule):
    ...
```

The discovery system expects the function to be named `register`.

### A scheduled task fails

Inspect the relevant worker logs and check the task implementation.

For jobs, verify that the `handle()` method executes correctly and that all required application services and dependencies are available.

## Best Practices

- Define schedules in the application that owns the functionality.
- Use one `schedule.py` module per application.
- Keep the `register(schedule)` function focused on schedule definitions.
- Use jobs for substantial background operations.
- Use management commands when scheduling existing Django commands.
- Use callables for simple operations.
- Give every important schedule a meaningful name and description.
- Choose a frequency that reflects the actual business requirement.
- Configure the appropriate timezone for time-sensitive operations.
- Use conditions to express application-specific execution rules.
- Keep scheduled operations independent of HTTP requests.
- Keep Celery Beat running continuously.
- Run the schedule worker separately from the general queue worker.
- Supervise all worker processes in production.
- Avoid multiple uncoordinated Celery Beat instances.

## Quick Reference

### Defining scheduled tasks

| Method | Purpose |
|---|---|
| `schedule.job(target)` | Schedule a Djangospice job. |
| `schedule.command(command)` | Schedule a Django management command. |
| `schedule.call(callback)` | Schedule a Python callable. |

### Configuring tasks

| Method | Purpose |
|---|---|
| Frequency methods | Define when a task should run. |
| Cron configuration | Define a custom recurring pattern. |
| `timezone()` | Configure the task timezone. |
| `name()` | Set the task name. |
| `description()` | Describe the task. |
| `when()` | Define an execution condition. |
| `skip()` | Define a condition for skipping execution. |
| `on_queue()` | Configure the queue. |
| `with_priority()` | Configure execution priority. |
| `with_payload()` | Attach custom payload data. |
| `enable()` | Enable the schedule. |
| `disable()` | Disable the schedule. |

### Running the scheduler

```bash
# Start Celery Beat
djangospice schedule:beat

# Start the scheduled task worker
djangospice schedule:work

# Start the general background job worker
djangospice queue:work
```

Djangospice scheduling lets you define recurring application work directly within your Django applications, while keeping schedule publishing, scheduled execution, and ordinary background job processing independently managed.