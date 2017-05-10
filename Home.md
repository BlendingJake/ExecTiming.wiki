Welcome to the PyTimer wiki!
### FAQ

* Q: What is used internally for getting the time
 * A: `time.perf_counter()` is used internally, as it should have the highest resolution. The accuracy, however, varies by operating system and hardware. Typically, it should be in the 1-10 ns range.
<br><br>
* Q: Why can't I use a decorator with a recursive function
 * A: A decorator for a function gets called and passed the function it is being called on. It is then up to that decorator to call the original function. Within PyTimer's decorator, there is all the code for doing multiple iterations and reps. So if a function is recursive, then this decorator gets called each time, and therefore that timing code gets call each time. Which then calls the function multiple times to time it, and this whole thing repeats. Basically, don't use PyTimer.decorator on a recursive function.