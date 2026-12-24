# Live Components

Djangospice Live Components bring server-driven interactivity to Django applications. They let you build interactive interfaces using Python components, Django forms, and HTML templates, without having to build a separate frontend application or manually manage every browser interaction.

A Live Component combines:

- A Python component that defines its state and behavior.
- Typed properties for declaring and managing component state.
- Request handlers for responding to browser interactions.
- Django templates for rendering the interface.
- SpiceJS for connecting browser interactions to the server.
- HTMX support for working with dynamically loaded content.

Djangospice handles the communication between the browser and the Python component, allowing the interface to update as users interact with it.

## Creating a Live Component

Live Components are declared using the `@component` decorator from `djangospice.live`.

```python
from djangospice.live import component, LiveComponent
from djangospice.live.props import LiveInteger


@component
class Counter(LiveComponent):
    count = LiveInteger(0)

    def increment(self):
        self.count += 1

    def decrement(self):
        self.count -= 1
```

The `@component` decorator declares a class as a Live Component. It does not define an executable action.

A component can declare state, define methods, and expose request handlers that respond to browser interactions.

### Component templates

A component renders its interface using a Django template.

```html
<div>
    <h2>{{ count }}</h2>

    <button type="button" live:click="decrement">
        Decrease
    </button>

    <button type="button" live:click="increment">
        Increase
    </button>
</div>
```

The `live:click` directive connects a browser click to a component method.

### Rendering a component

Use the Live template tag to render a component from a Django template.

```django
{% load live %}

{% live_component "home.counter" %}
```

The component is initialized with its server-rendered output and connected to the Live frontend runtime.

## Component properties

Properties define the state exposed by a Live Component. Djangospice provides typed property descriptors through `djangospice.live.props`.

```python
from djangospice.live.props import (
    LiveChar,
    LiveText,
    LiveNumber,
    LiveInteger,
    LiveFloat,
    LiveDouble,
    LiveBoolean,
    LiveDecimal,
    LiveList,
    LiveDict,
    LiveSet,
    LiveDate,
    LiveDateTime,
    LiveTime,
    LiveUUID,
)
```

### Available property types

| Property | Purpose |
|---|---|
| `LiveChar` | Short text values |
| `LiveText` | Longer text values |
| `LiveNumber` | General numeric values |
| `LiveInteger` | Integer values |
| `LiveFloat` | Floating-point values |
| `LiveDouble` | Double-precision numeric values represented internally as Python floats |
| `LiveBoolean` | Boolean values |
| `LiveDecimal` | Decimal values |
| `LiveList` | List values |
| `LiveDict` | Dictionary values |
| `LiveSet` | Set values |
| `LiveDate` | Date values |
| `LiveDateTime` | Date and time values |
| `LiveTime` | Time values |
| `LiveUUID` | UUID values |

### Declaring properties

Properties are declared on the component class.

```python
from djangospice.live import component, LiveComponent
from djangospice.live.props import (
    LiveChar,
    LiveInteger,
    LiveBoolean,
    LiveList,
    LiveDict,
)


@component
class ProfileEditor(LiveComponent):
    name = LiveChar("")
    age = LiveInteger(18)
    is_active = LiveBoolean(True)
    interests = LiveList()
    metadata = LiveDict()
```

Properties support declarations without explicitly supplying a default value. Each component instance maintains its own property values.

### Property configuration

Property descriptors support configuration for defining how values are initialized and validated.

Depending on the property type, configuration can include:

- `default`: the default value.
- `default_factory`: a callable used to create a default value.
- `nullable`: whether the property accepts `None`.
- `choices`: the accepted values.
- `validators`: validators applied to the property value.

For collection properties, use a factory when each component instance needs its own collection.

```python
from djangospice.live.props import LiveList, LiveDict


@component
class Preferences(LiveComponent):
    items = LiveList(default_factory=list)
    settings = LiveDict(default_factory=dict)
```

### Numeric properties

Numeric properties normalize values according to their declared type. For example, `LiveDouble` accepts numeric input and normalizes it internally to a Python `float`.

```python
from djangospice.live.props import LiveInteger, LiveDouble


@component
class Calculator(LiveComponent):
    quantity = LiveInteger(1)
    amount = LiveDouble(0.0)
```

## Handling component requests

Live Components use request handler decorators from `djangospice.live` to expose methods for specific HTTP methods.

Available decorators:

- `@get`
- `@post`
- `@put`
- `@patch`
- `@delete`

```python
from djangospice.live import (
    component,
    LiveComponent,
    post,
)
from djangospice.live.props import LiveInteger


@component
class Counter(LiveComponent):
    count = LiveInteger(0)

    @post
    def increment(self):
        self.count += 1

    @post
    def reset(self):
        self.count = 0
```

Use the appropriate decorator for the type of request a handler is intended to process.

A regular component method can also be used for component behavior. Request handler decorators identify methods exposed through the corresponding request method.

### Handling request data

A handler can receive ordinary form data as arguments.

```python
from djangospice.live import component, LiveComponent, post
from djangospice.live.props import LiveChar


@component
class Search(LiveComponent):
    query = LiveChar("")

    @post
    def search(self, q=""):
        self.query = q
```

Component state and ordinary request data have different purposes:

- Component state represents values maintained by the component.
- Request data carries submitted input for a particular action.

This distinction is useful when handling forms, filters, search requests, and other interactions.

## Live Forms

Live Components can work with Django forms, including `forms.Form` and `forms.ModelForm`.

A Live Form Component provides a way to connect Django's form validation and cleaned data to a reactive component interface.

Django remains responsible for form fields, validation rules, and model validation. The Live Component provides the interaction layer.

### Defining a form

Start by defining a regular Django form.

```python
from django import forms


class ContactForm(forms.Form):
    name = forms.CharField(max_length=100)
    email = forms.EmailField()
    message = forms.CharField(widget=forms.Textarea)
```

### Creating a Live Form Component

Use `LiveFormComponent` and specify the Django form class.

```python
from djangospice.live import component
from djangospice.live.forms import LiveFormComponent


@component
class Contact(LiveFormComponent):
    form_class = ContactForm

    def submit(self):
        if not self.validate_form():
            return

        data = self.get_cleaned_data()

        # Process the validated form data.
```

The component can use its form-related methods to obtain the form, validate submitted data, access cleaned data, and reset the form.

### Rendering the form

Render the form through the component template.

```html
<form live:submit="submit">
    {% csrf_token %}

    {{ form.as_p }}

    <button type="submit">
        Send message
    </button>
</form>
```

The `live:submit` directive connects form submission to the component handler.

### Form validation and errors

Django form validation remains the source of truth for validating submitted values.

When validation fails, the form exposes its errors through the normal Django form API. These errors can be rendered in the component template.

```html
<form live:submit="submit">
    {% csrf_token %}

    {{ form.non_field_errors }}

    <div>
        {{ form.name.label_tag }}
        {{ form.name }}
        {{ form.name.errors }}
    </div>

    <div>
        {{ form.email.label_tag }}
        {{ form.email }}
        {{ form.email.errors }}
    </div>

    <div>
        {{ form.message.label_tag }}
        {{ form.message }}
        {{ form.message.errors }}
    </div>

    <button type="submit">Submit</button>
</form>
```

### ModelForms

Live Form Components can also use Django `ModelForm` classes.

```python
from django import forms
from .models import ContactMessage


class ContactMessageForm(forms.ModelForm):
    class Meta:
        model = ContactMessage
        fields = ["name", "email", "message"]
```

A component can use this form in the same way as an ordinary Django form. Saving the model remains an explicit part of the component's application logic.

### Form methods

The Live Form Component API provides methods for working with the configured form:

| Method | Purpose |
|---|---|
| `get_form_class()` | Gets the configured form class. |
| `get_form_data()` | Gets the submitted form data. |
| `get_form()` | Gets the form instance. |
| `validate_form()` | Validates the form. |
| `get_cleaned_data()` | Gets validated form data. |
| `reset_form()` | Resets the form state. |
| `get_context_data()` | Provides context for rendering. |

These methods let component code work with Django forms without having to reimplement Django's validation system.

## Using Live Components in the browser

The Python component defines the server-side behavior. SpiceJS provides the browser-side integration.

When a Live Component is rendered, the Live frontend runtime connects its HTML to the corresponding server component. Developers do not need to manually initialize every component.

The frontend runtime handles interactions, sends component requests, applies updates, and works with dynamically inserted component markup.

## Live directives

Live directives are HTML attributes that connect browser events and form interactions to a Live Component.

### `live:click`

Use `live:click` to call a component method when an element is clicked.

```html
<button type="button" live:click="increment">
    Increment
</button>
```

The directive value identifies the component method to call.

For links and buttons, Live handles the browser's default click behavior so that the interaction can be processed by the component.

Use `.prevent` when you explicitly want to prevent the default browser behavior.

```html
<a href="/dashboard/" live:click.prevent="refresh">
    Refresh
</a>
```

### `live:submit`

Use `live:submit` to connect a form submission to a component method.

```html
<form live:submit="save">
    {% csrf_token %}

    <input type="text" name="title">

    <button type="submit">Save</button>
</form>
```

The form's named fields are collected and submitted as action data.

### `live:model`

Use `live:model` to bind a form control to a component property.

```html
<input type="text" live:model="name">
```

For example:

```python
@component
class ProfileEditor(LiveComponent):
    name = LiveChar("")
```

The browser can synchronize the input value with the component's `name` property.

#### Lazy updates

Use `.lazy` to defer synchronization until the control's change event rather than updating continuously while the user types.

```html
<input type="text" live:model.lazy="name">
```

#### Debounced updates

Use `.debounce.Nms` to delay synchronization until the user has stopped making changes for the specified duration.

```html
<input
    type="search"
    live:model.debounce.300ms="query"
>
```

This is useful for search fields and other inputs where sending a request for every keystroke would be unnecessary.

### `live:validate`

Use `live:validate` to trigger validation in response to a field interaction.

The `.blur` modifier triggers validation when the field loses focus.

```html
<input
    type="email"
    name="email"
    live:validate.blur="email"
>
```

The `.change` modifier triggers validation when the field value changes.

```html
<select
    name="country"
    live:validate.change="country"
>
    <option value="">Choose a country</option>
    <option value="mw">Malawi</option>
</select>
```

### `live:loading`

Use `live:loading` to associate an element with a loading state during a Live request.

```html
<button type="submit" live:click="save">
    Save
</button>

<span live:loading>
    Saving...
</span>
```

### `live:dirty`

Use `live:dirty` to indicate when a bound value has changed.

```html
<input type="text" live:model="name">

<span live:dirty>
    Unsaved changes
</span>
```

The `live:target` directive can be used to associate a dirty indicator with a particular property.

```html
<input type="text" live:model="name">

<span live:dirty live:target="name">
    Name has changed
</span>
```

## Working with HTMX

Live Components can be loaded dynamically through HTMX.

This means a page does not have to render every Live Component in its initial response. HTMX can request a fragment from Django and insert it into the existing page.

The Live frontend integration detects dynamically loaded component markup and connects it to the runtime.

For example:

```html
<div
    hx-get="{% url 'apps:list' %}"
    hx-trigger="load"
    hx-target="#apps"
>
    <div id="apps"></div>
</div>
```

If the returned fragment contains a Live Component, the frontend integration initializes it when the content is loaded.

This also applies when HTMX replaces existing content. Components that are no longer part of the page are cleaned up, while newly inserted components are initialized.

You can therefore combine:

- Django-rendered pages.
- Live Components.
- HTMX-loaded fragments.
- Regular HTML forms and controls.

There is no need to manually create a separate Live runtime for each HTMX fragment.

## Example: Search component

The following example combines component state, a request handler, and browser directives.

```python
from djangospice.live import component, LiveComponent, post
from djangospice.live.props import LiveChar


@component
class ApplicationSearch(LiveComponent):
    query = LiveChar("")

    @post
    def search(self, q=""):
        self.query = q
        # Perform the search using q.
```

Template:

```html
<form live:submit="search">
    <input
        type="search"
        name="q"
        placeholder="Search applications..."
    >

    <button type="submit">
        Search
    </button>
</form>

{% if query %}
    <p>Search query: {{ query }}</p>
{% endif %}
```

The form submits its named input as action data. The handler receives that value and can use it to perform the search.

## How the pieces fit together

A Live Component brings together several parts of Djangospice:

| Part | Responsibility |
|---|---|
| Python component | Defines component behavior and server-side state. |
| Typed properties | Declare and manage component state. |
| Request handlers | Respond to component requests. |
| Django forms | Handle form fields, validation, and cleaned data. |
| Django templates | Render the component interface. |
| Live directives | Connect browser interactions to component behavior. |
| SpiceJS | Coordinates browser-side Live interactions. |
| HTMX | Loads and replaces page fragments dynamically. |

The result is a server-driven component model that keeps application logic in Python while providing reactive browser interactions through HTML and SpiceJS.