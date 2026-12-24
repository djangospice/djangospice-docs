# APIs

The Djangospice API module extends Django REST Framework (DRF) with reusable components for building consistent, secure, and extensible APIs.

It builds on DRF's existing serializers, viewsets, permissions, routers, metadata, pagination, filtering, and versioning mechanisms. Djangospice provides additional abstractions and conventions without replacing the underlying DRF functionality.

The API module is designed to support:

- Consistent model-based API development.
- Reusable model serializers and relationship handling.
- Django model permissions and object-level authorization.
- Queryset scoping and access control.
- Configurable API metadata.
- Centralized API router registration and composition.
- Automatic discovery of application API routers.
- Standard DRF API versioning.

---

## Getting Started

Djangospice APIs are built using Django REST Framework. Applications can use standard DRF views, serializers, viewsets, routers, and other components alongside the additional functionality provided by Djangospice.

A typical API application may contain:

```text
apps/
└── students/
    ├── api/
    │   ├── __init__.py
    │   ├── serializers.py
    │   ├── views.py
    │   └── urls.py
    ├── models.py
    └── apps.py
```

The API directory provides a place to organize an application's API serializers, views, and URL configuration.

### Creating a serializer

Use a DRF serializer or one of the Djangospice model serializer classes.

```python
from djangospice.api.serializers import ModelSerializer
from .models import Student


class StudentSerializer(ModelSerializer):

    class Meta:
        model = Student
        fields = "__all__"
```

### Creating a ViewSet

Use DRF ViewSets or the reusable ViewSet abstractions provided by Djangospice.

```python
from rest_framework.viewsets import ModelViewSet

from .models import Student
from .serializers import StudentSerializer


class StudentViewSet(ModelViewSet):
    queryset = Student.objects.all()
    serializer_class = StudentSerializer
```

This keeps API development familiar to developers already working with DRF.

---

## Permissions

Djangospice provides model-based permission handling using Django's built-in model permissions.

The `ModelPermission` permission class maps HTTP methods and ViewSet actions to Django model permissions.

### Default permission mapping

| HTTP method | Required permission |
|---|---|
| GET | `view` |
| POST | `add` |
| PUT | `change` |
| PATCH | `change` |
| DELETE | `delete` |
| HEAD | None |
| OPTIONS | None |

For example, accessing a student endpoint with GET requires:

```text
students.view_student
```

Creating a student requires:

```text
students.add_student
```

Updating a student requires:

```text
students.change_student
```

Deleting a student requires:

```text
students.delete_student
```

### Using ModelPermission

The permission class can be configured directly on a ViewSet:

```python
from djangospice.api.permissions import ModelPermission


class StudentViewSet(ModelViewSet):
    queryset = Student.objects.all()
    serializer_class = StudentSerializer
    permission_classes = [ModelPermission]
```

Djangospice's API router can also apply `ModelPermission` as its default permission when a ViewSet has not explicitly configured permissions.

Explicitly configured permission classes are retained.

### Custom action permissions

Custom ViewSet actions are mapped to the `change` permission by default.

The `action_permissions` configuration allows individual actions to require a different permission.

For example, a bulk deletion action can require the `delete` permission:

```python
class StudentViewSet(ModelViewSet):
    queryset = Student.objects.all()
    serializer_class = StudentSerializer
    permission_classes = [ModelPermission]

    action_permissions = {
        "bulk_delete": "delete",
    }
```

This allows custom API actions to participate in Django's model permission system without requiring a separate permission class for every action.

### Object-level permissions

Model permissions determine whether a user can perform an operation on a model. They do not automatically determine whether the user can access a particular record.

DRF's object-level permission mechanism can be used for record-specific authorization.

For example, an additional permission class can check whether a user is authorized to access a particular object.

```python
from rest_framework.permissions import BasePermission


class IsRecordOwner(BasePermission):

    def has_object_permission(self, request, view, obj):
        return obj.owner_id == request.user.pk
```

Combine it with model permissions:

```python
permission_classes = [
    ModelPermission,
    IsRecordOwner,
]
```

DRF evaluates the configured permission classes together.

**Important:** Object-level permission checks are not automatically applied to every record returned by a list endpoint. Restrict list querysets to the records the current user is allowed to access. Submitted relationships should also be validated during create and update operations.

---

## Queryset Scoping

Permissions and queryset scoping solve different problems.

- Permissions determine whether a user may perform an operation.
- Queryset scoping determines which records are available to that user.

Djangospice provides a reusable queryset-scoping mechanism for applying access restrictions consistently.

### QuerySetScope

A queryset scope defines how a queryset should be restricted for a particular request.

A scope receives:

- The queryset being restricted.
- The current request.
- The ViewSet using the scope.

Its responsibility is to return a suitably restricted queryset.

Conceptually:

```python
class MyScope(QuerySetScope):

    def apply(self, queryset, request, view):
        return queryset.filter(
            owner=request.user
        )
```

The returned queryset is used as the basis for subsequent API operations.

### ScopeConfig

`ScopeConfig` provides a reusable configuration for a scope, including the scope class and its options.

This separates scope behavior from the configuration used to apply it.

### ScopeRegistry

`ScopeRegistry` resolves and applies configured scopes.

Multiple scopes can be applied sequentially, allowing an API to combine different restrictions.

For example, an API may apply:

1. Organization-level restrictions.
2. Ownership restrictions.
3. Record visibility restrictions.

Each scope receives the queryset produced by the preceding scope.

A scope must preserve the underlying queryset's model. Invalid scope configurations should raise an error rather than silently returning an unrestricted queryset.

### ScopedQuerySetMixin

`ScopedQuerySetMixin` integrates queryset scoping into a ViewSet.

It supports configuring default scopes and action-specific scope behavior, including exclusions and replacements.

Example usage follows the scope configuration contract:

```python
class StudentViewSet(ScopedQuerySetMixin, ModelViewSet):
    queryset = Student.objects.all()
    serializer_class = StudentSerializer

    # Configure the applicable queryset scopes here.
```

Use queryset scoping whenever the set of records available to a request depends on the authenticated user, organization, ownership, or another access condition.

---

## Model Serializers

Djangospice provides model serializer abstractions that extend DRF's `ModelSerializer`.

These serializers support consistent field configuration and relationship handling while retaining the familiar DRF serializer interface.

### ModelSerializer

`ModelSerializer` provides action-aware field configuration.

It allows a serializer to expose different fields depending on the operation being performed.

Supported configuration options include:

| Option | Purpose |
|---|---|
| `fields` | General serializer field configuration |
| `list_fields` | Fields exposed during list operations |
| `detail_fields` | Fields exposed during detail operations |
| `create_fields` | Fields accepted or exposed during creation |
| `update_fields` | Fields accepted or exposed during updates |
| `hidden_fields` | Fields excluded from the serializer |
| `flatten_fields` | Related fields represented as simple display values in list operations |

The default model serializer field configuration can use:

```python
class StudentSerializer(ModelSerializer):

    class Meta:
        model = Student
        fields = "__all__"
```

### Action-specific fields

A serializer can define a different field set for list and detail operations.

```python
class StudentSerializer(ModelSerializer):

    class Meta:
        model = Student
        fields = "__all__"

        list_fields = (
            "id",
            "student_number",
            "first_name",
            "last_name",
        )

        detail_fields = "__all__"

        create_fields = (
            "student_number",
            "first_name",
            "last_name",
        )

        update_fields = (
            "first_name",
            "last_name",
        )
```

This allows an API to provide concise list responses while retaining more detailed representations for individual records.

The configuration also makes it possible to control which fields participate in create and update operations.

### Hidden fields

Use `hidden_fields` to exclude fields that should not be exposed through a particular serializer.

```python
class StudentSerializer(ModelSerializer):

    class Meta:
        model = Student
        fields = "__all__"
        hidden_fields = (
            "internal_reference",
        )
```

### Flattened fields

Related objects can be represented by their string representation in list operations.

```python
class StudentSerializer(ModelSerializer):

    class Meta:
        model = Student
        fields = "__all__"
        flatten_fields = (
            "department",
        )
```

Flattening is intended for concise list representations. It does not replace the normal relationship representation in detail operations.

---

## Nested Model Serializers

`NestedSerializer` extends model serialization with explicit relationship configuration.

It supports readable nested representations and controlled relationship writes.

Rather than relying on implicit serializer discovery, relationships are declared explicitly.

### Relationship

`Relationship` provides a reusable configuration object for an individual model relationship.

It brings relationship-related settings together instead of requiring separate mappings for serializers, related querysets, and through serializers.

Its configuration supports:

- `serializer`: the serializer used to represent the related object.
- `queryset`: the queryset used to resolve writable related objects.
- `through_serializer`: the serializer used for an explicit many-to-many intermediary model.
- `writable`: whether the relationship accepts write operations.

### Declaring relationships

Relationships are configured through `Meta.relationships`.

```python
class StudentSerializer(NestedSerializer):

    class Meta:
        model = Student
        fields = "__all__"

        relationships = {
            "department": Relationship(
                serializer=DepartmentSerializer,
            ),
        }
```

The nested serializer controls how the related object is represented.

### Restricting related querysets

Writable relationships should use an appropriate queryset to ensure that clients can only select related objects they are permitted to reference.

```python
relationships = {
    "department": Relationship(
        serializer=DepartmentSerializer,
        queryset=Department.objects.filter(active=True),
    ),
}
```

A queryset can also be resolved dynamically when the available related records depend on the current serializer or request context.

This provides a relationship-level mechanism for restricting submitted foreign keys and other writable relationships.

### Read-only relationships

A relationship can be explicitly configured as read-only:

```python
relationships = {
    "department": Relationship(
        serializer=DepartmentSerializer,
        writable=False,
    ),
}
```

This is useful when a relationship should appear in API responses but must not be modified through that serializer.

### Many-to-many relationships

For ordinary many-to-many relationships, Djangospice supports writable relationship references through related identifiers.

The related queryset determines which objects can be selected.

### Custom through models

Many-to-many relationships that use an explicit intermediary model can use `through_serializer`.

```python
relationships = {
    "courses": Relationship(
        serializer=CourseSerializer,
        through_serializer=StudentCourseSerializer,
    ),
}
```

The through serializer represents the intermediary model and its additional fields.

The parent relationship is managed by the nested serializer, so the through serializer should expose the relevant target and additional intermediary fields without requiring clients to supply the parent foreign key.

Custom through relationship writes use replacement semantics:

- Omitting the relationship leaves its existing associations unchanged.
- Supplying an empty collection clears the associations.
- Supplying populated data replaces the existing associations with the submitted collection.

Relationship writes should be handled atomically so that a failed operation does not leave partially updated associations.

Djangospice does not assume that arbitrary nested objects should be created automatically. Writable relationships should be explicitly configured.

---

## OptionSerializer

`OptionSerializer` provides a model-oriented representation suitable for API consumers that need selectable options.

It is useful for select inputs, autocomplete controls, relationship selectors, and other interfaces that need a simplified representation of model records.

Use it where a full model representation would be unnecessary.

The exact fields and representation should follow the serializer's declared configuration.

---

## Bulk Operations

Djangospice provides `BulkDeleteMixin` for adding bulk deletion functionality to compatible ViewSets.

It exposes a dedicated bulk deletion action rather than requiring clients to issue individual delete requests for every record.

### Endpoint

The action uses a POST request:

```text
POST /api/students/bulk-delete/
```

### Request body

```json
{
    "ids": [
        1,
        2,
        3
    ]
}
```

### Usage

```python
from djangospice.api.mixins import BulkDeleteMixin


class StudentViewSet(BulkDeleteMixin, ModelViewSet):
    queryset = Student.objects.all()
    serializer_class = StudentSerializer
```

The mixin provides the bulk deletion action.

The action can be configured to require the Django model's delete permission through `action_permissions`.

Bulk operations must still respect the ViewSet's queryset restrictions and authorization rules. A user must not be able to delete records merely by supplying their identifiers.

---

## API Metadata

Djangospice extends DRF's `SimpleMetadata` with additional information about model relationships, filters, and API fields.

Metadata helps API clients understand the available fields and the operations they can perform.

### Metadata

The `Metadata` class extends DRF's metadata functionality.

It can expose:

- Serializer field information.
- Related model information.
- Related resource URLs when configured.
- Available choices.
- Filter information.
- Search fields.
- Ordering fields.
- Relationship dependencies.

Metadata is intended to describe the API's capabilities without requiring clients to inspect application implementation details.

### MetadataConfig

`MetadataConfig` provides configuration for controlling the metadata exposed by an API.

Its options include:

| Option | Purpose |
|---|---|
| `preload_choices` | Enables preloading of relationship choices |
| `preload_limit` | Limits the number of preloaded choices |
| `include_related_model` | Includes related model information |
| `include_related_url` | Enables related resource URL information |
| `include_dependencies` | Includes relationship dependency information |
| `include_search_ordering` | Includes search and ordering configuration |
| `include_read_only_fields` | Controls the inclusion of read-only fields |

The configuration also supports custom resolvers for related querysets and related resource URLs.

For example, a project can supply a queryset resolver to determine which related records are available for metadata.

### Choice preloading

When enabled, metadata can preload choices for suitable relationship fields.

Preloading uses the configured queryset and respects its restrictions.

The `preload_limit` setting controls the maximum number of records included in the metadata response.

For example:

```python
metadata_config = MetadataConfig(
    preload_choices=True,
    preload_limit=100,
)
```

Choice preloading should be used selectively for relationships with manageable option sets. Large relationships are better served by dedicated lookup or search endpoints.

### Related resource URLs

Related resource URLs can be supplied through a custom URL resolver.

This avoids assuming that every application follows the same URL naming convention.

### FilterInspector

`FilterInspector` inspects configured Django FilterSet definitions and exposes information about available filters.

It uses the filter's configured model field path to resolve relationship information.

This makes filter metadata useful for clients building dynamic filtering interfaces.

### Metadata usage

A ViewSet can provide a metadata configuration for its API:

```python
class StudentViewSet(ModelViewSet):
    queryset = Student.objects.all()
    serializer_class = StudentSerializer

    metadata_config = MetadataConfig(
        preload_choices=True,
        preload_limit=100,
        include_related_model=True,
        include_dependencies=True,
    )
```

Metadata remains integrated with DRF's normal metadata response mechanism.

---

## API Router

Djangospice provides `APIRouter`, an extension of DRF's `DefaultRouter`.

It provides centralized API registration, model-based registration, router composition, and registration metadata.

It retains the standard DRF router functionality, including the normal URL generation behavior.

### Creating a router

```python
from djangospice.api.routers import APIRouter

router = APIRouter()
```

### Registering a ViewSet

The standard DRF registration method remains available:

```python
router.register(
    "students",
    StudentViewSet,
    basename="student",
)
```

This is useful when an API needs a custom URL prefix or registration configuration.

### Registering a model

`register_model()` provides a model-oriented registration interface.

It accepts an application label, model name, and ViewSet.

```python
router.register_model(
    app_label="school",
    model_name="student",
    viewset=StudentViewSet,
)
```

This provides a consistent registration convention based on the application's model structure.

Additional registration options can be supplied, including permission configuration and OpenAPI tags.

### Registering a ViewSet automatically

`register_viewset()` can infer the model from the ViewSet's queryset or serializer configuration.

```python
router.register_viewset(StudentViewSet)
```

This is useful when the ViewSet already declares its model through its queryset or serializer.

A model must be resolvable for automatic registration.

### Registration metadata

The router exposes registration information through its `registered` property.

This information describes registered ViewSets and their associated model and application information.

It can be used by other API facilities that need to inspect router registrations.

### Default permissions

The router can apply `ModelPermission` when a ViewSet has not explicitly configured its permissions.

Explicit ViewSet permission configuration is preserved.

### OpenAPI tags

Registrations can include OpenAPI tags to organize API operations in generated schema documentation.

```python
router.register(
    "students",
    StudentViewSet,
    basename="student",
    swagger_tags=["Students"],
)
```

### Composing routers

`include_router()` allows one router to incorporate registrations from another router.

```python
main_router = APIRouter()

main_router.include_router(
    student_router,
    namespace="students",
)
```

The `namespace` argument acts as a URL prefix for the imported registrations.

It is not a Django URL namespace declaration.

The method preserves registration information and checks for conflicting prefixes and basenames.

### Including multiple routers

`include()` provides a convenient way to include multiple routers.

```python
main_router = APIRouter()

main_router.include([
    student_router,
    department_router,
    course_router,
])
```

This allows applications to organize their API endpoints independently and compose them into a central router.

---

## Automatic Router Discovery

Djangospice provides router discovery based on a conventional application structure.

The discovery mechanism searches installed Django applications for:

```text
<app_name>.api.urls
```

Each discovered module must expose:

- `router`: a DRF `BaseRouter` instance.
- `urlpatterns`: a list of Django URL patterns.

### Application URL configuration

An application can define its API router in `api/urls.py`:

```python
from djangospice.api.routers import APIRouter

from .views import StudentViewSet


router = APIRouter()

router.register_model(
    app_label="school",
    model_name="student",
    viewset=StudentViewSet,
)

urlpatterns = router.urls
```

---

## API Versioning

Djangospice uses Django REST Framework's built-in API versioning mechanisms.

It does not introduce a separate versioning implementation or duplicate DRF's version negotiation functionality.

DRF supports several versioning strategies, including:

- `URLPathVersioning`
- `NamespaceVersioning`
- `AcceptHeaderVersioning`
- `QueryParameterVersioning`
- `HostNameVersioning`

The project can select the strategy that best suits its API requirements.

### URL path versioning

URL path versioning is suitable when API versions should be explicit in endpoint URLs.

Configure DRF in Django settings:

```python
REST_FRAMEWORK = {
    "DEFAULT_VERSIONING_CLASS": (
        "rest_framework.versioning.URLPathVersioning"
    ),
    "DEFAULT_VERSION": "1",
    "ALLOWED_VERSIONS": ["1", "2"],
    "VERSION_PARAM": "version",
}
```

Mount the API router under a versioned URL pattern:

```python
from django.urls import include, path

urlpatterns = [
    path(
        "api/v<str:version>/",
        include(api_router.urls),
    ),
]
```

The API is then accessible through:

```text
/api/v1/students/
/api/v2/students/
```

DRF resolves the requested version and makes it available through:

```python
request.version
```

### Version-specific serializers

A ViewSet can select a serializer based on the requested version.

```python
class StudentViewSet(ModelViewSet):

    def get_serializer_class(self):
        if self.request.version == "1":
            return StudentSerializerV1

        if self.request.version == "2":
            return StudentSerializerV2

        return super().get_serializer_class()
```

This allows an API to evolve its response representation while retaining a common ViewSet where appropriate.

### Version-specific endpoints

When versions require substantially different behavior or endpoint structures, separate ViewSets or URL configurations can be used.

DRF's versioning mechanism remains responsible for identifying and validating the requested version.

Djangospice does not need to introduce a separate versioning abstraction.

---

## Filtering, Searching, Ordering, and Pagination

Djangospice APIs retain DRF's standard filtering and pagination mechanisms.

These can be configured using DRF's existing filter backends and pagination classes.

### Filtering

Django Filter integration can be configured on a ViewSet:

```python
from django_filters.rest_framework import DjangoFilterBackend


class StudentViewSet(ModelViewSet):
    queryset = Student.objects.all()
    serializer_class = StudentSerializer

    filter_backends = [
        DjangoFilterBackend,
    ]

    filterset_fields = [
        "department",
        "status",
    ]
```

For more advanced filtering, define a `FilterSet` and assign it through `filterset_class`.

### Searching

DRF's `SearchFilter` supports text-based searching.

```python
from rest_framework.filters import SearchFilter


class StudentViewSet(ModelViewSet):
    queryset = Student.objects.all()
    serializer_class = StudentSerializer

    filter_backends = [
        SearchFilter,
    ]

    search_fields = [
        "first_name",
        "last_name",
        "student_number",
    ]
```

Clients can search using the configured search parameter.

### Ordering

DRF's `OrderingFilter` allows clients to choose the ordering of API results.

```python
from rest_framework.filters import OrderingFilter


class StudentViewSet(ModelViewSet):
    queryset = Student.objects.all()
    serializer_class = StudentSerializer

    filter_backends = [
        OrderingFilter,
    ]

    ordering_fields = [
        "first_name",
        "last_name",
        "created_at",
    ]

    ordering = [
        "last_name",
    ]
```

### Pagination

Djangospice provides a reusable pagination configuration with a default page size of 20 and a maximum page size of 100.

The page size can be controlled through the `page_size` query parameter.

For example:

```text
/api/students/?page=2
/api/students/?page=2&page_size=50
```

Pagination remains compatible with DRF's pagination interface.

---

## Putting Everything Together

The following example demonstrates how an application can organize its API using Djangospice.

### serializers.py

```python
from djangospice.api.serializers import ModelSerializer
from .models import Student


class StudentSerializer(ModelSerializer):

    class Meta:
        model = Student
        fields = "__all__"

        list_fields = (
            "id",
            "student_number",
            "first_name",
            "last_name",
        )

        detail_fields = "__all__"
```

### views.py

```python
from rest_framework.viewsets import ModelViewSet

from djangospice.api.permissions import ModelPermission
from djangospice.api.scopes import ScopedQuerySetMixin

from .models import Student
from .serializers import StudentSerializer


class StudentViewSet(ScopedQuerySetMixin, ModelViewSet):
    queryset = Student.objects.all()
    serializer_class = StudentSerializer

    permission_classes = [
        ModelPermission,
    ]
```

### api/urls.py

```python
from djangospice.api.routers import APIRouter

from .views import StudentViewSet


router = APIRouter()

router.register_model(
    app_label="school",
    model_name="student",
    viewset=StudentViewSet,
    swagger_tags=["Students"],
)

urlpatterns = router.urls
```

---

## Design Principles

The Djangospice API module follows several important principles.

### Extend DRF rather than replace it

Djangospice builds on the standard DRF interfaces. Developers should be able to use familiar DRF components and integrate existing DRF packages.

### Explicit configuration

Relationship behavior, permissions, scopes, and metadata should be configurable and understandable. Avoid relying on implicit discovery where explicit configuration provides better control.

### Separation of responsibilities

Permissions, queryset scoping, serialization, metadata, and routing have distinct responsibilities. They should work together without becoming tightly coupled.

### Secure defaults

API access should not expose records merely because an endpoint is available. Model permissions, object permissions, queryset restrictions, and relationship querysets should be configured according to the application's access requirements.

### Application-level organization

Each Django application can own its API serializers, ViewSets, and router. Automatic discovery and router composition provide a consistent way to assemble the project's API.

### Compatibility with Django and DRF

Existing Django and DRF mechanisms remain the foundation. Djangospice adds convenience and consistency without creating unnecessary replacements for established framework functionality.

