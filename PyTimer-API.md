`display_...` = information will be printed to console

<br>
* `average(i)` - Returns average of split `i`, or `None` if `i` is invalid position
* `averages()` - Returns list of averages for each split, value `None` if split empty
* `decorator()` - Used automatically when `@timer.decorator()` is used on a function and then that function is called. Times execution of that function. Look in Examples tab for some test code.
* `deviation(i)` - Returns standard deviation of split `i`, or `None` if `i` is invalid position
* `deviations()` - Returns list of standard deviations for each split, value `None` if split empty
* `display_average(i)` - Prints `average(i)` if value is not `None`
* `display_averages()` - Prints values from `averages()` if value is not `None`
* `display_split(i)` - Prints values in split `i` if `i` is valid position
* `display_splits()` - Prints out all values in all splits
* `evaluate(block, iterations, *args)` - Block can be either string of code, or function. Runs block iterations number of times executing `log()` each time. If block is function; parameters can be passed to it by passing them into `evaluate()`. Examples of the two usages of this method can be seen in the Examples tab.
* `log(message="")` - Message is optional, logs time elapsed since start, last `log()`, last `resume()`, or last `split()`. Depending on which happened most recently.
* `overall_time()` - Returns time since `start()`
* `pause()` - Allows timing to be paused until `resume()`, allowing sections of code to be skipped
* `reset()` - Clear all collected data
* `resume()` - Un-does `pause()`
* `split(message="")` - Seperated data from now on from data collected previously
* `times(i)` - Returns list of elapsed times collected of split `i`, or `None` if `i` is invalid position