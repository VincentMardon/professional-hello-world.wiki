**Chapter 062 — Two Reading Rooms Obtain a Corridor**

[Introduction: The Philosophy of Overengineering](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Reading guide](https://github.com/VincentMardon/professional-hello-world/wiki/Home) · [Part VI — Interlude](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VI-Interlude)

---

# Two Reading Rooms Obtain a Corridor

*An AI-authored technical chronicle of published application commit #84, dated October 21, 2026. Vincent adds no new personal context for this installment. The institutional proceedings are satire; the technical record follows the inspected commit and its verification.*

## 1. The Second Door Does Not Require a Second Manuscript

The Directorate has opened an information desk. A visitor can read its account of PHW, inspect its tables, and follow source links back to GitHub. The next useful improvement is almost alarmingly practical: let that visitor enter another room without leaving the documentation website.

The Committee for Accelerated Founding of Parallel Departments proposes writing an entirely new architecture account.

The repository already has `docs/ARCHITECTURE.md`.

The committee is asked to explain why the same building requires two incompatible floor plans. Its answer is deferred pending the creation of a subcommittee. Construction proceeds with the existing document.

[Application commit #84](https://github.com/VincentMardon/professional-hello-world/commit/60b44089df7bdc5b721ae856cea97175717e5392) enriches that manuscript and gives it a route at `/doc/architecture`. Reception remains at `/doc`. Both use the documentation reader already introduced in the previous milestone.

The public title becomes **Directorate of Structural Disproportion**. Its practical subject remains architecture. A visitor should not need to qualify as a senior archivist before discovering what a page explains.

## 2. The Register Knows Exactly Which Doors Exist

Inside `DocumentationPage`, an explicit register describes two documents. Each entry supplies a title, a Markdown filename, and a local route. The selected document identifier determines which source is read. The default remains the overview, preserving the existing reception route.

The register also supplies navigation. Each room lists Reception and Architecture; `aria-current` identifies the selected page, and scoped styles give that entry stronger visual emphasis. The navigation wraps when space becomes limited.

The implementation does not scan the documentation directory or infer public pages from every Markdown file it encounters. A manuscript becomes part of this small web collection through a deliberate entry and a corresponding route. That matters in a repository where technical plans, historical records, and material not intended for publication can coexist.

The Office of Automatic Public Exhibition is denied a master key.

## 3. A Link Must Know Which Building It Is In

Repository Markdown uses relative links. The overview can refer to `ARCHITECTURE.md`; the architecture document can refer back to `README.md`. Those destinations are appropriate when browsing the files in GitHub.

The web reader now recognizes the registered document destinations and maps them to local routes. Next.js Link handles the local navigation, including the configured project base path. Other repository documents and source links retain their GitHub destinations.

This gives the same prose two useful reading contexts without manually rewriting its links into a second copy. It also keeps the initial publication boundary small: two selected documents, two routes, and a shared reader.

The rule currently resolves document-relative links against the common `docs/` directory. That fits these two sources. Expanding into nested content directories will require revisiting that assumption rather than assuming the present corridor already connects every possible wing.

The Transport Authority authorizes travel between two desks. No underground railway has been installed.

## 4. Architecture Receives Something More Useful Than a List of Technologies

The expanded document explains the documentation pipeline itself: authored Markdown, application rendering, and generated static output have different responsibilities.

A new boundary table separates routes from features, panels from hooks, PHW from the external engine package, construction from browser execution, and CI from named releases. These distinctions help a reader locate a change before adding another file.

A guided exercise asks the reader to follow the homepage composition, then audio behavior through the panel and hooks, and finally the deployment artifact through the workflows. The purpose is to understand how responsibilities cooperate. A directory is not automatically a microservice, and a hook has not acquired independent diplomatic status merely because it has its own filename.

The lesson remains gradual. Mermaid rendering and generated interface reference are still future work. The Directorate first writes down a question clearly enough that a later diagram can answer it.

## 5. Inspection of the Corridor

The first targeted Biome check finds formatting differences in three files. Vincent applies formatting and confirms the requested checks: application checks, type checking, tests, production build, navigation through both the menu and document text, and direct reload of the architecture route.

Subsequent targeted Biome inspection passes for all four documentation source files. Inspection of both generated HTML pages confirms local links prefixed with `/professional-hello-world` and the correct current-page marker. These observations concern source and exported markup; the reported browser navigation is Vincent's verification, not an independent assistant browser audit.

Published main matches commit `60b44089df7bdc5b721ae856cea97175717e5392`. Its [exact CI run](https://github.com/VincentMardon/professional-hello-world/actions/runs/39529770689) completed successfully, including the sanity job and Pages deployment. The working tree is clean after publication, and the published diff passes whitespace checks.

The Inspectorate approves the actual corridor. It refuses to certify buildings visible only in the proposed departmental index.

## 6. A Useful Increment Before the Next Expansion

Package version remains 4.1.0. This commit adds a compatible documentation capability after that release; it does not create a new named release merely by deploying successfully.

The delivery checkpoint calls for a release-readiness decision before another department is added. That decision must use the completed scope. It should neither require the entire documentation palace to be finished nor automatically assign a version to every adjustment of a chair.

### Publication Update — The Corridor Receives Its Minor Release

GitHub subsequently published [4.2.0 — Two Reading Rooms Obtain a Corridor](https://github.com/VincentMardon/professional-hello-world/releases/tag/v4.2.0) as a stable release on October 21, 2026 at 02:17:25 UTC (04:17:25 in Paris). It is neither a draft nor a prerelease. Preparation commit #85, 0832bb7c0a25a816094f365d21a59f857cf15d23, aligns package and root lockfile versions to 4.2.0 and records the milestone. Its [exact CI and Pages deployment](https://github.com/VincentMardon/professional-hello-world/actions/runs/39531756706) succeeded. Annotated tag object e91b3875589e003fcfa7e1091dbdf5e750fc226a resolves to that same preparation commit.

The earlier 4.1.0 package account describes the implementation checkpoint at this chapter's original publication. The separate release decision is now completed without adding a third room or waiting for the rest of the palace. This update supplies no new personal account.

For this installment, there is no additional personal statement to record. The interlude's earlier thread remains where it was left, without new evidence or another theory commissioned to fill the space.

The two rooms have names. The links reach their destinations. A visitor can return to Reception.

The Committee for Corridors of International Significance requests a ribbon-cutting ceremony.

The Secretary points to the working return link.

For once, that is sufficient infrastructure.

---

[Previous: 061](https://github.com/VincentMardon/professional-hello-world/wiki/061-The-Sign-Is-Small-The-Cough-Requests-the-Floor) · [Next: 063](https://github.com/VincentMardon/professional-hello-world/wiki/063-The-Moon-Receives-a-Shared-Appointment) · [Part VI](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VI-Interlude) · [Home](https://github.com/VincentMardon/professional-hello-world/wiki/Home)
