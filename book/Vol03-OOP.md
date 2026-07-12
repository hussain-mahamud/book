# 📘 Volume 3 — Object Oriented Programming (C++ & Java)

> OOP concepts appear in **every** IT written and viva exam. The 4 pillars, virtual functions, and SOLID are near-guaranteed. Learn the definitions word-perfect and back each with a one-line example.

## Table of Contents
1. [What is OOP?](#1-what-is-oop)
2. [Class & Object](#2-class--object)
3. [Access Specifiers](#3-access-specifiers)
4. [Constructor & Destructor](#4-constructor--destructor)
5. [Encapsulation](#5-encapsulation)
6. [Abstraction](#6-abstraction)
7. [Inheritance](#7-inheritance)
8. [Polymorphism](#8-polymorphism)
9. [Virtual Functions & VTable](#9-virtual-functions--vtable)
10. [Abstract Class & Interface](#10-abstract-class--interface)
11. [Static & Friend](#11-static--friend)
12. [Templates & Generics](#12-templates--generics)
13. [STL (C++)](#13-stl-c)
14. [Exception Handling](#14-exception-handling)
15. [Java Specifics](#15-java-specifics)
16. [SOLID Principles](#16-solid-principles)
17. [Design Patterns](#17-design-patterns)
18. [Architectural Patterns (MVC, Repository, DI)](#18-architectural-patterns)
19. [Chapter Question Bank](#-chapter-question-bank)
20. [Cheat Sheet](#-cheat-sheet)
21. [Revision Notes](#-revision-notes)

---

## 1. What is OOP?

**Object-Oriented Programming** is a paradigm that organizes software around **objects** (data + behavior) rather than functions/logic (procedural).

**Procedural vs OOP:**
| Procedural (C) | OOP (C++/Java) |
|----------------|----------------|
| Function-centric | Object-centric |
| Data & functions separate | Data & functions bundled |
| Top-down | Bottom-up |
| Less secure (global data) | Data hiding/security |
| Hard to reuse | Reusable (inheritance) |

**Four Pillars (memory trick "A PIE"):**
- **A**bstraction
- **P**olymorphism
- **I**nheritance
- **E**ncapsulation

**Benefits:** modularity, reusability, maintainability, security (data hiding), scalability.

---

## 2. Class & Object

- **Class** — a blueprint/template defining attributes (data members) and methods (member functions). A **user-defined data type**.
- **Object** — an **instance** of a class; a real entity occupying memory.

```cpp
class Car {                 // class = blueprint
  private:
    string brand;           // data member (attribute)
    int speed;
  public:
    void setBrand(string b) { brand = b; }   // member function
    void drive() { cout << brand << " driving\n"; }
};

int main() {
    Car c1;                 // object (instance)
    c1.setBrand("Toyota");
    c1.drive();
}
```
**Analogy:** Class = architectural plan; Objects = actual houses built from it.

> **Viva:** "Class vs Object?" → Class is the blueprint (no memory); object is the instance (occupies memory).

---

## 3. Access Specifiers

Control visibility of members:
| Specifier | Accessible from |
|-----------|-----------------|
| `public` | Anywhere |
| `private` | Only within the same class (default in C++ class) |
| `protected` | Same class + derived classes |

- In C++, `struct` members default to **public**, `class` members default to **private**.
- Java adds `default` (package-private).

---

## 4. Constructor & Destructor

**Constructor** — special method with the **same name as the class**, **no return type**, called automatically when an object is created. Initializes the object.

**Types:**
```cpp
class Point {
    int x, y;
  public:
    Point() { x = y = 0; }                     // 1. Default
    Point(int a, int b) { x = a; y = b; }      // 2. Parameterized
    Point(const Point &p) { x = p.x; y = p.y; }// 3. Copy constructor
};
```
- **Constructor overloading** = multiple constructors (different parameters).
- **Copy constructor** — creates an object from another object.
- **Member initializer list:** `Point(int a):x(a){}` (more efficient).

**Destructor** — `~ClassName()`, no args, no return; called automatically when object goes out of scope / is deleted. Frees resources (memory, files).
```cpp
~Point() { /* cleanup */ }
```
> **Exam:** Constructor has no return type (not even void); destructor cannot be overloaded and takes no parameters. In Java, there's **no destructor** — the **Garbage Collector** reclaims memory (there's `finalize()`, now deprecated).

---

## 5. Encapsulation

**Definition:** Wrapping **data (variables)** and **methods** that operate on them into a single unit (class), and **restricting direct access** to data (data hiding).

**How:** make data `private`, expose controlled `public` **getters/setters**.
```cpp
class Account {
    double balance;                     // hidden
  public:
    void deposit(double a){ if(a>0) balance += a; }   // controlled
    double getBalance(){ return balance; }
};
```
**Benefits:** data security, validation, flexibility to change internals without breaking users.

> **Encapsulation vs Abstraction (top confusion):** Encapsulation = *how* (hiding data via access control, the mechanism). Abstraction = *what* (hiding complexity, showing only essential features, the design idea).

---

## 6. Abstraction

**Definition:** Hiding **implementation complexity** and exposing only the **essential features/interface**.

**Real-life:** Driving a car — you use the steering/pedals (interface) without knowing the engine internals.

**Achieved via:** abstract classes and interfaces (design level); access specifiers (implementation level).

---

## 7. Inheritance

**Definition:** A class (**derived/child**) acquires properties and behaviors of another class (**base/parent**). Enables **code reuse** and an **IS-A** relationship.

```cpp
class Animal {                    // base
  public: void eat(){ cout<<"eating\n"; }
};
class Dog : public Animal {       // derived — Dog IS-A Animal
  public: void bark(){ cout<<"barking\n"; }
};
Dog d; d.eat(); d.bark();         // inherits eat()
```
**Types of inheritance:**
```
Single:        A → B
Multilevel:    A → B → C
Hierarchical:  A → B,  A → C
Multiple:      A,B → C           (C++ allows; Java doesn't for classes)
Hybrid:        combination
```
**Diamond problem** (multiple inheritance ambiguity): B and C inherit A; D inherits B & C → two copies of A. **Solved by virtual inheritance** in C++; Java avoids it by disallowing multiple class inheritance (uses interfaces).

**Access modes in C++ inheritance:** `public`, `protected`, `private` inheritance change inherited members' access levels.

> **Java note:** `extends` for class inheritance, `implements` for interfaces. Java has **no multiple class inheritance** (only via interfaces).

---

## 8. Polymorphism

**Definition:** "Many forms" — the same interface/name behaves differently based on context.

**Two types:**
| Compile-time (Static) | Run-time (Dynamic) |
|-----------------------|--------------------|
| Function/operator overloading | Function **overriding** (virtual) |
| Resolved at compile time | Resolved at runtime |
| Early binding | **Late binding** |

**Overloading** — same name, different parameters (number/type):
```cpp
int add(int a, int b);
double add(double a, double b);   // overloaded
```

**Overriding** — derived class redefines a base class method (same signature):
```cpp
class Shape { public: virtual double area(){ return 0; } };
class Circle: public Shape {
  double r;
  public: double area() override { return 3.14*r*r; }
};
```
> **Overloading vs Overriding (guaranteed exam):** Overloading = same class, different params, compile-time. Overriding = base/derived, same signature, runtime (needs `virtual` in C++).

**Operator overloading** (C++ only, not Java): redefine `+`, `==` etc. for objects.

---

## 9. Virtual Functions & VTable

A **virtual function** enables **runtime polymorphism** — the correct overridden method is chosen based on the **actual object type**, not the pointer type.

```cpp
Shape *s = new Circle();
s->area();   // calls Circle::area() because area() is virtual
```
- Without `virtual`, `s->area()` would call `Shape::area()` (based on pointer type).
- Implemented via a **VTable (virtual table)** — an array of function pointers per class; each object holds a **vptr** to its class's vtable.

**Pure virtual function:** `virtual void draw() = 0;` — has no body, must be overridden. A class with ≥1 pure virtual function is an **abstract class** (cannot be instantiated).

> **Exam:** "Why virtual destructor?" → When deleting a derived object via a base pointer, a virtual destructor ensures the derived destructor runs (prevents resource leaks).

---

## 10. Abstract Class & Interface

**Abstract class:**
- Has at least one **pure virtual function** (C++) / `abstract` method (Java).
- **Cannot be instantiated**; used as a base to enforce a contract.
- Can have data members and concrete methods.

**Interface:**
- **C++:** a class with only pure virtual functions.
- **Java:** `interface` keyword; all methods abstract (pre-Java 8), only constants; a class `implements` it. Java 8+ allows `default`/`static` methods.

| Abstract Class | Interface (Java) |
|----------------|------------------|
| Can have implemented methods | (Traditionally) only abstract methods |
| Can have state (fields) | Constants only |
| Single inheritance | A class can implement **many** interfaces |
| "IS-A" | "CAN-DO" capability |

---

## 11. Static & Friend

- **Static member variable:** shared by all objects (one copy for the class). `static int count;`
- **Static member function:** belongs to the class, can access only static members; called via `ClassName::func()`.
- **Friend function/class (C++ only):** granted access to a class's private/protected members though not a member. Breaks encapsulation deliberately; not in Java.

```cpp
class Box {
    static int count;               // shared
    friend void show(Box);          // friend can access privates
};
```

---

## 12. Templates & Generics

Write **type-independent** code (generic programming).

**C++ template:**
```cpp
template <class T>
T maximum(T a, T b) { return (a > b) ? a : b; }
maximum(3, 5);        // int
maximum(2.5, 1.1);    // double
```
- Function templates & class templates (e.g., STL containers).

**Java generics:**
```java
class Box<T> { T value; }
Box<Integer> b = new Box<>();
List<String> list = new ArrayList<>();
```
- Java generics use **type erasure** (types removed at runtime).

---

## 13. STL (C++)

The **Standard Template Library** — reusable generic containers, algorithms, iterators.

**Containers:**
| Category | Examples | Notes |
|----------|----------|-------|
| **Sequence** | `vector`, `list`, `deque`, `array` | Ordered |
| **Associative** | `set`, `map`, `multiset`, `multimap` | Sorted (balanced BST) |
| **Unordered** | `unordered_set`, `unordered_map` | Hash-based, O(1) avg |
| **Adapters** | `stack`, `queue`, `priority_queue` | Restricted interface |

```cpp
vector<int> v = {3,1,2};
sort(v.begin(), v.end());        // algorithm
map<string,int> m; m["a"]=1;     // key→value
```
- **Iterators:** generalized pointers (`begin()`, `end()`).
- **Algorithms:** `sort`, `find`, `binary_search`, `lower_bound`, `accumulate`, `max_element`.

> **Exam:** `vector` = dynamic array (O(1) random access, amortized O(1) push_back). `map` = ordered (red-black tree, O(log n)); `unordered_map` = hash (O(1) avg).

---

## 14. Exception Handling

Handle runtime errors gracefully.

**C++:**
```cpp
try {
    if (b == 0) throw runtime_error("Divide by zero");
    result = a / b;
} catch (runtime_error &e) {
    cout << e.what();
} catch (...) { /* catch all */ }
```
**Java:**
```java
try { ... }
catch (ArithmeticException e) { ... }
finally { /* always runs (cleanup) */ }
```
- **`finally`** (Java) always executes — used to close resources.
- **Checked** (compile-time, must handle: `IOException`) vs **unchecked** (runtime: `NullPointerException`, `ArithmeticException`) exceptions in Java.
- `throw` (raise), `throws` (declare) in Java.

---

## 15. Java Specifics

- **Platform independent:** "Write Once, Run Anywhere" via **bytecode** run on the **JVM**.
- **JDK** (development kit) ⊃ **JRE** (runtime) ⊃ **JVM** (virtual machine).
- **Everything is a class** (no global functions); entry: `public static void main(String[] args)`.
- **No pointers** (references only), **no multiple class inheritance**, **automatic garbage collection**.
- **Primitive types:** byte, short, int, long, float, double, char, boolean.
- **Wrapper classes:** Integer, Double... (autoboxing/unboxing).
- **`final`** (constant/no-override/no-inherit), **`static`**, **`this`**, **`super`**.
- **String** is immutable; use `StringBuilder`/`StringBuffer` for mutability.
- **`==` vs `.equals()`:** `==` compares references; `.equals()` compares content.

| C++ | Java |
|-----|------|
| Pointers | References only |
| Multiple inheritance | Interfaces only |
| Manual memory (`delete`) | Garbage collection |
| Compiled to machine code | Compiled to bytecode (JVM) |
| Operator overloading | Not allowed |
| `friend`, destructors | None |

---

## 16. SOLID Principles

Five design principles for maintainable OOP (memory trick **"SOLID"**):

| Letter | Principle | Meaning |
|--------|-----------|---------|
| **S** | Single Responsibility | A class should have **one reason to change** (one job) |
| **O** | Open/Closed | Open for **extension**, closed for **modification** |
| **L** | Liskov Substitution | Subtypes must be substitutable for their base type |
| **I** | Interface Segregation | Many specific interfaces > one fat interface |
| **D** | Dependency Inversion | Depend on **abstractions**, not concrete classes |

> Each of these is a common one-line viva/short question. Memorize the letter → principle → one-line meaning.

---

## 17. Design Patterns

Reusable solutions to common design problems. **Three categories:**

**Creational** (object creation):
- **Singleton** — ensure only **one instance** exists (e.g., logger, DB connection).
  ```cpp
  class Singleton {
    static Singleton* instance;
    Singleton(){}
   public:
    static Singleton* get(){ if(!instance) instance=new Singleton(); return instance; }
  };
  ```
- **Factory** — create objects without exposing creation logic; return via a common interface.
- **Abstract Factory, Builder, Prototype.**

**Structural** (class/object composition):
- **Adapter** (interface conversion), **Decorator** (add behavior dynamically), **Facade** (simplified interface), **Proxy**, **Composite**.

**Behavioral** (object interaction):
- **Observer** — one-to-many; when subject changes, all observers are notified (e.g., event systems, MVC).
- **Strategy** — encapsulate interchangeable algorithms, select at runtime.
- **Iterator, Command, State, Template Method.**

> **Exam favorites:** Singleton (one instance), Factory (creation), Observer (notify dependents), Strategy (swap algorithms).

---

## 18. Architectural Patterns

- **MVC (Model-View-Controller):**
  - **Model** — data & business logic.
  - **View** — UI/presentation.
  - **Controller** — handles input, coordinates Model & View.
  - Benefit: separation of concerns; used in web frameworks (Laravel, Spring MVC, Django MTV).
- **Repository Pattern:** abstracts data access; the business layer talks to a repository interface, not the database directly → testable, swappable storage.
- **Dependency Injection (DI):** supply a class's dependencies from outside (constructor/setter) instead of creating them inside → loose coupling, testability. Core to Spring, ASP.NET, Angular.

```
MVC flow:
User → Controller → Model (data) → View (render) → User
```

---

# 📝 Chapter Question Bank

## ✅ 50 Multiple Choice Questions

**1.** OOP stands for:
A) Ordered Object Programming B) Object Oriented Programming C) Open Object Protocol D) Optimized Operation Processing
**Ans: B.**

**2.** The four pillars of OOP are (trick "A PIE"):
A) Abstraction, Polymorphism, Inheritance, Encapsulation B) Array, Pointer, Int, Enum C) ... D) ...
**Ans: A.**

**3.** A class is a:
A) Object B) Blueprint C) Function D) Variable
**Ans: B.**

**4.** Which occupies memory?
A) Class B) Object C) Blueprint D) Prototype
**Ans: B.**

**5.** A constructor has:
A) void return B) int return C) no return type D) any return
**Ans: C.**

**6.** Destructor name for class `Box`:
A) `Box()` B) `~Box()` C) `!Box()` D) `delBox()`
**Ans: B.**

**7.** Wrapping data + methods & hiding data is:
A) Inheritance B) Encapsulation C) Polymorphism D) Abstraction
**Ans: B.**

**8.** Showing only essential features, hiding complexity is:
A) Abstraction B) Encapsulation C) Overloading D) Overriding
**Ans: A.**

**9.** Inheritance represents which relationship?
A) HAS-A B) IS-A C) USES-A D) CAN-DO
**Ans: B.**

**10.** Function overloading is:
A) Runtime polymorphism B) Compile-time polymorphism C) Inheritance D) Encapsulation
**Ans: B.**

**11.** Function overriding is:
A) Compile-time B) Runtime polymorphism C) Overloading D) Abstraction
**Ans: B.**

**12.** Which keyword enables runtime polymorphism in C++?
A) static B) friend C) virtual D) const
**Ans: C.**

**13.** A pure virtual function is declared:
A) `virtual f();` B) `virtual f() = 0;` C) `static f();` D) `f() = null;`
**Ans: B.**

**14.** A class with a pure virtual function is:
A) Final B) Abstract C) Static D) Sealed
**Ans: B.**

**15.** Java achieves platform independence via:
A) Machine code B) Bytecode + JVM C) Assembly D) Pointers
**Ans: B.**

**16.** Java does NOT support:
A) Interfaces B) Multiple class inheritance C) Generics D) Overloading
**Ans: B.**

**17.** Which handles memory in Java?
A) Programmer B) Destructor C) Garbage collector D) `free()`
**Ans: C.**

**18.** `==` in Java compares:
A) Content B) References C) Length D) Types
**Ans: B.** (`.equals()` compares content.)

**19.** Default access of C++ `class` members:
A) public B) private C) protected D) global
**Ans: B.**

**20.** Which can a class implement multiple of (Java)?
A) Classes B) Interfaces C) Constructors D) Destructors
**Ans: B.**

**21.** Singleton pattern ensures:
A) Many instances B) One instance C) No instance D) Two instances
**Ans: B.**

**22.** Observer pattern is:
A) Creational B) Structural C) Behavioral D) Architectural
**Ans: C.**

**23.** Factory pattern is:
A) Creational B) Behavioral C) Structural D) None
**Ans: A.**

**24.** "S" in SOLID:
A) Static B) Single Responsibility C) Structural D) Strategy
**Ans: B.**

**25.** "Open for extension, closed for modification":
A) SRP B) OCP C) LSP D) DIP
**Ans: B.**

**26.** MVC's Model handles:
A) UI B) Input C) Data & logic D) Routing
**Ans: C.**

**27.** Dependency Injection promotes:
A) Tight coupling B) Loose coupling C) Global state D) Inheritance
**Ans: B.**

**28.** STL `vector` is a:
A) Linked list B) Dynamic array C) Tree D) Hash table
**Ans: B.**

**29.** STL `map` is implemented as:
A) Hash table B) Array C) Balanced BST D) Stack
**Ans: C.**

**30.** `unordered_map` average lookup:
A) O(n) B) O(log n) C) O(1) D) O(n²)
**Ans: C.**

**31.** Copy constructor takes:
A) No args B) A reference to same class C) An int D) Two objects
**Ans: B.**

**32.** Which is NOT a pillar of OOP?
A) Inheritance B) Compilation C) Polymorphism D) Encapsulation
**Ans: B.**

**33.** `protected` members are accessible in:
A) Only same class B) Same class + derived C) Anywhere D) Nowhere
**Ans: B.**

**34.** Which is C++ only (not Java)?
A) Interface B) Operator overloading C) Generics D) Inheritance
**Ans: B.**

**35.** Diamond problem arises in:
A) Single inheritance B) Multiple inheritance C) Encapsulation D) Templates
**Ans: B.**

**36.** `finally` block in Java:
A) Never runs B) Runs on error only C) Always runs D) Replaces catch
**Ans: C.**

**37.** JDK contains:
A) Only JVM B) JRE + dev tools C) Only compiler D) Only JRE
**Ans: B.**

**38.** Java String is:
A) Mutable B) Immutable C) Primitive D) A pointer
**Ans: B.**

**39.** Static member variable is:
A) Per object B) Shared by all objects C) Private always D) Local
**Ans: B.**

**40.** `friend` function can access:
A) Only public B) Private/protected members C) Nothing D) Static only
**Ans: B.**

**41.** Which pattern notifies dependents of change?
A) Singleton B) Factory C) Observer D) Adapter
**Ans: C.**

**42.** Strategy pattern lets you:
A) Create one instance B) Swap algorithms at runtime C) Convert interfaces D) Notify observers
**Ans: B.**

**43.** Abstract class in Java can have:
A) Only abstract methods B) Concrete + abstract methods C) No methods D) Only constants
**Ans: B.**

**44.** Interface represents:
A) IS-A B) HAS-A C) CAN-DO capability D) USES
**Ans: C.**

**45.** Templates enable:
A) Inheritance B) Generic programming C) Encapsulation D) Recursion
**Ans: B.**

**46.** Which resolves at compile time?
A) Overriding B) Overloading C) Virtual call D) Dynamic dispatch
**Ans: B.**

**47.** vptr points to:
A) Object B) VTable C) Stack D) Heap
**Ans: B.**

**48.** Which keyword calls the parent class (Java)?
A) this B) super C) base D) parent
**Ans: B.**

**49.** Encapsulation is best achieved by:
A) public data B) private data + getters/setters C) global variables D) friend functions
**Ans: B.**

**50.** "Depend on abstractions, not concretions" is:
A) SRP B) OCP C) LSP D) DIP
**Ans: D.**

---

## ✍️ 20 Short Questions
1. Define OOP; compare with procedural programming.
2. State the four pillars (with one line each).
3. Difference between class and object.
4. Explain access specifiers (public/private/protected).
5. What is a constructor? List its types.
6. Constructor vs destructor.
7. Encapsulation vs abstraction.
8. Explain inheritance and its types.
9. What is the diamond problem? How is it solved?
10. Overloading vs overriding.
11. Compile-time vs runtime polymorphism.
12. What is a virtual function? Why a virtual destructor?
13. Abstract class vs interface.
14. What are templates/generics? Give an example.
15. Name STL container categories with examples.
16. Explain exception handling (try/catch/finally).
17. Differentiate C++ and Java (5 points).
18. State the SOLID principles.
19. Explain Singleton, Factory, and Observer patterns.
20. What is MVC and Dependency Injection?

## 🧾 10 Long Questions
1. Explain the four pillars of OOP in depth with C++ examples.
2. Explain all types of inheritance with diagrams and the diamond problem's solution.
3. Explain polymorphism (compile-time & runtime) with overloading, overriding, and virtual functions/VTable.
4. Explain constructors (all types) and destructors with examples and the copy constructor.
5. Compare abstract classes and interfaces; explain abstraction & encapsulation.
6. Explain the SOLID principles with an example violating and fixing each.
7. Explain creational, structural, and behavioral design patterns with examples.
8. Explain STL containers, iterators, and algorithms with code.
9. Compare C++ and Java in detail (memory, inheritance, platform, etc.).
10. Explain MVC, Repository, and Dependency Injection with diagrams.

## 🎤 20 Viva Questions (answers)
1. **Class vs object?** Blueprint vs instance (object has memory).
2. **Four pillars?** Abstraction, Polymorphism, Inheritance, Encapsulation.
3. **Encapsulation vs abstraction?** Data hiding (mechanism) vs complexity hiding (design).
4. **Constructor return type?** None.
5. **Overloading vs overriding?** Same class diff params (compile-time) vs base/derived same signature (runtime).
6. **Why virtual function?** Runtime polymorphism / correct method via base pointer.
7. **Pure virtual & abstract class?** `=0` method; class can't be instantiated.
8. **Abstract class vs interface?** Abstract can have state/impl; interface is a pure contract.
9. **Multiple inheritance in Java?** Not for classes; via interfaces.
10. **Diamond problem?** Ambiguity from multiple inheritance; virtual inheritance solves.
11. **Static member?** Shared single copy per class.
12. **friend function?** Non-member with private access (C++).
13. **Java platform independence?** Bytecode + JVM.
14. **JDK vs JRE vs JVM?** Dev kit ⊃ runtime ⊃ virtual machine.
15. **`==` vs `.equals()`?** Reference vs content.
16. **Immutable String?** Content can't change after creation.
17. **Garbage collection?** JVM auto-reclaims unused objects.
18. **Singleton?** Exactly one instance globally.
19. **SOLID D?** Dependency Inversion — depend on abstractions.
20. **MVC?** Separates Model (data), View (UI), Controller (logic).

## 💻 Coding Exercises
1. Design a `BankAccount` class with encapsulation (private balance, deposit/withdraw with validation).
2. Implement inheritance: `Shape` base → `Circle`, `Rectangle` with virtual `area()`.
3. Demonstrate function overloading (`add` for int/double/3-args).
4. Demonstrate overriding + virtual function via base pointer.
5. Implement a Singleton logger.
6. Write a class template `Stack<T>` with push/pop.
7. Implement a simple Observer (Subject notifies Observers).
8. Java: create an interface `Payable` and two implementing classes.

## 🧩 Interview Questions
- Why is `String` immutable in Java, and what problems does it solve?
- When would you choose composition over inheritance? ("HAS-A vs IS-A")
- Explain how the VTable enables dynamic dispatch.
- How does Dependency Injection improve testability?
- Give a real project example where you'd apply the Strategy pattern.

---

# 📄 Cheat Sheet
```
PILLARS ("A PIE"): Abstraction, Polymorphism, Inheritance, Encapsulation
CLASS=blueprint(no mem)  OBJECT=instance(mem)
CONSTRUCTOR: same name, NO return type; types: default/param/copy
DESTRUCTOR: ~Class(), no args, cleanup; Java uses GC (no destructor)
ENCAPSULATION: private data + public getters/setters (data hiding)
ABSTRACTION: show essentials, hide complexity (abstract class/interface)
INHERITANCE (IS-A): single/multilevel/hierarchical/multiple/hybrid; diamond→virtual inh.
POLYMORPHISM: overloading(compile,same class,diff params) | overriding(runtime,virtual)
VIRTUAL FN: runtime dispatch via VTable+vptr; pure virtual (=0)→abstract class
INTERFACE(Java): CAN-DO, multiple allowed; ABSTRACT CLASS: IS-A, state+impl
SOLID: SingleResp, Open/Closed, Liskov, InterfaceSeg, DependencyInversion
PATTERNS: Singleton(1 instance) Factory(create) Observer(notify) Strategy(swap algo)
MVC: Model(data) View(UI) Controller(logic)
STL: vector(dyn array) map(BST,O(logn)) unordered_map(hash,O(1)) set stack queue pq
C++ vs JAVA: pointers|refs, multiple-inh|interfaces, manual|GC, machine|bytecode
JAVA: JDK⊃JRE⊃JVM; String immutable; ==ref .equals()content
```

# 🔁 Revision Notes
- Memorize "A PIE" and one-line each pillar.
- Class=blueprint, object=instance (memory).
- Constructor: no return type; destructor: `~`, cleanup; Java=GC.
- Encapsulation (hide data) ≠ Abstraction (hide complexity).
- Overloading (compile) vs Overriding (runtime, needs `virtual`).
- Virtual function + VTable = dynamic dispatch; pure virtual → abstract class.
- Abstract class vs interface differences.
- Java: bytecode+JVM, no multiple class inheritance, GC, immutable String, `==` vs `.equals()`.
- SOLID letters → principles → one-liners.
- Singleton/Factory/Observer/Strategy + MVC/DI.
- STL: vector/map/unordered_map complexities.

---
*End of Volume 3. Next: Volume 4 — Data Structures.*
