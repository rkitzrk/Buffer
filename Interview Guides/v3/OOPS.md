# 📘 **OOP Interview Questions for SDE Prep (C++)**

Ranked by how much they typically matter in interviews. Code snippets are trimmed: assume the needed `#include`s and `using namespace std;` (avoid that line in production headers).

## 🗂️ **Question Index**

### **🔴 Tier 1: Top 10**

- **Q1.** What is OOP? Explain its four pillars with real-world and C++ examples.
- **Q2.** What are a class and an object? How is memory allocated for them?
- **Q3.** What is the difference between encapsulation and abstraction?
- **Q4.** What is polymorphism? Compare compile-time and runtime polymorphism, and overloading vs overriding.
- **Q5.** What is a virtual function, and how does it work internally (vtable and vptr)?
- **Q6.** Abstract class vs interface. What is a pure virtual function?
- **Q7.** What are the types of inheritance? What is the diamond problem and how does virtual inheritance solve it?
- **Q8.** Explain constructors and destructors: types, order of execution, and why a base class needs a virtual destructor.
- **Q9.** Shallow copy vs deep copy. What are the Rule of 3, 5 and 0?
- **Q10.** Explain the SOLID principles with examples.

### **🟠 Tier 2: Top 25 (11–25)**

- **Q11.** What are access specifiers, and how do public, protected and private inheritance differ?
- **Q12.** Association vs aggregation vs composition. Why favor composition over inheritance?
- **Q13.** What are static data members and static member functions?
- **Q14.** Overriding vs function hiding. What do `override` and `final` do?
- **Q15.** What is the Singleton pattern? How do you make it thread-safe, and what are its drawbacks?
- **Q16.** What is object slicing and how do you prevent it?
- **Q17.** What is RAII? Explain `unique_ptr`, `shared_ptr` and `weak_ptr`.
- **Q18.** What is the `this` pointer?
- **Q19.** What is the difference between `struct` and `class` in C++?
- **Q20.** `new`/`delete` vs `malloc`/`free`?
- **Q21.** Explain the Factory Method and Abstract Factory patterns.
- **Q22.** What are friend functions and friend classes? Do they break encapsulation?
- **Q23.** What are `const` member functions, const correctness and `mutable`?
- **Q24.** What are move semantics and rvalue references?
- **Q25.** What is a member initializer list, and when is it mandatory?

### **🟡 Tier 3: Top 50 (26–50)**

- **Q26.** How do you approach an object-oriented design (LLD) question, for example a Parking Lot?
- **Q27.** How does `shared_ptr` work internally? What is a circular reference?
- **Q28.** Explain the Liskov Substitution Principle with the Square–Rectangle problem.
- **Q29.** What is the Strategy pattern?
- **Q30.** What is the Observer pattern?
- **Q31.** What are the C++ casts? How do `dynamic_cast` and RTTI work?
- **Q32.** What happens when a virtual function is called from a constructor or destructor?
- **Q33.** Can a constructor be virtual? What is the virtual constructor (clone) idiom?
- **Q34.** What determines the size of an object?
- **Q35.** Dependency Inversion vs Dependency Injection vs Inversion of Control?
- **Q36.** What are coupling and cohesion?
- **Q37.** What are memory leaks, dangling pointers and double deletes? How do you prevent them?
- **Q38.** What is operator overloading? Which operators cannot be overloaded?
- **Q39.** What does the `explicit` keyword do?
- **Q40.** When is the copy constructor called? Why must it take a reference? What is copy elision?
- **Q41.** What do `= default` and `= delete` do? How do you make a class non-copyable?
- **Q42.** Templates vs virtual functions: static vs dynamic polymorphism?
- **Q43.** Can a pure virtual function have a body? Why declare a pure virtual destructor?
- **Q44.** How do default arguments behave with virtual functions?
- **Q45.** How should exceptions be handled in constructors and destructors?
- **Q46.** What are the categories of design patterns?
- **Q47.** What is the Builder pattern?
- **Q48.** Adapter vs Decorator vs Proxy vs Facade?
- **Q49.** What are DRY, KISS, YAGNI and the Law of Demeter?
- **Q50.** How does overload resolution work? What is name mangling?

### **🟢 Tier 4: Top 100 (51–100)**

- **Q51.** Procedural vs object-oriented programming?
- **Q52.** Is C++ a pure object-oriented language? Object-based vs object-oriented?
- **Q53.** How does OOP differ between C++ and Java?
- **Q54.** In what order are members initialized, and why does it matter?
- **Q55.** What are delegating and inherited constructors?
- **Q56.** What is the copy-and-swap idiom? Why handle self-assignment?
- **Q57.** What are the exception safety guarantees?
- **Q58.** Why should move constructors be `noexcept`?
- **Q59.** `std::move` vs `std::forward`? What is perfect forwarding?
- **Q60.** What happens internally when you write `new T` and `delete p`?
- **Q61.** What is placement new?
- **Q62.** Can you overload `new` and `delete`? Why would you?
- **Q63.** How do you restrict objects to heap only or stack only?
- **Q64.** How do you design an immutable class?
- **Q65.** What is the static initialization order fiasco?
- **Q66.** What is the performance cost of virtual functions? Can they be inlined?
- **Q67.** Can a virtual function be static, private, or a friend?
- **Q68.** What are covariant return types?
- **Q69.** What is the Non-Virtual Interface (NVI) idiom?
- **Q70.** How is an object laid out with multiple inheritance?
- **Q71.** Who constructs a virtual base class?
- **Q72.** When would you use private inheritance instead of composition? What is EBO?
- **Q73.** What is CRTP (Curiously Recurring Template Pattern)?
- **Q74.** What is the pImpl idiom?
- **Q75.** What is type erasure?
- **Q76.** Function pointers vs functors vs lambdas vs `std::function`?
- **Q77.** What are pointers to member functions?
- **Q78.** What are nested and local classes?
- **Q79.** What is the "most vexing parse"?
- **Q80.** How do you make a class thread-safe?
- **Q81.** What is copy-on-write?
- **Q82.** What is the Template Method pattern?
- **Q83.** What is the State pattern?
- **Q84.** What is the Command pattern?
- **Q85.** What is the Prototype pattern?
- **Q86.** What is the Composite pattern?
- **Q87.** What is the Iterator pattern?
- **Q88.** What is the Flyweight pattern?
- **Q89.** What is the Chain of Responsibility pattern?
- **Q90.** What is the Visitor pattern and double dispatch?
- **Q91.** What is MVC?
- **Q92.** What relationships appear in a UML class diagram?
- **Q93.** What are the GRASP principles?
- **Q94.** What are common OOP anti-patterns and code smells?
- **Q95.** How does OOP design affect unit testing and mocking?
- **Q96.** Design an LRU cache using OOP.
- **Q97.** Design an elevator system.
- **Q98.** Design a logger.
- **Q99.** Design a movie seat booking system. How do you prevent double booking?
- **Q100.** Design a chess game.

---

# 🔴 **TIER 1: TOP 10 (Must Know)**

---

### 🔷 **Q1: What is OOP? Explain its four pillars with real-world and C++ examples.**

🟢 **Polished answer:**

**Object-Oriented Programming (OOP)** organizes software around **objects**, which bundle state (data) with behavior (functions). The goal is code that is modular, reusable and safe to change.

| Pillar | Meaning | Real-world example | C++ tool |
|---|---|---|---|
| **Encapsulation** | Bundle data with methods and control access to it | ATM: you cannot edit your balance directly | `private` members, public methods |
| **Abstraction** | Expose what it does, hide how it does it | Driving a car without knowing the engine | Abstract classes, headers, APIs |
| **Inheritance** | A new class reuses and extends an existing one | A car **is a** vehicle | `class Car : public Vehicle` |
| **Polymorphism** | One interface, many behaviors | "Speak" means bark for a dog, meow for a cat | Overloading, virtual functions, templates |

```cpp
class Animal {                       // abstraction
public:
    virtual void speak() const = 0;
    virtual ~Animal() = default;
};

class Dog : public Animal {          // inheritance
    string name;                     // encapsulation
public:
    explicit Dog(string n) : name(move(n)) {}
    void speak() const override { cout << name << ": Woof\n"; }
};

void makeSpeak(const Animal& a) { a.speak(); }   // polymorphism
```

**Interview tip:** finish by saying *why* it matters. New types can be added without rewriting the code that uses them.

🟠 **TL;DR:** OOP models a system as objects. Encapsulation protects, abstraction simplifies, inheritance reuses, polymorphism extends.

🟣 **Key mappings:**

- **Encapsulation** → data protection
- **Abstraction** → complexity hiding
- **Inheritance** → IS-A, reuse
- **Polymorphism** → one interface, many forms

---

### 🔷 **Q2: What are a class and an object? How is memory allocated for them?**

🟢 **Polished answer:**

- A **class** is a user-defined type: a blueprint describing data members and member functions.
- An **object** is an instance of that class, with its own storage, state and lifetime.

```cpp
class Car {
    int speed = 0;                  // one copy per object
    static int count;               // one copy per class
public:
    void accelerate() { speed += 10; }   // code is shared by all objects
};

Car a;                              // automatic storage (usually the stack)
auto b = make_unique<Car>();        // dynamic storage (heap)
```

**Memory facts interviewers probe:**

1. Defining a class creates no object and reserves no per-object memory.
2. Each object stores its own **non-static data members**.
3. Member functions are **not** stored inside objects. The object is passed to them through the hidden `this` pointer.
4. Static members live in static storage.
5. A polymorphic object usually also holds a hidden **vptr**.
6. An empty class has size of at least 1 byte, so that two objects have distinct addresses.

An object is described by its **identity** (which one), **state** (its data) and **behavior** (what it can do).

🟠 **TL;DR:** A class is the blueprint and an object is the built instance. Data is per object, function code is shared.

🟣 **Key mappings:**

- **Class** → type, blueprint
- **Object** → instance, identity + state + behavior
- **Non-static data** → per object
- **Functions and static data** → per class

---

### 🔷 **Q3: What is the difference between encapsulation and abstraction?**

🟢 **Polished answer:**

They work together but answer different questions.

| | **Encapsulation** | **Abstraction** |
|---|---|---|
| Question | Who may touch the data? | What should the user need to know? |
| Focus | Protecting internal state | Hiding complexity |
| Level | Implementation | Design |
| C++ tool | Access specifiers | Abstract classes, public interfaces |

```cpp
class PaymentGateway {                 // ABSTRACTION: callers only know pay()
public:
    virtual bool pay(long paise) = 0;
    virtual ~PaymentGateway() = default;
};

class Wallet : public PaymentGateway {
    long balance = 0;                  // ENCAPSULATION: cannot be set from outside
public:
    void deposit(long p) { if (p > 0) balance += p; }
    bool pay(long p) override {
        if (p <= 0 || p > balance) return false;
        balance -= p;
        return true;
    }
};
```

**Key insight:** encapsulation exists to protect **invariants** (balance never goes negative). Adding a blind getter and setter for every field is not real encapsulation.

🟠 **TL;DR:** Abstraction decides what to show. Encapsulation guards what is inside.

🟣 **Key mappings:**

- **Abstraction** → "what", design, interface
- **Encapsulation** → "how it is protected", `private`, invariants
- **Capsule analogy** → encapsulation
- **TV remote analogy** → abstraction

---

### 🔷 **Q4: What is polymorphism? Compare compile-time and runtime polymorphism, and overloading vs overriding.**

🟢 **Polished answer:**

**Polymorphism** means "many forms": the same name or interface behaves differently depending on the types involved.

| | **Compile-time (static)** | **Runtime (dynamic)** |
|---|---|---|
| Achieved by | Function overloading, operator overloading, templates | Virtual functions |
| Resolved | By the compiler | While the program runs |
| Based on | Declared types of the arguments | Actual type of the object |
| Cost | No dispatch overhead | Usually one indirect call |

```cpp
struct Printer {                               // OVERLOADING
    void print(int)    { cout << "int\n"; }
    void print(double) { cout << "double\n"; }
};

struct Base {
    virtual void show() const { cout << "Base\n"; }
    virtual ~Base() = default;
};
struct Derived : Base {                        // OVERRIDING
    void show() const override { cout << "Derived\n"; }
};

Base* p = new Derived;
p->show();      // Derived
delete p;
```

| | **Overloading** | **Overriding** |
|---|---|---|
| Scope | Same scope | Base and derived classes |
| Signature | Parameters **must** differ | Must match (covariant return allowed) |
| `virtual` needed | No | Yes, in the base |

**Trap:** you cannot overload on return type alone. Runtime polymorphism needs a base **pointer or reference**, not a copy.

🟠 **TL;DR:** Overloading is chosen at compile time by arguments. Overriding is chosen at run time by the object.

🟣 **Key mappings:**

- **Overloading** → early binding, same name, different parameters
- **Overriding** → late binding, same signature, `virtual`
- **Templates** → static polymorphism
- **Base pointer/reference** → runtime polymorphism

---

### 🔷 **Q5: What is a virtual function, and how does it work internally (vtable and vptr)?**

🟢 **Polished answer:**

A **virtual function** is a member function whose call through a base pointer or reference is resolved by the object's **dynamic type**.

**Typical implementation** (the standard does not mandate it):

1. The compiler builds one **vtable** per polymorphic class: a table of function addresses.
2. Each object stores a hidden **vptr** pointing to its class's vtable.
3. The constructor sets the vptr.
4. A call `p->f()` reads the vptr, looks up the slot for `f`, and calls that address.

```cpp
struct Shape  { virtual double area() const { return 0; }
                virtual void draw() const {}
                virtual ~Shape() = default; };
struct Circle : Shape { double r = 1;
                double area() const override { return 3.14159 * r * r; } };
```

```text
Circle object            Circle vtable
+---------+              +--------------------+
| vptr    | -----------> | &Circle::area      |
| r       |              | &Shape::draw       |  (inherited)
+---------+              | &Circle::~Circle   |
                         +--------------------+
```

**Costs:** one pointer per object, an extra indirection per call, and inlining is often prevented.

**Rules:** constructors and static functions cannot be virtual. Once virtual, a function stays virtual in all derived classes. Use `override` so the compiler catches signature mistakes.

🟠 **TL;DR:** The vptr in the object points to the class vtable, which selects the right override at run time.

🟣 **Key mappings:**

- **vtable** → one per class
- **vptr** → one per object (more with multiple inheritance)
- **Virtual call** → vptr → slot → function
- **`override`** → compile-time safety net

---

### 🔷 **Q6: Abstract class vs interface. What is a pure virtual function?**

🟢 **Polished answer:**

A **pure virtual function** is declared with `= 0`. A class with at least one is **abstract**: it cannot be instantiated, and a derived class stays abstract until every pure virtual function is overridden.

C++ has no `interface` keyword. By convention, an **interface** is a class with only pure virtual functions, no data, and a virtual destructor.

```cpp
class IFlyable {                       // interface: a capability
public:
    virtual void fly() = 0;
    virtual ~IFlyable() = default;
};

class Bird {                           // abstract class: shared base
protected:
    string name;
public:
    explicit Bird(string n) : name(move(n)) {}
    void eat() { cout << name << " eats\n"; }   // shared code
    virtual void sing() = 0;
    virtual ~Bird() = default;
};

class Sparrow : public Bird, public IFlyable {
public:
    Sparrow() : Bird("Sparrow") {}
    void sing() override { cout << "chirp\n"; }
    void fly()  override { cout << "flap\n"; }
};
```

| | **Abstract class** | **Interface** |
|---|---|---|
| Implementation | Allowed | None (by convention) |
| State | Allowed | None |
| Relationship | IS-A, shared identity | CAN-DO, capability |
| Multiple use | Possible, but riskier | Common and safe |

**You can** declare pointers and references to abstract classes, and they can have constructors.

🟠 **TL;DR:** An abstract class gives partial implementation. An interface gives only a contract.

🟣 **Key mappings:**

- **`= 0`** → pure virtual → abstract class
- **Abstract class** → shared code + contract
- **Interface** → contract only
- **Java `interface`** → C++ pure abstract class

---

### 🔷 **Q7: What are the types of inheritance? What is the diamond problem and how does virtual inheritance solve it?**

🟢 **Polished answer:**

**Inheritance** lets a derived class acquire the members of a base class and extend or specialize it.

| Type | Shape |
|---|---|
| Single | A → B |
| Multilevel | A → B → C |
| Hierarchical | A → B, A → C |
| Multiple | A and B → C |
| Hybrid | A mix of the above |

**Diamond problem:** `B` and `C` both inherit `A`, and `D` inherits `B` and `C`. `D` then holds **two copies** of `A`, so accessing its members is ambiguous.

```cpp
struct Person   { string name; };
struct Student  : virtual public Person {};
struct Employee : virtual public Person {};
struct TA       : public Student, public Employee {};

TA t;
t.name = "Asha";   // OK: exactly one Person subobject
```

With **virtual inheritance** there is a single shared base subobject.

**Important consequences:**

- The **most derived class** (`TA`) constructs the virtual base. Initializer calls to it from `Student` and `Employee` are ignored.
- It adds indirection and layout complexity.
- Without `virtual`, you can disambiguate with `t.Student::name`, but two copies still exist.

**Best practice:** use multiple inheritance mainly for stateless interfaces.

🟠 **TL;DR:** The diamond creates duplicate base copies. `virtual` inheritance keeps one shared copy.

🟣 **Key mappings:**

- **Diamond** → ambiguity + duplicate state
- **`virtual public Base`** → single shared subobject
- **Most derived class** → constructs the virtual base
- **Interfaces** → safest multiple inheritance

---

### 🔷 **Q8: Explain constructors and destructors: types, order of execution, and why a base class needs a virtual destructor.**

🟢 **Polished answer:**

A **constructor** initializes an object and establishes its invariants. A **destructor** releases resources when the object's lifetime ends.

**Constructor types:** default, parameterized, copy, move, delegating, and converting.

**Construction order:**

1. Virtual base classes
2. Direct base classes, in declaration order
3. Data members, in **declaration order** (not initializer-list order)
4. Constructor body

**Destruction** is the exact reverse.

```cpp
struct Base {
    Base()          { cout << "Base ctor\n"; }
    virtual ~Base() { cout << "Base dtor\n"; }
};
struct Derived : Base {
    int* data;
    Derived() : data(new int[100]) { cout << "Derived ctor\n"; }
    ~Derived() override { delete[] data; cout << "Derived dtor\n"; }
    Derived(const Derived&) = delete;            // owns raw memory
    Derived& operator=(const Derived&) = delete;
};

Base* p = new Derived;   // Base ctor, Derived ctor
delete p;                // Derived dtor, Base dtor
```

**Why virtual destructor?** Deleting a derived object through a base pointer without one is **undefined behavior**. In practice the derived destructor is often skipped and resources leak.

**Rule of thumb:** a base destructor should be either **public and virtual**, or **protected and non-virtual**.

Constructors cannot be virtual, because the object's type is not yet established when construction starts.

🟠 **TL;DR:** Build base first, destroy derived first. Polymorphic deletion needs a virtual destructor.

🟣 **Key mappings:**

- **Construction** → base → members → body
- **Destruction** → reverse order
- **`delete basePtr`** → virtual destructor
- **Initializer list** → follows declaration order

---

### 🔷 **Q9: Shallow copy vs deep copy. What are the Rule of 3, 5 and 0?**

🟢 **Polished answer:**

- **Shallow copy:** copies member values as they are. For a raw pointer, both objects point to the same memory.
- **Deep copy:** duplicates the owned resource too.

The compiler-generated copy is **memberwise**, which is shallow for raw pointers. That leads to double delete, dangling pointers and accidental shared changes.

```cpp
class Buffer {
    size_t n;
    int* data;
public:
    explicit Buffer(size_t n) : n(n), data(new int[n]()) {}
    ~Buffer() { delete[] data; }

    Buffer(const Buffer& o) : n(o.n), data(new int[o.n]) {      // deep copy
        copy(o.data, o.data + n, data);
    }
    Buffer(Buffer&& o) noexcept : n(o.n), data(o.data) {        // move: steal
        o.n = 0; o.data = nullptr;
    }
    Buffer& operator=(Buffer o) noexcept {      // handles copy and move assignment
        swap(n, o.n);
        swap(data, o.data);
        return *this;
    }
};
```

| Rule | Statement |
|---|---|
| **Rule of 3** | If you write a destructor, copy constructor or copy assignment, you likely need all three |
| **Rule of 5** | Add move constructor and move assignment |
| **Rule of 0** | Use `vector`, `string`, smart pointers, and write none of them |

**Copy constructor vs assignment:** `Buffer b = a;` constructs a new object. `b = a;` overwrites an existing one.

🟠 **TL;DR:** Raw ownership needs deep copy. Better still, let standard types own resources (Rule of 0).

🟣 **Key mappings:**

- **Shallow** → shared pointer value, double-free risk
- **Deep** → independent resource
- **Move** → ownership transfer
- **Rule of 0** → preferred default

---

### 🔷 **Q10: Explain the SOLID principles with examples.**

🟢 **Polished answer:**

| Letter | Principle | Meaning | Violation smell |
|---|---|---|---|
| **S** | Single Responsibility | One reason to change | `Invoice` calculates, prints and saves |
| **O** | Open/Closed | Open for extension, closed for modification | `switch(type)` edited for every new type |
| **L** | Liskov Substitution | Subtypes must work wherever the base works | `Penguin::fly()` throws |
| **I** | Interface Segregation | No forced, unused methods | A robot must implement `eat()` |
| **D** | Dependency Inversion | Depend on abstractions, not concrete classes | Service creates `MySQLDatabase` itself |

```cpp
class IRepository {                       // D: the abstraction
public:
    virtual void save(const string&) = 0;
    virtual ~IRepository() = default;
};

class IDiscount {                         // O: add discounts without edits
public:
    virtual double apply(double amt) const = 0;
    virtual ~IDiscount() = default;
};

class OrderService {                      // S: only coordinates an order
    IRepository& repo;
    const IDiscount& discount;
public:
    OrderService(IRepository& r, const IDiscount& d) : repo(r), discount(d) {}
    void place(double amt) { repo.save(to_string(discount.apply(amt))); }
};
```

**Interview tip:** say that SOLID is guidance, not law. Over-applying it creates many tiny classes and needless indirection.

🟠 **TL;DR:** Small focused classes, extend instead of edit, safe subtypes, lean interfaces, depend on abstractions.

🟣 **Key mappings:**

- **SRP** → cohesion
- **OCP** → polymorphism, Strategy
- **LSP** → behavioral contract
- **ISP** → small interfaces
- **DIP** → dependency injection

---

# 🟠 **TIER 2: TOP 25 (Questions 11–25)**

---

### 🔷 **Q11: What are access specifiers, and how do public, protected and private inheritance differ?**

🟢 **Polished answer:**

| Specifier | Own class and friends | Derived classes | Outside code |
|---|---|---|---|
| `public` | Yes | Yes | Yes |
| `protected` | Yes | Yes | No |
| `private` | Yes | No | No |

The **inheritance mode** caps how inherited members are exposed:

| Base member | `public` inheritance | `protected` inheritance | `private` inheritance |
|---|---|---|---|
| public | public | protected | private |
| protected | protected | protected | private |
| private | inaccessible | inaccessible | inaccessible |

- **Public** means IS-A. This is what you want almost always.
- **Private** means "implemented in terms of".
- **Protected** is rare.

Private members are still **inherited** (they occupy space in the object); they are just not directly accessible. Access control is per **class**, not per object, so a copy constructor can read `other.privateField`.

🟠 **TL;DR:** Specifiers control access to members. Inheritance mode limits what the derived class passes on.

🟣 **Key mappings:**

- **Public inheritance** → IS-A
- **Private inheritance** → implementation reuse
- **Default for `class`** → private
- **Default for `struct`** → public

---

### 🔷 **Q12: Association vs aggregation vs composition. Why favor composition over inheritance?**

🟢 **Polished answer:**

| Relationship | Meaning | Lifetime | Example |
|---|---|---|---|
| **Association** | Objects use or know each other | Independent | Teacher and Student |
| **Aggregation** | Weak HAS-A | Part can outlive the whole | Team has Players |
| **Composition** | Strong HAS-A, ownership | Part dies with the whole | House has Rooms |

```cpp
class Engine { public: void start() {} };
class Driver {};

class Car {
    Engine engine;                 // composition: owned
    Driver* driver = nullptr;      // aggregation: borrowed
public:
    void setDriver(Driver* d) { driver = d; }
    void start() { engine.start(); }   // delegation
};
```

**Why prefer composition:**

- Looser coupling: the part's internals stay hidden.
- Behavior can be swapped at run time.
- Avoids deep, fragile hierarchies and class explosion.
- Changes in a base class cannot silently break you.

Use inheritance when there is a true **IS-A** relationship and substitutability holds.

🟠 **TL;DR:** HAS-A is usually more flexible than IS-A.

🟣 **Key mappings:**

- **Composition** → owns, same lifetime
- **Aggregation** → holds a reference, independent lifetime
- **Association** → general link
- **Delegation** → composition's way of reusing code

---

### 🔷 **Q13: What are static data members and static member functions?**

🟢 **Polished answer:**

A **static** member belongs to the class, not to any object.

```cpp
class Session {
    static inline int active = 0;        // C++17: define inside the class
public:
    Session()  { ++active; }
    Session(const Session&) { ++active; }
    ~Session() { --active; }
    static int count() { return active; }
};

cout << Session::count();                // no object needed
```

- One shared copy, which exists even with zero objects.
- Static functions have **no `this` pointer**, so they can directly use only static members.
- They cannot be `virtual` or `const`-qualified.
- Before C++17, a static data member needs one definition outside the class (except certain constants).
- Shared mutable static state needs synchronization in multithreaded code.

**Uses:** instance counters, factory methods, shared configuration.

🟠 **TL;DR:** Static means one per class, callable without an object.

🟣 **Key mappings:**

- **Static data** → shared state
- **Static function** → no `this`
- **`Class::member`** → access syntax
- **Static + mutable** → thread-safety concern

---

### 🔷 **Q14: Overriding vs function hiding. What do `override` and `final` do?**

🟢 **Polished answer:**

A name declared in a derived class **hides all** base overloads of that name.

```cpp
struct Base {
    virtual void f(int) { cout << "Base int\n"; }
    void g(int)         { cout << "Base g\n"; }
    virtual ~Base() = default;
};
struct Derived : Base {
    void f(double) { cout << "Derived double\n"; }   // HIDES, does not override
    void g(int)    { cout << "Derived g\n"; }        // hides (not virtual)
};

Derived d;
d.f(5);          // Derived double
Base* p = &d;
p->f(5);         // Base int
p->g(5);         // Base g
```

- `override`: compile error if nothing is actually overridden.
- `final` on a function: no further overriding. On a class: no further inheritance.
- `using Base::f;` inside `Derived` brings the hidden overloads back.

🟠 **TL;DR:** A different signature hides instead of overriding. Always write `override`.

🟣 **Key mappings:**

- **Same signature + virtual** → override
- **Same name otherwise** → hiding
- **`using Base::name`** → unhide
- **`final`** → stop extension

---

### 🔷 **Q15: What is the Singleton pattern? How do you make it thread-safe, and what are its drawbacks?**

🟢 **Polished answer:**

Singleton guarantees **one instance** with a global access point.

```cpp
class Logger {
    Logger() = default;
public:
    Logger(const Logger&) = delete;
    Logger& operator=(const Logger&) = delete;

    static Logger& instance() {
        static Logger obj;       // initialization is thread-safe since C++11
        return obj;
    }
    void log(const string& msg) {
        lock_guard<mutex> lock(m);
        cout << msg << '\n';
    }
private:
    mutex m;
};
```

This is the **Meyers singleton**. Note that only **creation** is automatically thread-safe; the object's operations still need their own protection.

**Drawbacks:** hidden global state, tight coupling, hard unit testing, and destruction-order problems.

**Better alternative:** create one instance at startup and **inject** it where needed.

🟠 **TL;DR:** Private constructor, deleted copy, local static. Use sparingly.

🟣 **Key mappings:**

- **One instance** → private constructor
- **No clones** → deleted copy operations
- **Thread-safe lazy init** → local static
- **Testability problem** → dependency injection

---

### 🔷 **Q16: What is object slicing and how do you prevent it?**

🟢 **Polished answer:**

**Slicing** happens when a derived object is copied into a base **object**. Only the base part is copied; derived members and behavior are lost.

```cpp
struct Animal { virtual string sound() const { return "..."; }
                virtual ~Animal() = default; };
struct Cat : Animal { string sound() const override { return "Meow"; } };

void byValue(Animal a)      { cout << a.sound(); }   // "..."  (sliced)
void byRef(const Animal& a) { cout << a.sound(); }   // "Meow"

vector<Animal> bad;                    // slices every element
vector<unique_ptr<Animal>> good;       // keeps the dynamic type
good.push_back(make_unique<Cat>());
```

**Prevention:**

- Pass by reference or pointer.
- Store smart pointers in containers.
- Make the base abstract, or delete or protect its copy operations.
- Catch exceptions by `const&`.

🟠 **TL;DR:** Copying a derived object by value into a base chops off the derived part.

🟣 **Key mappings:**

- **Pass by value** → slicing
- **Pass by reference** → polymorphism preserved
- **Container of base objects** → avoid
- **`catch (const std::exception&)`** → correct

---

### 🔷 **Q17: What is RAII? Explain `unique_ptr`, `shared_ptr` and `weak_ptr`.**

🟢 **Polished answer:**

**RAII (Resource Acquisition Is Initialization):** acquire a resource in a constructor and release it in the destructor. Cleanup then happens automatically, including when exceptions unwind the stack.

```cpp
class File {
    FILE* f;
public:
    explicit File(const char* path) : f(fopen(path, "r")) {
        if (!f) throw runtime_error("open failed");
    }
    ~File() { fclose(f); }
    File(const File&) = delete;
    File& operator=(const File&) = delete;
};
```

| Smart pointer | Ownership | Copyable | Use when |
|---|---|---|---|
| `unique_ptr` | Exclusive | No (movable) | Default choice |
| `shared_ptr` | Shared, reference counted | Yes | Several real owners |
| `weak_ptr` | Non-owning observer | Yes | Breaking cycles, caches |

Prefer `make_unique` and `make_shared`. Raw pointers and references are fine for **non-owning** access.

**Other RAII types:** `lock_guard`, `fstream`, `vector`, `string`.

🟠 **TL;DR:** Tie resource lifetime to object lifetime. Default to `unique_ptr`.

🟣 **Key mappings:**

- **Constructor** → acquire
- **Destructor** → release
- **`unique_ptr`** → sole owner
- **`weak_ptr`** → `lock()` before use

---

### 🔷 **Q18: What is the `this` pointer?**

🟢 **Polished answer:**

`this` is a hidden pointer, available inside non-static member functions, to the object the function was called on.

```cpp
class Query {
    int limit = 10;
public:
    Query& setLimit(int limit) {
        this->limit = limit;     // resolves name shadowing
        return *this;            // enables chaining
    }
};

Query q;
q.setLimit(5).setLimit(20);
```

- Its type is `Query*`, or `const Query*` inside a `const` member function.
- It cannot be reassigned.
- Static functions do not have it.
- Used for chaining, self-assignment checks and passing the current object to others.
- To get a `shared_ptr` to `this`, derive from `enable_shared_from_this`. Never write `shared_ptr<Query>(this)` for an already-owned object.

🟠 **TL;DR:** `this` is how a shared member function knows which object it is working on.

🟣 **Key mappings:**

- **`return *this`** → method chaining
- **`this != &other`** → self-assignment check
- **Static function** → no `this`
- **`const` method** → pointer to const

---

### 🔷 **Q19: What is the difference between `struct` and `class` in C++?**

🟢 **Polished answer:**

In C++ they are almost identical. Both support constructors, methods, inheritance, virtual functions and templates.

| | `struct` | `class` |
|---|---|---|
| Default member access | public | private |
| Default inheritance | public | private |

`class` (not `struct`) can also introduce a template type parameter, as in `template <class T>`.

**Convention:** use `struct` for plain data with no invariants (a `Point`), and `class` when state must be protected.

**Compare with C:** a C struct cannot have member functions or access control.

**Compare with C#:** there, a struct is a value type and a class is a reference type. That distinction does **not** exist in C++.

🟠 **TL;DR:** The only core difference is default access.

🟣 **Key mappings:**

- **`struct`** → public by default, plain data
- **`class`** → private by default, invariants
- **Value vs reference type** → not decided by the keyword in C++

---

### 🔷 **Q20: `new`/`delete` vs `malloc`/`free`?**

🟢 **Polished answer:**

| | `new` / `delete` | `malloc` / `free` |
|---|---|---|
| Kind | Operators | C library functions |
| Constructor / destructor | Called | Not called |
| Return type | Typed pointer | `void*` |
| Size | Computed automatically | You specify bytes |
| Failure | Throws `bad_alloc` | Returns `NULL` |
| Overloadable | Yes | No |

```cpp
auto* a = new string("hi");      delete a;
auto* arr = new int[10];         delete[] arr;
int* m = static_cast<int*>(malloc(10 * sizeof(int)));
free(m);
```

**Rules:** never mix the pairs, and match `new[]` with `delete[]`. Mismatches are undefined behavior. `new (nothrow) T` returns `nullptr` instead of throwing. In modern code, avoid naked `new` and use containers or smart pointers.

🟠 **TL;DR:** `new` builds objects. `malloc` only hands out raw bytes.

🟣 **Key mappings:**

- **`new`** → allocate + construct
- **`delete`** → destroy + deallocate
- **`new[]`** → `delete[]`
- **`malloc`** → raw memory

---

### 🔷 **Q21: Explain the Factory Method and Abstract Factory patterns.**

🟢 **Polished answer:**

Both separate **object creation** from object use.

- **Simple factory** (an idiom, not a GoF pattern): one function chooses the class.
- **Factory Method:** a virtual creation method that subclasses override.
- **Abstract Factory:** creates **families** of related objects.

```cpp
struct Button { virtual void draw() = 0; virtual ~Button() = default; };
struct DarkButton : Button { void draw() override { cout << "dark\n"; } };

class Dialog {
public:
    void render() { createButton()->draw(); }
    virtual ~Dialog() = default;
protected:
    virtual unique_ptr<Button> createButton() = 0;   // factory method
};
class DarkDialog : public Dialog {
    unique_ptr<Button> createButton() override { return make_unique<DarkButton>(); }
};

struct Checkbox { virtual ~Checkbox() = default; };
struct UIFactory {                                   // abstract factory
    virtual unique_ptr<Button> button() = 0;
    virtual unique_ptr<Checkbox> checkbox() = 0;
    virtual ~UIFactory() = default;
};
```

🟠 **TL;DR:** Factory Method creates one product through overriding. Abstract Factory creates a matching set.

🟣 **Key mappings:**

- **Factory Method** → inheritance, one product
- **Abstract Factory** → composition, product family
- **Benefit** → OCP, decoupling from concrete types

---

### 🔷 **Q22: What are friend functions and friend classes? Do they break encapsulation?**

🟢 **Polished answer:**

A **friend** is a non-member function or another class that is granted access to private and protected members.

```cpp
class Money {
    long paise;
    friend ostream& operator<<(ostream& os, const Money& m) {
        return os << m.paise / 100.0;
    }
    friend class Auditor;
public:
    explicit Money(long p) : paise(p) {}
};
```

Friendship is:

- **Granted**, never taken
- **Not mutual**
- **Not inherited**
- **Not transitive**

**Encapsulation:** used carefully, a friend is part of the class's interface and can be better than exposing public getters. Overuse creates tight coupling.

**Common uses:** stream operators, symmetric binary operators, tightly paired classes such as a container and its iterator, and tests.

🟠 **TL;DR:** A friend is a trusted outsider with private access.

🟣 **Key mappings:**

- **`operator<<`** → typical friend
- **Friendship** → one-way, not inherited
- **Overuse** → coupling

---

### 🔷 **Q23: What are `const` member functions, const correctness and `mutable`?**

🟢 **Polished answer:**

A `const` member function promises not to modify the object's observable state. Only `const` functions can be called on `const` objects or through `const&`.

```cpp
class Matrix {
    vector<int> v{1, 2, 3};
    mutable optional<long> cache;              // may change inside const
public:
    int  at(size_t i) const { return v[i]; }   // read
    int& at(size_t i)       { cache.reset(); return v[i]; }  // write
    long sum() const {
        if (!cache) cache = accumulate(v.begin(), v.end(), 0L);
        return *cache;
    }
};
```

- Functions can be overloaded on `const`.
- `mutable` suits caches, mutexes and counters.
- `const` is **shallow** for pointer members: the pointer cannot change, but the pointee can.
- The standard library assumes `const` operations are safe to call concurrently, so protect `mutable` data in threaded code.

🟠 **TL;DR:** Mark every non-mutating method `const`.

🟣 **Key mappings:**

- **`f() const`** → read-only method
- **`const T&`** → cheap, safe parameter
- **`mutable`** → logical constness

---

### 🔷 **Q24: What are move semantics and rvalue references?**

🟢 **Polished answer:**

**Move semantics** transfer resources from an object that no longer needs them, instead of copying.

- An **lvalue** has identity (a named variable).
- An **rvalue** is typically a temporary.
- `T&&` binds to rvalues.

```cpp
vector<string> names;
string s(1000, 'x');
names.push_back(s);              // copy
names.push_back(move(s));        // move: steals the buffer
s = "reused";                    // OK: a moved-from string can be reassigned
```

**Facts:**

- `std::move` does not move anything. It is a **cast** to an rvalue.
- A moved-from object must stay destructible and assignable.
- Mark move operations `noexcept`, otherwise `vector` may copy during reallocation.
- Moving a `const` object silently copies.
- Declaring a destructor or copy operation suppresses the implicit move operations.

🟠 **TL;DR:** Move means steal the resource rather than duplicate it.

🟣 **Key mappings:**

- **`T&&`** → rvalue reference
- **`std::move`** → cast only
- **Move constructor** → pointer transfer, null the source
- **`noexcept`** → containers will move

---

### 🔷 **Q25: What is a member initializer list, and when is it mandatory?**

🟢 **Polished answer:**

It initializes bases and members **before** the constructor body runs. Assigning inside the body means initialize first, then overwrite.

```cpp
class Base { public: explicit Base(int) {} };

class Widget : public Base {
    const int id;
    int& ref;
    string name;
public:
    Widget(int id, int& r, string n)
        : Base(id), id(id), ref(r), name(move(n)) {}
};
```

**Mandatory for:**

1. `const` members without a default member initializer
2. Reference members without a default member initializer
3. Members with no default constructor
4. Base classes with no default constructor

**Trap:** members initialize in **declaration order**, whatever order the list is written in.

🟠 **TL;DR:** Initialize, do not assign. Some members leave you no choice.

🟣 **Key mappings:**

- **`const` / reference** → initializer list
- **No default constructor** → initializer list
- **Order** → declaration order
- **Benefit** → avoids double work

---

# 🟡 **TIER 3: TOP 50 (Questions 26–50)**

---

### 🔷 **Q26: How do you approach an object-oriented design (LLD) question, for example a Parking Lot?**

🟢 **Polished answer:**

1. **Clarify requirements:** vehicle types, floors, pricing, multiple gates.
2. **Find entities (nouns):** `ParkingLot`, `Floor`, `Spot`, `Vehicle`, `Ticket`.
3. **Find behaviors (verbs):** park, unpark, calculate fee.
4. **Define relationships:** lot owns floors, floors own spots, ticket refers to a vehicle and a spot.
5. **Mark what varies:** pricing and spot allocation become interfaces.
6. **Handle concurrency and edge cases:** two gates assigning one spot, lot full, lost ticket.

```cpp
struct PricingStrategy {
    virtual long fee(int minutes) const = 0;
    virtual ~PricingStrategy() = default;
};
struct SpotStrategy {
    virtual Spot* find(VehicleType) = 0;
    virtual ~SpotStrategy() = default;
};
class ParkingLot {
    vector<Floor> floors;
    unique_ptr<PricingStrategy> pricing;
    unique_ptr<SpotStrategy> allocator;
public:
    Ticket park(const Vehicle& v);
    long unpark(const Ticket& t);
};
```

*(This is a design sketch; the domain types are left undefined.)*

🟠 **TL;DR:** Requirements → entities → relationships → interfaces for what changes → edge cases.

🟣 **Key mappings:**

- **Nouns** → classes
- **Verbs** → methods
- **Variation points** → Strategy
- **Multiple gates** → locking

---

### 🔷 **Q27: How does `shared_ptr` work internally? What is a circular reference?**

🟢 **Polished answer:**

A `shared_ptr` refers to the object and to a **control block** holding the strong count, weak count and deleter. The object dies when the strong count reaches zero; the control block lives until the weak count is also zero.

```cpp
struct Node {
    shared_ptr<Node> next;
    weak_ptr<Node> prev;       // weak breaks the cycle
};
auto a = make_shared<Node>();
auto b = make_shared<Node>();
a->next = b;
b->prev = a;
if (auto p = b->prev.lock()) { /* safe to use */ }
```

If both links were `shared_ptr`, neither count would reach zero, causing a leak.

- Count updates are atomic, but the **pointed object** is not thread-safe.
- `make_shared` uses one allocation, but the memory stays until all `weak_ptr`s are gone.
- Creating two `shared_ptr`s from one raw pointer causes a double delete.

🟠 **TL;DR:** Reference counting fails on cycles; use `weak_ptr` for back links.

🟣 **Key mappings:**

- **Strong count** → object lifetime
- **Weak count** → control block lifetime
- **Cycle** → leak → `weak_ptr`

---

### 🔷 **Q28: Explain the Liskov Substitution Principle with the Square–Rectangle problem.**

🟢 **Polished answer:**

A subtype must honor the **behavioral contract** of its base, not just its signatures.

```cpp
class Rectangle {
protected:
    int w = 0, h = 0;
public:
    virtual void setW(int v) { w = v; }
    virtual void setH(int v) { h = v; }
    int area() const { return w * h; }
    virtual ~Rectangle() = default;
};
class Square : public Rectangle {
public:
    void setW(int v) override { w = h = v; }
    void setH(int v) override { w = h = v; }
};

void test(Rectangle& r) {
    r.setW(5); r.setH(4);
    assert(r.area() == 20);     // fails for Square (16)
}
```

**Rules:** do not strengthen preconditions, do not weaken postconditions, and preserve invariants.

**Fix:** make both implement a `Shape` interface, or make them immutable and unrelated by inheritance.

🟠 **TL;DR:** "Is a" in mathematics is not necessarily "is a" in code.

🟣 **Key mappings:**

- **LSP** → substitutability
- **Throwing "not supported"** → likely violation
- **Fix** → restructure hierarchy

---

### 🔷 **Q29: What is the Strategy pattern?**

🟢 **Polished answer:**

Strategy defines a family of interchangeable algorithms behind one interface, so the behavior can be chosen at run time.

```cpp
struct SortStrategy {
    virtual void sort(vector<int>&) = 0;
    virtual ~SortStrategy() = default;
};
struct Ascending : SortStrategy {
    void sort(vector<int>& v) override { std::sort(v.begin(), v.end()); }
};
class Report {
    unique_ptr<SortStrategy> s;
public:
    explicit Report(unique_ptr<SortStrategy> s) : s(move(s)) {}
    void setStrategy(unique_ptr<SortStrategy> n) { s = move(n); }
    void run(vector<int>& data) { s->sort(data); }
};
```

It replaces long `if`/`switch` chains and follows OCP. For simple cases a lambda or `std::function` is enough.

**Examples:** payment methods, pricing rules, compression algorithms.

🟠 **TL;DR:** Plug in the algorithm instead of hardcoding it.

🟣 **Key mappings:**

- **Strategy** → swappable behavior
- **Composition** → over subclassing
- **STL comparator** → lightweight strategy

---

### 🔷 **Q30: What is the Observer pattern?**

🟢 **Polished answer:**

A **subject** notifies all registered **observers** when its state changes (one-to-many).

```cpp
struct Observer {
    virtual void onPrice(double) = 0;
    virtual ~Observer() = default;
};
class Stock {
    vector<weak_ptr<Observer>> obs;
public:
    void subscribe(const shared_ptr<Observer>& o) { obs.push_back(o); }
    void setPrice(double p) {
        for (auto& w : obs)
            if (auto o = w.lock()) o->onPrice(p);
    }
};
```

`weak_ptr` avoids calling destroyed observers. In production, also remove expired entries and consider thread safety and re-entrancy (subscribing during notification).

**Examples:** UI events, publish/subscribe systems, MVC.

🟠 **TL;DR:** Publish once, all subscribers react.

🟣 **Key mappings:**

- **Subject** → publisher
- **Observer** → subscriber
- **Lapsed listener** → `weak_ptr` or unsubscribe

---

### 🔷 **Q31: What are the C++ casts? How do `dynamic_cast` and RTTI work?**

🟢 **Polished answer:**

| Cast | Purpose | Checked |
|---|---|---|
| `static_cast` | Related types, numeric conversions, upcasts | Compile time only |
| `dynamic_cast` | Safe downcast and cross-cast | Run time |
| `const_cast` | Add or remove `const` | None |
| `reinterpret_cast` | Reinterpret bits or addresses | None |

```cpp
Base* b = getObject();
if (auto* d = dynamic_cast<Derived*>(b)) d->special();   // nullptr on failure
// dynamic_cast<Derived&>(*b) throws std::bad_cast on failure
```

**RTTI** provides `typeid` and `dynamic_cast`. A checked downcast needs a **polymorphic** base (at least one virtual function).

Writing to an object that was originally declared `const`, after `const_cast`, is undefined behavior. Frequent downcasting suggests a missing virtual function.

🟠 **TL;DR:** Use the most specific cast; `dynamic_cast` is the safe downcast.

🟣 **Key mappings:**

- **Upcast** → implicit, always safe
- **Downcast** → `dynamic_cast`
- **RTTI** → needs virtual functions for runtime type

---

### 🔷 **Q32: What happens when a virtual function is called from a constructor or destructor?**

🟢 **Polished answer:**

The call resolves to the version of the **class currently being constructed or destroyed**, not a more derived override.

```cpp
struct Base {
    Base() { init(); }
    virtual void init() { cout << "Base\n"; }
    virtual ~Base() = default;
};
struct Derived : Base {
    void init() override { cout << "Derived\n"; }
};
Derived d;    // prints "Base"
```

During `Base()` the derived members do not exist yet, so dispatching to them would be unsafe. If the function is **pure** virtual there, the call is undefined behavior (often a "pure virtual function called" crash).

**Fix:** pass the needed data to the base constructor, or use a factory that calls `init()` after construction.

🟠 **TL;DR:** No downward dispatch during construction or destruction.

🟣 **Key mappings:**

- **In constructor** → current class version
- **Pure virtual call** → UB
- **Fix** → factory / two-step creation

---

### 🔷 **Q33: Can a constructor be virtual? What is the virtual constructor (clone) idiom?**

🟢 **Polished answer:**

**No.** Virtual dispatch needs an existing object with a known dynamic type, and a constructor is what creates it.

The same effect is achieved with a virtual `clone()` or a factory.

```cpp
struct Shape {
    virtual unique_ptr<Shape> clone() const = 0;
    virtual ~Shape() = default;
};
struct Circle : Shape {
    int r = 5;
    unique_ptr<Shape> clone() const override {
        return make_unique<Circle>(*this);
    }
};

unique_ptr<Shape> a = make_unique<Circle>();
auto b = a->clone();      // a Circle, copied without knowing its type
```

🟠 **TL;DR:** Constructors cannot be virtual; use `clone()` for polymorphic copying.

🟣 **Key mappings:**

- **Virtual constructor** → `clone()` / factory
- **Polymorphic copy** → avoids slicing
- **Destructor** → can be virtual

---

### 🔷 **Q34: What determines the size of an object?**

🟢 **Polished answer:**

`sizeof` depends on non-static data members, alignment padding, base subobjects and any hidden vptr. Ordinary functions and static members add nothing.

```cpp
struct Empty {};                              // 1
struct A { char c; int i; char d; };          // typically 12
struct B { int i; char c; char d; };          // typically 8
struct V { virtual void f() {} int x; };      // typically 16 on 64-bit
```

- Reordering members can reduce padding.
- One virtual function or ten: still one vptr with single inheritance.
- An empty base can take no space (**Empty Base Optimization**).
- Exact values are implementation-dependent.

🟠 **TL;DR:** Data + padding + vptr. Never functions or statics.

🟣 **Key mappings:**

- **Empty class** → 1 byte
- **Padding** → alignment
- **Virtual** → adds vptr

---

### 🔷 **Q35: Dependency Inversion vs Dependency Injection vs Inversion of Control?**

🟢 **Polished answer:**

- **Dependency Inversion (principle):** high-level and low-level modules both depend on abstractions.
- **Dependency Injection (technique):** an object receives its dependencies instead of creating them.
- **Inversion of Control (broad idea):** a framework or caller controls flow or wiring rather than your class.

```cpp
class Service {
    ILogger& log;
public:
    explicit Service(ILogger& l) : log(l) {}   // constructor injection
};
```

Injection styles are constructor (preferred), setter and interface. The main benefit is testability: pass a fake logger in tests.

🟠 **TL;DR:** DIP is the goal, DI is one way to reach it.

🟣 **Key mappings:**

- **DIP** → design principle
- **DI** → pass dependencies in
- **IoC** → "don't call us, we call you"

---

### 🔷 **Q36: What are coupling and cohesion?**

🟢 **Polished answer:**

- **Coupling:** how strongly modules depend on each other. Aim **low**.
- **Cohesion:** how closely the responsibilities inside one module relate. Aim **high**.

A `Utils` class that sends email, parses dates and computes tax has low cohesion. A service reaching into another object's internal containers has high coupling.

**Improve them with:** interfaces, dependency injection, hiding internals, splitting by responsibility, and events.

The payoff is that changes stay local and testing is easier.

🟠 **TL;DR:** Low coupling, high cohesion.

🟣 **Key mappings:**

- **SRP** → cohesion
- **DIP / interfaces** → loose coupling
- **God class** → low cohesion

---

### 🔷 **Q37: What are memory leaks, dangling pointers and double deletes? How do you prevent them?**

🟢 **Polished answer:**

| Bug | Cause | Effect |
|---|---|---|
| Memory leak | Allocation never freed | Growing memory use |
| Dangling pointer | Pointer to a destroyed object | Undefined behavior |
| Double delete | Freeing the same memory twice | Undefined behavior |
| Wild pointer | Uninitialized pointer | Undefined behavior |

```cpp
int* p = new int(1);
int* q = p;
delete p;          // q and p are now dangling
p = nullptr;       // does not fix q
```

**Prevention:** RAII, containers and smart pointers, Rule of 0, never return references to locals, and watch for iterator invalidation. **Tools:** AddressSanitizer and Valgrind.

🟠 **TL;DR:** Clear ownership prevents most memory bugs.

🟣 **Key mappings:**

- **Leak** → missing release
- **Dangling** → use after free
- **Cure** → RAII

---

### 🔷 **Q38: What is operator overloading? Which operators cannot be overloaded?**

🟢 **Polished answer:**

It gives operators meaning for user-defined types.

```cpp
struct Vec {
    int x = 0, y = 0;
    Vec& operator+=(const Vec& o) { x += o.x; y += o.y; return *this; }
    friend Vec operator+(Vec a, const Vec& b) { return a += b; }
    bool operator==(const Vec&) const = default;      // C++20
};
```

- **Cannot overload:** `::`, `.`, `.*`, `?:`, `sizeof`, `typeid`, `alignof`.
- **Must be members:** `=`, `()`, `[]`, `->`.
- Precedence, associativity and number of operands cannot change.
- New operators cannot be invented.
- Overloaded `&&` and `||` lose short-circuiting.

Keep meanings intuitive: `+` should not modify its operands.

🟠 **TL;DR:** Make custom types behave naturally, without surprises.

🟣 **Key mappings:**

- **Symmetric operators** → non-member
- **Compound assignment** → member, return `*this`
- **`<<` `>>`** → non-member friend

---

### 🔷 **Q39: What does the `explicit` keyword do?**

🟢 **Polished answer:**

It stops a constructor or conversion operator from being used for **implicit** conversion.

```cpp
struct Array { explicit Array(int n) {} };
void use(const Array&) {}

Array a(10);      // OK
// Array b = 10;  // error
// use(10);       // error: would silently build an Array of size 10
use(Array(10));   // OK
```

Also applies to conversion operators, such as `explicit operator bool() const`, which still works inside `if (obj)`.

**Guideline:** mark single-argument constructors `explicit` unless implicit conversion is really intended.

🟠 **TL;DR:** No surprise conversions.

🟣 **Key mappings:**

- **Single-argument constructor** → converting constructor
- **`explicit`** → direct initialization only
- **`explicit operator bool`** → safe truth test

---

### 🔷 **Q40: When is the copy constructor called? Why must it take a reference? What is copy elision?**

🟢 **Polished answer:**

**Called when:** initializing from an lvalue of the same type (`T b = a;`), passing an lvalue by value, throwing or catching by value in some cases, and returning when neither move nor elision applies.

```cpp
T(const T& other);   // correct
// T(T other);       // ill-formed: passing by value would need a copy, forever
```

**Copy elision** constructs the object directly in its destination.

```cpp
T make() { return T(); }      // guaranteed elision since C++17
T named() { T t; return t; }  // NRVO: allowed, not guaranteed
```

Do not write `return std::move(t);` for a local; it blocks NRVO.

🟠 **TL;DR:** Copies happen for new objects from existing ones, unless moved or elided.

🟣 **Key mappings:**

- **`T b = a;`** → copy constructor
- **`b = a;`** → copy assignment
- **RVO / NRVO** → no copy at all

---

### 🔷 **Q41: What do `= default` and `= delete` do? How do you make a class non-copyable?**

🟢 **Polished answer:**

- `= default` asks the compiler to generate the special member.
- `= delete` makes using the function a compile error.

```cpp
class Connection {
public:
    Connection() = default;
    Connection(const Connection&) = delete;
    Connection& operator=(const Connection&) = delete;
    Connection(Connection&&) = default;
    Connection& operator=(Connection&&) = default;
};
```

`= delete` also works on ordinary overloads, for example to reject `void f(double) = delete;`. It is clearer than the old trick of declaring private, undefined functions.

🟠 **TL;DR:** Default to opt in, delete to forbid.

🟣 **Key mappings:**

- **Unique resource** → delete copy
- **Transferable** → keep move
- **`= default`** → compiler version

---

### 🔷 **Q42: Templates vs virtual functions: static vs dynamic polymorphism?**

🟢 **Polished answer:**

```cpp
template <class T>
void renderStatic(const T& s) { s.draw(); }           // any type with draw()

void renderDynamic(const Shape& s) { s.draw(); }      // any class derived from Shape
```

| | Templates | Virtual |
|---|---|---|
| Binding | Compile time | Run time |
| Speed | Inlinable | Indirect call |
| Binary size | Can grow | Usually smaller |
| Mixed-type container | Not directly | Yes |
| Contract | Implicit, or C++20 concepts | Base class |

Choose templates when types are known at compile time and speed matters; virtual functions when types are decided at run time.

🟠 **TL;DR:** Templates trade run-time flexibility for speed.

🟣 **Key mappings:**

- **Template** → duck typing at compile time
- **Virtual** → heterogeneous collections
- **Concepts** → readable constraints

---

### 🔷 **Q43: Can a pure virtual function have a body? Why declare a pure virtual destructor?**

🟢 **Polished answer:**

**Yes.** The body must be defined outside the class, and the class remains abstract.

```cpp
struct Base {
    virtual void log() = 0;
    virtual ~Base() = 0;
};
void Base::log() { cout << "common\n"; }
Base::~Base() = default;               // REQUIRED

struct Derived : Base {
    void log() override { Base::log(); }
};
```

A **pure virtual destructor** makes a class abstract when no other function is a natural candidate. It must be defined, because derived destructors always call it.

🟠 **TL;DR:** Pure means "must override", not "cannot have code".

🟣 **Key mappings:**

- **Pure + body** → optional default behavior
- **Pure destructor** → must be defined
- **Call** → `Base::f()`

---

### 🔷 **Q44: How do default arguments behave with virtual functions?**

🟢 **Polished answer:**

The function body is chosen by the **dynamic** type, but default arguments by the **static** type.

```cpp
struct Base {
    virtual void show(int x = 10) { cout << "Base " << x; }
    virtual ~Base() = default;
};
struct Derived : Base {
    void show(int x = 20) override { cout << "Derived " << x; }
};

Base* p = new Derived;
p->show();      // Derived 10
delete p;
```

**Guideline:** never redefine a default argument in an override.

🟠 **TL;DR:** Body is dynamic, defaults are static.

🟣 **Key mappings:**

- **Function** → object type
- **Default value** → pointer type
- **Classic output question** → "Derived 10"

---

### 🔷 **Q45: How should exceptions be handled in constructors and destructors?**

🟢 **Polished answer:**

**Constructors** may throw; it is the normal way to report failure. The object never existed, so its destructor does **not** run. Fully constructed bases and members **are** destroyed.

```cpp
class Bad {
    int* a = new int[10];
public:
    Bad() { throw runtime_error("x"); }   // leaks a
    ~Bad() { delete[] a; }
};
```

Using `vector<int>` or `unique_ptr` for `a` fixes the leak.

**Destructors** should not throw. They are `noexcept` by default since C++11, so an escaping exception calls `std::terminate`. Catch and log inside, or offer an explicit `close()` that can report errors.

**Stack unwinding:** locals are destroyed in reverse order while an exception propagates.

🟠 **TL;DR:** Throw from constructors, never from destructors.

🟣 **Key mappings:**

- **Failed constructor** → no destructor
- **Members** → cleaned automatically
- **RAII** → exception safety

---

### 🔷 **Q46: What are the categories of design patterns?**

🟢 **Polished answer:**

A design pattern is a reusable solution template for a recurring design problem. The Gang of Four describe 23.

| Category | Concern | Examples |
|---|---|---|
| **Creational** | How objects are made | Singleton, Factory Method, Abstract Factory, Builder, Prototype |
| **Structural** | How objects are composed | Adapter, Decorator, Facade, Proxy, Composite, Flyweight, Bridge |
| **Behavioral** | How objects interact | Strategy, Observer, Command, State, Iterator, Template Method, Visitor |

Explain the **problem** first, then the pattern. Forcing patterns where none are needed is itself a design smell.

🟠 **TL;DR:** Create, compose, communicate.

🟣 **Key mappings:**

- **Creational** → instantiation
- **Structural** → assembly
- **Behavioral** → collaboration

---

### 🔷 **Q47: What is the Builder pattern?**

🟢 **Polished answer:**

Builder constructs a complex object step by step, avoiding constructors with many parameters.

```cpp
class HttpRequest {
    string url, method = "GET";
    int timeout = 30;
public:
    class Builder;
};

class HttpRequest::Builder {
    HttpRequest r;
public:
    explicit Builder(string url) { r.url = move(url); }
    Builder& method(string m) { r.method = move(m); return *this; }
    Builder& timeout(int t)   { r.timeout = t; return *this; }
    HttpRequest build() const { return r; }
};

auto req = HttpRequest::Builder("/api").method("POST").timeout(5).build();
```

`build()` is a good place to validate combinations, and the result can be immutable.

🟠 **TL;DR:** Readable step-by-step construction of complex objects.

🟣 **Key mappings:**

- **Telescoping constructor** → Builder
- **Fluent API** → `return *this`
- **Validation** → `build()`

---

### 🔷 **Q48: Adapter vs Decorator vs Proxy vs Facade?**

🟢 **Polished answer:**

All four wrap something; their **intent** differs.

| Pattern | Intent | Interface | Example |
|---|---|---|---|
| **Adapter** | Make incompatible things work | Changes it | Wrap a legacy XML API |
| **Decorator** | Add behavior dynamically | Same | Compression around a stream |
| **Proxy** | Control access | Same | Lazy loading, caching, auth |
| **Facade** | Simplify a subsystem | New, simpler | `VideoConverter.convert()` |

```cpp
struct Coffee   { virtual int cost() const { return 50; } virtual ~Coffee() = default; };
struct WithMilk : Coffee {                     // Decorator
    unique_ptr<Coffee> inner;
    explicit WithMilk(unique_ptr<Coffee> c) : inner(move(c)) {}
    int cost() const override { return inner->cost() + 10; }
};
```

🟠 **TL;DR:** Adapter converts, Decorator adds, Proxy guards, Facade simplifies.

🟣 **Key mappings:**

- **Adapter** → translator
- **Decorator** → layers
- **Proxy** → gatekeeper
- **Facade** → front desk

---

### 🔷 **Q49: What are DRY, KISS, YAGNI and the Law of Demeter?**

🟢 **Polished answer:**

- **DRY (Don't Repeat Yourself):** each piece of knowledge has one authoritative place.
- **KISS (Keep It Simple):** prefer the simplest design that works.
- **YAGNI (You Aren't Gonna Need It):** do not build for imagined requirements.
- **Law of Demeter:** talk to immediate collaborators, not strangers.

```cpp
order.getCustomer().getAddress().getCity();   // exposes the whole structure
order.shippingCity();                         // better
```

These can conflict: merging code that only looks similar creates bad coupling.

🟠 **TL;DR:** One source of truth, keep it simple, build what is needed, do not reach through objects.

🟣 **Key mappings:**

- **DRY** → no duplicated logic
- **YAGNI** → no speculation
- **Demeter** → no "train wrecks"

---

### 🔷 **Q50: How does overload resolution work? What is name mangling?**

🟢 **Polished answer:**

The compiler collects candidates with the name, keeps the **viable** ones, and picks the best conversion. The ranking is roughly: exact match, promotion, standard conversion, user-defined conversion, ellipsis.

```cpp
void f(int);
void f(double);
f('a');     // f(int): promotion
f(3.5f);    // f(double): promotion
f(10L);     // ERROR: ambiguous
```

The **return type** does not participate, so functions cannot differ only by it.

**Name mangling** encodes parameter types, namespace and class into the linker symbol so overloads stay distinct. `extern "C"` disables it, which is why C-linkage functions cannot be overloaded.

🟠 **TL;DR:** Best argument match wins; ties are errors.

🟣 **Key mappings:**

- **Promotion** beats **conversion**
- **Return type** → ignored
- **Mangling** → how overloads link

---

# 🟢 **TIER 4: TOP 100 (Questions 51–100)**

---

### 🔷 **Q51: Procedural vs object-oriented programming?**

🟢 **Polished answer:**

Procedural programming organizes code as functions acting on data. OOP organizes it as objects that own data and behavior and collaborate by **message passing** (in C++, calling member functions).

Procedural suits small scripts and data pipelines. OOP helps large systems with many entities and changing behavior. Neither is always better; C++ supports both.

🟠 **TL;DR:** Procedural centers on steps, OOP on objects.

🟣 **Key mappings:**

- **Procedural** → functions first
- **OOP** → data + behavior together
- **Message** → method call

---

### 🔷 **Q52: Is C++ a pure object-oriented language? Object-based vs object-oriented?**

🟢 **Polished answer:**

C++ is **not pure OOP**; it is multi-paradigm. It has free functions (including `main`), primitive types that are not class objects, and it allows procedural, generic and functional styles.

**Object-based** languages or designs use objects and encapsulation without inheritance and runtime polymorphism. **Object-oriented** ones include them.

🟠 **TL;DR:** C++ supports OOP but does not force it.

🟣 **Key mappings:**

- **Multi-paradigm** → C++
- **Object-based** → no inheritance-based polymorphism
- **Pure OOP example** → Smalltalk

---

### 🔷 **Q53: How does OOP differ between C++ and Java?**

🟢 **Polished answer:**

| Feature | C++ | Java |
|---|---|---|
| Virtual by default | No | Yes (instance methods) |
| Multiple class inheritance | Yes | No |
| Interfaces | Pure abstract class | `interface` |
| Memory | Deterministic destructors, RAII | Garbage collection |
| Object variables | Values, pointers or references | References |
| Operator overloading | Yes | No |
| Root class | None | `Object` |

🟠 **TL;DR:** C++ gives more control; Java gives a simpler model.

🟣 **Key mappings:**

- **`virtual`** → explicit in C++
- **Destructor** → deterministic
- **GC** → Java

---

### 🔷 **Q54: In what order are members initialized, and why does it matter?**

🟢 **Polished answer:**

Members are initialized in the order **declared in the class**, not the order in the initializer list.

```cpp
struct Bad {
    int size;
    int cap;
    Bad(int c) : cap(c), size(cap / 2) {}   // size reads uninitialized cap
};
```

**Fix:** declare members in dependency order, or initialize from constructor parameters. Compiler warnings such as `-Wreorder` help.

🟠 **TL;DR:** Declaration order rules.

🟣 **Key mappings:**

- **Order** → declaration
- **Destruction** → reverse
- **Bug** → uninitialized read

---

### 🔷 **Q55: What are delegating and inherited constructors?**

🟢 **Polished answer:**

A **delegating** constructor calls another constructor of the same class. An **inherited** constructor brings base constructors into the derived class.

```cpp
struct Point {
    int x, y;
    Point(int x, int y) : x(x), y(y) {}
    Point() : Point(0, 0) {}              // delegating
};
struct NamedPoint : Point {
    using Point::Point;                   // inherited
    string name = "p";
};
```

When delegating, the initializer list may contain only the target constructor.

🟠 **TL;DR:** Reuse construction logic without duplication.

🟣 **Key mappings:**

- **Same class** → delegate
- **Base class** → `using Base::Base`
- **Principle** → DRY

---

### 🔷 **Q56: What is the copy-and-swap idiom? Why handle self-assignment?**

🟢 **Polished answer:**

A naive assignment that deletes its data first breaks on `a = a`, and leaves the object corrupted if allocation fails.

Copy-and-swap takes the argument by value, then swaps.

```cpp
class Str {
    string* p;
public:
    Str() : p(new string) {}
    Str(const Str& o) : p(new string(*o.p)) {}
    ~Str() { delete p; }
    Str& operator=(Str other) noexcept {
        swap(p, other.p);
        return *this;
    }
};
```

The copy happens before anything is changed, giving the strong exception guarantee and safe self-assignment.

🟠 **TL;DR:** Copy first, then swap.

🟣 **Key mappings:**

- **By-value parameter** → makes the copy
- **`noexcept` swap** → commit step
- **Old data** → freed by `other`

---

### 🔷 **Q57: What are the exception safety guarantees?**

🟢 **Polished answer:**

| Guarantee | If an operation throws |
|---|---|
| **No-throw** | It never does |
| **Strong** | State is as before (commit or rollback) |
| **Basic** | No leaks, invariants hold, state may change |
| **None** | Anything may be broken |

Achieve them with RAII, doing risky work before modifying state, and `noexcept` swap.

🟠 **TL;DR:** At minimum, give the basic guarantee.

🟣 **Key mappings:**

- **Strong** → copy-and-swap
- **Basic** → RAII
- **No-throw** → destructors, swap, move

---

### 🔷 **Q58: Why should move constructors be `noexcept`?**

🟢 **Polished answer:**

When `vector` grows, it moves elements to new storage. If a move could throw halfway, the old data would already be damaged. So `vector` moves only if the move is `noexcept` (or the type cannot be copied); otherwise it **copies**.

```cpp
struct T {
    T() = default;
    T(const T&) = default;
    T(T&&) noexcept = default;
};
```

🟠 **TL;DR:** Without `noexcept`, you may silently lose the speed of moving.

🟣 **Key mappings:**

- **Reallocation** → `move_if_noexcept`
- **Strong guarantee** → reason
- **Missing `noexcept`** → copies

---

### 🔷 **Q59: `std::move` vs `std::forward`? What is perfect forwarding?**

🟢 **Polished answer:**

- `std::move` always casts to an rvalue.
- `std::forward<T>` preserves the value category the caller passed.

In `template <class T> void f(T&& x)`, `T&&` is a **forwarding reference**.

```cpp
template <class T, class... Args>
unique_ptr<T> create(Args&&... args) {
    return unique_ptr<T>(new T(std::forward<Args>(args)...));
}
```

A named rvalue reference is itself an lvalue, which is why forwarding is needed.

🟠 **TL;DR:** Move = "I am done with it". Forward = "pass it on as received".

🟣 **Key mappings:**

- **`T&&` deduced** → forwarding reference
- **Factories** → `forward`
- **Move operations** → `move`

---

### 🔷 **Q60: What happens internally when you write `new T` and `delete p`?**

🟢 **Polished answer:**

**`new T(args)`:**

1. Calls `operator new` to obtain raw memory.
2. Runs the constructor (base classes, members, body).
3. If it throws, releases the memory and rethrows.
4. Returns a `T*`.

**`delete p`:**

1. Runs the destructor.
2. Calls `operator delete`.

`delete nullptr` is safe and does nothing.

🟠 **TL;DR:** Allocate then construct; destroy then deallocate.

🟣 **Key mappings:**

- **`new` expression** → `operator new` + constructor
- **`delete` expression** → destructor + `operator delete`

---

### 🔷 **Q61: What is placement new?**

🟢 **Polished answer:**

It constructs an object in memory you already own.

```cpp
alignas(Widget) unsigned char buf[sizeof(Widget)];
Widget* w = new (buf) Widget();
w->~Widget();              // destroy manually; do NOT delete
```

Used in memory pools, containers such as `vector`, and embedded systems. The storage must be large enough and correctly aligned.

🟠 **TL;DR:** Construction without allocation.

🟣 **Key mappings:**

- **Placement new** → construct here
- **Cleanup** → explicit destructor
- **Use** → pools, containers

---

### 🔷 **Q62: Can you overload `new` and `delete`? Why would you?**

🟢 **Polished answer:**

Yes, globally or per class.

```cpp
struct Particle {
    static void* operator new(size_t n)  { return ::operator new(n); }
    static void  operator delete(void* p) noexcept { ::operator delete(p); }
};
```

Reasons: memory pools, performance, allocation tracking and leak debugging. Class-level versions are implicitly static. Overload them in matching pairs.

🟠 **TL;DR:** Customize how memory is obtained, not how objects are built.

🟣 **Key mappings:**

- **`operator new`** → raw allocation
- **Pair** → new and delete
- **Use** → pooling

---

### 🔷 **Q63: How do you restrict objects to heap only or stack only?**

🟢 **Polished answer:**

```cpp
class HeapOnly {
    ~HeapOnly() = default;                 // private destructor
public:
    void destroy() { delete this; }
};

class StackOnly {
public:
    static void* operator new(size_t) = delete;
    static void* operator new[](size_t) = delete;
};
```

A private destructor blocks automatic and static objects. Deleting `operator new` blocks ordinary `new`. (Global `::new` can still bypass the latter.)

🟠 **TL;DR:** Hide the destructor, or delete `operator new`.

🟣 **Key mappings:**

- **Heap only** → private destructor
- **Stack only** → deleted `new`

---

### 🔷 **Q64: How do you design an immutable class?**

🟢 **Polished answer:**

Set all state in the constructor, expose only `const` methods, and return new objects instead of modifying.

```cpp
class Money {
    long paise;
public:
    explicit Money(long p) : paise(p) {}
    long value() const { return paise; }
    Money add(const Money& o) const { return Money(paise + o.paise); }
};
```

Do not hand out mutable references or pointers to internals. `const` data members work but disable assignment.

**Benefits:** thread safety for reads, easy reasoning, safe hash keys.

🟠 **TL;DR:** No setters, copy on change.

🟣 **Key mappings:**

- **Immutable** → no mutation after construction
- **Change** → new object
- **Benefit** → concurrency

---

### 🔷 **Q65: What is the static initialization order fiasco?**

🟢 **Polished answer:**

The order of dynamic initialization of global objects in **different translation units** is unspecified. One global may use another before it is initialized.

**Fix:** construct on first use.

```cpp
Config& config() {
    static Config c;
    return c;
}
```

C++20 `constinit` can force compile-time initialization.

🟠 **TL;DR:** Do not let globals in different files depend on each other.

🟣 **Key mappings:**

- **Cross-file globals** → unspecified order
- **Fix** → function-local static
- **`constinit`** → no runtime init

---

### 🔷 **Q66: What is the performance cost of virtual functions? Can they be inlined?**

🟢 **Polished answer:**

Costs: a vptr per object, an indirect call, possible cache and branch misses, and lost inlining.

A virtual function **can** be inlined when the compiler knows the dynamic type (**devirtualization**), for example a call on a local object, or when the class or function is `final`.

Measure before optimizing; the cost usually matters only in very hot loops.

🟠 **TL;DR:** Small cost, mostly from lost optimization.

🟣 **Key mappings:**

- **`final`** → helps devirtualize
- **Known type** → direct call
- **Hot loop** → consider templates

---

### 🔷 **Q67: Can a virtual function be static, private, or a friend?**

🟢 **Polished answer:**

- **Static:** no. There is no object to dispatch on.
- **Private:** yes. A derived class can override it even though it cannot call the base version.
- **Friend:** a friend non-member function cannot be virtual. A virtual member of another class can be declared a friend.

Access is checked using the **static** type; dispatch uses the dynamic type.

```cpp
struct Base { virtual void f() {} };
class Derived : public Base { void f() override {} };
Base* p = new Derived;
p->f();                 // OK, calls Derived::f
```

🟠 **TL;DR:** Static no, private yes.

🟣 **Key mappings:**

- **Access** → compile time
- **Dispatch** → run time
- **Static + virtual** → illegal

---

### 🔷 **Q68: What are covariant return types?**

🟢 **Polished answer:**

An override may return a pointer or reference to a class **derived** from the base function's return class.

```cpp
struct Animal {
    virtual Animal* clone() const { return new Animal(*this); }
    virtual ~Animal() = default;
};
struct Dog : Animal {
    Dog* clone() const override { return new Dog(*this); }
};
```

It does not apply to smart pointers, since `unique_ptr<Dog>` and `unique_ptr<Animal>` are not covariant types.

🟠 **TL;DR:** An override can return something more specific.

🟣 **Key mappings:**

- **Raw pointer / reference** → covariant
- **Smart pointer** → not covariant
- **Use** → `clone()`

---

### 🔷 **Q69: What is the Non-Virtual Interface (NVI) idiom?**

🟢 **Polished answer:**

The public method is non-virtual and calls a private virtual hook.

```cpp
class Exporter {
public:
    void exportData() {      // fixed: checks, logging
        validate();
        write();
    }
    virtual ~Exporter() = default;
private:
    void validate() {}
    virtual void write() = 0;
};
```

The base keeps control of pre- and post-conditions while subclasses customize one step. It is the C++ form of Template Method.

🟠 **TL;DR:** Public and fixed outside, private and virtual inside.

🟣 **Key mappings:**

- **NVI** → Template Method
- **Invariants** → enforced in base
- **Hook** → private virtual

---

### 🔷 **Q70: How is an object laid out with multiple inheritance?**

🟢 **Polished answer:**

The object contains a subobject for each base, often each with its own vptr. Converting to a second base **adjusts the pointer**.

```cpp
struct A { int a; };
struct B { int b; };
struct C : A, B {};

C c;
A* pa = &c;    // usually the start of c
B* pb = &c;    // usually offset from the start
```

Compilers use adjustor **thunks** for virtual calls through later bases. `reinterpret_cast` skips the adjustment and is wrong here.

🟠 **TL;DR:** Different base pointers can hold different addresses.

🟣 **Key mappings:**

- **Multiple bases** → multiple subobjects
- **Upcast** → pointer adjustment
- **Thunk** → fixes `this`

---

### 🔷 **Q71: Who constructs a virtual base class?**

🟢 **Polished answer:**

The **most derived class**, before any non-virtual base.

```cpp
struct A { A(int x) { cout << x; } };
struct B : virtual A { B() : A(1) {} };
struct C : virtual A { C() : A(2) {} };
struct D : B, C { D() : A(3) {} };

D d;    // prints 3
```

If `D` omitted `A(3)`, this would not compile, because `A` has no default constructor.

🟠 **TL;DR:** The bottom of the diamond builds the top.

🟣 **Key mappings:**

- **Virtual base** → constructed first
- **Intermediate initializers** → ignored
- **Classic output** → 3

---

### 🔷 **Q72: When would you use private inheritance instead of composition? What is EBO?**

🟢 **Polished answer:**

Both express "implemented in terms of". Prefer **composition**. Use private inheritance when you must override a virtual function of the helper, access its protected members, or exploit the **Empty Base Optimization**.

```cpp
struct Empty {};
struct X { Empty e; int i; };     // typically 8
struct Y : Empty { int i; };      // typically 4
```

C++20 `[[no_unique_address]]` often achieves the same with a member.

🟠 **TL;DR:** Composition first; private inheritance for special needs.

🟣 **Key mappings:**

- **EBO** → empty base takes no space
- **Protected access** → private inheritance
- **Default** → composition

---

### 🔷 **Q73: What is CRTP (Curiously Recurring Template Pattern)?**

🟢 **Polished answer:**

A class derives from a template instantiated with itself, giving static polymorphism.

```cpp
template <class D>
struct Shape {
    double area() const { return static_cast<const D*>(this)->areaImpl(); }
};
struct Square : Shape<Square> {
    double s = 2;
    double areaImpl() const { return s * s; }
};
```

No vtable and calls can be inlined, but different instantiations share no common base type. C++23 explicit object parameters can replace some uses.

🟠 **TL;DR:** Compile-time "overriding".

🟣 **Key mappings:**

- **CRTP** → static dispatch
- **Use** → mixins, counters
- **Limit** → no heterogeneous container

---

### 🔷 **Q74: What is the pImpl idiom?**

🟢 **Polished answer:**

Hide a class's private members behind a pointer to an implementation type.

```cpp
// widget.h
class Widget {
    struct Impl;
    unique_ptr<Impl> p;
public:
    Widget();
    ~Widget();       // define in .cpp, where Impl is complete
};

// widget.cpp
struct Widget::Impl { int value = 0; };
Widget::Widget() : p(make_unique<Impl>()) {}
Widget::~Widget() = default;
```

**Benefits:** faster rebuilds, hidden details, ABI stability. **Cost:** allocation and indirection.

🟠 **TL;DR:** A compilation firewall.

🟣 **Key mappings:**

- **pImpl** → opaque pointer
- **Header** → stays stable
- **Destructor** → in the source file

---

### 🔷 **Q75: What is type erasure?**

🟢 **Polished answer:**

It lets unrelated types with the same behavior be used through one concrete type, without requiring a shared base. `std::function` and `std::any` are examples.

```cpp
class Drawable {
    struct Concept { virtual void draw() const = 0; virtual ~Concept() = default; };
    template <class T>
    struct Model : Concept {
        T obj;
        Model(T o) : obj(move(o)) {}
        void draw() const override { obj.draw(); }
    };
    unique_ptr<Concept> p;
public:
    template <class T>
    Drawable(T o) : p(make_unique<Model<T>>(move(o))) {}
    void draw() const { p->draw(); }
};
```

🟠 **TL;DR:** Polymorphism without forcing inheritance on users.

🟣 **Key mappings:**

- **Concept** → internal interface
- **Model** → template adapter
- **STL** → `std::function`

---

### 🔷 **Q76: Function pointers vs functors vs lambdas vs `std::function`?**

🟢 **Polished answer:**

| Option | State | Overhead |
|---|---|---|
| Function pointer | No | Indirect call |
| Functor (class with `operator()`) | Yes | Usually inlinable |
| Lambda | Captures | Usually inlinable |
| `std::function` | Holds any of the above | Type erasure, may allocate |

A lambda is essentially a compiler-generated functor. Beware of reference captures that outlive the variable.

🟠 **TL;DR:** Lambdas by default; `std::function` when you must store mixed callables.

🟣 **Key mappings:**

- **Lambda** → anonymous functor
- **Callback storage** → `std::function`
- **Danger** → dangling capture

---

### 🔷 **Q77: What are pointers to member functions?**

🟢 **Polished answer:**

They refer to a member function and need an object to be called.

```cpp
struct Calc { int twice(int x) { return 2 * x; } };

int (Calc::*fp)(int) = &Calc::twice;
Calc c;
(c.*fp)(4);            // 8
std::invoke(fp, c, 4); // 8
```

If the function is virtual, the call through the pointer still dispatches dynamically.

🟠 **TL;DR:** A member pointer plus an object makes a call.

🟣 **Key mappings:**

- **`.*`** → object
- **`->*`** → pointer
- **`std::invoke`** → uniform syntax

---

### 🔷 **Q78: What are nested and local classes?**

🟢 **Polished answer:**

A **nested** class is declared inside another class; a **local** class inside a function.

A nested class can access the outer class's private members, but it has **no implicit reference** to an outer object (unlike Java inner classes). Local classes cannot have static data members and cannot use the function's automatic variables directly.

**Uses:** iterators, nodes, builders and private helpers.

🟠 **TL;DR:** Scope a helper type where it belongs.

🟣 **Key mappings:**

- **Nested** → scoping + access
- **No outer `this`** → pass it explicitly
- **Example** → `List::Node`

---

### 🔷 **Q79: What is the "most vexing parse"?**

🟢 **Polished answer:**

C++ reads anything that can be a declaration as a declaration.

```cpp
Widget a();            // declares a FUNCTION returning Widget
Widget b(Gadget());    // also a function declaration
Widget c;              // object
Widget d{};            // object
Widget e{Gadget{}};    // object
```

🟠 **TL;DR:** Use braces to create objects unambiguously.

🟣 **Key mappings:**

- **`()`** → may mean function
- **`{}`** → object

---

### 🔷 **Q80: How do you make a class thread-safe?**

🟢 **Polished answer:**

Protect shared mutable state, and hold the lock across the **whole invariant**.

```cpp
class Account {
    mutable mutex m;
    long bal = 0;
public:
    void deposit(long x) { lock_guard l(m); bal += x; }
    bool withdraw(long x) {             // check + act atomically
        lock_guard l(m);
        if (x > bal) return false;
        bal -= x; return true;
    }
    long balance() const { lock_guard l(m); return bal; }
};
```

For two objects, use `scoped_lock` to avoid deadlock. Alternatives: immutability, atomics, confinement to one thread.

🟠 **TL;DR:** Lock operations, not individual fields.

🟣 **Key mappings:**

- **Race** → mutex
- **Check-then-act** → one lock
- **Deadlock** → `scoped_lock`

---

### 🔷 **Q81: What is copy-on-write?**

🟢 **Polished answer:**

Copies share data until one of them writes, and only then is the data duplicated.

```cpp
class Text {
    shared_ptr<string> d = make_shared<string>();
    void detach() { if (d.use_count() > 1) d = make_shared<string>(*d); }
public:
    const string& get() const { return *d; }
    void append(char c) { detach(); d->push_back(c); }
};
```

It saves copying in read-heavy cases, but is tricky with multiple threads. This simple version is for single-threaded use. C++11 rules effectively rule out COW for `std::string`.

🟠 **TL;DR:** Delay the copy until it is needed.

🟣 **Key mappings:**

- **Read** → shared
- **Write** → detach
- **Risk** → concurrency

---

### 🔷 **Q82: What is the Template Method pattern?**

🟢 **Polished answer:**

The base class defines the algorithm's skeleton; subclasses fill in the steps.

```cpp
class DataMiner {
public:
    void mine() { open(); parse(); report(); }
    virtual ~DataMiner() = default;
protected:
    virtual void open() = 0;
    virtual void parse() = 0;
    virtual void report() { cout << "default report\n"; }
};
```

**Versus Strategy:** Template Method varies steps through inheritance; Strategy swaps the whole algorithm through composition.

🟠 **TL;DR:** Fixed skeleton, variable steps.

🟣 **Key mappings:**

- **Template Method** → inheritance
- **Hook** → optional override
- **"Hollywood principle"** → base calls you

---

### 🔷 **Q83: What is the State pattern?**

🟢 **Polished answer:**

An object changes its behavior when its internal state changes, with each state as a class.

```cpp
struct Machine;
struct State { virtual void insertCoin(Machine&) = 0; virtual ~State() = default; };
struct Machine {
    unique_ptr<State> state;
    void insertCoin() { state->insertCoin(*this); }
};
```

It replaces large state-based `switch` blocks. Be careful when a state replaces itself during its own method: do not touch `this` afterwards.

**State vs Strategy:** states usually trigger transitions; strategies are chosen by the client.

🟠 **TL;DR:** A state machine built from objects.

🟣 **Key mappings:**

- **Example** → vending machine
- **State** → class
- **Transition** → replace state object

---

### 🔷 **Q84: What is the Command pattern?**

🟢 **Polished answer:**

It wraps a request as an object, so it can be queued, logged or undone.

```cpp
struct Command {
    virtual void execute() = 0;
    virtual void undo() = 0;
    virtual ~Command() = default;
};
struct Append : Command {
    string& doc; string text;
    Append(string& d, string t) : doc(d), text(move(t)) {}
    void execute() override { doc += text; }
    void undo() override { doc.erase(doc.size() - text.size()); }
};
```

Keep executed commands on a stack for undo.

🟠 **TL;DR:** An action turned into an object.

🟣 **Key mappings:**

- **Undo/redo** → command stacks
- **Task queue** → commands
- **Invoker** → calls `execute()`

---

### 🔷 **Q85: What is the Prototype pattern?**

🟢 **Polished answer:**

Create new objects by **cloning** a configured instance instead of building from scratch. Useful when construction is expensive or the exact type is known only at run time.

A registry can map names to prototypes, and `clone()` returns a copy. Decide carefully between deep and shallow copying of members.

🟠 **TL;DR:** Copy an example object.

🟣 **Key mappings:**

- **Prototype** → `clone()`
- **Registry** → name to prototype
- **Concern** → deep copy

---

### 🔷 **Q86: What is the Composite pattern?**

🟢 **Polished answer:**

Treat individual objects and groups of objects uniformly in a tree.

```cpp
struct Node { virtual long size() const = 0; virtual ~Node() = default; };
struct File : Node {
    long n = 1;
    long size() const override { return n; }
};
struct Folder : Node {
    vector<unique_ptr<Node>> kids;
    long size() const override {
        long s = 0;
        for (auto& k : kids) s += k->size();
        return s;
    }
};
```

🟠 **TL;DR:** A leaf and a group share one interface.

🟣 **Key mappings:**

- **Tree** → file system, UI widgets
- **Recursion** → delegation to children

---

### 🔷 **Q87: What is the Iterator pattern?**

🟢 **Polished answer:**

It gives sequential access to a collection without exposing its internal structure. In C++, providing `begin()` and `end()` makes a type work with range-based `for` and many algorithms.

```cpp
class Bag {
    vector<int> v;
public:
    auto begin() const { return v.begin(); }
    auto end() const { return v.end(); }
};
```

Watch for **iterator invalidation** when the container changes.

🟠 **TL;DR:** Traverse without knowing the internals.

🟣 **Key mappings:**

- **STL iterators** → the pattern in practice
- **`begin`/`end`** → range `for`

---

### 🔷 **Q88: What is the Flyweight pattern?**

🟢 **Polished answer:**

Share immutable common data among many objects to save memory.

- **Intrinsic state:** shared (a glyph's shape, a tree's texture)
- **Extrinsic state:** unique per use (position)

A factory with a map caches and returns shared instances.

🟠 **TL;DR:** Store common data once.

🟣 **Key mappings:**

- **Many similar objects** → Flyweight
- **Intrinsic** → shared
- **Extrinsic** → passed in

---

### 🔷 **Q89: What is the Chain of Responsibility pattern?**

🟢 **Polished answer:**

A request passes along a chain of handlers until one handles it (or each processes it in turn, as in middleware).

```cpp
struct Handler {
    Handler* next = nullptr;      // non-owning
    virtual void handle(int level) { if (next) next->handle(level); }
    virtual ~Handler() = default;
};
```

**Examples:** logging levels, HTTP middleware, approval workflows.

🟠 **TL;DR:** Pass it on until someone deals with it.

🟣 **Key mappings:**

- **Sender** → unaware of the receiver
- **Middleware** → chain

---

### 🔷 **Q90: What is the Visitor pattern and double dispatch?**

🟢 **Polished answer:**

Visitor adds new operations to a class hierarchy without modifying the classes. A virtual call selects based on one object; **double dispatch** selects on two.

```cpp
struct Circle; struct Square;
struct Visitor {
    virtual void visit(Circle&) = 0;
    virtual void visit(Square&) = 0;
    virtual ~Visitor() = default;
};
struct Shape  { virtual void accept(Visitor&) = 0; virtual ~Shape() = default; };
struct Circle : Shape { void accept(Visitor& v) override { v.visit(*this); } };
struct Square : Shape { void accept(Visitor& v) override { v.visit(*this); } };
```

Adding operations is easy; adding a new shape means changing every visitor. `std::variant` with `std::visit` is a modern alternative.

🟠 **TL;DR:** Easy new operations, costly new types.

🟣 **Key mappings:**

- **`accept` + `visit`** → double dispatch
- **Stable types** → good fit

---

### 🔷 **Q91: What is MVC?**

🟢 **Polished answer:**

- **Model:** data and business rules
- **View:** presentation
- **Controller:** interprets input and updates the model

The view observes or receives model changes. This separation allows several views over one model and independent testing. **MVP** and **MVVM** are related variations.

🟠 **TL;DR:** Separate data, display and input.

🟣 **Key mappings:**

- **Model–View link** → Observer
- **Goal** → separation of concerns

---

### 🔷 **Q92: What relationships appear in a UML class diagram?**

🟢 **Polished answer:**

| Relationship | Notation | Meaning |
|---|---|---|
| Inheritance | Solid line, hollow triangle | IS-A |
| Realization | Dashed line, hollow triangle | Implements interface |
| Association | Solid line | Knows |
| Aggregation | Hollow diamond | Weak HAS-A |
| Composition | Filled diamond | Owns |
| Dependency | Dashed arrow | Uses temporarily |

Visibility: `+` public, `-` private, `#` protected. Multiplicity: `1`, `0..1`, `*`.

🟠 **TL;DR:** Diamonds are on the "whole" side; triangles point to the parent.

🟣 **Key mappings:**

- **Filled diamond** → composition
- **Dashed triangle** → interface

---

### 🔷 **Q93: What are the GRASP principles?**

🟢 **Polished answer:**

GRASP guides **who should be responsible for what**: Information Expert, Creator, Controller, Low Coupling, High Cohesion, Polymorphism, Pure Fabrication, Indirection and Protected Variations.

The most used is **Information Expert**: give a task to the class that has the data needed. `Order` should compute its total because it owns the line items.

🟠 **TL;DR:** Put behavior next to its data.

🟣 **Key mappings:**

- **Information Expert** → data owner acts
- **Creator** → container creates parts
- **Protected Variations** → interfaces

---

### 🔷 **Q94: What are common OOP anti-patterns and code smells?**

🟢 **Polished answer:**

| Smell | Remedy |
|---|---|
| **God object** | Split by responsibility |
| **Anemic domain model** | Move behavior next to data |
| **Deep inheritance** | Use composition |
| **Feature envy** | Move the method to the data's class |
| **Type-code switches** | Polymorphism |
| **Long parameter list** | Parameter object or Builder |
| **Shotgun surgery** | Gather related logic |

🟠 **TL;DR:** A smell is a hint to refactor, not proof of a bug.

🟣 **Key mappings:**

- **God object** → SRP violation
- **Switch on type** → OCP violation

---

### 🔷 **Q95: How does OOP design affect unit testing and mocking?**

🟢 **Polished answer:**

Testable classes receive dependencies through interfaces, so tests can substitute fakes.

```cpp
struct Clock { virtual long now() const = 0; virtual ~Clock() = default; };
struct FakeClock : Clock { long t = 0; long now() const override { return t; } };

class Session {
    const Clock& c; long start;
public:
    explicit Session(const Clock& c) : c(c), start(c.now()) {}
    bool expired() const { return c.now() - start > 60; }
};
```

Singletons, hidden `new` calls and static dependencies make testing harder.

🟠 **TL;DR:** Inject dependencies, and tests become easy.

🟣 **Key mappings:**

- **Fake** → working simple substitute
- **Mock** → verifies interactions
- **Stub** → canned answers

---

### 🔷 **Q96: Design an LRU cache using OOP.**

🟢 **Polished answer:**

Use a doubly linked list for recency and a hash map for lookup. Both `get` and `put` are **O(1)** on average.

```cpp
class LRUCache {
    int cap;
    list<pair<int, int>> items;                       // front = most recent
    unordered_map<int, list<pair<int, int>>::iterator> pos;
public:
    explicit LRUCache(int c) : cap(c) {}
    int get(int k) {
        auto it = pos.find(k);
        if (it == pos.end()) return -1;
        items.splice(items.begin(), items, it->second);
        return it->second->second;
    }
    void put(int k, int v) {
        if (cap <= 0) return;
        if (auto it = pos.find(k); it != pos.end()) {
            it->second->second = v;
            items.splice(items.begin(), items, it->second);
            return;
        }
        if ((int)items.size() == cap) {
            pos.erase(items.back().first);
            items.pop_back();
        }
        items.emplace_front(k, v);
        pos[k] = items.begin();
    }
};
```

Follow-ups: templates for key and value, an eviction-policy interface, and thread safety (`get` also modifies order, so it needs an exclusive lock).

🟠 **TL;DR:** Hash map + linked list.

🟣 **Key mappings:**

- **Lookup** → `unordered_map`
- **Recency** → `list`
- **`splice`** → O(1) move

---

### 🔷 **Q97: Design an elevator system.**

🟢 **Polished answer:**

**Classes:** `Building`, `Elevator`, `Door`, `Request` (floor, direction), `ElevatorController`, `SchedulingStrategy`.

- `Elevator` holds current floor, direction, state and pending stops.
- `ElevatorController` assigns hall calls to a car.
- `SchedulingStrategy` implements nearest-car or SCAN (keep going in one direction, then reverse).
- **State:** idle, moving up, moving down, doors open, maintenance.

**Edge cases:** overload, emergency stop, starvation of far floors, concurrent requests.

🟠 **TL;DR:** Controller + cars + swappable scheduling.

🟣 **Key mappings:**

- **Scheduling** → Strategy
- **Car behavior** → State
- **Floor display** → Observer

---

### 🔷 **Q98: Design a logger.**

🟢 **Polished answer:**

**Requirements:** levels, multiple outputs, formatting and thread safety.

```cpp
enum class Level { Debug, Info, Error };
struct Sink { virtual void write(const string&) = 0; virtual ~Sink() = default; };
struct ConsoleSink : Sink {
    void write(const string& m) override { cout << m << '\n'; }
};
class Logger {
    Level min = Level::Info;
    vector<unique_ptr<Sink>> sinks;
    mutex m;
public:
    void addSink(unique_ptr<Sink> s) { lock_guard l(m); sinks.push_back(move(s)); }
    void log(Level lv, const string& msg) {
        lock_guard l(m);
        if (lv < min) return;
        for (auto& s : sinks) s->write(msg);
    }
};
```

For high throughput, add a queue and a background writer thread, and decide what to do when the queue is full.

🟠 **TL;DR:** Levels + pluggable sinks + safe concurrency.

🟣 **Key mappings:**

- **Outputs** → Strategy / Observer
- **Level filtering** → threshold
- **Throughput** → producer–consumer

---

### 🔷 **Q99: Design a movie seat booking system. How do you prevent double booking?**

🟢 **Polished answer:**

**Classes:** `Movie`, `Theatre`, `Screen`, `Show`, `Seat`, `ShowSeat` (status per show), `Booking`, `Payment`.

**Seat lifecycle:** available → held (with expiry) → booked.

The check and the hold must be **one atomic step**: a lock per show in a single process, or a transaction, row lock or conditional update in the database for multiple servers. Release the hold if payment fails or times out, and make payment callbacks idempotent.

🟠 **TL;DR:** Atomic hold with a timeout.

🟣 **Key mappings:**

- **Seat per show** → `ShowSeat`
- **Double booking** → atomicity
- **Payment methods** → Strategy

---

### 🔷 **Q100: Design a chess game.**

🟢 **Polished answer:**

**Classes:** `Game`, `Board`, `Cell`, `Player`, `Move`, and an abstract `Piece` with `King`, `Queen`, `Rook`, `Bishop`, `Knight`, `Pawn`.

```cpp
class Piece {
public:
    virtual bool canMove(const Board&, Position from, Position to) const = 0;
    virtual ~Piece() = default;
};
```

- Each piece knows its movement pattern.
- `Game` handles turns and rules that need wider context: check, checkmate, castling, en passant, promotion.
- Store `Move` objects for history and undo (Command).

🟠 **TL;DR:** Polymorphic pieces, with global rules in the game.

🟣 **Key mappings:**

- **Movement** → virtual `canMove`
- **History** → Command
- **Piece creation** → Factory

---

## 📌 **Last-day revision order**

1. Revise Q1–Q10 until you can explain each aloud with code.
2. Practice Q11–Q25, especially the output-based ones (Q14, Q16).
3. Practice LLD: Q26, Q96–Q100.
4. Skim the TL;DR lines of the rest.
