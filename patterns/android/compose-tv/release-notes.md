---
id: release-notes
title: Release Notes
slug: /compose-tv/release-notes
---

# Release Notes

Catalog and per-pattern versions use semver (MAJOR.MINOR.PATCH). Catalog revisions are dated. Each release lists changes by pattern.

## 0.1.0 — 2026-12-09

The first release of the `android/compose-tv` stack: Foundations only, no component patterns yet. The rules come from screen reader testing in a production Compose app on Android TV, Google TV, and Fire TV, with TalkBack and Amazon VoiceView.

Foundations in this release:

- **Phone Foundations on a TV** — Which `android/compose` rules hold unchanged on a TV, which apply in a changed form, and which the TV rules replace. Touch target size does not apply, and nothing relies on TalkBack's swipe navigation.
- **Focusable Content** — Both TV readers land only where D-pad focus lands, so what a user needs to hear is on a focusable node. A non-focusable panel that restates the focused item is hidden, because it is spoken again whenever its text changes.
- **Group Names** — Replaces headings, which a TV reader never reaches. The group's name is a prefix on the label of the first item focused on entering the group, from either direction.
- **State in the Label** — VoiceView does not read `stateDescription` on Fire OS 6 and 7, so state is said in the label.
- **Childless Roles** — VoiceView says neither the role nor the activation hint for a merged node that still has children, where TalkBack on Google TV says both, so a role is set on a childless node.
- **Activation** — With TalkBack on, the D-pad center key becomes the click action, so an item activated by a key handler alone does nothing.
- **Position in Collections** — Position goes near the start of a long label, phrased as "N of M" in a row and as row and column in a grid, with the container's per-item position removed.
- **Screen and Pane Names** — VoiceView does not read pane titles, so a screen or pane is named in the label of its first focused item.
- **Focus Events After Scrolling** — Compose sends no focus event for an item that was entirely off screen before the D-pad move, so the reader's focus is checked and moved after such a move.
