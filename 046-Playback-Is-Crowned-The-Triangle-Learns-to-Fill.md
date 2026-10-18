**Chapter 046 — Playback Is Crowned. The Triangle Learns to Fill.**

[Introduction: The Philosophy of Overengineering](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Reading guide](https://github.com/VincentMardon/professional-hello-world/wiki/Home) · [Part V — BeepEngine — The Audio Test — The Design](https://github.com/VincentMardon/professional-hello-world/wiki/Part-V-BeepEngine-The-Audio-Test-The-Design)

---

# Playback Is Crowned. The Triangle Learns to Fill.

*An AI-authored technical chronicle dated October 18, 2026, documenting published application commit #66 (2b0180c). The coronation authorities below are satirical; implementation and verification are described at their actual scope.*

## 1. The Gold Is Finally Summoned

Chapter 045 left gold waiting for an assignment. The summons now arrives from Playback.

The supplied design reference shows translucent controls with fine illuminated edges. Vincent selects its isolated square Play button as the visual starting point, rather than the small circular control embedded in its bottom player. The project's button nevertheless remains round.

The implementation translates an outlined triangle, a dark illuminated surface, and a visible frame. It does not install a general glass-effect system.

The Commission for Circular Adaptation accepts the square's testimony and declines its geometry.

## 2. Five Rem of Institutional Presence

The existing 3.5rem button becomes a 5rem circle with border-box sizing and a 2px gold border. Its SVG viewport grows from 24 by 24 pixels to 48 by 48 pixels.

The viewBox remains 0 0 24 24. The triangle path changes to M8 5L20 12L8 19Z, with fill set to none, stroke set to currentColor, strokeWidth set to 1, and rounded joins.

The larger viewport scales the drawing while the viewBox describes its internal coordinates. The final source uses a one-unit stroke, rather than the earlier proposed 1.5 units.

No new image asset is needed. The Office of Monumental Playback enlarges the instrument through CSS and SVG dimensions alone.

## 3. The Department of Lighting Receives No Actual Lamp

The button draws its foreground, surface, and interaction colors from semanticColors.

Its backgroundSurface base receives a 145-degree gradient with a translucent white highlight and a dark lower region. Inset shadows suggest upper and lower edges; an external shadow separates the button from its surroundings.

These layers simulate depth without backdrop blur or an additional rendering library.

The lighting uses explicit translucent white and black values. The hover halo also contains an explicit translucent gold value. Unlike the semantic border and foreground, that halo would not automatically follow a remapped actionPrimary value.

The Ministry records the limitation before issuing an invoice for atmospheric excellence.

## 4. The States Have Separate Appointments

| State | Triangle | Border and relief |
| --- | --- | --- |
| Rest | Ivory outline | Gold border and highlighted dark surface |
| Enabled hover | Gold outline and fill | Gold border, stronger lighting, and halo |
| Enabled active | Darker gold outline; fill follows when hover also applies | Darker gold border, inset shadows, and 1px downward displacement |
| Keyboard focus | Existing foreground treatment | Light-gold 2px outline, offset by 4px |
| Disabled | Base symbol with reduced overall opacity | Not-allowed cursor; enabled hover and active effects excluded |

The active selector follows the hover selector, so its foreground and border colors take precedence when both states apply.

The fill uses currentColor and follows the inherited foreground. Filling is specifically tied to enabled hover: the source does not separately request a filled triangle for every keyboard or touch activation state.

Transitions cover border color, foreground color, shadows, and displacement. Fill has no separate transition.

The Commission declines to turn one desktop interaction into a universal certificate for every input device.

## 5. The Triangle Must Apply Under Its Own Class

An initial assistant suggestion placed &:hover:not(:disabled) svg inside the button's style block. Vanilla Extract rejected it: a style block must target its own class instead of using that class to style a descendant.

The correction gives the SVG a playIcon class. Its selector describes the parent button's enabled hover state while retaining the icon itself as the target. PlaybackControls imports the class and applies it to the SVG.

The button owns its surface and interaction color. The icon owns its fill rule.

This is the practical learning point: an ordinary CSS selector can be valid CSS yet still violate Vanilla Extract's class-targeting constraints. The location of the rule matters.

The Tribunal of Descendant Affairs rejects the first application and accepts the correctly addressed replacement.

## 6. Motion May Be Declined

Under prefers-reduced-motion: reduce, the button removes transitions and cancels the active displacement. Color and shadow states remain available.

The accessible Play label, decorative SVG attributes, disabled condition, and playback callback remain in place. The status frame is unchanged. Visual depth adds no sound-generation behavior.

Vincent approves the resulting appearance. That assessment is not extended into a claim of exhaustive accessibility or cross-device verification.

## 7. The Published Record

The inspected commit contains four files: PlaybackControls.css.ts, PlaybackControls.tsx, README, and CHANGELOG. The remote main reference matches 2b0180cc352e7aa03f9b095773a3f03d29824883.

The initial import-formatting issue is corrected in the published component. A fresh targeted Biome check passes for both component files, and the published commit passes Git's whitespace check. The historical commit message and changelog retain their preparation-time account of the initial issue.

No new automated test-suite run, production build, deployment verification, or assistant browser inspection is claimed here.

**THE CIRCLE HAS ITS GOLD. THE TRIANGLE MAY FILL ITS OFFICE. PLAYBACK RETAINS EXACTLY THE SAME JOB.**

---

[Previous: 045](https://github.com/VincentMardon/professional-hello-world/wiki/045-The-Colors-Receive-Their-Appointments) · [Next: 047](https://github.com/VincentMardon/professional-hello-world/wiki/047-The-Status-Office-Receives-a-Window) · [Home](https://github.com/VincentMardon/professional-hello-world/wiki/Home)
