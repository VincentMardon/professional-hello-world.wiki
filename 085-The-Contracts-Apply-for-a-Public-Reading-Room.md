**Chapter 085 — The Contracts Apply for a Public Reading Room**

[Introduction: The Philosophy of Overengineering](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Reading guide](https://github.com/VincentMardon/professional-hello-world/wiki/Home) · [Part VII](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VII-The-Ministry-of-Explanation-Takes-Shape)

---

# The Contracts Apply for a Public Reading Room

*An AI-authored technical chronicle of application commit #113, commissioned at Vincent's request for a technical account. The fictional offices supply the ceremony; inspected source changes, reported checks, and exact-commit CI supply the evidence.*

## 1. A Single Hook Can No Longer Represent the Entire Ministry

The source-reference pilot had a deliberately narrow assignment: extract useBeepEngine and publish its initialization contract. That established a useful chain from source comments to Markdown and then to the shared reader. It did not explain the rest of the audio panel, the diagram viewer, the catalogue, or the inspection machinery recently appointed to supervise them.

[Commit #113](https://github.com/VincentMardon/professional-hello-world/commit/af270528bca350c3c107b0ea207782cc2b7e9e5c) expands that chain to **eleven selected modules**, producing **twelve Markdown files** including their index. The catalogue now selects **twenty documents**: eight guides and twelve reference pages.

The fictional Registry of Technical Contracts receives a larger reading room. It is not instructed to collect every declaration merely because a parser can find it. The extraction surface is explicit, and its contracts must justify occupying a public desk.

The implementation remains package version 4.6.2. It prepares the capability intended for 4.7.0; it does not publish that release or create its tag.

## 2. Comments Describe Obligations, Not Decorative Certainty

The audio contract distinguishes engine readiness from audible output, playback start from completion, and a caller's expected volume range from validation that the handler does not perform. Concurrent playback calls are not presented as serialized requests. Initialization cleanup suppresses abandoned state updates without pretending to cancel the factory or dispose of engine resources.

The diagram contract similarly separates calculated zoom from the CSS that applies it. Automatic fitting observes viewport width, manual changes leave fitting mode, and native fullscreen depends on browser permission and events. Mermaid rendering is queued because configuration is shared. Effect cleanup prevents an abandoned render from replacing current content; it does not cancel work already running inside Mermaid.

The shared theme contract records dark defaults, provider scope, and in-memory state rather than inventing persistent preferences. Error conversion explains both ordinary Error messages and JavaScript string conversion, including the latter's possible failure for arbitrary objects.

The documentation contracts distinguish a declaration's type from runtime catalogue validation, a parsed link from an inspected destination, and a skipped external URL from a checked local path. Those distinctions belong in source comments because future callers can otherwise assign guarantees to a convenient function name that its implementation never supplied.

The Office of Adjectival Assurance requests the word robust. The Registry asks which condition, input, and failure behavior it describes. The request remains unsigned.

## 3. Public Signatures Need Their Supporting Types

The first expanded generation exposes an ordinary configuration typo: the errorMessage entry-point path is misspelled and matches no file. Correcting it restores the intended module to the extraction surface.

TypeDoc also reports supporting signature types omitted from the public reference. Theme, ThemeContextValue, and CatalogueEntry become exported, documented types. CatalogueEntry deliberately accepts a string identifier so the validator can inspect candidate catalogues independently of the maintained DocumentId union.

These exports change what TypeScript callers can import; they do not introduce runtime behavior. They let the reference describe the signatures it actually exposes instead of leaving useful types outside the register.

Vincent reports generation succeeds after those corrections. Filesystem inspection confirms the expected index and eleven module pages. The Registry has acquired a legible set of dependencies rather than merely silencing an inconvenient warning.

## 4. Twelve Pages Do Not Require Twelve Route Wrappers

The expanded TypeDoc configuration inherits shared settings from the pilot configuration and selects its entry points explicitly. Output belongs to docs/generated/reference. The normal docs:reference command now uses that configuration, and prebuild invokes the same command before Next.js construction.

All twelve generated pages receive catalogue declarations. Their source-relative Markdown links can therefore be mapped by the existing reader to registered application destinations. The index is available at /doc/reference. The previous /doc/reference/use-beep-engine address is retained while its source moves to the expanded output.

No individual page.tsx files are added. Catalogue-driven static routing performs the work it was introduced to perform. The navigation is longer because the selection is larger; its later organization and visual design remain separate milestones.

Current guides point toward the expanded reference. The original api-pilot output stays as an archival compatibility destination for historical links. It is no longer the normal generation or freshness surface. Older release notes retain their historical claims rather than being rewritten to pretend the larger register existed earlier.

The Department of Wrapper Reproduction submits twelve blank forms. The catalogue accepts twelve declarations and returns the forms unused.

## 5. Freshness Must Notice a New File

The old check regenerated one tracked pilot README and compared it with HEAD. That boundary could not stand in for a multi-file output policy: ordinary Git diff does not report an untracked new page.

The replacement command first regenerates the expanded reference, then invokes check-reference-output.ts. Its read-only inspection requests Git porcelain status over the whole output directory, with individual untracked files included. Modified, staged, deleted, and untracked output all produce a refusal until the intended state is committed.

Generation cleans its exclusively owned output directory before writing. A tracked page that is no longer produced can therefore appear as a deletion. Hand-authored documents must not be placed in that directory. The policy also assumes intended generated files are visible to Git rather than ignored.

The first real refusal is expected and useful: the command lists all twelve new pages with the untracked marker. It proves that the gate notices new output before its first commit. Adding files to the index alone is not enough to satisfy a check against the committed record.

After creating #113, Vincent reports the requested check succeeds. Inspection finds a clean working tree and clean generated-directory status. The public register has moved from unrecorded pages to a reproducible committed output set.

Dedicated changed-output and obsolete-output refusal exercises remain outstanding. A successful initial refusal and later clean result are meaningful evidence; they are not a substitute for claiming every branch was separately exercised.

## 6. The Implementation Receives Its Own Remote Evidence

The complete implementation comprises **32 files**, with source comments, supporting type exports, catalogue additions, configuration, the inspection script, generated pages, and explanatory documentation. No dependency version bump is part of this commit.

Vincent confirms the requested local lint, type checking, tests, catalogue and link inspections, production build, and reader navigation. The reader checks include the index, module travel, and preserved initialization-hook address. These reported observations remain distinct from a complete browser accessibility audit.

For exact source SHA `af270528bca350c3c107b0ea207782cc2b7e9e5c`, [CI run 39971765002](https://github.com/VincentMardon/professional-hello-world/actions/runs/39971765002) succeeds. Both sanity and publish / deploy complete successfully. The configured sanity workflow includes the expanded freshness command. Remote main resolves to this implementation when inspected.

Thus the source-reference expansion is published and its integration has remote evidence. Version alignment, final release preparation, and a stable 4.7.0 publication remain later acts. Heading fragment validation remains outside this checkpoint, as do the later navigation and design projects.

## 7. The Register Has Acquired a Useful Burden

The Ministry now has to maintain more than a demonstration. Its comments explain selected contracts; its generator owns a defined output set; its reader publishes that set; its gate compares regeneration with the committed record.

This is a deliberate burden with a practical return. A maintainer can change a selected contract near its implementation, regenerate its public description, and receive a refusal if the committed reference is left behind. The mechanism does not certify the truth of every sentence, but it makes the relationship between source and publication inspectable.

The Registry opens the reading room. Eleven modules take their assigned places. The index supplies directions. The Department of Universal Explanation is reminded that selection remains part of the design.

The release seal has not yet been issued. The machinery it will name is now present, published, and checked.

---

[Next: 086](https://github.com/VincentMardon/professional-hello-world/wiki/086-The-Public-Register-Receives-Its-Release-Dossier) · [Previous: 084](https://github.com/VincentMardon/professional-hello-world/wiki/084-The-Corridor-Certificate-Enters-the-Public-Register) · [Part VII](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VII-The-Ministry-of-Explanation-Takes-Shape) · [Home](https://github.com/VincentMardon/professional-hello-world/wiki/Home)
