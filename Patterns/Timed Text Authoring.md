# Timed Text Authoring

Use a reading-first transcript with timestamps hidden by default and an explicit toggle. Preserve the user's timestamp preference and selected entry. Enter opens the selected entry for editing; focus the text field, expose timing and allow standard native editing. Escape retains valid working changes and returns to the same entry; provide explicit cancellation. An empty new entry can be cancelled without validation trapping the user. Ctrl+Enter saves and advances where documented. Do not depend on automatic screen reader Forms Mode.

Use efficient list navigation with one primary Tab stop, arrows, Home/End and appropriate page navigation. Provide labeled controls for insertion, deletion, merge, split, speaker reuse, review and history. Scope letter accelerators to the navigation surface. Keep original-media replay accessible from reading and editing. Do not make every timeline item a Tab stop. Provide equivalent pointer and touch actions without requiring dragging.

Separate speech captions, meaningful sounds, visual descriptions, standard and extended audio descriptions, and descriptive transcript entries. Preserve source ranges and speaker identity. Untimed entries remain explicitly untimed; do not invent boundaries. Overlapping transcript speech is legitimate. Consolidation must preserve source meaning and be undoable. Distinguish estimated narration duration from actual generated duration.

## Recognition and human review

Use intelligent defaults and approved local or authorized processing. Allow manual authoring and import. Targeted transcription may process a measured range using the existing engine; show progress, cancellation, a reviewable draft and explicit replacement confirmation. Never silently overwrite reviewed text. Recognition can omit meaningful synthesized or overlapping speech or hallucinate words. Do not treat screen reader speech as noise by default. Review meaningful interface announcements and visual information with the source media. Speech recognition alone cannot establish visual descriptions.

CourseBuilder Build 50 demonstrates targeted local transcription, with recognition quality unresolved for overlapping VoiceOver. Test conventional speech, clear synthesized announcements and overlapping speech before expanding recognition technology. AccessibleTranscriptEditor is a separate potential consumer of the pattern; integration is not assumed complete.
