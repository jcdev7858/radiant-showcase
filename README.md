<img src="assets/brand/radiant-hypercube.png" alt="Radiant Hypercube mark" width="72" height="72">

# Radiant UI

A personal React component knowledge base: a documentation application, plus the tooling that keeps its documentation honest about the code it describes.

> **Source is private.** This repository is a portfolio overview. The screenshots show usage examples as they appear in the docs; the component implementations, helpers and application source are not included, and Radiant is not an installable package yet.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/home-dark.png">
  <img src="assets/screenshots/home-light.png" alt="Radiant home page with the collection sidebar, hero and catalog stats">
</picture>

## Purpose

I document the UI patterns I build so I can reuse them across projects without rediscovering how each one behaves. Radiant records what a component does now, what is still planned, and what has actually been verified. It keeps those three things separate.

## The collection

Seven components and layouts, six foundation guides and two integration studies, with 22 live examples.

- **Components:** PanelAccordion and its panel parts, SectionHead, MediaCard, Gallery, Button and Pill.
- **Layouts:** SplitSection.
- **Foundations:** colors and gradients, typography, spacing and layout, surfaces and effects, breakpoints.
- **Integrations:** Base UI dialog and Motion reveal.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/catalog-dark.png">
  <img src="assets/screenshots/catalog-light.png" alt="Catalog grid of components and layouts, each with a sketch, description, status and example count">
</picture>

## Examples with their code

Each example runs in its own frame beside the code that renders it, tagged with what it teaches.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/panel-accordion-feature-dark.png">
  <img src="assets/screenshots/panel-accordion-feature-light.png" alt="PanelAccordion example: a feature panel numbered 01 titled Clarity with tags and an outcome, two closed panels beside it, and the 22-line usage example below">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/split-section-contained-dark.png">
  <img src="assets/screenshots/split-section-contained-light.png" alt="SplitSection example: an abstract image beside the heading Give an idea room, with the usage example and its CSS file tab below">
</picture>

## What it does

- **Source-backed documentation.** Every runnable example renders the exact source snapshot it documents. A snapshot pipeline copies an explicit allowlist of files, records a SHA-256 manifest with the revision it came from, and stages and rolls back changes rather than editing the original project.
- **Drift detection.** Each documented entry stores a digest of the source it was reviewed against. When the source or its preview context changes, validation fails or the page shows *Needs recheck* until someone reviews it again.
- **Maturity is visible.** Components are marked *Building* or *Stable*. Browser evidence is recorded separately from source review, per engine, so a passing review is never presented as full browser acceptance.
- **A documentation shell built for reading.** Light, dark and system themes, mobile navigation, local full-text search, and examples isolated in their own frames.
- **Verification as part of the work.** Unit tests, headless browser runs in Chromium and WebKit, TypeScript and lint checks, catalog validation, and static-export verification.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/phone-status-dark.png">
  <img src="assets/screenshots/phone-status-light.png" alt="A Radiant guide page at phone width" width="260">
</picture>

## Stack

React 19, Next.js 16, TypeScript, Fumadocs and MDX, Base UI, Motion, Shiki, Zod, Playwright, ESLint and Node.js scripts.

## Status

Active personal project, in development. The components come from real production work and are documented here before any packaging.

## Rights

Copyright (c) 2026 Jeremy Cox. All Rights Reserved. This repository is for portfolio and review purposes only; see [LICENSE](LICENSE). No permission is granted to reuse its original materials.
