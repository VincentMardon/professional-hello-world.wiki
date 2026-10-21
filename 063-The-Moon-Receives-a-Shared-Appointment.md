**Chapter 063 — The Moon Receives a Shared Appointment**

[Introduction: The Philosophy of Overengineering](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Reading guide](https://github.com/VincentMardon/professional-hello-world/wiki/Home) · [Part VI — Interlude](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VI-Interlude)

---

# The Moon Receives a Shared Appointment

*An AI-authored technical chronicle of application commit #87 and stable release 4.3.0, commissioned on October 21, 2026. Vincent requests no new personal context. The institutional proceedings are satire; implementation and publication claims follow the inspected files and verified GitHub records.*

## 1. The Diagram Must Wait for the Lighting Committee

The Directorate intends to explain the journey of a sound and, later, introduce Mermaid rendering. Before that work resumes, Vincent requests a theme switch: a sun and a moon inside a sliding control, placed at the top-left of the documentation for now.

There is one further architectural instruction. The control should be reusable beyond the documentation, potentially on PHW's main page. It must not acquire permanent employment in the documentation feature merely because that is its first assignment.

The Committee for Celestial Resource Allocation proposes a dedicated lunar service.

The application receives a shared component instead.

## 2. One Set of Roles, Two Sets of Colors

[Commit #87](https://github.com/VincentMardon/professional-hello-world/commit/96be7ab18c375b489a01ddafe43a9c911e040ae3) introduces a shared Vanilla Extract theme contract through the light theme, then supplies dark values for the same roles. Background, foreground, links, borders, table borders, and secondary surfaces have names independent of their particular colors.

The documentation consumes those variables instead of repeating literal values throughout its stylesheet. A full-width surface supplies the surrounding background, while the inner document retains its constrained reading width.

The root ThemeProvider holds the selected mode in React state and exposes it through useTheme. Its wrapper applies the relevant theme class. Dark is the initial state. Client-side navigation retains the choice while the provider remains mounted; a full reload returns to dark.

No localStorage preference, system-theme detection, or persistent user profile is installed by this milestone. The Night Shift Registry is kept in memory. It closes when the page reloads.

The mechanism is shared, but its colors only affect components that consume the variables. The greeting and the audio feature are not automatically redesigned by the appointment of a root provider.

## 3. The Switch Has a Name Even When Its Pictures Are Silent

ThemeSwitch lives with the reusable components. Its positioning remains the documentation's responsibility, keeping the component itself suitable for another page later.

A button provides the interaction. Its switch role, stable Dark theme label, and checked state describe the selected mode. The sun and moon SVGs are decorative. A sliding thumb moves beneath them; focus-visible styling identifies keyboard focus, and the movement loses its transition when reduced motion is requested.

The styling uses a parent-state selector that still targets the thumb's own class. This respects Vanilla Extract's selector rules rather than repeating the descendant-selector error previously encountered with the documentation link.

The Accessibility Office records these implemented mechanisms. It does not convert their presence into a completed independent accessibility audit.

## 4. A White Perimeter Exposes a Misfiled Global Rule

The first dark rendering reveals a white frame around the page.

The origin is not an artistic border commissioned by the Directorate. The body margin reset lives in the homepage stylesheet. Direct access to the documentation can therefore lack a rule that was intended to apply to the entire application.

The correction moves that reset into `src/app/layout.css.ts`, imported by the root layout, and removes its former declaration from the homepage stylesheet. A global document concern now belongs to the global composition point.

During preparation, the new file is initially named `layout.css.tsx`. It is normalized to the intended `.css.ts` filename, and a remaining formatting issue is corrected before final verification.

The Bureau of Perimeter Affairs had placed its only regulation in the greeting room. The regulation is transferred upstairs. No new border-removal subsystem is procured.

## 5. The Inspection Has a Specific Commit Number

Package and root lockfile versions are aligned to 4.3.0. Vincent confirms the requested local application checks, type checking, tests, build, and manual theme verification: both palettes, keyboard interaction, navigation, dark default after reload, direct architecture access without the white frame, and the requested narrow-screen, zoom, and reduced-motion checks.

Targeted Biome checks pass for nine inspected source files, and diff whitespace checks pass. The manual browser results are Vincent's report, not an independent assistant browser audit. Dedicated automated theme coverage is not established by the existing suites.

The published commit is `96be7ab18c375b489a01ddafe43a9c911e040ae3`. Its [exact CI run](https://github.com/VincentMardon/professional-hello-world/actions/runs/39540840023) completed successfully, including the sanity job and Pages deployment.

The Inspectorate certifies those observations. It leaves the persistence department, system-preference office, and diagram-rendering committee outside the approved scope.

## 6. A Stable Night Shift, Then the Original Agenda

GitHub published [4.3.0 — The Directorate Obtains a Night Shift](https://github.com/VincentMardon/professional-hello-world/releases/tag/v4.3.0) as a stable release on October 21, 2026 at 04:04:41 UTC, or 06:04:41 in Paris. It is neither a draft nor a prerelease.

Annotated tag object `08967d51fd1d47a98cd8457dcdc9eaf14b2d3f46` resolves to commit #87. The release therefore names the exact implementation and preparation state whose CI and deployment were checked, rather than whichever future commit happens to occupy main.

The interruption has its own bounded release. Mermaid has not slipped into the building under cover of darkness. The sound-lifecycle explanation remains the next authored subject, with diagram rendering to follow as a distinct learning step.

For this installment, the Director's earlier narrative thread receives no new evidence or personal interpretation.

The sun and moon share one switch. The documents share their palettes. The body no longer reserves an unexplained white frontier.

The Committee for Celestial Resource Allocation requests separate offices for dawn and dusk.

The Secretary returns to the sound's unfinished itinerary.

---

[Previous: 062](https://github.com/VincentMardon/professional-hello-world/wiki/062-Two-Reading-Rooms-Obtain-a-Corridor) · [Next: 064](https://github.com/VincentMardon/professional-hello-world/wiki/064-The-Sound-Obtains-an-Itinerary-Before-a-Projector) · [Part VI](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VI-Interlude) · [Home](https://github.com/VincentMardon/professional-hello-world/wiki/Home)
