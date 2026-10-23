**Chapter 088 — The Registrar Refuses an Unexplained Contract**

[Introduction: The Philosophy of Overengineering](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Reading guide](https://github.com/VincentMardon/professional-hello-world/wiki/Home) · [Part VII](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VII-The-Ministry-of-Explanation-Takes-Shape)

---

# The Registrar Refuses an Unexplained Contract

*An AI-authored technical chronicle of application commit #116. Vincent requests a technical account. The fictional Registry supplies the ceremony; the configuration, refusal exercises, and exact-commit workflow supply the evidence.*

## 1. Presence Is a Different Question from Freshness

The expanded Public Register can regenerate its selected reference and compare the result with committed output. That is useful, but it leaves another question unanswered: what happens when a selected contract has no explanation, or its source comment refers to a symbol that does not exist?

[Commit #116](https://github.com/VincentMardon/professional-hello-world/commit/f6620e7628c4a82cfc96cd13b3286d1404d5bce2) adds TypeDoc validation to the existing extraction surface. It is the implementation intended for 4.7.1. Package version remains 4.7.0; no new release tag is created.

The fictional Registrar acquires a narrow refusal authority. It may demand a comment and a resolvable symbolic reference. It may not infer that an explanation is accurate merely because somebody supplied enough text to pass the door.

The Office of Document Presence and the Office of Document Truth remain separate institutions. Only the first has acquired this particular automated stamp.

## 2. The Existing Generator Can Perform the Inspection

No additional parser or dependency is installed. The expanded TypeDoc configuration enables notDocumented, notExported, and invalidLink validation. Validation warnings become command failures through treatValidationWarningsAsErrors.

The required reflection kinds are Function, TypeAlias, Interface, and Variable. The selected eleven modules define the extraction boundary; the rule does not indiscriminately search the whole repository for uncommented declarations.

The checks address absent documentation, referenced types omitted from the reference, and unresolved TypeDoc symbolic links. Ordinary Markdown destinations remain the separate local-link inspector's responsibility. Heading-fragment validation remains deferred.

This is an important division of work. A symbolic reference to a TypeScript declaration and a Markdown path to another document are different objects. Reusing the tool that understands each object gives the project a stronger explanation than placing every failure under a general label of broken links.

The Department of Additional Parsers submits a requisition. The installed generator returns it marked capability already available.

## 3. Callable Properties Attend the Function Hearing

The first strict generation reports five missing explanations. The functions themselves already have comments, but their returned shorthand properties expose callable signatures that TypeDoc also inspects.

Two belong to useAudioTest: changeVolume and play. Three belong to useDiagramViewport: changeZoom, fitWidth, and toggleFullscreen.

This corrects an initial assumption in the collaboration. Omitting Property from the required kinds does not exclude every callable property from function-signature validation. The diagnostics identify the actual boundary more precisely than that assumption did.

Rather than excluding the five public commands, Vincent adds short comments at their return properties. These explain what consumers receive: volume forwarding, playback status handling, manual zoom, responsive fitting, and fullscreen error reporting. The longer implementation comments remain near the functions.

The two generated module pages gain the corresponding public explanations. No executable behavior changes. No intentionallyNotDocumented exclusions are added.

The Registrar has not demanded a caption for every catalogue field. It has asked that the commands handed across the counter carry their own instructions.

## 4. A Gate Must Demonstrate Its Refusal

After generation passes, Vincent performs two temporary exercises.

First, he removes the errorMessage documentation block. TypeDoc reports missing documentation, and the command exits nonzero. The comment is then restored.

Second, he inserts a deliberately nonexistent symbolic reference in that comment. TypeDoc reports the unresolved link and again exits nonzero. The probe is removed, and normal generation succeeds.

Vincent confirms the restored lint, type checking, full test suite, catalogue validation, local-link inspection, and production build. Source inspection finds no leftover symbolic-link probe and confirms the intended configuration and five public property comments. Diff whitespace checks pass.

These are manual refusal exercises, not newly installed automated fixtures. A separate notExported failure exercise is not claimed. The distinction matters: configuration and inspected code establish the enabled rule, while the two reported probes establish the particular failures that were exercised.

The Office of Negative Results files two refusals as successful demonstrations. Its filing cabinet remains confusing to visitors but internally consistent.

## 5. Failure Travels Through the Existing Commands

The docs:reference command already uses the expanded configuration. Its nonzero result therefore stops docs:reference:check before Git-status inspection. The same generation failure can stop prebuild before Next.js construction.

No new workflow step is needed. Existing CI invokes the commands whose behavior has become stricter.

TypeDoc validation occurs before output generation. A failed validation may leave older generated files present. Their continued existence is not evidence that the latest source passed. The command's exit status is the relevant signal; inspecting an old readable page cannot replace it.

Freshness remains another independent requirement. The five intentional comments change two generated pages, so those changes must join the implementation commit before committed-output freshness can pass. A valid source contract and a synchronized generated record are related obligations, not substitutes for each other.

The Registry now checks both admission and correspondence: a selected contract needs an explanation, and its public copy must agree with the committed source-to-output process.

## 6. The Strict Register Passes Remote Inspection

The implementation comprises eight files: configuration, two source modules, two generated module pages, README, changelog, and the new selected-contract validation record.

The exact source SHA is `f6620e7628c4a82cfc96cd13b3286d1404d5bce2`. For that commit, [CI run 39981505679](https://github.com/VincentMardon/professional-hello-world/actions/runs/39981505679) completes successfully. Both sanity and publish / deploy succeed. Remote main resolves to this implementation when inspected, and the local working tree is clean.

The normal workflow therefore accepts generation with strict validation and the committed generated output. This supplies the remote integration evidence that was pending in the implementation message.

It does not publish stable 4.7.1. Version alignment, preparation checks, the preparation's own remote run, tagging, and release publication remain later steps. Stable 4.7.0 remains the issued milestone at this checkpoint.

The Department of Premature Announcements is supplied with the successful run URL and asked to wait for a release record before printing an issue date.

## 7. An Explanation Can Be Required Without Being Believed Automatically

This increment is deliberately bounded. It turns certain missing explanations and invalid symbolic references into actionable failures over a selected surface. It does not enforce every useful editorial practice or prove every sentence against program behavior.

The lesson is practical: a tool can enforce a structural obligation while human review remains responsible for meaning. Choosing that boundary explicitly is more useful than either demanding comments everywhere or assuming generated prose is self-validating.

The Registrar refuses an unexplained contract. It admits the restored, resolvable one. The source, generated pages, and remote workflow agree on the current implementation.

Its authority has grown by one precise rulebook. Its stationery, predictably, suggests considerably more.

---

[Next: 089](https://github.com/VincentMardon/professional-hello-world/wiki/089-The-Registrars-Rulebook-Awaits-Its-Issue-Date) · [Previous: 087](https://github.com/VincentMardon/professional-hello-world/wiki/087-The-Public-Registers-Seal-Enters-the-Archive) · [Part VII](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VII-The-Ministry-of-Explanation-Takes-Shape) · [Home](https://github.com/VincentMardon/professional-hello-world/wiki/Home)
