# 📘 OOPS Interview Preparation: Top 100 Questions for SDE Roles

Questions are ranked by **interview importance**. Related questions are merged where interviewers usually ask them together. Examples are mainly in **Java**, with **C++** and **Python** where the concept needs them.

| Tier | Questions | Focus | When to revise |
|---|---|---|---|
| 🔥 **Top 10** | Q1 to Q10 | Core concepts asked in almost any OOP round | The night before |
| ⭐ **Top 25** | Q11 to Q25 | Frequent follow-ups, patterns, first design question | 2 to 3 days before |
| 📗 **Top 50** | Q26 to Q50 | Depth, language behaviour, more design | 1 week before |
| 📚 **Top 100** | Q51 to Q100 | Advanced, niche and extra design practice | Full preparation |

**Legend:** 🔴 Question · 🔵 Polished answer · 🟢 TL;DR · 🟣 Key mappings

---

# 🔥 Top 10: Must-Know Questions

---

### 🔴 Q1: What is OOP? Explain the four pillars with a real example. How is it different from procedural programming?

**🔵 Polished answer:**

**Object-Oriented Programming** is a way of designing software around **objects**, each of which bundles **state** (data) with **behaviour** (methods that act on that data). The program becomes a set of objects collaborating with one another.

**The four pillars**, using a payment system:

1. **Encapsulation:** Keep data and the rules that protect it together. A `BankAccount` keeps `balance` private and only changes it through `deposit()` and `withdraw()`, so the balance can never silently become invalid.
2. **Abstraction:** Expose *what* something does and hide *how*. The checkout code calls `pay(amount)` without knowing about gateways, retries or encryption.
3. **Inheritance:** A class reuses and specialises another. `CreditCardPayment` extends `Payment`, representing an **is-a** relationship.
4. **Polymorphism:** One call, many behaviours. `payment.pay(500)` runs different code for a card, UPI or wallet.

```java
abstract class Payment {                          // Abstraction
    private final String id;                      // Encapsulation
    Payment(String id) { this.id = id; }
    String getId() { return id; }
    abstract void pay(int amount);
}

class UpiPayment extends Payment {                // Inheritance
    UpiPayment(String id) { super(id); }
    @Override void pay(int amount) { System.out.println("UPI: " + amount); }
}

class CardPayment extends Payment {
    CardPayment(String id) { super(id); }
    @Override void pay(int amount) { System.out.println("Card: " + amount); }
}

// Polymorphism: the caller does not care which subtype it holds
Payment p = new UpiPayment("T1");
p.pay(500);
```

**OOP vs procedural programming:**

| Aspect | Procedural | Object-oriented |
|---|---|---|
| Unit of design | Functions | Objects and classes |
| Data | Often passed around or global | Owned by objects |
| Adding a new type | Edit many `if`/`switch` blocks | Usually add a new class |
| Good fit | Scripts, small or algorithmic programs | Large systems with rich domain rules |

**Interview tip:** Finish by saying OOP is a tool for **managing change and complexity**, not a goal in itself.

**🟢 TL;DR:** OOP models software as objects holding data and behaviour. The pillars are encapsulation (protect), abstraction (simplify), inheritance (reuse) and polymorphism (vary behaviour).

**🟣 Key mappings:**
- Encapsulation → private data + controlled access
- Abstraction → what, not how
- Inheritance → is-a relationship
- Polymorphism → same call, different behaviour
- Procedural → function-centric · OOP → object-centric

---

### 🔴 Q2: What is the difference between a class and an object? What happens in memory when you write `new`?

**🔵 Polished answer:**

A **class** is a blueprint that defines fields and methods. An **object** is a concrete instance of that blueprint, with its own **identity**, **state** and **behaviour**.

```java
class Car {
    String colour;
    void drive() { System.out.println(colour + " car is driving"); }
}

Car a = new Car();   // one object
Car b = new Car();   // a second, independent object
Car c = a;           // NOT a new object, just another reference to a
```

**What `new Car()` does in Java:**

1. The class is loaded and initialised, if it has not been already.
2. Memory is allocated for the object, typically on the **heap**.
3. Fields get default values (`0`, `false`, `null`).
4. The constructor chain runs, parent first. Field initialisers run right after the parent constructor returns.
5. A **reference** to the object is returned and stored in the variable.

**Where things live:**

| Item | Typical location |
|---|---|
| Object and its instance fields | Heap |
| Local variables, including references | Stack |
| Method code and class metadata | Method area (Metaspace in HotSpot) |

Methods are **not duplicated** per object. All instances share the same method code, and each call receives the current object as `this`.

In **C++** you choose the location: `Car a;` creates an object with automatic storage, while `new Car()` creates it on the heap and you must release it (preferably through a smart pointer).

**🟢 TL;DR:** A class is the template, an object is a live instance. `new` allocates memory, initialises it, runs constructors and returns a reference.

**🟣 Key mappings:**
- Class → blueprint
- Object → instance with identity + state + behaviour
- Reference → handle to an object, not the object itself
- Heap → objects · Stack → local variables

---

### 🔴 Q3: Explain encapsulation vs abstraction. Is data hiding the same as encapsulation?

**🔵 Polished answer:**

Both hide something, but they solve **different problems**.

- **Abstraction** is a **design** concern. It decides *what* an object should offer to the outside world and leaves out irrelevant detail.
- **Encapsulation** is an **implementation** concern. It bundles data with the methods that manage it and *controls access*, so the object can protect its own rules (**invariants**).

**Car analogy:** The steering wheel and pedals are the abstraction. The sealed engine compartment is encapsulation.

```java
interface Account {                       // Abstraction: what it can do
    void withdraw(long amount);
    long balance();
}

class SavingsAccount implements Account { // Encapsulation: how it stays valid
    private long balance = 1000;

    public void withdraw(long amount) {
        if (amount <= 0 || amount > balance)
            throw new IllegalArgumentException("Invalid amount");
        balance -= amount;
    }

    public long balance() { return balance; }
}
```

| Point | Abstraction | Encapsulation |
|---|---|---|
| Question answered | What does it do? | How is it protected? |
| Level | Design | Implementation |
| Tools | Interfaces, abstract classes | Access modifiers, private fields |
| Benefit | Less complexity for the caller | Safety and freedom to change internals |

**Data hiding** is one part of encapsulation: making members inaccessible from outside. Encapsulation is broader, because it also means placing behaviour next to the data.

**Common trap:** A class with private fields and a public getter and setter for every one of them is only weakly encapsulated. Prefer meaningful operations such as `withdraw()` over `setBalance()`.

**🟢 TL;DR:** Abstraction hides complexity by showing only essentials. Encapsulation protects state by bundling it with controlled operations.

**🟣 Key mappings:**
- Abstraction → interface / contract
- Encapsulation → private state + public behaviour
- Data hiding → subset of encapsulation
- Invariant → rule that must always stay true

---

### 🔴 Q4: What is polymorphism? Compare compile-time and runtime polymorphism, and overloading vs overriding.

**🔵 Polished answer:**

**Polymorphism** means "many forms": the same name or interface behaves differently depending on the types involved.

**1. Compile-time (static) polymorphism:** the compiler decides which method to call. Examples are **method overloading**, C++ **operator overloading** and C++ **templates**.

**2. Runtime (dynamic) polymorphism:** the decision is made while the program runs, based on the **actual object**. It is achieved through **method overriding**.

| Point | Overloading | Overriding |
|---|---|---|
| Where | Usually same class (can also span parent and child) | Parent and child class |
| Signature | Same name, **different parameters** | Same name, **same parameters** |
| Return type | Can differ, but cannot be the only difference | Same or covariant |
| Binding | Compile time | Runtime |
| Depends on | Declared (static) types of arguments | Actual type of the receiver object |

**The classic tricky question:**

```java
class Animal { void sound() { System.out.println("..."); } }
class Dog extends Animal { @Override void sound() { System.out.println("Woof"); } }

class Printer {
    static void print(Animal a) { System.out.println("Animal version"); }
    static void print(Dog d)    { System.out.println("Dog version"); }
}

Animal x = new Dog();
x.sound();          // Woof            (overriding: actual object decides)
Printer.print(x);   // Animal version  (overloading: declared type decides)
```

**Why it matters:** Runtime polymorphism lets you add new types without editing the code that uses them, which is the base of most design patterns.

**Note:** In Java, `static`, `private` and `final` methods are not overridden. Fields are not polymorphic either.

**🟢 TL;DR:** Overloading is chosen by the compiler using declared parameter types. Overriding is chosen at runtime using the real object.

**🟣 Key mappings:**
- Compile time → overloading, static binding
- Runtime → overriding, dynamic dispatch
- Overload → different parameters
- Override → same signature in subclass
- `@Override` → compiler checks you really overrode

---

### 🔴 Q5: What is inheritance? What are its types, and what is the diamond problem?

**🔵 Polished answer:**

**Inheritance** lets a subclass acquire the members of a superclass and then extend or specialise them. Use it only when the subclass genuinely **is a** kind of the parent and can be used wherever the parent is expected.

**Types:**

| Type | Shape | Java classes | C++ |
|---|---|---|---|
| Single | B extends A | Yes | Yes |
| Multilevel | C extends B extends A | Yes | Yes |
| Hierarchical | B and C extend A | Yes | Yes |
| Multiple | C extends A and B | **No** | Yes |
| Hybrid | Combination of the above | Only through interfaces | Yes |

**The diamond problem:** `B` and `C` both derive from `A`, and `D` derives from both. Does `D` get one copy of `A` or two? Which override should it use?

**C++ solution:** virtual inheritance keeps a single shared base.

```cpp
struct A { int value = 0; };
struct B : virtual A {};
struct C : virtual A {};
struct D : B, C {};        // only one A inside D
```

**Java solution:** no multiple inheritance of classes. A class may implement many interfaces, and if two supply the same **default method**, the class must resolve it.

```java
interface Flyer   { default String move() { return "fly"; } }
interface Swimmer { default String move() { return "swim"; } }

class Duck implements Flyer, Swimmer {
    @Override public String move() {
        return Flyer.super.move() + " and " + Swimmer.super.move();
    }
}
```

**Python solution:** a deterministic **Method Resolution Order** (C3 linearisation).

**Drawbacks of inheritance:** tight coupling, deep fragile hierarchies, and subclasses depending on parent internals.

**🟢 TL;DR:** Inheritance models is-a and enables reuse. The diamond problem is ambiguity from two paths to one ancestor, solved by virtual inheritance (C++), interfaces with explicit overrides (Java) or MRO (Python).

**🟣 Key mappings:**
- `extends` → class inheritance
- `implements` → interface contract
- Diamond → ambiguity from shared ancestor
- C++ fix → `virtual` inheritance
- Java fix → override + `Interface.super.method()`

---

### 🔴 Q6: Abstract class vs interface: what is the difference and when would you use each?

**🔵 Polished answer:**

An **abstract class** is a partially implemented base class. An **interface** is a contract describing a capability that unrelated classes can promise to support.

| Feature (Java) | Abstract class | Interface |
|---|---|---|
| Instantiation | Not allowed | Not allowed |
| Methods | Abstract and concrete | Abstract, `default`, `static`, `private` (Java 9+) |
| Fields | Any kind, including instance state | Only `public static final` constants |
| Constructors | Yes | No |
| Inheritance | A class extends **one** | A class implements **many** |
| Method access | Any modifier (abstract methods cannot be `private`) | Public by default |

**Choose an abstract class when:**
- Subclasses share **state** or substantial code.
- They form a close family with a real is-a relationship.
- You want a fixed algorithm skeleton (Template Method).

**Choose an interface when:**
- You are defining a **capability**, such as `Comparable` or `Runnable`.
- Unrelated classes need to support it.
- You want loose coupling and easy testing.

```java
interface Notifier { void send(String msg); }          // capability

abstract class RetryingNotifier implements Notifier {  // shared behaviour
    public final void send(String msg) {
        for (int i = 0; i < 3; i++)
            if (trySend(msg)) return;
        throw new IllegalStateException("Send failed");
    }
    protected abstract boolean trySend(String msg);
}

class EmailNotifier extends RetryingNotifier {
    protected boolean trySend(String msg) { return true; }
}
```

**Follow-up: "Java 8 added default methods, so why keep abstract classes?"** Interfaces still cannot hold **instance state** or define constructors.

**In C++**, there is no `interface` keyword. A class containing only pure virtual functions (plus a virtual destructor) plays that role.

**🟢 TL;DR:** Abstract class = shared identity, state and code. Interface = a contract or capability, and a class can have many.

**🟣 Key mappings:**
- Abstract class → is-a + shared state
- Interface → can-do
- `default` method → interface evolution without breaking implementers
- C++ interface → all pure virtual functions

---

### 🔴 Q7: Explain the SOLID principles with examples.

**🔵 Polished answer:**

SOLID is five design principles that make code easier to change.

**S: Single Responsibility Principle**
A class should have **one reason to change**. An `Invoice` should not calculate totals, print PDFs and write to the database. Split it into `Invoice`, `InvoicePrinter` and `InvoiceRepository`.

**O: Open/Closed Principle**
Open for **extension**, closed for **modification**. Instead of adding another `if` for each discount type, add a new class.

```java
interface Discount { double apply(double price); }
class FestivalDiscount implements Discount {
    public double apply(double p) { return p * 0.8; }
}
class Checkout {
    double total(double price, Discount d) { return d.apply(price); }
}
```

**L: Liskov Substitution Principle**
A subtype must work anywhere the base type works, **without surprising the caller**. A `Penguin` extending a `Bird` that promises `fly()` breaks this.

**I: Interface Segregation Principle**
Do not force clients to depend on methods they do not use. Split a fat `Machine` interface into `Printer`, `Scanner` and `Fax`.

**D: Dependency Inversion Principle**
High-level code should depend on **abstractions**, not concrete details.

```java
interface MessageSender { void send(String msg); }

class OrderService {
    private final MessageSender sender;
    OrderService(MessageSender sender) { this.sender = sender; } // injected
    void placeOrder() { sender.send("Order placed"); }
}
```

**Balanced view:** Apply SOLID where change is likely. Creating an interface for every class adds indirection with no benefit.

**🟢 TL;DR:** One responsibility, extend without editing, safe substitution, small interfaces, depend on abstractions.

**🟣 Key mappings:**
- SRP → one reason to change
- OCP → add classes, not `if` branches
- LSP → subtype honours parent contract
- ISP → small focused interfaces
- DIP → depend on abstraction → enables dependency injection

---

### 🔴 Q8: Composition vs inheritance: why is "favour composition over inheritance" advised?

**🔵 Polished answer:**

- **Inheritance** reuses behaviour through an **is-a** relationship.
- **Composition** reuses behaviour through a **has-a** relationship, where one object holds another and delegates work to it.

**The problem with inheritance: class explosion.** Robots that walk or fly, and talk or stay silent, quickly lead to `WalkingTalkingRobot`, `FlyingSilentRobot` and so on.

**Composition solves it:**

```java
interface Movement { void move(); }
interface Voice    { void speak(); }

class Robot {
    private Movement movement;
    private final Voice voice;

    Robot(Movement m, Voice v) { movement = m; voice = v; }

    void act() { movement.move(); voice.speak(); }
    void setMovement(Movement m) { movement = m; }  // change at runtime
}
```

| Point | Inheritance | Composition |
|---|---|---|
| Coupling | Tight, to parent internals | Loose, through interfaces |
| Flexibility | Fixed at compile time | Swappable at runtime |
| Testing | Harder | Easy to mock parts |
| Boilerplate | Little | Some delegation code |

**Real Java example:** `java.util.Stack` extends `Vector`, so callers can insert into the middle of a "stack". Composition would have exposed only stack operations.

**When inheritance is still right:** a true is-a relationship, a stable base class designed for extension, and full substitutability.

**🟢 TL;DR:** Composition is more flexible and less coupled. Inherit only for genuine, substitutable is-a relationships.

**🟣 Key mappings:**
- Inheritance → is-a → compile-time binding
- Composition → has-a → runtime flexibility
- Delegation → forward work to a held object
- Class explosion → use composition / Strategy

---

### 🔴 Q9: How does runtime polymorphism work internally? Explain dynamic dispatch, vtable and vptr.

**🔵 Polished answer:**

**Dynamic dispatch** means selecting the method implementation at runtime based on the object's actual class.

**Typical C++ implementation** (common to major compilers, though the standard does not require it):

- Each class with virtual functions has a **vtable**, a table of function addresses.
- Each object of such a class stores a hidden **vptr** pointing to its class's vtable.
- A virtual call follows: **object → vptr → vtable slot → function**.

```cpp
struct Shape {
    virtual double area() const { return 0; }
    virtual ~Shape() = default;
};

struct Circle : Shape {
    double r = 1;
    double area() const override { return 3.14159 * r * r; }
};

Shape* s = new Circle();
s->area();    // calls Circle::area through the vtable
delete s;     // safe because the destructor is virtual
```

**Cost:**
- One extra pointer per object.
- An extra memory lookup per call.
- Virtual calls are harder to inline.

**In Java**, instance methods are virtual by default. The JVM uses similar method tables, and the **JIT compiler** can often **devirtualise** and inline a call when it sees only one or two implementations.

**Follow-up: Why does a virtual call inside a C++ constructor not reach the derived class?** While the base constructor runs, the derived part does not exist yet, so the object behaves as the base type. Java behaves differently: it *does* call the override, possibly before the subclass fields are initialised.

**🟢 TL;DR:** The object carries a pointer to its class's method table, and virtual calls are resolved through it at runtime.

**🟣 Key mappings:**
- vtable → one per polymorphic class
- vptr → one per object (more with multiple inheritance)
- `virtual` → opt in to dynamic dispatch (C++)
- Java → virtual by default
- JIT devirtualisation → removes dispatch overhead

---

### 🔴 Q10: What is the Singleton pattern? Write a thread-safe version. Why is it sometimes called an anti-pattern?

**🔵 Polished answer:**

A **Singleton** ensures a class has **only one instance** (per class loader in Java) and provides a global access point. Typical uses are configuration registries and logging managers.

**Option 1: Initialisation-on-demand holder** (lazy and thread-safe)

```java
public class Config {
    private Config() {}

    private static class Holder {
        static final Config INSTANCE = new Config();
    }

    public static Config getInstance() { return Holder.INSTANCE; }
}
```

The JVM guarantees class initialisation is thread-safe, and `Holder` is initialised only when first used.

**Option 2: Double-checked locking**

```java
public class Cache {
    private static volatile Cache instance;   // volatile is essential
    private Cache() {}

    public static Cache getInstance() {
        if (instance == null) {
            synchronized (Cache.class) {
                if (instance == null) instance = new Cache();
            }
        }
        return instance;
    }
}
```

Without `volatile`, another thread could see a reference to a **partially constructed** object.

**Option 3: Enum**, which also resists reflection and serialization attacks.

```java
public enum Registry { INSTANCE; }
```

**C++:** a function-local static is thread-safe since C++11.

```cpp
static Logger& instance() { static Logger log; return log; }
```

**Why it is criticised:**
- It is effectively **global state**.
- Dependencies become **hidden**.
- Unit tests become order-dependent and hard to mock.
- It mixes two responsibilities: business logic and lifecycle control.

**Better alternative:** create one instance at application start-up and **inject** it where needed.

**🟢 TL;DR:** One instance with global access. Use the holder or enum form for thread safety, and prefer dependency injection when testability matters.

**🟣 Key mappings:**
- Private constructor → no outside `new`
- `volatile` → visibility + ordering
- Holder class → lazy + lock-free
- Enum → reflection and serialization safe
- Downside → global state

---

# ⭐ Top 25: Questions 11 to 25

---

### 🔴 Q11: How do you approach a low-level design (OOD) question? Design a parking lot.

**🔵 Polished answer:**

**A repeatable approach:**

1. **Clarify requirements:** vehicle types, multiple floors, pricing rules, multiple gates.
2. **Identify entities** (nouns) and **actions** (verbs).
3. **Define relationships** between classes.
4. **Isolate what changes**, such as pricing and spot allocation, behind interfaces.
5. **Walk through the main flows** and discuss edge cases and concurrency.

**Core classes:**

| Class | Responsibility |
|---|---|
| `ParkingLot` | Holds floors; entry and exit operations |
| `Floor` | Holds spots |
| `ParkingSpot` | Type and occupancy |
| `Vehicle` | Plate number and type |
| `Ticket` | Entry time, spot, vehicle |
| `SpotAllocator` | Strategy for choosing a spot |
| `PricingStrategy` | Strategy for calculating the fee |

```java
enum VehicleType { BIKE, CAR, TRUCK }

record Vehicle(String plate, VehicleType type) {}

class ParkingSpot {
    private final VehicleType type;
    private Vehicle vehicle;

    ParkingSpot(VehicleType type) { this.type = type; }

    synchronized boolean tryPark(Vehicle v) {
        if (vehicle != null || v.type() != type) return false;
        vehicle = v;
        return true;
    }

    synchronized void release() { vehicle = null; }
}

record Ticket(Vehicle vehicle, ParkingSpot spot, java.time.Instant entry) {}

interface PricingStrategy {
    long fee(Ticket t, java.time.Instant exit);
}
```

**Points that impress interviewers:**
- **Concurrency:** two gates must not assign the same spot, so checking and occupying must be atomic.
- **Extensibility:** an EV spot or weekend pricing should need a new class, not edits everywhere.
- **Efficiency:** keep a queue of free spots per type instead of scanning every floor.

**🟢 TL;DR:** Clarify, find entities, assign responsibilities, put variable rules behind interfaces, then handle concurrency.

**🟣 Key mappings:**
- Nouns → classes · Verbs → methods
- Pricing / allocation → Strategy
- Fixed categories → enum
- Shared spot → atomic check-and-set

---

### 🔴 Q12: Explain association, aggregation and composition.

**🔵 Polished answer:**

All three describe how objects are related. They differ in **ownership** and **lifetime**.

- **Association:** objects know about or use each other. Example: a `Doctor` and a `Patient`.
- **Aggregation:** a weak **has-a**. The part can live without the whole. Example: a `Team` has `Player`s.
- **Composition:** a strong **part-of**. The whole owns the part's lifecycle. Example: a `House` has `Room`s.

```java
class Team {                              // Aggregation
    private final List<Player> players;
    Team(List<Player> players) { this.players = players; } // created outside
}

class House {                             // Composition
    private final List<Room> rooms = new ArrayList<>();
    House() { rooms.add(new Room("Kitchen")); }           // created and owned inside
}
```

| Type | Ownership | Part survives the whole? | UML symbol |
|---|---|---|---|
| Association | None | Yes | Plain line |
| Aggregation | Weak | Yes | Hollow diamond |
| Composition | Strong | No | Filled diamond |

In languages with garbage collection, composition is a **design intent**: do not leak references to owned parts.

**Related:** **Dependency** is the weakest link, where a class only uses another as a parameter or local variable.

**🟢 TL;DR:** Association = knows, aggregation = has (independent), composition = owns (dies together).

**🟣 Key mappings:**
- Association → uses
- Aggregation → has-a, shared lifetime not required
- Composition → part-of, same lifetime
- Dependency → temporary use

---

### 🔴 Q13: What is a constructor? Explain its types, constructor chaining and the copy constructor.

**🔵 Polished answer:**

A **constructor** initialises a new object. It has the class's name and no return type.

**Types:**
- **Default:** generated by the compiler only if you declare no constructor.
- **No-argument:** written by you, takes no parameters.
- **Parameterized:** takes values to set initial state.
- **Copy:** creates an object from another of the same class. Built into C++; written manually in Java.

```java
class User {
    private final String name;
    private final int age;

    User()                      { this("Guest"); }          // chaining
    User(String name)           { this(name, 18); }
    User(String name, int age)  { this.name = name; this.age = age; }
    User(User other)            { this(other.name, other.age); } // copy
}
```

**Constructor chaining:**
- `this(...)` calls another constructor of the same class.
- `super(...)` calls a parent constructor.
- If you write neither, the compiler inserts `super()`.

**Order:** parents are constructed **before** children. In C++, destruction happens in the reverse order.

**Common trap:** If you add a parameterized constructor, the compiler **no longer generates** a default one, so `new User()` fails unless you declare it.

**🟢 TL;DR:** Constructors establish a valid initial state. Chaining avoids duplicated setup, and parents initialise first.

**🟣 Key mappings:**
- `this()` → same class
- `super()` → parent class
- Copy constructor → new object from existing one
- Parameterized declared → no automatic default

---

### 🔴 Q14: What does `static` mean? Explain static variables, methods, blocks and nested classes.

**🔵 Polished answer:**

A `static` member belongs to the **class**, not to any single object.

| Member | Meaning |
|---|---|
| Static variable | One copy shared by all instances |
| Static method | Called on the class; has no `this` |
| Static block | Runs once, at class initialisation |
| Static nested class | Nested type with no link to an outer instance |

```java
class Counter {
    private static int total;          // shared
    private int mine;                  // per object

    static { total = 0; }              // runs once

    void increment() { mine++; total++; }
    static int total() { return total; }
}
```

**Rules:**
- A static method cannot directly access instance members, because there may be no object.
- Static methods are **hidden**, not overridden.
- `main` is static so it can be launched without creating an object first.

**Risks:** mutable static state behaves like a global. It can cause race conditions, hidden dependencies and flaky tests. Note that `total++` above is **not thread-safe**; use `AtomicInteger` if threads share it.

**🟢 TL;DR:** Static means class-level and shared. Use it for constants, utilities and factories, and be careful with mutable static state.

**🟣 Key mappings:**
- Static variable → one per class
- Static method → no `this`, no overriding
- Static block → one-time setup
- Mutable static → global state risk

---

### 🔴 Q15: Explain access modifiers.

**🔵 Polished answer:**

Access modifiers control **visibility**, which is how encapsulation is enforced.

**Java:**

| Modifier | Same class | Same package | Subclass (other package) | Everywhere |
|---|---|---|---|---|
| `private` | Yes | No | No | No |
| default (no keyword) | Yes | Yes | No | No |
| `protected` | Yes | Yes | Yes* | No |
| `public` | Yes | Yes | Yes | Yes |

*A subclass in another package can use a protected member only through itself or its own subtypes, not through an arbitrary parent reference.

**C++:**
- `private`, `protected`, `public` for members.
- `friend` grants special access.
- Inheritance can itself be public, protected or private.
- Default is `private` for `class` and `public` for `struct`.

**Python** has no enforced modifiers: `_name` is a convention for internal use, and `__name` triggers name mangling.

**Best practice:** start with the **most restrictive** level and widen only when needed. Every public member is a promise you must maintain.

**🟢 TL;DR:** `private` is the narrowest, `public` the widest. Expose as little as possible.

**🟣 Key mappings:**
- `private` → class only
- default → package only
- `protected` → package + subclasses
- `public` → all
- Least privilege → safer refactoring

---

### 🔴 Q16: Shallow copy vs deep copy: what is the difference?

**🔵 Polished answer:**

- A **shallow copy** creates a new outer object but copies **references** to nested objects, so both share them.
- A **deep copy** also duplicates the nested mutable objects, so the two are independent.

```java
class Address {
    String city;
    Address(String city) { this.city = city; }
    Address(Address o)   { this.city = o.city; }
}

class Person {
    String name;
    Address address;
    Person(String n, Address a) { name = n; address = a; }

    Person shallowCopy() { return new Person(name, address); }
    Person deepCopy()    { return new Person(name, new Address(address)); }
}

Person p = new Person("Asha", new Address("Pune"));
Person s = p.shallowCopy();
Person d = p.deepCopy();

p.address.city = "Delhi";
// s.address.city is "Delhi"  (shared)
// d.address.city is "Pune"   (independent)
```

**Ways to deep copy:** copy constructors, factory methods, or serialize and deserialize (simple to write but slow).

**Points to mention:**
- Immutable objects such as `String` can safely be shared.
- `Object.clone()` is shallow by default.
- In C++, the compiler-generated copy is member-wise, so a raw owning pointer leads to a **double delete**.

**🟢 TL;DR:** Shallow shares nested objects; deep duplicates them.

**🟣 Key mappings:**
- Assignment → no copy, same object
- Shallow → new outer, shared inner
- Deep → new outer, new inner
- Immutable field → safe to share

---

### 🔴 Q17: Explain the Factory Method and Abstract Factory patterns.

**🔵 Polished answer:**

Factories separate **object creation** from **object use**, so callers do not depend on concrete classes.

**Simple factory** (a common idiom, not one of the Gang of Four patterns):

```java
interface Notification { void send(String msg); }

class NotificationFactory {
    static Notification create(String type) {
        return switch (type) {
            case "EMAIL" -> msg -> System.out.println("Email: " + msg);
            case "SMS"   -> msg -> System.out.println("SMS: " + msg);
            default -> throw new IllegalArgumentException(type);
        };
    }
}
```

**Factory Method:** a superclass declares a creation method and **subclasses decide** which product to create.

```java
abstract class Dialog {
    abstract Button createButton();            // factory method
    void render() { createButton().draw(); }
}
class WindowsDialog extends Dialog {
    Button createButton() { return new WindowsButton(); }
}
```

**Abstract Factory:** an interface that creates a **family of related objects** that must match.

```java
interface UIFactory {
    Button createButton();
    Checkbox createCheckbox();
}
// implementations: WindowsUIFactory, MacUIFactory
```

| Point | Factory Method | Abstract Factory |
|---|---|---|
| Creates | One product | A family of products |
| Mechanism | Inheritance | Composition |
| Adding a new family | New creator subclass | New factory class |
| Adding a new product kind | Minor | Must change the factory interface |

**🟢 TL;DR:** Factory Method lets subclasses pick one product. Abstract Factory builds a consistent family.

**🟣 Key mappings:**
- Factory → hide `new`
- Factory Method → one product, overridden
- Abstract Factory → product family
- Benefit → DIP + OCP

---

### 🔴 Q18: What are virtual functions, pure virtual functions and virtual destructors?

**🔵 Polished answer:**

These are C++ concepts that control runtime polymorphism.

- A **virtual function** can be overridden, and the call is resolved using the object's **runtime type**.
- A **pure virtual function** (`= 0`) makes the class **abstract**. Derived classes must override it to be instantiable.
- A **virtual destructor** ensures that deleting through a base pointer runs the derived destructor too.

```cpp
struct Stream {
    virtual void write(const char* data) = 0;   // pure virtual
    virtual ~Stream() = default;                // virtual destructor
};

struct FileStream : Stream {
    void write(const char* data) override { /* ... */ }
    ~FileStream() override { /* close file */ }
};

Stream* s = new FileStream();
delete s;   // ~FileStream, then ~Stream
```

**Without** the virtual destructor, this `delete` is **undefined behaviour**, often seen as a resource leak.

**Extra points:**
- Use `override` so the compiler catches signature mistakes.
- A pure virtual function may still have a definition.
- **Rule of thumb:** a base destructor should be public and virtual, or protected and non-virtual.

**🟢 TL;DR:** `virtual` enables overriding at runtime, `= 0` forces implementation, and a virtual destructor makes polymorphic deletion safe.

**🟣 Key mappings:**
- `virtual` → dynamic dispatch
- `= 0` → abstract class
- `override` → compile-time check
- Virtual destructor → full clean-up

---

### 🔴 Q19: What are coupling and cohesion?

**🔵 Polished answer:**

- **Cohesion** measures how closely the responsibilities **inside** one module belong together.
- **Coupling** measures how much one module **depends on** another.

The goal is **high cohesion and low coupling**.

**Bad example:** a `Utils` class that sends emails, parses dates and calculates tax has low cohesion.

**Tight coupling:**

```java
class ReportService {
    private final MySqlDatabase db = new MySqlDatabase(); // stuck with MySQL
}
```

**Loose coupling:**

```java
class ReportService {
    private final ReportRepository repo;                  // interface
    ReportService(ReportRepository repo) { this.repo = repo; }
}
```

**How to reduce coupling:** depend on interfaces, inject dependencies, publish events, and do not reach into another object's internals.

**How to raise cohesion:** apply the Single Responsibility Principle and keep behaviour next to the data it uses.

**Why it matters:** changes stay local, testing becomes easier, and teams can work independently.

**🟢 TL;DR:** A class should do one related job well and know as little as possible about others.

**🟣 Key mappings:**
- High cohesion → focused class
- Low coupling → depends on contracts
- God class → low cohesion
- `new` of a concrete dependency → tight coupling

---

### 🔴 Q20: Explain the Liskov Substitution Principle with the Rectangle and Square problem.

**🔵 Polished answer:**

**LSP:** code that works with a base type must keep working correctly when given any subtype.

Mathematically a square is a rectangle, but a **mutable** `Square` is not a behavioural subtype of a mutable `Rectangle`.

```java
class Rectangle {
    protected int w, h;
    void setWidth(int w)  { this.w = w; }
    void setHeight(int h) { this.h = h; }
    int area() { return w * h; }
}

class Square extends Rectangle {
    @Override void setWidth(int s)  { w = h = s; }
    @Override void setHeight(int s) { w = h = s; }
}

void test(Rectangle r) {
    r.setWidth(5);
    r.setHeight(4);
    assert r.area() == 20;   // fails for Square: area is 16
}
```

**Rules a subtype should follow:**
- Do **not strengthen** preconditions (demand more from the caller).
- Do **not weaken** postconditions (promise less).
- Preserve the parent's **invariants**.
- Do not throw unexpected new exceptions.

**Fix:** make both immutable implementations of a `Shape` interface with an `area()` method.

**Warning signs:** overrides that throw `UnsupportedOperationException`, empty overrides, and `instanceof` checks in client code.

**🟢 TL;DR:** Inheritance is about **behaviour**, not real-world wording. A subtype must keep the parent's promises.

**🟣 Key mappings:**
- Preconditions → same or weaker
- Postconditions → same or stronger
- Invariants → preserved
- `UnsupportedOperationException` → possible LSP violation

---

### 🔴 Q21: What is the difference between Dependency Inversion, Inversion of Control and Dependency Injection?

**🔵 Polished answer:**

| Term | What it is | Meaning |
|---|---|---|
| **DIP** | Design principle | High-level and low-level modules depend on abstractions |
| **IoC** | Broad idea | A framework controls the flow and calls your code |
| **DI** | Technique | Dependencies are supplied from outside |

**Types of injection:**

```java
class OrderService {
    private final PaymentGateway gateway;

    OrderService(PaymentGateway gateway) {   // constructor injection (preferred)
        this.gateway = gateway;
    }
}
```

- **Constructor injection:** dependencies are mandatory, can be `final`, and are visible.
- **Setter injection:** for optional or changeable dependencies.
- **Field injection:** concise, but hides dependencies and complicates testing.

**Testing benefit:**

```java
// PaymentGateway has a single method: boolean charge(int amount)
OrderService service = new OrderService(amount -> true);  // fake gateway
```

A **DI container**, such as Spring, automates the wiring, but DI works perfectly well without any framework.

**🟢 TL;DR:** DIP is the principle, IoC is the general inversion of who is in charge, and DI is a concrete way to hand a class what it needs.

**🟣 Key mappings:**
- DIP → depend on interfaces
- IoC → "the framework calls you"
- DI → pass dependencies in
- Spring → IoC container

---

### 🔴 Q22: Explain the Strategy pattern.

**🔵 Polished answer:**

**Strategy** defines a family of interchangeable algorithms, puts each in its own class, and lets the client choose one at **runtime**.

**Without it**, you get growing conditionals:

```java
if (type.equals("CARD")) { /* ... */ }
else if (type.equals("UPI")) { /* ... */ }
else if (type.equals("WALLET")) { /* ... */ }
```

**With it:**

```java
interface PaymentStrategy { void pay(int amount); }

class UpiStrategy implements PaymentStrategy {
    public void pay(int amount) { System.out.println("UPI " + amount); }
}

class Cart {
    private PaymentStrategy strategy;
    void setStrategy(PaymentStrategy s) { strategy = s; }
    void checkout(int amount) { strategy.pay(amount); }
}
```

**Real examples:** `Comparator` passed to `sort`, compression codecs, routing algorithms.

**Benefits:** follows OCP, each algorithm is testable alone, and behaviour can change at runtime.

**Trade-off:** more classes, and the client must know which strategy to pick. For tiny variations, a lambda is enough.

**🟢 TL;DR:** Replace conditional algorithm selection with interchangeable objects behind one interface.

**🟣 Key mappings:**
- Context → `Cart`
- Strategy → interface
- Concrete strategy → `UpiStrategy`
- `Comparator` → everyday Strategy

---

### 🔴 Q23: Explain the Observer pattern.

**🔵 Polished answer:**

**Observer** sets up a **one-to-many** dependency: when a **subject** changes, all registered **observers** are notified.

```java
interface OrderObserver { void onStatusChange(String status); }

class Order {
    private final List<OrderObserver> observers = new CopyOnWriteArrayList<>();

    void subscribe(OrderObserver o)   { observers.add(o); }
    void unsubscribe(OrderObserver o) { observers.remove(o); }

    void setStatus(String status) {
        observers.forEach(o -> o.onStatusChange(status));
    }
}

Order order = new Order();
order.subscribe(s -> System.out.println("Email: " + s));
order.subscribe(s -> System.out.println("SMS: " + s));
order.setStatus("SHIPPED");
```

**Used in:** UI event listeners, reactive libraries, domain events.

**Push vs pull:** the subject can send the data (push) or only signal, letting observers query it (pull).

**Pitfalls:**
- Forgetting to unsubscribe causes **memory leaks**.
- One slow or failing observer can affect the others.
- Do not rely on notification order.

**Observer vs publish-subscribe:** in Observer the subject holds its observers directly. In pub-sub a **broker** sits between them.

**🟢 TL;DR:** Subscribers are automatically told when a subject changes, keeping the two loosely coupled.

**🟣 Key mappings:**
- Subject → publisher of change
- Observer → listener
- Pub-sub → adds a broker
- Leak risk → missing unsubscribe

---

### 🔴 Q24: What is the difference between `==` and `equals()`? Explain the `equals()` and `hashCode()` contract.

**🔵 Polished answer:**

- `==` compares primitive **values**, or whether two references point to the **same object**.
- `equals()` compares **logical equality**. The default in `Object` behaves like `==` until overridden.

**The contract:**
1. If `a.equals(b)` is true, then `a.hashCode() == b.hashCode()` **must** be true.
2. Equal hash codes do **not** imply equality (collisions are allowed).
3. `equals()` must be reflexive, symmetric, transitive, consistent, and return false for `null`.

```java
final class Point {
    private final int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }

    @Override public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Point p)) return false;
        return x == p.x && y == p.y;
    }

    @Override public int hashCode() { return Objects.hash(x, y); }
}
```

**What breaks otherwise:** if you override only `equals()`, a `HashSet` may store two "equal" points, and `HashMap.get()` may fail to find a key.

**Another trap:** never mutate fields used in `hashCode()` while the object is a key in a map.

**🟢 TL;DR:** `==` checks identity, `equals()` checks meaning, and equal objects must have equal hash codes.

**🟣 Key mappings:**
- Identity → `==`
- Equality → `equals()`
- Bucket selection → `hashCode()`
- Mutable key → lost entry

---

### 🔴 Q25: What is an immutable class? How do you create one?

**🔵 Polished answer:**

An **immutable** object cannot change its observable state after construction.

**Recipe:**
1. Make the class `final` (or control subclassing).
2. Make fields `private final`.
3. Provide no setters.
4. Set everything in the constructor.
5. **Defensively copy** mutable inputs and never expose mutable internals.

```java
public final class Student {
    private final String name;
    private final List<String> courses;

    public Student(String name, List<String> courses) {
        this.name = name;
        this.courses = List.copyOf(courses);   // unmodifiable copy
    }

    public String name() { return name; }
    public List<String> courses() { return courses; }

    public Student withName(String newName) {  // returns a new object
        return new Student(newName, courses);
    }
}
```

**Benefits:** thread-safe to share, safe as `HashMap` keys, easy to reason about, and cacheable.

**Cost:** extra object creation. A **Builder** or a mutable helper such as `StringBuilder` can reduce it.

**Trap:** `final` on a field only stops reassignment. A `final List` can still be modified. Records are also only **shallowly** immutable.

**🟢 TL;DR:** No setters, final fields, defensive copies; changes produce new objects.

**🟣 Key mappings:**
- `final` reference → not an immutable object
- `List.copyOf` → defensive copy
- `String` → classic immutable
- Immutability → thread safety

---

# 📗 Top 50: Questions 26 to 50

---

### 🔴 Q26: What are design patterns? What are the main categories?

**🔵 Polished answer:**

A **design pattern** is a proven, reusable **approach** to a recurring design problem. It is a template for structuring code, not a library you import.

The classic "Gang of Four" book describes 23 patterns in three groups:

| Category | Concern | Examples |
|---|---|---|
| **Creational** | How objects are created | Singleton, Factory Method, Abstract Factory, Builder, Prototype |
| **Structural** | How objects are combined | Adapter, Decorator, Facade, Proxy, Composite, Bridge, Flyweight |
| **Behavioural** | How objects communicate | Strategy, Observer, Command, State, Template Method, Iterator |

**Benefits:** shared vocabulary and tested trade-offs.

**Caution:** forcing patterns onto simple problems is over-engineering. Start with the problem, then pick the pattern.

**🟢 TL;DR:** Patterns are reusable solutions grouped into creational, structural and behavioural.

**🟣 Key mappings:**
- Creational → making objects
- Structural → assembling objects
- Behavioural → interaction between objects

---

### 🔴 Q27: What are `this` and `super`?

**🔵 Polished answer:**

- `this` refers to the **current object**.
- `super` gives access to the **parent class's** members and constructors from within a subclass.

```java
class Vehicle {
    int speed = 80;
    void start() { System.out.println("Vehicle start"); }
}

class Bike extends Vehicle {
    int speed = 60;

    @Override void start() {
        super.start();                         // reuse parent behaviour
        System.out.println(this.speed);        // 60
        System.out.println(super.speed);       // 80
    }
}
```

**Uses of `this`:** resolve field/parameter name clashes, call another constructor, pass the current object, return it for method chaining.

**Rules:** neither is available in a static context. `super` is not a separate object; it is the same object viewed through the parent's implementation.

**🟢 TL;DR:** `this` is me; `super` is my parent's version of things.

**🟣 Key mappings:**
- `this.x` → current object's field
- `this()` → sibling constructor
- `super.m()` → parent method, no dynamic dispatch
- Static context → neither allowed

---

### 🔴 Q28: What are the rules of method overriding? What is a covariant return type?

**🔵 Polished answer:**

**Java rules:**
1. Same method name and parameter types.
2. Return type must be the same, or a **subtype** for reference types (**covariant**).
3. Access cannot be **more restrictive** (`public` cannot become `protected`).
4. Cannot add new or broader **checked exceptions**.
5. `final` methods cannot be overridden.
6. `private` methods and constructors are not overridden; `static` methods are hidden.

```java
class Animal {
    Animal reproduce() { return new Animal(); }
}

class Cat extends Animal {
    @Override
    public Cat reproduce() { return new Cat(); }  // covariant and wider access
}
```

**Why these rules exist:** they keep substitution safe. A caller using the parent type must not receive a surprising type, lose access or face a new checked exception.

**🟢 TL;DR:** An override may promise more (narrower return, wider access) but never less.

**🟣 Key mappings:**
- Return type → same or narrower
- Access → same or wider
- Checked exceptions → same, narrower or none
- Covariance → subtype return

---

### 🔴 Q29: Can static or private methods be overridden? What is method hiding?

**🔵 Polished answer:**

**No.**

- A **static** method in a subclass with the same signature **hides** the parent's. The call is resolved by the **reference type** at compile time.
- A **private** method is invisible to subclasses, so a same-named method there is simply a new, unrelated method.

```java
class P {
    static String s() { return "P static"; }
    String i()        { return "P instance"; }
}
class C extends P {
    static String s() { return "C static"; }     // hiding
    @Override String i() { return "C instance"; } // overriding
}

P obj = new C();
obj.s();   // "P static"    (reference type; calling via instance is bad style)
obj.i();   // "C instance"  (object type)
```

**Fields** are also hidden, not overridden.

**🟢 TL;DR:** Overriding depends on the object; hiding depends on the reference.

**🟣 Key mappings:**
- Static → hidden
- Private → not inherited for overriding
- Instance → overridden
- Field → hidden

---

### 🔴 Q30: Explain the `final` keyword. How does it differ from `finally` and `finalize()`?

**🔵 Polished answer:**

| Use of `final` | Effect |
|---|---|
| Variable | Cannot be reassigned |
| Method | Cannot be overridden |
| Class | Cannot be extended |

```java
final List<String> names = new ArrayList<>();
names.add("A");              // allowed: the object can change
// names = new ArrayList<>(); // error: the reference cannot
```

- `finally` is a block that runs after `try`/`catch` for clean-up. It runs on normal exit and on exceptions, but not if the JVM is halted, for example by `System.exit()`.
- `finalize()` is a **deprecated** method once called by the garbage collector. It is unpredictable; use `try-with-resources` or `Cleaner`.

**C++ equivalents:** `final` on classes and virtual methods, and `const` for unchangeable values.

**🟢 TL;DR:** `final` restricts change, `finally` cleans up, `finalize()` should not be used.

**🟣 Key mappings:**
- `final` → restriction
- `finally` → guaranteed-style clean-up block
- `finalize()` → deprecated GC hook

---

### 🔴 Q31: Can constructors be overloaded, inherited, virtual or private?

**🔵 Polished answer:**

| Question | Answer |
|---|---|
| Overloaded? | **Yes**, with different parameter lists |
| Inherited? | **No** in Java. C++11 can inherit them with `using Base::Base;` |
| Overridden? | **No** |
| Virtual? | **No** |
| Static or final (Java)? | **No** |
| Private? | **Yes** |

**Why not virtual?** Virtual dispatch needs an existing object with a known type. A constructor is what creates it. To get "virtual construction", use a **factory** or a `clone()` method.

**Uses of private constructors:**
- Singleton
- Static factory methods
- Utility classes that must not be instantiated
- Builder pattern

```java
final class MathUtil {
    private MathUtil() {}                 // no instances
    static int square(int x) { return x * x; }
}
```

**🟢 TL;DR:** Constructors can be overloaded and private, but not virtual or overridden.

**🟣 Key mappings:**
- Private constructor → controlled creation
- Virtual constructor idiom → factory / clone
- Overload → multiple ways to initialise

---

### 🔴 Q32: Explain the Builder pattern.

**🔵 Polished answer:**

**Builder** constructs a complex object **step by step**. It solves the "telescoping constructor" problem where many optional parameters become unreadable.

```java
public class HttpRequest {
    private final String url;
    private final String method;
    private final int timeout;

    private HttpRequest(Builder b) {
        url = b.url; method = b.method; timeout = b.timeout;
    }

    public static class Builder {
        private final String url;            // required
        private String method = "GET";       // optional
        private int timeout = 30;

        public Builder(String url) { this.url = url; }
        public Builder method(String m) { method = m; return this; }
        public Builder timeout(int t)   { timeout = t; return this; }
        public HttpRequest build()      { return new HttpRequest(this); }
    }
}

HttpRequest r = new HttpRequest.Builder("/users").method("POST").timeout(10).build();
```

**Benefits:** readable calls, immutable result, one place to validate in `build()`.

**🟢 TL;DR:** Use Builder when an object has many optional settings.

**🟣 Key mappings:**
- Many optional params → Builder
- Fluent chaining → `return this`
- `build()` → validation + immutable object

---

### 🔴 Q33: Explain the Decorator pattern.

**🔵 Polished answer:**

**Decorator** adds behaviour to an object **at runtime** by wrapping it in another object with the **same interface**.

```java
interface Coffee { int cost(); }

class Espresso implements Coffee {
    public int cost() { return 100; }
}

abstract class AddOn implements Coffee {
    protected final Coffee base;
    AddOn(Coffee base) { this.base = base; }
}

class Milk extends AddOn {
    Milk(Coffee c) { super(c); }
    public int cost() { return base.cost() + 20; }
}

Coffee order = new Milk(new Milk(new Espresso()));  // cost 140
```

**Real example:** `new BufferedReader(new InputStreamReader(System.in))`.

**Why not subclass?** Every combination of add-ons would need its own class.

**Trade-off:** many small wrappers can make debugging harder, and order may matter.

**🟢 TL;DR:** Stack wrappers to add features without modifying the original class.

**🟣 Key mappings:**
- Same interface + wraps → Decorator
- Java I/O streams → classic example
- Alternative to → subclass explosion

---

### 🔴 Q34: Compare Adapter, Facade and Proxy.

**🔵 Polished answer:**

All three wrap something, but with **different intentions**.

| Pattern | Intent | Interface | Example |
|---|---|---|---|
| **Adapter** | Make incompatible interfaces work together | Converts it | Wrapping a legacy payment SDK |
| **Facade** | Simplify a complex subsystem | Creates a simpler one | `OrderFacade.placeOrder()` |
| **Proxy** | Control access to an object | Keeps it the same | Lazy loading, caching, security |

```java
class PaymentAdapter implements PaymentGateway {
    private final LegacyBank bank;
    PaymentAdapter(LegacyBank bank) { this.bank = bank; }

    public boolean charge(int rupees) {
        return bank.debitPaise(rupees * 100);   // translate the call
    }
}
```

**Decorator vs Proxy:** structurally similar, but Decorator **adds features**, while Proxy **manages access**.

**🟢 TL;DR:** Adapter converts, Facade simplifies, Proxy controls.

**🟣 Key mappings:**
- Adapter → compatibility
- Facade → one easy entry point
- Proxy → stand-in with control

---

### 🔴 Q35: How would you replace a large `if-else` or `switch` using polymorphism?

**🔵 Polished answer:**

When the same type check is repeated in several places, move each branch into its **own class**.

**Before:**

```java
double area(Shape s) {
    switch (s.type) {
        case CIRCLE: return 3.14159 * s.r * s.r;
        case SQUARE: return s.side * s.side;
        default: throw new IllegalStateException();
    }
}
```

**After:**

```java
interface Shape { double area(); }
record Circle(double r)    implements Shape { public double area() { return Math.PI * r * r; } }
record Square(double side) implements Shape { public double area() { return side * side; } }

double total(List<Shape> shapes) {
    return shapes.stream().mapToDouble(Shape::area).sum();
}
```

A new shape is now a **new class**, with no change to `total()`.

**Nuance:** if types are fixed and you keep adding **operations**, a `switch` over a sealed type may be cleaner. This tension is called the **expression problem**.

**🟢 TL;DR:** Let each type implement its own behaviour; keep `switch` when it is small, local and stable.

**🟣 Key mappings:**
- Repeated type check → polymorphism
- New types often → subclasses
- New operations often → sealed types + switch / Visitor

---

### 🔴 Q36: Design an LRU (Least Recently Used) cache.

**🔵 Polished answer:**

**Goal:** `get` and `put` in **O(1)** average time, evicting the least recently used entry when full.

**Design:**
- **HashMap:** key → node, for instant lookup.
- **Doubly linked list:** most recent at the head, least recent at the tail, for O(1) moves and removal.

```java
class LruCache<K, V> {
    private class Node { K key; V val; Node prev, next; }

    private final Map<K, Node> map = new HashMap<>();
    private final Node head = new Node(), tail = new Node(); // sentinels
    private final int capacity;

    LruCache(int capacity) {
        if (capacity <= 0) throw new IllegalArgumentException();
        this.capacity = capacity;
        head.next = tail; tail.prev = head;
    }

    V get(K key) {
        Node n = map.get(key);
        if (n == null) return null;
        unlink(n); addFirst(n);
        return n.val;
    }

    void put(K key, V val) {
        Node n = map.get(key);
        if (n != null) { n.val = val; unlink(n); addFirst(n); return; }
        if (map.size() == capacity) {
            Node lru = tail.prev;
            unlink(lru); map.remove(lru.key);
        }
        n = new Node(); n.key = key; n.val = val;
        map.put(key, n); addFirst(n);
    }

    private void unlink(Node n) { n.prev.next = n.next; n.next.prev = n.prev; }

    private void addFirst(Node n) {
        n.next = head.next; n.prev = head;
        head.next.prev = n; head.next = n;
    }
}
```

**Follow-ups:**
- **Thread safety:** a single lock is simplest. Note that even `get` modifies the list.
- **Other policies:** make eviction a Strategy.
- **Shortcut:** Java's `LinkedHashMap` with access order can implement LRU.

**🟢 TL;DR:** HashMap for lookup plus doubly linked list for recency.

**🟣 Key mappings:**
- Lookup → HashMap
- Recency order → doubly linked list
- Sentinels → fewer null checks
- Eviction → remove the tail

---

### 🔴 Q37: State vs Strategy pattern: what is the difference?

**🔵 Polished answer:**

Both delegate to an interchangeable object, but the **intent** differs.

- **Strategy:** the **client chooses** an algorithm. Strategies are usually unaware of each other.
- **State:** behaviour changes as the object's **internal state** changes. States often trigger their own transitions.

```java
interface DoorState { void push(Door d); }

class Door { DoorState state = new Closed(); void push() { state.push(this); } }

class Closed implements DoorState {
    public void push(Door d) { d.state = new Open(); }
}
class Open implements DoorState {
    public void push(Door d) { d.state = new Closed(); }
}
```

**Use State for:** vending machines, order lifecycles, media players.

**🟢 TL;DR:** Strategy is picked from outside; State evolves from inside.

**🟣 Key mappings:**
- Strategy → how to do a task
- State → what to do given current mode
- Transitions → typical of State

---

### 🔴 Q38: What are upcasting and downcasting? How is `instanceof` used?

**🔵 Polished answer:**

- **Upcasting:** subclass → superclass reference. Implicit and always safe.
- **Downcasting:** superclass → subclass reference. Explicit and can fail.

```java
Animal a = new Dog();             // upcast

if (a instanceof Dog d) {         // pattern matching (Java 16+)
    d.fetch();                    // safe downcast
}

Animal b = new Animal();
Dog bad = (Dog) b;                // ClassCastException at runtime
```

**C++:** `dynamic_cast` performs a checked downcast on polymorphic types, giving `nullptr` for pointers or throwing `std::bad_cast` for references. `static_cast` does no runtime check.

**Design smell:** many `instanceof` checks usually mean behaviour should be an overridden method.

**🟢 TL;DR:** Upcasting is safe; downcasting needs a check.

**🟣 Key mappings:**
- Upcast → implicit
- Downcast → explicit + check
- `dynamic_cast` → runtime-checked
- Upcast hides members, not overrides

---

### 🔴 Q39: How are objects stored? Explain stack vs heap.

**🔵 Polished answer:**

| Point | Stack | Heap |
|---|---|---|
| Holds | Call frames, local variables | Dynamically created objects |
| Lifetime | Ends when the method returns | Until freed or collected |
| Speed | Very fast | Slower allocation and management |
| Sharing | One per thread | Shared by threads |
| Failure | Stack overflow | Out of memory |

**Java:** local primitives and references sit in the frame; objects are normally on the heap. The JIT may use **escape analysis** to avoid a heap allocation when an object never leaves the method.

**C++:** you decide.

```cpp
void f() {
    Car a;                              // automatic storage
    auto b = std::make_unique<Car>();   // heap, freed automatically
}
```

**🟢 TL;DR:** Stack is per-thread and scoped; heap is shared and longer-lived.

**🟣 Key mappings:**
- Local variable → stack
- `new` → heap
- Deep recursion → stack overflow
- Retained references → heap growth

---

### 🔴 Q40: What is a destructor? How does garbage collection differ?

**🔵 Polished answer:**

A **destructor** (C++ `~ClassName()`) runs automatically when an object's lifetime ends, to release resources.

| Point | C++ destructor | Java garbage collection |
|---|---|---|
| Timing | Deterministic | Non-deterministic |
| Memory | Freed by owner or smart pointer | Freed by the collector |
| Other resources | Released in the destructor | Use `try-with-resources` |

Java collects objects that are **unreachable** from GC roots, so cycles are handled.

```java
try (var reader = new BufferedReader(new FileReader("a.txt"))) {
    System.out.println(reader.readLine());
}   // closed here, even on exception
```

**Key point:** GC manages **memory**, not files, sockets or locks.

**🟢 TL;DR:** C++ cleans up deterministically; Java reclaims memory eventually and needs explicit closing for resources.

**🟣 Key mappings:**
- Destructor → end of lifetime
- GC roots → reachability
- `AutoCloseable` → deterministic clean-up

---

### 🔴 Q41: Is Java pass-by-value or pass-by-reference? How about C++?

**🔵 Polished answer:**

**Java is always pass-by-value.** For objects, the value passed is a **copy of the reference**.

```java
void change(StringBuilder sb) {
    sb.append(" world");              // mutates the shared object
    sb = new StringBuilder("new");    // only rebinds the local copy
}

StringBuilder s = new StringBuilder("hello");
change(s);
// s is "hello world"
```

**C++ supports both:**

```cpp
void byValue(Car c);             // copy
void byReference(Car& c);        // alias, can modify
void byConstRef(const Car& c);   // alias, read-only, no copy
void byPointer(Car* c);          // copy of an address
```

**🟢 TL;DR:** Java copies the reference; C++ lets you choose.

**🟣 Key mappings:**
- Java → value of reference
- Mutation → visible to caller
- Reassignment → not visible
- `const T&` → efficient read-only

---

### 🔴 Q42: Why were `default` and `static` methods added to Java interfaces?

**🔵 Polished answer:**

Before Java 8, adding a method to an interface **broke every implementer**. A `default` method supplies a body, so interfaces can **evolve compatibly** (for example `List.sort`).

```java
interface Greeter {
    String name();
    default String greet() { return "Hi " + name(); }
    static Greeter of(String n) { return () -> n; }
}
```

**Conflict rules:**
1. A **class** method wins over an interface default.
2. A more **specific** interface wins over its parent.
3. Otherwise the class **must override**.

`static` interface methods are called on the interface and are not inherited by implementers.

**🟢 TL;DR:** `default` enables safe evolution; `static` keeps helpers next to the contract.

**🟣 Key mappings:**
- `default` → inherited body
- `static` → `Greeter.of()`
- Class wins → over default

---

### 🔴 Q43: What are generics and templates? How do they relate to polymorphism?

**🔵 Polished answer:**

They provide **parametric polymorphism**: one piece of code works with many types, with type safety.

```java
class Box<T> {
    private T item;
    void put(T t) { item = t; }
    T get() { return item; }
}

static <T extends Comparable<? super T>> T max(T a, T b) {
    return a.compareTo(b) >= 0 ? a : b;
}
```

| Point | Java generics | C++ templates |
|---|---|---|
| Mechanism | **Type erasure** | Code generated per type |
| Primitives | Needs wrappers | Supported directly |
| Errors | At generic declaration and use | Often at instantiation |

**Wildcards (PECS):** **Producer Extends, Consumer Super**. `List<Integer>` is not a subtype of `List<Number>`.

**🟢 TL;DR:** Generics give reuse with compile-time type checks.

**🟣 Key mappings:**
- `? extends T` → read
- `? super T` → write
- Erasure → type arguments mostly absent at runtime

---

### 🔴 Q44: What are the DRY, KISS and YAGNI principles?

**🔵 Polished answer:**

- **DRY (Don't Repeat Yourself):** each piece of knowledge should have one authoritative place.
- **KISS (Keep It Simple):** prefer the simplest design that solves the problem.
- **YAGNI (You Aren't Gonna Need It):** do not build for imagined future needs.

**Nuance:** two blocks that *look* alike but change for different reasons are not true duplication. Merging them creates coupling. A common heuristic is the **rule of three**: abstract after the third occurrence.

**🟢 TL;DR:** Remove duplicated knowledge, keep it simple, build only what is needed.

**🟣 Key mappings:**
- DRY → single source of truth
- KISS → less complexity
- YAGNI → no speculative features

---

### 🔴 Q45: What are the Rule of Three, Five and Zero in C++?

**🔵 Polished answer:**

- **Rule of Three:** if a class defines a destructor, copy constructor or copy assignment operator, it likely needs all three.
- **Rule of Five:** C++11 adds the move constructor and move assignment operator.
- **Rule of Zero:** prefer members that manage themselves, so you write **none** of them.

```cpp
class Buffer {                  // Rule of Zero
    std::vector<char> data;     // copies, moves and frees itself
public:
    explicit Buffer(size_t n) : data(n) {}
};
```

**Why:** the default copy of a raw owning pointer shares one allocation, causing a **double delete**.

**Copy constructor vs assignment:** `Buffer b = a;` constructs a new object; `b = a;` overwrites an existing one.

**🟢 TL;DR:** Manage a resource yourself and you must handle copy and move; better, do not manage it yourself.

**🟣 Key mappings:**
- Three → destructor, copy, copy-assign
- Five → plus two moves
- Zero → use standard containers and smart pointers

---

### 🔴 Q46: What are RAII and smart pointers?

**🔵 Polished answer:**

**RAII (Resource Acquisition Is Initialization):** acquire a resource in a constructor and release it in the destructor, so clean-up is automatic, even when exceptions unwind the stack.

```cpp
std::mutex m;
void update() {
    std::lock_guard<std::mutex> lock(m);  // locked
    // ...
}                                         // unlocked automatically
```

| Smart pointer | Ownership |
|---|---|
| `unique_ptr` | Exactly one owner; movable |
| `shared_ptr` | Shared, reference-counted |
| `weak_ptr` | Non-owning observer; breaks cycles |

**Default choice:** `unique_ptr`. Use `shared_ptr` only when ownership is truly shared.

**🟢 TL;DR:** Tie resource lifetime to object lifetime.

**🟣 Key mappings:**
- RAII → constructor acquires, destructor releases
- Cycle of `shared_ptr` → leak → use `weak_ptr`
- `make_unique` → safe creation

---

### 🔴 Q47: What is object slicing?

**🔵 Polished answer:**

In C++, copying a derived object **into a base object by value** keeps only the base part. The derived data and dynamic behaviour are lost.

```cpp
struct Base { virtual std::string who() const { return "Base"; } };
struct Derived : Base { std::string who() const override { return "Derived"; } };

void byValue(Base b)        { b.who(); }  // "Base": sliced
void byRef(const Base& b)   { b.who(); }  // "Derived" for a Derived argument
```

**Prevention:** pass by reference or pointer, store `std::unique_ptr<Base>` in containers, or delete the base copy operations.

Java does not slice, because variables hold references.

**🟢 TL;DR:** Value copies to a base type cut off the derived part.

**🟣 Key mappings:**
- Pass by value → slicing
- Reference / pointer → polymorphism preserved
- `vector<Base>` → slices on insert

---

### 🔴 Q48: How should exceptions be designed in OOP code?

**🔵 Polished answer:**

Exceptions are objects arranged in a hierarchy, so callers can handle them by type.

**Java:** `Throwable` → `Error` and `Exception`. `RuntimeException` and its subclasses are **unchecked**; other exceptions are **checked**.

```java
class InsufficientFundsException extends RuntimeException {
    InsufficientFundsException(long balance, long amount) {
        super("Balance " + balance + " is less than " + amount);
    }
}
```

**Good practices:**
- Catch specific types, most specific first.
- Never swallow exceptions silently.
- Preserve the original **cause** when wrapping.
- Do not use exceptions for normal control flow.
- Clean up with `try-with-resources`.

**🟢 TL;DR:** Meaningful types, preserved causes, handled where you can act.

**🟣 Key mappings:**
- Checked → compiler enforces handling
- Unchecked → usually programming or rule violations
- Wrapping → keep the cause

---

### 🔴 Q49: Design an elevator system.

**🔵 Polished answer:**

**Clarify:** number of lifts and floors, capacity, scheduling goal, emergency modes.

**Entities:**

| Class | Responsibility |
|---|---|
| `ElevatorSystem` | Receives requests |
| `Elevator` | Floor, direction, pending stops |
| `Request` | Floor and direction |
| `Scheduler` | Strategy to pick a lift |
| `Door`, `Display` | Hardware behaviour |

```java
enum Direction { UP, DOWN, IDLE }

interface Scheduler {
    Elevator select(List<Elevator> lifts, int floor, Direction dir);
}

class Elevator {
    int floor;
    Direction direction = Direction.IDLE;
    final TreeSet<Integer> upStops = new TreeSet<>();
    final TreeSet<Integer> downStops = new TreeSet<>();
}
```

**Scheduling:** the **SCAN / LOOK** idea serves all stops in one direction before reversing, which avoids starvation better than "nearest first".

**Patterns:** Strategy (scheduling), State (moving, idle, maintenance), Observer (floor displays).

**🟢 TL;DR:** Separate request dispatching from lift movement; make scheduling pluggable.

**🟣 Key mappings:**
- Scheduling → Strategy
- Lift mode → State
- Stops → sorted sets
- LOOK → finish direction, then reverse

---

### 🔴 Q50: Design a vending machine.

**🔵 Polished answer:**

**Flows:** select item, insert money, dispense, return change, cancel.

**Entities:** `VendingMachine`, `Inventory`, `Item`, `Slot`, `Payment`, `ChangeDispenser`, `State`.

**State pattern** fits naturally:

`Idle` → `ItemSelected` → `Paid` → `Dispensing` → `Idle`

```java
interface State {
    default void select(Machine m, String code)  { throw new IllegalStateException(); }
    default void insert(Machine m, int amount)   { throw new IllegalStateException(); }
    default void cancel(Machine m)               { throw new IllegalStateException(); }
}

class Machine {
    State state;
    void select(String code) { state.select(this, code); }
    void insert(int amount)  { state.insert(this, amount); }
    void cancel()            { state.cancel(this); }
}
```

**Edge cases:** out of stock, not enough change, dispense failure with refund, power loss.

**🟢 TL;DR:** Model the lifecycle as states so invalid actions are rejected cleanly.

**🟣 Key mappings:**
- Lifecycle → State pattern
- Payment types → Strategy
- Stock → Inventory class
- Invalid action → state rejects it

---

# 📚 Top 100: Questions 51 to 100

---

### 🔴 Q51: What is the Template Method pattern?

**🔵 Polished answer:**

A base class defines the **skeleton** of an algorithm and lets subclasses fill in particular steps.

```java
abstract class DataImporter {
    public final void run() { read(); parse(); save(); }  // fixed order
    abstract void read();
    abstract void parse();
    void save() { System.out.println("Saved"); }          // default step
}
```

It uses **inheritance**, while Strategy uses **composition** to swap a whole algorithm.

**🟢 TL;DR:** Fixed flow, customisable steps.

**🟣 Key mappings:**
- `final` template → order protected
- Hook → optional override
- Hollywood principle → the parent calls you

---

### 🔴 Q52: What is the Command pattern?

**🔵 Polished answer:**

It wraps a **request as an object**, so it can be queued, logged, retried or undone.

```java
interface Command { void execute(); void undo(); }

class AddText implements Command {
    private final StringBuilder doc;
    private final String text;
    AddText(StringBuilder d, String t) { doc = d; text = t; }
    public void execute() { doc.append(text); }
    public void undo()    { doc.setLength(doc.length() - text.length()); }
}
```

An invoker keeps a stack of executed commands for undo.

**🟢 TL;DR:** Turn actions into objects.

**🟣 Key mappings:**
- Undo/redo → command stacks
- Job queue → queued commands
- Invoker → knows only `Command`

---

### 🔴 Q53: What is the Composite pattern?

**🔵 Polished answer:**

It lets clients treat **individual objects and groups** uniformly, using a tree structure.

```java
interface Node { long size(); }
record FileNode(long size) implements Node {}
record Folder(List<Node> children) implements Node {
    public long size() { return children.stream().mapToLong(Node::size).sum(); }
}
```

**Uses:** file systems, UI component trees, organisation charts.

**🟢 TL;DR:** A leaf and a container share one interface.

**🟣 Key mappings:**
- Leaf → no children
- Composite → holds `Node`s
- Recursion → natural traversal

---

### 🔴 Q54: What is the Chain of Responsibility pattern?

**🔵 Polished answer:**

A request travels along a chain of handlers. Each one **handles it, passes it on, or both**.

```java
abstract class Handler {
    private Handler next;
    Handler linkTo(Handler n) { next = n; return n; }
    void handle(Request r) { if (next != null) next.handle(r); }
}
```

**Uses:** web middleware and servlet filters, approval workflows, log levels.

**Watch out:** a request may reach the end unhandled.

**🟢 TL;DR:** Decouple the sender from whichever handler deals with the request.

**🟣 Key mappings:**
- Middleware → chain
- Order → matters
- Fallback → last handler

---

### 🔴 Q55: Design Splitwise (expense sharing).

**🔵 Polished answer:**

**Entities:** `User`, `Group`, `Expense`, `Split`, `BalanceSheet`.

**Key design:**
- `SplitStrategy` with equal, exact and percentage implementations.
- Balances stored as net amounts between pairs of users.
- Money held in the smallest unit (`long` paise) or `BigDecimal`, never `double`.

```java
interface SplitStrategy {
    Map<User, Long> split(long total, List<User> participants);
}
```

**Edge cases:** rounding remainders (100 split among 3), expense edits, concurrent updates.

**Simplifying debts:** compute each person's net balance, then greedily match the largest debtor with the largest creditor. This is a heuristic and does not always give the minimum number of transactions.

**🟢 TL;DR:** Pluggable split rules plus an accurate balance ledger.

**🟣 Key mappings:**
- Split types → Strategy
- Money → integer or decimal
- Settlement → net balances

---

### 🔴 Q56: Design a logging framework.

**🔵 Polished answer:**

**Requirements:** levels, multiple destinations, configurable format, thread safety.

| Component | Role |
|---|---|
| `Logger` | Public API, level filtering |
| `Appender` | Console, file, network (Strategy) |
| `Formatter` | Plain text or JSON |
| `LogLevel` | DEBUG, INFO, WARN, ERROR |

```java
interface Appender { void append(String line); }
```

**Performance:** hand messages to a **bounded queue** consumed by a background thread. Decide what happens when it is full: block or drop.

**Patterns:** Strategy, Observer (many appenders), one shared logger factory.

**🟢 TL;DR:** Separate filtering, formatting and output.

**🟣 Key mappings:**
- Destination → Appender
- Layout → Formatter
- Latency → asynchronous queue

---

### 🔴 Q57: Design a rate limiter.

**🔵 Polished answer:**

**Interface first:**

```java
interface RateLimiter { boolean allow(String clientId); }
```

| Algorithm | Idea | Trade-off |
|---|---|---|
| Fixed window | Count per interval | Bursts at boundaries |
| Sliding log | Store timestamps | Accurate, memory heavy |
| Sliding counter | Weighted windows | Approximate, cheap |
| Token bucket | Tokens refill at a rate | Allows controlled bursts |
| Leaky bucket | Drains at a fixed rate | Smooths traffic |

**Design:** one state object per client in a `ConcurrentHashMap`, with atomic updates, injected clock for testing, and expiry of idle clients. Across servers, keep state in a shared store with atomic operations.

**🟢 TL;DR:** Pick an algorithm behind one interface and make updates atomic.

**🟣 Key mappings:**
- Bursts allowed → token bucket
- Algorithms → Strategy
- Distributed → shared store

---

### 🔴 Q58: Design a library management system.

**🔵 Polished answer:**

**Entities:** `Book` (title, ISBN), `BookCopy` (physical item and status), `Member`, `Librarian`, `Loan`, `Reservation`, `FinePolicy`.

**The key insight:** separate `Book` from `BookCopy`, since one title has many copies.

```java
enum CopyStatus { AVAILABLE, LOANED, RESERVED, LOST }
interface FinePolicy { long fine(long daysLate); }
```

**Flows:** search, borrow, return, reserve, notify the next member.

**Rules:** borrowing limit, no double issue of one copy.

**🟢 TL;DR:** Model title and copy separately, with loans linking copies to members.

**🟣 Key mappings:**
- Book vs BookCopy → catalogue vs inventory
- Fines → Strategy
- Availability alert → Observer

---

### 🔴 Q59: What is early binding vs late binding?

**🔵 Polished answer:**

**Early (static) binding** is resolved at compile time: overloaded, `static`, `private` and `final` method calls. **Late (dynamic) binding** is resolved at runtime: overridden instance methods.

Early binding is cheaper and predictable; late binding is flexible and extensible.

**🟢 TL;DR:** Early = compiler decides; late = runtime decides.

**🟣 Key mappings:**
- Overloading → early
- Overriding → late
- Reflection → runtime lookup

---

### 🔴 Q60: Is Java purely object-oriented? What is object-based programming?

**🔵 Polished answer:**

Java is **not purely** object-oriented: it has **primitives** (`int`, `boolean`) and `static` members that do not belong to objects. Smalltalk and Ruby are usual examples of purer OO languages.

**Object-based** languages or styles use objects but lack full inheritance-based polymorphism.

**🟢 TL;DR:** Primitives and statics keep Java from being pure OO.

**🟣 Key mappings:**
- Primitives → not objects
- Wrappers → `Integer`, autoboxing
- Object-based → objects without full OOP

---

### 🔴 Q61: What are the important methods of Java's `Object` class?

**🔵 Polished answer:**

| Method | Purpose |
|---|---|
| `equals()` | Logical equality |
| `hashCode()` | Hash-based collections |
| `toString()` | Readable representation |
| `getClass()` | Runtime type |
| `clone()` | Field-by-field copy (protected) |
| `wait()`, `notify()`, `notifyAll()` | Thread coordination |
| `finalize()` | Deprecated |

Override `toString()` to aid debugging, but never include passwords or tokens.

**🟢 TL;DR:** Every class inherits identity, comparison and monitor methods.

**🟣 Key mappings:**
- Root class → `Object`
- Collections → `equals` + `hashCode`
- Monitor → `wait` / `notify`

---

### 🔴 Q62: What are the types of nested classes in Java?

**🔵 Polished answer:**

| Type | Key property |
|---|---|
| Static nested | No outer instance needed |
| Inner (member) | Holds a reference to an outer instance |
| Local | Declared inside a method |
| Anonymous | Unnamed, declared and created together |

An inner class can keep its outer object alive, causing leaks. Prefer `static` nested unless you need the outer instance.

**🟢 TL;DR:** Nesting groups closely related types.

**🟣 Key mappings:**
- Static nested → independent
- Inner → `outer.new Inner()`
- Leak risk → hidden outer reference

---

### 🔴 Q63: What are anonymous classes, lambdas and functional interfaces?

**🔵 Polished answer:**

A **functional interface** has exactly one abstract method. A **lambda** implements it concisely.

```java
Comparator<String> a = new Comparator<String>() {   // anonymous class
    public int compare(String x, String y) { return x.length() - y.length(); }
};
Comparator<String> b = Comparator.comparingInt(String::length); // concise
```

Inside an anonymous class, `this` is that object; inside a lambda, `this` is the enclosing instance. Anonymous classes can also have their own fields.

**🟢 TL;DR:** Lambdas are compact implementations of single-method interfaces.

**🟣 Key mappings:**
- `@FunctionalInterface` → one abstract method
- Captured locals → effectively final
- Strategy → often just a lambda

---

### 🔴 Q64: What is a marker interface?

**🔵 Polished answer:**

An interface with **no methods** that tags a class as having a property, for example `Serializable` and `Cloneable`. Code checks it with `instanceof`.

**Annotations** can carry data and apply to more elements, but a marker interface creates a **type** the compiler can check.

**🟢 TL;DR:** An empty interface used as a type tag.

**🟣 Key mappings:**
- Tag → `Serializable`
- Compile-time type → interface
- Metadata with values → annotation

---

### 🔴 Q65: How are enums used in OOP?

**🔵 Polished answer:**

A Java `enum` is a full class with a fixed set of instances. It can have fields, constructors and methods.

```java
enum Operation {
    ADD { int apply(int a, int b) { return a + b; } },
    MUL { int apply(int a, int b) { return a * b; } };
    abstract int apply(int a, int b);
}
```

They give type safety over integer constants. Avoid relying on `ordinal()` for stored data.

**🟢 TL;DR:** Type-safe fixed set of objects with behaviour.

**🟣 Key mappings:**
- Fixed values → enum
- Per-constant behaviour → mini Strategy
- Map keys → `EnumMap`

---

### 🔴 Q66: What are records and sealed classes?

**🔵 Polished answer:**

- A **record** (Java 16) is a concise, shallowly immutable data carrier with generated constructor, accessors, `equals`, `hashCode` and `toString`.
- A **sealed** type (Java 17) restricts which types may extend or implement it.

```java
sealed interface Shape permits Circle, Square {}
record Circle(double r) implements Shape {}
record Square(double s) implements Shape {}
```

With Java 21 pattern matching, a `switch` over `Shape` can be checked for completeness.

**🟢 TL;DR:** Records model data; sealed types model closed hierarchies.

**🟣 Key mappings:**
- `record` → value-like data
- `sealed` / `permits` → controlled inheritance
- Exhaustive switch → safer changes

---

### 🔴 Q67: What is the Prototype pattern, and why is `Cloneable` considered problematic?

**🔵 Polished answer:**

**Prototype** creates new objects by **copying an existing one**, useful when construction is expensive.

**Problems with `Cloneable`:**
- The interface declares no `clone()` method.
- `Object.clone()` is shallow.
- It bypasses constructors.
- Deep cloning conflicts with `final` mutable fields.

**Better:** a copy constructor or a `copy()` method.

**🟢 TL;DR:** Copy a template object, preferably with explicit copy code.

**🟣 Key mappings:**
- Prototype → clone instead of build
- `clone()` → shallow by default
- Alternative → copy constructor

---

### 🔴 Q68: What is the initialization order in Java?

**🔵 Polished answer:**

1. Parent static fields and static blocks.
2. Child static fields and static blocks.
3. Parent instance fields and instance blocks.
4. Parent constructor body.
5. Child instance fields and instance blocks.
6. Child constructor body.

Static steps run **once** per class; instance steps run for **every** object. Within a class, initialisers run in textual order.

**🟢 TL;DR:** Statics first, then parent object, then child object.

**🟣 Key mappings:**
- Static → class initialisation
- Instance block → before constructor body
- Parent → before child

---

### 🔴 Q69: Why is calling an overridable method from a constructor dangerous?

**🔵 Polished answer:**

In Java the override runs **before the subclass is initialised**.

```java
class Base {
    Base() { init(); }
    void init() {}
}
class Child extends Base {
    private String name = "x";
    @Override void init() { System.out.println(name.length()); } // NullPointerException
}
new Child();
```

Call only `private`, `final` or `static` methods from constructors.

**🟢 TL;DR:** The child's state may not exist yet.

**🟣 Key mappings:**
- Java → override runs early
- C++ → base version runs
- Fix → `final` or factory method

---

### 🔴 Q70: What is duck typing?

**🔵 Polished answer:**

An object is usable if it has the **required methods**, regardless of its declared class.

```python
class Duck:
    def speak(self): return "Quack"

class Robot:
    def speak(self): return "Beep"

for thing in (Duck(), Robot()):
    print(thing.speak())
```

It is flexible, but errors appear at runtime. `typing.Protocol` adds static checking.

**🟢 TL;DR:** Behaviour matters more than ancestry.

**🟣 Key mappings:**
- Python, Ruby → duck typing
- `Protocol` → structural typing
- Java → nominal typing

---

### 🔴 Q71: How does Method Resolution Order work in Python?

**🔵 Polished answer:**

Python uses **C3 linearisation**: a child comes before its parents, and the listed order of parents is preserved.

```python
class A: pass
class B(A): pass
class C(A): pass
class D(B, C): pass

print([k.__name__ for k in D.__mro__])  # D, B, C, A, object
```

`super()` follows the **MRO**, not simply the direct parent.

**🟢 TL;DR:** A single consistent lookup order resolves multiple inheritance.

**🟣 Key mappings:**
- `__mro__` → lookup order
- `super()` → next in MRO
- Inconsistent order → `TypeError`

---

### 🔴 Q72: What are mixins and traits?

**🔵 Polished answer:**

They are reusable bundles of behaviour that can be **added to unrelated classes** without modelling is-a.

- **Python:** mixin classes.
- **Scala, PHP, Rust:** traits.
- **Java:** interfaces with default methods approximate them, without instance state.

**🟢 TL;DR:** Horizontal reuse of behaviour.

**🟣 Key mappings:**
- Mixin → add capability
- Trait → reusable behaviour unit
- Not for → core identity

---

### 🔴 Q73: What is the fragile base class problem?

**🔵 Polished answer:**

A seemingly safe change in a **base class breaks subclasses**, because they depend on its internal behaviour.

Classic case: a subclass of `HashSet` counts insertions in both `add` and `addAll`. Since `addAll` internally calls `add`, items are counted twice.

**Fix:** use composition with forwarding, document extension points, or make classes `final`.

**🟢 TL;DR:** Inheritance exposes subclasses to parent implementation details.

**🟣 Key mappings:**
- Cause → self-use of overridable methods
- Fix → composition
- Guideline → design for inheritance or forbid it

---

### 🔴 Q74: What are the Law of Demeter and "Tell, Don't Ask"?

**🔵 Polished answer:**

**Law of Demeter:** talk to your immediate collaborators, not to strangers reached through them.

**Tell, Don't Ask:** tell an object to do something instead of pulling its data and deciding for it.

```java
// Avoid
if (order.getCustomer().getWallet().getBalance() >= total) { /* ... */ }

// Prefer
if (order.getCustomer().canAfford(total)) { /* ... */ }
```

Fluent builders and streams are not necessarily violations.

**🟢 TL;DR:** Keep knowledge and decisions with the owner of the data.

**🟣 Key mappings:**
- Long getter chain → coupling
- Behaviour near data → encapsulation

---

### 🔴 Q75: What are common OOP anti-patterns?

**🔵 Polished answer:**

| Anti-pattern | Problem |
|---|---|
| God object | One class does everything |
| Anemic domain model | Data classes with logic elsewhere |
| Spaghetti code | Tangled control flow |
| Yo-yo problem | Hierarchy so deep you jump up and down |
| Circular dependency | Modules cannot change independently |
| Golden hammer | One solution applied everywhere |
| Poltergeist | Short-lived classes that only pass calls on |

**🟢 TL;DR:** Watch for oversized, hollow or tangled designs.

**🟣 Key mappings:**
- God object → apply SRP
- Deep hierarchy → composition
- Cycle → introduce an interface

---

### 🔴 Q76: What are code smells and refactoring?

**🔵 Polished answer:**

A **code smell** hints at a design problem. **Refactoring** improves structure **without changing behaviour**, backed by tests.

| Smell | Refactoring |
|---|---|
| Long method | Extract method |
| Large class | Extract class |
| Long parameter list | Parameter object |
| Feature envy | Move method |
| Repeated switch | Polymorphism |
| Primitive obsession | Value object |

**🟢 TL;DR:** Spot the smell, refactor in small tested steps.

**🟣 Key mappings:**
- Tests → safety net
- Smell → symptom, not always a bug

---

### 🔴 Q77: What is the difference between a value object and an entity?

**🔵 Polished answer:**

- An **entity** has an identity that persists as its attributes change, such as a `User` with an ID.
- A **value object** is defined only by its values and is usually immutable, such as `Money` or `DateRange`.

**🟢 TL;DR:** Entities are compared by identity, value objects by content.

**🟣 Key mappings:**
- Entity → ID equality
- Value object → field equality
- `record` → convenient value object

---

### 🔴 Q78: What is Design by Contract?

**🔵 Polished answer:**

A method states:
- **Preconditions:** what the caller must guarantee.
- **Postconditions:** what the method guarantees.
- **Invariants:** what always holds for the object.

```java
void withdraw(long amt) {
    if (amt <= 0 || amt > balance) throw new IllegalArgumentException(); // precondition
    balance -= amt;
    assert balance >= 0;                                                 // invariant
}
```

Java assertions are disabled by default, so validate public inputs with real checks.

**🟢 TL;DR:** Make each side's promises explicit.

**🟣 Key mappings:**
- Pre → caller's duty
- Post → method's duty
- Invariant → always true

---

### 🔴 Q79: What is the Null Object pattern?

**🔵 Polished answer:**

Provide a **do-nothing implementation** instead of `null`, removing repeated null checks.

```java
interface Logger { void log(String m); }
class NoOpLogger implements Logger { public void log(String m) {} }
```

Do not use it where absence is an error that should surface. `Optional` is an alternative for return values.

**🟢 TL;DR:** A safe default object replaces `null`.

**🟣 Key mappings:**
- No-op → neutral behaviour
- Risk → hiding real bugs

---

### 🔴 Q80: What is the Iterator pattern?

**🔵 Polished answer:**

It provides sequential access to a collection **without exposing its internal structure**.

```java
class Range implements Iterable<Integer> {
    private final int end;
    Range(int end) { this.end = end; }
    public Iterator<Integer> iterator() {
        return new Iterator<>() {
            int i = 0;
            public boolean hasNext() { return i < end; }
            public Integer next() {
                if (!hasNext()) throw new NoSuchElementException();
                return i++;
            }
        };
    }
}
```

Many Java collections are **fail-fast** on a best-effort basis.

**🟢 TL;DR:** Traverse without knowing the internals.

**🟣 Key mappings:**
- `Iterable` → for-each support
- `hasNext` / `next` → cursor
- `ConcurrentModificationException` → modified while iterating

---

### 🔴 Q81: What are the Visitor pattern and double dispatch?

**🔵 Polished answer:**

**Visitor** adds new operations to a class structure without modifying its classes. It relies on **double dispatch**: the method run depends on both the element type and the visitor type.

```java
interface Visitor { void visit(Circle c); void visit(Square s); }
interface Shape   { void accept(Visitor v); }

class Circle implements Shape { public void accept(Visitor v) { v.visit(this); } }
class Square implements Shape { public void accept(Visitor v) { v.visit(this); } }
```

Easy to add operations, hard to add element types.

**🟢 TL;DR:** Separate operations from the object structure.

**🟣 Key mappings:**
- `accept` → first dispatch
- `visit` → overload chosen by `this`
- Best for → stable hierarchies

---

### 🔴 Q82: What is the Mediator pattern?

**🔵 Polished answer:**

Objects communicate through a **central mediator** instead of referring to each other, turning many-to-many links into one-to-many.

**Examples:** chat room, air traffic control, UI dialog coordination.

**Risk:** the mediator can become a God object.

**🟢 TL;DR:** A hub coordinates colleagues.

**🟣 Key mappings:**
- Mediator → coordination
- Observer → notification
- Facade → simplification

---

### 🔴 Q83: What is the Memento pattern?

**🔵 Polished answer:**

It captures an object's state so it can be **restored later**, without exposing its internals.

**Roles:** originator (creates and restores), memento (snapshot), caretaker (stores history).

**Uses:** editor undo, game saves. Large snapshots can consume much memory.

**🟢 TL;DR:** Save and restore state while keeping encapsulation.

**🟣 Key mappings:**
- Snapshot → memento
- History stack → caretaker
- Command undo → may use mementos

---

### 🔴 Q84: What is the Flyweight pattern?

**🔵 Polished answer:**

It saves memory by **sharing** common immutable state among many objects.

- **Intrinsic state:** shared, such as a character's font and shape.
- **Extrinsic state:** supplied from outside, such as its position.

Java's `Integer.valueOf` cache (at least -128 to 127) is a similar idea.

**🟢 TL;DR:** Share what is identical; pass in what differs.

**🟣 Key mappings:**
- Intrinsic → shared
- Extrinsic → per use
- Factory + cache → provides flyweights

---

### 🔴 Q85: What is the Bridge pattern?

**🔵 Polished answer:**

It separates an **abstraction** from its **implementation** so both can vary independently.

Example: `Remote` types and `Device` types. A remote holds a `Device` reference rather than creating `TvBasicRemote`, `RadioAdvancedRemote` and so on.

**Adapter vs Bridge:** Adapter fixes a mismatch after the fact; Bridge is planned up front.

**🟢 TL;DR:** Two hierarchies joined by composition.

**🟣 Key mappings:**
- Two dimensions of change → Bridge
- M × N classes → M + N classes

---

### 🔴 Q86: What is the Object Pool pattern?

**🔵 Polished answer:**

It **reuses** a fixed set of expensive objects, such as database connections or threads.

**Design points:** borrow and return methods, a `BlockingQueue` for waiting, timeouts, resetting state on return, validating broken objects.

Pooling cheap objects usually adds complexity with no benefit.

**🟢 TL;DR:** Borrow and return instead of create and destroy.

**🟣 Key mappings:**
- Connection pool → classic use
- Missing return → pool exhaustion

---

### 🔴 Q87: What are MVC, MVP and MVVM?

**🔵 Polished answer:**

| Pattern | Middle part | How the view updates |
|---|---|---|
| **MVC** | Controller handles input | View renders the model |
| **MVP** | Presenter drives a passive view | Presenter calls view methods |
| **MVVM** | ViewModel exposes state | Data binding or observation |

All separate **data and rules** from **presentation**.

**🟢 TL;DR:** Separate the UI from business logic for testability.

**🟣 Key mappings:**
- Model → data + rules
- View → display
- MVVM → binding

---

### 🔴 Q88: What are the Repository and DTO patterns?

**🔵 Polished answer:**

- **Repository:** a collection-like interface that hides data access.
- **DTO (Data Transfer Object):** a simple carrier of data across layers or networks.

```java
interface UserRepository {
    Optional<User> findById(long id);
    void save(User user);
}
record UserDto(long id, String name) {}
```

DTOs stop internal fields, such as password hashes, from leaking through an API.

**🟢 TL;DR:** Repository hides storage; DTO shapes what travels.

**🟣 Key mappings:**
- Repository → persistence abstraction
- DTO → no business logic
- Entity ≠ API response

---

### 🔴 Q89: How do you make an object thread-safe? What is the difference between instance and class locks?

**🔵 Polished answer:**

**Options:** immutability, confinement to one thread, `synchronized` or explicit locks, atomics and concurrent collections.

```java
class Stats {
    synchronized void add() {}               // lock on this
    static synchronized void reset() {}      // lock on Stats.class
}
```

The two locks are **different**, so these methods can run at the same time. Protect shared static data with a class-level or dedicated static lock.

**🟢 TL;DR:** Avoid shared mutable state; otherwise guard it consistently.

**🟣 Key mappings:**
- Instance lock → per object
- Class lock → per class
- `volatile` → visibility, not compound atomicity

---

### 🔴 Q90: Can a garbage-collected language have memory leaks?

**🔵 Polished answer:**

**Yes.** Objects that are no longer needed but still **reachable** are never collected.

**Common causes:** ever-growing static collections or caches, unremoved listeners, inner classes holding the outer object, `ThreadLocal` values in pooled threads.

**Fix:** bound caches, unsubscribe, clear references, and inspect heap dumps.

**🟢 TL;DR:** Reachable but unused means leaked.

**🟣 Key mappings:**
- Static map → common leak
- Heap dump → diagnosis
- Cycles alone → collected by tracing GC

---

### 🔴 Q91: What are strong, weak, soft and phantom references?

**🔵 Polished answer:**

| Reference | Collected when | Typical use |
|---|---|---|
| Strong | Never while reachable | Normal code |
| Soft | Memory is under pressure | Memory-sensitive caches |
| Weak | At the next GC that finds it only weakly reachable | `WeakHashMap` keys |
| Phantom | After the object is no longer otherwise reachable; `get()` returns null | Clean-up tracking |

**🟢 TL;DR:** Reference strength tells the collector how hard to hold on.

**🟣 Key mappings:**
- Soft → cache
- Weak → metadata maps
- Phantom → post-mortem clean-up

---

### 🔴 Q92: What is serialization?

**🔵 Polished answer:**

Converting an object to a **byte or text form** for storage or transfer; deserialization rebuilds it.

In Java native serialization, `transient` fields are skipped, `static` fields are not part of the object, and `serialVersionUID` helps version compatibility.

**Security:** never deserialize untrusted data with native serialization. Prefer formats such as JSON or Protocol Buffers with strict schemas.

**🟢 TL;DR:** Object to bytes and back, with care for versioning and safety.

**🟣 Key mappings:**
- `transient` → excluded
- `serialVersionUID` → version check
- Untrusted input → dangerous

---

### 🔴 Q93: What is reflection, and how does it affect encapsulation?

**🔵 Polished answer:**

Reflection lets a program **inspect and use** classes, fields and methods at runtime. Frameworks use it for dependency injection, mapping and testing.

It can bypass access modifiers, subject to module and security restrictions, and costs performance and compile-time safety.

**🟢 TL;DR:** Powerful runtime introspection; use sparingly.

**🟣 Key mappings:**
- Frameworks → heavy users
- `setAccessible` → may bypass `private`
- Cost → slower, less safe

---

### 🔴 Q94: What are friend functions and friend classes in C++?

**🔵 Polished answer:**

A `friend` can access a class's private and protected members.

```cpp
class Point {
    int x = 0;
    friend std::ostream& operator<<(std::ostream& os, const Point& p) {
        return os << p.x;
    }
};
```

Friendship is **not mutual, inherited or transitive**. Use it sparingly.

**🟢 TL;DR:** Deliberate, narrow exception to access control.

**🟣 Key mappings:**
- Common use → `operator<<`
- One-way → granted by the class

---

### 🔴 Q95: What is operator overloading?

**🔵 Polished answer:**

It defines what operators mean for user types. It is compile-time polymorphism.

```cpp
struct Vec {
    int x, y;
    Vec operator+(const Vec& o) const { return {x + o.x, y + o.y}; }
};
```

Supported in C++ and Python (`__add__`), but not as a user feature in Java. In C++, operators such as `::`, `.`, `.*` and `?:` cannot be overloaded.

**🟢 TL;DR:** Natural syntax for user types; keep meanings intuitive.

**🟣 Key mappings:**
- C++ → `operator+`
- Python → dunder methods
- Java → only built-in `+` for strings

---

### 🔴 Q96: What is the difference between a struct and a class?

**🔵 Polished answer:**

- **C++:** almost identical. `struct` defaults to **public** members and inheritance; `class` defaults to **private**.
- **C#:** `struct` is a **value type**; `class` is a **reference type**.
- **C:** `struct` only groups data; no member functions or access control.
- **Java:** no `struct`.

**🟢 TL;DR:** The answer depends on the language.

**🟣 Key mappings:**
- C++ → default access
- C# → value vs reference

---

### 🔴 Q97: What are `const` member functions in C++?

**🔵 Polished answer:**

A `const` member function promises not to modify the object's logical state, and can be called on `const` objects.

```cpp
class Account {
    long bal = 0;
    mutable int reads = 0;      // may change in const functions
public:
    long balance() const { ++reads; return bal; }
};
```

`mutable` suits caches and counters. It needs synchronization if shared between threads.

**🟢 TL;DR:** Read-only methods, enforced by the compiler.

**🟣 Key mappings:**
- `const` method → `this` is pointer-to-const
- `mutable` → internal bookkeeping

---

### 🔴 Q98: How do you unit test OOP code? What are mocks, stubs and fakes?

**🔵 Polished answer:**

Test **behaviour through public methods**, replacing slow or external dependencies with test doubles.

| Double | Role |
|---|---|
| Stub | Returns preset answers |
| Mock | Verifies expected interactions |
| Fake | Working but simplified implementation |
| Spy | Records calls for later checks |

**Design for testability:** inject dependencies, avoid global state, and inject clocks and random sources.

**🟢 TL;DR:** Loose coupling makes testing easy.

**🟣 Key mappings:**
- Fake → in-memory repository
- Mock → "was it called?"
- DI → enables doubles

---

### 🔴 Q99: What are the disadvantages of OOP? How does it compare with functional programming?

**🔵 Polished answer:**

**Disadvantages:** boilerplate, deep hierarchies, over-abstraction, hard-to-track mutable shared state, and possible overhead from indirection and scattered memory.

| Aspect | OOP | Functional |
|---|---|---|
| Unit | Object | Pure function |
| State | Encapsulated, often mutable | Preferably immutable |
| Easier to extend with | New types | New operations |

Modern codebases often **mix both**.

**🟢 TL;DR:** OOP suits stateful domains; it is not the answer to everything.

**🟣 Key mappings:**
- Data transformation → functional style
- Rich domain → OOP
- Hybrid → common in practice

---

### 🔴 Q100: What is message passing? How do objects communicate?

**🔵 Polished answer:**

Objects collaborate by **sending messages**: in most mainstream languages, calling methods. The receiver decides how to respond, which is the root of polymorphism.

In a broader sense, messages can also be **asynchronous**, using queues, events or actor mailboxes, which reduces coupling in time.

**🟢 TL;DR:** Ask an object to act; let it decide how.

**🟣 Key mappings:**
- Method call → synchronous message
- Event / queue → asynchronous message
- Receiver decides → polymorphism

---

## ✅ Last-Minute Revision Sheet

| If the interviewer says... | Think of... |
|---|---|
| "Protect the data" | Encapsulation |
| "Hide the complexity" | Abstraction |
| "Add a new type without editing code" | Polymorphism + OCP |
| "Many optional parameters" | Builder |
| "Only one instance" | Singleton or DI |
| "Swap the algorithm" | Strategy |
| "Behaviour depends on status" | State |
| "Notify everyone" | Observer |
| "Add features by wrapping" | Decorator |
| "Incompatible interface" | Adapter |

**Answer structure that works well:** define in one line, give an example, state a trade-off.

**All the best for your interview! 🚀**
