# Security

[[toc]]

## Overview

Laravel CRM is designed with security and data privacy best practices. Several features provide layers of protection for sensitive data.

## Authentication

The CRM uses your application's existing authentication system. All CRM routes are protected by the `auth.laravel-crm` middleware. Users must have the `crm_access` attribute set to `true` on their user model.

Three surfaces sit deliberately outside that middleware:

- **The [REST API](/api)** authenticates with Laravel Sanctum personal access tokens instead. `POST /crm/api/v2/auth/token` is public, throttled per IP and per account, and returns the same `422` for bad credentials, an unknown email and a user without `crm_access`, so it cannot be used to enumerate addresses.
- **The [portal](/portal)** — signed quote / invoice / purchase-order pages, the public feature board and the chat widget — is reachable by anonymous visitors by design. Portal self-registration is off by default.
- **[Invitation acceptance](/users#accepting)** (`/crm/users/invitations/{code}/accept`), because a logged-out invitee has to reach the emailed link and carries `crm_access = 0` until they accept.

## Authorization

Every CRM entity has a corresponding Laravel Policy in `src/Policies/`. Permissions are managed via the [Spatie Permission](https://spatie.be/docs/laravel-permission) package with CRM-specific roles and permissions.

See [Roles](/roles) and [Permissions](/permissions) for details.

### Enforced at the action layer, not only in Blade

Until 2.4.0 the UI advertised permissions through Blade `@can` directives, but the Livewire components behind those buttons did not re-check on the server. Any user who could reach a CRM page could invoke its actions directly over the Livewire endpoint, regardless of role.

Every mutating action now calls `$this->authorize(...)` against the same permission the UI advertises — 165 actions across 117 components — and the previously ungated `activities/*` and deal / quote / order `products` route groups carry `can:` middleware. Mutating controls are hidden rather than shown-then-denied, and kanban cards are not draggable without the matching `edit` permission.

No new permission name was introduced. A regression test fails the suite by name if a mutating Livewire action ships without a guard or a documented exemption.

> **Important:** On an install upgraded over time without re-seeding, permissions added in later releases may be missing — and every action they gate will now `403`, including for Owner. Re-run the permission seeding **before** deploying. See the [Upgrade Guide](/upgrading#before-you-upgrade).

### Role escalation

`Role::assignableBy()` is the single predicate deciding which CRM roles a caller may hand out. It layers an Owner check onto the team and `crm_role` filter, so a caller who is not an Owner is never offered `Owner` — and a null caller (console, queue, unauthenticated) is treated as not an Owner. Role dropdowns, the `AssignableRole` validation rule, the invitation form and CSV import all go through it, so the options offered and the values accepted cannot diverge.

CSV import previously resolved roles with a bare name lookup, which meant anyone holding `create crm users` could import `role=Owner`, a host-application role such as `super-admin`, or a role belonging to another tenant. An unassignable role is now dropped rather than failing the row. The role is also resolved and vetted **before** the user row is written, so a blocked escalation no longer leaves an orphaned role-less user behind.

Deleting a user outside your current team is refused, and the users listing is scoped to the current team so the visible set matches the actionable set.

### Kanban reordering

Dragging a card on a [pipeline](/pipelines) board posts the new sibling order. `onStageSorted` used to authorize only the **first** resolvable record in that batch and then update every id it had been handed, so a record the user had no right to edit was reordered as long as an editable one led the list. Every record in the batch is authorized now, and the batch is resolved, filtered and renumbered in a transaction.

### Portal link minting

The **Get link** modal on quotes, invoices and purchase orders is mounted once in the layout and receives a type slug and a record id over the wire. `confirm()` re-resolves the record through `Support\PortalLink`'s model whitelist — three slugs mapped to three model classes, so a raw class name never crosses the request — and then through the record's policy, rather than trusting the component's own state. A tampered payload cannot mint a signed link to a record the caller may not view.

## Team Data Scoping

### The settings cache is partitioned per team

Until 2.4.1 the settings cache was global while the query behind it was team-scoped. On a `laravel-crm.teams` install, whichever team warmed the cache served its organisation name, ABN, address and logo to every other team until the next settings write — on the settings screen itself and on every invoice, quote and PDF those settings render into.

`SettingService::cacheKey()` partitions by the current team, with a generation counter so a write still reaches every team's entry on cache drivers that cannot tag or scan. Alongside it, the settings view composer dropped its own second, never-invalidated cache; the three team-switch sites flush the cache and unset the now-stale `currentTeam` relation; and the settings services bind as `scoped` rather than `singleton`, so memoised state cannot outlive a queued job or survive between requests under Octane. See [Teams → Data Scoping](/teams#data-scoping).

### The portal rendered another tenant's branding

Until 2.4.2 the public [portal](/portal) rendered a document's page and PDF from **unscoped** settings. The portal is anonymous by design — a signed link, no login — so `BelongsToTeamsScope` never engaged there and every settings read returned every team's rows; `pluck()` keys by name, so whichever team the database listed last supplied the organisation name, ABN, contact block and logo for every tenant's documents alike. A customer opening one team's emailed invoice could be shown another team's branding.

The portal controllers now pin `SettingService` to the **document's own team** via `forTeam()` before rendering anything, which corrects every downstream reader of the shared scoped instance. The cache is partitioned on the same answer. A document that predates teams renders a blank From block rather than borrowing whoever sorted last.

### Team switching verifies membership

`CurrentTeamController`'s non-Jetstream fallback switched a user into any team id it was handed. It verifies membership of the target team before switching now.

### Signed document routes stand down the team scope

`BelongsToTeamsScope` does **not** engage on the three signed portal document routes. Those links are authorised by their signature and the recipient has no account at all, so who happens to be logged in should not decide whether a signed link opens — a staff member signed in to team A was getting a 404 on team B's valid link, because route-model binding filtered the record out.

This narrows nothing: the signature is the authorisation, and the settings the page renders are pinned to the document's own team regardless of the session.

## Stored Markup Escaping

Record content that users type is escaped wherever it is rendered, with its line breaks kept. Before 2.7.0 three places echoed it unescaped, which was a stored XSS:

- **Note content.** A note containing `<img src=x onerror=…>` ran script for every user who opened the record. See [Notes](/notes).
- **Task descriptions.** The same, for tasks. See [Tasks](/tasks).
- **PDF free text.** The [PDF templates](/pdf-templates) printed the description, terms, delivery instructions, contact details and payment instructions unescaped. The public [portal](/portal#portal-documents) renders those templates in a browser.

A published view keeps the old, unescaped output until you re-publish it. The views are `livewire/notes/note-item.blade.php`, `livewire/tasks/task-item.blade.php`, the five `*/pdf.blade.php` document views and every file under `pdfs/`. See the [Upgrade Guide](/upgrading#views-to-re-publish).

## Attachment Storage

Before 2.7.1 the **Files** tab stored attachments on `filesystems.default`, which may be a public disk, and the legacy files component accepted any file type. Since 2.7.1 every upload is checked by content-detected MIME type and by extension against an allow-list, limited to 10 MB, and stored on the private disk named by `laravel-crm.attachments.disk` (default `local`). See [Files → Storage and Validation](/files#storage-and-validation).

Livewire stages uploads on its own temporary disk before the CRM sees them, so set `temporary_file_upload.disk` in `config/livewire.php` to a private disk as well. Follow [Secure CRM attachment storage before upgrading](/upgrading#secure-crm-attachment-storage-before-upgrading) before you deploy 2.7.1 or later.

## Campaign Click Links

Since 2.7.2 email and SMS campaign click links are signed. Each signature binds the recipient and the destination to the campaign channel, so a click link cannot be edited to redirect somewhere else or to record a click for another recipient. Unsigned links delivered before the upgrade return HTTP 403. Restart the campaign queue workers with the web deployment. See [Email Marketing → Click tracking](/email-marketing#click-tracking), [SMS Marketing → Click tracking](/sms-marketing#click-tracking) and the [Upgrade Guide](/upgrading#upgrading-to-272).

## API Data Scoping

Every foreign key on an API write is validated against the caller's team by the `ScopedExists` rule. The bare Laravel `exists` rule queries the database directly and so bypasses the team scope, which let an authenticated caller reference another tenant's `external_id` and have it accepted. A table with no `team_id` column falls back to a bare `exists` rather than producing a SQL error, and a caller holding no current team is failed rather than passed.

Cross-team ids present as a `422` on the field. Single-tenant installs are unaffected. See [API → Conventions](/api#conventions).

## API Token Throttling

`POST /crm/api/v2/auth/token` is throttled twice: `throttle:6,1` per IP, and a per-account counter keyed on the submitted email (5 failed attempts per 10 minutes by default), so credential stuffing spread across many IPs against one address does not get unlimited attempts. See [API → Rate limits](/api#rate-limits).

## Monitoring SSRF Guard

Any CRM admin can create a [monitor](/monitoring), which makes an outbound HTTP request to a URL they supply. Monitor URLs that resolve to loopback, private, link-local or reserved addresses are rejected before the request is made, and DNS resolution is pinned so cURL cannot re-resolve to a different address than the guard validated — a defence against DNS rebinding. Set `LARAVEL_CRM_MONITORING_ALLOW_PRIVATE_TARGETS=true` only if you genuinely need to monitor services on your own private network.

## Outbound Version Check

The CRM's version check makes an outbound POST to `api.laravelcrm.com` from the `Settings` middleware. Before 2.4.3 that request had no timeout. The install id is only recorded from a successful response, so an install with outbound traffic to that host blocked retried on every request, and each CRM page load could stall indefinitely. The request now has a 2s connect / 3s total timeout. It only runs during the cached settings-seeding pass, and an hour-long backoff is set before the request goes out, so a blocked install no longer stalls and makes at most one attempt an hour. See [Updates → Version Check](/updates#version-check).

## Field Encryption

Sensitive personal data (names, emails, phone numbers) can be encrypted at rest in the database. Enable via:

```env
LARAVEL_CRM_ENCRYPT_DB_FIELDS=true
```

Then run the encryption command:

```bash
php artisan laravelcrm:encrypt
```

Encrypted fields are declared in each model's `$encryptable` array and handled transparently by the `LaravelEncryptableTrait`.

Searching works on decrypted values. The index searches and, since 2.4.6, the person and organization autocompletes go through the `SearchesEncryptableContacts` trait, which matches and sorts in PHP when encryption is on. Before 2.4.6, the autocompletes ran `LIKE` against the ciphertext and found nothing.

## Reporting Vulnerabilities

If you discover a security vulnerability, please email [andrew@laravelcrm.com](mailto:andrew@laravelcrm.com). All security vulnerabilities will be promptly addressed.

