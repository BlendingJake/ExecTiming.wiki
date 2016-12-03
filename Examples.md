## Concatenation
### Code:
```
timer = PyTimer()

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
timer.display_averages()
```
### Output
```
Concat W/ Variable:
	Average (100 runs): 0.0045 s
Concat W/ List & .join:
	Average (100 runs): 0.0035 s
```
## Function Block: Fibonacci Sequence
### Code:
```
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

timer.evaluate(fib_iter, 100, 35)
timer.split("Fibonacci - Iterative")

timer.evaluate(fib_recur, 1, 35)
timer.split("Fibonacci - Recursive")

timer.display_averages()
```
### Output:
```
Fibonacci - Iterative:
	Average (100 runs): 0.025 ms
Fibonacci - Recursive:
	Average (1 runs): 4.821 s
```
## String Block: Set Builder
### Code:
```
timer = PyTimer()

timer.evaluate("[i for i in range(100000)]", 25)
timer.split("i")

timer.evaluate("[i**3 for i in range(100000)]", 25)
timer.split("i^3")

timer.display_averages()
```
### Output:
```
i:
	Average (25 runs): 0.0045 s
i^3:
	Average (25 runs): 0.0371 s
```
##Decorator
###Code:
```
timer = PyTimer()

@timer.decorator
def fib_i():
    v1 = 0
    v2 = 1
    t = 0

    for i in range(1000000):
        t = v2
        v2 += v1
        v1 = t

fib_i()
timer.display_splits()
```
###Output:
```
Function -> fib_i:
	0.1126 s
```