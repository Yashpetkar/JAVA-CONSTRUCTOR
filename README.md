
# ☕ Java Constructors 

## Course: Object-Oriented Programming in Java
##  Topic: Constructors in Java


---

##  Introduction

A **constructor** in Java is a special member of a class that is automatically executed when an object is created. Its main purpose is to **initialize the data members of the class**.

Constructors ensure objects start with valid and meaningful data.

---

##  Learning Objectives

After completing this lecture, students will be able to:

- Understand constructors in Java
- Explain different types of constructors
- Implement constructors in programs
- Use constructor overloading
- Differentiate between constructors and methods
- Apply constructors in real programs

---

##  What is a Constructor?

A constructor is:

- A special function of a class
- Automatically executed when an object is created
- Used to initialize object variables

### Rules of Constructor
1. Constructor name must be the same as class name.
2. Constructor has **no return type**.
3. Constructor runs automatically during object creation.
4. Constructors can take parameters.

---

##  Basic Constructor Example

```java
class Student {

    Student() {
        System.out.println("Constructor executed");
    }

    public static void main(String[] args) {
        Student s1 = new Student();
    }
}
```

### Output
```
Constructor executed
```

---

##  Types of Constructors in Java

Java commonly uses four constructor types:

1. Default Constructor
2. Parameterized Constructor
3. Copy Constructor
4. Private Constructor

---

## ✅ 1. Default Constructor

A constructor with no parameters.

If no constructor is defined, Java automatically creates one.

### Example
```java
class Student {

    Student() {
        System.out.println("Default constructor called");
    }

    public static void main(String[] args) {
        Student s = new Student();
    }
}
```

---

##  2. Parameterized Constructor

Used when user wants to initialize variables with custom values.

### Example
```java
class Student {
    String name;
    int roll;

    Student(String name, int roll) {
        this.name = name;
        this.roll = roll;
    }

    void display() {
        System.out.println(name + " - " + roll);
    }

    public static void main(String[] args) {
        Student s1 = new Student("Rahul", 101);
        s1.display();
    }
}
```

### Output
```
Rahul - 101
```

---

##  3. Copy Constructor

Copies values from another object.

Java does not provide built-in copy constructors like C++, so we manually create them.

### Example
```java
class Student {
    String name;
    int roll;

    Student(String name, int roll) {
        this.name = name;
        this.roll = roll;
    }

    Student(Student s) {
        this.name = s.name;
        this.roll = s.roll;
    }

    public static void main(String[] args) {
        Student s1 = new Student("Riya", 102);
        Student s2 = new Student(s1);

        System.out.println(s2.name + " - " + s2.roll);
    }
}
```

---

##  4. Private Constructor

A private constructor prevents object creation outside the class.

### Usage
- Singleton pattern
- Utility/helper classes
- Preventing object creation

### Example
```java
class Utility {

    private Utility() {}

    static void showMessage() {
        System.out.println("Ash called Utility method called");
    }
}

class Main {
    public static void main(String[] args) {
        Utility.showMessage();
    }
}
```

---

##  Constructor Overloading

Multiple constructors in the same class with different parameters.

### Example
```java
class Student {

    Student(String name) {
        System.out.println("Name: " + name);
    }

    Student(String name, int age) {
        System.out.println(name + " Age: " + age);
    }

    Student(int id) {
        System.out.println("ID: " + id);
    }

    public static void main(String[] args) {
        new Student("Ash");
        new Student("Ash", 20);
        new Student(101);
    }
}
```

---

##  Constructor vs Method

| Constructor | Method |
|-------------|--------|
| Same name as class | Any name |
| No return type | Has return type |
| Runs automatically | Called manually |
| Initializes object | Performs logic |

---

##  `this` Keyword

Refers to the current object.

Used when variable names are same as parameters.

Example:
```java
this.name = name;
```

---

##  Common Student Mistakes

- Writing return type in constructor
- Name not matching class name
- Confusing constructor with method
- Forgetting to initialize variables
- Not using `this` keyword correctly

---

## 🧪 Practice Exercises

### Exercise 1
Create class **Book** with:
- title
- author
- price
- parameterized constructor
- display() method

### Exercise 2
Add a copy constructor to Book class.

### Exercise 3
Create class **Employee** with overloaded constructors.

---

## 📌 Mini Quiz

1. Does constructor have return type?
2. When is constructor executed?
3. Can constructors be overloaded?
4. What is constructor overloading?
5. What does `this` keyword refer to?

---

## 📌 Assignment Task

Create a program for **Student Management System**:

Requirements:
- Student name
- Roll number
- Marks
- Parameterized constructor
- Display student details

Bonus:
- Add copy constructor.

---

## 📌 Lecture Summary

✔ Constructor initializes object data  
✔ Runs automatically during object creation  
✔ Supports overloading  
✔ Can be private  
✔ Helps maintain object integrity  

---



---

# ☕ Java OOP Concepts — Method Overloading, Array of Objects, Passing Objects, Returning Objects



---

# 📌 Introduction

In Object-Oriented Programming, objects can interact with methods and other objects in various ways. This lecture covers important Java concepts:

1. Method Overloading
2. Array of Objects
3. Passing Objects to Methods
4. Returning Objects from Methods

These concepts are essential for building real-world Java applications.

---

# 📌 1. Method Overloading

## Definition
Method Overloading allows multiple methods in the same class with the **same name but different parameter lists**.

It is an example of **compile-time polymorphism**.

---

## Rules of Method Overloading

Methods must differ in:

- Number of parameters
- Type of parameters
- Order of parameters

Changing only the return type is NOT allowed.

---

## Example Program

```java
class Calculator {

    int add(int a, int b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }

    double add(double a, double b) {
        return a + b;
    }

    public static void main(String[] args) {
        Calculator c = new Calculator();

        System.out.println(c.add(2, 3));
        System.out.println(c.add(2, 3, 4));
        System.out.println(c.add(2.5, 3.5));
    }
}
```

---

# 📌 2. Array of Objects

## Definition
An array of objects stores multiple objects of the same class.

Instead of storing primitive values, it stores object references.

---

## Example Program

```java
class Student {
    String name;
    int roll;

    Student(String name, int roll) {
        this.name = name;
        this.roll = roll;
    }

    void display() {
        System.out.println(name + " - " + roll);
    }

    public static void main(String[] args) {

        Student[] s = new Student[3];

        s[0] = new Student("Ash", 1);
        s[1] = new Student("Raj", 2);
        s[2] = new Student("Yash", 3);

        for (int i = 0; i < s.length; i++) {
            s[i].display();
        }
    }
}
```

---

## Memory Concept
```
Student[] → references → Student Objects
```

Each array element stores object references.

---

# 📌 3. Passing Objects to Methods

## Definition
An object can be passed as a parameter to another method.

Changes made inside the method affect the original object because references are passed.

---

## Example Program

```java
class Student {
    String name;
    int marks;

    Student(String name, int marks) {
        this.name = name;
        this.marks = marks;
    }

    void updateMarks(Student s) {
        s.marks += 10;
    }

    void display() {
        System.out.println(name + " - " + marks);
    }

    public static void main(String[] args) {

        Student s1 = new Student("Ash", 90);

        s1.updateMarks(s1);
        s1.display();
    }
}
```

Output:
```
Ash - 100
```

---

# 📌 4. Returning Objects from Methods

## Definition
A method can create and return an object.

This is commonly used in factory methods and object creation logic.

---

## Example Program

```java
class Student {
    String name;
    int marks;

    Student(String name, int marks) {
        this.name = name;
        this.marks = marks;
    }

    static Student createStudent() {
        Student s = new Student("Ash", 85);
        return s;
    }

    void display() {
        System.out.println(name + " - " + marks);
    }

    public static void main(String[] args) {

        Student s1 = createStudent();
        s1.display();
    }
}
```

---

# 📌 Concept Summary Table

| Concept | Purpose |
|----------|---------|
| Method Overloading | Multiple methods with same name |
| Array of Objects | Store multiple objects |
| Passing Objects | Share object data |
| Returning Objects | Create & return objects |

---

# 🧪 Practice Exercises

## Exercise 1
Create class Product and overload method `calculatePrice()`.

## Exercise 2
Create array of Employee objects and display them.

## Exercise 3
Pass Student object to method to update marks.

## Exercise 4
Return Employee object from method.

---

# 📌 Mini Quiz

1. What is method overloading?
2. Can objects be stored in arrays?
3. What happens when object is passed to method?
4. Can a method return an object?

---

# 📌 Lecture Summary

✔ Overloading improves readability  
✔ Arrays can store objects  
✔ Objects passed by reference  
✔ Methods can return objects  

---
 Problem Statement:
Create a class Message a private member of type string. Provide a constructor that takes a single string with
a default value. Provide two overloaded member functions called print( ): one that takes no arguments and
simply prints the message stored in the object, and one that takes a string argument, which it prints in addition
to the internal message. Also write  function/METHOD which will display the message by accessing private
member directly
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/aaeef1eb-1cb4-4d02-9f34-31c3f242f751" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c969a2f3-8096-41b9-9b31-def98dbd2b49" />



---



## ⭐ End of Lecture

Happy Coding & Keep Practicing Java!
````
