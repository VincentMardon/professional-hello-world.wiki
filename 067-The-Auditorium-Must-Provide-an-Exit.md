**Chapter 067 — The Auditorium Must Provide an Exit**

[Introduction: The Philosophy of Overengineering](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Reading guide](https://github.com/VincentMardon/professional-hello-world/wiki/Home) · [Part VI — Interlude](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VI-Interlude)

---

# The Auditorium Must Provide an Exit

*An AI-authored technical chronicle of application commit #94, commissioned on October 21, 2026. Vincent authorizes continuation without a personal contribution for this installment. The administrative proceedings are satire; the technical and publication record follows inspected source and verified GitHub evidence.*

## 1. The Remote Control Requests a Larger Room

The diagram reader already has a percentage slider. The next capability gives that percentage somewhere more useful to operate: automatic fitting to the available width and native fullscreen presentation.

[Commit #94](https://github.com/VincentMardon/professional-hello-world/commit/9adaf76a7dd29c939a275070671b798ee104493c) separates viewport behavior into useDiagramViewport. Mermaid remains responsible for producing the SVG; the new hook manages the space in which the visitor reads it.

The Committee for Auditorium Expansion proposes enlarging the actual documentation building.

The browser already has a fullscreen API. Procurement is redirected to the implementation desk.

## 2. Fit Is a Mode, Not a Convenient Guess

ResizeObserver tracks the viewport's content width. The hook compares that available space with the diagram's SVG reference width, calculates a percentage, rounds it down, and bounds it between 1 and 300 percent.

While Fit width is active, resizing the available space changes the calculated zoom. Moving the slider, pressing minus or plus, or choosing 100 percent returns to manual scaling. The reader therefore has two understandable policies: follow the room, or retain the visitor's chosen scale.

The lower bound extends from 25 to 1 percent so larger diagrams can be reduced further on narrow screens. Fitting concerns width. It does not promise that an entire tall sequence will fit vertically, and the numerical bounds remain real limits rather than ceremonial suggestions.

The Office of Approximate Fit is asked to stop reporting a guessed percentage as a measurement.

## 3. The Browser Owns the Fullscreen State

The fullscreen action requests fullscreen on the figure containing the reader. The diagram and its controls enter together. The hook listens for fullscreenchange and compares the browser's active fullscreen element with that figure.

That distinction matters when the visitor leaves through the browser's own mechanism, including Escape. A button's private memory of having been clicked is not authoritative evidence that fullscreen remains active.

Unavailable fullscreen and rejected requests produce readable messages. The implementation relies on native support; it does not install a simulated fullscreen fallback. Source inspection establishes those branches exist, not that deliberately denied requests have received automated coverage.

Theme foreground and background are applied to the fullscreen figure, while the diagram region can scroll in both directions. The source disclosure remains available within a bounded area.

## 4. A Clearly Marked Exit Is Not an Optional Architectural Ornament

Vincent points out that browser gestures and Escape are not substitutes for a visible close command. A cross at the top-right gives mouse and touch users an explicit exit. The existing text exit command remains available as well.

The layout reserves space above the controls so the cross does not sit on top of the zoom slider. Its button has a readable accessible name and visible keyboard focus.

Source review catches two small discrepancies before preparation: inconsistent fullscreen-state spelling between the hook and component, and a fullscreen foreground mistakenly assigned the background color. A missing space in the close button's accessible name is corrected too.

These corrections are useful precisely because they are concrete. The institution does not need a new emergency-exit microservice. It needs the existing state, color roles, and label to agree.

The Committee for Invisible Emergency Signage is dissolved before opening its first meeting.

## 5. The Inspection Has Limits and a Commit Hash

Vincent confirms the requested manual fitting and fullscreen checks, including both themes, resizing, and closure through the cross and Escape. He confirms local checks, type checking, tests, and production build, then repeats checks after version alignment.

Targeted Biome checks passed for five documentation feature files during review. Diff whitespace checks pass. The manual results are Vincent's account, not an independent assistant browser audit. Dedicated automated fullscreen, ResizeObserver, and denied-request coverage is not established.

Published main matches `9adaf76a7dd29c939a275070671b798ee104493c`. Its [exact CI run](https://github.com/VincentMardon/professional-hello-world/actions/runs/39640802283) completed successfully, including the sanity job and Pages deployment.

The documentation reader gains behavior; the audio generator and playback path remain unchanged. This is a tooling milestone under PHW's explicit versioning convention, not a release created solely because another page was added.

## 6. A Tag Is Not Yet an Inauguration

Package and root lockfile versions are aligned to 4.4.2. At this chapter's verification, remote annotated tag object `a6ef609daa675a436fbd5cee3668b46413bc1ab4` resolves to commit #94. GitHub's public release list still identifies 4.4.1 as the latest published release; the 4.4.2 GitHub release remains pending.

The record distinguishes those events rather than treating a successful deployment or a remote tag as a published GitHub release. A later publication update can complete this section without rewriting the inspection history.

### Publication Update — The Auditorium Is Officially Open

GitHub subsequently published [4.4.2 — The Projector Opens Its Auditorium](https://github.com/VincentMardon/professional-hello-world/releases/tag/v4.4.2) as a stable release on October 21, 2026 at 17:13:13 UTC (19:13:13 in Paris). It is neither a draft nor a prerelease. The annotated tag remains on preparation commit #94, `9adaf76a7dd29c939a275070671b798ee104493c`, whose successful exact-commit CI and Pages deployment are linked above.

The preceding pending-release account preserves this chapter's original verification state. This update completes the publication record without changing the implementation or adding a personal account.

No new personal account is entered here. Earlier threads receive no additional inference.

The diagram fits the width. The auditorium can open. The visitor can leave through a visible button.

The Secretary approves the floor plan on the unusual grounds that it includes a way out.

---

[Previous: 066](https://github.com/VincentMardon/professional-hello-world/wiki/066-The-Remote-Control-Renegotiates-the-Version-Numbers) · [Next: 068](https://github.com/VincentMardon/professional-hello-world/wiki/068-The-Refusal-Forms-Receive-Their-Own-Hearing) · [Part VI](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VI-Interlude) · [Home](https://github.com/VincentMardon/professional-hello-world/wiki/Home)
