# UploadKit Ecosystem Repository Specification

Version: 1.0

---

# Purpose

This document defines the responsibilities and architectural boundaries of every repository in the UploadKit organization.

Its purpose is to ensure that every repository has a single responsibility, a stable public contract, and minimal coupling with the rest of the ecosystem.

The goal is to build a maintainable ecosystem rather than a collection of unrelated packages.

---

# Core Principles

Every repository must follow these principles.

## 1. Single Responsibility

Every repository owns exactly one capability.

Repositories must never become "miscellaneous utilities."

---

## 2. Stable Public API

Every repository exposes only documented public APIs.

Internal implementation details must never become part of the public contract.

---

## 3. Framework Independence

Unless explicitly designated as an integration package, repositories must never depend on:

* Django
* FastAPI
* Flask
* Starlette
* Any HTTP framework

---

## 4. Storage Independence

The ecosystem must never be designed around storage providers.

Storage is considered an implementation detail.

---

## 5. Minimal Dependencies

Every repository should introduce as few dependencies as possible.

Heavy libraries belong in optional packages.

---

## 6. Extensibility

Every repository should extend UploadKit through documented extension points.

Repositories should never require modifications to UploadKit Core.

---

# Repository Dependency Rules

```
Framework Integrations

        │

        ▼

Feature Packages

        │

        ▼

UploadKit Core

```

Dependencies only point downward.

The core repository must never depend on any other UploadKit repository.

Feature packages must never depend on framework integrations.

Framework integrations may depend on feature packages.

Circular dependencies are prohibited.

---

# Repository Responsibilities

---

# uploadkit

## Purpose

The foundation of the ecosystem.

## Responsibilities

Owns:

* Upload pipeline
* Validation engine
* Policy engine
* Upload orchestration
* Provider interfaces
* Hook interfaces
* Core models
* Exceptions
* Public API
* Documentation source

Must never include:

* Django code
* FastAPI code
* Flask code
* Odoo code
* Framework adapters
* Image processing
* PDF parsing
* Office parsing
* Antivirus integrations

This repository defines the public architecture.

---

# uploadkit-django

Purpose

Integrates UploadKit with Django.

Owns only:

* Django request adapters
* Django response helpers
* Django configuration
* Django documentation

Must never implement:

* validators
* policies
* upload logic
* security checks

---

# uploadkit-fastapi

Purpose

Integrates UploadKit with FastAPI.

Owns only FastAPI-specific adapters.

No validation logic.

No policies.

No storage implementations.

---

# uploadkit-flask

Purpose

Integrates UploadKit with Flask.

Only Flask integration.

Nothing else.

---

# uploadkit-odoo

Purpose

Integrates UploadKit with Odoo (17 and 18).

Owns only:

* Werkzeug / Odoo request adapters
* Odoo / Werkzeug response helpers
* Odoo configuration and thin service / HTTP wiring
* Odoo documentation

Must never implement:

* validators
* policies
* upload logic
* security checks
* storage providers

---

# uploadkit-image

Purpose

Image-specific capabilities.

Owns:

* image validators
* image policies
* image metadata
* image security

Must never:

* upload images
* resize images
* edit images

Image manipulation belongs elsewhere.

---

# uploadkit-pdf

Purpose

PDF support.

Owns:

* PDF validation
* PDF metadata
* PDF policy
* PDF security checks

Must never:

* render PDFs
* edit PDFs

---

# uploadkit-office

Purpose

Office document support.

Owns:

* DOCX
* XLSX
* PPTX
* ODT
* ODS
* Office policies
* Office validators

No editing functionality.

---

# uploadkit-audio

Purpose

Audio upload support.

Owns:

* metadata extraction
* validators
* policies
* codec validation

No transcoding.

---

# uploadkit-video

Purpose

Video upload support.

Owns:

* validators
* codec inspection
* metadata
* upload policies

No encoding.

No transcoding.

---

# uploadkit-archive

Purpose

Compressed archive validation.

Owns:

* ZIP
* TAR
* GZIP
* 7Z
* RAR validation
* archive inspection
* zip bomb detection
* archive traversal detection

No extraction utilities.

---

# uploadkit-security

Purpose

General security extensions.

Owns:

* filename validation
* unicode validation
* MIME validation
* extension validation
* checksum validation
* executable detection
* path traversal detection

This package contains reusable security validators.

---

# uploadkit-clamav

Purpose

ClamAV integration.

Owns:

* ClamAV adapter
* virus scan validator
* ClamAV configuration

Must never own generic security validators.

---

# uploadkit-testing

Purpose

Testing utilities.

Owns:

* fake providers
* fixtures
* testing helpers
* mock uploads
* testing assertions

Must never expose runtime functionality.

---

# uploadkit-cli

Purpose

Developer tooling.

Owns:

* CLI
* debugging tools
* upload simulation
* validation inspection

Must never expose framework APIs.

---

# uploadkit-examples

Purpose

Complete example applications.

Examples:

* Django
* FastAPI
* Flask
* CLI

No reusable code.

Examples only.

---

# awesome-uploadkit

Purpose

Community repository.

Contains:

* tutorials
* blog posts
* plugins
* talks
* videos
* integrations
* production examples

Never contains source code.

---

# uploadkit-specs

Purpose

Architecture specifications.

Contains:

* RFCs
* ADRs
* design proposals
* architecture documents
* API evolution
* future planning

Never contains production code.

---

# Repository Ownership

Every repository should have:

* Maintainer
* Review policy
* Release process
* Semantic Versioning
* Changelog

Repositories should evolve independently whenever possible.

---

# Cross Repository Rules

Repositories communicate through public APIs only.

Internal modules from another repository must never be imported.

If a repository requires undocumented functionality from another package, that functionality belongs in the public API of the dependency.

---

# Public API Stability

Every repository must classify APIs as:

* Public
* Experimental
* Internal

Only public APIs carry backward compatibility guarantees.

---

# Release Philosophy

Core evolves slowly.

Extensions evolve independently.

Framework integrations follow the release cycle of their respective frameworks.

Feature packages should remain compatible with multiple UploadKit releases whenever practical.

---

# Documentation Responsibilities

Every repository must provide:

* Overview
* Installation
* Quick Start
* Architecture
* Public API
* Examples
* Changelog
* Contributing Guide

The documentation should answer:

* What problem does this package solve?
* When should developers use it?
* When should they not use it?

---

# Long-Term Vision

UploadKit is not a collection of upload utilities.

It is a modular infrastructure ecosystem for secure upload pipelines.

Every repository should contribute one well-defined capability while preserving the simplicity, stability, and framework independence of UploadKit Core.
