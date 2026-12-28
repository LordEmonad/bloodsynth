# BS-0.06 · Native window

The studio uses AppKit through Blood declarations. Press **R**, draw a stroke and release. A colored arc tracks the pressure reported by the device. Press **R** again, then **Command-L**. Type a name, press **Return** and use **Command-S** to save a gesture. Choose another gesture and drop the saved file onto the field. Press **Return** to hear it if output is enabled or to see it move in silence. **Command-Z** swaps the loaded take with the previous user take.

The [field editor](../studio/editor.blood) leaves marked text and candidate selection with AppKit. Tab also enters and exits the name. Press Escape outside composition to abandon edits. Opening an editor or file panel releases contact and stops transport. A captured pointer continues dragging beyond the field. Resizing or losing window focus releases it. The surface updates its accessibility value with position, radius, strike count, contact state and pressure.

The startup check orders the window before painting. It verifies the initial Spiral label, an inactive text editor and delivery of the B shortcut to Compare. Failures return 12 or 13.

## Repeat the native checks

Use the [pinned toolchain](../README.md#build-the-mac-app) on a logged-in Mac desktop.

```sh
blood test studio/ --engine native
blood test studio/ --engine native --release
blood build studio.main --release -o target/studio
target/studio --smoke
target/studio --window-check
```

The [check](../studio/window_check.blood) creates an AppKit window without activating the app. It never opens audio or posts input to the desktop. Nonzero exit codes identify the failed step. These results came from a local release build on Apple silicon with Blood 0.0.23.

| Exit on failure | Native exercise | Observed result |
| --- | --- | --- |
| 1–2 | Create a 1320 × 824 point window and resize its content to 960 × 640 | Field view followed the new width on a 2× host |
| 3–6 | Read the field’s AppKit accessibility value before and after a local mouse event | Ready, zero strikes and 0% pressure changed to Contact, one strike and 75% pressure |
| 7 | Draw the field and contact at 0% and 75% pressure in native 1× and 2× bitmap contexts | The pressure arc changed 329 pixels at 960 × 640 and 1,072 at 1920 × 1280 |
| 8–9 | Drag at 25% pressure to 32 points outside the window, then release there | X reached −1, contact remained captured until release and pressure returned to zero |
| 10 | Check the window’s first responder, set marked text, try Return and R while composing, commit and transfer focus back | The editor composed ひびき and committed 響き. No recording started. Right arrow moved the target after Return |
| 11 | Use a private pasteboard, local drag sender and registered AppKit destination methods with a temporary file URL | A directory was refused, 481 points and the Unicode title survived a round trip, and a malformed replacement left the take intact |

These are local event and native drawing tests. They do not exercise a second physical display, a pressure device, Finder’s drag loop, the file panel buttons, a system input method’s candidate UI or a VoiceOver session.

## Gesture documents

[The loader](../studio/document.blood) accepts local regular files ending in `.bloodtake` and up to 2 MiB of UTF-8 JSON. The format tag is `Bloodsynth/1`. A name and 2 to 8,192 points travel together. Each point carries elapsed seconds, X, Y, contact and normalized pressure. Time starts at zero, never decreases and ends with a release within 30 seconds. Equal timestamps preserve order. Position stays in the unit disc. Pressure interpolates within a stroke and clears at release. G1 combines the incoming pressure with the Impact setting for strikes. See [Studio](../studio/README.md) for current controls.

The [drop destination](../studio/drop.blood) retains the URL until the next event-loop tick. The studio validates the file before replacing the gesture. Opening does not start playback, enable audio or change the surface. Save uses an atomic Foundation write. Use **Command-E** for a rendered WAV with the current sound settings.
