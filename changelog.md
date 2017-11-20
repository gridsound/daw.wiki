#### next
* Add a way to edit the default synthesizer.

---

## 0.11.0 ([current version](https://gridsound.github.io/daw/))
* Important fix with the keyboard shortcuts.
* A *tap* button in the settings-popup to set a precise BPM.

#### 0.10.3
* Add a popup to show all the keyboard/mouse shortcuts.
* Change many keyboard shortcuts, Ctrl+Z become Alt+Z etc. to a better cross-compatibility.
* Add/fix some grid events for Mac users (scroll horizontal).
* Fix a problem after resizing the app.

#### 0.10.1
* Add a master volume slider to control the output gain tab feedback without impacting the rendering.
* Fix a rendering issue when the feedback loop is enabled.
* Remove our Gratipay link (RIP) :(
* Add a link to our [Patreon page](https://www.patreon.com/gridsound) :)

<i>Feedback on [/r/webdev](https://www.reddit.com/r/webdev/comments/7a24wg/a_workinprogress_digital_audio_workstation_in/)</i>

#### 0.9.0
* A *New* button (`Alt`+`N`) to start a new composition.
* A *Open* button (`Ctrl`+`O`) to allow loading a composition by a local file or with an URL.

#### 0.8.2
* `.json` and `.txt` files are now accepted as a `.gs` composition file.
* Fix a bug when we drop a composition file into the main sample grid.

<i>Feedback on [/r/coolgithubprojects](https://www.reddit.com/r/coolgithubprojects/comments/78qx2b/gridsound_a_workinprogress_digital_audio/)</i>

#### 0.8.1
* When we stop the cursor will be at `loopA` if present instead of `0`.
* Fixes around play/stop/loop when we change the pattern or preview a pattern.

#### 0.8.0
* The feedback loop while playing is now finally ready :)

#### 0.7.2
* `Ctrl` + `A`, select all the blocks of the selected grid.
* `Ctrl` + `D`, deselect all the selected blocks of the selected grid.
* At the launch of GridSound, the *piano roll* is now showing the middle of the keyboard.

#### 0.7.1
* Add two more octaves in the low frequencies (for the moment there are not so heardable).
* Set the float format of the WAV exportation to `32` instead of `16`.

#### 0.7.0
* Improve the switch/focus between the grids.
* Fix a bug event in the settings popup.
* Link the version number to this changelog.
