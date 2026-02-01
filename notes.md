# java fundamentals

---

## 1. data types

### a) primitive types

primitive types are the most basic, built-in data types that store simple values directly in memory, they cannot be
null, they are faster and of fixed size.

**types:** `byte`, `short`, `int`, `long`, `float`, `double`, `char`, `boolean`

```java
int age = 25;
double salary = 2500.50;
boolean isActive = true;
```

---

### b) reference types

reference types are non-primitive types that store memory addresses (references) to objects, rather than the actual
value itself.

Examples: `String`, `Array`, `Class`, `Interface`, `Collection`

```java
String name = "Samuel";

//Array
double[] ounces = new double[3];

//class
class Hub {
    String name;
}

Hub hub = new Hub();

//interface
List<String> names = new ArrayList<>();


```

---

### c) wrapper classes

wrapper classes convert primitives (like int, float, double, char etc) into objects.

| Primitive | Wrapper   |
|-----------|-----------|
| int       | Integer   |
| double    | Double    |
| char      | Character |
| boolean   | Boolean   |

```java
Integer score = 90;   // promotion
int value = score;   // demotion
```

used in collections and generics.

---

## 2. arrays and collections

### a) arrays

arrays store fixed-size elements of the same type, they are objects in java and accessed using a zero-based index.

```java
int[] numbers = {1, 2, 3, 4}; //fixed size
int firstNum = numbers[0];
```

---

### b) collections

is a set if classes and interfaces used for dynamic data storage, unlike array which has a fixed size storage.
they are;

* `List`\
  an ordered collection that allows duplicate elements and index-based access. The common classes are (LinkedList,
  ArrayList, Vector, Stacked).


* `Set`\
  a collection that stores only unique elements and does not allow duplicates, the order is not generally guaranteed (
  except for specific implementations). The common classes are (HashSet, TreeSet, LinkedHashSet).


* `Map`\
  stores data as key-value pairs, where each key must be unique;

```java
//List
List<String> names = new ArrayList<>();
names.

add("Akin");

//Set
Set<Integer> uniqueTag = new HashSet<int>();
uniqueTag.

add(2);
uniqueTag.

add(2); //duplicate -- does not insert

//Map
Map<String, Double> studentProps = new HashMap<String, Double>();
studentProps.

put("height",5.6);
studentProps.

put("weight",49.4);
```

---

## 3. control flow statements

control flow statement are constructs that manages the order in which instructions are executed, allowing the program to
make decisions, repeat tasks and jump to different sections of the code.
they are broadly categorized into three main types;

* decision-making statements: they execute code based on a condition (if, if-else, else-if, switch).
* looping statements: they repeat code execution (for, for-each, while, do-while),
* jump/branching statements: they alter the normal flow of execution (break, continue, return).

### a) decision-making statement

```java
//if-else
if(age >=18){
        System.out.

println("Adult");
}else{
        System.out.

println("Minor");
}

//ternary operator
String result = (age >= 18) ? "Adult" : "Minor";

//switch
int day = 1;

switch(day){
        case 1:
        System.out.

println("Monday");
             break;
                     case 2:
                     System.out.

println("Tuesday");
        break;
default:
        System.out.

println("Invalid day");
}


```

### b) looping statement

```java
//for 
for(int i = 1;
i <=10;i++){
        System.out.

println(i); //result is 1-10;
        }

//for each
int[] grades = {2, 4, 5, 6};
for(
int grade:grades){
        System.out.

println(grade); 
}

//while
var grades = new ArrayList<Integer>();
grades.

add(23);
grades.

add(98);
grades.

add(18);

var iterator = grades.iterator();
   while(iterator.

hasNext()){
        System.out.

println(iterator.next());
        }
//do-while    
int count = 0;
        do{
                System.out.

println("count is "+count);

count++;
        }while(count <=10);  
```

### c) jump/breaking statement

```java
//break
int day = 2;

    switch(day){
        case 1:
        System.out.

println("Monday");
            break;
                    case 2:
                    System.out.

println("Tuesday");
            break;
default:
        System.out.

println("Invalid day");
        }

//continue
                for(
int i = 1;
i <=5;i++){
        if(i ==3){
        continue; // skips only this iteration
        }
        System.out.

println(i);
        }

//return
static void checkNumber(int num) {
    if (num < 0) {
        return; // exits the method
    }
    System.out.println("Number is positive");
}



```

---

## 4. class and object (OOP)

a **class** is a blueprint or template for creating objects.\
an **object** is an instance of a class.

```java
//class
class Car {
    String brand;

    void drive() {
        System.out.println("Car is moving");
    }
}

public class Main {
    public static void main(String[] args) {

        //object
        Car car = new Car();
        car.brand = "Toyota";
        car.drive();
    }
}
```

**core concepts of oop;**

- encapsulation: \
  this is the mechanism of wrapping the data (variables/fields) and code (methods) that operate on the data into a
  single unit, a class. It restricts direct access to some of an object's components, which is achieved by using access
  modifiers like private and providing public getter and setter methods for controlled access

```java
public class Bank {

    String name;
    String code;

    public Bank(String name, String code) {
        this.name = name;
        this.code = code;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getCode() {
        return code;
    }

    public void setCode(String code) {
        this.code = code;
    }
}


```

- inheritance: \
  this is the process where one class acquires the properties and methods of another class. The class that inherits is
  called the subclass (child class) and the class being inherited from is called the superclass (parent class).

```java
class Animal {
    void sound() {
        System.out.println("Animal makes a sound");
    }
}

class Cat extends Animal {
    @Override
    void sound() {
        System.out.println("Cat meows");
    }
}

```

- polymorphism \
  this principle means "having many forms". It allows an object to take on many forms, or for a single method name to
  perform different functions depending on the context in which it is called. it is primarily achieved through method
  overloading (compile-time polymorphism) and method overriding (runtime polymorphism).
  simply means; same method name, different parameters.

```java
class MathUtils {
    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {
        return a + b;
    }
}
```

- abstraction \
  this is the process of hiding the implementation details and showing only the essential features of an object to the
  user. it helps manage complexity by providing a simplified interface. Abstraction is achieved using abstract classes
  and interfaces.

```java
//super/parent class
abstract class Vehicle {

    abstract void start(); // abstract method

    void stop() { // concrete method
        System.out.println("Vehicle stopped");
    }
}

//subclass
class Car extends Vehicle {

    @Override
    void start() {
        System.out.println("Car starts with a key");
    }
}

```

**inheriting two interfaces**

```java
interface Flyable {
    void fly();
}

interface Runnable {
    void run();
}

class Bird implements Flyable, Runnable {
    public void fly() {
        System.out.println("Flying");
    }

    public void run() {
        System.out.println("Running");
    }
}
```

---

## 5. `super` keyword and `this` keyword

### this

refers to the current object.

```java
class Person {
    String name;

    Person(String name) {
        this.name = name;
    }
}
```

### super

refers to the parent class.

```java
class Animal {
    void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {
    void sound() {
        super.sound(); //still run the parent class sound method
        System.out.println("Dog barks");
    }
}
```

---

## 6. scanner class

used to collect user input.
it's a package used for parsing primitive data types and strings from various input sources like the console, files, or
strings.

```java
Scanner sc = new Scanner(System.in);
int number = sc.nextInt();
System.out.

println(number);
```

---

## 7. errors and exceptions

* **compile-time errors** – syntax errors
* **runtime errors** – exceptions

**error**: represents serious, abnormal problems that most applications should not try to catch. \
\
**exception**: represents conditions that a reasonable application might want to catch and handle to ensure continued
operation.
Exception handling in Java is managed using five keywords:

* try: a block of code that is tested for exceptions.
* catch: catches and handles the exception if one occurs within the try block
* finally: a block of code that always executes, regardless of whether an exception was thrown or caught (often used for
  cleanup, like closing resources)
* throw: used to explicitly throw a single exception instance
* throws: used in a method signature to declare which checked exceptions a method might throw, shifting the handling
  responsibility to the caller of the method.

```java
try{
int x = 10 / 0;
}catch(
ArithmeticException e){
        System.out.

println("Cannot divide by zero");
}
```

---

## 8. enums

an enum (short for enumeration) is a special type-safe class that represents a fixed, predefined set of constants. Enums
are used when a variable needs to be one of a limited number of possible values, such as transaction states (PENDING,
COMPLETED, FAILED, PROCESSING).

```java
enum Status {
  PENDING, COMPLETED, FAILED, PROCESSING
}
```
---

## 9. generics

enable types (classes and interfaces) to be parameters when defining classes, interfaces, and methods.

```java
class Box<T> {
    T value;

    void set(T value) {
        this.value = value;
    }

    T get() {
        return value;
    }
}
```

---

## 10. terminal commands

```bash
javac Main.java   # compile
java Main         # run
mkdir             # create new directory
rm -r             # delete a directory and its contents
rm                # delete a file 
touch             # create new file
cp                # copy a file
cp -r             # copy a directoty
mv                # move or rename a file
echo              # write into a file
cat               # display file content
grep              # search for text inside file
ls                # list files
cd folderName     # change directory
clear             # clear terminal
exit              # exit the terminal

```

---
