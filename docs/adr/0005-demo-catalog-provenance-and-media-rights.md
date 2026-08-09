# Snapshot factual catalog metadata and own all published media

Meeplio Store seeds 36 real standalone Russian boxed Games from a reviewed one-time factual metadata snapshot of fixed Hobby Games product pages, while all descriptions and published cover/gallery media are created for the project. Production never fetches Hobby Games, and no retailer or publisher description, review, product image, press asset, or hotlink enters the seed or Supabase Storage without explicit per-asset rights evidence.

## Considered options

- Copying Hobby Games images was rejected because crawlability and `robots.txt` are not licenses; Hobby Games requires consent to copy materials.
- Re-hosting publisher press assets was rejected after primary-source research found 0 of 36 candidates with an explicit public grant covering download, responsive transformation, and public non-commercial portfolio re-hosting.
- A fully fictional catalog was rejected because the user wants recognizable real Games and factual characteristics.
- Runtime or scheduled source synchronization was rejected because it would create a fragile third-party dependency, silently change deterministic tests/prices, and expand compliance risk.
- Hotlinking was rejected because it consumes third-party traffic, bypasses provenance control, and can break or change without a release.

## Consequences

A developer-only, rate-limited importer reads only 36 reviewed canonical URLs and emits factual metadata plus provenance; output is manually reviewed and checked in as a versioned immutable snapshot. Seed media is generated from project-owned procedural specs, stored as private originals and immutable public WebP derivatives, and carries rights/attribution metadata. Administrator uploads require recorded rights confirmation and audit. The private originals bucket is mirrored to encrypted off-site backup; derivatives are regenerated. User-facing documentation identifies Hobby Games as the factual snapshot source, marks prices and Stock as demonstrational, disclaims affiliation, and attributes bundled third-party fonts.
