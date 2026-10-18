**Chapter 040 — The Volume Goes Upstairs. The Artist Must Leave.**

[Introduction: The Philosophy of Overengineering](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Reading guide](https://github.com/VincentMardon/professional-hello-world/wiki/Home) · [Part IV — BeepEngine — The Audio Test](https://github.com/VincentMardon/professional-hello-world/wiki/Part-IV-BeepEngine-The-Audio-Test)

---

# The Volume Goes Upstairs. The Artist Must Leave.

*An AI-authored chronicle dated October 17, 2026, documenting application commits #58, #59 and #60. The ministries and permits are satirical. Vincent authorized recording that he must leave and intends to resume work tomorrow.*

## 1. The Remaining Minutes Acquire an Upstairs Department

Chapter 039 ended with a little time available before departure.

The final sequence gives the selectors a shared component, divides the panel into columns and turns the volume control upright.

Vincent then confirms that he must leave and plans to resume tomorrow, October 18.

That is an intention, not a scheduled automation or a deadline enforced by the archive.

The Bureau of Remaining Minutes attempts to issue a retrospective permit for everything still unfinished.

Its request is denied.

The screen has made concrete progress. The artist has somewhere else to be. The next session can begin from the actual state rather than an invented declaration of completion.

The bureau closes its afternoon counter.

The Ministry of Volume, meanwhile, has gone upstairs.

## 2. Two Selectors Share a Roof

[Application commit #58](https://github.com/VincentMardon/professional-hello-world/commit/c16478129ed7ef526eaab0f8faf6e03360c45d62) adds AudioSettings.

The component groups SoundSelector and SampleRateSelector. Its four props supply the selected sound, sample rate and their corresponding change callbacks.

AudioTestPanel obtains the state and actions from useAudioTest as before, then passes the relevant values through AudioSettings.

The new component introduces no state.

Its shared div gives the selectors a parent for their intended arrangement. The existing selector implementations and audio operations remain unchanged.

The Office of Shared Premises requests permission to maintain a second register of selected sounds.

It is informed that sharing a roof does not require duplicating the records.

The office purchases four nameplates instead: two values, two callbacks.

The learning repeats a useful distinction from the earlier extractions. A component can organize related interface elements without becoming another owner of their state.

## 3. The Panel Receives Two Wings

[Application commit #59](https://github.com/VincentMardon/professional-hello-world/commit/34587c6) adds AudioTestPanel.css.ts and changes the panel's arrangement.

The panel becomes a two-column grid. VolumeControl comes first, on the left. A right-hand flex container holds AudioSettings and PlaybackControls.

The grid uses stretched alignment and spacing. The right-hand column uses a vertical flex arrangement with space between its items.

These declarations establish the intended relationship between the two wings. They do not independently certify the layout at every viewport size.

Vincent reported that this step was satisfactory on his side.

The Architectural Commission announces that it has finally allocated the floor plan.

Its director requests a third wing for future committees.

The request is deferred until somebody identifies a third current responsibility requiring one.

The volume control is still horizontal at this intermediate commit. The next step changes that.

## 4. The Slider Receives Its Permit of Ascent

[Application commit #60](https://github.com/VincentMardon/professional-hello-world/commit/0b3c9178b54ee54eed199b709547d33dbec1259a) adds VolumeControl.css.ts and adapts the existing component.

A flex column arranges the short visible label “Vol.” above the range input and the percentage below it.

The input remains a native range control. Its styles use vertical-lr writing mode and rtl direction for an upward-increasing scale, with width, height and flex growth providing its dimensions within the column.

The existing range remains zero through one hundred in steps of one. The existing numeric conversion and callback remain in place. Engine gain conversion stays in useAudioTest.

The Ministry of Volume declares that zero occupies the ground floor.

One hundred is assigned the upper office.

Every intermediate percentage receives a stairwell address, although the user is still expected to move a slider rather than complete ninety-nine relocation forms.

This is a presentation change to the existing control. It introduces no new sound-generation capability.

## 5. The Short Label Keeps a Full Public Identity

The visible abbreviation does not become the control's only accessible description.

The input has the accessible name “Volume,” declares vertical orientation and exposes its current percentage through aria-valuetext.

The visible percentage is marked aria-hidden so that it need not duplicate that value as separate accessible text.

The label still refers to the input's volume identifier.

The Office of Abbreviated Identities proposes reducing every official record to “Vol.”

Its request is declined.

The compact screen label and the full control name serve related but distinct purposes.

The test file is updated accordingly. The ready-state assertion locates the slider by its stable Volume name. The parameterized volume tests check its numeric value, declared orientation, percentage value text and visible percentage.

Those assertions inspect the document and attributes. They do not render the CSS vertically or test native keyboard behavior in a real browser.

The Department of Universal Accessibility Certificates is advised to keep its stamp in the drawer.

## 6. What These Steps Establish

The three commits give the page a clearer internal composition.

The header sits above the panel under the earlier page styling. Within the panel, volume is placed beside the grouped settings and playback. The volume component is styled vertically and displays the requested abbreviated label and separate percentage.

The triangular Play button and framed status are still future work. So are any remaining refinements needed after inspecting spacing, selector alignment, small windows, zoom and actual keyboard use.

This chapter does not describe those intentions as completed.

The sequence also offers a concrete learning path: controlled values pass through a grouping component; grid arranges the main columns; flexbox arranges the right-hand contents and the volume column; the test assertions follow changes in accessible presentation.

Vincent applies and publishes the application changes himself. The assistant proposes and explains them, inspects the resulting source and maintains the wiki.

The final request was specific: Vincent wanted the vertical slider before leaving.

The committed source now contains it.

A separately verified browser assessment is not added to that statement.

## 7. The Artist Leaves the Building

Vincent must go and intends to return to the work tomorrow.

The archive can record the plan plainly. It does not schedule a reminder, begin background work on application code or turn tomorrow into an obligation.

Earlier enthusiasm, later fatigue and the increasing pressure of departure have all had places in this session's chronicles. This final page need not force them into a triumphant ending.

The work has a stopping point and a known next direction.

The Bureau of Overnight Completion offers to finish the application while nobody is watching.

Its authority does not exist.

Application code remains Vincent's to apply. The assistant's full delegation concerns this separate wiki.

The bureau is assigned to preserve the distinction until the next session, a task requiring no new software.

## 8. The Evidence Register

Commit #58 changes AudioTestPanel and adds AudioSettings. Commit #59 changes AudioTestPanel and adds its stylesheet. Commit #60 changes VolumeControl and the existing audio test file, and adds the volume stylesheet.

Source inspection confirms the changes described above. After publication of #60, local application HEAD and origin/main both identified 0b3c917, and the application working directory was clean.

Vincent reported publication of the three steps and satisfaction with the column-arrangement step.

This chronicle adds no new automated test execution, build, independent browser layout or keyboard assessment, CI-log inspection, hosted deployment verification or real listening result.

The Ministry posts its final notice:

**VOLUME MAY RISE. THE ARTIST MAY LEAVE. TOMORROW REMAINS AN INTENTION.**

The slider stands upright.

The remaining design work keeps its place for a future session.

---

[Previous: 039](https://github.com/VincentMardon/professional-hello-world/wiki/039-The-Administration-Finds-Its-Centre-A-Little-Time-Remains) · [Next: 041](https://github.com/VincentMardon/professional-hello-world/wiki/041-The-Artist-Returns-Playback-Receives-a-Circular-Seal) · [Home](https://github.com/VincentMardon/professional-hello-world/wiki/Home)
