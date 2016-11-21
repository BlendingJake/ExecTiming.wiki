## Concatenation
### Code:
```
from pytimer import PyTimer

timer = PyTimer()
timer.start()

for run in range(100):
    temp = ""
    for i in range(10000):
        temp += str(i)
    timer.log()

timer.split("Concat W/ Variable")

for run in range(100):
    temp = []
    for i in range(10000):
        temp.append(str(i))
    "".join(temp)
    timer.log()

timer.split("Concat W/ List & .join")
timer.print_averages()
```
### Output
```
Concat W/ Variable:
	Average (100 runs): 0.0045 s
Concat W/ List & .join:
	Average (100 runs): 0.0035 s
```
## Fibonacci Sequence
### Code:
```
from pytimer import PyTimer


def fib_iter(n):
    v1 = 0
    v2 = 1
    for i in range(n-1):
        t = v1 + v2
        v1 = v2
        v2 = t

    return v2


def fib_recur(n):
    if n == 0:
        return 0
    elif n == 1:
        return 1
    else:
        return fib_recur(n-1) + fib_recur(n-2)

timer = PyTimer()
timer.start()

timer.evaluate(fib_iter, 100, 35)
timer.split("Fibonacci - Iterative")

timer.evaluate(fib_recur, 1, 35)
timer.split("Fibonacci - Recursive")

timer.print_averages()
```
### Output:
```
Fibonacci - Iterative:
	Average (100 runs): 0.025 ms
Fibonacci - Recursive:
	Average (1 runs): 4.821 s
```
