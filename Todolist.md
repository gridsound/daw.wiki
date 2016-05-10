### Todo related to the *User Interface* :

* __Samples__
- [ ] Cut a sample in two.
- [ ] Mute/unmute a sample.
- [ ] Resize a sample from the start (modify of `wsample.when` and `wsample.duration`).
- [ ] Crop a sample from the end (modify of `wsample.duration`).
- [x] Change the sample's track (move the sample vertically on the `#tracklist`).
- [x] Move a sample horizontally in its `#track` (modify of `wsample.when`).
- [x] Slip a sample, skip its beginning (modify of `wsample.offset`).
- [x] Create a new `Sample` by drag and drop a file from `#files` to the `#grid`.
* __Tracks__
- [x] Mute all the tracks except one by right clicking the toggle button.
- [x] Mute/unmute track by clicking the toggle button.
- [x] Edit the name by double clicking on it.
* __Controls__
- [ ] Click on the timeline on top to set a specific current time.
- [ ] Create and bind a pause button behind the play.
- [x] Write a timeline to see the measures on top of the `#tracklist`.
- [x] Create a time cursor to visualize the current time.
- [x] Set a specific precise BPM (e.g: 120.92) by scrolling on the numbers.
- [x] Create and bind all the tools buttons (selection, create/move, delete, mute, slip, etc.).
- [x] Create and bind the buttons play and stop to start or stop the composition.
* __Grid__
- [x] Toggle the grid magnetism (unity: `1/4 measure` or `1 pixel`).
- [x] Draw the gridlines in the background.
- [x] Zoom with `ctrl+leftClick`, unzoom with `ctrl+alt+leftClick`.
- [x] Zoom with the mouse wheel, the zoom follows the mouse position.
- [x] Move inside the grid (with `space`).
* __Structure__
- [x] Possibility to resize `#files` and `#tracknames`.
- [x] Create all the differente sections HTML (`#grid`, `#files`, `#menu`, etc.).

----------







Here is our **todolist**, if you think something is missing, you are welcome to [open an **issue**](https://github.com/GridSound/gridsound.github.io/issues).  

###### To do :
**Files**
- [ ] **Magnetic** positioning
- [ ] **Save/open compositions**.

**Controls / tools**
- [ ] **Play/stop** composition
- [ ] **Pause** composition
- [ ] Control **overall volume**
- [ ] **Shortcuts** for **tools** and **actions** available.
- [ ] **BPM** settings

**Grid**
- [ ] Composition playback **progress indicator**

**Buffers** list (audio files dropped)
- [ ] **Different display/indicator** if the **composition** use this buffer 
- [ ] **Different display/indicator** if a **sample** using this buffer is **selected**

**Samples**
- [ ] **Move** samples inside the **grid** (**drag'n drop**)
- [ ] **Crop** samples (beginning **offset** and **duration**)
- [ ] **Cut** samples
- [ ] Samples **Audio overview**
- [ ] Samples **multiple selection**

**Tracks** (every sample in the same line)
- [ ] Manage **sample groups** in the **grid**
- [ ] **Mute/unmute** one or more **tracks**

----
###### `avril. 2016` :
- [x] [**Files**]**Drag'n drop local audio** files
- [x] [**Controls / tools**]**Playback visualiser** (**composition** playback or **buffer** overview)
- [x] [**Controls / tools**]**Composition grid**
- [x] [**Grid**]**Infinite Grid**
- [x] [**Grid**]**Horizontal** and **vertical scroll**
- [x] [**Grid**]**Zoom** (and all its components)
- [x] [**Buffers**] **Audio overview**
- [x] [**Buffers**]**Stop** audio overview
- [x] [**Buffers**]**Waveformes**
- [x] [**Buffers**]**Manage** buffers **loading**
- [x] [**Buffers**]**Different display** for unloaded buffers
- [x] [**Samples**]**Positioning** samples in the **grid** (**drag'n drop**)
- [x] [**Samples**]**Remove** from the **grid** (right click)
- [x] [**Samples**]**Choose** when the sample starts in the composition
- [x] [**Samples**]**Waveform**
- [x] [**Tracks**]**Rename**