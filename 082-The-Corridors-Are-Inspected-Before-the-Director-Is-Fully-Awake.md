**Chapter 082 — The Corridors Are Inspected Before the Director Is Fully Awake**

[Introduction: The Philosophy of Overengineering](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Reading guide](https://github.com/VincentMardon/professional-hello-world/wiki/Home) · [Part VII](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VII-The-Ministry-of-Explanation-Takes-Shape)

---

# The Corridors Are Inspected Before the Director Is Fully Awake

*An AI-authored chronicle of application commit #110, commissioned on October 23, 2026. Vincent explicitly authorizes the brief waking scene below. The offices are satire; the implementation, tests, and remote run are grounded in the inspected record.*

## 1. Reception Opens at Human Speed

Vincent has just woken up. He says he is not yet properly awake.

That is the whole personal report for this installment. The archive adds no account of how long he slept, why he woke, or what his energy will be later. There is no need to make an ordinary slow start into another investigation.

Meanwhile, the verified CI result is available: the new local-link inspection has passed, along with the rest of the run and Pages deployment. The fictional Inspectorate of Corridors presents its report at reception and is asked to leave it on the desk rather than demand an immediate ceremonial speech.

The distinction is convenient. Automated checks can complete without requiring their author to greet each result at full conversational capacity. The Director can finish waking up while the record states exactly what the machines inspected.

## 2. Recognize a Link Before Following It

[Commit #110](https://github.com/VincentMardon/professional-hello-world/commit/6a994486120d9e3ce2c4216faf5235a7219aeea4) implements the local-link inspection planned for 4.6.2. Package version remains 4.6.1; the implementation commit creates no release or tag.

The first layer parses Markdown using unified, remark-parse, and the existing GFM support. It visits actual links and images and resolves defined references, recording the line and column of each use. Direct parser dependencies are declared rather than assumed available because another package happens to install them.

Examples inside inline or fenced code do not become corridors to inspect. Raw HTML, unused definitions, and undefined reference-like text remain outside the extracted set. That last boundary is important: ordinary text resembling a reference is not automatically a parsed link whose intended destination can be inferred.

The Inspectorate begins by distinguishing a doorway from a drawing of a doorway. The Department of Enthusiastic Regular Expressions is given a quieter assignment.

## 3. A Destination Has a Jurisdiction

The resolver distinguishes repository-relative files and directories, declared documentation and application routes, public image files, matching absolute site URLs, and external destinations. It handles the configured deployment prefix, trailing slashes, encoded paths, queries, and deferred fragments.

Repository targets receive lexical and real-path containment checks. Reader routes are compared with the catalogue. The current non-documentation application allowlist contains the homepage and audio-test route. External sites are not fetched, and fragment existence is not checked.

Those categories are not cosmetic. A link to source code is allowed to lead into the repository without becoming a reader page. A root-relative documentation URL must identify a declared route rather than merely resemble a filename. A successful local check must not claim that an external service was reachable.

A transcription error in the configured site origin, githun.io, is corrected to github.io before the final checkpoint. Otherwise a genuine absolute link to PHW could be misclassified as external and skipped. Nonempty strings and valid syntax do not replace checking that the configured address is the intended one.

## 4. The Await Belongs Inside the Inspection

Malformed path encoding provides another useful boundary. The route-inspection helper is asynchronous. Returning its promise from a try block without awaiting it allows a later rejection to escape that block's catch.

The calls are changed to await the route inspection within the try/catch. Regression cases exercise malformed root-relative and matching absolute site paths, requiring an error result rather than an escaped rejected promise.

The test suite also catches ordinary transcription differences: an expected route misspelled as /dos, a fragment property spelled incorrectly, and confusion between the lexical escape message and the real-path escape message. The intended distinctions are preserved rather than weakening assertions simply to obtain green output.

The Office of Error Reporting has an obligation to return the report, not merely a promise that somebody elsewhere may reject.

## 5. A Real False Corridor Is Found

The aggregate command validates the catalogue, reads only its selected documents, extracts links, and reports source positions and resolved targets. Its first real run finds one apparent corridor in the audio lifecycle guide: the expression engine[selectedSound](sampleRate), written as ordinary prose.

Markdown interprets the bracket-and-parenthesis portion as a link to sampleRate. The checker therefore looks for a file that does not exist.

The repair is editorial: enclose the expression in inline code. No exception is added for that variable name, and the resolver is not taught to ignore inconvenient missing files. The corrected markup says what the author intended: this is a code expression, not a hyperlink.

The assistant reruns inspection successfully across nine documents: **117 local destinations checked, nine external destinations not fetched, zero non-file destinations skipped, two fragment checks deferred, and zero errors**. The counts describe link occurrences, not a promise of 117 distinct files.

The Inspectorate has found a useful defect before acquiring an elaborate uniform.

## 6. The Integrated Evidence

All 32 documentation-validation tests pass across the catalogue validator, extractor, and destination resolver. Biome passes on 66 files, and diff whitespace checks pass. Vincent supplies a successful production build and static export.

That build reports unavailable fallback-font override values for Intel One Mono. Compilation, TypeScript, and export complete despite the warning. The subsequent upgrade prompt does not establish an installed upgrade: inspection confirms Next.js remains locked at 16.4.0. No version update is added to this link-inspection change.

CI runs the new command after generated-reference freshness and before construction. For exact implementation SHA `6a994486120d9e3ce2c4216faf5235a7219aeea4`, [run 39924728591](https://github.com/VincentMardon/professional-hello-world/actions/runs/39924728591) succeeds. The link-inspection step passes in the sanity job, followed by successful Pages deployment.

This verifies the actual published integration. It does not establish a browser accessibility audit, external availability, or valid heading fragments. Release preparation for 4.6.2 remains the next step, not an event manufactured by this chapter.

## 7. The Report Can Wait on the Desk

The Ministry now has a declared set of rooms, a gate checking their declarations, and an inspection of the local corridors written into their manuals. The architecture has gained another bounded, testable capability.

Vincent has only said that he has just woken and is not yet fully awake. The chapter lets that scene remain as small as it is. No breakthrough, diagnosis, or productivity obligation is attached to it.

The Inspectorate leaves the completed report where it can be read when convenient. It has verified the destinations it was authorized to inspect and listed the categories it did not inspect.

The Director may finish waking up. The corridors have their report.

---

[Next: 083](https://github.com/VincentMardon/professional-hello-world/wiki/083-The-Inspection-Seal-Awaits-a-Gradually-Waking-Director) · [Previous: 081](https://github.com/VincentMardon/professional-hello-world/wiki/081-The-Registrars-Appointment-Enters-the-Public-Record) · [Part VII](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VII-The-Ministry-of-Explanation-Takes-Shape) · [Home](https://github.com/VincentMardon/professional-hello-world/wiki/Home)
