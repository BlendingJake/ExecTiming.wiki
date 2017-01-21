### Using `evaluate()` with a function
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

timer.evaluate(fib_iter, 1000, reps=1, iterations=100)  # pass in value for n
timer.evaluate(gcd, 10000000, 500000, reps=1, iterations=1)  # pass in values for a and b

timer.display_averages()
timer.display_split(1)
```
### Output
```
fib_iter(1000) - Evaluate Function (1 reps):
    Average (100 runs): 0.0862 ms
gcd(10000000, 500000) - Evaluate Function (1 reps):
    Average (1 runs): 0.0514 s

gcd(10000000, 500000) - Evaluate Function (1 reps):
    0.0514 s
```