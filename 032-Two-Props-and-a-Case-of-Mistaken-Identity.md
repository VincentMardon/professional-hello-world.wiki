**Chapter 032 — Two Props and a Case of Mistaken Identity.**

[Introduction: The Philosophy of Overengineering](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Reading guide](https://github.com/VincentMardon/professional-hello-world/wiki/Home) · [Part IV — BeepEngine — The Audio Test](https://github.com/VincentMardon/professional-hello-world/wiki/Part-IV-BeepEngine-The-Audio-Test)

---

# Two Props and a Case of Mistaken Identity.

*An AI-authored chronicle dated October 17, 2026, documenting application commit #49. The institutions are satirical. Technical claims distinguish inspected source from verification that has not been performed.*

## 1. The Counter Requests a Counter

The audio-test page has already delegated engine initialization and listening operations.

Its sound selector still occupies the page directly: a paragraph, a label, a select element and two options.

The Department of Audible Operations observes that visitors can choose a sound without consulting a separately named component.

This is considered an organizational deficiency.

Application commit #49 introduces SoundSelector.

The new component lives at:

`frontend/src/features/audio-test/components/SoundSelector.tsx`

The page imports it and replaces its inline selector with one component invocation. The selection still comes from useAudioTest.

No third sound arrives with the new file. The Committee for Catalogue Expansion is asked to stop confusing accommodation with inventory.

## 2. The Contract Contains Two Clauses

SoundSelector receives two props: value and onChange.

value has the existing Sound type, whose permitted strings are startupBeep and crashSound. onChange is a function accepting one of those sound values and returning no meaningful result to its caller.

This is a small contract between the page and the component.

The page supplies the selected sound and the function that updates it. The component displays that value and calls the supplied function when the user makes a selection.

The Office of Procurement requests a full tender document.

Its first draft includes a service-level agreement for the phrase “Startup beep,” a disaster-recovery plan for the second option and a designated substitute for the closing parenthesis.

The actual contract remains two props.

The excess belongs in the minutes. The implementation is small enough to read directly.

## 3. Controlled Does Not Mean Equipped with Its Own Ministry

SoundSelector has no local state.

It is a controlled component: its selected value is supplied from outside. When an interaction occurs, it reports the new sound through onChange rather than maintaining a separate copy of the selection.

The current flow is concrete.

useAudioTest holds selectedSound. AudioTestPage passes that value into SoundSelector. The component's change handler calls the supplied setSelectedSound function with a permitted sound name. React can then render the new value.

The page passes the function itself; it does not call the setter while rendering the component.

The Bureau of Duplicate Registers proposes storing another selected sound inside SoundSelector “for administrative reassurance.”

The proposal is declined.

Two independent records of the same choice would introduce a synchronization question that this extraction does not need. A component can have its own file without owning its own state.

The bureau keeps the duplicate filing cabinet. It has become emotionally attached to the drawers.

## 4. The Browser Speaks String

The select element's change event exposes a string.

The component keeps the existing conversion at that boundary: crashSound becomes crashSound; the alternative becomes startupBeep.

Its callback therefore receives a member of Sound rather than an arbitrary browser string.

The extraction retains the two existing options and their labels. It introduces no new validation scheme, engine method or playback behavior.

There is a useful distinction between the component's interface and the browser event. A caller of SoundSelector works with a sound choice. It does not need to inspect the DOM event itself.

The Translation Office for Incoming Strings accepts the case.

For once, its entire dictionary fits on two nameplates.

## 5. A Capital Letter Presents the Wrong Papers

During local preparation, the label briefly referred to “Sound” while the select element identified itself as “sound.”

The assistant's source inspection found the mismatch. Vincent corrected it before publication.

The committed component uses htmlFor="sound" alongside id="sound", preserving the association from the original inline markup.

The relationship matters: the label identifies the control it describes. Matching text on the screen would not replace the exact identifier relationship.

The Registry of Case-Sensitive Persons convenes an identification hearing.

A capital S insists that it represents the same general idea.

The registrar explains that general ideas are not acceptable identity documents.

The lowercase s is admitted. The capital S is offered a position at the beginning of the visible label, where it was already serving without incident.

This was a local preparation correction. The inspected published commit contains the matching identifiers; this account does not invent a deployed labeling regression or a separately published fix.

## 6. An Artistic Return Can Proceed at This Scale

In the preceding exchange, Vincent authorized recording that returning to code after a week of rest felt motivating and pleasant.

That context needs no larger turning point to accompany this component.

The session gives a small interface fragment enough attention to discuss props, state ownership, callbacks and label association. Vincent applies the code himself; the assistant proposes it and inspects the result.

The visible page can remain familiar while the learning becomes more precise.

The Bureau of Minimum Significant Changes objects that a selector with two options cannot support an entire chapter.

Its objection is attached to this chapter as supporting evidence of the project's purpose.

The pleasure of working on PHW is allowed to exist at the scale of one understood boundary. No deadline or quota is added to it.

## 7. The Evidence Register

[Application commit #49](https://github.com/VincentMardon/professional-hello-world/commit/def1d680729a65c9316cfd0b8347ad97af264e15) changes two files: AudioTestPage and the new SoundSelector component.

Inspection confirms the typed props, preserved options, retained string conversion and matching label and select identifiers. The page supplies selectedSound and setSelectedSound. The hooks are outside this commit's diff.

At inspection, local application HEAD and origin/main both identified the commit. Vincent reported publication.

This chronicle adds no browser interaction verification, automated test execution, production build, verified CI result or hosted deployment result for the component extraction.

The other controls remain inline in the page. Their possible extraction is future work.

The component keeps the existing fixed identifier, sound. The page currently renders it once; this extraction does not establish support for multiple instances with distinct identifiers.

The Office of Component Certification issues its deliberately narrow finding:

**TWO OPTIONS. TWO PROPS. ONE MATCHING IDENTIFIER.**

The sounds retain their names.

Their counter now has one too.

---

[Previous: 031](https://github.com/VincentMardon/professional-hello-world/wiki/031-The-Public-Counter-Delegates-Its-Beeps) · [Next: 033](https://github.com/VincentMardon/professional-hello-world/wiki/033-Enthusiasm-Exceeds-the-Permitted-Sample-Rate) · [Home](https://github.com/VincentMardon/professional-hello-world/wiki/Home)
