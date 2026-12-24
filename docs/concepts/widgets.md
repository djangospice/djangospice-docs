# Widgets

Djangospice Widgets provide a reusable way to build dynamic, server-rendered UI components in Django applications.

A widget represents an independent piece of application functionality that can be embedded in a page and updated dynamically. It can retrieve data, render a template, handle user interactions, and respond to frontend requests.

Widgets are useful for building:

- Dashboard statistics and charts.
- Searchable and filterable data lists.
- Recent activities and notifications.
- Interactive forms.
- Reports and summaries.

Widgets extend Django's existing development model. You continue using Django models, Python classes, and templates while Djangospice provides the widget functionality.

## Creating a widget

A widget is defined as a Python class extending `Widget`.

Register the class using the `@widget` decorator.

```python
from djangospice.widget import Widget, widget


@widget
class StudentStatistics(Widget):
    ...
```

Each widget should have a clear responsibility. For example, a student statistics widget should prepare and display student statistics rather than manage unrelated student administration functionality.

Widgets can be defined in application modules and organized according to the structure of your Django application.

## Configuring a widget

A widget can be configured through class attributes.

| Attribute | Purpose |
|---|---|
| `template_name` | Specifies the template used to render the widget. |
| `description` | Describes the widget. |
| `model` | Associates the widget with a Django model. |
| `login_required` | Requires an authenticated user. |
| `staff_required` | Restricts access to staff users. |
| `lazy` | Enables lazy-loading configuration. |
| `refreshable` | Configures the widget as refreshable. |
| `refresh_interval` | Specifies the widget's refresh interval configuration. |
| `cache_timeout` | Configures widget caching. |
| `priority` | Sets widget priority. |
| `object_parameter` | Request parameter used to identify a single model object. |
| `objects_parameter` | Request parameter used to identify multiple model objects. |

Example:

```python
@widget
class StudentStatistics(Widget):
    description = "Student statistics"

    template_name = get_template_name(
        "widgets/student_statistics.html",
        namespace,
    )

    model = Student

    login_required = True
    staff_required = True
```

### Template organization

Keep widget templates within the Django application's template directory.

For example:

```text
apps/
└── students/
    ├── widgets/
    │   └── statistics.py
    └── templates/
        └── students/
            └── widgets/
                └── student_statistics.html
```

Resolve the template using the application's namespace:

```python
template_name = get_template_name(
    "widgets/student_statistics.html",
    namespace,
)
```

This keeps widget templates organized alongside the application that owns them.

## Rendering widgets in templates

Widgets can be embedded directly into Django templates using the `widget` template tag.

Use the registered widget identifier:

```django
<div>
    {% widget "org_setup.org_unit_structure" %}
</div>
```

The identifier follows this format:

```text
application_name.widget_name
```

For example:

```django
{% widget "org_setup.org_unit_structure" %}
```

This renders the registered `org_unit_structure` widget from the `org_setup` application at that location in the template.

### Embedding multiple widgets

You can render multiple widgets within the same page.

```django
<div class="dashboard">
    <section>
        {% widget "org_setup.org_unit_structure" %}
    </section>

    <section>
        {% widget "students.student_statistics" %}
    </section>

    <section>
        {% widget "finance.payment_summary" %}
    </section>
</div>
```

Each widget maintains its own rendering and data-preparation responsibilities.

### Using widgets in application layouts

Widgets can be embedded in page templates, dashboard layouts, and other Django templates.

```django
{% extends "base.html" %}

{% block content %}
    <div class="container">
        <h1>Organization</h1>

        {% widget "org_setup.org_unit_structure" %}
    </div>
{% endblock %}
```

This allows application pages to be assembled from reusable widgets instead of duplicating presentation and data-preparation logic.

## Preparing widget data

Widgets prepare the data required by their templates.

Override `get_context_data()` to add application-specific data to the widget context.

```python
@widget
class StudentStatistics(Widget):
    template_name = get_template_name(
        "widgets/student_statistics.html",
        namespace,
    )

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)

        context["total_students"] = Student.objects.count()
        context["active_students"] = Student.objects.filter(
            is_active=True,
        ).count()

        return context
```

The template can now display the supplied information:

```django
<div class="student-statistics">
    <div>
        <span>Total Students</span>
        <strong>{{ total_students }}</strong>
    </div>

    <div>
        <span>Active Students</span>
        <strong>{{ active_students }}</strong>
    </div>
</div>
```

Use `get_context_data()` whenever the widget needs to prepare data before rendering.

Always call `super().get_context_data(**kwargs)` so the standard widget context is preserved.

### Preparing complex data

A widget can call application services or other functions to prepare more complex data.

```python
@widget
class OrgUnitStructure(Widget):
    template_name = get_template_name(
        "widgets/org_structure.html",
        namespace,
    )

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)

        context["org_units"] = build_org_tree()

        return context
```

This approach keeps data preparation in Python while leaving presentation to the template.

## Working with Django models

Widgets can be associated with Django models through the `model` attribute.

```python
@widget
class StudentList(Widget):
    model = Student
```

When a model is configured, the widget can use its default queryset.

For customized data retrieval, override `get_queryset()`.

```python
@widget
class ActiveStudents(Widget):
    model = Student

    def get_queryset(self):
        return Student.objects.filter(
            is_active=True,
        )
```

You can then use the queryset when preparing the template context.

```python
def get_context_data(self, **kwargs):
    context = super().get_context_data(**kwargs)

    context["students"] = self.get_queryset()

    return context
```

### Retrieving a selected object

Widgets support retrieving an individual model object using a request parameter.

The default parameter is `selected_id`.

For example, a widget can retrieve the selected student:

```python
@widget
class StudentDetails(Widget):
    model = Student

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)

        context["student"] = self.get_object()

        return context
```

You can change the parameter name:

```python
class StudentDetails(Widget):
    model = Student
    object_parameter = "student_id"
```

### Retrieving multiple objects

Use `get_objects()` when a widget needs multiple selected records.

```python
@widget
class SelectedStudents(Widget):
    model = Student

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)

        context["students"] = self.get_objects()

        return context
```

The default parameter is `selected_ids`.

You can customize it:

```python
class SelectedStudents(Widget):
    model = Student
    objects_parameter = "student_ids"
```

These facilities are useful for widgets that display selected records or operate on multiple selected objects.

## Handling user input

Widgets can read request parameters using `get_value()` and `get_list()`.

Use `get_value()` for a single value:

```python
search = self.get_value("search")
```

Use `get_list()` for parameters containing multiple values:

```python
student_ids = self.get_list("student_ids")
```

### Example: Searchable student list

```python
@widget
class StudentSearch(Widget):
    model = Student

    def get_queryset(self):
        queryset = Student.objects.all()

        search = self.get_value("search")

        if search:
            queryset = queryset.filter(
                name__icontains=search,
            )

        return queryset

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)

        context["students"] = self.get_queryset()
        context["search"] = self.get_value("search") or ""

        return context
```

The template can provide a search form:

```django
<div>
    <form
        hx-get="{{ widget.url }}"
        hx-target="#student-results"
        hx-swap="innerHTML"
    >
        <input
            type="search"
            name="search"
            value="{{ search }}"
            placeholder="Search students"
        >

        <button type="submit">
            Search
        </button>
    </form>

    <div id="student-results">
        {% for student in students %}
            <div>{{ student.name }}</div>
        {% empty %}
            <p>No students found.</p>
        {% endfor %}
    </div>
</div>
```

The widget receives the search parameter, filters its queryset, and prepares the results for rendering.

## Handling widget interactions

Widgets can respond to HTTP requests through their method handlers.

The available handlers are:

- `get()`
- `post()`
- `put()`
- `patch()`
- `delete()`

The default GET handler renders the widget. The other handlers return HTTP 405 unless overridden.

### Example: Creating a record

```python
@widget
class StudentForm(Widget):

    def post(self):
        name = self.get_value("name")

        Student.objects.create(
            name=name,
        )

        return self.refresh()
```

The widget can handle a form submission and return its updated content.

### Example: Updating a record

```python
@widget
class StudentEditor(Widget):
    model = Student

    def post(self):
        student = self.get_object()

        if student is None:
            return Response.create(status=404)

        student.name = self.get_value("name")
        student.save()

        return self.refresh()
```

### Example: Deleting a record

```python
@widget
class StudentEditor(Widget):
    model = Student

    def delete(self):
        student = self.get_object()

        if student is None:
            return Response.create(status=404)

        student.delete()

        return self.refresh()
```

Use the appropriate HTTP method for each interaction and apply the necessary validation and authorization before changing application data.

For response customization, redirects, and HTMX navigation, refer to the Response documentation.

## Access control

Widgets can declare access requirements.

For example, an organizational administration widget may only be available to authenticated staff members.

```python
@widget
class OrgUnitStructure(Widget):
    login_required = True
    staff_required = True
```

Use `login_required` when a widget should only be available to authenticated users.

Use `staff_required` when access should be restricted to staff users.

These settings are particularly useful for administrative dashboards, management interfaces, and internal application components.

## Lazy-loaded widgets

Widgets support lazy loading, allowing their content to be requested separately from the initial page rendering.

The `lazy` configuration defaults to `True`.

```python
@widget
class StudentStatistics(Widget):
    lazy = True
```

Lazy loading is useful when:

- A page contains several independent widgets.
- A widget performs expensive data retrieval.
- Some dashboard sections are not immediately needed.
- Different sections need to load independently.

Widgets can also provide skeleton components to represent their loading state.

### Providing a skeleton

Override `get_skeleton()` and return a component instance.

```python
@widget
class StudentStatistics(Widget):

    def get_skeleton(self):
        return StudentStatisticsSkeleton()
```

A skeleton component should represent the approximate structure of the widget while its actual content is being loaded.

For example, a statistics widget might use a skeleton containing placeholder cards, while a table widget might use placeholder rows.

Widgets without a custom skeleton return `None` by default.

## Refreshable widgets

Some widgets display information that changes while a user is working with the application.

Examples include:

- Dashboard statistics.
- Approval queues.
- Recent activities.
- Job progress.
- Notification counts.

Widgets support refresh configuration:

```python
@widget
class ApprovalQueue(Widget):
    refreshable = True
    refresh_interval = 60
```

A widget can also return its rendered content again after an operation:

```python
def post(self):
    # Process the submitted operation.
    ...

    return self.refresh()
```

Use refreshable widgets when displayed information needs to be updated without requiring a full page navigation.

## Caching widgets

Widgets can be configured with a cache timeout.

```python
@widget
class StudentStatistics(Widget):
    cache_timeout = 300
```

Caching is useful for widgets that display expensive or frequently requested data that does not need to be recalculated on every request.

For example, a dashboard statistics widget may calculate totals across large datasets. Caching can reduce repeated database work.

When widget output depends on user identity, filters, selections, or other state, ensure the cache identity accounts for those differences.

Do not cache user-specific or permission-sensitive information under a shared cache identity.

## Navigation from widgets

Widgets can return navigation responses after an interaction.

### Redirecting

Use `redirect_to()` when an operation should redirect the user.

```python
def post(self):
    # Process operation.
    ...

    return self.redirect_to("/students/")
```

### Navigating within the application

Use `navigate_to()` for HTMX client-side navigation.

```python
def post(self):
    # Process operation.
    ...

    return self.navigate_to("/students/")
```

You can also specify the navigation target and swap behavior:

```python
return self.navigate_to(
    "/students/",
    target="#main-content",
    swap="innerHTML",
    select="#main-content",
)
```

This is useful when a widget interaction should navigate the application's main content area.

## Practical example: Organizational structure

The following example demonstrates a complete widget definition using several common widget features.

```python
@widget
class OrgUnitStructure(Widget):
    template_name = get_template_name(
        "widgets/org_structure.html",
        namespace,
    )

    login_required = True
    staff_required = True

    def get_skeleton(self):
        return OrgStructureSkeleton()

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)

        context["org_units"] = build_org_tree()

        return context
```

The widget can be embedded in a Django template:

```django
<div>
    {% widget "org_setup.org_unit_structure" %}
</div>
```

A simplified widget template might look like:

```django
<div class="org-unit-structure">
    {% for unit in org_units %}
        <div class="org-unit">
            {{ unit.name }}
        </div>
    {% endfor %}
</div>
```

This example demonstrates the complete usage pattern:

1. Define and register the widget.
2. Configure its template.
3. Specify access requirements.
4. Provide a skeleton component.
5. Prepare the organizational data.
6. Render the widget in a Django template.

The widget is responsible for preparing the organizational data, while the template handles its presentation.

## Organizing widgets in an application

As an application grows, organize widgets by responsibility.

For example:

```text
apps/
└── organization/
    ├── models/
    ├── services/
    │   └── structure.py
    ├── widgets/
    │   ├── __init__.py
    │   ├── org_unit_structure.py
    │   ├── org_unit_statistics.py
    │   └── org_unit_search.py
    └── templates/
        └── organization/
            └── widgets/
                ├── org_structure.html
                ├── org_statistics.html
                └── org_search.html
```

Each widget should have a clear responsibility.

| Widget | Responsibility |
|---|---|
| `OrgUnitStructure` | Displays the organizational hierarchy. |
| `OrgUnitStatistics` | Displays organizational statistics. |
| `OrgUnitSearch` | Searches organizational units. |

This organization makes widgets easier to maintain and reuse across application pages.

## Best practices

1. **Keep widgets focused.** Each widget should represent a specific UI responsibility.
2. **Use application services.** Delegate complex business logic and data preparation to appropriate application services.
3. **Use templates for presentation.** Keep HTML and presentation concerns out of Python code.
4. **Preserve the parent context.** Call `super().get_context_data(**kwargs)` before adding custom values.
5. **Protect sensitive operations.** Apply appropriate authorization and validation before modifying data.
6. **Use skeletons where appropriate.** Provide meaningful loading placeholders for widgets that load asynchronously.
7. **Use caching carefully.** Ensure cached output respects user identity and relevant application state.
8. **Use refresh behavior appropriately.** Refresh a widget when its displayed data changes instead of unnecessarily reloading the entire page.

## Summary

Djangospice Widgets provide a straightforward way to build reusable, interactive application components using Django and Djangospice.

Developers can define and register widgets, embed them in Django templates using `widget`, associate them with models, prepare their context, handle user interactions, and configure access requirements, skeletons, lazy loading, refresh behavior, and caching.

The result is a modular frontend architecture in which individual application sections can be developed and maintained independently without requiring a complex JavaScript framework.