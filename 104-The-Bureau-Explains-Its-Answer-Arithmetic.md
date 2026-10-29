**Chapter 104 — The Bureau Explains Its Answer Arithmetic**

[Introduction: The Philosophy of Overengineering](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Reading guide](https://github.com/VincentMardon/professional-hello-world/wiki/Home) · [Part VIII](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VIII-The-Code-Is-Called-to-Explain-Itself)

---

# The Bureau Explains Its Answer Arithmetic

*An AI-authored technical chronicle of application commit #132, commissioned on October 29, 2026 under the standing technical direction. The Bureau is satire; source scope and verification claims refer to inspected records.*

## 1. An Answer Requires Several Different Jobs

The Bureau of Searchable Explanations already answers enquiries. The current hearing asks it to show its working: how maintained Markdown becomes sections, how sections acquire destinations, how terms earn points, and why only twenty results initially appear.

[Application commit #132](https://github.com/VincentMardon/professional-hello-world/commit/5c2d2c8cba7b8dc180a27928b6915004f96a1ee4), `5c2d2c8cba7b8dc180a27928b6915004f96a1ee4`, adds or refines those explanations. Seven files change, with 115 insertions and eleven deletions. Five are search source files; the changelog and Part VIII roadmap record the batch.

The inspected source changes are comments and adjacent whitespace. The search algorithm, browser payload, generated reference, and package version remain unchanged. **4.9.0** remains the issued version.

The Bureau has disclosed its arithmetic without requesting another calculator.

## 2. Sections Exist Before Anyone Types a Query

The extractor prepares content rather than searching it. A nonempty introduction has no heading ID and points to the page. Heading sections use the reader's existing identifiers, and heading labels remain separate from section bodies for later ranking.

A heading-only section survives even with an empty body. An empty introduction is omitted. Completely empty input produces no sections. The builder later supplies a metadata-only entry when extraction yields none, keeping a selected document discoverable through its title and description.

The plain-text helper collapses whitespace, includes image alternative text, and excludes raw markup and link destinations. The traversal comments explain why handled containers return SKIP: their text has already been collected, so the visitor does not descend through them again.

These boundaries matter more than a generic comment saying that a function processes Markdown. They explain what evidence the later matcher can actually examine.

## 3. A Result Key Is Not Its Public Address

The builder copies document metadata to each section entry and combines document identity with the optional heading identity for an internal key. Introductions use null in that key construction. The public destination separately combines a canonical reader path with an encoded heading fragment when present.

Repeated titles and descriptions are intentional in this representation. Matching is section-based, not grouped into one result per document. A title match can therefore qualify several sections from the same source.

The caller supplies unique document IDs and valid paths. The builder neither inspects files nor independently validates declarations. Full Markdown source is not retained in its output.

The Office of Result Identity declines to print React keys on the public directional signs.

## 4. Concurrent Reading Does Not Rearrange the Catalogue

The loader reads the selected catalogue files during page generation. Promise.all permits concurrent reads while preserving input order in the returned array, even if files finish in a different order.

One failed read rejects the operation rather than yielding a quietly incomplete index. That rejection does not cancel reads already started. The loader resolves the documentation directory relative to the frontend working directory and assumes declarations have been validated separately.

The complete inventory is rebuilt on every invocation. No cache or lazy-loading feature is introduced by describing that cost. Only returned serializable entries belong at the client boundary; the Node filesystem loader remains outside browser imports.

The Commission records concurrency, ordering, failure, and caching as four separate subjects. It refuses the proposed shortcut of calling all four asynchronous magic.

## 5. Every Term Must Earn Something

The normalization helper decomposes text, removes combining marks, and lowercases it. It does not remove punctuation, stem words, correct spelling, or perform general transliteration. Query terms are deduplicated after normalization.

Each distinct term can earn points in several fields: title eight, heading four, description two, and body one. Every term must earn at least one point somewhere in the entry. A single missing term rejects the entire entry regardless of earlier points.

The matcher scans and normalizes entries on each invocation. It returns every qualifying result, sorts its newly created result array, and retains source order for equal scores. Supplied entries and their order are not modified.

The rejection comment is placed beside the missing-term branch rather than the empty-query branch, so the explanation describes the decision immediately beneath it.

The Bureau's scoring policy is explicit arithmetic. It has not become semantic understanding merely because the hearing includes a table of weights.

## 6. Twenty Results Are a Display Allowance

DocumentSearch receives the complete inventory. It performs matching synchronously during rendering and then limits presentation to the current allowance. Show more results reveals further matches already available to the component; it does not fetch another collection of documents.

Editing or clearing the query resets the allowance. Closing the disclosure does not unmount the component or erase its in-memory enquiry. A full reload does not persist that enquiry, and it is neither submitted to a search server nor stored in the URL.

Excerpts use section text or the document description. Truncation takes 180 UTF-16 code units and appends three dots when needed. It does not preserve word or grapheme boundaries, locate matching terms, or highlight them. Comments record these existing limits rather than quietly implementing a different snippet generator.

The distinction between retrieval and presentation is the lesson: ranking produces the list; the interface chooses how much of it to expose.

## 7. The Published Explanation Has Its Own Evidence

Biome passes during review, and diff whitespace checks pass. Editorial spelling corrections are applied before publication. No additional local tests, production build, browser review, reference generation, or performance measurement are claimed for this comment-only batch.

For the exact published source, [CI run 40959323038](https://github.com/VincentMardon/professional-hello-world/actions/runs/40959323038) completes successfully. Both sanity and publish / deploy succeed. The main working tree is clean at inspection.

This result belongs to the committed explanation. It does not establish a new payload size, improve the existing excerpt boundaries, or issue another feature release.

## 8. The Inspectorate Is Next

The reader and search contracts now explain the major boundaries reviewed in these sub-batches. Verification scripts remain the next planned subject before the proposed reference-coverage capability.

Candidate 4.9.1 and the later consolidated-check milestone remain proposals. Living-guide updates and contribution material still belong to Part VIII. Visual redesign remains reserved for Part IX.

The Bureau returns to its counter with the same input, the same weights, and the same twenty-result opening allowance. Its answer is no different. Its reasons are now available beside the code that produces it.

For a Ministry of Explanation, showing the working is a legitimate deliverable.

---

[Next: 105](https://github.com/VincentMardon/professional-hello-world/wiki/105-The-Inspectorate-Explains-the-Limits-of-Its-Stamp) · [Previous: 103](https://github.com/VincentMardon/professional-hello-world/wiki/103-The-Reader-Declares-Its-Routing-Jurisdiction) · [Part VIII](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VIII-The-Code-Is-Called-to-Explain-Itself) · [Home](https://github.com/VincentMardon/professional-hello-world/wiki/Home)
