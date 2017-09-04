### Using `time()` with a function
```
from pytimer import PyTimer

timer = PyTimer()


def fib_iter(n):
    v1 = 0
    v2 = 1
    for i in range(n-1):
        t = v1 + v2
        v1 = v2
        v2 = t

    return v2


def gcd(a, b):
    cur_min = 1
    for i in range(1, min(a, b), 1):
        if a % i == 0 and b % i == 0:
            cur_min = i

    return cur_min

timer.time(fib_iter, 1000, reps=1, runs_per_rep=1)  # pass in value for n
timer.time(gcd, 10000000, 500000, reps=1, runs_per_rep=1)  # pass in values for a and b

timer.display_averages()
timer.display_split(1)
```
```
fib_iter(1000) - Evaluate Function (1 run_per_rep):
	Average (1 run): 0.0907 ms
gcd(10000000, 500000) - Evaluate Function (1 run_per_rep):
	Average (1 run): 0.0526 s


gcd(10000000, 500000) - Evaluate Function (1 run_per_rep):
	0.0526 s
```

### Using `evaluate()` with a string
```
from pytimer import PyTimer

timer = PyTimer(units=PyTimer.milliseconds)


timer.time("[i for i in range(100000)]")
timer.time("[i**3 for i in range(100000)]")

timer.display_averages()
```
```
'[i for i in range(100000)]' - Evaluate String (10 runs_per_rep):
	Average (10 runs): 42.217 ms
'[i**3 for i in range(100000)]' - Evaluate String (10 runs_per_rep):
	Average (10 runs): 369.4806 ms
```