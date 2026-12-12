# Buttons Pattern

## Why this pattern exists

Buttons perform actions.

Links go places.

Using the right element helps keyboard users, screen reader users, voice control users, and everyone else understand what will happen.

## Use a button when

- The control starts, stops, submits, saves, opens, closes, deletes, plays, pauses, repeats, converts, analyzes, or changes something on the current page.

## Use a link when

- The control navigates to another page, document, section, or external resource.

## Button requirements

- Use a native button element whenever practical.
- Provide a clear visible label.
- Make the accessible name match the visible label whenever practical.
- Ensure the focus indicator is visible.
- Support Enter and Space through native button behavior.
- Do not use disabled controls when a helpful explanation would be better.

## Button labels

Good labels:

- Start Practice
- Stop Practice
- Repeat Last Call
- Save Changes
- Download Report

Weak labels:

- Click Here
- Submit when the action is not clear
- Go when the destination is not clear
- Icon-only controls without a clear name

## Action buttons with alternate actions (December 11, 2026)

- Use an ordinary native button for a changing action label, such as Play/Pause, Start Recording/Stop Recording, or Pause Recording/Resume Recording. Do not expose aria-pressed or aria-checked on these action buttons.
- After a successful transition, announce the resulting state once through the existing status mechanism (for example, Playing or Paused), and expose the next available action as the visible and accessible label. Keep the same control and focus when it remains available. Preserve established user-selected feedback modes.
- Derive the label and feedback from actual state, not merely activation. Report failures accurately. Automatic completion should expose the appropriate next action and announce completion once. Avoid duplicate pause/completion announcements and competing messages when another workflow already explains the transition.
- Genuine toggle buttons use a stable visible and accessible name with aria-pressed reflecting the actual state (for example, Mute, pressed/not pressed). Do not repeat the native state announcement unnecessarily. Use native checkboxes or switches for appropriate settings and aria-expanded for disclosures, not aria-pressed.
- Test Enter, Space, pointer, voice control, focus retention, repeated transitions, failures, automatic completion, and screen reader speech with JAWS and NVDA. Verify visible status and accessible names, roles and states; do not rely on speech alone.

Evidence: AccessibleScreenCapture Pro Beta 25, source ab66209, user observation December 10, 2026. Beta 27 is the initial remediation candidate; runtime verification pending.
