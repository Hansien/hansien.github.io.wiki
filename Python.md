# Python

## Operator Overloading

``` py
__add__(self, other) # + plus
__sub__(self, other) # - minus
__mul__(self, other) # * multiply 
__truediv__(self, other) # / division
__lt__(self, other) # < less than
__gt__(self, other) # > more than
__le__(self, other) # <= less than or equal to
__ge__(self, other) # >= greater or equal to
__eq__(self, other) # == equal
__ne__(self, other) # != not equal
__getitem__(self, other) # []
__contains__(self, other) # in
__len__(self, other) # len
__str__(self, other) # str()
```

``` py
class Circle:
    __radius = 0
    def __init__(self, radius):
        self.__radius = radius

    def getRadius(self):
        return self.__radius

    # overload + operator
    def __add__(self, other):
        return Circle(self.__radius + other.__radius) 
``` 