Here is the list of bugs to fix :

- [ ] When we *cropStart* a sample with a `when` at `0`, the sample will be enlarged by the end.
- [ ] Severals tools (eg: cut) do not update the composition.
- [x] When several files are dropped at the same time, check if one of them is a save file.  
- [x] Simplify code to use samples without taking account of their state (empty or filled with buffer).
