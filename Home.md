Welcome to the PyTimer wiki!
### FAQ

* Q: What is used internally for getting the time
 * A: `time.perf_counter()` is used internally, as it should have the highest resolution. `perf_counter()` only counts process time, meaning that time sleeping and time that the process is not in the CPU will not be counted. Therefore the times will be more accurate in terms of how long it actually takes your code to run, but could be less real world in some ways.
<br><br>
* Q: Why can't I use a decorator with a recursive function
 * A: So the decorator has a double-nested `for` loop, one loop for `iterations` the other for `reps`. Inside of both of these loops it calls the function, but then the function calls itself recursively, which starts the whole process over again. This process does end, but the total number of functions calls would be `reps * iterations * # of recursive calls` which gets very large quickly.