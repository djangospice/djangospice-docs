# Models

Djangospice extends Django's model system with reusable model capabilities and a fluent Active Record query interface.

The model system builds on Django's ORM rather than replacing it. Developers can continue using standard Django models, managers, querysets, relationships, and database operations while benefiting from additional functionality provided by Djangospice.

## Overview

Djangospice provides the following model abstractions and capabilities:

| Class | Description |
|---|---|
| `ActiveRecord` | Provides a fluent, chainable query interface. |
| `BaseModel` | Combines common model capabilities, including UUID identifiers, timestamps, dirty-field tracking, file handling, serialization, and Active Record queries. |
| `Model` | General-purpose abstract model extending `BaseModel`. |
| `DirtyFields` | Tracks changes to model fields. |
| `FileFields` | Handles associated file deletion when records are updated or deleted. |
| `Versionable` | Adds semantic versioning and activation management. |
| `PermissionModel` | Supports additional model-level permission declarations. |
| `Option` | Provides a reusable base for configurable options and choice records. |

The model abstractions are designed to be inherited by application models.

## Creating Models

Djangospice provides `Model` as the general-purpose base class for application models.

```python
from django.db import models
from djangospice.models import Model


class Product(Model):
    name = models.CharField(max_length=255)
    description = models.TextField(blank=True)
    price = models.DecimalField(max_digits=10, decimal_places=2)
    is_active = models.BooleanField(default=True)

    def __str__(self):
        return self.name
```

The model inherits the common capabilities provided by `BaseModel`, including:

- UUID-based primary keys.
- Automatic creation and modification timestamps.
- Dirty-field tracking.
- File-field handling.
- Model serialization.
- Fluent Active Record queries.

You only need to declare the fields and behaviour specific to your application.

### BaseModel

You can inherit directly from `BaseModel` when building a model that needs the shared Djangospice capabilities.

```python
from django.db import models
from djangospice.models import BaseModel


class Category(BaseModel):
    name = models.CharField(max_length=255)
```

`Model` is a general-purpose abstract model built on top of `BaseModel`. Both provide the shared model functionality.

### ActiveRecord

`ActiveRecord` provides the fluent query interface independently of the other `BaseModel` capabilities.

You can use it when you want the Active Record query methods without inheriting the additional functionality bundled into `BaseModel`.

```python
from django.db import models
from djangospice.models import ActiveRecord


class Product(ActiveRecord):
    name = models.CharField(max_length=255)
```

The model remains a standard Django model and can use Django's normal ORM operations.

## UUID Identifiers and Timestamps

`BaseModel` inherits from the UUID and timestamp model classes provided by `django-model-utils`.

This provides:

- UUID-based primary keys.
- A `created` timestamp.
- A `modified` timestamp.

Example:

```python
product = Product.objects.create(
    name="Laptop",
    price=Decimal("1200.00"),
)

print(product.pk)
print(product.created)
print(product.modified)
```

The primary key is a UUID rather than an automatically generated integer. The timestamps are managed by the inherited timestamp functionality.

## Active Record Query Interface

Djangospice provides a fluent query interface through `ActiveRecord`.

The interface allows you to start queries directly from a model class and chain query methods without repeatedly accessing its manager.

Django's standard ORM remains available.

### Starting a query

Use `query()` to obtain the model's queryset:

```python
products = Product.query()
```

The `all()` method provides another entry point:

```python
products = Product.all()
```

Both methods return a queryset.

You can also use the model manager directly:

```python
products = Product.objects.all()
```

### Query chaining

Query methods return querysets, allowing multiple conditions and operations to be combined.

```python
products = (
    Product.where(is_active=True)
    .where("price", ">=", 100)
    .order_by_desc("created")
)
```

Queries remain lazy until an operation requires the results.

You can execute a query by retrieving an object, iterating over the queryset, converting it to a list, or using another operation that evaluates it.

```python
products = Product.where(is_active=True)

for product in products:
    print(product.name)
```

### Retrieving records

Djangospice provides convenient class-level retrieval methods:

| Method | Description |
|---|---|
| `find(pk)` | Finds a record using its primary key or returns `None`. |
| `find_or_fail(pk)` | Finds a record or raises the model's `DoesNotExist` exception. |
| `first()` | Retrieves the first record or returns `None`. |
| `first_or_fail()` | Retrieves the first record or raises the model's `DoesNotExist` exception. |
| `last()` | Retrieves the last record. |
| `latest(*fields)` | Retrieves the latest record using Django's `latest()` semantics. |
| `oldest(*fields)` | Retrieves the earliest record using Django's `earliest()` semantics. |

Examples:

```python
product = Product.find(product_id)

product = Product.find_or_fail(product_id)

first_product = Product.first()

last_product = Product.last()

latest_product = Product.latest("created")
```

Retrieval methods are also available on querysets:

```python
product = (
    Product.where(is_active=True)
    .order_by_desc("created")
    .first()
)
```

### Query conditions

Use `where()` to filter records.

It supports Django `Q` objects, keyword arguments, lookup expressions, and comparison operators.

**Keyword arguments**

```python
products = Product.where(is_active=True)
```

Multiple keyword arguments are combined using AND.

```python
products = Product.where(
    is_active=True,
    category__name="Electronics",
)
```

**Django lookup expressions**

```python
products = Product.where("price__gte", 100)
```

**Field and value**

```python
products = Product.where("price", 100)
```

**Comparison operators**

```python
products = Product.where("price", ">=", 100)

products = Product.where("price", "<", 500)

products = Product.where("name", "!=", "Laptop")
```

Supported comparison operators:

| Operator | Meaning | Django lookup |
|---|---|---|
| `=` | Equal to | `exact` |
| `!=` | Not equal to | Negated `exact` |
| `>` | Greater than | `gt` |
| `>=` | Greater than or equal to | `gte` |
| `<` | Less than | `lt` |
| `<=` | Less than or equal to | `lte` |
| `like` | Case-insensitive partial match | `icontains` |
| `ilike` | Case-insensitive partial match | `icontains` |
| `in` | Matches values in a collection | `in` |

**Q objects**

```python
from django.db.models import Q

products = Product.where(
    Q(is_active=True) | Q(price__lt=100)
)
```

### OR conditions

Use `or_where()` to add an OR expression within a condition group.

```python
products = Product.where(
    is_active=True,
).or_where(
    Q(role="admin") | Q(role="manager")
)
```

Existing queryset filters remain combined using AND with the new condition group. Use a `Q` object when you need to express the OR relationship between multiple conditions.

### Exclusion conditions

Use `where_not()` to exclude records matching the supplied conditions.

```python
products = Product.where_not(is_active=False)
```

You can also use comparison conditions:

```python
products = Product.where_not(
    "price",
    ">",
    1000,
)
```

### Grouped conditions

Use `where_any()` to match records satisfying at least one supplied condition.

```python
products = Product.where_any(
    {"category": "Electronics"},
    {"category": "Accessories"},
    Q(is_featured=True),
)
```

Use `where_all()` to match records satisfying all supplied conditions.

```python
products = Product.where_all(
    {"is_active": True},
    Q(price__gte=100),
)
```

These methods accept Django `Q` objects or dictionaries.

### Field queries

Djangospice provides dedicated methods for common field comparisons.

| Method | Description |
|---|---|
| `where_in(field, values)` | Matches values contained in a collection. |
| `where_not_in(field, values)` | Excludes values contained in a collection. |
| `where_between(field, start, end)` | Matches values within a range. |
| `where_not_between(field, start, end)` | Excludes values within a range. |
| `where_null(field)` | Matches fields with NULL values. |
| `where_not_null(field)` | Matches fields without NULL values. |
| `where_equal(field, value)` | Matches an exact value. |
| `where_not_equal(field, value)` | Excludes an exact value. |
| `where_greater_than(field, value)` | Matches values greater than the supplied value. |
| `where_greater_than_or_equal(field, value)` | Matches values greater than or equal to the supplied value. |
| `where_less_than(field, value)` | Matches values less than the supplied value. |
| `where_less_than_or_equal(field, value)` | Matches values less than or equal to the supplied value. |

Examples:

```python
products = Product.objects.where_in(
    "id",
    product_ids,
)

products = Product.objects.where_between(
    "price",
    100,
    500,
)

products = Product.objects.where_null("description")

products = Product.objects.where_greater_than(
    "price",
    1000,
)
```

These methods are available through the manager and queryset. They can also be chained after a class-level query entry point:

```python
products = (
    Product.where(is_active=True)
    .where_greater_than("price", 100)
)
```

### String queries

The query interface includes methods for common string comparisons.

| Method | Description |
|---|---|
| `where_like(field, value)` | Case-insensitive partial matching. |
| `where_not_like(field, value)` | Excludes case-insensitive partial matches. |
| `where_contains(field, value)` | Case-sensitive containment. |
| `where_starts_with(field, value)` | Matches values beginning with the supplied text. |
| `where_ends_with(field, value)` | Matches values ending with the supplied text. |
| `where_iexact(field, value)` | Case-insensitive exact matching. |
| `where_regex(field, pattern)` | Matches a regular expression. |
| `where_iregex(field, pattern)` | Matches a case-insensitive regular expression. |

Examples:

```python
products = Product.objects.where_like(
    "name",
    "laptop",
)

products = Product.objects.where_starts_with(
    "name",
    "Pro",
)

products = Product.objects.where_iexact(
    "name",
    "laptop",
)
```

### Date and time queries

Djangospice provides methods for querying date and time components.

| Method | Description |
|---|---|
| `where_date(field, value)` | Matches a date component. |
| `where_date_between(field, start, end)` | Matches dates within a range. |
| `where_year(field, year)` | Matches a year. |
| `where_month(field, month)` | Matches a month. |
| `where_day(field, day)` | Matches a day of the month. |
| `where_week(field, week)` | Matches a week number. |
| `where_week_day(field, week_day)` | Matches a Django weekday number. |
| `where_iso_week_day(field, week_day)` | Matches an ISO weekday number. |
| `where_quarter(field, quarter)` | Matches a calendar quarter. |
| `where_time(field, value)` | Matches a time component. |
| `where_time_between(field, start, end)` | Matches times within a range. |

Examples:

```python
orders = Order.objects.where_year("created", 2026)

orders = Order.objects.where_month("created", 12)

orders = Order.objects.where_date_between(
    "created",
    date(2026, 1, 1),
    date(2026, 12, 31),
)
```

For `where_week_day()`, Django uses Sunday = 1 through Saturday = 7.

For `where_iso_week_day()`, Monday = 1 through Sunday = 7.

### Conditional queries

Conditional methods allow query modifications to depend on runtime conditions.

| Method | Description |
|---|---|
| `when(condition, callback, default=None)` | Executes the callback when the condition is truthy. |
| `unless(condition, callback, default=None)` | Executes the callback when the condition is falsy. |

The callback receives two arguments: the current queryset and the condition value.

Example:

```python
products = Product.query().when(
    category_id,
    lambda query, value: query.where(category_id=value),
)
```

You can provide a default callback for the alternative condition:

```python
products = Product.query().when(
    category_id,
    lambda query, value: query.where(category_id=value),
    default=lambda query, value: query.where(is_active=True),
)
```

`unless()` works in the opposite direction:

```python
products = Product.query().unless(
    include_inactive,
    lambda query, value: query.where(is_active=True),
)
```

### Relationship queries

Djangospice provides methods for querying related records.

| Method | Description |
|---|---|
| `where_has(relation, condition=None)` | Matches records with related objects satisfying the relationship condition. |
| `where_doesnt_have(relation, condition=None)` | Matches records without related objects satisfying the relationship condition. |

Example:

```python
products = Product.objects.where_has("category")
```

You can supply additional conditions using a dictionary:

```python
products = Product.objects.where_has(
    "category",
    {"is_active": True},
)
```

Dictionary keys are interpreted relative to the relationship.

You can also use Django `Q` objects with explicit relationship lookups:

```python
products = Product.objects.where_has(
    "category",
    Q(category__is_active=True),
)
```

To find products without a matching category:

```python
products = Product.objects.where_doesnt_have(
    "category",
    {"is_active": True},
)
```

### Subqueries

The query interface provides methods for existence-based subqueries.

| Method | Description |
|---|---|
| `where_exists(queryset)` | Matches records for which a subquery returns at least one row. |
| `where_doesnt_exist(queryset)` | Matches records for which a subquery returns no rows. |
| `where_not_exists(queryset)` | Alias for `where_doesnt_exist()`. |

These methods accept a queryset. Use `OuterRef()` when the subquery needs to refer to the outer query.

```python
from django.db.models import OuterRef

recent_orders = Order.objects.filter(
    customer_id=OuterRef("pk"),
)

customers = Customer.objects.where_exists(recent_orders)
```

### Relationship loading

Use `with_related()` to load related objects efficiently.

The method automatically selects the appropriate Django loading operation:

- `select_related()` for single-valued relationships.
- `prefetch_related()` for multi-valued relationships.

Example:

```python
products = Product.objects.with_related(
    "category",
    "brand",
)
```

Nested relationships are supported:

```python
products = Product.objects.with_related(
    "category__organisation",
    "reviews__customer",
)
```

`with_()` is an alias for `with_related()`:

```python
products = Product.objects.with_(
    "category",
    "brand",
)
```

### Ordering

Use ordering methods to control the order in which records are returned.

| Method | Description |
|---|---|
| `order_by(*fields)` | Applies ordering fields. |
| `order_by_asc(*fields)` | Applies ascending ordering. |
| `order_by_desc(*fields)` | Applies descending ordering. |
| `in_random_order()` | Applies random ordering. |
| `without_ordering()` | Removes existing ordering. |

Examples:

```python
products = Product.objects.order_by("name")

products = Product.objects.order_by_asc("price")

products = Product.objects.order_by_desc("created")

products = Product.objects.in_random_order()
```

These methods can be combined with other query operations:

```python
products = (
    Product.where(is_active=True)
    .order_by_desc("created")
)
```

### Queryset composition

Additional methods help compose queries conditionally.

| Method | Description |
|---|---|
| `none_if(condition)` | Returns an empty queryset when the condition is truthy. |
| `filter_if(condition, *args, **kwargs)` | Applies filters only when the condition is truthy. |
| `exclude_if(condition, *args, **kwargs)` | Applies exclusions only when the condition is truthy. |
| `distinct_by(*fields)` | Returns distinct records, optionally using selected fields. |

Examples:

```python
products = Product.objects.filter_if(
    category_id,
    category_id=category_id,
)
```

```python
products = Product.objects.exclude_if(
    include_archived,
    is_archived=True,
)
```

```python
products = Product.objects.none_if(
    not user.has_perm("shop.view_product"),
)
```

Field-specific distinct behaviour depends on database support.

### Pagination

Use `paginate()` to paginate query results.

```python
products = Product.paginate(per_page=20)
```

The default page size is 15 records.

Pagination can also be applied after filtering:

```python
products = (
    Product.where(is_active=True)
    .order_by_desc("created")
    .paginate(20)
)
```

The method returns Django's `Paginator` instance. It does not return a page object automatically.

Use the paginator to retrieve individual pages:

```python
paginator = Product.objects.where(
    is_active=True,
).paginate(20)

page = paginator.get_page(1)

for product in page:
    print(product.name)
```

The returned paginator exposes Django's standard pagination properties and methods.

## Creating Records

Djangospice provides class-level methods for creating records.

### create()

Creates and saves a new record:

```python
product = Product.create(
    name="Laptop",
    price=Decimal("1200.00"),
)
```

### get_or_create()

Retrieves an existing record matching the supplied attributes or creates one when no match exists.

```python
product, created = Product.get_or_create(
    name="Laptop",
    defaults={
        "price": Decimal("1200.00"),
    },
)
```

### update_or_create()

Retrieves a matching record and updates it, or creates a new record when no match exists.

```python
product, created = Product.update_or_create(
    name="Laptop",
    defaults={
        "price": Decimal("1350.00"),
    },
)
```

### first_or_create()

Retrieves the first matching record or creates one when no match exists.

```python
product = Product.first_or_create(
    name="Laptop",
    defaults={
        "price": Decimal("1200.00"),
    },
)
```

Unlike `get_or_create()`, `first_or_create()` returns the model instance directly rather than an `(instance, created)` tuple.

### first_or_new()

Retrieves the first matching record or returns a new, unsaved instance when no match exists.

```python
product = Product.first_or_new(
    name="Laptop",
    defaults={
        "price": Decimal("1200.00"),
    },
)
```

The new instance is not saved automatically.

## Updating Records

Once a model instance has been retrieved, use Django's normal model operations to update it.

```python
product = Product.find(product_id)

product.price = Decimal("1350.00")
product.save()
```

You can also use Django's queryset update operations:

```python
Product.where(is_active=False).update(
    is_active=True,
)
```

The fluent query interface works alongside Django's existing model and queryset operations.

## Model Serialization

Djangospice provides serialization capabilities through `SerializesModels`, which is included in `BaseModel`.

The serialization interface supports:

- Lightweight model references.
- Conversion of model fields into dictionaries.
- JSON representation.
- Construction of unsaved instances from dictionaries.
- Reconstruction of existing model instances from serialized references.

These operations are useful when passing model information between application components or working with the Djangospice serialization system.

### Serializing model references

Use `serialize()` to produce a lightweight reference to a model record.

```python
product = Product.find(product_id)

data = product.serialize()
```

The serialized representation identifies the model by its application label, model name, and primary key.

It does not serialize all the model's fields.

A reference has the following structure:

```json
{
    "__type__": "model_reference",
    "app_label": "shop",
    "model_name": "product",
    "pk": "serialized-primary-key"
}
```

The primary key is processed through the Djangospice serialization protocol.

You can also use `to_reference()` explicitly:

```python
reference = product.to_reference()
```

Both methods produce the lightweight model reference representation.

### Converting models to dictionaries

Use `to_dict()` to convert a model instance into a dictionary of field values.

```python
product = Product.find(product_id)

data = product.to_dict()
```

The method supports several options:

| Argument | Default | Description |
|---|---|---|
| `include` | `None` | Optional collection of field names to include. |
| `exclude` | `None` | Collection of field names to exclude. |
| `depth` | `0` | Current relationship serialization depth. |
| `max_depth` | `1` | Maximum relationship serialization depth. |
| `include_m2m` | `False` | Includes many-to-many field identifiers. |
| `use_natural_keys` | `False` | Includes a natural key when the model provides `natural_key()`. |

**Include selected fields**

```python
data = product.to_dict(
    include=["name", "price"],
)
```

**Exclude fields**

```python
data = product.to_dict(
    exclude=["description"],
)
```

**Include many-to-many relationships**

```python
data = product.to_dict(
    include_m2m=True,
)
```

When enabled, many-to-many relationships are represented by their primary keys.

**Include natural keys**

If the model implements `natural_key()`, you can include its result:

```python
data = product.to_dict(
    use_natural_keys=True,
)
```

The natural key is added under the `natural_key` key.

### Relationship serialization

Foreign key and one-to-one relationships are serialized according to the configured depth.

At the default depth, related objects implementing `SerializesModels` can be represented as nested dictionaries.

```python
data = product.to_dict(
    max_depth=2,
)
```

At the maximum depth, the related object's primary key is serialized instead of expanding the relationship further.

This helps control the size and complexity of serialized model data.

File and image fields are represented using their URLs when available. If a file URL cannot be accessed, the serialized value is `None`.

### Converting models to JSON

Use `to_json()` to obtain a JSON string.

```python
json_data = product.to_json()
```

You can specify indentation:

```python
json_data = product.to_json(indent=4)
```

Additional keyword arguments are passed to `to_dict()`:

```python
json_data = product.to_json(
    indent=4,
    include=["name", "price"],
)
```

JSON serialization rejects non-standard numeric values such as NaN and Infinity.

### Constructing models from dictionaries

Use `from_dict()` to construct a model instance from dictionary data.

```python
data = {
    "name": "Laptop",
    "price": Decimal("1200.00"),
    "is_active": True,
}

product = Product.from_dict(data)
```

The method:

- Accepts concrete model field names and field attribute names.
- Ignores keys that do not correspond to concrete model fields.
- Removes the `natural_key` metadata entry.
- Constructs an unsaved model instance.

It does not create or update database records.

Save the instance explicitly when required:

```python
product = Product.from_dict(data)
product.save()
```

### Reconstructing models from serialized references

Use `from_sdata()` to reconstruct an existing model from its serialized reference.

```python
reference = product.serialize()

restored_product = Product.from_sdata(reference)
```

The method resolves the reference through the Djangospice deserialization system and returns the existing database record.

It checks that the resolved instance belongs to the expected model class and raises a `TypeError` if it does not.

Unlike `from_dict()`, `from_sdata()` resolves an existing record rather than constructing a new unsaved instance.

## Dirty Field Tracking

`BaseModel` includes dirty-field tracking through `DirtyFields`.

Dirty fields are model fields whose current values differ from the values originally loaded from the database.

This is useful when you need to identify which fields have changed before saving an instance.

### Retrieving changed fields

Use `get_dirty_fields()` to retrieve all changed fields:

```python
product = Product.find(product_id)

product.name = "Updated Laptop"
product.price = Decimal("1400.00")

changes = product.get_dirty_fields()
```

The returned dictionary contains the original and current values:

```python
{
    "name": {
        "old": "Laptop",
        "new": "Updated Laptop",
    },
    "price": {
        "old": Decimal("1200.00"),
        "new": Decimal("1400.00"),
    },
}
```

Only fields whose values have changed are included.

### Checking individual fields

Use `is_dirty()` to check whether a particular field has changed:

```python
if product.is_dirty("name"):
    print("The product name has changed.")
```

### Retrieving old and new values

Use `get_old_value()` and `get_new_value()` to retrieve the values of a changed field:

```python
old_name = product.get_old_value("name")

new_name = product.get_new_value("name")
```

These methods return `None` when the requested field is not present in the dirty-field collection.

### Original state

The original state is captured when an existing model instance is initialized and refreshed after a successful `save()`.

Consequently, dirty-field tracking compares the current instance against its stored original state.

Unsaved instances do not have an original database state.

Queryset-level updates, such as `update()`, do not track changes on individual model instances because those operations do not save individual instances.

## File Field Management

`BaseModel` includes `FileFields`, which provides automatic handling of associated files when model instances are updated or deleted.

This applies to Django `FileField` and `ImageField` fields.

### Replacing a file

When an existing instance is saved, Djangospice checks whether its file fields have changed. If an existing file is being replaced or cleared, the old file is removed.

Example:

```python
class Product(Model):
    name = models.CharField(max_length=255)
    image = models.ImageField(
        upload_to="products/",
        blank=True,
        null=True,
    )
```

Updating the image:

```python
product = Product.find(product_id)

product.image = new_image
product.save()
```

The previous file is removed when the file field changes.

### Deleting a record

When a model instance is deleted, its associated files are also removed.

```python
product = Product.find(product_id)

product.delete()
```

The automatic cleanup is implemented for instance-level save and delete operations. Bulk queryset operations do not invoke each instance's overridden `save()` or `delete()` methods.

**Storage consideration:** The implementation uses local filesystem paths to remove files. This behaviour is intended for files accessible through the local filesystem and should be considered when using remote storage backends.

## Model Permissions

Djangospice provides `PermissionModel` for declaring additional model-level permissions.

You can define a `Permissions` class inside a model to declare custom permissions.

```python
class Invoice(Model):

    class Permissions:
        approve = "approve"
        cancel = "cancel"
        issue = "issue"

    number = models.CharField(max_length=50)
    total = models.DecimalField(max_digits=12, decimal_places=2)
```

The permission metaclass adds the declared permissions to the model's Django `Meta.permissions` configuration.

For this example, the generated permission codenames are:

```text
approve_invoice
cancel_invoice
issue_invoice
```

The generated permissions are additional to Django's standard model permissions.

Django's normal permission-checking mechanisms can then be used:

```python
user.has_perm("your_app.approve_invoice")
```

Declaring a permission makes it available to Django's permission system. It does not automatically enforce that permission in views, services, or model operations.

## Versionable Models

`Versionable` is an abstract model that provides version information and activation management.

It can be combined with an application model when records need to maintain different versions.

```python
from djangospice.models import Model, Versionable


class Policy(Model, Versionable):
    name = models.CharField(max_length=255)
    content = models.TextField()
```

The versionable model provides the following fields:

| Field | Description |
|---|---|
| `version_number` | Semantic version number, such as `1.0.0`. |
| `version_year` | Optional year associated with the version. |
| `effective_from` | Optional date from which the version takes effect. |
| `effective_to` | Optional date on which the version expires. |
| `is_active` | Indicates whether the version is active. |

### Version display

Use `version_text` to obtain the formatted version:

```python
policy.version_text
```

When `version_year` is present, the result combines the year and version number.

### Finding versions

`get_active()` retrieves the first active record:

```python
active_policy = Policy.get_active()
```

`get_latest()` retrieves the latest semantic version:

```python
latest_policy = Policy.get_latest()
```

You can pass additional filters:

```python
latest_policy = Policy.get_latest(
    policy_type="academic",
)
```

You can also exclude a particular primary key:

```python
latest_policy = Policy.get_latest(
    exclude_pk=policy.pk,
    policy_type="academic",
)
```

Version comparison uses semantic version parsing rather than ordinary alphabetical sorting.

### Activating and deactivating versions

Use `activate()` and `deactivate()` to change a version's active state:

```python
policy.activate()
```

```python
policy.deactivate()
```

Both methods save the instance after changing `is_active`.

These methods change the state of the individual record. They do not automatically deactivate other versions.

### Incrementing versions

Use `increment_version()` to calculate the next semantic version.

```python
policy.increment_version("patch")
```

Supported bump types are:

| Type | Description |
|---|---|
| `major` | Increments the major version. |
| `minor` | Increments the minor version. |
| `patch` | Increments the patch version. |

For example, a patch increment changes `1.2.3` to `1.2.4`.

If no previous version is found, the initial version is `1.0.0`.

The default bump type is `patch`.

### Custom version filtering

Override `get_version_filter()` when versions should be calculated within a particular group or category.

```python
class Policy(Model, Versionable):
    name = models.CharField(max_length=255)
    policy_type = models.CharField(max_length=50)

    def get_version_filter(self):
        return {
            "policy_type": self.policy_type,
        }
```

This ensures version lookup considers records matching the same policy type.

### Previous versions

Use `get_previous()` to retrieve an earlier record based on its creation timestamp:

```python
previous_policy = policy.get_previous()
```

The optional `index` argument selects an earlier record from the ordered results:

```python
previous_policy = policy.get_previous(index=1)
```

### Version validation

Version numbers are validated using semantic version parsing.

The `save()` implementation runs `full_clean()` before persisting the instance. Invalid semantic version values raise a Django `ValidationError`.

If no version number is provided, the model calculates one automatically using `increment_version()`.

## Option Models

`Option` is an abstract model for reusable option and choice records.

It extends `BaseModel` and `SequenceMixin`, providing common fields and option lookup functionality.

```python
from djangospice.models import Option


class PaymentMethod(Option):
    class Meta:
        ordering = ["seq_number"]
```

The option model provides the following fields:

| Field | Description |
|---|---|
| `name` | Unique option name. |
| `value` | Human-readable option value. |
| `slug` | URL-friendly option identifier. |
| `code` | Optional option code. |
| `description` | Optional description. |
| `is_active` | Indicates whether the option is active. |
| `is_visible` | Indicates whether the option is visible. |

The inherited sequence functionality also provides the sequence field used by the model's default ordering.

### Saving options

When an option is saved:

- Its name is converted to uppercase.
- Its slug is generated from the name.
- If no value is supplied, a human-readable value is generated from the name.

Example:

```python
method = PaymentMethod.objects.create(
    name="mobile_money",
)
```

The resulting values include:

```text
name: MOBILE_MONEY
slug: mobile_money
value: Mobile Money
```

### Retrieving options

Use `get_option()` to retrieve an option by its name, slug, or code:

```python
method = PaymentMethod.get_option("MOBILE_MONEY")
```

The lookup also attempts to generate a slug from the supplied value.

If no matching option exists, an `AttributeError` is raised.

Use `get_value()` when you only need the human-readable value:

```python
value = PaymentMethod.get_value("MOBILE_MONEY")
```

### Retrieving choices

Use `get_choices()` to retrieve all options:

```python
methods = PaymentMethod.get_choices()
```

Use `get_active_choices()` to retrieve options marked as visible:

```python
methods = PaymentMethod.get_active_choices()
```

**Note:** Despite its name, `get_active_choices()` filters by `is_visible=True`, not `is_active=True`.

### Comparing options

Use `equals()` to compare an option against another option instance or a string identifier:

```python
method.equals("MOBILE_MONEY")
```

```python
another_method = PaymentMethod.get_option("BANK_TRANSFER")

method.equals(another_method)
```

When comparing strings, the method checks the option name or resolves the supplied identifier through `get_option()`.

## Working with the Django ORM

The Djangospice model system remains compatible with Django's ORM.

You can continue using standard Django manager and queryset methods:

```python
products = Product.objects.filter(
    is_active=True,
)

product = Product.objects.get(
    pk=product_id,
)
```

The Djangospice manager also exposes the custom queryset methods:

```python
products = Product.objects.where(
    is_active=True,
).where_greater_than(
    "price",
    100,
)
```

You can combine standard Django queryset operations with the fluent interface:

```python
products = (
    Product.query()
    .filter(is_active=True)
    .order_by("-created")
)
```

The Active Record interface is an additional way to work with models, not a replacement for Django's established ORM.

## Summary

Djangospice models provide a consistent foundation for application data.

The `Model` and `BaseModel` abstractions combine common capabilities, while `ActiveRecord` provides a fluent query interface. Additional abstract models and mixins support dirty-field tracking, file management, custom permissions, semantic versioning, option records, and serialization.

Developers retain the flexibility of Django's ORM while gaining additional functionality through Djangospice.