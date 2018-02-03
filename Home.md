Welcome to the PyTimer wiki!
### FAQ

* Q: What is used internally for getting the time
 * A: `time.perf_counter()` is used internally, as it should have the highest resolution. The accuracy, however, varies by operating system and hardware. Typically, it should be in the 1-10 ns range.
<br><br>
* Q: Why can't I use a decorator with a recursive function
 * A: Decorators gets called any time the function is. This is an issue with PyTimer because the decorator contains code that times the function through several iterations and reps. However, whenever the function recursively calls itself this also triggers the function to be timed through several iterations and reps. Meaning the numbers of times the function actually gets run grows exponentially. 