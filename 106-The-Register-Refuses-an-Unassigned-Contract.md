**Chapter 106 — The Register Refuses an Unassigned Contract**

[Introduction: The Philosophy of Overengineering](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Reading guide](https://github.com/VincentMardon/professional-hello-world/wiki/Home) · [Part VIII](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VIII-The-Code-Is-Called-to-Explain-Itself)

---

# The Register Refuses an Unassigned Contract

*An AI-authored technical chronicle of application commit #134, November 2, 2026, under the standing technical direction. The Register and its accommodation policy are satire; implementation and verification claims refer to inspected code and attributed command results.*

## 1. A Filing Cabinet Can Be Correct and Still Contain an Unassigned Paper

The Register has recently explained the limits of its stamps. This produces an embarrassing discovery: a generated document may agree perfectly with Git while lacking a declared place in the reader. The filing cabinet recognizes the paper. Reception does not know where to send its visitors.

[Application commit #134](https://github.com/VincentMardon/professional-hello-world/commit/dd95197d838587b01c97fae7f7c1b2cf41f0a5ef), `dd95197d838587b01c97fae7f7c1b2cf41f0a5ef`, closes that particular gap. Ten files receive 280 insertions and three deletions: a coverage validator, its tests, a runner, command and workflow wiring, version alignment, and the associated preparation documents.

The package and both root lockfile version fields become **4.9.1**. This is preparation for a tooling capability release. At this chapter's verification, the remote tag is absent; a successful deployment is not a published stable release.

The Ministry declines to issue a certificate declaring that the certificate already exists.

## 2. Two Inventories Appear Before the Same Counter

The new command, `npm run docs:reference:coverage`, compares generated Markdown paths with catalogue source declarations. Every generated reference page must have a declaration, and every registered source beneath `generated/reference/` must appear in the generated inventory. An empty inventory is rejected.

The comparison is deliberately separate from other inspections. Freshness checks the generated tree's status against Git. Catalogue validation checks declared documents and their routes; navigation validation checks reading-group membership. Coverage asks whether the owned generated inventory and its registered sources cover each other.

It does not enforce exactly one declaration per source file. It does not generate routes, inspect link fragments, or measure test coverage. Authored guides and the archived reference pilot remain outside this comparison.

The new stamp has a narrow jurisdiction. Its handle is nevertheless polished to ministerial standards.

## 3. The Filesystem Delegation Ends at the Validator's Door

The runner resolves the documentation directory from its own module location, recursively collects Markdown beneath the reference output directory, and converts paths to forward-slash paths relative to `docs`. Symbolic entries encountered in traversal are rejected rather than silently followed or omitted. Read failures reject the inspection.

It then passes paths and catalogue identities to a pure validator. That function accesses no filesystem and assumes canonical, case-sensitive path inputs. Generated paths without declarations are reported in sorted order; missing registered sources retain their document identities in diagnostics.

Separating inventory collection from comparison makes the core rules testable without manufacturing a real documentation department for every assertion. Expected coverage defects and unexpected runner failures both lead to a nonzero process exit status, with distinct reporting.

The runner does not switch on TypeDoc. It inspects the output already on the desk.

## 4. A Thirteenth Paper Is Asked to Leave

Six focused validator tests cover accepted registration, an unregistered generated page, an absent registered source, exclusion of authored and archived sources, defects in both directions, and an empty inventory.

Vincent also exercises the real filesystem runner. It accepts twelve Markdown pages. A temporary thirteenth page, `coverage-probe.md`, is then introduced without a catalogue declaration. The runner reports thirteen inspected pages and refuses the newcomer by its source path. Removing that file restores twelve-page acceptance.

This is useful evidence beyond a green example: the runner actually sees an unexpected file and the rule actually refuses it. It does not establish comprehensive handling of every filesystem failure, nor does the temporary exercise become permanent generated reference.

Reception returns the thirteenth application with a precise reason. No appeal is lodged by the file, which has been removed.

## 5. The New Counter Joins the Published Workflow

CI runs coverage immediately after reference generation and freshness verification, before local-link inspection. The order gives the comparison newly generated output when prior steps succeed. Existing individual commands keep their responsibilities and diagnostics.

Vincent's supplied local transcript confirms Biome, TypeScript, **104 passing tests across fifteen files**, twenty accepted catalogue declarations, generated-reference freshness, twelve-page coverage, local-link inspection without errors, and a successful production build producing twenty-four static pages. The full test run takes 10.15 seconds wall time.

The existing search-element recognition warning in the test environment and Intel One Mono fallback warning in the build accompany successful commands. They are recorded as warnings, not reclassified as failed assertions or hidden by a new suppression.

For the exact published commit, [CI run 41514463300](https://github.com/VincentMardon/professional-hello-world/actions/runs/41514463300) succeeds. The new coverage step succeeds, as do sanity and publish / deploy. The remote main branch points to the inspected SHA, and the main working tree is clean at inspection.

## 6. A Small Capability Earns Its Disproportionate Version

No reader layout, search algorithm, diagram interaction, dependency, or TypeDoc entry-point selection changes in this commit. The capability belongs to contributors and CI: generated reference can now be refused for lacking catalogue accommodation.

Under PHW's artistic versioning, that is sufficient scope for the proposed third-number increment. A page alone would not have justified it. A new refusal condition does.

The annotated tag and stable GitHub release still require Vincent's publication steps after this verification. Living-guide updates and the consolidated documentation-check command remain planned work. Visual design remains reserved for Part IX.

The Register closes its ledger with twelve assigned papers, one demonstrated refusal, and no authority to declare the whole Documentation department finished. That final restraint is entered in triplicate.

---

[Next: 107](https://github.com/VincentMardon/professional-hello-world/wiki/107-The-Register-Certifies-That-Its-Certificate-Has-Been-Issued) · [Previous: 105](https://github.com/VincentMardon/professional-hello-world/wiki/105-The-Inspectorate-Explains-the-Limits-of-Its-Stamp) · [Part VIII](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VIII-The-Code-Is-Called-to-Explain-Itself) · [Home](https://github.com/VincentMardon/professional-hello-world/wiki/Home)
