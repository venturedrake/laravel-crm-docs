# Organisations

[[toc]]

## Overview

Organisations represent companies or business entities. An organisation can have multiple [People](/people) associated with it, and can be linked to [Leads](/leads), [Deals](/deals), [Orders](/orders), and other entities. The organisation name supports optional encryption for privacy.

**Model:** `VentureDrake\LaravelCrm\Models\Organization`
**Table:** `{prefix}organizations` (default: `crm_organizations`)

## Attributes

| Attribute | Type | Description |
|---|---|---|
| `external_id` | `string` | UUID used in URLs (auto-generated) |
| `name` | `string` | Organisation name — encryptable |
| `description` | `text` | Notes |
| `annual_revenue` | `integer` | Annual revenue (stored in cents) |
| `total_money_raised` | `integer` | Total funding raised (stored in cents) |
| `number_of_employees` | `integer` | Employee count |
| `organization_type_id` | `integer` | Organisation type |
| `timezone_id` | `integer` | Timezone |
| `user_owner_id` | `integer` | Owner user |

> **Note:** Money fields (`annual_revenue`, `total_money_raised`) are stored in cents. The `name` field is encrypted at rest when `encrypt_db_fields` is enabled.

## Relationships

| Method | Type | Related Model | Description |
|---|---|---|---|
| `people()` | `hasMany` | `Person` | Associated people |
| `deals()` | `hasMany` | `Deal` | Associated deals |
| `emails()` | `morphMany` | `Email` | Email addresses |
| `phones()` | `morphMany` | `Phone` | Phone numbers |
| `addresses()` | `morphMany` | `Address` | Physical addresses |
| `labels()` | `morphToMany` | `Label` | Labels/tags |
| `contacts()` | `morphMany` | `Contact` | Contact records |
| `client()` | `morphOne` | `Customer` | v1 leftover; throws a `QueryException` — see [Customers](/customers#from-other-models) |
| `organizationType()` | `belongsTo` | `OrganizationType` | Type classification |
| `timezone()` | `belongsTo` | `Timezone` | Timezone |
| `ownerUser()` | `belongsTo` | `User` | Owner |

## Related Contacts

Since 2.5.0, saving a lead, deal, quote, order, invoice or purchase order with both a contact person and an organization links the two as related contacts, so each one lists the other on its show page. See [People → Related contacts](/people#related-contacts).

## Helper Methods

| Method | Returns | Description |
|---|---|---|
| `getPrimaryEmail()` | `Email\|null` | Primary email address |
| `getPrimaryPhone()` | `Phone\|null` | Primary phone number |
| `getPrimaryAddress()` | `Address\|null` | Primary address |
| `getBillingAddress()` | `Address\|null` | Billing address (type 5) |
| `getShippingAddress()` | `Address\|null` | Shipping address (type 6) |

## Creating an Organisation

```php
use VentureDrake\LaravelCrm\Models\Organization;

$org = Organization::create([
    'name' => 'Acme Corp',
    'description' => 'Software company',
    'annual_revenue' => 1000000, // Stored in cents
    'user_owner_id' => auth()->id(),
]);
```

## Annual Revenue

Since 2.7.3 the annual revenue input on the organization form saves its value ([#156](https://github.com/venturedrake/laravel-crm/issues/156)). The money input threw on load because the currency script it needs was not bundled, so the value never reached the server. The fix ships in the rebuilt `app-*.js`, so it only applies once `php artisan laravelcrm:upgrade` (or the composer hook) has republished the assets. See the [Upgrade Guide](/upgrading#assets-rebuilt).

The form prefix and the show page use the CRM currency rather than always showing `$` ([#155](https://github.com/venturedrake/laravel-crm/issues/155)). An organization with no revenue opens the edit form with the field empty rather than `0`, so saving it leaves `annual_revenue` `null`. A published `organization-form` or `organization-show` view keeps the `$` until you re-publish it.

## Importing

Since 2.7.3 the **Download sample CSV** button on the import page downloads the file ([#153](https://github.com/venturedrake/laravel-crm/issues/153)). Before, Livewire's `wire:navigate` fetched the CSV and replaced the page with it. The same fix applies to the [people](/people#importing) and [user](/users#importing) import pages. A published `livewire/organizations/organization-import.blade.php` keeps the old behaviour until you re-publish it.

## Validation and Deleting

Since 2.7.0 the organization form, and the lead, deal, quote and order forms that can create one, check the format of email addresses and phone numbers. See [People → Email and Phone Validation](/people#email-and-phone-validation).

Deleting an organization warns which records still link to it. Those records stay, and show the organization as "Name (deleted)".

## Searching & Filtering

Searchable by `name`. Filterable by `user_owner_id` and `labels.id`. Sortable by `id`, `name`, `created_at`, and `updated_at`.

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
| `HasCrmUserRelations` | Standard user tracking relations |
