# People

[[toc]]

## Overview

People represent individual contacts in the CRM. A person can belong to an [Organisation](/organizations) and be associated with [Leads](/leads) and [Deals](/deals). Personal fields support optional encryption for privacy.

**Model:** `VentureDrake\LaravelCrm\Models\Person`
**Table:** `{prefix}people` (default: `crm_people`)

## Attributes

| Attribute | Type | Description |
|---|---|---|
| `external_id` | `string` | UUID used in URLs (auto-generated) |
| `title` | `string` | Title (Mr, Mrs, etc.) — encryptable |
| `first_name` | `string` | First name — encryptable |
| `middle_name` | `string` | Middle name — encryptable |
| `last_name` | `string` | Last name — encryptable |
| `maiden_name` | `string` | Maiden name — encryptable |
| `birthday` | `date` | Date of birth |
| `description` | `text` | Notes |
| `organization_id` | `integer` | Parent organisation |
| `user_owner_id` | `integer` | Owner user |

> **Note:** Fields marked "encryptable" are encrypted at rest when `encrypt_db_fields` is enabled in the [configuration](/configuration).

## Computed Attributes

### name

Returns the full name (`first_name last_name`).

```php
$person->name; // "John Smith"
```

## Relationships

| Method | Type | Related Model | Description |
|---|---|---|---|
| `organization()` | `belongsTo` | `Organization` | Parent organisation |
| `deals()` | `hasMany` | `Deal` | Associated deals |
| `emails()` | `morphMany` | `Email` | Email addresses |
| `phones()` | `morphMany` | `Phone` | Phone numbers |
| `addresses()` | `morphMany` | `Address` | Physical addresses |
| `labels()` | `morphToMany` | `Label` | Labels/tags |
| `contacts()` | `morphMany` | `Contact` | Contact records |
| `client()` | `morphOne` | `Customer` | v1 leftover; throws a `QueryException` — see [Customers](/customers#from-other-models) |
| `ownerUser()` | `belongsTo` | `User` | Owner |

## Related Contacts

The **Related organizations** card on a person's show page, and the **Related people** card on an organization's, list `Contact` records reached via `contacts()`. A link is stored in both directions, one row on each side.

Since 2.5.0, saving a lead, deal, quote, order, invoice or purchase order with both a contact person and an organization links them as related contacts, so each lists the other. This applies whether the person and organization are new or picked from the autocomplete. `PersonService::linkToOrganization()` makes the link:

```php
app(\VentureDrake\LaravelCrm\Services\PersonService::class)
    ->linkToOrganization($person, $organization);
```

- **An existing link is not duplicated.** Each side is a `firstOrCreate()`.
- **Nothing is unlinked.** Changing the person or organization on a record keeps the old link.
- **There is no backfill.** Records saved before 2.5.0 stay unlinked until they are saved again.

Before 2.5.0, saving such a record never linked the two ([#94](https://github.com/venturedrake/laravel-crm/issues/94)).

## Helper Methods

| Method | Returns | Description |
|---|---|---|
| `getPrimaryEmail()` | `Email\|null` | Primary email address |
| `getPrimaryPhone()` | `Phone\|null` | Primary phone number |
| `getPrimaryAddress()` | `Address\|null` | Primary address |

## Creating a Person

```php
use VentureDrake\LaravelCrm\Models\Person;

$person = Person::create([
    'first_name' => 'John',
    'last_name' => 'Smith',
    'organization_id' => $organization->id,
    'user_owner_id' => auth()->id(),
]);

// Add an email
$person->emails()->create([
    'address' => 'john@example.com',
    'type' => 'work',
    'primary' => true,
]);

// Add a phone number
$person->phones()->create([
    'number' => '+1234567890',
    'type' => 'work',
    'primary' => true,
]);
```

## Email and Phone Validation

Since 2.7.0 the person, organization, lead, deal, quote and order forms check the format of email addresses and phone numbers, and so do the person, organization, lead and deal [API](/api#conventions) endpoints. Two rules in `VentureDrake\LaravelCrm\Http\Rules` do the checking:

| Rule | Accepts |
|---|---|
| `ContactEmail` | An address that passes `email:rfc`. The domain is never looked up in DNS. |
| `PhoneNumber` | Digits, spaces and `+ - ( ) .`, with an optional `ext` or `x` extension, and at least six digits before any extension. |

An address or number already saved on the record passes as it is, so a value that predates these rules or came from an import does not block an unrelated edit. Stored values are not changed.

A person created from a lead, deal, quote or order form saves their email with the **work** type ([#144](https://github.com/venturedrake/laravel-crm/issues/144)). Before, it had no type, which then blocked unrelated edits on the person form.

## Importing

Since 2.7.3 the **Download sample CSV** button on the people import page downloads the file ([#153](https://github.com/venturedrake/laravel-crm/issues/153)). Before, Livewire's `wire:navigate` fetched the CSV and replaced the page with it. A published `livewire/people/person-import.blade.php` keeps the old behaviour until you re-publish it. See the [Upgrade Guide](/upgrading#views-changed-in-273).

## Deleting a Person

Since 2.7.0, deleting a person warns which records still link to them. Those records stay, and show the contact as "Name (deleted)". The same applies to [organizations](/organizations).

The person show page formats the birthday with the `date_format` setting.

## Searching & Filtering

Searchable by `first_name`, `middle_name`, `last_name`, and `maiden_name`. Filterable by `user_owner_id` and `labels.id`. Sortable by `id`, `first_name`, `last_name`, `created_at`, and `updated_at`.

## Traits

| Trait | Description |
|---|---|
| `SoftDeletes` | Soft delete support |
| `LaravelEncryptableTrait` | Field-level encryption |
| `BelongsToTeams` | Multi-tenant team scoping |
| `HasCrmFields` | Custom field support |
| `SearchFilters` | Search and filter capabilities |
| `Sortable` | Column sorting |
| `HasCrmActivities` | Activity timeline tracking |
| `HasGlobalSettings` | Global settings access |
