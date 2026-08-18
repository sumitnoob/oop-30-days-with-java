OOP-with-java-30-days-course
**Name: Ridhikanta Sarkar Sumit;
**ID: IT-24045;
**Language: Java;
**IDE: Command Line;



📅 Progress Tracker
***Day 1: Classes and Objects
***Day 2: Encapsulation in Java
***Day 3: Building Java Constructors
***Day 4: Understanding Inheritance in Java
***Day 5: Exploring Polymorphism in Java
***Day 6: Applying Abstraction in Java
***Day 7: Using Inner Classes in Java
***Day 8: Introduction to Java Collection Framework
***Day 9: Working with Lists ArrayList and LinkedList
***Day 10: Exploring Sets HashSet and TreeSet

📅 Day 1: Classes and Objects
**video Link: https://www.youtube.com/watch?v=lWFzm8qIR1c&list=PLSGubLIO9kuDMrAqU8bVQx4Zv-E-6AEnj&index=3



📚 Table of Contents
Class
Subclass
Object
Access Modifiers
Public
Private
Protected
Default
Non-Access Modifiers
Static
Final
Abstract
🧱 Class
A class in Java acts as a blueprint for creating objects — it defines the attributes and behaviors that any object built from it will carry.

Example
public class Car {
    // Attributes of the class
    String color;
    String model;
    int year;

    // Method to display car information
    void displayInfo() {
        System.out.println("Car model: " + model);
        System.out.println("Car color: " + color);
        System.out.println("Car year: " + year);
    }
}
🔗 Subclass
A subclass inherits properties and methods from a broader class known as the superclass, letting you build a new class with extra or altered features. It is created using the extends keyword.

🎯 Object
An object is a concrete instance of a class, created when memory is allocated according to the class's definition.

Example
public class Day1_Main {
    public static void main(String[] args) {

        // Creating an object of the Day1_Car class
        Day1_Car myCar = new Day1_Car();

        // Assigning values to the object's attributes
        myCar.model = "Pagani";
        myCar.color = "Silver";
        myCar.year  = 2040;

        // Showing the information of the object
        myCar.displayInfo();
    }
}
Output:

Car model: Pagani
Car color: Silver
Car year: 2040
🔐 Access Modifiers
Access modifiers are keywords that control how visible and accessible classes, methods, and variables are. They support encapsulation by defining how different parts of a program can interact.

There are 4 kinds of access modifiers:

(i) Public Access Modifier
A public modifier makes elements such as classes, methods, or variables reachable from any other class in any package — the element is globally accessible.

public class Car {
    public String model;
}
(ii) Private Access Modifier
A private modifier limits access to an element so it can only be used inside the class where it's declared.

public class Car {
    private String model;
}
(iii) Protected Access Modifier
A protected modifier permits access to a class member within the same package, and also by subclasses even if they live in a different package.

public class Car {
    protected int year;
}
(iv) Default Modifier
The default modifier applies when no access modifier is written. It restricts access to within the same package only.

🔧 Non-Access Modifiers
(i) Static Modifier
The static modifier means a member belongs to the class itself rather than to any single instance, so it can be used without creating an object.

public class Car {
    static int numberOfCar = 0; // static variable

    public Car() {
        numberOfCar++; // Incrementing the static variable
    }

    static void displayCount() { // static method
        System.out.println("Total Cars: " + numberOfCar);
    }
}
(ii) Final Variable Modifier
The final modifier locks things down so that:

A variable's value cannot be changed
A method cannot be overridden
A class cannot be subclassed
public final class Vehicle { // final class
    final int maxSpeed = 120; // final variable

    final void displayMaxSpeed() { // final method
        System.out.println("Max speed: " + maxSpeed);
    }
}
(iii) Abstract Modifier
The abstract keyword is used with both classes and methods.

An abstract class cannot be instantiated directly and must be extended.
An abstract method has no body and must be implemented by any subclass.
public abstract class Shape { // abstract class
    abstract void draw(); // abstract method
}

public class Circle extends Shape {
    @Override
    void draw() { // Implementing abstract method
        System.out.println("Drawing Circle");
    }
}




📅 Day 2: Encapsulation in Java
**Video Link: https://www.youtube.com/watch?v=HZUUYnIZO_0&list=PLSGubLIO9kuDMrAqU8bVQx4Zv-E-6AEnj&index=4&t=37s

📖 What is Encapsulation?
Encapsulation means bundling data (attributes) together with the methods that work on that data into a single unit — a class.

It hides direct access to an object's internal state, exposing only what's needed through controlled methods.

🔑 Key Concepts
Concept	Description
Private attributes	Data fields hidden from outside the class
Public constructor	Initializes attributes when creating objects
Getter methods	Allow reading private data safely
Setter methods	Allow modifying private data with validation
💻 Code Example
Person.java — The Encapsulated Class
public class person {

    // Private attributes
    private String name;
    private int age;

    // Initializing the attributes through public constructor while creating objects
    public person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    // Public method to get the name
    public String getName() {
        return name;
    }

    // Public method to set the name
    public void setName(String name) {
        this.name = name;
    }

    // Public method to get age
    public int getAge() {
        return age;
    }

    // Public method to set age (with validation)
    public void setAge(int age) {
        if (age >= 0) {
            this.age = age;
        } else {
            System.out.println("age can't be negative");
        }
    }
}
MainPerson.java — Using the Class
public class MainPerson {
    public static void main(String[] args) {

        // Creating a new person object
        person person = new person("Ridhikanta Sumit", 23);

        // Accessing the name using getter method
        System.out.println("Name: " + person.getName());

        // Accessing the age using getter method
        System.out.println("Age: " + person.getAge());

        System.out.println("\n****** UPDATED USING SETTER METHOD ******\n");

        // Modifying information using setter
        person.setName("Ridhikanta Sarkar");
        person.setAge(28);

        // Displaying the updated information
        System.out.println("Updated Name: " + person.getName());
        System.out.println("Updated Age: " + person.getAge());

        // Trying to set negative age
        person.setAge(-20);
    }
}
🖥️ Expected Output
Name: Ridhikanta Sumit
Age: 23

****** UPDATED USING SETTER METHOD ******

Updated Name: Ridhikanta Sarkar
Updated Age: 28
age can't be negative
✅ Applications of Encapsulation
(i) Hides private data from outside access
(ii) Prevents unauthorised access to sensitive fields
(iii) Maintains security and data integrity
(iv) In API development — exposes only necessary methods while hiding external complexity
📅 Day 3: Building Java Constructors

**Video Link: https://www.youtube.com/watch?v=acfR5vRTZvc&list=PLSGubLIO9kuDMrAqU8bVQx4Zv-E-6AEnj&index=5

📖 What is a Constructor?
A constructor is a block of code inside a class that initializes an object's state. It behaves like a special method and essentially acts as an "Object Builder".

🔑 Characteristics of Constructors
(i) Shares its name with the class it belongs to
(ii) Has no return type
(iii) Runs automatically whenever an object of the class is created, making it key to object initialization
(iv) Can be overloaded — multiple constructors with different parameter lists can exist in the same class, giving more flexibility when creating objects
🏗️ Types of Constructors
Java has three main constructors:

Default Constructor
Parameterized Constructor
No Argument Constructor
1️⃣ Default Constructor
A default constructor is supplied automatically by Java whenever no constructor is explicitly written. It takes no parameters and initializes the object using default values.

Example:
package Day3;

public class Dog {

    // Attributes
    String name;

    // Default constructor
    Dog() {
        name = "Unknown";
    }

    // Display information
    void displayInfo() {
        System.out.println("Dog name: " + name);
    }
}
package Day3;

public class MainDog {
    public static void main(String[] args) {

        // Calls the default constructor
        Dog myDog = new Dog();
        myDog.displayInfo();
    }
}
2️⃣ Parameterized Constructor
A parameterized constructor lets you pass values into an object at the moment it's created, so specific attributes can be set right away.

Example:
package Day3;

public class DogName {

    String Name;

    // Parameterized constructor
    public DogName(String Name) {
        this.Name = Name;
    }

    public void display() {
        System.out.println("The Dog Name: " + Name);
    }
}
package Day3;

public class MainDogName {
    public static void main(String[] args) {
        DogName myDog = new DogName("Angry");
        myDog.display();
    }
}
3️⃣ No Argument Constructor
A No Argument Constructor is a kind of default constructor that also takes no parameters, but unlike the compiler-generated one, it is written explicitly by the programmer.

Example:
package Day3;

public class myCar {

    String model;
    int year;

    // No argument constructor with default attribute values
    myCar() {
        model = "Default";
        year = 2025;
    }

    void displayinfo() {
        System.out.println("Car model: " + model);
        System.out.println("Car year: " + year);
    }
}
🔄 Constructor Overloading
Constructor Overloading lets a single class define several constructors, each with a different parameter list.

Example:
public class OverloadDog {

    String name;
    int age;

    // Default constructor
    OverloadDog() {
        name = "UNKNOWN";
        age = 0;
    }

    // Parameterized constructor with one parameter
    OverloadDog(String name) {
        this.name = name;
        age = 0;
    }

    // Parameterized constructor with two parameters
    OverloadDog(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public void display() {
        System.out.println("Dog Name: " + name);
        System.out.println("Dog age: " + age);
    }
}
public class OverloadDogMain {
    public static void main(String[] args) {

        // Calls the default constructor
        OverloadDog Dog1 = new OverloadDog();

        // Calls the one parameter constructor
        OverloadDog Dog2 = new OverloadDog("Charlie");

        // Calls the two parameter constructor
        OverloadDog Dog3 = new OverloadDog("kixxxn", 23);

        Dog1.display();
        Dog2.display();
        Dog3.display();
    }
}
🖥️ Expected Output
Dog Name: UNKNOWN
Dog age: 0

Dog Name: Charlie
Dog age: 0

Dog Name: kixxxn
Dog age: 23
📅 Day 4: Understanding Inheritance in Java

**Video Link: https://www.youtube.com/watch?v=j_VA2Rp6jM0&list=PLSGubLIO9kuDMrAqU8bVQx4Zv-E-6AEnj&index=6


What is Inheritance?
Inheritance lets one class (the child class) pick up properties and methods from another class (the parent class).

Key Terminology
Term	Definition
Superclass	A class whose properties and methods are inherited by another class.
Subclass	A class that inherits the properties of the superclass.
extends keyword	Used to indicate inheritance from a superclass.
Note: A subclass inherits the public and protected elements of the superclass.

Code Example
Superclass — Animal.java
public class Animal {
    String name;

    void eat() {
        System.out.println(name + " is eating");
    }
}
Subclass — Dog.java
class Dog extends Animal {
    void bark() {
        System.out.println(name + " says woof");
    }
}
Main Class — MainAnimal.java
public class MainAnimal {
    public static void main(String[] args) {
        Dog myDog = new Dog();
        myDog.name = "Buddy";       // Setting the name
        myDog.eat();                 // Inherited method from Animal superclass
        myDog.bark();                // Method from Dog class
    }
}
Output
Buddy is eating
Buddy says woof
📅 Day 5: Exploring Polymorphism in Java

**Video Link: https://www.youtube.com/watch?v=bLke13zY4rg&list=PLSGubLIO9kuDMrAqU8bVQx4Zv-E-6AEnj&index=7

What is Polymorphism?
Polymorphism lets objects share the same interface while behaving differently depending on their actual implementation.

Types of Polymorphism
There are two types of polymorphism in Java:

Compile-time Polymorphism (Method Overloading)
Runtime Polymorphism (Method Overriding)
1. Compile-time Polymorphism / Method Overloading
Compile-time polymorphism happens when a class defines several methods with the same name that differ in the number or types of parameters.

Example — MathOperations.java
public class MathOperations {

    // Method to add two integers
    int add(int a, int b) {
        return a + b;
    }

    // Method to add three integers
    int add(int a, int b, int c) {
        return a + b + c;
    }

    // Method to add two double variables
    double add(double a, double b) {
        return a + b;
    }
}
Main Class — Main_class.java
public class Main_class {
    public static void main(String[] args) {

        MathOperations math = new MathOperations();

        // Calls the int add(int a, int b) function
        System.out.println("Sum of 2 and 3: " + math.add(2, 3));

        // Calls the int add(int a, int b, int c) function
        System.out.println("Sum of 2 and 3 and 4: " + math.add(2, 3, 4));

        // Calls the double add(double a, double b) function
        System.out.println("Sum of 2.5 and 6.6: " + math.add(2.5, 6.6));
    }
}
Output
Sum of 2 and 3: 5
Sum of 2 and 3 and 4: 9
Sum of 2.5 and 6.6: 9.1
2. Runtime Polymorphism / Method Overriding
Runtime polymorphism happens when a subclass supplies its own version of a method already defined in its superclass. Java decides which version to run at runtime, based on the actual object type, which gives more flexible behavior.

Example
// Superclass
public class Animal {
    void sound() {
        System.out.println("Animal makes Sounds");
    }
}

// Subclass Cat
class Cat extends Animal {
    @Override
    void sound() {
        System.out.println("Cats meows");
    }
}

// Subclass Dog
class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Dog barks");
    }
}

// Main Class
public class RunPoly {
    public static void main(String[] args) {

        Animal myAnimal;                  // Declared an Animal reference

        myAnimal = new Dog();             // Assign Dog object
        myAnimal.sound();                 // Outputs: Dog barks

        myAnimal = new Cat();             // Assign Cat object
        myAnimal.sound();                 // Outputs: Cats meows
    }
}
Output
Dog barks
Cats meows
📅 Day 6: Applying Abstraction in Java

**Class Link: https://www.youtube.com/watch?v=1SXyi3DK-88&list=PLSGubLIO9kuDMrAqU8bVQx4Zv-E-6AEnj&index=8

Interface:
An interface in Java is a reference type that lays out a contract for classes to follow. It can contain:

Constants
Method signatures
Default methods
Static methods
Nested types
⚠️ An interface cannot have instance fields or constructors.

Example: Defining and Implementing an Interface
// Defining an Interface
interface Animal {
    // Method signature
    void sound();
}

// Implementing interface in a class
class Dog implements Animal {
    public void sound() {
        System.out.println("barks");
    }
}

class Cat implements Animal {
    public void sound() {
        System.out.println("meow");
    }
}

public class MainClass {
    public static void main(String[] args) {
        Animal dog = new Dog();
        Animal cat = new Cat();

        dog.sound();
        cat.sound();
    }
}
Output:

barks
meow
Abstract Class
In Java, an abstract class is a class that:

Cannot be instantiated (you cannot create an object from it directly)
Is meant to be extended by other classes
Is used to achieve partial abstraction
An abstract class can have:

Abstract Methods — methods without a body, declared with the abstract keyword, that must be implemented by subclasses.
Concrete Methods — methods with a body that can be inherited as-is or overridden.
Example: Defining and Using an Abstract Class
// Defining an abstract class
abstract class Shape {
    abstract void draw();     // abstract method

    void display() {          // concrete method
        System.out.println("This is a shape");
    }
}

// Concrete subclass extending the abstract class
class Circle extends Shape {
    void draw() {
        System.out.println("Drawing circle");
    }
}

public class MainShape {
    public static void main(String[] args) {
        Shape shape = new Circle();

        shape.draw();
        shape.display();
    }
}
Output:

Drawing circle
This is a shape
📅 Day 7: Using Inner Classes in Java

Video Link: https://www.youtube.com/watch?v=lsJ9QjJPbx8&list=PLSGubLIO9kuDMrAqU8bVQx4Zv-E-6AEnj&index=9&t=145s



What are Inner Classes?
Inner classes let you group logically related classes together, which improves encapsulation and readability.

Java has 4 types of inner classes:

Type	Description
Non-static Inner Class	Can access both static and non-static members of the outer class
Static Nested Class	Cannot access non-static members of the outer class directly
Method-Local Inner Class	Defined within a method; can only be accessed within that method
Anonymous Inner Class	Has no name; used to instantiate a class not reused elsewhere
1. Non-Static Inner Class
Can access both static and non-static members of the outer class.

class OuterClass {
    int outerVariable = 10;

    class InnerClass {
        void display() {
            System.out.println("Outer variable: " + outerVariable);
        }
    }
}

public class OuterMain {
    public static void main(String[] args) {
        OuterClass outer = new OuterClass();           // create an instance of outer class
        OuterClass.InnerClass inner = outer.new InnerClass();
        inner.display();
    }
}
2. Static Nested Class
A static nested class cannot access non-static members of the outer class directly.

public class StaticOuterClass {
    static int staticVariable = 20;

    static class StaticNestedClass {
        void show() {
            System.out.println("Static variable value: " + staticVariable);
        }
    }
}

public class NestedMain {
    public static void main(String[] args) {
        StaticOuterClass.StaticNestedClass nested =
            new StaticOuterClass.StaticNestedClass();
        nested.show();
    }
}
3. Method-Local Inner Class
Defined inside a method and can only be accessed within that method.

public class MethodOuterClass {
    void myMethod() {
        class MethodInner {
            void display() {
                System.out.println("Inside method local inner class");
            }
        }
        MethodInner inner = new MethodInner();
        inner.display();
    }
}
4. Anonymous Inner Class
Has no name and is used to instantiate a class that won't be reused elsewhere. It's often used to implement an interface or subclass something on the fly.

interface Greeting {
    void greet();
}

public class AnonymousMain {
    public static void main(String[] args) {
        Greeting greeting = new Greeting() {
            @Override
            public void greet() {
                System.out.println("Hello from Anonymous inner class");
            }
        };
        greeting.greet();
    }
}
Practical Example: Library with Inner Class
A real-world example using an inner class Book inside an outer class Library.

public class Library {
    // Outer class variable
    private String libraryName;

    // Constructor for Library class
    public Library(String libraryName) {
        this.libraryName = libraryName;
    }

    // Inner class representing a book
    class Book {
        private String title;
        private String author;

        // Constructor for Book class
        public Book(String title, String author) {
            this.title = title;
            this.author = author;
        }

        // Method to display book details
        public void display() {
            System.out.println("Library: " + libraryName);
            System.out.println("Title: " + title);
            System.out.println("Author: " + author);
        }
    }
}

public class LibraryMain {
    public static void main(String[] args) {
        // Create an instance of Library
        Library myLibrary = new Library("City Library");

        // Create an instance of Book using the outer instance
        Library.Book myBook = myLibrary.new Book("1984", "George Well");

        // Display book information
        myBook.display();
    }
}
Output:

Library: City Library
Title: 1984
Author: George Well
📅 Day 8: Introduction to Java Collection Framework
**Vedio Link: https://www.youtube.com/watch?v=TDHaeHAlPFg&list=PLSGubLIO9kuDMrAqU8bVQx4Zv-E-6AEnj&index=10




What is a Java Collection?
A Java Collection is a framework offering classes and interfaces to store and work with groups of objects. There are three main types:

Type	Description
List	An ordered collection that allows duplicate elements and maintains insertion order. Common implementations: ArrayList, LinkedList
Set	An unordered collection that does not allow duplicate elements. Common implementations: HashSet, TreeSet
Map	An unordered collection of key-value pairs where each key is unique. Common implementations: HashMap, TreeMap
1. List — Using ArrayList
import java.util.ArrayList;
import java.util.List;

public class ListExample {
    public static void main(String[] args) {

        // Creating a list
        List<String> fruits = new ArrayList<>();

        // Adding elements
        fruits.add("Apple");
        fruits.add("Banana");
        fruits.add("Cherry");

        // Displaying the list
        System.out.println("Fruits are: " + fruits);

        // Accessing an element
        String firstFruit = fruits.get(0);
        System.out.println("First Fruit: " + firstFruit);
    }
}
Output
Fruits are: [Apple, Banana, Cherry]
First Fruit: Apple
2. List — Using LinkedList
import java.util.LinkedList;

public class LinkedListExample {
    public static void main(String[] args) {

        // Creating a LinkedList
        LinkedList<String> Animal = new LinkedList<>();

        // Adding elements
        Animal.add("Cow");
        Animal.add("Cat");
        Animal.add("GOAT");

        // Displaying the elements
        System.out.println("The Animals: " + Animal);
    }
}
Output
The Animals: [Cow, Cat, GOAT]
3. Set Collections
HashSet vs TreeSet
Feature	HashSet	TreeSet
Order	Does not maintain any order	Maintains sorted order
Null values	Allows null values	Does not allow null values
Duplicates	Not allowed	Not allowed
Example — HashSet
import java.util.HashSet;

public class HashSetExample {
    public static void main(String[] args) {

        // Creating a HashSet
        HashSet<String> Colors = new HashSet<>();

        // Adding elements
        Colors.add("Red");
        Colors.add("Blue");
        Colors.add("Green");
        Colors.add("Red");   // Duplicate element — won't be printed

        // Displaying the elements
        System.out.println("The colors: " + Colors);
    }
}
Output
The colors: [Red, Blue, Green]
4. Map Collections
HashMap vs TreeMap
Feature	HashMap	TreeMap
Null values	Allows null values	Allows null values
Order	No guaranteed order	Maintains keys in sorted order
Example — HashMap
import java.util.HashMap;

public class HashMapExample {
    public static void main(String[] args) {

        // Creating a hash map
        HashMap<String, Integer> ageMap = new HashMap<>();

        // Adding key-value pairs
        ageMap.put("Alice", 30);
        ageMap.put("Bob", 25);
        ageMap.put("Charlie", 35);

        // Displaying the pairs
        System.out.println("The AgeMap: " + ageMap);

        // Accessing HashMap by key
        int AliceAge = ageMap.get("Alice");
        System.out.println("The age of Alice: " + AliceAge);
    }
}
Output
The AgeMap: {Bob=25, Alice=30, Charlie=35}
The age of Alice: 30
📅 Day 9: Working with Lists-ArrayList and LinkedList
**Vedio Link: https://www.youtube.com/watch?v=q-5D9Z9BCVI&list=PLSGubLIO9kuDMrAqU8bVQx4Zv-E-6AEnj&index=11



What is a List in Java?
A List in Java behaves like a line of numbered boxes — it stores ordered elements, allows duplicates, and lets you access items by their position. Lists in Java are classified as ArrayList and LinkedList.

1. ArrayList
An ArrayList uses a dynamic array under the hood, resizing itself automatically as needed. It works well when you need fast, frequent access to elements by index, but is less suited to frequent modifications.

Example — ArrayListExample.java
import java.util.ArrayList;

public class ArrayListExample {
    public static void main(String[] args) {

        // Creating an Array List
        ArrayList<String> fruits = new ArrayList<>();

        // Adding elements to the existing arraylist
        fruits.add("Mango");
        fruits.add("Orange");
        fruits.add("Water Fruit");

        // Accessing an element
        System.out.println("First Fruit: " + fruits.get(0));

        // Removing an element
        fruits.remove("Water Fruit");

        // Printing all elements
        System.out.println("Fruits are: " + fruits);
    }
}
Output
First Fruit: Mango
Fruits are: [Mango, Orange]
2. LinkedList
A LinkedList stores elements using a doubly linked list. It resizes dynamically, handles insertions and deletions faster than ArrayList, and works well for queue operations.

How it works
← [10] ⇄ [10] ⇄ [10] ⇄ [10] →
Each node points to both the previous and the next node.

Example — LinkedListExample.java
import java.util.LinkedList;

public class LinkedListExample {
    public static void main(String[] args) {

        // Creating a Linked List
        LinkedList<String> colors = new LinkedList<>();

        // Adding elements to the LinkedList
        colors.add("Red");
        colors.add("Green");
        colors.add("Blue");

        // Accessing an element
        System.out.println("First Color: " + colors.get(0));

        // Remove an element
        colors.remove("Green");

        // Printing the elements
        System.out.println("The colors: " + colors);
    }
}
Output
First Color: Red
The Colors: [Red, Blue]
Which One To Choose?
Feature	ArrayList	LinkedList
Access	✅ Access elements quickly	❌ Slower random access
Modifications	❌ Slow add/remove in middle	✅ Add or remove frequently
List Size	✅ Maintain a stable list size	✅ Dynamic size
Use Case	General purpose list	Implementing data structures like stacks and queues
Rule of thumb: Use ArrayList when you read often, use LinkedList when you modify often.


📅 Day 10: Exploring Sets HashSet and TreeSet


**Video Link: https://www.youtube.com/watch?v=XDw-BkAZYmY&list=PLSGubLIO9kuDMrAqU8bVQx4Zv-E-6AEnj&index=12



What is a Set?
A Set is a collection type that stores only unique elements, with no duplicates allowed. Its main job is keeping a collection of items unique.

1. HashSet
HashSet stores its elements in a hash table, giving fast, roughly constant-time performance for operations such as add, remove, and contains.

Does not allow duplicate elements
Permits null elements
Does not maintain any specific order
Example — HashSetExample.java
import java.util.HashSet;

public class HashSetExample {
    public static void main(String[] args) {

        // Creating a HashSet
        HashSet<String> fruits = new HashSet<>();

        // Adding elements to the HashSet
        fruits.add("Apple");
        fruits.add("Banana");
        fruits.add("Chernay");
        fruits.add("Banana");   // Duplicate — will not be added

        // Displaying the HashSet
        System.out.println("Fruits in the HashSet: " + fruits);

        // Checking if an element exists
        if(fruits.contains("Apple")) {
            System.out.println("Apple is present in the hashset");
        }

        // Remove an element
        fruits.remove("Apple");

        // After removal
        System.out.println("The fruits are: " + fruits);
    }
}
Output
Fruits in the HashSet: [Apple, Chernay, Banana]
Apple is present in the hashset
The fruits are: [Chernay, Banana]
2. TreeSet
TreeSet is backed by a red-black tree, and it keeps elements sorted according to their natural ordering or a supplied comparator.

Does not allow duplicate elements
Maintains elements in sorted order
Provides logarithmic time performance — O(log n) for basic operations
Does not allow null elements
Example — TreeSetExample.java
import java.util.TreeSet;

public class TreeSetExample {
    public static void main(String[] args) {

        // Creating a TreeSet
        TreeSet<Integer> numbers = new TreeSet<>();

        // Adding elements
        numbers.add(1);
        numbers.add(4);
        numbers.add(3);
        numbers.add(5);
        numbers.add(3);   // Duplicate — will not be allowed

        // Displaying the numbers elements
        System.out.println("The numbers are: " + numbers);

        // Checking if an element exists or not
        if(numbers.contains(5)) {
            System.out.println("The number 5 is in the numbers TreeSet");
        }

        // Remove an element
        numbers.remove(5);
        System.out.println("After removal the numbers: " + numbers);
    }
}
Output
The numbers are: [2, 3, 4, 5]
The number 5 is in the numbers TreeSet
After removal the numbers: [2, 3, 4]
HashSet vs TreeSet
Feature	HashSet	TreeSet
Internal Structure	Hash Table	Red-Black Tree
Order	❌ No guaranteed order	✅ Sorted (natural or custom)
Performance	✅ O(1) avg for add/remove/contains	⚠️ O(log n) for add/remove/contains
Null elements	✅ Allows one null	❌ Does not allow null
Duplicates	❌ Not allowed	❌ Not allowed
Memory	More memory (hash table overhead)	Less memory (tree nodes)
When To Use Which?
Use HashSet when:
You need fastest possible performance
You don't care about the order of elements
You need to store a null element
Checking membership frequently (contains)
Use TreeSet when:
You need elements in sorted order
You need operations like first(), last(), headSet(), tailSet()
You want a NavigableSet with range queries
Null elements are not needed
Rule of thumb: Default to HashSet for speed. Switch to TreeSet only when sorted order matters.
