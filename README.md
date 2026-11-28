
# Core Java Interview Questions & Answers

> Core Java interview preparation for freshers — OOP, Collections Framework, Java fundamentals and coding programs.

---

# Part 1: OOP (Object-Oriented Programming)

## 1. What is OOP? What are the four pillars of OOP?

**Answer:**

OOP stands for **Object-Oriented Programming**. It is a programming approach based on classes and objects. Objects contain data (fields) and methods (behaviour).

- OOP helps build scalable, reusable and maintainable applications.
- It provides a clear structure for programs.
- It follows the DRY (Don't Repeat Yourself) principle.
- It makes code easier to maintain, modify, test and debug.
- It supports code reusability and modularity.

### Four Pillars of OOP

| Pillar | Description |
|---|---|
| **Encapsulation** | Hiding internal data using private fields and providing access through public getters and setters. |
| **Inheritance** | Allowing a child class to reuse properties and methods of a parent class using `extends`. |
| **Polymorphism** | Allowing the same method or interface to behave differently through overloading and overriding. |
| **Abstraction** | Hiding implementation details and exposing only essential functionality using abstract classes and interfaces. |

---

## 2. What is the difference between a class and an object?

**Answer:**

A class is a blueprint or template used to create objects. An object is an instance of a class that has state and behaviour.

| Class | Object |
|---|---|
| A class is a blueprint for creating objects. | An object is an instance of a class. |
| It defines variables and methods. | It uses the variables and methods defined in the class. |
| It is a logical structure. | It is a real runtime entity. |
| It does not occupy memory for instance variables until an object is created. | It occupies memory when created. |
| Example: `Student` | Example: `new Student()` |

### Example

```java
class Student {
    String name;
    int age;

    void display() {
        System.out.println(name + " " + age);
    }
}

public class Main {
    public static void main(String[] args) {
        Student s1 = new Student();
        s1.name = "Amit";
        s1.age = 21;

        s1.display();
    }
}
```

**Here:** `Student` is a class and `s1` is a reference to the object created using `new Student()`.

---

## 3. What is encapsulation? How do you achieve it in Java?

**Answer:**

Encapsulation is the process of wrapping data and methods together into a single unit and restricting direct access to the data.

In Java, encapsulation is achieved by:

- Declaring variables as `private`.
- Providing public getter and setter methods.
- Validating data before updating it when necessary.

### Example

```java
class Student {
    private int age;

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        if (age > 0) {
            this.age = age;
        }
    }
}
```

**Benefits:**

- Protects data from direct access.
- Provides controlled access.
- Improves security and maintainability.
- Allows validation of data.

---

## 4. What is inheritance? What are its types?

**Answer:**

Inheritance is a mechanism in Java in which one class acquires the properties and methods of another class using the `extends` keyword.

The class that is inherited is called the **parent class** or **superclass**, and the class that inherits is called the **child class** or **subclass**.

### Example

```java
class Animal {
    void eat() {
        System.out.println("Animal eats");
    }
}

class Dog extends Animal {
    void bark() {
        System.out.println("Dog barks");
    }
}

public class Main {
    public static void main(String[] args) {
        Dog d = new Dog();
        d.eat();
        d.bark();
    }
}
```

### Types of inheritance

| Type | Description |
|---|---|
| **Single** | One child inherits from one parent. |
| **Multilevel** | A class inherits from a class that itself inherits from another class. |
| **Hierarchical** | Multiple child classes inherit from the same parent class. |
| **Multiple** | One class inherits from multiple parent classes. Java does not support multiple inheritance through classes. |
| **Hybrid** | Combination of different inheritance types. It can be implemented in Java using interfaces. |

---

## 5. What is polymorphism? What are its types?

**Answer:**

Polymorphism means **many forms**. In Java, polymorphism allows the same method name or reference to behave differently depending on the situation.

### Types of polymorphism

| Compile-Time Polymorphism | Runtime Polymorphism |
|---|---|
| Achieved through method overloading. | Achieved through method overriding. |
| Method selection happens at compile time. | Method selection happens at runtime. |
| Same method name with different parameter lists. | Subclass provides its own implementation of an inherited method. |
| Inheritance is not required. | Inheritance is required. |

### Example: Runtime polymorphism

```java
class Animal {
    void sound() {
        System.out.println("Animal makes sound");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Dog barks");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal a = new Dog();
        a.sound();
    }
}
```

**Output:**

```text
Dog barks
```

---

## 6. What is the difference between method overloading and method overriding?

**Answer:**

| Method Overloading | Method Overriding |
|---|---|
| Same method name with different parameter lists. | Child class provides a new implementation of an inherited method. |
| Usually occurs within the same class. | Occurs between parent and child classes. |
| Inheritance is not required. | Inheritance is required. |
| Compile-time polymorphism. | Runtime polymorphism. |
| Parameters must differ in number, type or order. | Method signature must match, subject to overriding rules. |
| Return type alone cannot distinguish overloaded methods. | A compatible return type is required; a covariant return type is allowed. |

### Example: Overloading

```java
class Calculator {
    int add(int a, int b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }
}
```

### Example: Overriding

```java
class Parent {
    void show() {
        System.out.println("Parent");
    }
}

class Child extends Parent {
    @Override
    void show() {
        System.out.println("Child");
    }
}
```

---

## 7. What is abstraction? How do you achieve abstraction in Java?

**Answer:**

Abstraction is the process of hiding implementation details and showing only the essential functionality to the user.

In Java, abstraction is achieved using:

1. Abstract classes.
2. Interfaces.

### Example

```java
abstract class Vehicle {
    abstract void start();

    void stop() {
        System.out.println("Vehicle stopped");
    }
}

class Car extends Vehicle {
    @Override
    void start() {
        System.out.println("Car starts");
    }
}

public class Main {
    public static void main(String[] args) {
        Vehicle v = new Car();
        v.start();
        v.stop();
    }
}
```

**Benefits:**

- Hides unnecessary implementation details.
- Reduces complexity.
- Improves code structure.
- Supports flexibility and maintainability.

---

## 8. What is the difference between an abstract class and an interface?

**Answer:**

| Abstract Class | Interface |
|---|---|
| Declared using the `abstract` keyword. | Declared using the `interface` keyword. |
| Can have abstract and concrete methods. | Can have abstract, default, static and private methods (depending on Java version and rules). |
| Can have instance variables and other fields. | Fields are implicitly `public static final`. |
| Can have constructors. | Cannot have constructors. |
| A class can extend only one class. | A class can implement multiple interfaces. |
| Can have methods with different access modifiers. | Abstract interface methods are implicitly public; other interface methods have their own rules. |
| Used when related classes share state or common implementation. | Used to define a contract or capability. |

### Example

```java
abstract class Animal {
    abstract void sound();

    void eat() {
        System.out.println("Eating");
    }
}

interface Flyable {
    void fly();
}

class Bird extends Animal implements Flyable {
    @Override
    void sound() {
        System.out.println("Bird chirps");
    }

    @Override
    public void fly() {
        System.out.println("Bird flies");
    }
}
```

---

## 9. Why does Java not support multiple inheritance through classes?

**Answer:**

Java does not support multiple inheritance through classes because it can create ambiguity when two parent classes have the same method.

This problem is known as the **Diamond Problem**.

### Example of the problem

Suppose class A and class B both have a `show()` method. If class C inherits from both A and B, Java would not know which `show()` method to execute.

Java avoids this ambiguity by allowing a class to extend only one class.

However, Java supports implementing multiple interfaces.

```java
interface A {
    void show();
}

interface B {
    void display();
}

class C implements A, B {
    public void show() {
        System.out.println("Show");
    }

    public void display() {
        System.out.println("Display");
    }
}
```

---

## 10. What is the difference between `this` and `super`?

**Answer:**

| `this` | `super` |
|---|---|
| Refers to the current object. | Refers to the immediate parent class part of the current object. |
| Used to access current class variables and methods. | Used to access parent class variables and methods. |
| Used to call another constructor of the same class using `this()`. | Used to call a parent class constructor using `super()`. |
| Helps distinguish instance variables from local variables or parameters. | Helps access overridden methods or hidden fields from the parent class. |

### Example

```java
class Parent {
    int x = 10;

    void display() {
        System.out.println("Parent");
    }
}

class Child extends Parent {
    int x = 20;

    void show() {
        System.out.println(this.x);
        System.out.println(super.x);
        super.display();
    }
}
```

**Output:**

```text
20
10
Parent
```

---

## 11. What is a constructor? What are its types?

**Answer:**

A constructor is a special member of a class used to initialize objects. It has the same name as the class and does not have a return type.

### Types of constructors

| Type | Description |
|---|---|
| **Default constructor** | Automatically provided by Java if no constructor is declared in the class. |
| **No-argument constructor** | A constructor explicitly written without parameters. |
| **Parameterized constructor** | A constructor that accepts parameters to initialize an object. |

### Example

```java
class Student {
    String name;

    Student() {
        name = "Unknown";
    }

    Student(String name) {
        this.name = name;
    }

    void display() {
        System.out.println(name);
    }
}

public class Main {
    public static void main(String[] args) {
        Student s1 = new Student();
        Student s2 = new Student("Rahul");

        s1.display();
        s2.display();
    }
}
```

**Note:** Java provides a default constructor only when the class declares no constructor. A no-argument constructor can be written explicitly.

---

## 12. What is the difference between a constructor and a method?

**Answer:**

| Constructor | Method |
|---|---|
| Used to initialize objects. | Used to perform operations or define behaviour. |
| Name must be the same as the class name. | Can have any valid method name. |
| Has no return type. | Must declare a return type, including `void`. |
| Called during object creation or constructor chaining. | Called explicitly or through other program execution mechanisms. |
| Cannot be overridden. | Can be overridden when applicable. |
| Can be overloaded. | Can be overloaded and overridden when applicable. |

---

## 13. What are access modifiers in Java?

**Answer:**

Access modifiers control the visibility and accessibility of classes, methods, constructors and variables.

### Types of access modifiers

| Modifier | Same Class | Same Package | Subclass (Other Package) | Other Package |
|---|---|---|---|---|
| `private` | Yes | No | No | No |
| Default (no modifier) | Yes | Yes | No | No |
| `protected` | Yes | Yes | Yes, subject to subclass access rules | No, except subclass access rules |
| `public` | Yes | Yes | Yes | Yes |

### Example

```java
class Student {
    private int age;
    public String name;
    protected String city;
    int marks; // default access
}
```

- `private`: Accessible only within the declaring class.
- Default: Accessible within the same package.
- `protected`: Accessible within the same package and through subclass access rules outside the package.
- `public`: Accessible wherever the declaring type or member is accessible.

---

## 14. Can we overload a constructor?

**Answer:**

Yes, constructors can be overloaded in Java.

Constructor overloading means creating multiple constructors in the same class with different parameter lists.

### Example

```java
class Student {
    String name;
    int age;

    Student() {
        name = "Unknown";
        age = 0;
    }

    Student(String name) {
        this.name = name;
    }

    Student(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
```

**Benefits:**

- Allows objects to be initialized in different ways.
- Provides flexibility.
- Improves readability.

---

## 15. Can we override static, private and final methods?

**Answer:**

| Method Type | Can It Be Overridden? | Explanation |
|---|---|---|
| `static` | No | Static methods are associated with the class. They can be hidden, not overridden. |
| `private` | No | Private methods are not inherited as accessible methods for overriding. |
| `final` | No | Final methods cannot be overridden. |

### Example

```java
class Parent {
    static void show() {
        System.out.println("Parent static");
    }

    private void display() {
        System.out.println("Parent private");
    }

    final void print() {
        System.out.println("Parent final");
    }
}

class Child extends Parent {
    static void show() {
        System.out.println("Child static");
    }

    // display() is not an override
    // print() cannot be overridden
}
```

**Note:** A static method in a subclass with the same signature hides the parent static method.

---

# Part 2: Java Collections Framework

## 16. What is the Collection Framework in Java?

**Answer:**

The Java Collection Framework is a set of classes and interfaces used to store, manage and manipulate groups of objects.

It provides ready-made data structures and algorithms, reducing the need to write data storage logic from scratch.

### Main interfaces

| Interface | Description |
|---|---|
| `List` | Stores elements in order and allows duplicates. |
| `Set` | Stores unique elements. |
| `Queue` | Stores elements for processing, often in FIFO order. |
| `Deque` | Supports insertion and removal at both ends. |
| `Map` | Stores key-value pairs with unique keys; it is not a subtype of `Collection`. |

### Common implementations

- ArrayList
- LinkedList
- HashSet
- LinkedHashSet
- TreeSet
- PriorityQueue
- HashMap
- LinkedHashMap
- TreeMap

---

## 17. What is the difference between Collection and Collections?

**Answer:**

| Collection | Collections |
|---|---|
| `Collection` is an interface. | `Collections` is a utility class. |
| It is the root interface of the collection hierarchy for List, Set and Queue. | It provides static utility methods for working with collections. |
| Used to represent a group of objects. | Used to perform operations such as sorting and searching. |
| Implemented by classes such as ArrayList and HashSet. | Provides methods such as `sort()`, `reverse()` and `shuffle()`. |

### Example

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        List<Integer> numbers =
                new ArrayList<>(Arrays.asList(30, 10, 20));

        Collections.sort(numbers);

        System.out.println(numbers);
    }
}
```

**Output:**

```text
[10, 20, 30]
```

---

## 18. What is the difference between List, Set and Map?

**Answer:**

| List | Set | Map |
|---|---|---|
| Stores elements in a sequence. | Stores unique elements. | Stores key-value pairs. |
| Allows duplicates. | Does not allow duplicates. | Keys must be unique. |
| Supports index-based access. | Does not generally support index-based access. | Accesses values using keys. |
| Examples: ArrayList, LinkedList. | Examples: HashSet, TreeSet. | Examples: HashMap, TreeMap. |
| Implements `Collection`. | Implements `Collection`. | Does not extend `Collection`. |

---

## 19. What is the difference between ArrayList and LinkedList?

**Answer:**

| ArrayList | LinkedList |
|---|---|
| Uses a resizable array internally. | Uses a doubly linked list internally. |
| Fast indexed access. | Indexed access requires traversal. |
| Insertion or deletion in the middle may require shifting elements. | Insertion or deletion at a known node is efficient, but locating the node may require traversal. |
| Generally more efficient for reading and accessing elements by index. | Can be useful for operations at the ends of the list. |
| Usually uses less memory per element than LinkedList. | Uses additional memory for node links. |

### Example

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        ArrayList<String> list1 = new ArrayList<>();
        LinkedList<String> list2 = new LinkedList<>();

        list1.add("Java");
        list2.add("Python");

        System.out.println(list1);
        System.out.println(list2);
    }
}
```

---

## 20. What is the difference between ArrayList and Vector?

**Answer:**

| ArrayList | Vector |
|---|---|
| Not synchronized by default. | Its main methods are synchronized. |
| Generally faster in single-threaded use. | Synchronization may add overhead. |
| Grows as needed. | Also grows as needed, traditionally with a larger growth strategy. |
| Commonly used in modern Java applications. | Legacy class, less commonly preferred. |
| Not thread-safe by default. | Individual synchronized methods provide synchronization, but compound operations may still need additional coordination. |

---

## 21. What is the difference between HashSet, LinkedHashSet and TreeSet?

**Answer:**

| HashSet | LinkedHashSet | TreeSet |
|---|---|---|
| Stores unique elements. | Stores unique elements. | Stores unique elements. |
| Does not guarantee iteration order. | Maintains insertion order. | Maintains sorted order. |
| Uses hashing. | Uses hashing and linked structure to maintain order. | Uses a tree-based structure. |
| Usually offers average O(1) add, remove and contains. | Usually offers average O(1) add, remove and contains. | Offers O(log n) add, remove and contains. |
| Allows one null element. | Allows one null element. | Generally does not accept null with natural ordering. |

### Example

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Set<Integer> set = new HashSet<>();

        set.add(30);
        set.add(10);
        set.add(20);
        set.add(10);

        System.out.println(set);
    }
}
```

**Note:** HashSet does not guarantee output order, and duplicate values are ignored.

---

## 22. How does HashSet prevent duplicate elements?

**Answer:**

HashSet uses `hashCode()` and `equals()` methods to identify duplicate elements.

1. When an element is added, HashSet calculates its hash code.
2. The hash code helps locate the appropriate bucket.
3. If other elements exist in that bucket, HashSet checks equality using `equals()`.
4. If an equal element already exists, the new element is not added.
5. Otherwise, the element is added.

### Example

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Set<Integer> set = new HashSet<>();

        set.add(10);
        set.add(20);
        set.add(10);

        System.out.println(set);
    }
}
```

**Output:**

```text
[10, 20]
```

---

## 23. How does HashMap work internally?

**Answer:**

HashMap stores data in key-value pairs. It uses hashing to locate where entries should be stored.

### Working of HashMap

1. When we call `put(key, value)`, HashMap calculates a hash based on the key's `hashCode()`.
2. The hash is used to determine the bucket index.
3. If the bucket is empty, the entry is stored there.
4. If the bucket already contains entries, HashMap handles the collision by comparing keys using `equals()`.
5. If an existing key matches, its value is updated.
6. If the key is different, the new entry is stored in the bucket.
7. In modern Java implementations, collision-heavy buckets may become tree-based under certain conditions.
8. When the map exceeds its capacity-related threshold, it may resize.

### Example

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        HashMap<Integer, String> map = new HashMap<>();

        map.put(1, "Java");
        map.put(2, "Python");
        map.put(1, "Spring");

        System.out.println(map);
    }
}
```

**Output:**

```text
{1=Spring, 2=Python}
```

**Important points:**

- HashMap stores key-value pairs.
- Keys are unique.
- It allows one null key and multiple null values.
- It is not synchronized by default.
- It uses `hashCode()` and `equals()` for key lookup.
- Average lookup and insertion are O(1) under good hashing conditions.

---

## 24. What is the difference between HashMap, LinkedHashMap and TreeMap?

**Answer:**

| HashMap | LinkedHashMap | TreeMap |
|---|---|---|
| Does not guarantee iteration order. | Maintains insertion order by default. | Maintains sorted key order. |
| Uses hashing. | Uses hashing and linked structure. | Uses a tree-based structure. |
| Average O(1) operations. | Average O(1) operations. | O(log n) operations. |
| Allows one null key. | Allows one null key. | Generally does not allow null keys with natural ordering. |
| Best when order is not important. | Best when insertion order matters. | Best when sorted keys are required. |

---

## 25. What is the difference between HashMap and Hashtable?

**Answer:**

| HashMap | Hashtable |
|---|---|
| Not synchronized by default. | Its main methods are synchronized. |
| Allows one null key and multiple null values. | Does not allow null keys or null values. |
| Generally faster in single-threaded use. | Synchronization may add overhead. |
| Modern and commonly used. | Legacy class. |
| Not thread-safe by default. | Individual synchronized methods provide synchronization, but compound operations may still need additional coordination. |

---

## 26. What is the difference between Comparable and Comparator?

**Answer:**

| Comparable | Comparator |
|---|---|
| Found in `java.lang`. | Found in `java.util`. |
| Uses `compareTo()`. | Uses `compare()`. |
| Defines natural ordering. | Defines custom ordering. |
| Implemented inside the class being compared. | Can be defined outside the class being compared. |
| Usually defines one natural order. | Supports multiple sorting rules. |

### Example: Comparable

```java
import java.util.*;

class Student implements Comparable<Student> {
    int age;

    Student(int age) {
        this.age = age;
    }

    @Override
    public int compareTo(Student other) {
        return Integer.compare(this.age, other.age);
    }
}

public class Main {
    public static void main(String[] args) {
        List<Student> students = new ArrayList<>();

        students.add(new Student(22));
        students.add(new Student(18));
        students.add(new Student(20));

        Collections.sort(students);

        for (Student s : students) {
            System.out.println(s.age);
        }
    }
}
```

### Example: Comparator

```java
import java.util.*;

class Student {
    int age;

    Student(int age) {
        this.age = age;
    }
}

public class Main {
    public static void main(String[] args) {
        List<Student> students = new ArrayList<>();

        students.add(new Student(22));
        students.add(new Student(18));
        students.add(new Student(20));

        students.sort((a, b) -> Integer.compare(a.age, b.age));

        for (Student s : students) {
            System.out.println(s.age);
        }
    }
}
```

---

## 27. What is an Iterator?

**Answer:**

Iterator is an interface used to traverse elements of a collection one by one.

It provides methods such as:

- `hasNext()` – checks whether another element exists.
- `next()` – returns the next element.
- `remove()` – removes the last element returned by the iterator, if supported.

### Example

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>();

        list.add("Java");
        list.add("Python");
        list.add("C++");

        Iterator<String> it = list.iterator();

        while (it.hasNext()) {
            System.out.println(it.next());
        }
    }
}
```

---

## 28. What is the difference between Iterator and ListIterator?

**Answer:**

| Iterator | ListIterator |
|---|---|
| Can be used with many collection types. | Can be used with List implementations. |
| Traverses forward. | Traverses forward and backward. |
| Provides `hasNext()` and `next()`. | Provides `hasNext()`, `next()`, `hasPrevious()` and `previous()`. |
| Can remove elements, if supported. | Can remove, replace and insert elements, if supported. |
| Does not provide index information. | Provides `nextIndex()` and `previousIndex()`. |

---

## 29. Can HashMap store null keys and null values?

**Answer:**

Yes, HashMap allows:

- One null key.
- Multiple null values.

### Example

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        HashMap<String, String> map = new HashMap<>();

        map.put(null, "Java");
        map.put("A", null);
        map.put("B", null);

        System.out.println(map);
    }
}
```

**Note:** Hashtable does not allow null keys or null values.

---

## 30. What is the difference between equals() and hashCode()?

**Answer:**

| `equals()` | `hashCode()` |
|---|---|
| Used to compare objects for logical equality. | Returns an integer hash value for an object. |
| Defined in the Object class. | Defined in the Object class. |
| Can be overridden to compare object contents. | Can be overridden to generate a hash value based on object contents. |
| Returns a boolean. | Returns an int. |
| Helps determine whether two objects are logically equal. | Helps hash-based collections locate objects efficiently. |

### Important rule

- If two objects are equal according to `equals()`, they must have the same `hashCode()`.
- Two objects with the same hash code are not necessarily equal.
- When overriding `equals()`, you should also override `hashCode()`.

---

# Part 3: Core Java Fundamentals

## 31. What are the features of Java?

**Answer:**

Java has the following important features:

| Feature | Description |
|---|---|
| **Simple** | Java has a relatively easy syntax and removes many complex features of C++. |
| **Object-Oriented** | Java supports classes, objects, inheritance, encapsulation, abstraction and polymorphism. |
| **Platform-Independent** | Java bytecode can run on different platforms with a compatible JVM. |
| **Secure** | Java includes security mechanisms such as bytecode verification and controlled access. |
| **Robust** | Exception handling, type checking and memory management help make programs reliable. |
| **Multithreaded** | Java supports concurrent execution using threads and concurrency APIs. |
| **Portable** | Java programs can be moved between compatible environments. |
| **High Performance** | JIT compilation improves execution performance. |
| **Distributed** | Java supports networking and distributed application development. |
| **Dynamic** | Java supports runtime class loading and other dynamic capabilities. |

---

## 32. What is the difference between JDK, JRE and JVM?

**Answer:**

| JVM | JRE | JDK |
|---|---|---|
| Java Virtual Machine. | Java Runtime Environment. | Java Development Kit. |
| Executes Java bytecode. | Provides the runtime environment to run Java applications. | Provides tools to develop and run Java applications. |
| Responsible for execution and runtime services. | Includes the JVM and runtime libraries/components. | Includes development tools such as the compiler and runtime components. |
| Part of the runtime environment. | Historically a separate runtime package. | Used by Java developers. |

### Simple relationship

- **JVM:** Executes bytecode.
- **JRE:** Runtime components to run Java applications (in traditional Java packaging).
- **JDK:** Development tools and runtime components.

**Note:** Modern Java distributions often provide the JDK rather than a separately packaged JRE.

---

## 33. Why is Java platform-independent?

**Answer:**

Java is platform-independent because Java source code is compiled into bytecode instead of directly into machine code for one specific operating system.

The bytecode can run on any operating system that has a compatible Java Virtual Machine (JVM).

### Process

```text
Java Source Code (.java)
          |
          v
      Compiler
          |
          v
    Bytecode (.class)
          |
          v
         JVM
          |
          v
  Operating System
```

**Example:** The same compiled Java program can run on Windows, Linux or macOS with a compatible JVM.

---

## 34. What is the difference between primitive and non-primitive data types?

**Answer:**

| Primitive Data Types | Non-Primitive Data Types |
|---|---|
| Built-in types provided by Java. | Types such as classes, arrays, interfaces and enums. |
| Store primitive values. | Variables generally store references to objects or arrays. |
| Have fixed defined sizes for their values. | Size depends on the type and runtime representation. |
| Examples: `int`, `char`, `boolean`, `double`. | Examples: `String`, arrays, objects. |
| Primitive types are not objects. | Objects can have fields and methods. |

### Primitive types in Java

| Type | Example |
|---|---|
| `byte` | `byte b = 10;` |
| `short` | `short s = 100;` |
| `int` | `int n = 1000;` |
| `long` | `long l = 100000L;` |
| `float` | `float f = 10.5f;` |
| `double` | `double d = 20.5;` |
| `char` | `char c = 'A';` |
| `boolean` | `boolean flag = true;` |

---

## 35. What is the difference between == and equals()?

**Answer:**

| `==` | `equals()` |
|---|---|
| For primitive types, compares values. | For objects, compares logical equality if implemented accordingly. |
| For reference types, compares whether references identify the same object. | Defined in Object and can be overridden to compare contents. |
| Cannot be overridden. | Can be overridden. |
| Works with primitives and references. | Used with objects. |

### Example

```java
public class Main {
    public static void main(String[] args) {
        String s1 = new String("Java");
        String s2 = new String("Java");

        System.out.println(s1 == s2);
        System.out.println(s1.equals(s2));
    }
}
```

**Output:**

```text
false
true
```

---

## 36. What is the difference between final, finally and finalize()?

**Answer:**

| `final` | `finally` | `finalize()` |
|---|---|---|
| Keyword. | Block used in exception handling. | Method historically associated with garbage collection. |
| Used with variables, methods and classes. | Usually executes after try/catch flow, whether or not an exception occurs, unless execution is interrupted. | Was intended for cleanup before an object was reclaimed. |
| Final variable cannot be reassigned. | Used for cleanup operations such as closing resources (though try-with-resources is preferred). | Deprecated and unreliable; should not be used. |
| Final method cannot be overridden. | Can be used with try/catch. | Not guaranteed to run. |
| Final class cannot be subclassed. | Not a keyword for inheritance. | Deprecated since Java 9. |

### Example: final

```java
final int x = 10;
// x = 20; // Compilation error
```

### Example: finally

```java
public class Main {
    public static void main(String[] args) {
        try {
            System.out.println("Try block");
        } finally {
            System.out.println("Finally block");
        }
    }
}
```

**Note:** Prefer try-with-resources for resource management. `finalize()` is deprecated and should not be used for cleanup.

---

## 37. What is the difference between String, StringBuilder and StringBuffer?

**Answer:**

| String | StringBuilder | StringBuffer |
|---|---|---|
| Immutable. | Mutable. | Mutable. |
| Cannot be modified after creation. | Can be modified. | Can be modified. |
| String modifications may create new objects. | Modifications usually operate on the same builder. | Modifications usually operate on the same buffer. |
| Suitable for fixed or infrequently changed text. | Generally faster for string modifications in single-threaded use. | Synchronized methods provide thread-safe operations on the buffer. |
| String concatenation is convenient. | Not synchronized by default. | May have synchronization overhead. |

### Example

```java
public class Main {
    public static void main(String[] args) {
        StringBuilder sb = new StringBuilder("Java");
        sb.append(" Programming");

        System.out.println(sb);
    }
}
```

---

## 38. What is the difference between stack and heap memory?

**Answer:**

| Stack Memory | Heap Memory |
|---|---|
| Used for method frames, local variables and related execution data. | Used for objects and arrays. |
| Each thread has its own stack. | Heap is shared among threads. |
| Method frames are pushed and popped during execution. | Objects are allocated in the heap and managed by the garbage collector. |
| Stack memory is generally fast to manage. | Heap is used for dynamic object allocation. |
| Stack overflow may occur if stack usage becomes excessive. | Out-of-memory errors may occur if heap capacity is exhausted. |

### Example

```java
class Student {
    int age;
}

public class Main {
    public static void main(String[] args) {
        int number = 10;
        Student s = new Student();
    }
}
```

- `number` is a local primitive variable in the method frame.
- `s` is a reference variable in the method frame.
- The Student object is allocated on the heap.

---

## 39. What is exception handling? Explain checked and unchecked exceptions.

**Answer:**

Exception handling is a mechanism used to handle runtime problems so that a program can manage errors and continue or terminate gracefully.

Java uses:

- `try`
- `catch`
- `finally`
- `throw`
- `throws`

### Types of exceptions

| Checked Exceptions | Unchecked Exceptions |
|---|---|
| Checked by the compiler. | Not checked by the compiler. |
| Must be caught or declared using `throws` in applicable cases. | Catching or declaring them is not required. |
| Examples: `IOException`, `SQLException`. | Examples: `NullPointerException`, `ArithmeticException`, `ArrayIndexOutOfBoundsException`. |
| Often represent situations a program may need to recover from. | Often involve programming errors or invalid operations. |

### Example

```java
public class Main {
    public static void main(String[] args) {
        try {
            int result = 10 / 0;
        } catch (ArithmeticException e) {
            System.out.println("Cannot divide by zero");
        }
    }
}
```

---

## 40. What is the difference between throw and throws?

**Answer:**

| `throw` | `throws` |
|---|---|
| Used to explicitly throw an exception. | Used in a method declaration to indicate exceptions that may be thrown. |
| Used inside a method or block. | Used in the method signature. |
| Throws one exception object at a time in a statement. | Can declare multiple exception types separated by commas. |
| Followed by an exception object. | Followed by exception class names. |

### Example: throw

```java
public class Main {
    static void checkAge(int age) {
        if (age < 18) {
            throw new IllegalArgumentException("Not eligible");
        }
    }
}
```

### Example: throws

```java
import java.io.*;

class Main {
    static void readFile() throws IOException {
        FileReader reader = new FileReader("data.txt");
        reader.close();
    }
}
```

---

# Part 4: Java Coding Questions

## 1. Reverse a String

**Question:** Write a Java program to reverse a string.

### Code

```java
public class Main {
    public static void main(String[] args) {
        String str = "Java";
        String reverse = "";

        for (int i = str.length() - 1; i >= 0; i--) {
            reverse += str.charAt(i);
        }

        System.out.println("Reverse: " + reverse);
    }
}
```

**Output:**

```text
Reverse: avaJ
```

**Logic:**

- Start from the last character.
- Move backwards.
- Append each character to the reverse string.

---

## 2. Check Palindrome String

**Question:** Write a Java program to check whether a string is a palindrome.

### Code

```java
public class Main {
    public static void main(String[] args) {
        String str = "madam";
        String reverse = "";

        for (int i = str.length() - 1; i >= 0; i--) {
            reverse += str.charAt(i);
        }

        if (str.equals(reverse)) {
            System.out.println("Palindrome");
        } else {
            System.out.println("Not Palindrome");
        }
    }
}
```

**Output:**

```text
Palindrome
```

**Logic:**

- Reverse the string.
- Compare the original string with the reversed string.
- If both are equal, it is a palindrome.

---

## 3. Find Factorial of a Number

**Question:** Write a Java program to find the factorial of a number.

### Code

```java
public class Main {
    public static void main(String[] args) {
        int n = 5;
        int fact = 1;

        for (int i = 1; i <= n; i++) {
            fact = fact * i;
        }

        System.out.println("Factorial: " + fact);
    }
}
```

**Output:**

```text
Factorial: 120
```

**Logic:**

Factorial is the product of all positive integers from 1 to n.

For example:

`5! = 5 × 4 × 3 × 2 × 1 = 120`

---

## 4. Fibonacci Series

**Question:** Write a Java program to print the Fibonacci series.

### Code

```java
public class Main {
    public static void main(String[] args) {
        int n = 10;
        int a = 0;
        int b = 1;

        for (int i = 1; i <= n; i++) {
            System.out.print(a + " ");

            int next = a + b;
            a = b;
            b = next;
        }
    }
}
```

**Output:**

```text
0 1 1 2 3 5 8 13 21 34
```

**Logic:**

- Start with 0 and 1.
- Add the previous two numbers to get the next number.
- Repeat until the required number of terms is printed.

---

## 5. Find the Largest of Three Numbers

**Question:** Write a Java program to find the largest of three numbers.

### Code

```java
public class Main {
    public static void main(String[] args) {
        int a = 10;
        int b = 20;
        int c = 30;

        if (a >= b && a >= c) {
            System.out.println("Largest: " + a);
        } else if (b >= a && b >= c) {
            System.out.println("Largest: " + b);
        } else {
            System.out.println("Largest: " + c);
        }
    }
}
```

**Output:**

```text
Largest: 30
```

**Logic:**

- Compare the first number with the other two.
- If it is not the largest, compare the second number.
- Otherwise, the third number is the largest.

---

## 6. Check Prime Number

**Question:** Write a Java program to check whether a number is prime.

### Code

```java
public class Main {
    public static void main(String[] args) {
        int n = 7;
        boolean isPrime = true;

        if (n <= 1) {
            isPrime = false;
        } else {
            for (int i = 2; i <= n / i; i++) {
                if (n % i == 0) {
                    isPrime = false;
                    break;
                }
            }
        }

        if (isPrime) {
            System.out.println("Prime Number");
        } else {
            System.out.println("Not Prime");
        }
    }
}
```

**Output:**

```text
Prime Number
```

**Logic:**

- Prime numbers are greater than 1.
- Check whether any number from 2 up to the square root of n divides n.
- If a divisor is found, the number is not prime.
- Otherwise, it is prime.

---

## 7. Reverse a Number

**Question:** Write a Java program to reverse a number.

### Code

```java
public class Main {
    public static void main(String[] args) {
        int n = 12345;
        int reverse = 0;

        while (n != 0) {
            int digit = n % 10;
            reverse = reverse * 10 + digit;
            n = n / 10;
        }

        System.out.println("Reverse: " + reverse);
    }
}
```

**Output:**

```text
Reverse: 54321
```

**Logic:**

- Get the last digit using `% 10`.
- Add the digit to the reversed number.
- Remove the last digit using `/ 10`.
- Repeat until the number becomes zero.

---

## 8. Count Vowels in a String

**Question:** Write a Java program to count vowels in a string.

### Code

```java
public class Main {
    public static void main(String[] args) {
        String str = "Hello Java";
        int count = 0;

        str = str.toLowerCase();

        for (int i = 0; i < str.length(); i++) {
            char ch = str.charAt(i);

            if (ch == 'a' || ch == 'e' ||
                ch == 'i' || ch == 'o' ||
                ch == 'u') {
                count++;
            }
        }

        System.out.println("Vowels: " + count);
    }
}
```

**Output:**

```text
Vowels: 4
```

**Logic:**

- Convert the string to lowercase.
- Traverse each character.
- Check whether it is a vowel.
- Increment the count.

---

## 9. Find Duplicate Elements in an Array

**Question:** Write a Java program to find duplicate elements in an array.

### Code

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        int[] arr = {10, 20, 30, 20, 40, 10};

        Set<Integer> seen = new HashSet<>();
        Set<Integer> duplicates = new LinkedHashSet<>();

        for (int num : arr) {
            if (!seen.add(num)) {
                duplicates.add(num);
            }
        }

        System.out.println("Duplicates: " + duplicates);
    }
}
```

**Output:**

```text
Duplicates: [20, 10]
```

**Logic:**

- Create a Set to store elements already seen.
- `add()` returns false when the element already exists.
- If an element already exists, add it to the duplicate Set.
- Print the duplicate elements.

---

## 10. Sort an Array

**Question:** Write a Java program to sort an array in ascending order.

### Code

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        int[] arr = {50, 20, 40, 10, 30};

        Arrays.sort(arr);

        System.out.println(Arrays.toString(arr));
    }
}
```

**Output:**

```text
[10, 20, 30, 40, 50]
```

**Logic:**

- `Arrays.sort()` sorts the array in ascending order.
- `Arrays.toString()` displays the array elements.

---

# Final Revision Checklist

- [ ] Revise all 15 OOP questions.
- [ ] Revise all 15 Collection Framework questions.
- [ ] Revise all 10 Core Java fundamentals.
- [ ] Practise all 10 Java coding programs.
- [ ] Understand the logic of every program.
- [ ] Practise speaking answers without reading.
- [ ] Revise important keywords and examples.
- [ ] Practise explaining your projects.

> **Interview preparation tip:** Understand the concept first, then practise explaining it in your own words. Confidence comes from understanding, not memorizing.
