Here is the list of known bugs to fix, if you found another one please tell us by [opening an **issue**](https://github.com/GridSound/gridsound.github.io/issues) :smile:

### To fix :

- [ ] On **Edge**, it's impossible to drop buffer into the grid.
- [ ] The resize doesn't work to enlarge the grid's background.
- [ ] When we *cropStart* a sample with a `when` at `0`, the sample will be enlarged by the end.
- [x] ~~If we drop a gsFile into the filesarea when the grid is scrolled behind, this will create a sample.~~
- [x] ~~Avoid Firefox to `alert()` after each `dropend` (eg dropping an HTML element inside the view).~~
- [x] ~~Create a favicon.~~
- [x] ~~Don't re-render the whole composition after **each** BPM adjustment.~~
- [x] ~~The *timeline* and several other elements have lost their `cursor:` property.~~
- [x] ~~Several tools (eg: cut) do not update the composition in live.~~
- [x] ~~When several files are dropped at the same time, check if one of them is a save file.~~
- [x] ~~Simplify code to use samples without taking account of their state (empty or filled with buffer).~~
