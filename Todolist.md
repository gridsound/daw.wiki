Here is our features and bug lists if you think something is missing you are welcome to [open an **issue**](https://github.com/GridSound/gridsound.github.io/issues) :smile:  

### Features to do :

- [ ] `#Structure` Perform a features-test at the launch of the app.
- [ ] `#Samples` Mute/unmute a sample.
- [ ] `#Samples` Play a sample by double clicking on it.
- [ ] `#Composition` The save file have to use the already dropped files IF there is no sample.
- [ ] `#Composition` Prevent closing (or pressing Back) with an unsaved composition.
- [ ] `#Grid` SquareZoom to zoom a specific area.
- [ ] `#Files` Possibility to remove files by clicking a cross.

---
### Bugs to fix :

- [ ] `webaudio-library`, avoid stopping each sample after calling `composition.loop(when, dur)`.
- [ ] On **Edge**, it's impossible to drop buffer into the grid.
- [ ] The resize doesn't work to enlarge the grid's background.
- [ ] When we *cropStart* a sample with a `when` at `0`, the sample will be enlarged by the end.

---
### Features done :

* __Samples__
- [x] Cut a sample in two.
- [x] Duplicate the selected samples by doing `ctrl+C+V`.
- [x] Delete the selected samples by pressing `Del`.
- [x] Crop a sample from the start (modify of `wsample.when/offset/duration`).
- [x] Crop a sample from the end (modify of `wsample.duration`).
- [x] Delete a sample by moving the mouse with the right click.
- [x] Change the sample's track (move the sample vertically on the `#tracklist`).
- [x] Move a sample horizontally in its `#track` (modify of `wsample.when`).
- [x] Slip a sample, skip its beginning (modify of `wsample.offset`).
- [x] Create a new `Sample` by drag and drop a file from `#files` to the `#grid`.
* __Tracks__
- [x] Mute all the tracks except one by right clicking the toggle button.
- [x] Mute/unmute track by clicking the toggle button.
- [x] Edit the name by double clicking on it.
* __Composition__
- [x] Load a composition by drag and dropping the txt file.
- [x] Save a composition in a txt file to download.
* __Controls__
- [x] Loop a specific part of the composition.
- [x] Undo/redo, stack all the actions to have the possibility to going back `ctrl+z`, `ctrl+shift+z`.
- [x] Click on the timeline on top to set a specific current time.
- [x] Create and bind a pause button behind the play.
- [x] Write a timeline to see the measures on top of the `#tracklist`.
- [x] Create a time cursor to visualize the current time.
- [x] Set a specific precise BPM (e.g: 120.92) by scrolling on the numbers.
- [x] Create and bind all the tools buttons (selection, create/move, delete, mute, slip, etc.).
- [x] Create and bind the buttons play and stop to start or stop the composition.
* __Grid__
- [x] SquareSelection to select many samples at once.
- [x] Toggle the grid magnetism (unity: `1/4 measure` or `1 pixel`).
- [x] Draw the gridlines in the background.
- [x] Zoom with `ctrl+leftClick`, unzoom with `ctrl+alt+leftClick`.
- [x] Zoom with the mouse wheel, the zoom follows the mouse position.
- [x] Create an infinite grid (infinite on the X axe).
- [x] Move inside the grid (with `space`).
* __Files (buffers)__
- [x] Play the files by left clicking on it, and stop it with right click (or press stop).
- [x] Draw a waveform in the background of the file in `#files` and move a time cursor on it.
- [x] Load an audio file by left clicking on it, after that it will be ready to be duplicate into samples.
- [x] Add new audio files in `#files` by drag and drop (the files are not loaded yet).
* __Structure__
- [x] Possibility to resize `#files` and `#tracknames`.
- [x] Create all the differente sections HTML (`#grid`, `#files`, `#menu`, etc.).

---
### Bugs fixed :

- [x] ~~The creation of a new sample isn't undoable.~~
- [x] ~~The *cut* action isn't undoable.~~
- [x] ~~A copy/paste isn't undoable.~~
- [x] ~~The composition loop isn't synchronised with the samples array~~
- [x] ~~If we drop a gsFile into the filesarea when the grid is scrolled behind, this will create a sample.~~
- [x] ~~Avoid Firefox to `alert()` after each `dropend` (eg dropping an HTML element inside the view).~~
- [x] ~~Create a favicon.~~
- [x] ~~Don't re-render the whole composition after **each** BPM adjustment.~~
- [x] ~~The *timeline* and several other elements have lost their `cursor:` property.~~
- [x] ~~Several tools (eg: cut) do not update the composition in live.~~
- [x] ~~When several files are dropped at the same time, check if one of them is a save file.~~
- [x] ~~Simplify code to use samples without taking account of their state (empty or filled with buffer).~~
