# 19AI301 – Python Programming

## Ex.No: 6(A) – Polymorphism: Polymorphism with Classes

### Problem Statement
Write a Python program to demonstrate polymorphism using classes.

### Date:

### Aim:
To write a Python program to demonstrate polymorphism by defining the same method in different classes and executing it using their respective objects.

### Algorithm:

**Step 1:** Define a class named `Dog`.

**Step 2:** Create a method named `sound()` inside the `Dog` class to display "Dog barks".

**Step 3:** Define another class named `Cat`.

**Step 4:** Create the same method `sound()` inside the `Cat` class to display "Cat meows".

**Step 5:** Create objects for both classes.

**Step 6:** Call the `sound()` method using both objects.

**Step 7:** Display the output.

### Program:

```python
class Dog:
    def sound(self):
        print("Dog barks")

class Cat:
    def sound(self):
        print("Cat meows")

d = Dog()
c = Cat()

d.sound()
c.sound()
```

### Output:

```text
Dog barks
Cat meows
```

### Result:
Thus, the Python program to demonstrate polymorphism using classes was implemented and executed successfully.

---

## Ex.No: 6(B) – Operator Overloading: Operator Overloading (<)

### Problem Statement
Write a Python program to demonstrate operator overloading using the less-than (<) operator.

### Date:

### Aim:
To write a Python program to demonstrate operator overloading by defining the less-than (<) operator using the special method `__lt__()`.

### Algorithm:

**Step 1:** Define a class named `Number`.

**Step 2:** Create a constructor to initialize a number using the `self.value` variable.

**Step 3:** Define the special method `__lt__()` inside the class.

**Step 4:** Compare the values of two objects using the less-than operator.

**Step 5:** Get two numbers from the user.

**Step 6:** Create objects for both numbers.

**Step 7:** Compare the objects using the overloaded less-than operator.

**Step 8:** Display which number is smaller or whether both are equal.

### Program:

```python
class Number:
    def __init__(self, value):
        self.value = value

    def __lt__(self, other):
        return self.value < other.value

a = int(input("Enter first number: "))
b = int(input("Enter second number: "))

n1 = Number(a)
n2 = Number(b)

if n1 < n2:
    print("First number is smaller")
elif n2 < n1:
    print("Second number is smaller")
else:
    print("Both numbers are equal")
```

### Output:

```text
Enter first number: 10
Enter second number: 20
First number is smaller
```

### Result:
Thus, the Python program to demonstrate operator overloading using the less-than (<) operator was implemented and executed successfully.

---

## Ex.No: 6(C) – Abstraction: Abstract Class & Method

### Problem Statement
Write a Python program to demonstrate abstraction using an abstract class and an abstract method.

### Date:

### Aim:
To write a Python program to demonstrate abstraction by creating an abstract class with an abstract method and implementing it in a derived class.

### Algorithm:

**Step 1:** Import `ABC` and `abstractmethod` from the `abc` module.

**Step 2:** Define an abstract class named `Shape` by inheriting from `ABC`.

**Step 3:** Define an abstract method named `area()` using the `@abstractmethod` decorator.

**Step 4:** Create a derived class named `Rectangle` that inherits from `Shape`.

**Step 5:** Define a constructor to initialize the length and breadth.

**Step 6:** Implement the `area()` method in the `Rectangle` class.

**Step 7:** Get the length and breadth from the user.

**Step 8:** Create an object of the `Rectangle` class and calculate the area.

**Step 9:** Display the calculated area.

### Program:

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass

class Rectangle(Shape):
    def __init__(self, length, breadth):
        self.length = length
        self.breadth = breadth

    def area(self):
        return self.length * self.breadth

l = int(input("Enter length: "))
b = int(input("Enter breadth: "))

r = Rectangle(l, b)

print("Area of Rectangle:", r.area())
```

### Output:

```text
Enter length: 5
Enter breadth: 4
Area of Rectangle: 20
```

### Result:
Thus, the Python program to demonstrate abstraction using an abstract class and method was implemented and executed successfully.

---

## Ex.No: 6(D) – Encapsulation: Encapsulation with Private Members

### Problem Statement
Write a Python program to demonstrate encapsulation using private members.

### Date:

### Aim:
To write a Python program to demonstrate encapsulation by declaring a private data member and accessing it through public methods.

### Algorithm:

**Step 1:** Define a class named `Student`.

**Step 2:** Create a constructor to initialize the private variable `__marks`.

**Step 3:** Define a method named `set_marks()` to assign marks to the private variable.

**Step 4:** Define another method named `get_marks()` to return the private variable's value.

**Step 5:** Get the student's marks from the user.

**Step 6:** Create an object of the `Student` class.

**Step 7:** Set the marks using the `set_marks()` method.

**Step 8:** Retrieve and display the marks using the `get_marks()` method.

### Program:

```python
class Student:
    def __init__(self):
        self.__marks = 0

    def set_marks(self, marks):
        self.__marks = marks

    def get_marks(self):
        return self.__marks

s = Student()

m = int(input("Enter student marks: "))

s.set_marks(m)

print("Student Marks:", s.get_marks())
```

### Output:

```text
Enter student marks: 85
Student Marks: 85
```

### Result:
Thus, the Python program to demonstrate encapsulation using private members was implemented and executed successfully.

---

## Ex.No: 6(E) – Method Overriding: Fish and Shark Class Inheritance

### Problem Statement
Write a Python program to demonstrate method overriding using Fish and Shark class inheritance.

### Date:

### Aim:
To write a Python program to demonstrate method overriding by creating a parent class named `Fish` and a child class named `Shark` that overrides the parent class method.

### Algorithm:

**Step 1:** Define a parent class named `Fish`.

**Step 2:** Create a method named `swim()` inside the `Fish` class to display "Fish can swim".

**Step 3:** Define a child class named `Shark` that inherits from the `Fish` class.

**Step 4:** Define the same `swim()` method inside the `Shark` class.

**Step 5:** Display "Shark swims fast" inside the overridden method.

**Step 6:** Create objects for both `Fish` and `Shark` classes.

**Step 7:** Call the `swim()` method using both objects.

**Step 8:** Display the output to demonstrate method overriding.

### Program:

```python
class Fish:
    def swim(self):
        print("Fish can swim")

class Shark(Fish):
    def swim(self):
        print("Shark swims fast")

f = Fish()
s = Shark()

f.swim()
s.swim()
```

### Output:

```text
Fish can swim
Shark swims fast
```

### Result:
Thus, the Python program to demonstrate method overriding using Fish and Shark class inheritance was implemented and executed successfully.
