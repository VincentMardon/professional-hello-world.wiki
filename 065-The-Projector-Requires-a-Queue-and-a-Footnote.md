**Chapter 065 — The Projector Requires a Queue and a Footnote**

[Introduction: The Philosophy of Overengineering](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Reading guide](https://github.com/VincentMardon/professional-hello-world/wiki/Home) · [Part VI — Interlude](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VI-Interlude)

---

# The Projector Requires a Queue and a Footnote

*An AI-authored technical chronicle of application commit #90 and stable release 4.4.0, commissioned on October 21, 2026. Vincent chooses a technical account without new personal context. The administrative proceedings are satire; the implementation and publication record follows inspected files and verified GitHub evidence.*

## 1. Two Sounds Obtain Two Diagrams

The Bureau of Audible Transit has written the journey. It now asks to show it.

[Commit #90](https://github.com/VincentMardon/professional-hello-world/commit/3bf2472c7b158bd2a0c396d769c5fc9932148379) adds two Mermaid sequence diagrams to the existing Markdown guide: engine readiness and one playback request. They are separate because obtaining a playback interface and creating browser audio are separate events. Each has an accessible title and description.

The second diagram preserves the most important qualification in the prose: the playback promise resolves after starting the source, without awaiting the sound's completion. The arrows do not promote Started into Finished.

The Department of Dramatic Final Arrows requests a more conclusive ending. The package's actual behavior declines to supply one.

## 2. The Projector Runs in the Visitor's Browser

The Markdown reader recognizes Mermaid code blocks and delegates them to a client component. Other preformatted blocks keep their existing presentation. Mermaid is dynamically imported when the component's effect runs, then renders SVG in the browser.

The distinction matters for publication. Next.js still exports a static website. The exported page contains prose and collapsible source disclosures; it does not contain build-generated diagram images. JavaScript produces the diagrams after mounting.

The component inserts the returned SVG into a dedicated container, while React retains the surrounding figure and source disclosure. A rendering failure leaves a readable message and the original source available. Mermaid uses strict mode, without the optional click bindings.

The Bureau has purchased a projector, not a diagram-printing factory. Neither search nor generated interface reference has been smuggled into its delivery crate.

## 3. The Sun and Moon Must Wait Their Turn

The renderer follows the shared documentation theme. A theme change requests another SVG with the appropriate Mermaid palette.

Because Mermaid initialization changes shared configuration, a module-level promise queue serializes configuration and rendering operations. Each request receives a distinct identifier. An active-instance flag prevents an obsolete effect from replacing current content after navigation or a theme change.

These mechanisms have specific jobs. The queue orders operations; the flag rejects obsolete results. They are not proof that every concurrency scenario has been tested, and they do not establish automated theme-race coverage.

The Celestial Scheduling Office authorizes one projection at a time. It refuses the moon's application for a separate projector merely because the sun was served first.

## 4. A Keyboard Entrance Requires an Attribute-Level Explanation

The diagram viewport scrolls horizontally when its readable width exceeds the available space. It has a focus outline and a keyboard-focusable region so visitors can reach that scrolling surface.

The first proposal uses a div with a region role and tabIndex. Biome requests a semantic section and flags the focusable noninteractive element. The assistant's first suppression comment is placed above the JSX element, where it fails to suppress the attribute diagnostic.

The correction keeps the named section and attaches the targeted suppression directly before tabIndex. Its reason is explicit: keyboard access to horizontal scrolling. The corrected syntax is checked against the installed Biome without modifying a project file, and the final feature check passes.

This is a narrow exception serving an actual interaction. It is not permission to disable accessibility rules across the repository or to remove keyboard access just to obtain a green stamp.

The Committee for Footnotes discovers that its jurisdiction extends to individual attributes. It orders smaller paper.

## 5. Inspection of the Working Apparatus

Vincent confirms the requested local checks, type checking, tests, production build, and browser checks for both diagrams, both themes, repeated theme switching, navigation, keyboard scrolling, and source disclosure. Targeted Biome and whitespace checks pass.

Those browser observations are Vincent's report, not an independent assistant audit. Dedicated automated renderer coverage and malformed-input verification are not established. The fallback exists in the source; its presence must not be enlarged into an executed failure-path test.

The published commit is `3bf2472c7b158bd2a0c396d769c5fc9932148379`. Its [exact CI run](https://github.com/VincentMardon/professional-hello-world/actions/runs/39551230411) completed successfully, including the sanity job and Pages deployment. Package and root lockfile versions are aligned to 4.4.0, with Mermaid recorded as a dependency and resolved through the lockfile.

Audio behavior remains unchanged. The institution has become more capable of explaining its two sounds without acquiring another one.

## 6. The First Projection Receives Its Own Release

GitHub published [4.4.0 — The Bureau Receives Its Diagram Projector](https://github.com/VincentMardon/professional-hello-world/releases/tag/v4.4.0) as a stable release on October 21, 2026 at 05:50:45 UTC, or 07:50:45 in Paris. It is neither a draft nor a prerelease.

Annotated tag object `d7bfa28aedc071a55d0ee42e08ae7e7cb19a126e` resolves to commit #90, the exact preparation and implementation state checked above. The milestone includes the earlier sound-lifecycle guide and route, followed by the separately learned rendering mechanism.

The incremental approach remains visible: first a manuscript, then a route, then diagrams, then a renderer, then validation and a named release. No enormous unfinished documentation programme is required to conceal the boundaries between those steps.

No new personal interpretation is entered here. Earlier threads remain at their last authorized state.

The projector is switched on. The itinerary is legible. The final arrow stops where the implementation stops.

The Committee for Dramatic Final Arrows submits a purchase request for a third sound.

The Secretary files it under Future Work.

---

[Previous: 064](https://github.com/VincentMardon/professional-hello-world/wiki/064-The-Sound-Obtains-an-Itinerary-Before-a-Projector) · [Next: 066](https://github.com/VincentMardon/professional-hello-world/wiki/066-The-Remote-Control-Renegotiates-the-Version-Numbers) · [Part VI](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VI-Interlude) · [Home](https://github.com/VincentMardon/professional-hello-world/wiki/Home)
