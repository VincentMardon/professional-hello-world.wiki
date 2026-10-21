**Chapter 066 — The Remote Control Renegotiates the Version Numbers**

[Introduction: The Philosophy of Overengineering](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Reading guide](https://github.com/VincentMardon/professional-hello-world/wiki/Home) · [Part VI — Interlude](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VI-Interlude)

---

# The Remote Control Renegotiates the Version Numbers

*An AI-authored technical chronicle of application commit #92 and stable release 4.4.1, commissioned on October 21, 2026. Vincent chooses a technical account without new personal context. Administrative proceedings are satire; technical and publication claims follow inspected sources and verified GitHub evidence.*

## 1. A Projector Deserves Something to Press

The Bureau's diagrams can be read, but their details deserve closer inspection. Vincent requests zoom buttons, a slider, a reset, and eventually an enlarged viewing space. The work is divided into manageable capability increments rather than declaring the entire projection room complete at once.

[Commit #92](https://github.com/VincentMardon/professional-hello-world/commit/65357a731bfac26b26d82957feeb66be20f29af0) delivers the first increment: independent zoom from 25 to 300 percent for each diagram, minus and plus buttons, a percentage slider and output, and a return to 100 percent.

The Committee for Magnification proposes redrawing every arrow whenever the visitor moves the slider.

The rendering effect does not receive zoom as a dependency. The proposal is therefore rejected before acquiring a budget.

## 2. One Hundred Percent Receives a Definition

The renderer reads the SVG viewBox width and stores it as a CSS variable. That reference width, multiplied by the selected scale, determines the displayed width. One hundred percent means the SVG's reference width, not an instruction to squeeze everything into the available column.

Inline SVG sizing constraints are removed. The existing scrollable region accommodates an enlarged diagram. The selected percentage remains in the component while a theme change regenerates its SVG; each diagram keeps its own zoom state.

During implementation, a missing var call in the copied CSS formula makes the width declaration invalid. The browser ignores it, leaving the apparent zoom disconnected from the drawing. Source inspection identifies the exact expression and restores the working calculation.

The Bureau records the difference between a percentage changing and a diagram changing size. It declines to treat the first as adequate evidence of the second.

## 3. The Telephone Rejects the Original Control Desk

The initial controls have large buttons, a fixed-width slider, and a wrapping layout. On a phone-sized viewport the command desk becomes several disorderly rows.

The correction uses a compact five-column grid: minus, a shrinkable slider, percentage, plus, and reset. Default figure side margins are removed to recover useful reading width. Smaller button dimensions and explicit shrink behavior keep the controls from claiming the entire corridor.

A later inspection catches a lost grid declaration and restored large button sizes. Those are corrected before final validation rather than preserved as an accidental second design system.

Biome also requests a semantic fieldset instead of a div with a group role. The implementation adopts the named fieldset and resets its native border, padding, and minimum width. The controls retain accessible names and focus styling.

The Small Screens Office grants the remote control a desk. It refuses the original conference table.

## 4. Versioning Becomes Explicitly Part of the Work

Vincent explains that the numbers themselves belong to PHW's lore. A small new capability can advance the third number. The project must describe that convention honestly rather than claim that every increment follows strict Semantic Versioning.

He also draws a scope boundary: documentation releases concern capabilities of the reader and tooling. A routine Next.js documentation route, a new page, or another diagram using an unchanged renderer is content work, not an automatic release trigger. Such content can be committed and deployed between capability milestones.

That threshold does not automatically govern the real PHW homepage, where a technically small change can carry its own artistic significance. Existing releases remain history; the clarification does not renumber them.

The rules are recorded in AGENTS, the release process, and the delivery plan. The imagined prospect of numbers such as 23.15.289 remains an artistic direction, not a requirement to manufacture empty releases.

The Registry of Numerical Restraint requests reassignment.

## 5. The Published Evidence

Package and root lockfile versions align to 4.4.1. Vincent confirms the requested corrections, local checks, type checking, tests, and production build. Targeted Biome checks and diff whitespace checks pass. Dedicated automated zoom coverage and an independent assistant browser audit are not established.

The published commit is `65357a731bfac26b26d82957feeb66be20f29af0`. Its [exact CI run](https://github.com/VincentMardon/professional-hello-world/actions/runs/39585783752) completed successfully, including the sanity job and Pages deployment.

GitHub published [4.4.1 — The Projector Receives Its Remote Control](https://github.com/VincentMardon/professional-hello-world/releases/tag/v4.4.1) as a stable release on October 21, 2026 at 10:41:58 UTC, or 12:41:58 in Paris. It is neither a draft nor a prerelease. Annotated tag object `89425db77e10c19fd6d0b9acbdd67095ddb4e747` resolves to that same preparation commit.

Fitting and fullscreen remain later capabilities. Audio behavior and theme persistence remain unchanged. No additional personal interpretation is entered into this installment.

The diagram grows. The percentage agrees. The page has not acquired another manuscript merely to justify a release.

The Secretary presses 100 percent and closes the magnification hearing.

---

[Previous: 065](https://github.com/VincentMardon/professional-hello-world/wiki/065-The-Projector-Requires-a-Queue-and-a-Footnote) · [Next: 067](https://github.com/VincentMardon/professional-hello-world/wiki/067-The-Auditorium-Must-Provide-an-Exit) · [Part VI](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VI-Interlude) · [Home](https://github.com/VincentMardon/professional-hello-world/wiki/Home)
