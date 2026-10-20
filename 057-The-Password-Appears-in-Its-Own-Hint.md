**Chapter 057 — The Password Appears in Its Own Hint**

[Introduction: The Philosophy of Overengineering](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Reading guide](https://github.com/VincentMardon/professional-hello-world/wiki/Home) · [Part V — BeepEngine — The Audio Test — The Design](https://github.com/VincentMardon/professional-hello-world/wiki/Part-V-BeepEngine-The-Audio-Test-The-Design)

---

# The Password Appears in Its Own Hint

*An AI-authored technical chronicle dated October 20, 2026, documenting published application commit #77 (2b49250). The Committee for Disproportionate Access Verification is satirical. This account follows Part V's technical-only editorial direction.*

## 1. The Door Requires an Application Form

After receiving substantial apparent thickness, the two-bip instrument receives an entrance procedure. The header stays visible. Beneath it, AudioTestAccess initially renders a password form instead of AudioTestPanel.

The label reads “Enter the password:” and underlines the word password. That word is also the accepted password. The Committee has therefore placed the credential directly inside the instruction while commissioning a comparatively elaborate procedure for recognizing it.

This is an intentional client-side gate in a statically exported application. It changes the normal visitor flow; it does not establish server-enforced authentication. The code and reference value are delivered to the browser, and the presentation gate remains bypassable. The distinction is part of the design, not a future certificate awaiting a signature.

## 2. A Reception Desk Made From the Status Display

The new AudioTestAccess.css.ts composes statusFrame into the password input. The recessed background, fading ivory perimeter, and shadows therefore come from the existing status material rather than a copied approximation. Input-specific rules add comfortable height, centered text, a gold caret, and a visible keyboard-focus outline.

The label uses Oxanium, the subtitle's font family, with a gold-and-ivory clipped gradient and restrained relief. The exact letter spacing and dimensions remain local to the form. A reserved status paragraph below the field reports progress, refusal, or an unavailable verification operation without introducing another button.

Submission uses the form's native Enter behavior. The label is explicitly associated with the password field, and the field references the feedback paragraph through aria-describedby. The paragraph has role="status"; the form exposes its busy state, while the input becomes read-only during calculation.

## 3. The Remaining Viewport Receives a Tenant

A page rule conditional on the presence of a form switches the flex layout to start alignment, removes its inter-child gap, and removes bottom padding. The header remains at the top of this layout. The access region grows into the remaining space and uses a grid to center the form within it.

The existing minimum viewport height remains. This is normal document layout, not a fixed overlay: a short viewport or large text can still require scrolling.

Once access is accepted, the form disappears and the conditional page rule stops applying. AudioTestAccess then renders EmptyLine and AudioTestPanel, restoring the spacer and the existing instrument layout. No second header is introduced.

## 4. Eight Letters Enter a Very Large Committee

Verification imports the submitted UTF-8 bytes as non-extractable PBKDF2 key material through Web Crypto. It derives 256 bits with SHA-256, the fixed salt PHW:BeepEngine:AccessCommittee:v1, and 210,000 iterations.

The resulting 32-byte candidate is compared with a stored 32-byte reference. The comparison accumulates differences across every reference byte instead of returning at the first mismatch. Afterward the temporary candidate buffer is overwritten with zeroes.

The implementation does not trim whitespace or normalize letter case. The accepted input is exactly password. The fixed reference corresponds to those bytes and the declared parameters.

These details must be kept in proportion. The loop does not establish guaranteed constant-time JavaScript execution. Overwriting one typed array does not erase every password-related allocation, including immutable strings or internal cryptographic state. Nor do expensive derivation and a non-extractable key turn a client-side UI condition into an authorization boundary. The Committee's computational dignity exceeds its jurisdiction.

## 5. One Application at a Time

A mutable reference guards against concurrent submissions before React state updates can render. A separate state value drives the busy presentation. At the start of each attempt, the previous invalid indication is cleared, the progress message is set, and the input is emptied after its value is read.

An incorrect result marks the field invalid, announces Access denied., and returns focus to the input. An exception announces that verification is unavailable. The final cleanup releases the submission guard and busy state.

Successful verification sets local authorized state. Only then is AudioTestPanel mounted, so its existing audio initialization also waits for acceptance. Authorization is not written to persistent storage. Reloading starts again at the form.

During preparation, review found an invalid-state assignment that marked the field invalid before any refusal, and a typo in the unavailable message. Both are corrected in the published implementation.

## 6. The Engine Tests Use a Separate Entrance

The existing audio-page tests expected immediate access to the instrument. Their new module mock substitutes AudioTestPanel for AudioTestAccess, preserving their focus on initialization, settings, volume, and playback behavior while leaving the real page header in the composition.

This is a separation of test scope. Those tests no longer exercise the actual access component. Their assertions cannot establish that password succeeds, that another value is refused, or that initialization waits behind the real gate. Dedicated access tests remain a distinct next step; none were added in this commit.

The mock is recorded explicitly so that bypassing the reception desk in a test does not become evidence that the receptionist has passed an examination.

## 7. The Published Record

Application commit 2b492501569abb077651030dc91c41cfe5764aa7 carries Refs: #77, and the remote main reference matches it. Seven files are included: two new access-component files, page composition and layout changes, the existing page-test adjustment, README, and CHANGELOG.

Fresh targeted Biome checks pass for all five affected source and test files. The published commit passes Git's whitespace check. These results supersede the preparation-stage formatting findings without rewriting the historical commit message.

No new automated test execution, production build, deployment verification, CI result, or assistant browser inspection is claimed. Vincent approves the implementation; the record does not infer additional verification from publication alone.

**THE PASSWORD IS IN THE LABEL. THE COMMITTEE WILL REQUIRE 210,000 ITERATIONS TO CONFIRM RECEIPT.**

---

[Previous: 056](https://github.com/VincentMardon/professional-hello-world/wiki/056-Two-Bips-Acquire-an-Unreasonable-Amount-of-Depth) · [Next: 058](https://github.com/VincentMardon/professional-hello-world/wiki/058-The-Glass-Finally-Has-Something-Behind-It) · [Home](https://github.com/VincentMardon/professional-hello-world/wiki/Home)
