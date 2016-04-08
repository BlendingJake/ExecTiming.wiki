`display...` = information will be printed to console

`format...` = information will be returned as formatted string
<br><br><br>
`average()` Average together all logged points

`averages()` Average together all logged points within each split, return list of averages

`display()` Print out all logged points

`display_last()` Print out last logged point

`display_point(pos, split=0)` Print out point at specified position within specified split

`display_split(split)` Print out entire split at specified position

`format()` Return formatted string of all logged points

`format_last()` Return formatted string of last point

`format_point(pos, split = 0)` Return formatted string of point at specified position in specified split

`format_split()` Return formatted string of all points in specified split

`get_last()` Return dictionary of last point with keys ["time", "elapsed", "message"]

`get_point(pos, split=0)` Return dictionary of specified point with keys ["time", "elapsed", "message"]

`get_split(split)` Return list of dictionaries of points with split with keys ["time", "elapsed", "message"]

`log(message="")` Set a time point, optional is to give it a message

`number_points()` Returns value of number of logged points

`reset()` Reset timer to default values

`split(message="")` Create a split, meaning all times logged from here out will be separated, optional message allowed

`start()` Start timer

`stop()` Stop timer

`total()` Get total elapsed time form start to last logged point
