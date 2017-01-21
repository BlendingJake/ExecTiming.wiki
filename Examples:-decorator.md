```
from pytimer import PyTimer

timer = PyTimer()


@timer.decorator
def fib_iter(n):
    v1 = 0
    v2 = 1
    for i in range(n-1):
        t = v1 + v2
        v1 = v2
        v2 = t

    return v2

fib_iter(1000000)
timer.setup_decorator(reps=5, iterations=15)  # can be used to set rep and iteration values
fib_iter(10000)

timer.display_averages()
```
```
fib_iter(1000000) - Decorator (1 reps):
    Average (10 runs): 9.3677 s
fib_iter(10000) - Decorator (5 reps):
    Average (15 runs): 9.6577 ms
```