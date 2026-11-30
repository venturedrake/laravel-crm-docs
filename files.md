# Files

[[toc]]

## Overview

Files are file attachments that can be associated with any CRM entity (leads, deals, people, organisations, etc.) via a polymorphic relationship. They appear on the entity's activity timeline and are stored on a configurable Laravel disk.

**Model:** `VentureDrake\LaravelCrm\Models\File`
**Table:** `{prefix}files` (default: `crm_files`)

## Attributes

| Attribute | Type | Description |
|---|---|---|
| `external_id` | `string` | UUID used in URLs (auto-generated) |
| `file` | `string` | Stored file path on the disk |
| `name` | `string` | Original filename |
| `title` | `string` | Optional display title |
| `format` | `string` | MIME type or file extension |
| `filesize` | `string` | File size (human-readable) |
| `disk` | `string` | Laravel filesystem disk the file was written to. Since 2.7.1 new uploads use `laravel-crm.attachments.disk` (default `local`) |
| `fileable_type` | `string` | Polymorphic parent type |
| `fileable_id` | `integer` | Polymorphic parent ID |

## Storage and Validation

Since 2.7.1 both upload paths, the **Files** tab (`Livewire\Files\FileRelated`) and the legacy `LiveFiles` component, go through `Support\AttachmentUpload`. Before, the Files tab stored uploads on `filesystems.default`, which may be a public disk, and the legacy component accepted any file type.

- **Type.** The MIME type is detected from the file contents, and the filename extension is checked separately. Both must be one of: pdf, jpg/jpeg/png/gif/webp, doc/docx, xls/xlsx, csv/tsv/txt or zip.
- **Size.** Files are limited to 10 MB.
- **Disk.** New files are stored on the private disk named by `laravel-crm.attachments.disk` (`LARAVEL_CRM_ATTACHMENTS_DISK`, default `local`). See [Configuration → Attachments](/configuration#attachments).
- **Failed writes.** If the file cannot be written to the disk, the upload is refused with a validation error (`file_upload_failed`), and no File row is left pointing at a missing file.
- **Existing files** keep downloading from the disk recorded in their `disk` column, so changing the config key does not move them.

The checks rely on Livewire 3.8.6+ or 4.4.8+, which detect the MIME type from the staged bytes, including on remote disks. Livewire stages each upload on its own temporary disk first, so that disk has to be private too. See [Secure CRM attachment storage before upgrading](/upgrading#secure-crm-attachment-storage-before-upgrading).

## Relationships

| Method | Type | Related Model | Description |
|---|---|---|---|
| `fileable()` | `morphTo` | `Lead\|Deal\|Person\|*` | The entity this file belongs to |
| `relatedFile()` | `belongsTo` | `File` | A related/parent file record |
| `activity()` | `morphOne` | `Activity` | Activity record on the parent entity's timeline |
| `createdByUser()` | `belongsTo` | `User` | Uploader |
| `updatedByUser()` | `belongsTo` | `User` | Last updater |

## Traits

| Trait | Description |
|---|---|
| `SoftDeletes` | Soft delete support |
| `BelongsToTeams` | Multi-tenant team scoping |

