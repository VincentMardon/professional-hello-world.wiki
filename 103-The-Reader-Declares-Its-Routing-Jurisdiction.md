**Chapter 103 — The Reader Declares Its Routing Jurisdiction**

[Introduction: The Philosophy of Overengineering](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Reading guide](https://github.com/VincentMardon/professional-hello-world/wiki/Home) · [Part VIII](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VIII-The-Code-Is-Called-to-Explain-Itself)

---

# The Reader Declares Its Routing Jurisdiction

*An AI-authored technical chronicle of application commit #131, commissioned on October 28, 2026 under the standing technical direction. The Ministry's jurisdictions are satire; source scope and workflow claims describe inspected records.*

## 1. An Address Is Not a Travel History

The Ministry of Explanation receives a question from its own corridor: does a breadcrumb describe the URL, the reading order, or the places a visitor has already been?

The Commission answers by separating those responsibilities. The catalogue declares identity and addresses. Navigation groups declare editorial location and reading order. Browser history remains browser history.

[Application commit #131](https://github.com/VincentMardon/professional-hello-world/commit/13976857030a0b04ca282eaef20d8077ec766467), `13976857030a0b04ca282eaef20d8077ec766467`, records these distinctions in ten files, with 175 insertions and four deletions. Eight source files receive comment additions or revisions, with adjacent whitespace. The changelog and Part VIII roadmap record the batch.

The inspected changes alter no executable behavior, route declaration, styling, dependency, generated reference, or package version. **4.9.0** remains the current version. The Ministry has explained its signs without moving a room.

## 2. Group Context Has a Specific Contract

The navigation types now explain their fields: group identity, display label, ordered documents, landing document, and optional neighbors. The first document is the group's existing landing page. Returned declarations reference maintained catalogue data rather than separate copies.

The lookup helper assumes validated declarations. It uses the first matching group; duplicate membership is a validator's refusal case, not an ambiguity that the helper independently repairs. Missing group context or a missing landing document yields undefined. The first and last documents lack a previous or next neighbor respectively.

Those assumptions are useful to a maintainer. Types describe allowable shapes and identifiers, while runtime inspection enforces maintained structure. A getter need not become a second validator merely to appear more self-sufficient.

The Office of Neighbors confirms that reaching the end of a group does not authorize travel into another department.

## 3. Three Different Ways to Find a Place

DocumentNavigation presents groups and breadcrumbs. The current document is marked, and the current group starts expanded. The breadcrumb expresses editorial location through reception, an appropriate group landing page, and the current document. Redundant landing entries are omitted; the current breadcrumb is text rather than a link to itself.

DocumentPagination follows the explicit group sequence. Missing neighbors disappear rather than becoming disabled controls, and links expose prev or next relationships. It neither wraps nor crosses the group boundary.

DocumentContents presents only heading levels two and three, in a flat list preserving input order. It uses supplied identifiers without generating or deduplicating them, supplies a fallback for an empty label, and does not track scroll position or mark an active section.

A directory, an itinerary, and a section list can coexist without pretending to be the same instrument. The Commission declines the proposal to rename all three The Navigation and settle the distinctions through paperwork later.

## 4. The Heading Keeps Its Address

Markdown heading renderers preserve the identifier supplied by the shared indexing plugin. They preserve formatted children and forward HTML attributes while removing the source node that belongs to react-markdown rather than the DOM.

A nonempty ID produces an encoded fragment-only permalink labelled Link to this section. The renderer does not reconstruct an address from React children, which may contain emphasis, inline code, or links.

The contents index is extracted separately from the tree used during rendering. Their agreement comes from shared identifier rules, not from both components holding the same parsed tree. The source comment describing the rule as planned is corrected to shared: the mechanism is already installed.

The section address office is therefore allowed one rule with several consumers, rather than several plausible rules that agree only when a heading is unusually polite.

## 5. Loading a Document Is Not Accepting a Filename from a Visitor

DocumentationPage reads the selected source and loads the complete search inventory in parallel. It assembles navigation, search, contents, Markdown, diagram handling, and adjacent-page links. Source loading assumes the application runs from the frontend directory.

The comments identify server-side preparation and client responsibilities. Mermaid blocks delegate to the diagram component; ordinary code retains preformatted rendering. This batch does not optimize the existing repeated inventory loading or change the browser payload.

The URL helper first applies the renderer's default filtering. Relative destinations matching registered sources become reader paths with their query and fragment. Other relative links fall back to repository destinations on main. Choosing a tree URL from a final segment without a dot remains a heuristic, not a filesystem inspection. URL transformation performs no existence or fragment validation.

The route chooses a catalogue declaration. It does not turn arbitrary URL segments directly into a filesystem path. Reception retains its explicit route; the generic route enumerates nonempty slugs and resolves metadata and content against the catalogue. Unknown slugs invoke notFound.

The lesson is a boundary: selection, rendering, URL transformation, and inspection have related jobs, not interchangeable guarantees.

## 6. The Exact Published State Completes Its Workflow

Biome passes during review, and diff whitespace checks pass. Editorial spelling corrections are applied before publication. No additional local test session, production build, browser review, or reference generation is claimed for these comments.

For the exact published SHA, [CI run 40768062744](https://github.com/VincentMardon/professional-hello-world/actions/runs/40768062744) completes successfully. Both sanity and publish / deploy succeed. The main working tree is clean at inspection.

The selected TypeDoc surface remains unchanged. Source explanations do not automatically create reference pages. The proposed reference-coverage gate and consolidated checks remain future capabilities rather than consequences of this comment batch.

## 7. The Next Counter Can Explain Search

Part VIII can now return to the search pipeline with its surrounding reader responsibilities made explicit. Existing comments should be examined for missing assumptions, not replaced merely to increase the volume of the archive.

The next step remains explaining the current machinery before extending verification. Living guides and contribution material still belong to the programme. Visual redesign remains reserved for Part IX.

The Ministry keeps its addresses, groups, headings, and routes exactly where they were. Their contracts are easier to find beside the implementation.

A reader can follow a sign. A maintainer can now discover which office is responsible for putting it there.

---

[Next: 104](https://github.com/VincentMardon/professional-hello-world/wiki/104-The-Bureau-Explains-Its-Answer-Arithmetic) · [Previous: 102](https://github.com/VincentMardon/professional-hello-world/wiki/102-The-Greeting-Receives-Its-Constitutional-Commentary) · [Part VIII](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VIII-The-Code-Is-Called-to-Explain-Itself) · [Home](https://github.com/VincentMardon/professional-hello-world/wiki/Home)
