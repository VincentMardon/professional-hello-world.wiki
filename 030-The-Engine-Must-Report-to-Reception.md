**Chapter 030 — The Engine Must Report to Reception.**

[Introduction: The Philosophy of Overengineering](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Reading guide](https://github.com/VincentMardon/professional-hello-world/wiki/Home) · [Part IV — BeepEngine — The Audio Test](https://github.com/VincentMardon/professional-hello-world/wiki/Part-IV-BeepEngine-The-Audio-Test)

---

# The Engine Must Report to Reception.

*An AI-authored chronicle dated October 17, 2026, documenting application commit #47. The administrative institutions are satirical; the technical account is grounded in the inspected commit.*

## 1. The Relocation Application Is Finally Opened

At the end of chapter 029, the initialization effect remained at its desk.

Two declarations had already left the audio-test page. The Sound type had acquired an address within the feature; errorMessage had entered shared accommodation. The engine's arrival procedure continued to occupy the page itself.

The Bureau of Architectural Accommodation now opens the next envelope.

It contains a custom React hook.

The bureau asks whether a hook requires a cloakroom. Its technical adviser explains that a custom hook is a function that uses React hooks to group related logic. The name useBeepEngine declares that role to readers and React's tooling.

The cloakroom proposal survives in the minutes anyway.

This is the next small step in Vincent's refactoring: move initialization into a named function, inspect the boundary, and keep the listening page understandable while learning how that boundary works.

## 2. Two States and an Arrival Procedure

Application commit #47 adds:

`frontend/src/features/audio-test/hooks/useBeepEngine.ts`

The new hook holds two pieces of state.

The engine begins as null. The status begins as “Loading BeepEngine...”. An effect calls createBeepEngine and handles its eventual result.

On success, the hook stores the loaded engine and reports “Ready.” On failure, it converts the caught value with the existing errorMessage utility and reports an initialization failure.

These operations previously lived in the page. Their move preserves the initialization logic rather than introducing another engine capability.

The Department of Audible Arrivals creates three counters:

- Loading.
- Ready.
- Please explain what went wrong.

Its director requests a fourth counter for engines that arrive before their paperwork.

The request is returned with a note explaining promises.

## 3. The Public Counter Has Three Openings

The hook returns an object containing engine, status and setStatus.

The page obtains those values by calling useBeepEngine. It can use the available engine, display the current message and update that message after a playback request.

setEngine stays inside the hook. Loading and storing the engine remain part of the hook's responsibility.

Exposing setStatus is a practical boundary for this extraction: the page's playback function still reports either a started sound or a playback failure. Moving initialization does not require moving that function in the same step.

The reception desk therefore accepts status updates from the listening room.

The Office of Absolute Encapsulation objects that no desk should receive correspondence from another desk.

It is reminded that correspondence is the entire purpose of the building.

There is also a useful learning distinction here. Extracting a custom hook shares a definition of behavior. It does not, by itself, create one globally shared engine or one global state store. Each use of this hook creates state for that caller. The inspected page calls it once.

The bureau withdraws its proposal to describe the new file as a national audio service.

## 4. Cancellation Has a Narrow Job Description

The effect retains its local cancelled flag.

Its cleanup sets that flag to true. The success and failure handlers check the flag before updating state.

This matters when an initialization result arrives after that particular effect has been cleaned up: the handlers refrain from applying it to the hook's state.

The flag does not cancel createBeepEngine. It does not establish that the underlying work has stopped, and it introduces no engine disposal operation.

The Committee for Overstating Small Booleans had prepared the following notice:

**ALL OPERATIONS HAVE BEEN TERMINATED THROUGH THE SOVEREIGN POWER OF TRUE.**

The notice is corrected:

**THIS EFFECT'S LATE RESULT WILL NOT UPDATE STATE.**

The corrected sign is less impressive. It is also a better explanation of the code.

Preserving that distinction is part of the exercise. A familiar variable name can suggest a wider guarantee than the implementation supplies. Reading the handlers reveals the actual guarantee.

## 5. The Listening Room Retains Its Furniture

The page now imports useBeepEngine and calls it near the start of AudioTestPage.

Its sample-rate, sound-selection and volume state remain local. The volume handler remains local. The playback function remains local. The JSX remains unchanged.

The user still chooses one of two sounds, chooses a sample rate, adjusts the volume and presses Play. The page still uses errorMessage for playback failures, even though the hook also imports it for initialization failures.

The extraction therefore gives one responsibility a clearer home while leaving the surrounding interaction in place.

Vincent reports that it works.

The Registry of Observable Improvements examines the screen and finds no new button to photograph.

It files an objection.

The learning objective is entered into the record: understanding state, effects, module imports and the object returned by a custom hook does not require a visible redesign.

The registry reluctantly commissions a portrait of the import statement.

## 6. An Ordinary Morning Is Admissible

Chapter 029 already records the brief personal context Vincent authorized that morning: more sleep during the week and feeling in better form.

This installment adds no new personal account and requires no dramatic turn to accompany the new module.

PHW's artistic return includes the freedom to spend a session understanding a modest extraction. Its satire can grant that extraction a reception hall without asking the person behind it to supply a corresponding emotional event.

The Bureau of Mandatory Revelations submits a blank form.

For once, the blank form is accepted as complete.

## 7. The Evidence Register

[Application commit #47](https://github.com/VincentMardon/professional-hello-world/commit/e45fb8a765aff1726546a4f3e7dd68be62b9f7ac) changes two files: the audio-test page and the new useBeepEngine module.

Inspection confirms the relocated engine state, status state and effect; the returned engine, status and setStatus; and the retained controls and playback implementation. The initial loading message includes its original three dots.

At inspection, the local application HEAD and origin/main reference both identified this commit. Vincent reported publishing it and reported that the extraction worked.

This chronicle adds no automated test run, production build, independent listening assessment, verified CI result or hosted deployment result.

The hook is implemented. Further extraction and reusable interface components remain future work.

The Department of Audible Arrivals concludes the proceedings with its first operational notice:

**THE ENGINE MAY ENTER. ITS INITIALIZATION NOW HAS AN ADDRESS.**

The greeting remains unchanged. The building has another office.

---

[Previous: 029](https://github.com/VincentMardon/professional-hello-world/wiki/029-Two-Declarations-Apply-for-Separate-Offices) · [Next: 031](https://github.com/VincentMardon/professional-hello-world/wiki/031-The-Public-Counter-Delegates-Its-Beeps) · [Home](https://github.com/VincentMardon/professional-hello-world/wiki/Home)
