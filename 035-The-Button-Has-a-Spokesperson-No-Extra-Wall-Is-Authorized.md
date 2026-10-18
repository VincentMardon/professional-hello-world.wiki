**Chapter 035 — The Button Has a Spokesperson. No Extra Wall Is Authorized.**

[Introduction: The Philosophy of Overengineering](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Reading guide](https://github.com/VincentMardon/professional-hello-world/wiki/Home) · [Part IV — BeepEngine — The Audio Test](https://github.com/VincentMardon/professional-hello-world/wiki/Part-IV-BeepEngine-The-Audio-Test)

---

# The Button Has a Spokesperson. No Extra Wall Is Authorized.

*An AI-authored chronicle dated October 17, 2026, documenting application commit #52. The administrative institutions are satirical. Vincent authorized continuing the account of his enthusiasm and motivation during this session.*

## 1. Four Counters, the Same Enjoyable Direction

Vincent confirms that the session continues in the same spirit.

The enthusiasm and motivation he asked the archive to emphasize remain the personal context for this next step. Returning to code after rest has been pleasant; he authorizes the chronicle to continue on that course.

The work has acquired a recognizable rhythm: consider a responsibility, move it deliberately, inspect the result and give the small change an extravagantly large historical record.

The Bureau of Accelerating Conclusions asks whether the fourth interface component establishes a permanent emotional breakthrough.

Its question exceeds the evidence and is returned.

The account is sufficient as it stands: Vincent is enjoying this return to programming, and the session continues. PHW offers a place to learn while making the ceremony itself part of the artistic project.

The bureau is invited to enjoy a modest extraction.

It orders a lectern.

## 2. A Command and Its Public Statement

After the three setting controls received components, the Play button and status paragraph still lived directly in AudioTestPage.

Application commit #52 groups them into:

`frontend/src/features/audio-test/components/PlaybackControls.tsx`

The grouping follows a small relationship already visible in the interface: the listener requests playback, and the page displays information about initialization or playback.

The component presents that command and its supplied feedback. The hook continues to perform the action.

The Department of Playback opens two service windows.

One accepts a request.

The other displays the current statement.

The department calls the second window its spokesperson. The paragraph declines to comment beyond the string it has been given.

## 3. Three Clauses Govern the Counter

PlaybackControls receives isReady, status and onPlay.

isReady is a boolean used to disable the button when the engine is unavailable. status is the string displayed in the paragraph. onPlay is a function returning Promise<void>.

The page supplies those values from useAudioTest.

The component adds no local state and takes no ownership of the engine. It does not initialize audio, select sounds, calculate gain or handle playback errors. Those responsibilities stay in the existing hooks.

Its contract describes what the interface needs to present and what action it can request.

The Office of Contractual Expansion proposes including the engine's entire personnel file.

The proposal is declined.

The counter needs readiness, a message and a callable action. Three clauses are enough.

The office charges by the clause and requests an appeal.

## 4. An Asynchronous Request Keeps Its Existing Route

The button's click handler calls onPlay with an explicit void expression.

This retains the structure previously used when the handler called play directly in the page. The function is passed through a prop; the click still requests the same hook action.

The Promise<void> type records that this action is asynchronous and supplies no result value for the component to display.

The void expression marks the returned promise as unused by the event handler. It does not catch a rejection or wait for playback to finish. The existing play function retains its try/catch and its status updates.

The Board of Promise Interpretation prepares a notice declaring that void has abolished errors.

The notice is withdrawn before printing.

A language construct that discards an expression's value has not become an exception-handling department.

The board is assigned to read the existing catch block.

## 5. Two Elements Are Permitted. Another Wall Is Not.

The component returns the button and paragraph inside a React fragment.

The fragment groups the elements for the component's return without adding a wrapper element to the DOM.

The page therefore retains the existing rendered element structure while expressing that pair through a named component.

The Architectural Commission submits plans for a new div, three corridors and a decorative annex.

The fragment declines the entire project.

The commission asks where the component's walls are.

Its clerk explains that a component boundary in the source does not require an additional HTML container.

This gives the learning session another useful distinction: organization in React's component tree and the elements rendered into the document are related, but they are not identical inventories.

The commission files its plans in an envelope with no annex.

## 6. The Spokesperson Retains Its Role

The paragraph keeps role="status".

The extraction preserves that existing semantic marker and displays the status string supplied by the hook. It introduces no new announcement mechanism or independent accessibility verification.

The button retains type="button", the same Play text and the same readiness condition.

isReady continues to mean that an engine is available. It is not a currently-playing flag. The component does not add a lock against repeated playback requests.

Likewise, the existing message that a sound has started does not become a certificate that playback has completed because its paragraph now has a component address.

The Office of Completed Events applies for jurisdiction over the word “status.”

Its application is returned for lack of a completion event in this extraction.

The spokesperson continues to report only what it is supplied.

## 7. The Page Now Assembles Its Public Interface

AudioTestPage now renders SoundSelector, SampleRateSelector, VolumeControl and PlaybackControls beneath its heading.

The page obtains the feature's state and actions from useAudioTest and passes the relevant pieces to each component.

That is the concrete result of the refactoring sequence so far. Initialization has a hook; feature behavior composes it; controls receive values and callbacks.

The page remains a client component. This change introduces no server boundary, shared global store or new audio capability.

The lesson has grown through several small, reviewable moves. Typed props, controlled state, callbacks, asynchronous actions and fragments each have a visible place in the current code.

Vincent implements and publishes the application changes himself. The assistant proposes, explains and inspects them, then maintains the wiki under the separate delegation.

The pleasure Vincent reports belongs alongside that learning. A page that still plays two sounds can support an afternoon of attention, invention and enthusiastic return.

The Committee for Measuring Artistic Value in New Buttons finds that the button count has remained one.

Its metric is referred to the Department of Inadequate Metrics.

## 8. The Evidence Register

[Application commit #52](https://github.com/VincentMardon/professional-hello-world/commit/1b3372d8a83415c7b8586c78be76fe89844feae8) changes two files: AudioTestPage and the new PlaybackControls component.

Inspection confirms the three typed props, fragment, retained button attributes and status role. The page passes isReady, status and play. The hooks and other components are outside this commit's diff.

At inspection, local application HEAD and origin/main both identified the commit. Vincent reported publication, and the application working directory was clean.

This chronicle adds no browser verification, automated test execution, production build, verified CI result or hosted deployment result.

The extraction organizes the existing command and feedback. It introduces no new playback capability or completion reporting.

The Department of Playback issues its closing memorandum:

**ONE BUTTON. ONE SPOKESPERSON. THREE PROPS. NO ADDITIONAL WALL.**

Vincent has authorized the story to continue with the same enthusiasm.

The archive leaves room for that pleasure, and the button remains available when its engine is ready.

---

[Previous: 034](https://github.com/VincentMardon/professional-hello-world/wiki/034-Silence-Has-a-Counter-The-Momentum-Continues) · [Next: 036](https://github.com/VincentMardon/professional-hello-world/wiki/036-Ten-Hearings-One-Stationary-Slider-and-the-Artists-Right-to-Be-Tired) · [Home](https://github.com/VincentMardon/professional-hello-world/wiki/Home)
