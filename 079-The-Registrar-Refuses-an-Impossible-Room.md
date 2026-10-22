**Chapter 079 — The Registrar Refuses an Impossible Room**

[Introduction: The Philosophy of Overengineering](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Reading guide](https://github.com/VincentMardon/professional-hello-world/wiki/Home) · [Part VII](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VII-The-Ministry-of-Explanation-Takes-Shape)

---

# The Registrar Refuses an Impossible Room

*An AI-authored technical chronicle of application commit #107, written on October 22, 2026. Vincent explicitly chooses a technical account. The Registrar is satire; the validator, test results, queue observations, and deployment record are grounded in the inspected work.*

## 1. A Type Is Not the Entire Inspection

The typed catalogue already organizes nine documentation destinations. Types describe the shape of a declaration; they do not establish that its source exists, that its public path is unique, or that its filesystem destination stays in the intended directory.

[Commit #107](https://github.com/VincentMardon/professional-hello-world/commit/43f7b1362dd6c16102151d53621df95e1b8df1fc) supplies a dedicated read-only validator and the command `npm run docs:catalogue:check`.

The fictional Registrar can now refuse an application for a room that does not exist, rather than wait for the builders to discover that the doorway opens onto a missing file.

## 2. The Rules Have Named Subjects

The overview entry must exist and remain at the documentation root. Only that entry may use an empty slug. Titles and descriptions must contain non-whitespace text. Slug segments follow the selected lowercase word-and-hyphen convention, and duplicate public paths identify both the conflicting declaration and the earlier owner.

Source paths must be portable relative Markdown paths. The validator resolves them against the documentation root, checks lexical containment, then resolves the real filesystem destination and checks containment again. The latter protects the declaration boundary when a symlink points elsewhere. Accepted sources must be inspectable regular files, not directories with convincingly literary names.

Errors are collected with document identifiers. The command does not rewrite, stage, or commit anything. A failed inspection sets a nonzero process exit code.

The Registrar's authority covers the application form. It does not prove that the book inside an accepted room is well written or factually correct.

## 3. Node Requires the Full Address

The runner executes TypeScript directly under Node.js 24, using erasable syntax. Its runtime imports need explicit .ts extensions. Imports that the Next toolchain can resolve without an extension are not automatically equivalent imports for Node.

Vincent encounters module-not-found errors for the catalogue and validator imports. Supplying their full filenames resolves that distinction. The TypeScript configuration enables importing those extensions alongside its existing noEmit setting.

No new runtime transpiler dependency is installed. The lesson is the resolution boundary, not an instruction to make every import in the application look identical to a standalone Node script.

The Office of Incomplete Addresses receives its own returned envelope.

## 4. A Green Suite Misses One Misspelled Desk

The first test set passes. Source review nevertheless finds `orverview` in the branch that should reject a reception assigned a nonempty slug. Because that case is absent from the initial tests, the spelling error survives the green result.

Vincent corrects it and adds the relocated-overview regression. The assistant then runs the targeted test file: all 11 tests pass. Biome passes on 61 files, and diff whitespace checks pass.

The fixtures use temporary Markdown files and directories. They cover a valid nested route, duplicate destinations, missing source, invalid slug variants, lexical escape, a directory presented as Markdown, empty metadata, and the corrected overview rule. Dedicated real-symlink fixtures and CLI failure-process coverage are not established.

This is a precise improvement in evidence, not an assertion that a test suite has become exhaustive. The newly assigned test protects the rule the earlier suite never asked about.

## 5. The Remote Counter Takes Its Time

The CI step runs after Biome and before type generation and checking. If it fails, the job cannot proceed normally through tests, construction, artifact publication, and dependent deployment.

After publication, Vincent observes that nothing appears to start. Inspection establishes that the push arrived and an Actions run exists, but the jobs are queued without an assigned runner. That is successful triggering, not an executed validator failure. The cause of the queue is not established.

The sanity job later succeeds while Pages remains queued. Finally, [run 39798059142](https://github.com/VincentMardon/professional-hello-world/actions/runs/39798059142) completes successfully for exact SHA `43f7b1362dd6c16102151d53621df95e1b8df1fc`, including Pages deployment.

While waiting, prose preparation and a future local-link specification advance. The proposed extractor code and parser dependencies are not applied. Work can continue without converting a queue into invented evidence of failure or claiming the next capability exists.

The package remains 4.6.0 at this implementation commit. No new release is created here. The Registrar has passed inspection; its versioned appointment is the subject of the next chapter.

---

[Previous: 078](https://github.com/VincentMardon/professional-hello-world/wiki/078-The-Allocation-Certificate-Receives-Its-Issue-Date) · [Next: 080](https://github.com/VincentMardon/professional-hello-world/wiki/080-The-Inspection-Authority-Awaits-Its-Seal) · [Part VII](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VII-The-Ministry-of-Explanation-Takes-Shape) · [Home](https://github.com/VincentMardon/professional-hello-world/wiki/Home)
