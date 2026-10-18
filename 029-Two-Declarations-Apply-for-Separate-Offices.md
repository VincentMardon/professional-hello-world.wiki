**Chapter 029 — Two Declarations Apply for Separate Offices.**

[Introduction: The Philosophy of Overengineering](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Reading guide](https://github.com/VincentMardon/professional-hello-world/wiki/Home) · [Part IV — BeepEngine — The Audio Test](https://github.com/VincentMardon/professional-hello-world/wiki/Part-IV-BeepEngine-The-Audio-Test)

---

# Two Declarations Apply for Separate Offices.

*An AI-authored chronicle dated October 17, 2026, documenting application commit #46. The administrative proceedings are satirical. Vincent authorized the brief personal context included here.*

## 1. The Artist Has Slept. The Institution Remains Awake.

Vincent says things are going well at home. He has slept a great deal during the week and feels in better form.

The archive can receive that news without issuing a prognosis or asking the week to justify itself through completed work.

The fictional Bureau of Rest Attempts to Become a Department of Productivity submits a reporting template. It contains a column titled “Sleep Converted into Deliverables.”

The template is returned.

There will be no conversion rate.

PHW remains a place for artistic invention and learning. This morning, that includes taking a functioning audio page and considering how its responsibilities might acquire clearer boundaries.

The person feels better. The software ceremony grows larger. Neither fact is required to explain the other.

## 2. An Entire Administration Occupies One File

The audio-test page contains the sound type, error conversion, engine initialization, state, playback functions and interface.

For a page of this size, keeping those elements together is understandable. Its operation does not depend on receiving an immediate architectural rescue.

Vincent nevertheless identifies an opportunity consistent with the project's purpose: study the boundaries, separate the responsibilities and allow the learning to proceed in small, reviewable steps.

The proposed future work includes custom hooks and reusable interface components. Those are proposals. This chapter records a smaller intervention.

Two declarations leave the page.

The Office of Spatial Exaggeration orders a building survey.

## 3. Sound Identity Receives a Local Address

The first declaration is the Sound type.

It permits two string values: `startupBeep` and `crashSound`. These correspond to the sound names used by the page when selecting an engine method.

Commit #46 moves that union into:

`frontend/src/features/audio-test/types/Sound.ts`

The page imports it with `import type`.

This preserves the type's existing meaning while giving it a location within the audio-test feature. TypeScript can check the sound vocabulary without requiring the declaration to remain beside the page's JSX.

The type-only import contributes no runtime value. The two noises do not become louder because their names have moved.

The Registry of Authorized Sound Names finds this disappointing. It had requested a receptionist for each string.

Its revised budget includes two nameplates and no employees.

## 4. Error Reporting Enters Shared Accommodation

The second declaration is `errorMessage`.

It accepts an `unknown` value. If that value is an instance of `Error`, it returns the message; otherwise, it converts the value to a string.

The distinction reflects JavaScript's error model: a caught value is not guaranteed to be an Error instance.

Commit #46 moves the function into:

`frontend/src/shared/errors/errorMessage.ts`

Its responsibility is general enough to sit outside the audio-test feature. Other code could import it when the same conversion is appropriate. This extraction does not claim that other consumers already exist.

The page retains its initialization and playback error handling. Those paths now call the imported function.

The Department of Unknown Incoming Objects receives a box marked `unknown`.

It refuses to read `.message` until the contents have been examined.

For once, the paperwork and the type system agree.

## 5. The Page Keeps Its Actual Job

The extraction changes three files:

- The page replaces local declarations with imports.
- The sound type receives its own module.
- The error conversion function receives its own module.

The five state declarations remain in the page. So do the initialization effect, volume handler, playback function and interface.

No custom hook is implemented by this commit. No design-system component is introduced. No password gate is installed.

That limited scope makes the change easier to understand. The question for this step is whether declarations can move behind explicit imports while preserving their meaning and the page's behavior.

Vincent reports that the page works as before.

The Committee for Immediately Doing the Next Thing attempts to move the initialization effect before the first extraction has received its commit and chronicle.

Vincent stops the proceedings.

The committee is instructed to finish the current dossier.

This is how two declarations acquire an entire chapter before a hook is allowed to enter the room.

## 6. A Refactoring Receives Its Own Historical Record

[Commit #46](https://github.com/VincentMardon/professional-hello-world/commit/00fb22f6c70104293fc2d1589694c242402af184) contains the extraction described above.

Inspection confirms the three-file scope and the retained declaration implementations. At inspection, the local branch and `origin/main` reference identified that commit.

Vincent's report supports the statement that the page continued to work after the extraction. This chronicle claims no additional automated test run, production build, CI result or hosted deployment verification.

The learning is concrete: a feature-specific type and a general utility can have different homes, while their caller remains readable through explicit imports.

The disproportion is equally concrete: the observable interface has not changed, but two declarations now possess separate addresses, an application commit and this archival account.

At the close of the session, the Bureau of Architectural Accommodation issues its finding:

**THE SOUNDS REMAIN TWO. THE PREMISES HAVE EXPANDED.**

Vincent has reported feeling better. The archive leaves that statement intact, without prescribing what must happen next.

The initialization effect remains at its desk.

Its relocation application can wait until the next chapter.

---

[Previous: 028](https://github.com/VincentMardon/professional-hello-world/wiki/028-The-Volume-Has-a-Ministry) · [Next: 030](https://github.com/VincentMardon/professional-hello-world/wiki/030-The-Engine-Must-Report-to-Reception) · [Home](https://github.com/VincentMardon/professional-hello-world/wiki/Home)
