# Component Registry

This registry identifies ownership and maturity; it does not certify accessibility. Record exact revisions and licenses in consuming applications.

## Shared CSS

Canonical reference: Components/CSS, hyphenated filenames. See its README for the July 2026 synchronization and legacy naming issues. Do not introduce another naming convention.

## Carousel

Reference: Components/Carousel and its README. Existing markup/control semantics discrepancy remains open in Roadmap.md. Prefer native buttons for actions and test the actual implementation before changing it.

## Media playback

Existing website reference: Components/Video Player/video-player-reference.htm. Intended application playback authority: standalone UniversalMediaController repository. Authoring mode consolidation is pending. Do not treat the website reference and application controller as interchangeable or fully audited.

## Timed text

Interaction authority: Patterns/Timed Text Authoring.md and Patterns/Media Playback and Measurement.md. CourseBuilder Build 50 is a development reference; AccessibleTranscriptEditor is a separate application. Shared source extraction, revision pinning, licensing and regression tests remain outstanding.

## Registry maintenance

For each new component record canonical repository/path, revision, license, owner, public API, supported platforms, tests, consumers and migration status. A fork requires a documented reason and reconciliation plan. Legacy examples must be clearly labeled.
