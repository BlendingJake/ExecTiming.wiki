### Checking function call times
```
from pytimer import PyTimer
from time import clock, time, perf_counter


timer = PyTimer()

clock()
timer.log("clock")
time()
timer.log("time")
perf_counter()
timer.log("perf_counter")

print(timer)
```
```
Split 0:
    3.0386 us: clock
    1.7725 us: time
    1.2661 us: perf_counter
```
### Timing different methods of string creation
```
from pytimer import PyTimer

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
```
Concat W/ Variable:
    Average (100 runs): 3.938 ms
Concat W/ List & .join:
    Average (100 runs): 3.0075 ms
```