Welcome to the PyTimer wiki!
### FAQ

* Q: What is used internally for getting the time
 * A: `time.perf_counter()` is used internally, as it should have the highest resolution. `perf_counter()` only counts process time, meaning that time sleeping and time that the process is not in the CPU will not be counted. Therefore the times will be more accurate in terms of how long it actually takes your code to run, but could be less real world in some ways.