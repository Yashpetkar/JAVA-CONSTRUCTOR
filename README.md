
# ☕ Java Constructors — Complete Lecture README

## 📘 Course: Object-Oriented Programming in Java
## 📍 Topic: Constructors in Java


---

## 📌 Introduction

A **constructor** in Java is a special member of a class that is automatically executed when an object is created. Its main purpose is to **initialize the data members of the class**.

Constructors ensure objects start with valid and meaningful data.

---

## 🎯 Learning Objectives

After completing this lecture, students will be able to:

- Understand constructors in Java
- Explain different types of constructors
- Implement constructors in programs
- Use constructor overloading
- Differentiate between constructors and methods
- Apply constructors in real programs

---

## 📌 What is a Constructor?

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

## 📌 Basic Constructor Example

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

## 📌 Types of Constructors in Java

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

## ✅ 2. Parameterized Constructor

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

## ✅ 3. Copy Constructor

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

## ✅ 4. Private Constructor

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
        System.out.println("Utility method called");
    }
}

class Main {
    public static void main(String[] args) {
        Utility.showMessage();
    }
}
```

---

## 📌 Constructor Overloading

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
        new Student("Amit");
        new Student("Amit", 20);
        new Student(101);
    }
}
```

---

## 📌 Constructor vs Method

| Constructor | Method |
|-------------|--------|
| Same name as class | Any name |
| No return type | Has return type |
| Runs automatically | Called manually |
| Initializes object | Performs logic |

---

## 📌 `this` Keyword

Refers to the current object.

Used when variable names are same as parameters.

Example:
```java
this.name = name;
```

---

## 📌 Common Student Mistakes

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

## ⭐ End of Lecture

Happy Coding & Keep Practicing Java!
````
