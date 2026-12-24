# Responses

Djangospice provides an extended HTTP response interface built on Django's native `HttpResponse`.

It retains Django's request-response model while introducing a fluent API for configuring response content, rendering templates, managing navigation, and coordinating frontend interactions.

The response system is designed to work naturally with Django templates, HTMX, and SpiceJs without requiring developers to construct HTMX response headers manually.

Features include:

- Standard HTTP responses.
- Template-based responses.
- Response content and context management.
- Redirects and client-side navigation.
- SPA-style navigation with HTMX.
- Browser history management.
- Response targeting and swap strategies.
- Frontend event triggering.
- Client-side alerts.
- Custom response headers.
- File downloads and streaming responses.

## Creating responses

The `response()` shortcut provides a convenient way to create an HTTP response.

```python
def index(request):
    return response("Hello, World!")
```

The shortcut accepts the following arguments:

| Argument | Description | Default |
|---|---|---|
| `content` | Response content, as text or bytes. | `b""` |
| `status` | HTTP status code. | `200` |
| `content_type` | Response content type. | `text/html; charset=utf-8` |
| `template` | Optional template to render. | `None` |
| `context` | Template rendering context. | `None` |
| `htmx` | Optional internal HTMX configuration. | `None` |

### Custom status codes

```python
def create_student(request):
    student = Student.objects.create(
        name=request.POST["name"],
    )

    return response(
        "Student created successfully.",
        status=201,
    )
```

### Custom content types

```python
def plain_text(request):
    return response(
        "Operation completed.",
        content_type="text/plain",
    )
```

For JSON responses, use Django's `JsonResponse` or an appropriate JSON serialization mechanism.

## The Response class

The `Response` class extends Django's `HttpResponse` and provides additional configuration methods.

```python
return Response("Operation completed.")
```

It supports both direct content and template-based responses.

### Creating an empty response

Use `create()` to create an empty response.

```python
response = Response.create()
```

You can specify the HTTP status:

```python
response = Response.create(status=201)
```

### Creating a response from content

Use `from_content()` to create a response with content and optional HTTP headers.

```python
response = Response.from_content(
    "Operation completed.",
    status=200,
)
```

You can also specify additional headers:

```python
response = Response.from_content(
    "Operation completed.",
    **{
        "X-Application-Status": "completed",
    },
)
```

### Creating a response from a template

Use `from_template()` to create and render a response from a Django template.

```python
return Response.from_template(
    "students/index.html",
    {
        "students": Student.objects.all(),
    },
)
```

You can also provide additional context values as keyword arguments:

```python
return Response.from_template(
    "students/index.html",
    title="Student Management",
    students=Student.objects.all(),
)
```

The `context` dictionary and additional keyword arguments are combined before rendering.

You can specify a response status:

```python
return Response.from_template(
    "students/index.html",
    {"students": students},
    status=200,
)
```

## Managing response content

The Response class provides fluent methods for changing response content.

### Setting content

Use `set_content()` to replace the response content.

```python
response = (
    Response()
    .set_content("Operation completed.")
)
```

### Returning plain text

Use `text()` to set plain-text content.

```python
return (
    Response()
    .text("Operation completed.")
)
```

This also sets the content type to `text/plain; charset=utf-8`.

### Returning HTML

Use `html()` to set HTML content.

```python
return (
    Response()
    .html("<h1>Welcome</h1>")
)
```

This sets the content type to `text/html; charset=utf-8`.

### Setting the response status

Use `status()` to change the HTTP status code.

```python
return (
    Response()
    .status(201)
    .text("Student created.")
)
```

### Setting HTTP headers

Use `header()` to add or replace a response header.

```python
return (
    Response()
    .header("X-Application", "Djangospice")
    .text("Operation completed.")
)
```

## Managing template context

A response can maintain template context independently of rendering.

Use `set()` to assign an individual context value.

```python
response = Response()

response.set("title", "Student Management")
response.set("students", Student.objects.all())
```

Use `update()` to add multiple context values.

```python
response.update(
    students=Student.objects.all(),
    total=Student.objects.count(),
)
```

These methods are chainable:

```python
response = (
    Response()
    .set("title", "Student Management")
    .update(
        students=Student.objects.all(),
        total=Student.objects.count(),
    )
)
```

### Rendering a template

Use `render()` to render a template into the response content.

```python
return (
    Response()
    .set("title", "Student Management")
    .render("students/index.html")
)
```

You can also provide context directly to `render()`:

```python
return Response().render(
    "students/index.html",
    {
        "students": Student.objects.all(),
    },
)
```

If the response already has context, the supplied values are added to it.

## Redirects and navigation

Djangospice provides two approaches to navigation:

- Redirecting the browser to another URL.
- Performing HTMX client-side navigation.

### Redirecting

Use `redirect_to()` to create a client-side redirect response.

```python
return Response.redirect_to("/dashboard/")
```

The default response status is `302`. You can specify another status:

```python
return Response.redirect_to(
    "/dashboard/",
    status=303,
)
```

You can also configure a redirect on an existing response using `redirect()`:

```python
return (
    Response()
    .redirect("/dashboard/")
)
```

Use redirects when an operation should send the browser to another URL.

### Client-side navigation

Use `navigate_to()` to create an HTMX navigation response.

```python
return Response.navigate_to("/dashboard/")
```

The method accepts:

| Argument | Description |
|---|---|
| `to` | Destination URL. |
| `status` | HTTP response status. Defaults to `200`. |
| `target` | Element receiving the response. |
| `swap` | Content replacement strategy. |
| `select` | Element selected from the returned response. |

For example:

```python
return Response.navigate_to(
    "/students/",
    target="#spice-app",
    swap="innerHTML",
    select="#spice-app",
)
```

You can also configure navigation on an existing response using `navigate()`:

```python
return (
    Response()
    .navigate(
        "/students/",
        target="#spice-app",
        swap="innerHTML",
        select="#spice-app",
    )
)
```

### Using the navigation shortcut

Djangospice also provides `navigate_to()` as a response shortcut.

```python
def dashboard(request):
    return navigate_to("/dashboard/")
```

The shortcut uses these defaults:

| Argument | Default |
|---|---|
| `target` | `"spice-app"` |
| `select` | `"spice-app"` |
| `swap` | `"innerHTML"` |

You can override them:

```python
def show_student(request, student_id):
    return navigate_to(
        f"/students/{student_id}/",
        target="#main-content",
        select="#main-content",
        swap="innerHTML",
    )
```

The distinction is important: the `Response.navigate_to()` class method defaults its navigation options to `None`, whereas the standalone shortcut supplies the shared `spice-app` defaults.

## Configuring HTMX behavior

The Response class provides methods for controlling how HTMX handles the response.

These methods can be chained directly on a response. There is no need to create or manipulate HTMX header objects.

### Setting the response target

Use `target()` to change the element that receives the response.

```python
return (
    Response.from_template(
        "students/partials/table.html",
        {"students": Student.objects.all()},
    )
    .target("#student-results")
)
```

This is useful when the response needs to update an element other than the original HTMX target.

### Setting the swap strategy

Use `swap()` to change how HTMX inserts the response content.

```python
return (
    Response.from_template(
        "students/partials/table.html",
        {"students": Student.objects.all()},
    )
    .swap("outerHTML")
)
```

Common HTMX swap strategies include:

| Strategy | Behavior |
|---|---|
| `innerHTML` | Replace the target's inner HTML. |
| `outerHTML` | Replace the target element itself. |
| `beforebegin` | Insert before the target. |
| `afterbegin` | Insert inside the target, before its first child. |
| `beforeend` | Insert inside the target, after its last child. |
| `afterend` | Insert after the target. |
| `delete` | Delete the target. |
| `none` | Do not swap the response content. |

### Selecting response content

Use `focus()` to configure which part of the response is selected.

```python
return (
    Response.from_template(
        "students/index.html",
        {"students": students},
    )
    .focus("#student-results")
)
```

This configures response selection through HTMX. Despite the method name, it does not set browser keyboard focus.

### Refreshing the browser

Use `refresh()` when the browser should perform a full page refresh.

```python
return (
    Response()
    .refresh()
)
```

You can disable the refresh configuration:

```python
return (
    Response()
    .refresh(False)
)
```

### Managing browser history

Use `push_url()` to configure the URL that HTMX pushes into browser history.

```python
return (
    Response.from_template("students/index.html")
    .push_url("/students/")
)
```

You can also disable URL pushing:

```python
return (
    Response()
    .push_url(False)
)
```

Use `replace_url()` to replace the current browser history URL instead.

```python
return (
    Response.from_template("students/detail.html")
    .replace_url("/students/123/")
)
```

Both methods accept a URL, a boolean, or `None`.

## Frontend events

The Response class provides methods for triggering frontend events.

These events allow Django views to notify the frontend when an operation has completed or when another component needs to react.

### Triggering an event

Use `trigger()` to trigger an event immediately.

```python
def create_student(request):
    student = Student.objects.create(
        name=request.POST["name"],
    )

    return (
        Response("Student created successfully.")
        .trigger(
            "studentCreated",
            student_id=str(student.pk),
        )
    )
```

The keyword arguments become the event payload.

A frontend listener can receive the event:

```javascript
document.body.addEventListener("studentCreated", (event) => {
    console.log(event.detail.student_id);
});
```

### Triggering an event after swapping

Use `after_swap()` when an event should be triggered after HTMX swaps the response content into the DOM.

```python
return (
    Response.from_template(
        "students/partials/table.html",
        {"students": Student.objects.all()},
    )
    .after_swap("studentTableUpdated")
)
```

You can also pass event data:

```python
return (
    Response.from_template("students/partials/table.html")
    .after_swap(
        "studentTableUpdated",
        total=Student.objects.count(),
    )
)
```

### Triggering an event after settling

Use `after_settle()` when an event should be triggered after the HTMX settle phase.

```python
return (
    Response.from_template("students/partials/form.html")
    .after_settle("studentFormReady")
)
```

You can pass additional event data:

```python
return (
    Response.from_template("students/partials/form.html")
    .after_settle(
        "studentFormReady",
        form="student",
    )
)
```

### Combining events

You can configure multiple events on the same response.

```python
return (
    Response.from_template("students/partials/table.html")
    .trigger("studentUpdated", student_id=str(student.pk))
    .after_swap("refreshStudentSummary")
    .after_settle("studentTableReady")
)
```

This allows the backend to coordinate frontend behavior at different stages of an HTMX request.

## Client-side alerts

Djangospice provides convenient methods for triggering frontend alerts.

The available methods are:

| Method | Alert type |
|---|---|
| `success()` | Success |
| `error()` | Error |
| `warning()` | Warning |
| `info()` | Information |
| `alert()` | Custom alert type |

### Success message

```python
return (
    Response()
    .success("Student saved successfully.")
)
```

### Error message

```python
return (
    Response()
    .error("Unable to save student.")
)
```

### Warning message

```python
return (
    Response()
    .warning("Some required information is missing.")
)
```

### Informational message

```python
return (
    Response()
    .info("Your changes are being processed.")
)
```

### Custom alert

Use `alert()` when you need to specify the message and alert type directly.

```python
return (
    Response()
    .alert(
        "Student registration completed.",
        type="success",
    )
)
```

These methods trigger the frontend event `show-alert` with the supplied message and type.

The frontend must have a listener for `show-alert` to display the alert.

## Custom HTMX headers

For advanced integrations, the Response class provides `htmx_header()`.

```python
return (
    Response()
    .htmx_header("X-Custom-HTMX-Header", "completed")
)
```

This allows additional HTMX response headers to be configured without directly accessing the internal header implementation.

For ordinary application development, prefer the dedicated methods such as `target()`, `swap()`, `navigate()`, and `trigger()`.

## File downloads

Use `Response.download()` to return a downloadable file.

```python
return Response.download(
    file=report_file,
)
```

You can specify the download filename:

```python
return Response.download(
    file=report_file,
    filename="student-report.pdf",
)
```

You can also specify the content type:

```python
return Response.download(
    file=report_file,
    filename="student-report.pdf",
    content_type="application/pdf",
)
```

This is useful for reports, generated documents, and application exports.

## Streaming responses

Use `Response.stream()` to return streaming content.

```python
def export_students(request):
    def generate():
        yield "Student ID,Name\n"

        for student in Student.objects.iterator():
            yield f"{student.pk},{student.name}\n"

    return Response.stream(
        streaming_content=generate(),
        content_type="text/csv",
    )
```

### Streaming as an attachment

Use `as_attachment=True` when the response should be downloaded as a file.

```python
return Response.stream(
    streaming_content=generate(),
    content_type="text/csv",
    filename="students.csv",
    as_attachment=True,
)
```

You can also provide additional response headers:

```python
return Response.stream(
    streaming_content=generate(),
    content_type="text/csv",
    filename="students.csv",
    as_attachment=True,
    headers={
        "X-Export-Type": "students",
    },
)
```

Streaming is useful when generating large exports because content can be yielded incrementally instead of being assembled into one large response body.

## Complete examples

### Creating a record and refreshing a table

```python
def create_student(request):
    student = Student.objects.create(
        name=request.POST["name"],
    )

    return (
        Response.from_template(
            "students/partials/table.html",
            {
                "students": Student.objects.all(),
            },
        )
        .target("#student-results")
        .swap("innerHTML")
        .trigger(
            "studentCreated",
            student_id=str(student.pk),
        )
        .success("Student created successfully.")
    )
```

This response:

1. Renders the updated student table.
2. Targets the student results element.
3. Replaces its inner HTML.
4. Triggers a `studentCreated` event.
5. Triggers a success alert.

### Updating a record and refreshing browser history

```python
def show_student(request, student_id):
    student = Student.objects.get(pk=student_id)

    return (
        Response.from_template(
            "students/detail.html",
            {"student": student},
        )
        .push_url(f"/students/{student.pk}/")
    )
```

### Navigating after an operation

```python
def complete_registration(request):
    # Complete registration.
    ...

    return (
        Response()
        .success("Registration completed.")
        .navigate("/account/")
    )
```

### Updating a component and notifying another component

```python
def update_student(request, student_id):
    student = Student.objects.get(pk=student_id)

    student.name = request.POST["name"]
    student.save()

    return (
        Response.from_template(
            "students/partials/form.html",
            {"student": student},
        )
        .target("#student-form")
        .swap("outerHTML")
        .trigger(
            "studentUpdated",
            student_id=str(student.pk),
        )
        .after_swap("refreshStudentSummary")
        .success("Student updated successfully.")
    )
```

## Recommended practices

### Use the response shortcut for simple responses

Use `response()` when you only need to return content or render a template.

### Use Response for fluent configuration

Use the `Response` class when you need to configure response status, content, templates, navigation, events, or alerts.

### Prefer dedicated HTMX methods

Use the public Response methods rather than manually constructing HTMX headers.

### Keep HTML in templates

Use Django templates for complete pages and reusable HTML fragments.

### Use events for frontend coordination

Trigger application events when other frontend components need to react to backend operations.

### Choose navigation deliberately

Use `redirect_to()` for client-side redirects and `navigate_to()` for HTMX navigation with the configured application container.

### Use streaming for large exports

Avoid assembling large files entirely in memory when the streaming interface is appropriate.

---

## Summary

Djangospice Response provides a unified interface for managing HTTP responses in Django applications.

It combines Django's response model with fluent content configuration, template rendering, HTMX navigation, browser history management, frontend events, alerts, downloads, and streaming.

Developers work with the public `Response` API while Djangospice handles the underlying HTMX response-header integration.