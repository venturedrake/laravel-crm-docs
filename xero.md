# Xero

[[toc]]

## Overview

Laravel CRM integrates with [Xero](https://www.xero.com/) accounting software to synchronise contacts, products, invoices, and purchase orders between the two systems. The integration is powered by the [`dcblogdev/laravel-xero`](https://github.com/dcblogdev/laravel-xero) package.

## Requirements

- A Xero account with API access.
- The `dcblogdev/laravel-xero` package, installed by your application (see below).
- Xero OAuth2 credentials (Client ID and Client Secret) from the [Xero Developer Portal](https://developer.xero.com/).

Since 2.4.5, Laravel CRM only *suggests* `dcblogdev/laravel-xero`. It does not require it. Install it yourself:

```bash
composer require dcblogdev/laravel-xero:1.1.3
```

> **Important:** No published version of `dcblogdev/laravel-xero` allows `guzzlehttp/guzzle` 8 (1.1.3 requires `^6|^7`, later releases `^7.9.3`), so installing it **pins your app to Guzzle 7**. A stock Laravel 13.32+ app resolves Guzzle 8, so you have to choose between Xero sync and Guzzle 8 until upstream ships a Guzzle 8 release. Upgrading an existing install? Add the package in the same deploy as the upgrade — see [Upgrading to 2.4.5](/upgrading#upgrading-to-245).

### When the package is not installed

Without `dcblogdev/laravel-xero`, the CRM runs normally and the Xero integration is inert:

- **Settings → Integrations → Xero** shows an alert naming the missing package in place of the **Connect** button.
- The connect and disconnect routes stay registered, so links to them still resolve, but they redirect back to the settings screen.
- `php artisan laravelcrm:xero` exits non-zero and prints the install command.
- Product, invoice and purchase-order sync is a no-op, and the `XeroToken` observer and `XeroTenant` middleware are not registered.
- Stored tokens and `crm_xero_*` rows are kept. Installing the package restores the connection without re-authorising, as long as the stored refresh token has not expired while the package was gone (nothing runs `xero:keep-alive` in that time).

There is no banner, so the settings screen is the only place this shows in the UI. The exception is the scheduler: if you still have a published `config/xero.php` with Xero credentials set, the [scheduled syncs](#scheduled-syncs) are still registered and fail on every run. If you are dropping Xero, remove `XERO_CLIENT_ID` and `XERO_CLIENT_SECRET` from your `.env`.

Every entry point checks `VentureDrake\LaravelCrm\Support\XeroIntegration` first. Use `XeroIntegration::installed()` to check that the package is present, and `XeroIntegration::connected()` to check that it is present *and* connected. Use them in your own code in place of `\Dcblogdev\Xero\Facades\Xero::isConnected()`, which is a fatal `Class not found` when the package is absent.

## Configuration

### 1. Set Environment Variables

Add your Xero OAuth2 credentials to your `.env` file:

```env
XERO_CLIENT_ID=your-client-id
XERO_CLIENT_SECRET=your-client-secret
XERO_REDIRECT_URI=https://yoursite.com/xero/callback
```

### 2. Publish Xero Config

Publish the Xero package configuration if you haven't already:

```bash
php artisan vendor:publish --provider="Dcblogdev\Xero\XeroServiceProvider" --tag=config
```

Keep the `--tag=config`. Without it, the Xero package also publishes its own `create_xero_tokens_table` migration with the current timestamp. Laravel CRM already creates `xero_tokens` with its own migration, so the next `php artisan migrate` (or `laravelcrm:update`) fails with `Table 'xero_tokens' already exists`. If that has happened, delete the newer `*_create_xero_tokens_table.php` from `database/migrations` (the one that was never run) and migrate again.

## Connecting to Xero

Navigate to **Settings → Integrations → Xero** in the CRM interface. Click the **Connect** button to initiate the OAuth2 flow. You will be redirected to Xero to authorize the connection. Once authorized, you will be redirected back to the CRM with an active connection.

The connected Xero organisation name is displayed on the integration page once authenticated. Before 2.7.0 the page threw a jQuery error and showed no organisation name when connected ([#145](https://github.com/venturedrake/laravel-crm/issues/145)).

To disconnect, click the **Disconnect** button on the same page.

## Sync Settings

Once connected, the Xero integration page provides toggle switches to enable or disable syncing for each data type:

| Setting | Description |
|---|---|
| **Sync Contacts** | Sync Xero contacts as CRM organisations and people |
| **Sync Products** | Sync Xero items as CRM products |
| **Create Invoices** | Send each new invoice to Xero as it is saved (`xero_invoices`) |
| **Create Purchase Orders** | Send each new purchase order to Xero as it is saved (`xero_purchase_orders`, since 2.7.6) |

Toggle the settings on or off and click **Save changes**.

**Create Invoices** and **Create Purchase Orders** count as **on** until they are saved off, and the page shows them that way. Before 2.7.6 the invoice toggle had no effect (every new invoice was pushed) and the page showed it off until saved. So if you saved the page with it off on an earlier release, invoices stop being pushed when you upgrade to 2.7.6. See [Pushing invoices and purchase orders](#pushing-invoices-and-purchase-orders).

## Syncing Data

Data synchronisation is performed via the Artisan command:

```bash
php artisan laravelcrm:xero {model}
```

Where `{model}` is one of: `contacts`, `products`, `quotes`, or `invoices`.

### Contacts Sync

```bash
php artisan laravelcrm:xero contacts
```

When contacts sync is enabled, this command:

- Fetches all contacts from Xero.
- Creates or updates a CRM **Organisation** for each Xero contact, matched by Xero Contact ID.
- If the Xero contact has a first name or last name, creates or updates a CRM **Person** linked to the organisation.
- Syncs the contact's email address as the person's primary work email.
- Stores the Xero Contact ID mapping in the `xero_contacts` and `xero_people` tables for future syncs.

The organisation owner is set to the user configured as `crm_owner` in the `laravel-crm` config.

### Products Sync

```bash
php artisan laravelcrm:xero products
```

When products sync is enabled, this command:

- Fetches all items from Xero.
- Creates or updates a CRM **Product** for each Xero item, matched by Xero Item ID.
- Syncs product code, name, description, purchase/sales account codes, tax rate, and unit price.
- **Two-way sync:** CRM products that don't exist in Xero (but have a product code) are automatically pushed to Xero.
- Stores the Xero Item ID mapping in the `xero_items` table.

The unit price pushed to Xero is the product's own price. Before 2.5.0 the push read the first matching row in `crm_product_prices`, and that table also holds [variation](/product-variations) prices, so a variation's price could be sent as the product's.

## Pushing Invoices and Purchase Orders

When Xero is connected and the matching setting is on, a new invoice or purchase order is sent to Xero as an `AUTHORISED` document, as the last step of saving it. Editing a document never sends it again. Since 2.7.6 the push runs inside the save's database transaction, so the CRM and Xero either both have the document or neither does:

| What happens | Result |
|---|---|
| Xero accepts it | Saved, with its `XeroInvoice` / `XeroPurchaseOrder` record |
| Xero rejects it (a validation error) | Nothing is saved: not the document, its lines, a person or organisation typed in on the form, or its custom field values. The form keeps what was entered and shows Xero's reason next to **Save**, for example *The invoice wasn't saved. Xero rejected it: Item code 'ADM-179' is not valid.* |
| Xero cannot be reached, the token has expired, or Xero returns a server error | Nothing is saved. The form shows *Something went wrong sending it to Xero. Check the Xero connection.* and the error is reported to your exception handler |
| The organisation has no Xero contact, or there is no organisation | Refused before Xero is called. A new organisation has no Xero contact until the [contacts sync](#contacts-sync) links it, so an invoice for it is blocked until then |
| The CRM save fails after Xero accepted the document (for example a custom field) | The invoice is set to `VOIDED` in Xero, or the purchase order to `DELETED`. If that call fails as well, the error log names both documents so you can void it by hand |

The document always goes to the **organisation's** Xero contact, never the person's.

The REST API answers `POST /crm/api/v2/invoices` with a `422` and the reason under `errors.xero`. The legacy purchase order form redirects back with the error.

Some failures cannot be undone: Xero creating the document but the response never arriving (so there is no ID to void), or the PHP process dying between the push and the commit. Saving also holds the database transaction open for one round trip to Xero.

### Saving anyway

To keep the pre-2.7.6 behaviour of saving a document that Xero rejects, set:

```env
LARAVEL_CRM_XERO_REQUIRE_PUSH=false
```

This is the `xero.require_push` key in `config/laravel-crm.php`, which defaults to `true`. With it off, a failed push saves the document without a Xero record and shows the reason as a warning instead of the success message. The API adds it under `warnings` in the `201` response. The failure is reported, so it is not lost.

Before 2.7.6, a rejected document was saved anyway, and the form then said it could not be saved, so a retry made a duplicate. The [2.7.6 upgrade notes](/upgrading#finding-documents-that-never-reached-xero) include SQL to find documents saved on 2.7.0 to 2.7.5 that never reached Xero.

## Line Items

When an invoice or purchase order is pushed to Xero, each line is built by `VentureDrake\LaravelCrm\Support\XeroLineItem`:

- **`Description`** is the line's `displayName()`: the product name, plus the [variation](/product-variations) name when the line has one (`Widget — Large`).
- **`ItemCode`** is the variation's SKU only when an item with that code has already been synced from Xero. Otherwise it is the parent product's Xero item code. A product that is not linked to a Xero item sends no `ItemCode`, and Xero takes the line as a plain description line. Before 2.7.6 it sent the CRM product code instead, and Xero rejected the whole document when it had no item with that code.

Variations are never created as Xero items. If you want a variation to post against its own Xero item, create that item in Xero with the variation's SKU as its code and let the [products sync](#products-sync) bring it across. Invoices pulled in from Xero are stored without a variation.

## Scheduled Syncs

The following syncs are auto-registered in the service provider's scheduler:

- `xero:keep-alive` — every 5 minutes (keeps OAuth token active)
- `laravelcrm:xero contacts` — every 10 minutes
- `laravelcrm:xero products` — every 10 minutes

These are registered whenever Xero credentials are configured (`xero.clientId` and `xero.clientSecret`). They do **not** check that `dcblogdev/laravel-xero` is installed. Without the package but with credentials still configured, `xero:keep-alive` fails as an undefined command every 5 minutes, and `laravelcrm:xero` exits non-zero with the install command every 10 minutes. Remove the credentials if you are not using Xero — see [When the package is not installed](#when-the-package-is-not-installed).

## Data Model

The integration uses intermediate models to track the mapping between CRM records and Xero records:

| CRM Model | Xero Model | Xero ID Field | Description |
|---|---|---|---|
| `Organization` | `XeroContact` | `contact_id` | Maps organisations to Xero contacts |
| `Person` | `XeroPerson` | `contact_id` | Maps people to Xero contacts |
| `Product` | `XeroItem` | `item_id` | Maps products to Xero items |
| `Invoice` | `XeroInvoice` | `invoice_id` | Maps invoices to Xero invoices |
| `PurchaseOrder` | `XeroPurchaseOrder` | `purchase_order_id` | Maps purchase orders to Xero purchase orders |

Each Xero model is related to its CRM counterpart via a `morphOne` or `belongsTo` relationship, and is assigned a UUID `external_id` on creation.
