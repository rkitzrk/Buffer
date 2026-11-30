# Low-Level Design (LLD) Guide for Internship / Entry-Level SDE Interviews

Prepared for: Kumaresh R (C++ strong: ShellX, LexiCore, HPE Authorization Service)
Language used: **C++17** (Java equivalents noted where syntax differs a lot)
Duration: **8 weeks**, about 1.5 to 2 hours per day

---

## 0. What is LLD and what do interviewers check?

**High-Level Design (HLD)** = big picture: services, databases, queues, scaling.
**Low-Level Design (LLD)** = inside one service/module: classes, interfaces, relationships, methods, patterns, and clean code.

An LLD round usually gives you a problem like *"Design a Parking Lot"* and 45 to 60 minutes. They check:

| They check | What it means |
|---|---|
| Requirement clarity | Do you ask questions before coding? |
| Entity identification | Can you find the right classes and relationships? |
| OOP + SOLID | Is the design clean, extensible, and not one giant class? |
| Design patterns | Do you use patterns where they help, not everywhere? |
| Working code | Compiles, handles edge cases, readable naming |
| Extensibility | "What if we add a new vehicle type?" should be a small change |
| Concurrency awareness | Thread safety on shared state (bonus for freshers, but you already have a thread pool in your resume, so expect questions) |

**Resume tie-in:** Your HPE project (Kafka consumer, thread pool, connection pool with RAII) is already LLD-flavoured. Be ready to explain *why* you made those class decisions using the vocabulary in this guide (SRP, RAII, producer-consumer, Strategy, etc.).

---

## 1. 8-Week Roadmap

| Week | Topic | Deliverable |
|---|---|---|
| 1 | OOP fundamentals + class relationships + UML basics | Draw class diagrams for 3 small systems (Library, ATM, Zoo) |
| 2 | SOLID principles + other design principles | Refactor one "bad" class per principle |
| 3 | Creational patterns (Singleton, Factory, Abstract Factory, Builder, Prototype) | Implement each once from memory |
| 4 | Structural patterns (Adapter, Decorator, Facade, Proxy, Composite) | Implement each once from memory |
| 5 | Behavioral patterns (Strategy, Observer, State, Command, Template Method, Chain of Responsibility) | Implement each once from memory |
| 6 | Concurrency in LLD + the interview framework | Make a design thread-safe; practice the 7-step framework |
| 7 | Practice problems set A (Parking Lot, Tic-Tac-Toe, Library, Vending Machine) | Full solutions timed at 45 min each |
| 8 | Practice problems set B (Elevator, Splitwise, LRU Cache, Rate Limiter, Logger) + mock interviews | 2 mock interviews, review mistakes |

**Rule:** after learning a topic, close the guide and re-implement from memory. Reading alone does not stick.

---

## 2. Week 1: OOP Fundamentals

### 2.1 The four pillars

**1. Encapsulation**: bundle data and methods together, and hide internal state behind a controlled interface.

```cpp
class BankAccount {
private:
    double balance_ = 0;            // hidden state
public:
    void deposit(double amt) {
        if (amt <= 0) throw std::invalid_argument("amount must be positive");
        balance_ += amt;
    }
    bool withdraw(double amt) {
        if (amt <= 0 || amt > balance_) return false;
        balance_ -= amt;
        return true;
    }
    double balance() const { return balance_; }
};
```
Why: nobody outside can set `balance_ = -500`. Rules are enforced in one place.

**2. Abstraction**: expose *what* something does, hide *how*. In C++ this is an abstract class (pure virtual functions); in Java, an interface/abstract class.

```cpp
class Notifier {
public:
    virtual ~Notifier() = default;          // ALWAYS virtual destructor in a base class
    virtual void send(const std::string& to, const std::string& msg) = 0;
};
```

**3. Inheritance**: a class reuses and extends another ("is-a" relationship).

```cpp
class EmailNotifier : public Notifier {
public:
    void send(const std::string& to, const std::string& msg) override {
        std::cout << "Email to " << to << ": " << msg << "\n";
    }
};
```
Warning: inheritance is easy to misuse. See "composition over inheritance" later.

**4. Polymorphism**: same call, different behavior depending on the real object type.

```cpp
void alert(Notifier& n) { n.send("user@x.com", "Server down"); }   // works for ANY Notifier
```
- *Compile-time* polymorphism: function/operator overloading, templates.
- *Run-time* polymorphism: virtual functions (through base pointer/reference).

### 2.2 Class relationships (the most important thing for drawing designs)

| Relationship | Meaning | Lifetime | Example | C++ shape |
|---|---|---|---|---|
| **Association** | "uses/knows" | independent | Teacher - Student | pointer/reference member |
| **Aggregation** | "has-a", weak ownership | part can outlive whole | Team - Player | `std::vector<Player*>` or `shared_ptr` |
| **Composition** | "has-a", strong ownership | part dies with whole | House - Room | member by value or `unique_ptr` |
| **Inheritance** | "is-a" | n/a | Car is a Vehicle | `: public Base` |
| **Dependency** | temporarily uses | only during a call | Order uses `PaymentService` as a parameter | function parameter |
| **Realization** | implements an interface | n/a | `EmailNotifier` implements `Notifier` | `: public Interface` |

```cpp
class Engine {};
class Car {
    Engine engine_;                       // COMPOSITION: engine dies with the car
};
class Team {
    std::vector<Player*> players_;        // AGGREGATION: players exist independently
};
class Printer {
public:
    void print(const Document& d);        // DEPENDENCY: only uses Document in this call
};
```

**Interview tip:** "Is it composition or aggregation?" Ask yourself: *if I delete the parent, should the child still exist?* Yes means aggregation, no means composition.

### 2.3 Quick UML (class diagram) notation

```
+-----------------------+
|      ParkingLot       |   <- class name
+-----------------------+
| - floors: List<Floor> |   <- attributes   (- private, + public, # protected)
+-----------------------+
| + park(v): Ticket     |   <- methods
| + unpark(t): double   |
+-----------------------+
```
- Solid line with hollow arrow = inheritance
- Dashed line with hollow arrow = implements interface
- Solid diamond = composition, hollow diamond = aggregation
- Dashed open arrow = dependency

Don't over-invest in UML. In interviews a simple box-and-arrow sketch or text list of classes is enough.

### 2.4 Other C++/Java basics interviewers poke at

- **Abstract class vs interface**: interface has no state and only contracts; an abstract class can hold shared state/code. (C++ has no `interface` keyword; use a class with only pure virtuals.)
- **Rule of 0/3/5 (C++)**: if you manage a resource manually (new/delete, file handle), define destructor, copy ctor, copy assignment (Rule of 3), plus move ctor/assignment (Rule of 5). Better: use smart pointers and containers so you write none (Rule of 0).
- **Virtual destructor**: needed whenever you delete a derived object via a base pointer.
- **`override` and `final`**: use `override` always; it catches signature typos at compile time.
- **Smart pointers**: `unique_ptr` (sole owner), `shared_ptr` (shared owner), `weak_ptr` (non-owning observer, breaks cycles). You already used RAII and `unique_ptr` in LexiCore, so mention it.
- **Enums**: prefer `enum class` (type-safe) over plain `enum`.

---

## 3. Week 2: SOLID Principles

### S: Single Responsibility Principle (SRP)
*A class should have only one reason to change.*

Bad:
```cpp
class Invoice {
public:
    double calculateTotal();
    void saveToDatabase();      // persistence concern
    void printPdf();            // presentation concern
};
```
Good:
```cpp
class Invoice { public: double calculateTotal() const; /* data + business rules only */ };
class InvoiceRepository { public: void save(const Invoice&); };
class InvoicePrinter    { public: void print(const Invoice&); };
```
Resume link: your Authorization Service separated consuming, validating, and publishing. That is SRP.

### O: Open/Closed Principle (OCP)
*Open for extension, closed for modification.* Add new behavior by adding new classes, not by editing old code (kills `if/else` ladders).

Bad:
```cpp
double discount(const std::string& type, double amt) {
    if (type == "student") return amt * 0.9;
    else if (type == "senior") return amt * 0.8;   // every new type edits this function
    return amt;
}
```
Good:
```cpp
class DiscountPolicy {
public:
    virtual ~DiscountPolicy() = default;
    virtual double apply(double amt) const = 0;
};
class StudentDiscount : public DiscountPolicy {
public: double apply(double a) const override { return a * 0.9; }
};
class SeniorDiscount : public DiscountPolicy {
public: double apply(double a) const override { return a * 0.8; }
};
// Adding "VeteranDiscount" requires ZERO changes to existing classes.
```

### L: Liskov Substitution Principle (LSP)
*Objects of a subclass must be usable wherever the base class is expected, without breaking correctness.*

Classic violation:
```cpp
class Bird { public: virtual void fly() = 0; };
class Sparrow : public Bird { public: void fly() override { /* flies */ } };
class Penguin : public Bird { public: void fly() override { throw std::logic_error("can't fly"); } }; // BREAKS LSP
```
Fix: model capabilities separately.
```cpp
class Bird { public: virtual ~Bird() = default; virtual void eat() = 0; };
class FlyingBird : public Bird { public: virtual void fly() = 0; };
class Sparrow : public FlyingBird { /* eat + fly */ };
class Penguin : public Bird       { /* eat only */ };
```
Red flags: a subclass throws "not supported", returns null for a base method, or strengthens preconditions.

### I: Interface Segregation Principle (ISP)
*Don't force classes to implement methods they don't use.* Prefer many small interfaces.

Bad: `Worker { work(); eat(); }` forces a `Robot` to implement `eat()`.
Good:
```cpp
class Workable { public: virtual ~Workable() = default; virtual void work() = 0; };
class Eatable  { public: virtual ~Eatable()  = default; virtual void eat()  = 0; };
class Human : public Workable, public Eatable { /* both */ };
class Robot : public Workable { /* only work */ };
```

### D: Dependency Inversion Principle (DIP)
*High-level modules should depend on abstractions, not on concrete low-level classes.* Inject dependencies.

Bad:
```cpp
class OrderService {
    MySqlDatabase db_;           // hard-wired to one DB
};
```
Good:
```cpp
class Database { public: virtual ~Database() = default; virtual void save(const std::string&) = 0; };
class MySqlDatabase : public Database { public: void save(const std::string& s) override { /* ... */ } };

class OrderService {
    std::shared_ptr<Database> db_;
public:
    explicit OrderService(std::shared_ptr<Database> db) : db_(std::move(db)) {}   // constructor injection
};
```
Benefit: swap in `MockDatabase` for testing or `PostgresDatabase` for production. Your HPE service could take a `BalanceRepository` interface instead of a raw PostgreSQL connection.

### Other principles (short but frequently asked)

| Principle | Meaning |
|---|---|
| **DRY** | Don't Repeat Yourself: one source of truth for each piece of logic |
| **KISS** | Keep It Simple: don't build a framework for a 2-class problem |
| **YAGNI** | You Aren't Gonna Need It: don't add speculative features |
| **Composition over Inheritance** | Prefer "has-a" plus interfaces; deep inheritance trees become rigid |
| **Law of Demeter** | Talk only to immediate friends: `a.getB().getC().doX()` is a smell |
| **Tell, Don't Ask** | Tell objects to do work instead of pulling their data and deciding outside |

---

## 4. Week 3: Creational Patterns (how objects are created)

### 4.1 Singleton
**Intent:** exactly one instance with a global access point.
**Use:** Logger, Config, connection pool manager.
**Caution:** it is global state and hard to test. Use sparingly and say so in the interview.

```cpp
class Logger {
public:
    static Logger& instance() {
        static Logger inst;                       // C++11: thread-safe initialization ("Meyers singleton")
        return inst;
    }
    void log(const std::string& msg) {
        std::lock_guard<std::mutex> lock(mu_);    // log() itself must also be thread-safe
        std::cout << "[LOG] " << msg << "\n";
    }
    Logger(const Logger&) = delete;
    Logger& operator=(const Logger&) = delete;
private:
    Logger() = default;
    std::mutex mu_;
};
// usage: Logger::instance().log("started");
```
Java: use an `enum` singleton or a private constructor with a static holder class.

### 4.2 Factory Method / Simple Factory
**Intent:** hide *which concrete class* gets created behind one function.
**Use:** when creation logic depends on input (type, config).

```cpp
class Shape { public: virtual ~Shape() = default; virtual double area() const = 0; };
class Circle : public Shape {
    double r_;
public: explicit Circle(double r) : r_(r) {}
        double area() const override { return 3.14159 * r_ * r_; }
};
class Rectangle : public Shape {
    double w_, h_;
public: Rectangle(double w, double h) : w_(w), h_(h) {}
        double area() const override { return w_ * h_; }
};

class ShapeFactory {
public:
    static std::unique_ptr<Shape> create(const std::string& type, double a, double b = 0) {
        if (type == "circle")    return std::make_unique<Circle>(a);
        if (type == "rectangle") return std::make_unique<Rectangle>(a, b);
        throw std::invalid_argument("unknown shape: " + type);
    }
};
```
Note: this simple version still has an if-chain (a mild OCP violation). For true OCP, register creators in a `map<string, function<unique_ptr<Shape>(...)>>`.

### 4.3 Abstract Factory
**Intent:** create *families* of related objects without naming concrete classes.
**Example:** a UI toolkit with Windows and Mac families (Button + Checkbox).

```cpp
class Button   { public: virtual ~Button() = default;   virtual void render() = 0; };
class Checkbox { public: virtual ~Checkbox() = default; virtual void render() = 0; };

class WinButton : public Button   { public: void render() override { std::cout << "Win button\n"; } };
class WinCheckbox : public Checkbox { public: void render() override { std::cout << "Win checkbox\n"; } };
class MacButton : public Button   { public: void render() override { std::cout << "Mac button\n"; } };
class MacCheckbox : public Checkbox { public: void render() override { std::cout << "Mac checkbox\n"; } };

class GuiFactory {
public:
    virtual ~GuiFactory() = default;
    virtual std::unique_ptr<Button>   makeButton()   = 0;
    virtual std::unique_ptr<Checkbox> makeCheckbox() = 0;
};
class WinFactory : public GuiFactory {
public:
    std::unique_ptr<Button>   makeButton()   override { return std::make_unique<WinButton>(); }
    std::unique_ptr<Checkbox> makeCheckbox() override { return std::make_unique<WinCheckbox>(); }
};
class MacFactory : public GuiFactory { /* same with Mac* classes */ };
```
Factory vs Abstract Factory: Factory creates *one product*; Abstract Factory creates *a consistent set*.

### 4.4 Builder
**Intent:** construct complex objects step by step; avoids constructors with 8 parameters.
**Use:** HTTP request, Pizza, Query object.

```cpp
class HttpRequest {
public:
    class Builder {
        std::string url_, method_ = "GET", body_;
        std::map<std::string, std::string> headers_;
    public:
        Builder& url(std::string u)     { url_ = std::move(u); return *this; }
        Builder& method(std::string m)  { method_ = std::move(m); return *this; }
        Builder& header(std::string k, std::string v) { headers_[k] = std::move(v); return *this; }
        Builder& body(std::string b)    { body_ = std::move(b); return *this; }
        HttpRequest build() {
            if (url_.empty()) throw std::logic_error("url required");   // validate in one place
            return HttpRequest(url_, method_, headers_, body_);
        }
    };
    void print() const { std::cout << method_ << " " << url_ << "\n"; }
private:
    HttpRequest(std::string u, std::string m, std::map<std::string, std::string> h, std::string b)
        : url_(std::move(u)), method_(std::move(m)), headers_(std::move(h)), body_(std::move(b)) {}
    std::string url_, method_, body_;
    std::map<std::string, std::string> headers_;
};
// auto req = HttpRequest::Builder().url("http://x.com").method("POST").header("A","B").build();
```

### 4.5 Prototype
**Intent:** create new objects by *cloning* an existing one (useful when construction is expensive).

```cpp
class Document {
public:
    virtual ~Document() = default;
    virtual std::unique_ptr<Document> clone() const = 0;
};
class Report : public Document {
    std::string content_;
public:
    explicit Report(std::string c) : content_(std::move(c)) {}
    std::unique_ptr<Document> clone() const override { return std::make_unique<Report>(*this); }
};
```

---

## 5. Week 4: Structural Patterns (how objects are composed)

### 5.1 Adapter
**Intent:** make an incompatible interface fit the one your code expects.
**Example:** your code expects `PaymentProcessor`, but a third-party SDK has a different API.

```cpp
class PaymentProcessor {
public: virtual ~PaymentProcessor() = default; virtual void pay(double amount) = 0;
};
class LegacyGateway {                     // third-party, can't modify
public: void makePayment(int cents) { std::cout << "Legacy paid " << cents << " cents\n"; }
};
class LegacyGatewayAdapter : public PaymentProcessor {
    LegacyGateway gw_;
public:
    void pay(double amount) override { gw_.makePayment(static_cast<int>(amount * 100)); }
};
```

### 5.2 Decorator
**Intent:** add behavior to an object dynamically by wrapping it (alternative to subclass explosion).
**Example:** Coffee + Milk + Sugar.

```cpp
class Coffee { public: virtual ~Coffee() = default; virtual double cost() const = 0; virtual std::string desc() const = 0; };
class PlainCoffee : public Coffee {
public: double cost() const override { return 50; }
        std::string desc() const override { return "Coffee"; }
};
class CoffeeDecorator : public Coffee {
protected: std::unique_ptr<Coffee> inner_;
public: explicit CoffeeDecorator(std::unique_ptr<Coffee> c) : inner_(std::move(c)) {}
};
class Milk : public CoffeeDecorator {
public: using CoffeeDecorator::CoffeeDecorator;
        double cost() const override { return inner_->cost() + 10; }
        std::string desc() const override { return inner_->desc() + " + Milk"; }
};
class Sugar : public CoffeeDecorator {
public: using CoffeeDecorator::CoffeeDecorator;
        double cost() const override { return inner_->cost() + 5; }
        std::string desc() const override { return inner_->desc() + " + Sugar"; }
};
// std::unique_ptr<Coffee> c = std::make_unique<Sugar>(std::make_unique<Milk>(std::make_unique<PlainCoffee>()));
// c->cost() == 65
```

### 5.3 Facade
**Intent:** one simple interface over a complicated subsystem.

```cpp
class CPU    { public: void start() { std::cout << "CPU start\n"; } };
class Memory { public: void load()  { std::cout << "Memory load\n"; } };
class Disk   { public: void read()  { std::cout << "Disk read\n"; } };

class ComputerFacade {
    CPU cpu_; Memory mem_; Disk disk_;
public:
    void boot() { cpu_.start(); mem_.load(); disk_.read(); }   // client calls ONE method
};
```
Your Kafka-consumer-to-validation flow could be wrapped behind an `AuthorizationFacade::authorize(event)`.

### 5.4 Proxy
**Intent:** a stand-in that controls access (lazy loading, caching, access control, logging).

```cpp
class Image { public: virtual ~Image() = default; virtual void display() = 0; };
class RealImage : public Image {
    std::string file_;
public:
    explicit RealImage(std::string f) : file_(std::move(f)) { std::cout << "Loading " << file_ << " (expensive)\n"; }
    void display() override { std::cout << "Showing " << file_ << "\n"; }
};
class ImageProxy : public Image {
    std::string file_;
    std::unique_ptr<RealImage> real_;                    // created lazily
public:
    explicit ImageProxy(std::string f) : file_(std::move(f)) {}
    void display() override {
        if (!real_) real_ = std::make_unique<RealImage>(file_);
        real_->display();
    }
};
```
Adapter vs Proxy vs Decorator: Adapter *changes* the interface; Proxy keeps the same interface and *controls access*; Decorator keeps the same interface and *adds behavior*.

### 5.5 Composite
**Intent:** treat single objects and groups uniformly (tree structures).
**Example:** File system with files and folders.

```cpp
class FsNode { public: virtual ~FsNode() = default; virtual int size() const = 0; };
class File : public FsNode {
    int size_;
public: explicit File(int s) : size_(s) {}
        int size() const override { return size_; }
};
class Folder : public FsNode {
    std::vector<std::unique_ptr<FsNode>> children_;
public:
    void add(std::unique_ptr<FsNode> n) { children_.push_back(std::move(n)); }
    int size() const override {
        int total = 0;
        for (const auto& c : children_) total += c->size();
        return total;
    }
};
```

---

## 6. Week 5: Behavioral Patterns (how objects interact)

### 6.1 Strategy (MOST COMMON in interviews)
**Intent:** define a family of interchangeable algorithms; choose one at runtime.
**Use:** payment methods, pricing, sorting, route calculation, parking fee.

```cpp
class PaymentStrategy { public: virtual ~PaymentStrategy() = default; virtual bool pay(double amt) = 0; };
class CardPayment : public PaymentStrategy {
public: bool pay(double amt) override { std::cout << "Card: " << amt << "\n"; return true; }
};
class UpiPayment : public PaymentStrategy {
public: bool pay(double amt) override { std::cout << "UPI: " << amt << "\n"; return true; }
};

class Checkout {
    std::unique_ptr<PaymentStrategy> strategy_;
public:
    void setStrategy(std::unique_ptr<PaymentStrategy> s) { strategy_ = std::move(s); }
    bool checkout(double amt) { return strategy_ && strategy_->pay(amt); }
};
```
Strategy vs if/else: if you see `if (type == X) ... else if (type == Y)` choosing behavior, think Strategy.

### 6.2 Observer
**Intent:** when one object changes, all subscribers are notified automatically (one-to-many).
**Use:** notifications, event systems, stock tickers.

```cpp
class Observer { public: virtual ~Observer() = default; virtual void update(const std::string& news) = 0; };

class Subject {
    std::vector<Observer*> observers_;                  // non-owning; caller must keep observers alive
public:
    void subscribe(Observer* o)   { observers_.push_back(o); }
    void unsubscribe(Observer* o) { observers_.erase(std::remove(observers_.begin(), observers_.end(), o), observers_.end()); }
    void publish(const std::string& news) { for (auto* o : observers_) o->update(news); }
};
class EmailSubscriber : public Observer {
public: void update(const std::string& n) override { std::cout << "Email got: " << n << "\n"; }
};
```
Lifetime tip: raw pointers risk dangling. Mention `weak_ptr` as the safer production choice.

### 6.3 State
**Intent:** an object changes behavior when its internal state changes (replaces big switch statements).
**Use:** vending machine, ATM, traffic light, order lifecycle.

```cpp
class VendingMachine;

class State {
public:
    virtual ~State() = default;
    virtual void insertCoin(VendingMachine&) = 0;
    virtual void dispense(VendingMachine&)   = 0;
};
class VendingMachine {
    State* state_;                                      // points to one of the static state objects
public:
    VendingMachine();
    void setState(State* s) { state_ = s; }
    void insertCoin() { state_->insertCoin(*this); }
    void dispense()   { state_->dispense(*this); }
};
class NoCoinState : public State {
public:
    void insertCoin(VendingMachine& m) override;
    void dispense(VendingMachine&) override { std::cout << "Insert coin first\n"; }
    static NoCoinState& get() { static NoCoinState s; return s; }
};
class HasCoinState : public State {
public:
    void insertCoin(VendingMachine&) override { std::cout << "Coin already inserted\n"; }
    void dispense(VendingMachine& m) override { std::cout << "Dispensing item\n"; m.setState(&NoCoinState::get()); }
    static HasCoinState& get() { static HasCoinState s; return s; }
};
void NoCoinState::insertCoin(VendingMachine& m) { std::cout << "Coin accepted\n"; m.setState(&HasCoinState::get()); }
VendingMachine::VendingMachine() : state_(&NoCoinState::get()) {}
```
State vs Strategy: Strategy is chosen *by the client* and usually doesn't change itself; State *transitions itself* based on events.

### 6.4 Command
**Intent:** wrap a request as an object, enabling queueing, logging, and **undo/redo**.
**Use:** text editor, remote control, task queue.

```cpp
class Command { public: virtual ~Command() = default; virtual void execute() = 0; virtual void undo() = 0; };
class Light { public: void on() { std::cout << "Light ON\n"; } void off() { std::cout << "Light OFF\n"; } };

class LightOnCommand : public Command {
    Light& light_;
public: explicit LightOnCommand(Light& l) : light_(l) {}
        void execute() override { light_.on(); }
        void undo() override    { light_.off(); }
};
class RemoteControl {
    std::stack<std::unique_ptr<Command>> history_;
public:
    void press(std::unique_ptr<Command> c) { c->execute(); history_.push(std::move(c)); }
    void undo() { if (!history_.empty()) { history_.top()->undo(); history_.pop(); } }
};
```

### 6.5 Template Method
**Intent:** the base class defines the skeleton of an algorithm; subclasses fill in steps.

```cpp
class DataParser {
public:
    virtual ~DataParser() = default;
    void parse() {                                      // the template (not overridden)
        open(); readData(); process(); close();
    }
protected:
    virtual void readData() = 0;                        // steps that vary
    virtual void process()  = 0;
    void open()  { std::cout << "Open file\n"; }        // steps that stay the same
    void close() { std::cout << "Close file\n"; }
};
class CsvParser : public DataParser {
protected:
    void readData() override { std::cout << "Read CSV\n"; }
    void process()  override { std::cout << "Process CSV\n"; }
};
```

### 6.6 Chain of Responsibility
**Intent:** pass a request along a chain of handlers until one handles it.
**Use:** validation pipelines, logging levels, ATM cash dispensing, middleware. Your authorization checks (intent, amount, method, expiry, balance) are a natural chain.

```cpp
class Handler {
    std::unique_ptr<Handler> next_;
public:
    virtual ~Handler() = default;
    Handler* setNext(std::unique_ptr<Handler> n) { next_ = std::move(n); return next_.get(); }
    virtual bool handle(double amount) {
        return next_ ? next_->handle(amount) : true;    // pass along
    }
};
class AmountValidator : public Handler {
public: bool handle(double amount) override {
            if (amount <= 0) { std::cout << "Invalid amount\n"; return false; }
            return Handler::handle(amount);
        }
};
class LimitValidator : public Handler {
public: bool handle(double amount) override {
            if (amount > 100000) { std::cout << "Over limit\n"; return false; }
            return Handler::handle(amount);
        }
};
```

### Pattern cheat sheet

| If the problem says... | Think... |
|---|---|
| "different algorithms / types of pricing / payments" | Strategy |
| "notify others when X happens" | Observer |
| "behavior depends on current status" | State |
| "undo/redo, queue operations" | Command |
| "create objects without exposing the class" | Factory |
| "many optional parameters" | Builder |
| "add features by wrapping (toppings, filters)" | Decorator |
| "tree of items and groups" | Composite |
| "pipeline of checks" | Chain of Responsibility |
| "only one instance (logger, config)" | Singleton |
| "make incompatible things work together" | Adapter |

---

## 7. Week 6: Concurrency in LLD + Interview Framework

### 7.1 Why it matters
Interviewers often ask: *"What if two users book the same seat / park in the same spot at the same time?"* Shared mutable state needs protection.

### 7.2 Essentials (C++)

```cpp
class SafeCounter {
    int count_ = 0;
    mutable std::mutex mu_;
public:
    void increment() { std::lock_guard<std::mutex> lock(mu_); ++count_; }   // RAII lock
    int get() const  { std::lock_guard<std::mutex> lock(mu_); return count_; }
};
```
- `lock_guard`: locks on construction, unlocks on scope exit (RAII, same idea as your connection-pool guard).
- `std::atomic<int>`: for single-variable counters/flags without a mutex.
- `std::condition_variable`: wait until a condition holds (producer-consumer).
- **Deadlock**: avoid by always locking multiple mutexes in the same order, or use `std::scoped_lock(m1, m2)`.
- Java equivalents: `synchronized`, `ReentrantLock`, `ConcurrentHashMap`, `AtomicInteger`, `BlockingQueue`.

### 7.3 Producer-Consumer (thread-safe blocking queue)

```cpp
template <typename T>
class BlockingQueue {
    std::queue<T> q_;
    std::mutex mu_;
    std::condition_variable cv_;
public:
    void push(T item) {
        { std::lock_guard<std::mutex> lock(mu_); q_.push(std::move(item)); }
        cv_.notify_one();
    }
    T pop() {
        std::unique_lock<std::mutex> lock(mu_);
        cv_.wait(lock, [this] { return !q_.empty(); });   // handles spurious wakeups
        T item = std::move(q_.front());
        q_.pop();
        return item;
    }
};
```
This is the core of your thread pool: workers `pop()` tasks, the Kafka consumer `push()`es them.

### 7.4 Booking pattern (check-then-act race)

```cpp
bool Seat::book() {
    std::lock_guard<std::mutex> lock(mu_);
    if (booked_) return false;       // check and act inside the SAME lock
    booked_ = true;
    return true;
}
```
Never check outside the lock and then act inside it. That's a classic race.

### 7.5 The 7-Step LLD Interview Framework

Use this on **every** problem:

1. **Clarify requirements (3-5 min)**: Ask: Who are the actors? Which features are in scope? Any constraints (capacity, concurrency, persistence)? State assumptions out loud.
2. **Identify core entities (nouns)**: e.g., `ParkingLot, Floor, Spot, Vehicle, Ticket`.
3. **Define relationships**: Who owns whom (composition vs aggregation)? Any inheritance? Draw a quick sketch.
4. **Define behaviors (verbs) / public APIs**: `park(vehicle)`, `unpark(ticket)`.
5. **Pick patterns only where justified**: e.g. Strategy for fee calculation, Factory for vehicles. Say *why*.
6. **Write code**: enums and interfaces first, then core classes, then a small `main` demo.
7. **Discuss extensibility + edge cases + concurrency**: "To add EV charging spots I'd add a new `SpotType` and extend `SpotAllocator`, without changing existing classes."

**What to say out loud:** your thought process. Silence in an LLD round is the biggest mistake.

### 7.6 Common mistakes to avoid
- Jumping into code before clarifying requirements
- One "God class" doing everything (violates SRP)
- Public data members and no validation
- `if/else` chains on type instead of polymorphism or Strategy
- Over-engineering: 6 patterns for a simple problem
- Forgetting a virtual destructor in a base class (C++)
- Ignoring errors (invalid input, full lot, null/empty cases)
- Not using enums for fixed categories (`VehicleType`, `PaymentStatus`)

### 7.7 Naming and code-quality checklist
- Classes are nouns, methods are verbs, booleans read like questions (`isAvailable`)
- Small methods, one job each
- No magic numbers (use constants/enums)
- Const-correctness (`const` methods and references where applicable)
- Prefer `unique_ptr`/`make_unique` over raw `new`
- Return clear results (`bool`, `optional`, exceptions), not silent failures

---

## 8. Weeks 7-8: Practice Problem Bank

### Set A (Week 7, beginner)
| # | Problem | Key concepts/patterns |
|---|---|---|
| 1 | **Parking Lot** | Enums, Strategy (fee), Factory (vehicle), composition |
| 2 | **Tic-Tac-Toe** (n x n) | Encapsulation, win check in O(1), Strategy (players) |
| 3 | **Library Management** | Entities and relationships, Observer (due notices) |
| 4 | **Vending Machine** | State pattern |

### Set B (Week 8, intermediate)
| # | Problem | Key concepts/patterns |
|---|---|---|
| 5 | **Elevator System** | State, Strategy (scheduling), concurrency |
| 6 | **Splitwise** | Strategy (split types), graph of balances |
| 7 | **LRU Cache** | Hash map + doubly linked list, thread safety |
| 8 | **Rate Limiter** | Strategy (token bucket / sliding window), thread safety |
| 9 | **Logger Framework** | Singleton, Chain of Responsibility, Observer |
| 10 | **BookMyShow / Seat Booking** | Concurrency, check-then-act, locking |
| 11 | **ATM** | State, Chain of Responsibility (cash dispense) |
| 12 | **Chess / Snake and Ladder** | Polymorphism, board abstraction |

**How to practice each problem (60-min routine):**
1. 5 min: write requirements and assumptions.
2. 5 min: list entities and relationships.
3. 5 min: write class skeletons and method signatures.
4. 30 min: implement the core flow.
5. 10 min: write a `main` that demonstrates it.
6. 5 min: list how you'd extend it and what could break under concurrency.

Then compare with a reference solution and note what you missed.

---

## 9. Likely Interview Questions (theory)

1. Difference between abstract class and interface?
2. Composition vs inheritance: when to choose which?
3. Explain SOLID with one example each.
4. Why must base-class destructors be virtual in C++?
5. Difference between Factory and Abstract Factory?
6. Strategy vs State?
7. Why is Singleton sometimes considered an anti-pattern?
8. How would you make your Singleton/Logger thread-safe?
9. Aggregation vs composition?
10. What is dependency injection and why use it?
11. What is a deadlock and how do you prevent it?
12. How does RAII help with resource management? (Use your connection pool as the example.)

---

## 10. How to present your resume projects in LLD terms

| Project | LLD talking points |
|---|---|
| **HPE Authorization Service** | SRP (consume / validate / publish separated); thread pool + connection pool (producer-consumer, RAII); validation chain (could be Chain of Responsibility); dead-letter handling (failure design) |
| **LexiCore** | Clear data-structure abstractions (hash set / trie / BK-tree behind a common search interface could be Strategy); RAII with `unique_ptr`; test oracle |
| **ShellX** | Command parsing, pipeline stages (Command/Pipeline pattern), job table, signal handling and state |

Prepare a 60-second explanation of each that mentions at least one principle or pattern by name.

---

## 11. Recommended resources
- *Head First Design Patterns* (beginner-friendly, Java; concepts translate to C++)
- *Refactoring Guru* website (patterns with diagrams and C++ code)
- *Clean Code* by Robert C. Martin (naming, functions, SRP)
- Practice: write each solution in your editor and compile it. Don't just read.

---

**Next step:** when you're ready, ask for the **3 beginner projects** file. A suggested set is **Parking Lot, Tic-Tac-Toe, and Library Management System**, each with requirements, class design, full C++ code, and an explanation of the design choices. Tell me if you'd prefer different problems.
