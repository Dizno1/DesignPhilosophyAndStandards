# Build Review Checklist

Copy into the application build record. Complete each applicable item with Pass, Fail, Not tested or Not applicable (with reason). Include evidence and environment. Do not mark a planned test as passed.

## Build identity

- Project, build, source revision and date:
- Standards revision and applicable patterns:
- User outcome and changed workflows:
- Reused components, source revisions and licenses:
- Deviations, rationale, owner and follow-up:

## Implementation and functional regression

- Syntax, automated tests and package integrity.
- Actual changed workflow and previously working adjacent workflows.
- Save, reopen, migration, undo/redo, cancellation, errors and recovery.
- Focus order, initial focus, return focus, modal containment and escape.
- Keyboard-only access and shortcut conflicts in supported browsers and operating systems.
- Pointer, touch and voice control; no drag-only or shortcut-only functions.
- Names, roles, states, headings, landmarks and visible label consistency.
- Live announcements, duplicate speech, media interruption and progress status.

## Accessibility and visual checks

- Automated accessibility checks and manual WCAG 2.2 AA review of affected criteria.
- JAWS and NVDA; browse/virtual cursor and focus modes as applicable.
- VoiceOver on iOS when mobile is supported; other supported platform AT as appropriate.
- 320 CSS pixel reflow, 400 percent zoom, text spacing and 280 pixels where practical.
- Contrast against internal targets, approved palette, non-color cues and visible focus.
- Forced colors, reduced motion, target sizes and accessible error recovery.
- Cognitive load, instructions, predictable navigation and efficient task completion.
- Media alternatives and authoring support where applicable; evaluate ATAG 2.0 for authoring tools.

## Security and delivery

- Data handling, permissions, external services, dependency/license review and applicable security tests.
- No secrets, personal test data or .git directory in outgoing build archives.
- Verify archive contents and exact delivered filename; preserve the user's active Git repository.
- Document changes, actual tests, known limitations and next user test or decision.
- Release decision: development test build or approved release; unresolved issues and follow-up.

- Alternate-action buttons expose the next action without toggle state; confirmed transitions announce once, genuine toggles retain stable names and correct pressed states, and focus and feedback preferences are preserved.
