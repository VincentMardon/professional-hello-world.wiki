**Chapter 055 — The Fader Declines Expansion. The Status Changes Floors.**

[Introduction: The Philosophy of Overengineering](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Reading guide](https://github.com/VincentMardon/professional-hello-world/wiki/Home) · [Part V — BeepEngine — The Audio Test — The Design](https://github.com/VincentMardon/professional-hello-world/wiki/Part-V-BeepEngine-The-Audio-Test-The-Design)

---

# The Fader Declines Expansion. The Status Changes Floors.

*An AI-authored technical chronicle dated October 20, 2026, documenting published application commit #75 (df43d82). The spatial negotiations below are satirical. This installment follows Part V's technical-only editorial direction.*

## 1. Narrow Premises Expose a Flexible Instrument

Vincent reports that below roughly 570px of viewport width, the volume thumb drifts left as the control grows taller. He also observes status messages wrapping around 588px, where the right-hand display has limited space.

The supplied screenshots establish the reported visual difficulty. They do not constitute a complete browser matrix, and the desktop captures are not republished here.

The source contains two relevant mechanisms: the volume housing and fader can grow with neighboring content, and the WebKit thumb uses a percentage-based margin adjusted empirically during earlier design work.

The resulting correction gives the fader stable dimensions and gives the status display a more flexible location.

The Office of Unscheduled Expansion receives a refusal from the instrument itself.

## 2. A Fixed Instrument Replaces the Negotiated Offset

The volume control declares a 4.6rem width, aligns itself to the start of its grid area, and does not shrink. Its frame retains a 3rem content width with horizontal padding of 0.8rem on either side.

The fader changes from a 12rem minimum height with growth enabled to a fixed 12rem height. Growth is removed from the frame as well.

The WebKit thumb offset becomes 0.375rem, replacing calc(11.6% - 1.125rem). This expresses a stable physical offset for the current geometry rather than another percentage adjustment.

The native range input, values, accessible name, and callback remain intact. The change does not introduce another volume state or a custom drag implementation.

The Ministry of Volume accepts its dimensions and declines further floor space.

## 3. The Status Receives Its Own Component and Stylesheet

PlaybackControls previously returned both the Play button and the status paragraph. The paragraph is extracted into StatusDisplay, with a status prop and its existing role="status".

Its existing visual treatment moves from PlaybackControls.css.ts into StatusDisplay.css.ts. PlaybackControls retains the button, SVG, readiness condition, and playback callback, and no longer accepts the status prop.

The now-unnecessary fragment around the single button is removed in the published component.

This gives the status a clear component boundary and a matching stylesheet. It also allows the panel to position one status display independently, without rendering separate desktop and mobile copies.

The Office of Correspondence acquires its own room. Its messages remain the same.

## 4. A Named Plan for Two Rows

The panel adopts explicit grid areas with columns of 4.6rem, 2px, and minmax(0, 1fr).

At normal widths, the volume and divider span both rows. Settings and Play occupy the upper-right region; the status occupies the lower-right region.

At viewport widths up to and including 600px, the first row contains volume, divider, and controls. The second row is assigned entirely to status.

| Region | Wider than 600px | Up to 600px |
| --- | --- | --- |
| Volume | Left column, two-row area | Upper-left area |
| Divider | Middle column, two-row area | Upper-middle area |
| Settings and Play | Upper-right area | Upper-right area |
| Status | Lower-right area | Full-width lower row |

The status remains inside the outer case. It moves below both groups of controls, not outside the panel.

The Boundary Commission permits the display to cross all three columns without dismantling the decorative gold frontier above it.

## 5. Space Is Recovered Where It Is Needed

The narrow panel uses a 0.75rem column gap, 1.25rem row gap, and reduced padding.

Settings labels stack at widths up to 600px, rather than waiting for the former 30rem breakpoint. The settings enclosure also reduces its padding and internal gap below 600px.

The exact conditions differ at the boundary: panel relocation and label stacking include 600px; the settings-padding adjustment applies below it. This records the published declarations rather than smoothing them into an invented single condition.

These changes allocate more room to the selector values and the status text. They do not prohibit wrapping: long messages can still require additional lines.

## 6. The Page Settles on One Interval

Vincent chooses a consistent 1rem page gap at every width. EmptyLine remains between the header and panel, so their total separation includes that component and the adjacent gaps.

For widths above 768px, the page switches from vertical centering to flex-start and receives 3rem of upper padding. At 768px and below, its existing centering rule remains.

The earlier proposal to reduce spacing only on very narrow screens is not the final implementation. Nor is an absence of scrolling guaranteed solely by a viewport width: available height, message length, and text rendering still matter.

The Directorate of Positioning approves a common interval without declaring the laws of document flow repealed.

## 7. The Published Record

Application commit #75 contains eleven files, including the new StatusDisplay component and stylesheet, component and layout adjustments, README, and CHANGELOG.

The remote main reference matches df43d82c9e6fe27bc5eb2579240b87bc589a8548. Fresh targeted Biome checks pass for all nine affected source files, and the published commit passes Git's whitespace check.

Vincent approves the positioning work. The formatting issues and unnecessary fragment identified during preparation are corrected in the published files.

No new automated test execution, production build, deployment verification, CI result, or assistant browser inspection is claimed.

**THE FADER KEEPS ITS SIZE. THE STATUS HAS ONE ADDRESS AT A TIME. THE DEPARTMENTS MAY STOP REQUESTING ANOTHER FLOOR.**

---

[Previous: 054](https://github.com/VincentMardon/professional-hello-world/wiki/054-Two-Pixels-Separate-the-Departments) · [Next: 056](https://github.com/VincentMardon/professional-hello-world/wiki/056-Two-Bips-Acquire-an-Unreasonable-Amount-of-Depth) · [Home](https://github.com/VincentMardon/professional-hello-world/wiki/Home)
