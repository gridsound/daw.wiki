Here is the list of known bugs to fix, if you found another one please tell us by [opening an **issue**](https://github.com/GridSound/gridsound.github.io/issues) :smile:

### Todo :

- [ ] Create a favicon.
- [ ] The *timeline* and several other elements have lost their `cursor:` property.
- [ ] When we *cropStart* a sample with a `when` at `0`, the sample will be enlarged by the end.

---
### Done :

- [x] Severals tools (eg: cut) do not update the composition in live.
- [x] When several files are dropped at the same time, check if one of them is a save file.  
- [x] Simplify code to use samples without taking account of their state (empty or filled with buffer).
