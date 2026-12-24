# Imports and Exports

Djangospice provides a simple way to import and export data in Django applications.

It allows developers to:

- Import records from CSV and Excel files.
- Export Django model records to Excel.
- Generate Excel templates for data entry.
- Provide dropdown options for foreign-key and choice fields.
- Customize the records included in exports.
- Hide selected columns in exported workbooks.
- Run large imports and exports as background jobs.

The feature is designed around Django models, making it easy to add data import and export functionality to existing application workflows.

## Creating a Resource

A resource defines the model fields available for importing and exporting.

Create a resource by extending `BaseResource` and specifying the model and fields.

```python
from djangospice.resources import BaseResource

from apps.students.models import Student


class StudentResource(BaseResource):

    class Meta:
        model = Student

        fields = (
            "student_number",
            "first_name",
            "last_name",
            "email",
        )

        export_data = True
        export_name = "Student Register"
```

This resource can be reused wherever student data needs to be imported or exported.

### Resource options

| Option | Description |
|---|---|
| `model` | Django model associated with the resource. |
| `fields` | Fields included in the import and export. |
| `export_data` | Whether existing records should be included in the export. |
| `export_name` | Name used for the exported workbook. |
| `hidden_fields` | Fields hidden in the main Excel worksheet. |
| `foreign_fields` | Custom querysets for foreign-key fields. |
| `choice_fields` | Custom options for choice fields. |
| `protect` | Enables protection for reference worksheets. |

You can also configure a resource when creating an instance:

```python
resource = StudentResource(
    export_data=True,
    export_name="Student Register",
    hidden_fields=["id"],
)
```

Change its export settings using:

```python
resource.allow_data_export()
resource.set_export_name("Student Register")
```

To exclude existing records:

```python
resource.allow_data_export(False)
```

## Importing Data

Djangospice supports CSV and Excel files.

| Format | Extension |
|---|---|
| CSV | `.csv` |
| Excel | `.xls` |
| Excel | `.xlsx` |

An import file should contain column headings corresponding to the resource fields.

Example CSV:

```csv
student_number,first_name,last_name,email
STU001,John,Doe,john@example.com
STU002,Mary,Doe,mary@example.com
STU003,Peter,Doe,peter@example.com
```

### Importing through a background job

For application workflows, use `ImportJob` to process uploaded files asynchronously.

```python
from djangospice.imports import ImportJob


job = ImportJob(
    resource_path="apps.students.resources.StudentResource",
    file_path=file_path,
    user_id=str(request.user.pk),
)

handle = job.dispatch()
```

The job accepts:

| Argument | Description |
|---|---|
| `resource_path` | Python import path of the resource class. |
| `file_path` | Location of the uploaded file. |
| `user_id` | User initiating the import. |
| `raise_errors` | Whether import errors should be raised. Defaults to `True`. |

The resource path should point to a class extending `BaseResource`.

### Handling import errors

By default, import errors are raised.

You can change this behavior using `raise_errors`:

```python
job = ImportJob(
    resource_path="apps.students.resources.StudentResource",
    file_path=file_path,
    user_id=str(request.user.pk),
    raise_errors=False,
)
```

### Monitoring an import

The returned job handle can be used with the Djangospice job system to monitor the import.

This allows your application to display progress and communicate the result without keeping the original upload request open.

A successful import returns a result containing the number of rows processed and a message.

## Exporting Data

Use `ExportService` to export records using a configured resource.

```python
from djangospice.exports import ExportService


def export_students(request):
    resource = StudentResource(
        export_data=True,
        export_name="Student Register",
    )

    return ExportService(resource).generate_response()
```

The generated workbook is returned as an Excel download.

### Exporting selected records

Override `get_queryset()` in your resource to control which records are exported.

```python
class StudentResource(BaseResource):

    class Meta:
        model = Student
        fields = (
            "student_number",
            "first_name",
            "last_name",
            "email",
        )
        export_data = True

    def get_queryset(self):
        return super().get_queryset().filter(
            is_active=True
        )
```

This example exports only active students.

You can apply any suitable Django queryset filters, including filters based on academic year, department, status, or other business requirements.

## Generating Excel Templates

You can generate an empty Excel workbook for users to populate before importing data.

Set `export_data=False`:

```python
def download_student_template(request):
    resource = StudentResource(
        export_data=False,
        export_name="Student Import Template",
    )

    return ExportService(resource).generate_response()
```

The resulting workbook contains the resource's configured columns without existing student records.

This is useful for:

- Bulk student registration.
- Staff data collection.
- Updating existing records.
- Uploading academic results.
- Importing organizational information.

## Foreign-Key Dropdowns

When a resource includes foreign-key fields, the generated workbook can provide dropdown options for the related records.

For example, a student belongs to a department:

```python
class StudentResource(BaseResource):

    class Meta:
        model = Student
        fields = (
            "student_number",
            "first_name",
            "department",
        )
```

The workbook can include a department dropdown to help users select valid department values.

### Customizing available records

Use `foreign_fields` to provide a custom queryset.

```python
class StudentResource(BaseResource):

    class Meta:
        model = Student
        fields = (
            "student_number",
            "first_name",
            "department",
        )

        foreign_fields = {
            "department": Department.objects.filter(
                is_active=True
            )
        }
```

This limits the available department options to active departments.

Other examples include:

- Available academic programmes.
- Current academic years.
- Active organizational units.
- Approved suppliers.
- Available classrooms.

## Choice-Field Dropdowns

Django model fields with `choices` can also provide dropdown options in generated Excel workbooks.

For example:

```python
class Student(models.Model):

    GENDER_CHOICES = [
        ("M", "Male"),
        ("F", "Female"),
    ]

    gender = models.CharField(
        max_length=1,
        choices=GENDER_CHOICES,
    )
```

Include the field in your resource:

```python
class StudentResource(BaseResource):

    class Meta:
        model = Student
        fields = (
            "student_number",
            "first_name",
            "gender",
        )
```

You can customize the available options through `choice_fields`:

```python
class StudentResource(BaseResource):

    class Meta:
        model = Student
        fields = (
            "student_number",
            "first_name",
            "gender",
        )

        choice_fields = {
            "gender": [
                ("M", "Male"),
                ("F", "Female"),
            ]
        }
```

This is useful when an import or export workflow requires a specific set of choices.

## Customizing Excel Exports

### Export names

Specify a name for the generated workbook:

```python
resource = StudentResource(
    export_data=True,
    export_name="Student Register",
)
```

### Hiding fields

Use `hidden_fields` to hide selected columns in the main worksheet.

```python
class StudentResource(BaseResource):

    class Meta:
        model = Student
        fields = (
            "id",
            "student_number",
            "first_name",
            "last_name",
        )

        export_data = True
        hidden_fields = ["id"]
```

Hidden columns remain part of the workbook. Do not use this option to protect confidential information.

### Protecting reference worksheets

Set `protect=True` to enable protection for reference worksheets.

```python
class StudentResource(BaseResource):

    class Meta:
        model = Student
        fields = (
            "student_number",
            "department",
        )

        protect = True
```

This helps prevent accidental changes to dropdown reference data. It is not a security mechanism.

## Saving Exports

You can save an export instead of returning it directly as a download.

```python
resource = StudentResource(export_data=True)

export_service = ExportService(resource)

file_path = export_service.save(
    folder_path="exports",
)
```

The generated workbook is saved using Django's configured default storage.

To use a UUID filename:

```python
file_path = export_service.save(
    folder_path="exports",
    use_uuid=True,
)
```

Get the file URL using Django storage:

```python
from django.core.files.storage import default_storage

file_url = default_storage.url(file_path)
```

The resulting URL depends on your storage configuration.

## Background Export Jobs

For larger exports, use `ExportJob` to generate and save the workbook asynchronously.

```python
from djangospice.exports import ExportJob


resource = StudentResource(
    export_data=True,
    export_name="Student Register",
)

job = ExportJob(
    resource=resource,
    user_id=str(request.user.pk),
    rename_file=True,
)

handle = job.dispatch()
```

The job accepts:

| Argument | Description |
|---|---|
| `resource` | Configured resource instance. |
| `user_id` | User initiating the export. |
| `rename_file` | Whether to use a UUID filename. |

After successful completion, the job returns a result containing the generated file URL and a completion message.

Your application can use the job handle to monitor the operation and provide a download link when the export is ready.

## Complete Example

The following example brings together resource definition, Excel template generation, data export, and background importing.

### Define the resource

```python
from djangospice.resources import BaseResource

from apps.students.models import Student, Department


class StudentResource(BaseResource):

    class Meta:
        model = Student

        fields = (
            "student_number",
            "first_name",
            "last_name",
            "gender",
            "department",
            "email",
        )

        export_data = True
        export_name = "Student Register"

        foreign_fields = {
            "department": Department.objects.filter(
                is_active=True
            )
        }
```

### Export student records

```python
from djangospice.exports import ExportService


def export_students(request):
    resource = StudentResource(
        export_data=True,
    )

    return ExportService(resource).generate_response()
```

### Download an import template

```python
def download_student_template(request):
    resource = StudentResource(
        export_data=False,
        export_name="Student Import Template",
    )

    return ExportService(resource).generate_response()
```

### Import uploaded student data

```python
from djangospice.imports import ImportJob


def import_students(request):
    uploaded_file = request.FILES["file"]

    file_path = save_import_file(uploaded_file)

    job = ImportJob(
        resource_path="apps.students.resources.StudentResource",
        file_path=file_path,
        user_id=str(request.user.pk),
    )

    return job.dispatch()
```

### Export student records asynchronously

```python
from djangospice.exports import ExportJob


def export_students_async(request):
    resource = StudentResource(
        export_data=True,
    )

    job = ExportJob(
        resource=resource,
        user_id=str(request.user.pk),
        rename_file=True,
    )

    return job.dispatch()
```

## Best Practices

- Define resources within the Django application that owns the model.
- Reuse resource definitions across different views and workflows.
- Explicitly specify the fields users should import and export.
- Generate templates to guide users when preparing bulk data.
- Use custom querysets to limit foreign-key dropdown options.
- Use background jobs for large imports and exports.
- Validate uploaded data before using it in important business workflows.
- Use unique filenames for uploaded files.
- Protect export views and generated files with appropriate permissions.
- Do not rely on hidden columns or worksheet protection to secure sensitive data.

## Summary

Djangospice makes data import and export a reusable part of Django application development.

Define a resource once and use it to:

- Import CSV and Excel files.
- Export model records.
- Generate empty Excel templates.
- Provide foreign-key and choice dropdowns.
- Customize exported records and workbook presentation.
- Save generated workbooks.
- Run imports and exports as background jobs.

This approach keeps data exchange consistent across the application while allowing each resource to reflect the needs of its associated Django model.