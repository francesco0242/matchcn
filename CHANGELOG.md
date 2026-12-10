# Changelog

## 0.2.8 (not yet published to npm)

### Added

- Local mode for `pick_component`: pass `hints` to skip server-side brief
  parsing and `resolve: "caller"` to break ties yourself. With both set and
  an English brief, matchcn makes no model calls (#50).
- Every result reports `briefParsedBy` and `resolvedBy`, and every candidate
  carries a one-line `summary` (#50).

### Fixed

- Non-English briefs containing a single English stopword are no longer
  treated as English (#44).
- A brief with no content words no longer has its confidence capped (#44).
- The tie-break step now sees `domain`, `needs_external_data` and
  `decorative_only` (#44).
- Cache reads can distinguish a corrupted file from a missing one, and
  rate-limited responses are drained before retrying (#45).
- One failing registry no longer aborts a whole ingest run (#46).
- Tagging exits non-zero when it processed nothing, and reports the registry
  it stopped on when the quota runs out (#48).

## 0.2.7 (2026-09-26)

### Fixed

- Fewer false `no_match` results: TF-IDF cosine ranking and a wider tie-break
  window took the rate from 40% to 13% on a 45-brief run (#40).
- Language detection is limited to supported languages, so Polish and Russian
  briefs are no longer misdetected and left untranslated (#42).

## 0.2.6 (2026-09-26)

### Fixed

- Empty or whitespace-only briefs are rejected instead of crashing (#27).
- `reasons` weighs visual density the same way ranking does (#34).
- Transient ingest failures are no longer cached forever (#32).
- Candidates that differ only in composition level are kept apart (#37).
- Tagger writes are crash-safe, and running out of quota no longer crashes
  the run (#28, #35).

### Changed

- The tool's registry list is built from the registry config (#33).

## 0.2.5 (2026-09-26)

Includes the work versioned as 0.2.3 and 0.2.4, which were not published
to npm.

### Added

- Plate, React Aria and the free components of shadcn-ui-blocks registries.
- `domain` tag, separating components with the same shape but different
  purposes.
- Automatic translation of non-English briefs.
- Ingest and tagging pipeline source.

### Changed

- Visual density is a continuous probability instead of three labels.
