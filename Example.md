    from PyTimer import PyTimer

    timer = PyTimer()

    # recursive fibionacci function
    def fib(num):
        if num == 0:
            return 0
        elif num == 1:
            return 1
        else:
            return fib(num - 1) + fib(num - 2)

    timer.start()
    
    for i in range(10):
        for i2 in range(10, 30):
            fib(i2)
        
        timer.log("Fib Loop " + str(i + 1))

    timer.display()
    print(timer.average())

    timer.split()

    for i in range(10):
        sum = 0
        for i2 in range(10000000):
            sum += i2

        timer.log("Sum Loop " + str(i + 1))

    timer.display()
    print(timer.averages())

    Output:
    Point, Time Since Start, Time Elapsed Between Points
    Fib Loop 1: 1.4022 s, 1.4022 s
    Fib Loop 2: 2.8436 s, 1.4414 s
    Fib Loop 3: 4.2773 s, 1.4337 s
    Fib Loop 4: 5.7986 s, 1.5213 s
    Fib Loop 5: 7.312 s, 1.5134 s
    Fib Loop 6: 8.787 s, 1.475 s
    Fib Loop 7: 10.1853 s, 1.3983 s
    Fib Loop 8: 11.6246 s, 1.4393 s
    Fib Loop 9: 13.054 s, 1.4294 s
    Fib Loop 10: 14.5118 s, 1.4578 s
    1.4512
    Point, Time Since Start, Time Elapsed Between Points
    Fib Loop 1: 1.4022 s, 1.4022 s
    Fib Loop 2: 2.8436 s, 1.4414 s
    Fib Loop 3: 4.2773 s, 1.4337 s
    Fib Loop 4: 5.7986 s, 1.5213 s
    Fib Loop 5: 7.312 s, 1.5134 s
    Fib Loop 6: 8.787 s, 1.475 s
    Fib Loop 7: 10.1853 s, 1.3983 s
    Fib Loop 8: 11.6246 s, 1.4393 s
    Fib Loop 9: 13.054 s, 1.4294 s
    Fib Loop 10: 14.5118 s, 1.4578 s
    --Split: --
    Sum Loop 1: 3.0442 s, 3.0442 s
    Sum Loop 2: 6.0035 s, 2.9593 s
    Sum Loop 3: 9.0919 s, 3.0884 s
    Sum Loop 4: 12.1675 s, 3.0756 s
    Sum Loop 5: 15.1982 s, 3.0307 s
    Sum Loop 6: 18.1877 s, 2.9895 s
    Sum Loop 7: 21.0813 s, 2.8936 s
    Sum Loop 8: 24.1079 s, 3.0266 s
    Sum Loop 9: 27.0479 s, 2.94 s
    Sum Loop 10: 30.0154 s, 2.9675 s

    [1.4512, 3.0015]