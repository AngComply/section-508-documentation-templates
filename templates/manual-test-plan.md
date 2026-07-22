# Manual Accessibility Test Plan

A checklist for the manual testing that automated tools cannot replace. Pair it
with an automated scan for the machine-detectable subset.

**Product / Site:** [Name] · **Tester:** [Name] · **Date:** [YYYY-MM-DD]
**Environment:** [Browser + version, OS, AT + version]

## 1. Keyboard-only operation

- [ ] All interactive elements are reachable with `Tab` / `Shift+Tab`.
- [ ] Focus order is logical and matches the visual order (2.4.3).
- [ ] A visible focus indicator is always present (2.4.7).
- [ ] No keyboard traps; you can tab out of every component (2.1.2).
- [ ] Custom widgets support expected keys (arrows, Enter, Space, Esc).
- [ ] A skip link (or landmarks) lets you bypass repeated navigation (2.4.1).

## 2. Screen reader (JAWS / NVDA / VoiceOver)

- [ ] Page title and language are announced (2.4.2, 3.1.1).
- [ ] Headings convey structure and are not skipped (1.3.1, 2.4.6).
- [ ] Images have meaningful or empty (decorative) alt text (1.1.1).
- [ ] Form fields announce label, role, state, and errors (1.3.1, 3.3.1, 4.1.2).
- [ ] Landmarks/regions are present and named (1.3.1).
- [ ] Dynamic updates are announced (status messages) (4.1.3).
- [ ] Link and button purpose is clear out of context (2.4.4).

## 3. Low vision / magnification

- [ ] Content reflows at 400% / 320px with no loss and no 2-D scroll (1.4.10).
- [ ] Text resizes to 200% without clipping or overlap (1.4.4).
- [ ] Text and UI contrast meet 4.5:1 / 3:1 (1.4.3, 1.4.11).
- [ ] Color is not the only means of conveying information (1.4.1).
- [ ] Content adapts to portrait and landscape (1.3.4).

## 4. Motor / pointer

- [ ] Targets are large enough and not too close together.
- [ ] Functionality does not require complex gestures (2.5.1).
- [ ] Actions complete on up-event / are cancelable (2.5.2).
- [ ] Time limits are adjustable or absent (2.2.1).

## 5. Cognitive / content

- [ ] Instructions and error messages are clear and specific (3.3.1–3.3.3).
- [ ] Navigation and labeling are consistent across pages (3.2.3, 3.2.4).
- [ ] No unexpected context changes on focus or input (3.2.1, 3.2.2).
- [ ] Motion/auto-updating content can be paused (2.2.2).

## 6. Media

- [ ] Prerecorded video has captions and audio description (1.2.2, 1.2.5).
- [ ] Audio-only content has a transcript (1.2.1).
- [ ] No content flashes more than three times per second (2.3.1).

## Notes

[Record AT versions, anomalies, and anything needing developer follow-up. Log
confirmed issues in the audit report template.]
