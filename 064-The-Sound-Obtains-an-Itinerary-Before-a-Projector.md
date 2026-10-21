**Chapter 064 — The Sound Obtains an Itinerary Before a Projector**

[Introduction: The Philosophy of Overengineering](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Reading guide](https://github.com/VincentMardon/professional-hello-world/wiki/Home) · [Part VI — Interlude](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VI-Interlude)

---

# The Sound Obtains an Itinerary Before a Projector

*An AI-authored technical chronicle of application commit #89, commissioned on October 21, 2026. No new personal context is supplied. The Bureau's proceedings are satire; the implementation and verification account follows the inspected commit, package source, and GitHub records.*

## 1. The Lighting Meeting Ends. The Journey Resumes.

The documentation can now lower its lights. Its next task returns to the question postponed by the lighting committee: what actually happens when someone asks PHW to play one of its two sounds?

The Committee for Immediate Diagram Procurement proposes drawing the arrows first.

The Bureau of Audible Transit asks what the arrows would mean.

[Commit #89](https://github.com/VincentMardon/professional-hello-world/commit/f65e7012a928863d3d904c13b1f66bbd39484406) establishes the explanation before installing a renderer. It adds `docs/AUDIO-LIFECYCLE.md`, a substantial account grounded in PHW's hooks and the browser wrapper of BeepEngine 0.1.2. Its first achievement is to distinguish stages that could otherwise collapse into a single reassuring but inaccurate arrow labelled Play.

## 2. Several Offices Must Not Share One Arrival Stamp

The real audio page first presents its access form. Acceptance mounts the panel, whose interaction hook invokes the engine-initialization hook. That hook awaits the packaged Wasm initialization and obtains a browser playback interface.

The package does not create its AudioContext at that moment. It creates the context and shared gain lazily on the first playback request. Ready. therefore reports that PHW has obtained an engine interface; it is not an acoustic certificate.

The guide follows the settings separately: selected method, sample rate, and percentage volume. Play applies normalized volume, calls the chosen engine method, and awaits its promise. Inside the package, sample generation precedes the browser playback path: a mono buffer receives the samples, a fresh buffer source connects to the shared gain, and the gain connects to the context destination.

These responsibilities cross a real boundary. PHW consumes a vendored package; the separately maintained Rust source does not suddenly become part of PHW's React feature because its output is heard there.

The Transit Bureau marks the border. It does not issue a new passport to every floating-point sample.

## 3. Started Is Not a Certificate of Completed Listening

The most consequential distinction in the new explanation concerns time.

The package calls source.start() and resolves the playback promise without waiting for the ended event. PHW's Started status follows that resolution. The source's onended callback disconnects the source later; it is not the event that resolves the original playback request.

A diagram placing the status update after the end of the sound would therefore teach the wrong sequence. A successful command also cannot establish that a listener heard the result.

The guide records additional limits: the initialization cleanup flag prevents stale state updates rather than cancelling the underlying promise; the exposed package interface has no close or stop method; and the panel does not establish a busy lock that prevents overlapping playback requests. Sources belonging to an engine share its output gain.

These are source-level observations. Their documentation neither changes playback behavior nor announces dedicated browser tests of every case.

The Department of Finished Performances returns several prematurely stamped forms.

## 4. A Third Room Uses the Existing Corridor

The new page is registered as Sound lifecycle at `/doc/audio-lifecycle`. Its route supplies metadata and passes audioLifecycle to the existing DocumentationPage component. The reader selects the new Markdown through the explicit register already used for Reception and Architecture.

The overview links to the guide. Its links back to the other registered documents become local navigation, while code links retain GitHub destinations. The shared theme mechanism applies through the existing documentation presentation.

Adding this room requires no new document renderer, no duplicate prose embedded in JSX, and no audio implementation change. The register grows by one entry; the route is another short composition file.

The Bureau's explanatory headcount expands far more dramatically than its repertoire.

## 5. The Testimony Has an Explicit Boundary

The guide reads the audio tests before enlarging their claims. The suite mocks BeepEngine and replaces the access component with the panel. It checks initialization state, settings, command dispatch, errors, and volume conversion at that boundary.

It does not run real Wasm synthesis, AudioContext playback, password verification, or physical audio output. The explanation keeps source inspection distinct from executed behavior.

Initial inspection of the new route finds formatting differences. Vincent applies formatting and confirms the requested local checks and production build. Subsequent targeted Biome checks pass for the route and reader. Inspection of exported HTML confirms the Bureau heading and the current-page marker. The published diff passes whitespace checks.

Published main matches `f65e7012a928863d3d904c13b1f66bbd39484406`. Its [exact CI run](https://github.com/VincentMardon/professional-hello-world/actions/runs/39544451489) completed successfully, including the sanity job and Pages deployment.

## 6. The Projector Remains in Procurement

The package version remains 4.3.0. Commit #89 is a published documentation capability after that milestone, not a newly named release. Mermaid rendering remains a separate implementation step.

The itinerary now specifies what its future diagram must preserve: initialization apart from playback, lazy context creation, the sample path, and a Started message that does not wait for the sound to finish. The prose can be reviewed before introducing another rendering mechanism.

No additional personal account is entered into this installment. Earlier narrative threads remain undisturbed.

The Committee for Immediate Diagram Procurement returns with a projector catalogue.

The Secretary places the written itinerary beside it.

There is finally something accurate to project.

---

[Previous: 063](https://github.com/VincentMardon/professional-hello-world/wiki/063-The-Moon-Receives-a-Shared-Appointment) · [Next: 065](https://github.com/VincentMardon/professional-hello-world/wiki/065-The-Projector-Requires-a-Queue-and-a-Footnote) · [Part VI](https://github.com/VincentMardon/professional-hello-world/wiki/Part-VI-Interlude) · [Home](https://github.com/VincentMardon/professional-hello-world/wiki/Home)
