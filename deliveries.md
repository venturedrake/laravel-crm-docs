# Deliveries

[[toc]]

## Overview

Deliveries track the physical shipment of goods from an [Order](/orders). Each delivery contains delivery products that reference order line items, allowing partial deliveries and tracking of fulfillment status.

**Model:** `VentureDrake\LaravelCrm\Models\Delivery`
**Table:** `{prefix}deliveries` (default: `crm_deliveries`)

## Attributes

| Attribute | Type | Description |
|---|---|---|
| `external_id` | `string` | UUID used in URLs (auto-generated) |
| `delivery_id` | `string` | Delivery identifier |
| `description` | `text` | Description |
| `delivery_expected` | `date` | Expected delivery date |
| `delivered_on` | `date` | Actual delivery date |
| `order_id` | `integer` | Source order |
| `user_owner_id` | `integer` | Owner user |
| `user_assigned_id` | `integer` | Assigned user |

Both dates can be adjusted in the UI with the [delivery options](#delivery-options): `delivered_on` can be hidden, and `delivery_expected` relabelled.

The reference displayed in the delivery list and detail view comes from the source order (`$delivery->order->reference`). Deliveries have no reference column of their own. A missing or empty order reference displays as blank; a soft-deleted order still supplies its reference and contact information.

## Relationships

| Method | Type | Related Model | Description |
|---|---|---|---|
| `order()` | `belongsTo` | `Order` | Source order |
| `deliveryProducts()` | `hasMany` | `DeliveryProduct` | Line items |
| `addresses()` | `morphMany` | `Address` | Shipping addresses |
| `ownerUser()` | `belongsTo` | `User` | Owner |
| `assignedToUser()` | `belongsTo` | `User` | Assigned user |

## Helper Methods

### getShippingAddress()

Returns the shipping address (address type 6).

```php
$address = $delivery->getShippingAddress();
```

## Computed Attributes

### title

Returns the formatted order total and contact name, preferring the client, then the organisation, then the legacy organisation person, then the order's person. A person-only order therefore includes the person's name in the delivery heading. A delivery without an order has no title.

```php
$delivery->title; // "$1,500.00 - Acme Corp"
```

## Line Items

**Model:** `VentureDrake\LaravelCrm\Models\DeliveryProduct`
**Table:** `{prefix}delivery_products` (default: `crm_delivery_products`)

Reached from the delivery via `deliveryProducts()`.

| Attribute | Type | Description |
|---|---|---|
| `external_id` | `string` | UUID |
| `order_product_id` | `integer` | The order line this delivery draws down |
| `quantity` | `decimal(15,3)` | Quantity delivered, to at most 3 decimal places |
| `order` | `integer` | Position of the line on the document |

A delivery line references an [order line](/orders#drawing-down-an-order-line) rather than a product directly, which is what makes partial deliveries possible.

Since 2.5.0 a delivery line prints the [product variation](/product-variations) of the order line it delivers. `DeliveryProduct::displayName()` and `displayCode()` read from the order line, so the show page and PDF print `Product — Variation`, and the show page also prints the variation's SKU when it has one.

> **Note:** `quantity` is `decimal(15,3)`, so a delivery can record `3.5` Kg or `0.25` L. The `HasDecimalQuantity` trait casts it, which means `$line->quantity` reads back as a PHP `float`.

> **Note:** A **soft-deleted product stays readable** on the deliveries that already reference it. `DeliveryProduct::orderProduct()` resolves `withTrashed()`, and the order line's own product relation does too, so the line keeps its description on the show view and in all 14 PDF templates. See [Products](/products).

The quantity control on the Order → Delivery form is a bounded number input, and the cap is enforced **server-side**: on submit the remainder is recomputed from the order line and the deliveries already raised against it. The delivery form previously ran no quantity validation at all.

Saving a delivery captures the quantity currently entered, even when its preview update is still pending. For example, an order for **2.5** with **1.25** already delivered leaves **0.75** after entering **0.5** on a second delivery and immediately pressing Save. Editing an existing delivery uses the same submission path and updates its existing lines.

Since 2.7.0 line quantities changed on the delivery edit form are saved, and are capped by what is left on the order line ([#135](https://github.com/venturedrake/laravel-crm/issues/135)). Before, an edit to a delivery's quantities was lost.

## Reference, Contact and Address

Since 2.7.0 a delivery reads its reference and contact from its order, so the show page no longer prints them blank. An address left blank on the delivery form is not saved, even though the form prefills its country, and blanking an address on edit removes it ([#115](https://github.com/venturedrake/laravel-crm/issues/115)). The 2.7.0 upgrade soft-deletes the country-only addresses saved before, see the [Upgrade Guide](/upgrading#country-only-order-and-delivery-addresses-are-removed).

Since 2.7.3 a delivery created from an order starts with the order's shipping address on the form ([#150](https://github.com/venturedrake/laravel-crm/issues/150)). Before, the shipping address started empty.

## Delivery Options

Since 2.6.0 the `deliveries` keys in `config/laravel-crm.php` adjust how the two delivery dates appear. The defaults keep the current behaviour.

```php
'deliveries' => [
    'delivered_on' => true,                           // false hides "Delivered on" everywhere
    'delivery_expected_label' => 'delivery_expected', // lang key used to label delivery_expected
],
```

- **`delivered_on`** set to `false` removes "Delivered on" from the delivery form, show page, index and related index, and a save no longer writes the column, so a stored date survives an edit. The column and the REST API are left alone. No PDF template prints this date.
- **`delivery_expected_label`** names the `laravel-crm::lang` key that labels `delivery_expected` on the form, show page, both index headers and the delivery PDFs. `delivery_expected` ("Delivery expected") and `delivery_date` ("Delivery date") exist in `en`, `en_au`, `en_gb` and `fa`, and you can add your own key to a published lang file. An unknown key falls back to `delivery_expected`.

The delivery PDFs have always headed this date "Delivery date", and at the default they still do. Any other key relabels the PDFs too.

The keys are install-wide, including on teams installs, and are not in the Settings UI. The index and related index columns are built in PHP, so they follow the options even if you keep published views; the form, show page and PDFs need re-publishing. See the [Upgrade Guide](/upgrading#upgrading-to-260).

For a host that only tracks when a delivery is due:

```php
'deliveries' => [
    'delivered_on' => false,
    'delivery_expected_label' => 'delivery_date',
],
```

## PDF Generation

Deliveries are exported as PDF documents through `barryvdh/laravel-dompdf`, rendered with one of the five shipped [PDF Templates](/pdf-templates).

The template is resolved per record: the delivery's own `pdf_template` column when set, otherwise the default chosen for **delivery** under **Settings → Templates**, otherwise a PDF view the host has published and customised, otherwise `modern`. A **PDF template** select on the delivery create and edit form pins a template to the record; leaving it blank follows the Settings default.

The **"From"** contact block on the themed templates is filled from **Settings → General → Document contact details**, or from a delivery-specific override — see [Settings](/settings#document-contact-details). `classic` renders no From block on deliveries.

Since 2.7.3 all five delivery templates print the city, state and postcode on one line, reading the Address `code` column, and skip empty address lines. The expected delivery date uses the configured date format ([#151](https://github.com/venturedrake/laravel-crm/issues/151)). Before, the state and postcode were dropped and the date printed raw. A published `deliveries/pdf.blade.php` or `pdfs/*/delivery.blade.php` keeps the old output until you re-publish it. See the [Upgrade Guide](/upgrading#views-changed-in-273).

### Preview

A **Preview** action sits beside every download button — on the delivery show page and on index rows — rendering the real generated PDF in a slide-over with pdf.js, rather than sending you out through the browser's download tray to check a document before sending it.

Route `laravel-crm.deliveries.preview`, carrying the same `can:view` guard as its download twin, so preview grants nothing download did not. The viewer chunk and its pdf.js worker are imported lazily, so a user who never opens a preview downloads none of it.

> **Note:** Deliveries have a PDF preview but no portal page, so there is no **Get link** button on them.

## Creating a Delivery

```php
use VentureDrake\LaravelCrm\Models\Delivery;

$delivery = Delivery::create([
    'order_id' => $order->id,
    'delivery_expected' => '2026-02-01',
    'user_owner_id' => auth()->id(),
]);
```

## Searching & Filtering

Searchable by `reference`, `delivery_id`, and associated person/organisation names. Since 2.7.0 the list finds a delivery by its number with or without the prefix, in any case. `%` and `_` in a search term are matched literally.

## Traits

| Trait | Description |
|---|---|
| `SoftDeletes` | Soft delete support |
| `BelongsToTeams` | Multi-tenant team scoping |
| `SearchFilters` | Search and filter capabilities |
| `HasCrmActivities` | Activity timeline tracking |
| `HasGlobalSettings` | Global settings access |

