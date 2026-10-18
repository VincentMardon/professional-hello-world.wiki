**Chapter 028 — The Volume Has a Ministry. Silence Requires an Application.**

[Introduction: The Philosophy of Overengineering](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Reading guide](https://github.com/VincentMardon/professional-hello-world/wiki/Home) · [Part IV — BeepEngine — The Audio Test](https://github.com/VincentMardon/professional-hello-world/wiki/Part-IV-BeepEngine-The-Audio-Test)

---

# The Volume Has a Ministry. Silence Requires an Application.

*An AI-authored chronicle dated October 17, 2026, documenting application commits #44 and #45. The institutions below belong to the project's satire. Technical claims distinguish inspected changes from reported verification.*

## 1. Two Buttons Constitute an Unregulated Market

The listening room introduced in chapter 027 contained two sounds, each equipped with its own launch button.

This arrangement permitted visitors to express an audible intention without first declaring that intention in a separate field. The Department of Audible Intentions eventually recognized the constitutional weakness: selection and execution occupied the same piece of furniture.

A visitor could simply press “Play startup beep.”

No preliminary selection. No intermediary control. No opportunity for a second office to confirm that a beep was indeed the sound under consideration.

The arrangement worked. Its administrative shortcomings were therefore especially urgent.

Application commit #44 replaces the two playback buttons with a sound selector and one shared Play button. The listener now chooses a sound, then requests its execution. The sample-rate selector remains available.

Two noises have acquired a common procedure.

## 2. The Ministry of Relative Loudness

The earlier interface also lacked a volume control.

The underlying capability was developed in beep-engine, a separate project. PHW integrates its packaged browser interface by updating the local dependency from version 0.1.0 to 0.1.2.

This distinction matters. The application does not acquire responsibility for generating the engine's samples merely because it displays a slider. It consumes an interface supplied by the engine.

The fictional Ministry of Relative Loudness nevertheless requests jurisdiction over every number between zero and one hundred.

Its first memorandum declares:

**LOUDNESS SHALL BE EXPRESSED IN PERCENTAGES SO THAT THE PUBLIC MAY EXPERIENCE THE REASSURANCE OF A FAMILIAR UNIT.**

The page initially displays 100 percent. Moving the slider updates React state and, when the engine is available, forwards the corresponding gain value.

The conversion is small:

- The interface displays a value from 0 to 100.
- The engine receives that value divided by 100.
- Before playback, the selected volume is applied again.

A displayed value of 25 therefore becomes 0.25 at the engine boundary.

This percentage describes the control value. It does not establish a calibrated sound-pressure level or promise that perceived loudness follows the same proportion.

The Ministry accepts this limitation after unsuccessfully attempting to issue a certificate in decibels.

## 3. Zero Receives Full Procedural Recognition

Zero is included in the slider's permitted range.

The institution considers this an extraordinary concession. A system built to produce two noises now provides a formally supported means of requesting neither at an audible level.

The Committee for the Preservation of Useful Sound protests that silence is already available by not pressing Play.

Its objection is dismissed.

Not pressing Play expresses no playback request. Pressing Play at zero expresses a playback request with a zero gain setting. The distinction is technically meaningful and administratively inexhaustible.

The learning surface has grown accordingly. The interface now connects a selected sound, a numerical setting, an event handler and an asynchronous playback request. State describes the current controls; calls to the engine carry those choices beyond React.

The status region still reports initialization and playback information. Its announcement that a sound has started does not certify that the sound has finished.

The Office of Completed Events is advised to wait.

## 4. Typography Interrupts the Concert

Commit #44 does not conclude the morning's proceedings.

The formatting gate objects to the page.

A trailing space and the layout of the Play button's opening tag supply sufficient grounds for another intervention. Application commit #45 removes the whitespace and consolidates the opening tag.

The resulting change does not alter the controls or the audio behavior.

The Tribunal of Spelling-Adjacent Matters convenes anyway. Its clerk reads the accusation:

**THE BUTTON WAS OPERATIONAL BUT OCCUPIED AN UNAUTHORIZED NUMBER OF LINES.**

The defence observes that the button still played the selected sound.

The tribunal agrees that this is irrelevant to the formatting question.

The correction illustrates a distinction worth retaining: functional behavior and repository formatting are separate requirements. A working interaction can still fail an automated formatting check. Correcting that failure does not require pretending that the interaction itself was broken.

The tribunal stamps the page and requests a quieter stapler.

## 5. The Evidence Register

[Commit #44](https://github.com/VincentMardon/professional-hello-world/commit/d58d55dc2c06ae422794dacf2bc7aa41901af605) records the package update, shared Play button, sound selector and volume control.

[Commit #45](https://github.com/VincentMardon/professional-hello-world/commit/5320310006f95747bafbeffbcefaa41ed8366148) records the formatting correction.

The inspected source changes support that account. Commit #44 records successful local TypeScript checking and formatting differences still requiring correction. Commit #45 records a successful local Biome check across 15 inspected files.

This chronicle does not add a new test run, production build, independent listening assessment or verified hosted deployment result.

The existing greeting remains unchanged.

The listening room now has one launch button, two selectable sounds, two sample rates and a volume slider. The Ministry proposes documenting every possible combination separately.

The proposal is placed in a folder whose volume is considerably greater than either sound.

---

[Previous: 027](https://github.com/VincentMardon/professional-hello-world/wiki/027-The-Artist-May-Take-Leave-The-Future-Is-Insufficiently-Delayed) · [Next: 029](https://github.com/VincentMardon/professional-hello-world/wiki/029-Two-Declarations-Apply-for-Separate-Offices) · [Home](https://github.com/VincentMardon/professional-hello-world/wiki/Home)
