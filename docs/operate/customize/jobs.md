# Jobs/Automated tasks

_Introduced in v13_


A job is a wrapper around a `Celery` task that can be scheduled, run on demand, and managed via the administration interface. You can also monitor the execution status of each job, run history, and logs.

## Scheduler

### Running the schedulers in development (standard approach)

In development, `invenio-cli run` starts both Celery beats by default: the **Task Scheduler** and the **Invenio Jobs Scheduler**.

- `invenio-cli run` (equivalent to `invenio-cli run all`, the default) starts both schedulers together with the other services. No extra setup is needed.
- `invenio-cli run worker` starts the **Celery worker** and, by default, both the **Invenio Jobs Scheduler** and the **Task Scheduler** as well.

The behavior is controlled by the `--celery-schedulers/--no-celery-schedulers` flag of `invenio-cli run [all|worker]`. It decides whether the Celery beats, i.e. the **Invenio Jobs Scheduler** and the **Task Scheduler**, are started. The flag is **enabled by default** (`--celery-schedulers`) for both `all` and `worker`.

If you want to run more workers (for example, an additional auxiliary worker to improve performance), start every additional worker with the `--no-celery-schedulers` flag:

```bash
invenio-cli run worker --no-celery-schedulers
```

This starts only the Celery worker, **without the Invenio Jobs Scheduler and without the Task Scheduler**. This is important: running more than one instance of the same scheduler would enqueue every task or job multiple times (duplicate runs).

> **Info:** In the background, `invenio-cli` runs the Celery beat commands shown below, one for each scheduler. You normally do not need to run them yourself.

### The two schedulers

The two schedulers differ in the Celery beat scheduler class they are started with:

| Name | Celery beat started with | What it enqueues | Name in sourcecode (invenio-cli) |
|------|--------------------------|------------------|------------------|
| **Task Scheduler** | the default Celery scheduler class | The fixed periodic tasks of the system, such as housekeeping, cleanup, statistics, notifications, indexation, etc. | `run_task_scheduler` |
| **Invenio Jobs Scheduler** | the custom scheduler class `invenio_jobs.services.scheduler:RunScheduler` | The scheduled jobs stored in the database, which administrators can create, enable, disable and schedule via the administration interface or REST API. | `run_jobs_scheduler` |

> **Note:** What you need running depends on the use case:
>
> - **Periodic system tasks** need the **Task Scheduler** and a **Celery worker**.
> - **Scheduled jobs** need the **Invenio Jobs Scheduler** and a **Celery worker**.
> - **On-demand jobs** need only a **Celery worker**.

### Alternative: running the schedulers manually
As a non-standard alternative in development, for example when you do not use `invenio-cli`, you can run each scheduler directly from a terminal, in a separate shell or container.

The **Invenio Jobs Scheduler** is the Celery beat started with the custom scheduler class:

```bash
celery -A invenio_app.celery beat -l INFO --scheduler invenio_jobs.services.scheduler:RunScheduler
```

The **Task Scheduler** is the Celery beat started with the default scheduler class, i.e. the same command without the `--scheduler` option:

```bash
celery -A invenio_app.celery beat -l INFO
```

The `-l INFO` flag sets the logging level to `INFO`. You can adjust the logging level (e.g., `DEBUG`, `WARNING`, `ERROR`) based on your needs, and the logs will reflect the level you set.

## How to create a new job
This guide walks developers through implementing a new job using the engine provided by the `invenio-jobs` module. Jobs are asynchronous tasks that can be triggered from the admin UI or REST API. They run using Celery and support logging, argument validation, and result tracking.

### Prerequisites

- Python development environment set up with InvenioRDM.
- Understanding of Celery tasks and entry points.
- Access to an InvenioRDM instance with administrator rights.
- A running **Celery worker**, plus the **Invenio Jobs Scheduler**.

### 1. Define Your Celery Task

Create your actual business logic as a Celery task:

```python
from celery import shared_task
from your_package import get_records_with_expired_embargoes, lift_embargo, reindex_records

@shared_task
def update_expired_embargoes(since=None, **kwargs):
    """Update and reindex records with expired embargoes."""
    records = get_records_with_expired_embargoes(since)
    for record in records:
        lift_embargo(record)
    reindex_records(records)
```

#### Error Handling and Logging

- Use `current_app.logger` for logs visible in the UI.
- Raise `TaskExecutionPartialError` to mark a job as partially successful.

```python
from invenio_jobs.errors import TaskExecutionPartialError
raise TaskExecutionPartialError("Processed 80%, 10 records failed.")
```

### 2. Create a Job Class

Use `JobType` to define a job that wraps your task. This crucial step ensures that your task appears as an selectable option when you choose what job to run within the UI.
You can inherit directly or use the `create()` helper.

```python
from invenio_jobs.jobs import JobType

class UpdateEmbargoesJob(JobType):
    id = "update_expired_embargoes"
    title = "Update expired embargoes"
    description = "Lift and reindex expired embargoes."
    task = update_expired_embargoes

    @classmethod
    def build_task_arguments(cls, job_obj, since=None, **kwargs):
        return {"since": since}
```

To include custom fields in the admin form, define a Marshmallow schema:

```python
from marshmallow import fields, validate
from invenio_jobs.jobs import PredefinedArgsSchema

class ExportEmbargoSchema(PredefinedArgsSchema):
    dry_run = fields.Boolean(
        required=False,
        missing=False,
        metadata={"description": "If true, no changes will be persisted."}
    )

class UpdateEmbargoesJob(JobType):
    id = "update_expired_embargoes"
    title = "Update expired embargoes"
    description = "Lift and reindex expired embargoes."
    task = update_expired_embargoes
    arguments_schema = ExportEmbargoSchema

    @classmethod
    def build_task_arguments(cls, job_obj, since=None, dry_run=False, **kwargs):
        return {
            "since": since,
            "dry_run": dry_run
        }
```

### 3. Register Your Job and Task

In your project file, register the task and job using entry points:


=== "pyproject.toml"

    ```toml
    [project.entry-points."invenio_celery.tasks"]
    mysite_tasks = "mysite.tasks"

    [project.entry-points."invenio_jobs.jobs"]
    update_expired_embargoes = "mysite.jobs:UpdateEmbargoesJob"
    ```

=== "setup.cfg"

    ```ini
    [options.entry_points]
    invenio_celery.tasks =
        mysite_tasks = mysite.tasks

    invenio_jobs.jobs =
        update_expired_embargoes = mysite.jobs:UpdateEmbargoesJob
    ```

!!! tip

    **Note (local development only):** If you're developing locally and have modified `pyproject.toml`/`setup.cfg`, remember to re-run `pip install -e ./site` (preceded by `uv run` or `pipenv run` as appropriate) so that entry point changes take effect.

### 4. Run and Monitor Jobs

Once your instance is restarted:

- Navigate to the **Admin Panel → Jobs**.
- Click **Create Job** and fill in the fields:
    - Title and description.
    - Select the task (e.g. `Update Expired Embargoes`).
    - Choose the queue (a default queue should exist if jobs are enabled).
- After saving, you can trigger the job immediately or schedule it.
- You can also inspect previous runs and access detailed logs.

### Tips

- Make your tasks **idempotent** if they might be run concurrently.
- Jobs and their runs are stored in the database, with status, arguments, and logs recorded for traceability.
- Admins only: only superusers can run jobs.
- See [Job system design](../../maintenance/internals/jobs.md) for an explanation of how the system works internally.

## Email Notification Templates

Job notification emails use Jinja2 templates that can be customized to match your instance's branding and requirements. The templates are designed to be user-friendly and provide clear information about job execution outcomes.

### Available Templates

The notification system uses three templates:

- `invenio_jobs/emails/base.html` - Base email template with header and footer
- `invenio_jobs/emails/run_notification.html` - HTML email body for job run notifications
- `invenio_jobs/emails/run_notification.txt` - Plain text email body for job run notifications

### Customizing Templates

To customize the email templates for your instance, override them in your instance's templates directory:

1. Create the templates directory structure in your instance:
   ```bash
   mkdir -p templates/semantic-ui/invenio_jobs/emails
   ```

2. Copy the templates you want to customize from the `invenio-jobs` module to your instance templates directory.

3. Modify the templates to match your instance's branding, adding custom styling, logos, or additional information as needed.

### Template Context

The notification templates receive the following context variables:

- `job` - The Job object containing job metadata (name, description, etc.)
- `run` - The JobRun object with execution details (status, started_at, finished_at, etc.)
- `config` - Application configuration for accessing site settings
- `admin_url` - Direct link to view the run details in the admin panel

### Example Customization

Here's an example of how to customize the HTML notification template:

```html+jinja
{% extends "invenio_jobs/emails/base.html" %}

{% block content %}
<div style="padding: 20px;">
  <h2>Job Run Notification: {{ job.title }}</h2>

  <p>The job "{{ job.title }}" has completed with status:
    <strong style="color: {% if run.status == 'SUCCESS' %}green{% else %}red{% endif %};">
      {{ run.status }}
    </strong>
  </p>

  <p>Started: {{ run.started_at }}</p>
  <p>Finished: {{ run.finished_at }}</p>

  <p><a href="{{ admin_url }}">View full details in admin panel</a></p>
</div>
{% endblock %}
```

!!! info

    For information on how to configure job notifications, see [Job Notifications](../../use/administration.md#job-notifications).
