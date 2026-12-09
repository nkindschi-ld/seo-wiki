---
type: source
tags: [seo]
date_published: 2025-12-10
date_ingested: 2026-12-09
origin: raw/articles/google-image-license-metadata.md
---

# Image metadata in Google Images (Google Search Central)

**Citation:** Google Search Central, "Image metadata in Google Images."
Living documentation, last updated 2025-12-10.
https://developers.google.com/search/docs/appearance/structured-data/image-license-metadata

## What this source is

Google's reference for image creator, credit and license metadata, via
structured data or embedded IPTC photo metadata, and how C2PA
provenance data shows up. First-party docs.

## Key takeaways

- **What it unlocks.** Creator, credit and usage details in Google
  Images, and the **Licensable** badge (link to the license and how to
  get one). Mobile and desktop, all regions.
- **Two ways; either is enough.**
  - *Structured data* (`ImageObject`) ties metadata to an image on a
    page, so it's needed on every page where the image appears.
  - *IPTC photo metadata* is embedded in the file and travels with it;
    embed once per image.
  - **If the two conflict, Google uses the structured data.**
- **Required (structured data):** `contentUrl` plus at least one of
  `creator`, `creditText`, `copyrightNotice` or `license`. Recommended:
  `acquireLicensePage`. IPTC equivalents: Web Statement of Rights
  (→ `license`), Licensor URL (→ `acquireLicensePage`), Creator, Credit
  Line, Copyright Notice.
- **AI-generated images.** Google reads IPTC **Digital Source Type**,
  including `trainedAlgorithmicMedia` (made by a trained model).
- **C2PA.** If an image carries C2PA metadata (signer on C2PA 2.1+, on
  the C2PA Trust List), Google may show how it was made or whether AI
  tools edited it in "About this image."
- **Stripping metadata.** Saves bytes, but "may be illegal in certain
  jurisdictions"; Google recommends keeping at least rights and
  identification fields.

## Relationship to existing wiki claims

Extends [[image-seo-checklist]] (whose structured-data line was generic)
with license, IPTC, AI-source and C2PA details. Related to the
image-compression advice there: strip metadata selectively, not all of
it.

## Pages this updated

- [[image-seo-checklist]],
  [[structured-data-implementation-checklist]]
