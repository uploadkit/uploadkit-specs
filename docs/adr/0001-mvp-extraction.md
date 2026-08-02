# ADR-0001: Extract Blufi Uploader → UploadKit MVP Packages

- Status: Accepted
- Date: 2026-08-02

## Context

An internal reusable uploader (`utils.uploader`) validated files against a policy, uploaded via MinIO, built an `UploadResult`, and invoked an optional after-upload hook. It was effective but coupled to Django's `UploadedFile` and a project-specific MinIO helper.

UploadKit aims to productize that design as a modular, framework-independent ecosystem.

## Decision

Ship an MVP as four packages:

1. **uploadkit** — orchestration, `UploadPolicy`, `UploadResult`, exception hierarchy, `Validator` / `StorageProvider` / `UploadableFile` protocols, after-upload hooks. Zero runtime dependencies.
2. **uploadkit-security** — size, extension, MIME, filename, and checksum validators plus `default_validators()`.
3. **uploadkit-django** — Django request adapters and exception→response helpers only.
4. **uploadkit-testing** — `FakeStorageProvider`, in-memory file fixtures, assertion helpers.

### Protocol split

- Replace direct MinIO calls with a `StorageProvider` protocol (`put(...) -> etag`).
- Replace Django `UploadedFile` typing with an `UploadableFile` protocol that duck-types Django's uploaded file API (`name`, `size`, `content_type`, `read`/`seek`/`tell`).
- Preserve the public names `Uploader`, `UploadPolicy`, `UploadResult`, and the exception hierarchy.
- Add `storage` as a second constructor argument on `Uploader`; destination (`bucket`, `object_name`) remains on `upload()`.

### Deferred concrete policies

`ImagePolicy`, `PdfPolicy`, `ExcelPolicy`, and `CsvPolicy` stay out of core. They belong in future feature packages (`uploadkit-image`, `uploadkit-pdf`, `uploadkit-office`). MVP users compose `UploadPolicy` with `uploadkit_security.default_validators()`.

## Consequences

- Core remains installable without Django or storage SDKs.
- Security validators plug in via `UploadPolicy.validators` without modifying core.
- Callers implement `StorageProvider` (or use `FakeStorageProvider` in tests).
- Feature-specific policies ship later without breaking the MVP public API.
