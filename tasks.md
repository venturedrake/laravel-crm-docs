# Tasks

[[toc]]

## Overview

Tasks are assignable to-do items that can be attached to any CRM entity (leads, deals, people, organisations, etc.) via a polymorphic relationship. They support an optional start time, a due date, completion tracking, and optional email/SMS reminder notifications.

**Model:** `VentureDrake\LaravelCrm\Models\Task`
**Table:** `{prefix}tasks` (default: `crm_tasks`)

## Attributes

| Attribute | Type | Description |
|---|---|---|
| `external_id` | `string` | UUID used in URLs (auto-generated) |
| `name` | `string` | Task title |
| `description` | `text` | Optional detailed description, shown escaped with its line breaks kept |
| `start_at` | `datetime` | Optional start date and time, so a task can describe a window rather than only a deadline |
| `due_at` | `datetime` | When the task is due |
| `completed_at` | `datetime` | When the task was marked complete |
| `reminder_email` | `boolean` | Send an email reminder before the due date |
| `reminder_sms` | `boolean` | Send an SMS reminder before the due date |
| `taskable_type` | `string` | Polymorphic parent type |
| `taskable_id` | `integer` | Polymorphic parent ID |
| `user_owner_id` | `integer` | User responsible for the task. `null` means Unallocated |
| `user_assigned_id` | `integer` | User the task is assigned to. `null` means Unallocated |

> **Note:** Before 2.7.0 task descriptions were echoed unescaped, so a description containing markup ran script for every user who opened the record. They are now escaped with line breaks kept. A published `livewire/tasks/task-item.blade.php` keeps the old behaviour until you re-publish it. See [Security → Stored Markup Escaping](/security#stored-markup-escaping).

## Relationships

| Method | Type | Related Model | Description |
|---|---|---|---|
| `taskable()` | `morphTo` | `Lead\|Deal\|Person\|*` | The entity this task belongs to |
| `activity()` | `morphOne` | `Activity` | Activity record on the parent entity's timeline |
| `ownerUser()` | `belongsTo` | `User` | Task owner |
| `assignedToUser()` | `belongsTo` | `User` | Assigned user |
| `createdByUser()` | `belongsTo` | `User` | Creator |
| `updatedByUser()` | `belongsTo` | `User` | Last updater |

## Usage

Tasks are created from the activity timeline on any entity's detail page. They appear in the **Activity** section of the CRM and can be filtered to show only tasks.

`start_at` is surfaced alongside `due_at` on the create and edit form, on the inline task item, in the related-task list and on the show page.

> **Note:** `start_at` is optional. When one is supplied, `due_at` is validated as `after_or_equal:start_at`. When it is not, that rule is dropped rather than defaulting the start to `now()`, which would otherwise forbid an entirely valid past due date.

```php
use VentureDrake\LaravelCrm\Models\Task;

// Create a task attached to a lead
$task = Task::create([
    'name'           => 'Follow up call',
    'description'    => 'Call to discuss proposal',
    'start_at'       => now()->addDay(),
    'due_at'         => now()->addDays(2),
    'reminder_email' => true,
    'user_assigned_id' => $user->id,
]);

$task->taskable()->associate($lead)->save();
```

## Owner and Assignee

The owner and assignee selects list the CRM users plus **Unallocated**. A select cannot send `null`, so Unallocated is sent as the ID `0` (`Support\UserOption::UNALLOCATED`). `UserOption::id()` turns `0`, or an empty value, into `null` before the task is saved, on every save path: `TaskService`, `TaskEdit`, `TaskItem`, `TaskRelated` and `HasTaskCommon`. Any other ID must pass `exists:users,id`, so an unknown ID fails validation instead of hitting the `users` foreign key. When a task has no owner or assignee, the edit forms preselect Unallocated.

Before 2.7.5 the `0` was saved as-is and the foreign key rejected it, so a task could not be saved as Unallocated ([#158](https://github.com/venturedrake/laravel-crm/issues/158)). See the [Upgrade Guide](/upgrading#unallocated-tasks-save-again).

## Times and Timezones

`start_at` and `due_at` come from `datetime-local` inputs and are stored as wall-clock time in the CRM timezone (the `timezone` setting under **Settings → General**). Since 2.7.3 `Task` casts both columns with `Casts\CrmLocalDateTime`, which reads them back in the CRM timezone (`Support\CrmTimezone`), so relative times such as "due in 2 hours" and the overdue badges are correct. The dashboard's upcoming and overdue tasks compare against the CRM clock too ([#154](https://github.com/venturedrake/laravel-crm/issues/154)).

Before 2.7.3 the times were read in the app timezone, so on an install where the two timezones differ they were off by the difference. Stored data is not changed by the fix. See the [Upgrade Guide](/upgrading#task-times-are-read-in-the-crm-timezone).

## Reminders

When `reminder_email` or `reminder_sms` is set, the `laravelcrm:reminders` command (scheduled every minute) sends the relevant notification before the task's `due_at` time. Since 2.7.3 the command reads its reminder window off the CRM clock, so task, call, meeting and lunch reminders fire on time when the CRM timezone differs from the app timezone.

## Traits

| Trait | Description |
|---|---|
| `SoftDeletes` | Soft delete support |
| `BelongsToTeams` | Multi-tenant team scoping |
| `HasCrmFields` | Custom field support |
| `SearchFilters` | Search and filter capabilities |

