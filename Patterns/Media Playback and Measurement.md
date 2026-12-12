# Media Playback and Measurement

## Shared interaction contract

Use the maintained media controller rather than creating a separate playback implementation for each editor. Public playback must not expose authoring-only controls. Authoring hosts own editing, project state and review; the controller owns playback, seeking and measurement. Consolidation into UniversalMediaController is planned, not completed.

Within a focused authoring playback surface, use Space for play/pause, U/I for backward/forward at the selected increment, brackets for range start/end, T for current position, M for measured range and R for range replay. F7/F8 are contextual accelerators for playback and return to the selected list or text entry as appropriate. Comma/period decrease/increase playback speed where supported. Preferred speed choices: 0.5, 0.75, 1, 1.25, 1.5, 1.75 and 2. These shortcuts are scoped, never global; F7 conflicts with Chrome caret browsing outside the handled context. Provide equivalent labeled controls and test conflicts. Do not intercept ordinary text entry.

## Measurement behavior

Initialize near the selected or neighboring timed entry. Support exact timestamp entry, forgiving unambiguous abbreviated formats, human-readable slider values and adjustable increments. Validate boundaries with specific corrective messages. Allow replay of a marked range without changing it. Preserve selection and return focus. Stop playback on exit; restore original audio volume after temporary mixing.

Avoid announcing every playback tick. When the focused slider already exposes the updated value, do not duplicate it through a live region. Provide on-demand time and range announcements. Test while listening to source speech, including screen reader speech.

Audio description must fit its selected standard narration window; extended description pauses and resumes the original media. Descriptive transcript entries may overlap and have no narration-fit restriction. Never alter original media to implement a temporary preview.

## Evidence and reuse status

CourseBuilder Builds 29-35 and 49-50 provide tested interaction examples, not a fully consolidated component. The standalone UniversalMediaController is the intended canonical playback implementation after authoring integration and regression testing. Until then record the exact source and known differences; do not represent independent implementations as a shared library.

Playback action buttons follow [Buttons](Buttons.md): Play/Pause uses a changing action name without a pressed state, with concise confirmed Playing, Paused and completion feedback. Preserve focus and suppress duplicate feedback at edited boundaries.
