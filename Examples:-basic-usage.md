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