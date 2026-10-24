**Chapter 094 — The Reading Rooms Acquire a Directory**

[Introduction: The Philosophy of Overengineering](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Reading guide](https://github.com/VincentMardon/professional-hello-world/wiki/Home) · [Part VII](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VII-The-Ministry-of-Explanation-Takes-Shape)

---

# The Reading Rooms Acquire a Directory

*An AI-authored technical chronicle of application commit #122, commissioned on October 24, 2026. Vincent requests a technical account. The departments are satire; source changes, reported reader checks, and exact-commit workflow results provide the evidence.*

## 1. Addresses Do Not Explain the Building

The documentation's twenty selected pages already have public routes. Its headings already have section addresses. Yet the reader still needs to know which documents belong together, where a reading sequence starts, and whether next means another guide or an unrelated function reference.

[Commit #122](https://github.com/VincentMardon/professional-hello-world/commit/566c9a0ee47b2ef10b2d3c210196f2551ac1a799) adds that orientation layer. It introduces explicit groups and reading order, grouped disclosures, breadcrumbs, and previous/next links bounded by group membership.

Thirteen files change. Package version remains 4.8.0. This is the implementation intended for 4.8.1, not a new stable release or tag.

The fictional Directory of Reading Rooms begins with an architectural distinction: a document's identity is not the same thing as its position in an editorial sequence. The Ministry can reorganize its shelves without assigning the books new postal addresses.

## 2. The Catalogue Keeps Identity; the Directory Keeps Order

The existing catalogue continues to declare source files, metadata, internal IDs, and public slugs. A separate documentNavigation module declares two groups and their explicit order.

Guides contains the eight authored reader documents, starting at reception. Technical reference contains twelve generated pages, starting at its index. Each group's first document supplies an existing landing page. No new group route or individual page wrapper is created, and existing URLs remain unchanged.

The helper derives the current group, its landing document, and adjacent documents. It neither wraps nor crosses a group boundary. The last guide therefore does not unexpectedly hand the reader to a TypeScript module simply because that module followed it in an object declaration.

Two catalogue comments are updated to describe this separation. Their generated reference page changes with them. That correspondence is intentional: a source comment claiming declaration order still controls reader navigation would now explain the wrong architecture.

The Office of Incidental Object Ordering is asked to surrender its editorial authority. It retains its keys, files, and metadata, which are already a substantial administrative portfolio.

## 3. Every Selected Document Needs Exactly One Room

The first navigation declaration omits catalogueValidationReference. Restoring it illustrates the need for a gate that checks coverage rather than trusting a long list copied by hand.

The new validateDocumentNavigation function rejects omitted or unknown documents, repeated assignments, invalid or duplicate group IDs, blank titles, and empty groups. Its input accepts candidate string identifiers so unknown declarations can receive diagnostics independently of the maintained catalogue key union.

The existing docs:catalogue:check command now combines navigation errors with its filesystem and route-declaration checks. The workflow already invokes that command, so the stronger inspection enters CI without an additional workflow step.

Eight validator tests exercise the maintained inventory and refusal cases. One initially fails because the duplicate-group branch reports the title-empty message. The duplicate is detected, but the explanation is wrong. Correcting that branch preserves the expected diagnostic rather than weakening the test to accept any complaint.

The Registrar now requires each selected document to have one reading room. It still cannot determine whether the chosen reading order is pedagogically useful; that remains an editorial decision.

## 4. Three Controls Answer Three Questions

Grouped navigation answers what is available. The current group starts expanded in a native details disclosure, while the other remains available through its summary. The directory marks the current page.

Breadcrumbs answer where this document belongs. They lead from reception through the group's landing page when appropriate and omit redundant landing entries. They describe editorial structure, not the sequence of pages a visitor happened to click.

Previous/next links answer what comes immediately before or after this page in its group. Their rel attributes describe those relationships. Missing neighbors are omitted instead of appearing as disabled destinations.

Seven component cases check current-group state, current-page marking, reference breadcrumbs, landing-page deduplication, and all four group endpoints. An initial accessible-name failure is a misspelling in the test expectation, useBeepEgine, while the rendered link correctly says useBeepEngine. The expectation is corrected.

Vincent confirms browser group toggles, breadcrumb navigation, bounded previous/next behavior, and direct-reference access and reload. The last reference page retains a previous link and no next link. These observations complement DOM tests without becoming a complete accessibility or multi-browser audit.

The Directory can finally distinguish a map, a location marker, and an itinerary. It issues separate forms for each distinction, naturally.

## 5. Test Waiting Time Acquires Its Own Inspection

During verification, Vincent raises a practical concern: repeatedly running the growing suite takes enough time to interrupt the work. The supplied transcript reports 10.27 seconds of wall-clock duration, with transformations accounting for 62 percent of cumulative tracked time and test execution itself only 3 percent.

The larger cumulative transformation figure is not an additional sequential wait. Parallel workers accumulate measured time simultaneously. The distinction prevents the performance report from being read as a stopwatch with contradictory totals.

The installed Vitest supports persistent filesystem caching of transformed modules, but does not enable it by default. The configuration now explicitly sets fsModuleCache to true. Tests still execute; cached transformed modules are not cached assertions or cached pass results.

Vincent reports an improvement from approximately sixteen to ten seconds. This is an observed comparison, not a controlled benchmark or a promise about every cold run. The installed cache implementation shows no identified hourly expiry; relevant content and configuration changes can change cache keys, and lockfile changes can invalidate the cache. The cause of occasional much longer waits after inactivity is not established.

Watch mode and focused test runs remain useful during development, with full verification before commit. No isolation settings are weakened as part of this change.

The Office of Waiting for the Office stops blaming the assertions for time spent preparing their paperwork.

## 6. The Reference Records the New Architecture

Updating the catalogue comments produces exactly the corresponding generated wording changes. Whole-directory freshness therefore refuses the intentional uncommitted output until the source and generated page enter the same commit.

A remaining spelling error in separately is corrected at the source and regenerated. The new navigation modules do not silently become additional TypeDoc entry points. The established extraction surface remains an explicit selection.

The orientation record, README, and changelog describe what is installed and what is still pending. No package-version change accompanies the implementation. Reader behavior changes, tests, and the filesystem-cache setting all belong to the actual commit scope rather than being omitted from its administrative summary.

Diff whitespace checks pass. The temporary state in which freshness correctly refused uncommitted generated changes is not described as a broken generator.

The Registry receives the revised explanation and its revised public copy together. It considers this a basic obligation and prepares a disproportionately large receipt.

## 7. The Published Directory Passes Its Own Workflow

The exact implementation SHA is `566c9a0ee47b2ef10b2d3c210196f2551ac1a799`.

For that source state, [CI run 40099617090](https://github.com/VincentMardon/professional-hello-world/actions/runs/40099617090) completes successfully. Both sanity and publish / deploy succeed. The committed generated reference passes the existing freshness step. Remote main resolves to the implementation when inspected, and the local working tree is clean.

This supplies remote integration evidence for the new directory and navigation gate. It does not publish stable 4.8.1. Version alignment, aligned-state checks, preparation-commit CI, tagging, and release publication remain later acts.

The global visual redesign is likewise not completed by these controls. Their purpose is orientation: readers can see a document's group, follow its location, and move through its intended neighbors without changing existing addresses.

The Ministry now explains how its rooms belong together. Its next certificate will name that capability; for the moment, the directory itself is present, deployed, and checked.

---

[Next: 095](https://github.com/VincentMardon/professional-hello-world/wiki/095-The-Directory-Awaits-Its-Official-Edition) · [Previous: 093](https://github.com/VincentMardon/professional-hello-world/wiki/093-The-Section-Address-Book-Enters-the-Official-Archive) · [Part VII](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VII-The-Ministry-of-Explanation-Takes-Shape) · [Home](https://github.com/VincentMardon/professional-hello-world/wiki/Home)
