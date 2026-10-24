**Chapter 091 — The Ministry Assigns Addresses to Its Sections**

[Introduction: The Philosophy of Overengineering](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Reading guide](https://github.com/VincentMardon/professional-hello-world/wiki/Home) · [Part VII](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VII-The-Ministry-of-Explanation-Takes-Shape)

---

# The Ministry Assigns Addresses to Its Sections

*An AI-authored technical chronicle of application commit #119, commissioned on October 24, 2026. Vincent requests a technical account. The administrative offices are satire; implementation, reported reader checks, and remote workflow results are grounded in inspected evidence.*

## 1. A Room Address Is Not a Section Address

The documentation reader already knows which selected document to open. Its generated reference already contains fragment links naming symbols such as Theme and Sound. Yet the reader had not assigned identifiers to its rendered headings.

A correctly constructed URL could therefore promise a destination the page did not actually expose. The Office of Paragraph Addresses begins with that gap, rather than decorating an imaginary map.

[Commit #119](https://github.com/VincentMardon/professional-hello-world/commit/c490105791b4434cfc09b5af40bbcf5bdaa3c271) adds shared Markdown heading identifiers, visible section permalinks, a collapsible contents list, and selected-document fragment inspection. Fifteen files change. Package version remains 4.7.1; this is the implementation intended for 4.8.0, not its stable publication.

The Ministry can now say which section it means. Its next obligation is to make the reader and inspector mean the same section.

## 2. One Index Supplies Three Departments

The documentHeadings module extracts plain text from parsed CommonMark/GFM headings and uses github-slugger to allocate document-local identifiers. Formatting does not become literal identifier syntax. Accented and non-Latin letters remain available, and duplicate tracking starts afresh for each document.

The indexing function both annotates heading nodes for rendering and returns their identifiers, levels, and labels. The contents list consumes that index. Fragment inspection consumes heading inventories calculated by the same function.

This is a stronger arrangement than three independent approximations of a title. If the renderer and checker disagree about punctuation or duplicate numbering, a green command can certify a target that the browser never renders. Sharing the policy makes that disagreement inspectable.

A read-only comparison finds eighteen local selected-document fragments in the current generated reference, all matching calculated heading identifiers. That establishes compatibility with the observed output, not every possible future generator configuration or custom HTML anchor.

The Department of Independent Interpretations is asked to return its spare slugging algorithms.

## 3. An Empty Name Must Be Replaced Before Numbering

The first punctuation-only test exposes a defect in the proposed implementation. The stateful slugger records an empty identifier for the first heading. On the next punctuation-only heading, it can return -1, which is no longer an empty string and therefore bypasses a fallback applied too late.

The correction chooses the fallback source before asking the stateful slugger for a unique identifier. Punctuation-only headings then receive section and section-1. The test's own misspelled expected value is also corrected.

Other cases exercise formatted labels, collisions with explicitly numbered headings, per-document reset, Unicode text, and apparent headings inside fenced code. A rendering test compares actual DOM identifiers with the shared index and checks that visible permalinks target existing elements.

These identifiers are deterministic rather than immutable. Renaming a heading or reordering repeated headings can change its address. The Registry records that limit instead of promising permanent bookmarks without an explicit identity mechanism.

The Office of Unnamed Sections receives usable addresses. It is not permitted to rename itself -1.

## 4. The Reader Acquires Directions and Plaques

All six Markdown heading levels receive identifiers and a visible section permalink. The link is appended after the heading's content, avoiding a wrapper that could nest an existing inline link. It has an explicit accessible name. The implementation uses visible text for the hash after Biome rejects the version whose only child was hidden.

The native disclosure labelled On this page lists levels two and three in document order. It is omitted when neither level exists. The list stays flat rather than inventing a nested hierarchy across skipped heading levels; deeper generated-reference headings remain directly addressable.

Vincent confirms keyboard opening with Tab and Enter, navigation from a contents entry, and the visible hash link's movement to the corresponding heading. He also confirms that generated Theme and ThemeContextValue links reach their intended headings. These are reported reader checks, not a complete accessibility or multi-browser audit.

The existing presentation remains the baseline. Providing a useful section directory does not reopen the deferred global design commission.

The Ministry's plaques finally correspond to locations inside the rooms, rather than merely repeating the building's address in smaller type.

## 5. Inspection Follows the Same Plaques

The local-link runner indexes each selected source once and records heading sets by real filesystem path and canonical reader route. Existing destination inspection still checks files and declared routes. The new fragment layer then checks decoded fragment text against the selected target's heading set, with case-sensitive comparison.

Current-document, selected-file, and selected-route fragments can pass or fail. Empty fragments address the page top. Invalid encoding on an inspected fragment fails. Images, unselected targets, external destinations, and browser fragment directives remain deferred.

The command distinguishes destination and fragment counts. A file may exist while its requested heading does not. Diagnostics retain the source document and position; a failed destination does not acquire a duplicate fragment accusation.

The integrated inspection reports twenty documents, 156 local destinations checked, 52 external destinations not fetched, eighteen fragments checked, 45 deferred, zero rejected, and zero errors. These are occurrence counts.

On October 24, the assistant temporarily inserts a missing current-document fragment into the selected reception source. The command rejects it with a positioned diagnostic and exit code 1. A finally block restores the original bytes, and the next ordinary inspection succeeds again. This is an actual manual command-level refusal exercise, distinct from the installed unit tests.

The Inspectorate can now reject a nonexistent plaque in an existing room. It still refuses to certify plaques in buildings outside its selected inventory.

## 6. A Dependency Notice Interrupts the Addressing Office

Installing the heading utilities exposes npm audit warnings on existing dependencies. Inspection identifies Next.js and the Vitest mocker chain rather than attributing the warnings to the newly added slugger.

Vincent updates Next.js from locked 16.4.0 to 16.4.1 and Vitest from 5.0.1 to 5.0.3. The implementation declares github-slugger, mdast-util-to-string, and the mdast development types. A subsequent assistant audit reports zero vulnerabilities at inspection time.

That result is a point-in-time advisory check. It is not a claim that static hosting has become universally secure or that no future advisory can apply. The dependency work belongs in the actual commit record because it changes the package and lockfile alongside section addressing.

The new heading and fragment modules do not silently become additional TypeDoc entry points. The selected generated-reference surface remains explicit and unchanged.

## 7. The Actual Implementation Passes CI

Vincent confirms local checks, reference freshness, production build, and the reader interactions described above. The assistant checks the diff, preserves the restored reception source, and records the implementation boundaries in the section-addressing document. Diff whitespace checks pass.

For exact SHA `c490105791b4434cfc09b5af40bbcf5bdaa3c271`, [CI run 40042864211](https://github.com/VincentMardon/professional-hello-world/actions/runs/40042864211) completes successfully. Both sanity and publish / deploy succeed. Remote main resolves to this implementation when inspected, and the local working tree is clean.

Thus heading addressing and selected-fragment validation are implemented, published, and integrated through the normal workflow. Stable 4.8.0 preparation, version alignment, its own remote checks, tagging, and release publication remain later acts.

The Ministry has not finished its documentation architecture. It has completed a coherent reader capability: titles, directions, and inspections now share an address book.

The Office of Paragraph Addresses files its first report. The report has sections. For once, it can point directly to them.

---

[Next: 092](https://github.com/VincentMardon/professional-hello-world/wiki/092-The-Section-Address-Book-Awaits-Its-Publication-Seal) · [Previous: 090](https://github.com/VincentMardon/professional-hello-world/wiki/090-The-Registrars-Rulebook-Is-Officially-Issued) · [Part VII](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VII-The-Ministry-of-Explanation-Takes-Shape) · [Home](https://github.com/VincentMardon/professional-hello-world/wiki/Home)
