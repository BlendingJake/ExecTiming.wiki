```
from pytimer import PyTimer

timer = PyTimer()


@timer.decorator(reps=10, runs_per_rep=100)
def fib_iter(n):
    v1 = 0
    v2 = 1
    for i in range(n-1):
        t = v1 + v2
        v1 = v2
        v2 = t

    return v2

value = fib_iter(50)

timer.display_averages()
print(value)
```
```
fib_iter(50) - Decorator (100 runs_per_rep):
	Average (10 runs): 0.3368 ms


12586269025
```