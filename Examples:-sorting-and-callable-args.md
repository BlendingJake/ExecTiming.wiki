A neat feature within `time( )` and `time_it( )` is provided using the keyword argument `callable_args`. If set to `True`, then any argument, whether it is a keyword or positional argument, will have its value replaced if it is `callable`. Take the example below.
```
def bubble_sort(data):
    for i in range(len(data) - 1):
        for j in range(len(data) - i - 1):
            if data[j] > data[j+1]:
                data[j], data[j+1] = data[j+1], data[j]

    return data
```

If you want to time this algorithm, you would do something like:
```
PyTimer.time_it(bubble_sort, data, reps=20, runs_per_rep=1)
```
But this will use the same data for every run, what if you want to test it across random lists then you would have been out of luck, until now. Now you can do:
```
PyTimer.time_it(bubble_sort, random_data, reps=20, runs_per_rep=1, callable_args=True)
```
Where `random_data` is:

```
def random_data():
    return [random.randint(0, 1000) for _ in range(10000]
```

So, for every run of the function `bubble_sort`, `random_data` is called and its value is passed into `bubble_sort`.