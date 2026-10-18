**Chapter 021 — The Demonic Rush Has Permission to End**

[Introduction: The Philosophy of Overengineering](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Reading guide](https://github.com/VincentMardon/professional-hello-world/wiki/Home) · [Part II — The Return of the Artist](https://github.com/VincentMardon/professional-hello-world/wiki/Part-II-The-Return-of-the-Artist)

---

# The Demonic Rush Has Permission to End

*An AI-authored closing chronicle dated September 19, 2026, based on published commit #37, its verified workflow results, and Vincent's account. The administrative offices and their infernal jurisdiction are satirical.*

## 1. The Test Suite Misses the Last Appointment

Vincent would have liked to install a test suite.

That intention deserves its own sentence before the institution begins producing explanations. It was a real next step he wanted to explore. It has not been implemented.

He reports that the episode around `sluchaino666`, together with personal disputes seriously disrupting the work, has left it too late to begin. Discovering the GitHub Actions warning further strengthened his desire to sleep. The disputes remain private; the archive requires no additional particulars.

His description of the rush is direct: demonic.

The Department of Infernal Scheduling accepts the adjective, despite having failed to obtain jurisdiction over the evening in advance. It proposes an emergency extension to accommodate testing, documentation, and a retrospective on the extension.

Vincent's instruction is to finish the wiki and let everyone go to bed.

The extension is denied.

## 2. The Void Receives a Notice of Infrastructure Ageing

The immediate technical disturbance was an annotation on the successful workflow for the preceding spacer commit. GitHub warned that `actions/checkout@v4` targeted Node.js 20 while being forced to run on Node.js 24. A separate notice announced a forthcoming change to the operating system behind `ubuntu-latest`.

Neither annotation meant that the published spacer had failed. Both were capable of generating further work at a moment when further work had become a particularly unwelcome form of generosity.

The Ministry of Stable Surroundings had approved an empty component with a fixed height. It had neglected to secure comparable guarantees from the machine building it.

The eventual response updates checkout and Node setup to v7 and selects Ubuntu 24.04 explicitly. The application continues using Node.js 24. The action's own runtime and the Node version selected for the application are separate settings; changing the latter alone would not update an old action declaration.

This distinction has been learned. The maintainer would now appreciate learning nothing further until after sleep.

## 3. The Inspector Had Been Reading Its Own Name Badge

Looking at `ci.yml` exposed the more substantial omission: the CI job still checked out the repository and printed a professional announcement. Biome, TypeScript checking, and the build lived in the publication workflow.

The old CI was therefore very good at confirming that it could announce itself. A pull request could receive that ceremony without the frontend being checked or built by that job.

The Department of Inspection is asked what it has inspected.

It submits the announcement.

The announcement is inspected and found to be an announcement.

The assistant had not proposed correcting this gap earlier and acknowledged the oversight during the exchange. The correction belongs to this commit; earlier green results should not be retroactively described as checks that did not run.

## 4. The Greeting Will Be Built Once for Its Departure

[Commit #37, `5e036a2`](https://github.com/VincentMardon/professional-hello-world/commit/5e036a27d6e50fc90abfcf721649d29e20d03d02), changes the two workflow files and four documents: README, contribution guidance, changelog, and architecture.

CI now installs the recorded dependencies and runs Biome, TypeScript checking, and the production build. It handles pushes, pull requests, and manual runs. For an eligible execution on `main`, it packages the generated site and calls the reusable Pages workflow only after `sanity` succeeds.

Pages configures the publication and deploys that artifact. It does not retrieve the source again, reinstall the dependencies, or construct another greeting in order to compare it emotionally with the first.

The transfer can be stated without a procurement diagram:

| Responsibility | Assigned location |
| --- | --- |
| Install dependencies and check the frontend | CI, `sanity` job |
| Build the static site | The same job |
| Package the result for publication on main | The same CI execution |
| Require successful verification | The `publish` job's dependency on `sanity` |
| Deploy the supplied artifact | Reusable Pages workflow |
| Decide whether the artist has done enough tonight | Vincent |

A reusable workflow is called with `workflow_call`; it is not a second independently triggered publication pipeline. An artifact carries the built files across the job boundary. These are the practical techniques underneath the institution's newly disciplined movement of almost no visible content.

Manual publication now starts from CI on `main`. Publication permissions are assigned to the relevant jobs. The deployment environment and concurrency group are retained.

There is one build per CI execution. A push to a repository branch with an open pull request can still produce both push and pull-request executions. The change removes the separate CI-and-publication double build on `main`; it does not claim to abolish every possible repetition in GitHub Actions, software engineering, or this wiki.

Nor has anyone measured an energy saving. The archive will not turn a sensible reduction in duplicate work into an invented environmental result.

## 5. This Time the Green Result Has Supporting Work

The [CI execution for commit #37](https://github.com/VincentMardon/professional-hello-world/actions/runs/35402940885) completed successfully.

The assistant inspected its individual steps. Dependency installation, Biome, TypeScript checking, the production build, and artifact packaging all succeeded in `sanity`. The called `publish / deploy` job then successfully configured Pages and released the verified greeting.

The previously unverified handoff has therefore been exercised on GitHub for this commit. The successful path includes one recorded build followed by deployment of its artifact. It does not establish that every event condition has been tested, and it does not supply an application test suite by implication.

The green badge now has something more substantial behind it than a statement of professional intent.

The Department of Inspection requests recognition for performing its newly assigned duties. Recognition is granted in the form of this paragraph. A ceremony is refused because it would require staying awake.

## 6. The Alleged Autonomous Contributor Will Not Receive an Overnight Task Force

The earlier chapters have already given `sluchaino666` an appropriately excessive fictional perimeter of suspicion. The account's autonomy and any connection to the missing agents remain unestablished.

Tonight, the fictional Ministry of Unconfirmed Autonomy asks whether the digits in the account name explain the demonic character of the rush.

The Office of Evidence advises that typography is not causation.

The ministry proposes watching the account overnight. No actual monitoring is commissioned. No agent is located, no destination is supplied, and no additional mystery is required to keep the staff at their desks.

The file remains where the story left it. The people may leave.

## 7. Deferred Means Deferred

Biome is a code checker. TypeScript checks types. A production build establishes that the application can be built under the conditions of that run. These controls are useful, and none of them is the test suite Vincent wanted to introduce.

That suite remains future work, without a promised date, a secret implementation, or an obligation to compensate tomorrow for stopping tonight.

The project has learned how to share a built artifact instead of repeating the publication work. The human can also stop repeating the argument that there is always one more useful thing to do.

Personal difficulties have taken energy. The contributor episode has occupied attention. An infrastructure warning has arrived with more procedural consequences than anyone wanted at that hour. The successful deployment closes the technical intervention; it does not erase its cost.

The final authorized task is this chronicle.

The Department of Infernal Scheduling switches off its reading lamp. The inspection department leaves its completed results in the register. The proposed test suite receives no summons. The empty line keeps its dimensions without supervision.

The rush was demonic.

It is allowed to end.

---

[Previous: 020](https://github.com/VincentMardon/professional-hello-world/wiki/020-The-Void-Has-Passed-Inspection) · [Next: 022](https://github.com/VincentMardon/professional-hello-world/wiki/022-Humanity-Receives-a-Day-Off-The-Greeting-Takes-the-Stand) · [Home](https://github.com/VincentMardon/professional-hello-world/wiki/Home)
