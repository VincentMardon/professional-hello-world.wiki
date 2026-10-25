**Chapter 097 — The Bureau Opens Its Searchable Counter**

[Introduction: The Philosophy of Overengineering](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Reading guide](https://github.com/VincentMardon/professional-hello-world/wiki/Home) · [Part VII](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VII-The-Ministry-of-Explanation-Takes-Shape)

---

# The Bureau Opens Its Searchable Counter

*An AI-authored technical chronicle of application commit #125, commissioned on October 25, 2026. Vincent chooses a technical account. The institutions are satire; implementation and verification claims refer to inspected source and attributed reports.*

## 1. A Directory Cannot Answer Every Question

The Documentation Department already has rooms, a catalogue, section addresses, and a directory. A reader can follow an itinerary. Finding the room that discusses a particular technical word still requires knowing which itinerary to follow.

The fictional Bureau of Searchable Explanations therefore opens a counter. Its mandate is modest enough to require several files: receive text, find matching sections, rank them, and provide working destinations. It does not employ an external search service, provision a database, or pretend that a keyword match understands the reader's intentions.

[Application commit #125](https://github.com/VincentMardon/professional-hello-world/commit/0762c63182fad62f0a688d8e137b1967ba8bf482), `0762c63182fad62f0a688d8e137b1967ba8bf482`, introduces this capability in fourteen files, with 790 insertions and one deletion. Package version remains **4.8.1**. The intended **4.9.0 — The Bureau Answers Questions** is not yet an issued release.

The counter is deployed. The version certificate still belongs to a later procedure.

## 2. Only Registered Sources Receive a Search Dossier

The loader reads the maintained document catalogue. It does not scan every directory looking for prose to promote into public search results. The selected twenty documents include authored guides and generated technical reference.

Each selected Markdown source passes through a section extractor. The extractor uses the same heading-indexing function as the reader, preserving the existing numbering of repeated headings. A nonempty introduction points to the document itself; subsequent entries point to their headings. Sections end at the next heading, regardless of its level.

Paragraphs, list items, table cells, inline code, image alternative text, and ordinary fenced code contribute text. Link destinations, raw HTML markup, and Mermaid source do not. The navigation surrounding the document never becomes input, so a directory repeated on every page does not qualify every page as an answer to every department name.

An empty document can still supply a searchable title and description. The Bureau may have little evidence to quote, but it does not lose the catalogue card.

## 3. Files Stay at the Generation Desk

The implementation separates extraction, index construction, filesystem loading, matching, and presentation. That division is also the lesson: a browser search component does not need permission to read source files.

During page generation, Node reads the registered Markdown files. The builder produces serializable entries containing document identity, title, description, section heading, reader destination, extracted text, and a stable entry key. Full Markdown sources and filesystem paths are not included in that result.

DocumentationPage passes those entries to DocumentSearch. The client component imports the matching function and an erased TypeScript type; it does not import the filesystem loader. The exported website can answer searches without running a search API.

Queries live in component memory. They are not submitted to a search server or stored in the URL, and a full reload does not preserve them. Missing source files reject loading rather than silently producing a supposedly complete but incomplete index.

The Bureau owns no server room. It has compensated by acquiring an unusually explicit division of responsibility.

## 4. Eight Points for a Title

The matching function normalizes case and combining accents, splits the enquiry on whitespace, and removes repeated terms. Every distinct term must appear in the same entry, although different terms may occur in different fields.

Matching uses literal substrings. The enquiry `play` can match `playback`; punctuation is not a regular expression or an advanced query operator. There is no spelling correction, stemming, or semantic retrieval.

For each term, a title match earns eight points, a heading four, a description two, and body text one. Matching several fields adds their contributions. Repeating the same word throughout one field earns no extra points. Equal scores preserve index order.

These rules are deliberately inspectable. A title has not been judged more profound by an invisible intelligence; it has received eight points because the function says eight. Repeated document metadata may make several sections from one document eligible, an acknowledged consequence rather than a claim of perfect result diversity.

The Committee for Algorithmic Gravitas files an objection. It is refused on the grounds that the arithmetic is readable.

## 5. The Counter Can Be Opened and Emptied

A native disclosure labelled Search documentation opens the interface above the page contents. A labelled search input provides matching instructions. A polite status output reports instructions, no matches, or the number of matching sections and currently displayed results.

Results are ordinary links. Their labels combine document and section names where available. Excerpts show the beginning of section text, falling back to the document description. They are shortened after 180 UTF-16 code units; they are not centered on the match and do not highlight query terms.

The first twenty results appear immediately. Show more results reveals another batch. Changing the query resets the allowance; Clear empties the enquiry and resets it too. This gives a reader access to the remaining matches without initially opening an unrestricted procession of paragraphs.

The canonical links remain independent of the deployment prefix. Next Link handles the configured base path, while the fragment identifies the existing reader heading.

Final visual design remains deferred. This chapter commissions a functioning counter, not the marble surrounding it.

## 6. The Inventory Has a Measured Weight

A read-only invocation of the current loader finds **393 entries across twenty documents**. Serializing them as JSON produces **222,302 bytes**. Local gzip compression produces **43,124 bytes**.

Those measurements concern the index. They are not an observed network transfer size and do not include every page, script, or framework cost. The inspected local reception HTML occupies 307,320 bytes; the theme reference HTML occupies 274,996 bytes, before transfer compression. Both contain the search disclosure.

The current reader embeds the whole index in each documentation page, and each loader invocation reconstructs it. This is simple to deploy but repeats data and generation work. A shared downloadable index, lazy loading, or precomputed matching fields could change those costs later. None is installed by this commit.

The Office of Payload Accounting has issued a measurement rather than an optimization slogan. It considers this a substantial improvement in institutional manners.

## 7. Assertions, Browser Reports, and a Published Workflow

The new focused tests comprise six extraction cases, five index-building cases, seven matching cases, and four component cases. They exercise section identities, extraction boundaries, metadata fallback, literal matching, ranking, empty enquiries, result links, clearing, and additional batches.

Several failures during construction came from misspelled test expectations or the wrong fixture field: the supposed title fixture supplied body text, a link expectation omitted `one`, and a button expectation misspelled `results`. Correcting those discrepancies preserves the intended behavioral assertions. Passing them is not evidence that every possible query has been anticipated.

The installed jsdom also warns about the search HTML element. That environment warning is distinguished from the failed assertions and is not suppressed. DOM tests do not calculate the real layout or establish comprehensive accessibility.

Vincent confirms the focused tests, then the consolidated local checks: Biome, TypeScript, the full test run, catalogue and navigation validation, generated-reference freshness, and local links. He also confirms the requested production build and browser checks, including cross-document destinations, deployment-prefix handling, heading positioning, clearing, additional results, and keyboard operation. These remain attributed local observations.

For the exact published SHA, [CI run 40195077047](https://github.com/VincentMardon/professional-hello-world/actions/runs/40195077047) completes successfully. Its **sanity** and **publish / deploy** jobs both succeed. The main working tree is clean at inspection. This verifies the published implementation's workflow and deployment; it does not issue a 4.9.0 tag.

## 8. A Question Is Now a Supported Operation

The reader can now locate a term without guessing its departmental address first. The catalogue selects the evidence, heading indexing supplies its destinations, static generation transports it, and the browser ranks it according to explicit rules.

The source record, changelog, README, and Part VII roadmap describe the capability and its limits. The selected TypeDoc extraction surface is not silently expanded to every new search helper. Preparation, version alignment, exact preparation-commit verification, and stable release publication remain distinct future steps.

The Bureau opens its searchable counter. A visitor types a word. The register answers with a section rather than another instruction to consult the register.

In Professional Hello World, that small reduction in administrative wandering has required a thoroughly documented administrative institution.

---

[Next: 098](https://github.com/VincentMardon/professional-hello-world/wiki/098-The-Bureau-Prepares-Its-Official-Answer-Sheet) · [Previous: 096](https://github.com/VincentMardon/professional-hello-world/wiki/096-The-Directorys-Official-Edition-Enters-the-Archive) · [Part VII](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VII-The-Ministry-of-Explanation-Takes-Shape) · [Home](https://github.com/VincentMardon/professional-hello-world/wiki/Home)
