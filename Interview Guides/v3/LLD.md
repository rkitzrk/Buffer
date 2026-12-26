# 🎯 LLD (Low Level Design): SDE Interview Prep, 100 Questions

> **🎨 Colour key:** 🔵 Question · 🟢 Polished answer · 🟠 TL;DR · 🟣 Key mappings
>
> **💻 Code:** C++17. Every snippet assumes `#include <bits/stdc++.h>` and `using namespace std;`.
>
> **📊 Ranking:** Ordered by likely interview importance. This is a judgement based on public LLD question lists and common interview patterns, not measured frequency data.

## 📚 Sections

| Tier | Questions | Focus |
|---|---|---|
| 🔴 Top 10 | Q1 to Q10 | Must know. Practise writing the code. |
| 🟠 Top 25 | Q11 to Q25 | Very frequently asked |
| 🟡 Top 50 | Q26 to Q50 | Strong differentiators |
| 🟢 Top 100 | Q51 to Q100 | Breadth and depth |

---

# 🔴 TOP 10: Must Know (Q1 to Q10)

---

### 🔵 Q1: How do you approach any LLD / machine coding interview problem?

**🟢 Polished answer:**

Use a fixed six-step framework so you never freeze. The times below assume a 45 to 60 minute round.

**Step 1: Clarify requirements (5 to 7 min)**
- **Functional:** What must the system do? Pick 3 to 5 core use cases.
- **Non-functional:** Concurrency, extensibility, persistence, scale of a single process.
- **Out of scope:** Say it aloud, e.g. "I will skip authentication and UI."

**Step 2: Identify entities (5 min)**
- Nouns usually become classes (`Vehicle`, `Ticket`).
- Verbs usually become methods (`park`, `pay`).
- Fixed categories become `enum class` (`VehicleType`).

**Step 3: Define relationships (5 min)**
- **Is-a:** inheritance.
- **Has-a:** composition (owned) or aggregation (referenced).
- **Uses-a:** dependency.
- Note cardinality: one lot has many floors.

**Step 4: Define APIs and interfaces (5 min)**

Write the public method signatures before any logic. Put an interface wherever behaviour can vary (pricing, payment, allocation).

**Step 5: Code the core flow (20 to 25 min)**
- Use in-memory repositories (`unordered_map`).
- Keep one service class that orchestrates the flow.
- Get a working happy path first, then add edge cases.

**Step 6: Harden and extend (5 to 10 min)**
- **Concurrency:** Which shared state can two threads modify? Where is the lock?
- **Edge cases:** Full capacity, invalid ID, double payment.
- **Extensibility:** Show how a new requirement needs a new class, not edits everywhere.

**Sample opening line:**

> "Before designing, let me confirm the core use cases, the things that are likely to change, and whether multiple users act at the same time."

**Common mistakes:**
- Coding before clarifying.
- One giant "God class".
- Forcing patterns where an `if` would do.
- Ignoring concurrency in booking or inventory problems.

**🟠 TL;DR:** Clarify → Entities → Relationships → Interfaces → Code the happy path → Concurrency, edge cases, extensibility.

**🟣 Key mappings:**
- Noun → class
- Verb → method
- Fixed category → `enum class`
- Behaviour that varies → interface + Strategy
- Lifecycle with rules → State
- Shared mutable data → lock

---

### 🔵 Q2: Explain the SOLID principles with examples.

**🟢 Polished answer:**

| Letter | Principle | Meaning | Violation smell |
|---|---|---|---|
| **S** | Single Responsibility | A class has one reason to change | `Invoice` calculates, prints and saves |
| **O** | Open/Closed | Open for extension, closed for modification | A `switch` on type that grows forever |
| **L** | Liskov Substitution | A subtype must work wherever the base works | `Ostrich::fly()` throws |
| **I** | Interface Segregation | No client should depend on methods it does not use | A simple printer forced to implement `fax()` |
| **D** | Dependency Inversion | Depend on abstractions, not concrete classes | Service creates `MySQLDatabase` itself |

**Example covering S, O and D:**

```cpp
struct Order { double amount; };

struct PaymentMethod {                 // abstraction (D)
    virtual ~PaymentMethod() = default;
    virtual bool pay(double amount) = 0;
};
struct UpiPayment : PaymentMethod {    // new type = new class (O)
    bool pay(double amount) override { return amount > 0; }
};
struct OrderRepository {               // only persistence (S)
    vector<Order> saved;
    void save(const Order& o) { saved.push_back(o); }
};
class CheckoutService {                // only orchestration (S)
    PaymentMethod& payment;
    OrderRepository& repo;
public:
    CheckoutService(PaymentMethod& p, OrderRepository& r) : payment(p), repo(r) {}
    bool checkout(const Order& o) {
        if (!payment.pay(o.amount)) return false;
        repo.save(o);
        return true;
    }
};
```

**Liskov example:** If `Square` inherits `Rectangle`, then `setWidth` also changes the height. Code expecting independent sides breaks. Fix it by making both implement a `Shape` interface.

**Interface Segregation example:** Split `Machine` into `Printer`, `Scanner` and `Fax`.

**Follow-up: Can SOLID be overused?** Yes. Too many tiny interfaces add indirection. Apply it where change is likely.

**🟠 TL;DR:** One job per class, extend by adding code, subtypes must behave, keep interfaces small, depend on abstractions.

**🟣 Key mappings:**
- S → split by reason to change
- O → Strategy, Factory, Decorator
- L → no surprising overrides
- I → small role interfaces
- D → constructor injection

---

### 🔵 Q3: Explain OOP pillars, class relationships, abstract class vs interface, and why composition is preferred over inheritance.

**🟢 Polished answer:**

**The four pillars**
- **Encapsulation:** Keep data private and protect invariants through methods.
- **Abstraction:** Expose *what* an object does, hide *how*.
- **Inheritance:** Reuse and specialise a base type.
- **Polymorphism:** One interface, many behaviours. Compile-time (overloading, templates) and runtime (`virtual`).

**Relationships**

| Relationship | Meaning | Lifetime | Example |
|---|---|---|---|
| Association | Knows about | Independent | Doctor and Patient |
| Aggregation | Weak has-a | Part survives whole | Team has Players |
| Composition | Strong has-a | Part dies with whole | House has Rooms |
| Inheritance | Is-a | n/a | Car is a Vehicle |

**Abstract class vs interface in C++**

C++ has no `interface` keyword. An interface is a class with only pure virtual functions and a virtual destructor. An abstract class may also hold state and shared code.

**Composition over inheritance**

Inheritance fixes behaviour at compile time and can cause class explosion (`FlyingSwimmingDuck`). Composition lets you plug behaviours in and swap them at runtime.

```cpp
struct FlyBehavior {
    virtual ~FlyBehavior() = default;
    virtual string fly() const = 0;
};
struct Wings : FlyBehavior {
    string fly() const override { return "flapping"; }
};
struct NoFly : FlyBehavior {
    string fly() const override { return "cannot fly"; }
};
class Duck {                                  // has-a behaviour
    unique_ptr<FlyBehavior> flyer;
public:
    explicit Duck(unique_ptr<FlyBehavior> f) : flyer(move(f)) {}
    string fly() const { return flyer->fly(); }
    void setFlyer(unique_ptr<FlyBehavior> f) { flyer = move(f); }
};
```

**When is inheritance right?** When the subtype is truly substitutable and the hierarchy is shallow and stable.

**🟠 TL;DR:** Encapsulate data, abstract behaviour, use polymorphism for variation, and prefer has-a over is-a.

**🟣 Key mappings:**
- Private fields → encapsulation
- Pure virtual class → interface
- `unique_ptr` member → composition
- Raw pointer or reference member → aggregation / association
- `virtual` + `override` → runtime polymorphism

---

### 🔵 Q4: Explain creational patterns: Singleton (thread-safe), Factory Method, Abstract Factory, Builder.

**🟢 Polished answer:**

**1. Singleton:** exactly one instance with a global access point.

Since C++11, initialisation of a function-local `static` is thread-safe (Meyers Singleton).

```cpp
class Config {
    Config() = default;
public:
    Config(const Config&) = delete;
    Config& operator=(const Config&) = delete;
    static Config& instance() {
        static Config cfg;      // thread-safe since C++11
        return cfg;
    }
};
```

**Drawbacks:** hidden global state, hard to test. Often better to create one object in `main` and inject it. Note that only the *creation* is thread-safe; mutable members still need a lock.

**2. Factory Method / Simple Factory:** centralise object creation so callers do not depend on concrete types.

```cpp
struct Notification {
    virtual ~Notification() = default;
    virtual string send() = 0;
};
struct Email : Notification { string send() override { return "email"; } };
struct Sms   : Notification { string send() override { return "sms"; } };

enum class Channel { EMAIL, SMS };

unique_ptr<Notification> makeNotification(Channel c) {
    switch (c) {
        case Channel::EMAIL: return make_unique<Email>();
        case Channel::SMS:   return make_unique<Sms>();
    }
    throw invalid_argument("unknown channel");
}
```

Strictly, the function above is a **Simple Factory**. In the GoF **Factory Method**, subclasses override a virtual creation method.

**3. Abstract Factory:** creates a *family* of related objects, e.g. `WindowsFactory` creates a Windows button and a Windows checkbox, so families never get mixed.

**4. Builder:** constructs a complex object step by step, avoiding a constructor with many parameters.

```cpp
struct Request { string url, method = "GET", body; int timeoutMs = 1000; };

class RequestBuilder {
    Request r;
public:
    explicit RequestBuilder(string url) { r.url = move(url); }
    RequestBuilder& method(string m) { r.method = move(m); return *this; }
    RequestBuilder& body(string b)   { r.body = move(b);   return *this; }
    RequestBuilder& timeout(int t)   { r.timeoutMs = t;    return *this; }
    Request build() const {
        if (r.url.empty()) throw logic_error("url required");
        return r;
    }
};
```

**Also know Prototype:** copy an existing object through a virtual `clone()`.

**🟠 TL;DR:** Singleton = one object; Factory = choose which class; Abstract Factory = matching family; Builder = step-by-step construction.

**🟣 Key mappings:**
- Logger, config → Singleton (use with care)
- Vehicle / notification creation → Factory
- UI themes, cross-platform kits → Abstract Factory
- Many optional fields → Builder

---

### 🔵 Q5: Explain the key behavioural patterns: Strategy, Observer, State, Command.

**🟢 Polished answer:**

**1. Strategy:** interchangeable algorithms behind one interface. The *client* chooses.

```cpp
struct PricingStrategy {
    virtual ~PricingStrategy() = default;
    virtual double fee(int hours) const = 0;
};
struct Hourly : PricingStrategy {
    double fee(int h) const override { return 20.0 * h; }
};
struct Flat : PricingStrategy {
    double fee(int) const override { return 100.0; }
};
```

**2. Observer:** when a subject changes, all subscribers are notified.

```cpp
struct Observer {
    virtual ~Observer() = default;
    virtual void onEvent(const string& e) = 0;
};
class Subject {
    vector<weak_ptr<Observer>> subs;   // avoids dangling pointers
public:
    void subscribe(const shared_ptr<Observer>& o) { subs.push_back(o); }
    void publish(const string& e) {
        for (auto& w : subs)
            if (auto s = w.lock()) s->onEvent(e);
    }
};
```

**3. State:** an object changes behaviour when its internal state changes. The *states* drive transitions.

```cpp
class Door;
struct DoorState {
    virtual ~DoorState() = default;
    virtual void push(Door& d) = 0;
    virtual string name() const = 0;
};
class Door {
    unique_ptr<DoorState> state;
public:
    explicit Door(unique_ptr<DoorState> s) : state(move(s)) {}
    void set(unique_ptr<DoorState> s) { state = move(s); }
    void push() { state->push(*this); }
    string name() const { return state->name(); }
};
struct Open : DoorState {
    void push(Door& d) override;
    string name() const override { return "Open"; }
};
struct Closed : DoorState {
    void push(Door& d) override { d.set(make_unique<Open>()); }
    string name() const override { return "Closed"; }
};
void Open::push(Door& d) { d.set(make_unique<Closed>()); }
```

Note: calling `set` destroys the current state object, so do nothing with `this` afterwards.

**4. Command:** wrap a request as an object, enabling queues, logs and undo.

```cpp
struct Command {
    virtual ~Command() = default;
    virtual void execute() = 0;
    virtual void undo() = 0;
};
struct Append : Command {
    string& doc; string text;
    Append(string& d, string t) : doc(d), text(move(t)) {}
    void execute() override { doc += text; }
    void undo() override { doc.erase(doc.size() - text.size()); }
};
```

**Strategy vs State:** similar class diagrams, different intent. Strategies are usually unaware of each other; states often trigger the next state.

**🟠 TL;DR:** Strategy swaps algorithms, Observer broadcasts changes, State models lifecycles, Command turns actions into objects.

**🟣 Key mappings:**
- Pricing, sorting, allocation → Strategy
- Notifications, stock alerts → Observer
- Vending machine, ATM, order status → State
- Undo/redo, job queue, remote control → Command

---

### 🔵 Q6: Design a Parking Lot.

**🟢 Polished answer:**

**Requirements**
- Multiple floors, spot types (bike, car, truck).
- Park a vehicle and get a ticket; unpark and pay a fee.
- Pricing rules may change.
- Multiple entry gates, so allocation must be thread-safe.

**Entities**
- `ParkingLot` → has many `ParkingSpot`
- `Vehicle`, `Ticket`
- `PricingStrategy` (interface)
- Optional: `EntryGate`, `ExitGate`, `Payment`, `DisplayBoard`

**Design choices**
- Keep a **free list per spot type** for O(1) allocation, instead of scanning all spots.
- Spot types differ only in data, so an `enum` is enough. Avoid needless subclasses.
- Lock around allocate and release.

```cpp
enum class VehicleType { BIKE, CAR, TRUCK };

struct Vehicle { string plate; VehicleType type; };
struct Spot    { int id; int floor; VehicleType type; };
struct Ticket  { int id; string plate; Spot spot; time_t entry; };

struct PricingStrategy {
    virtual ~PricingStrategy() = default;
    virtual double fee(VehicleType t, time_t in, time_t out) const = 0;
};
struct HourlyPricing : PricingStrategy {
    double fee(VehicleType t, time_t in, time_t out) const override {
        double rate = t == VehicleType::BIKE ? 10 : t == VehicleType::CAR ? 20 : 50;
        double hours = max(1.0, ceil(difftime(out, in) / 3600.0));
        return rate * hours;
    }
};

class ParkingLot {
    map<VehicleType, queue<Spot>> freeSpots;
    unordered_map<int, Ticket> active;
    unordered_set<string> parked;
    unique_ptr<PricingStrategy> pricing;
    int nextTicket = 1;
    mutex mtx;
public:
    explicit ParkingLot(unique_ptr<PricingStrategy> p) : pricing(move(p)) {}

    void addSpot(const Spot& s) {
        lock_guard<mutex> lk(mtx);
        freeSpots[s.type].push(s);
    }

    optional<Ticket> park(const Vehicle& v, time_t now) {
        lock_guard<mutex> lk(mtx);
        auto& q = freeSpots[v.type];
        if (q.empty() || parked.count(v.plate)) return nullopt;
        Spot s = q.front(); q.pop();
        Ticket t{nextTicket++, v.plate, s, now};
        active.emplace(t.id, t);
        parked.insert(v.plate);
        return t;
    }

    double unpark(int ticketId, time_t now) {
        lock_guard<mutex> lk(mtx);
        auto it = active.find(ticketId);
        if (it == active.end()) throw invalid_argument("invalid ticket");
        Ticket t = it->second;
        double amount = pricing->fee(t.spot.type, t.entry, now);
        freeSpots[t.spot.type].push(t.spot);
        parked.erase(t.plate);
        active.erase(it);
        return amount;
    }
};
```

**Follow-ups**
- **Nearest spot to the gate:** use a min-heap or `set` ordered by distance, behind an `AllocationStrategy`.
- **Bike may use a car spot:** allocation strategy tries compatible types in order.
- **Payment failure:** do not free the spot until payment succeeds (`ACTIVE → PAYMENT_PENDING → CLOSED`).
- **Lower lock contention:** one mutex per spot type, plus separate protection for the shared ticket map.

**🟠 TL;DR:** Spots in per-type free lists, tickets in a map, pricing as a Strategy, mutex around allocation.

**🟣 Key mappings:**
- Fee rules → Strategy
- Spot choice → AllocationStrategy
- Vehicle creation → Factory
- Display board → Observer
- Two gates, one spot → mutex

---

### 🔵 Q7: Design an LRU Cache (O(1), thread-safe, extensible eviction).

**🟢 Polished answer:**

**Requirements**
- `get(key)` and `put(key, value)` in O(1) average time.
- Fixed capacity; evict the **least recently used** item.

**Data structures**
- **Doubly linked list** (`std::list`): front is most recent, back is least recent.
- **Hash map:** key → list iterator.

`list::splice` moves a node in O(1) without invalidating iterators.

```cpp
template <typename K, typename V>
class LRUCache {
    size_t cap;
    list<pair<K, V>> items;   // front = most recently used
    unordered_map<K, typename list<pair<K, V>>::iterator> index;
    mutex mtx;
public:
    explicit LRUCache(size_t c) : cap(c) {}

    optional<V> get(const K& key) {
        lock_guard<mutex> lk(mtx);
        auto it = index.find(key);
        if (it == index.end()) return nullopt;
        items.splice(items.begin(), items, it->second);
        return it->second->second;
    }

    void put(const K& key, V value) {
        lock_guard<mutex> lk(mtx);
        if (cap == 0) return;
        auto it = index.find(key);
        if (it != index.end()) {
            it->second->second = move(value);
            items.splice(items.begin(), items, it->second);
            return;
        }
        if (items.size() == cap) {
            index.erase(items.back().first);
            items.pop_back();
        }
        items.emplace_front(key, move(value));
        index[key] = items.begin();
    }
};
```

**Follow-ups**
- **Why not a reader-writer lock?** `get` also reorders the list, so it is a write.
- **Higher throughput:** shard into N independent caches by `hash(key) % N`. This gives approximate global LRU.
- **Pluggable eviction:** define an `EvictionPolicy` with `onAccess`, `onInsert`, `onRemove`, `victim`; implement LRU, LFU, FIFO.
- **TTL:** store `expiresAt`; expire lazily on `get`, plus an optional background sweeper.

**🟠 TL;DR:** Hash map for lookup, doubly linked list for recency, one mutex, shard to scale.

**🟣 Key mappings:**
- O(1) lookup → `unordered_map`
- O(1) reorder and evict → `list` + `splice`
- Swappable eviction → Strategy
- Contention → sharding

---

### 🔵 Q8: Design a Movie Ticket Booking System (BookMyShow). How do you prevent double booking?

**🟢 Polished answer:**

**Requirements**
- Browse city → theatre → show → seats.
- Hold selected seats for a few minutes while the user pays.
- Confirm on payment; release on failure or timeout.
- **A seat must never be sold twice.**

**Entities**
- `Movie`, `Theatre`, `Screen`, `Seat`
- `Show` (movie + screen + time)
- `ShowSeat` (status of one seat in one show)
- `Booking`, `Payment`

**Key insight:** status belongs to `ShowSeat`, not `Seat`.

**Seat states:** `AVAILABLE → LOCKED → BOOKED`, and `LOCKED → AVAILABLE` on expiry.

```cpp
using Clock = chrono::steady_clock;

class ShowSeatManager {
    struct Hold { string user; Clock::time_point expiry; bool booked = false; };
    unordered_map<int, Hold> holds;   // seatId -> hold (one manager per show)
    mutex mtx;
public:
    bool lockSeats(const vector<int>& seats, const string& user, chrono::seconds ttl) {
        lock_guard<mutex> lk(mtx);
        auto now = Clock::now();
        for (int s : seats) {                       // check all first
            auto it = holds.find(s);
            if (it != holds.end() && (it->second.booked || it->second.expiry > now))
                return false;
        }
        for (int s : seats) holds[s] = {user, now + ttl, false};  // then take all
        return true;
    }

    bool confirm(const vector<int>& seats, const string& user) {
        lock_guard<mutex> lk(mtx);
        auto now = Clock::now();
        for (int s : seats) {
            auto it = holds.find(s);
            if (it == holds.end() || it->second.booked ||
                it->second.user != user || it->second.expiry <= now)
                return false;
        }
        for (int s : seats) holds[s].booked = true;
        return true;
    }
};
```

**Why this works**
- **All-or-nothing:** check every seat before locking any.
- **One lock per show:** different shows do not block each other.
- **No deadlock:** only one mutex is taken per operation.
- **Lazy expiry:** no timer thread is needed for correctness.

**With multiple servers**, an in-process mutex is not enough. Use the database:

```sql
UPDATE show_seat
SET status = 'LOCKED', user_id = ?, expires_at = ?
WHERE show_id = ? AND seat_id IN (?, ?)
  AND (status = 'AVAILABLE' OR (status = 'LOCKED' AND expires_at < NOW()));
```

Run it in a transaction and commit only if the affected row count equals the number of requested seats; otherwise roll back.

**Follow-up: payment succeeds after the hold expired?** Confirmation fails, so trigger an automatic refund (or rebook only if the seats are still free). Make the payment callback idempotent.

**🟠 TL;DR:** Model `ShowSeat` states, hold with a TTL, lock all-or-nothing per show, use conditional DB updates across servers.

**🟣 Key mappings:**
- Seat per show → `ShowSeat`
- Temporary reservation → lock with TTL
- Single process → mutex per show
- Many servers → transaction / conditional update
- Payment methods → Strategy
- Confirmation message → Observer

---

### 🔵 Q9: Design an Elevator System.

**🟢 Polished answer:**

**Requirements**
- N elevators, M floors.
- **Hall request:** floor + direction.
- **Car request:** destination floor.
- Assign elevators efficiently; support maintenance mode.

**Entities**
- `ElevatorCar`: current floor, direction, pending stops
- `ElevatorController`: receives hall requests and assigns a car
- `DispatchStrategy`: picks the car
- `Door`, `Button`, `Display`

**Movement algorithm (LOOK, a variant of SCAN):** keep moving in the current direction while stops remain ahead, then reverse.

```cpp
enum class Dir { UP, DOWN, IDLE };

class Elevator {
    int floor = 0;
    Dir dir = Dir::IDLE;
    set<int> stops;
public:
    void addStop(int f) { if (f != floor) stops.insert(f); }
    int current() const { return floor; }
    Dir direction() const { return dir; }

    void step() {                       // one tick = one floor
        if (stops.empty()) { dir = Dir::IDLE; return; }
        bool above = stops.upper_bound(floor) != stops.end();
        bool below = *stops.begin() < floor;
        if (dir == Dir::IDLE)           dir = above ? Dir::UP : Dir::DOWN;
        else if (dir == Dir::UP && !above)   dir = Dir::DOWN;
        else if (dir == Dir::DOWN && !below) dir = Dir::UP;
        floor += (dir == Dir::UP) ? 1 : -1;
        stops.erase(floor);             // doors open if it was a stop
    }
};

struct DispatchStrategy {
    virtual ~DispatchStrategy() = default;
    virtual int pick(const vector<Elevator>& cars, int floor, Dir want) const = 0;
};

struct NearestSuitable : DispatchStrategy {
    int pick(const vector<Elevator>& cars, int floor, Dir want) const override {
        int best = -1, bestCost = INT_MAX;
        for (int i = 0; i < (int)cars.size(); ++i) {
            const auto& c = cars[i];
            int cost = abs(c.current() - floor);
            bool onTheWay = c.direction() == want &&
                ((want == Dir::UP && c.current() <= floor) ||
                 (want == Dir::DOWN && c.current() >= floor));
            if (c.direction() != Dir::IDLE && !onTheWay) cost += 1000;  // penalty
            if (cost < bestCost) { bestCost = cost; best = i; }
        }
        return best;
    }
};
```

**Simplification to mention:** one `set` of stops ignores the direction of each hall call. A fuller design keeps separate up and down stop sets.

**Follow-ups**
- **Starvation:** age old requests to raise priority.
- **Peak hours:** switch dispatch strategy, or park idle cars in the lobby.
- **Weight limit:** an overload sensor keeps doors open.
- **Concurrency:** put requests in a thread-safe queue consumed by the controller.

**🟠 TL;DR:** Cars hold sorted stops and follow LOOK; the controller assigns cars through a swappable dispatch strategy.

**🟣 Key mappings:**
- Car selection → Strategy
- Moving / idle / maintenance → State
- Button press → Command
- Floor displays → Observer
- Sorted pending floors → `set`

---

### 🔵 Q10: Design a Rate Limiter.

**🟢 Polished answer:**

**Requirements**
- `allow(clientId)` returns true or false.
- Configurable limits; algorithm can be swapped.
- Thread-safe and memory efficient.

**Algorithm comparison**

| Algorithm | Idea | Pros | Cons |
|---|---|---|---|
| Fixed window | Count per time window | Very cheap | Up to 2x burst at boundaries |
| Sliding log | Store every timestamp | Accurate | High memory |
| Sliding window counter | Weighted previous + current window | Cheap, smooth | Approximate |
| Token bucket | Tokens refill at a fixed rate | Allows controlled bursts | Two values to tune |
| Leaky bucket | Queue drains at a fixed rate | Steady output | Bursts wait or drop |

**Token bucket with lazy refill** (no background thread):

```cpp
struct RateLimiter {
    virtual ~RateLimiter() = default;
    virtual bool allow(const string& key) = 0;
};

class TokenBucketLimiter : public RateLimiter {
    using Clock = chrono::steady_clock;
    struct Bucket { double tokens; Clock::time_point last; };
    double capacity, refillPerSec;
    unordered_map<string, Bucket> buckets;
    mutex mtx;
public:
    TokenBucketLimiter(double cap, double rate) : capacity(cap), refillPerSec(rate) {}

    bool allow(const string& key) override {
        lock_guard<mutex> lk(mtx);
        auto now = Clock::now();
        auto it = buckets.try_emplace(key, Bucket{capacity, now}).first;
        Bucket& b = it->second;
        double elapsed = chrono::duration<double>(now - b.last).count();
        b.tokens = min(capacity, b.tokens + elapsed * refillPerSec);
        b.last = now;
        if (b.tokens < 1.0) return false;
        b.tokens -= 1.0;
        return true;
    }
};
```

**Follow-ups**
- **Contention:** shard the map or use one lock per bucket.
- **Memory:** evict idle buckets.
- **Distributed:** keep state in Redis and update it atomically with a Lua script.
- **Testing:** inject a `Clock` interface so tests do not sleep.
- **HTTP response:** 429 Too Many Requests with `Retry-After`.
- **Failure policy:** decide between fail-open and fail-closed.

**🟠 TL;DR:** Token bucket per client with lazy refill, behind a `RateLimiter` interface; use Redis when distributed.

**🟣 Key mappings:**
- Algorithm choice → Strategy
- Per-user state → hash map
- Bursts allowed → token bucket
- Smooth output → leaky bucket
- Multi-server → Redis + atomic script

---

# 🟠 TOP 25: Very Frequently Asked (Q11 to Q25)

---

### 🔵 Q11: Design Splitwise (expense sharing and debt simplification).

**🟢 Polished answer:**

**Requirements:** users, groups, add expense (equal, exact, percentage split), view balances, settle up.

**Entities:** `User`, `Group`, `Expense`, `Split`, `SplitStrategy`, `BalanceSheet`.

**Core ideas**
- Store money as **integer paise/cents**, never floating point.
- Each split type is a Strategy that validates input and returns each share.
- Keep a **net balance** per user: positive means they should receive money.

```cpp
using Money = long long;   // smallest currency unit

vector<Money> equalSplit(Money total, int n) {
    vector<Money> share(n, total / n);
    for (int i = 0; i < total % n; ++i) share[i] += 1;  // spread the remainder
    return share;
}

struct Txn { string from, to; Money amt; };

vector<Txn> simplify(const map<string, Money>& net) {
    priority_queue<pair<Money, string>> cred, debt;
    for (auto& [u, v] : net) {
        if (v > 0) cred.push({v, u});
        else if (v < 0) debt.push({-v, u});
    }
    vector<Txn> out;
    while (!cred.empty() && !debt.empty()) {
        auto [c, cu] = cred.top(); cred.pop();
        auto [d, du] = debt.top(); debt.pop();
        Money x = min(c, d);
        out.push_back({du, cu, x});
        if (c > x) cred.push({c - x, cu});
        if (d > x) debt.push({d - x, du});
    }
    return out;
}
```

**Complexity:** O(n log n), at most n - 1 transactions.

**Important nuance:** the greedy method is a good heuristic but does **not** always give the minimum number of transactions. The exact minimum is NP-hard.

**Follow-ups:** idempotent expense creation, edit/delete by writing reversal entries, per-group lock for concurrent updates, multi-currency.

**🟠 TL;DR:** Strategy for split types, integer money, net balances, greedy heap settlement.

**🟣 Key mappings:**
- Equal / exact / percent → SplitStrategy
- Who owes whom → net balance map
- Simplify debts → two max-heaps
- New expense alert → Observer

---

### 🔵 Q12: Explain concurrency essentials in C++ for LLD: mutex, locks, condition variables, atomics, deadlock.

**🟢 Polished answer:**

| Tool | Use |
|---|---|
| `mutex` | Mutual exclusion |
| `lock_guard` | Simple scoped lock |
| `unique_lock` | Can unlock/relock; needed by condition variables |
| `scoped_lock` | Locks several mutexes without deadlock (C++17) |
| `shared_mutex` | Many readers or one writer |
| `condition_variable` | Sleep until a condition becomes true |
| `atomic` | Lock-free style updates of single values |

**Race condition:** the result depends on thread timing. A *data race* (unsynchronised access with at least one write) is undefined behaviour in C++.

**Deadlock needs all four Coffman conditions:**
1. Mutual exclusion
2. Hold and wait
3. No preemption
4. Circular wait

**Prevention:** lock in a fixed order, or use `scoped_lock`.

```cpp
struct Account { mutex m; long long balance = 0; };

bool transfer(Account& a, Account& b, long long amt) {
    if (&a == &b) return false;
    scoped_lock lk(a.m, b.m);        // deadlock-free
    if (amt <= 0 || a.balance < amt) return false;
    a.balance -= amt;
    b.balance += amt;
    return true;
}
```

**Condition variables:** always wait with a predicate to handle spurious wakeups: `cv.wait(lock, pred)`.

**Atomics caveat:** `if (count > 0) count--;` is still a race, even with an atomic. Use a compare-and-swap loop.

**🟠 TL;DR:** Protect shared mutable state, keep critical sections small, lock in a consistent order, wait with predicates.

**🟣 Key mappings:**
- One counter → `atomic`
- Multiple fields that must agree → `mutex`
- Read-heavy → `shared_mutex`
- Waiting for work → `condition_variable`
- Two locks → `scoped_lock`

---

### 🔵 Q13: Implement a thread-safe bounded blocking queue (producer-consumer).

**🟢 Polished answer:**

Producers block when the queue is full; consumers block when it is empty. A `close()` method allows clean shutdown.

```cpp
template <typename T>
class BlockingQueue {
    queue<T> q;
    size_t cap;
    bool closed = false;
    mutex m;
    condition_variable notFull, notEmpty;
public:
    explicit BlockingQueue(size_t c) : cap(c) {}

    bool push(T item) {
        unique_lock<mutex> lk(m);
        notFull.wait(lk, [&] { return closed || q.size() < cap; });
        if (closed) return false;
        q.push(move(item));
        notEmpty.notify_one();
        return true;
    }

    optional<T> pop() {
        unique_lock<mutex> lk(m);
        notEmpty.wait(lk, [&] { return closed || !q.empty(); });
        if (q.empty()) return nullopt;      // closed and drained
        T item = move(q.front()); q.pop();
        notFull.notify_one();
        return item;
    }

    void close() {
        { lock_guard<mutex> lk(m); closed = true; }
        notFull.notify_all();
        notEmpty.notify_all();
    }
};
```

**Why two condition variables?** So a producer wakes only consumers and vice versa.

**Why a bound?** It gives backpressure and prevents memory blow-up.

**🟠 TL;DR:** One mutex, two condition variables, predicate waits, and a close flag.

**🟣 Key mappings:**
- Full → producer waits on `notFull`
- Empty → consumer waits on `notEmpty`
- Shutdown → flag + `notify_all`
- Used in → thread pool, logger, pub-sub

---

### 🔵 Q14: Design a Vending Machine.

**🟢 Polished answer:**

**Requirements:** select product, insert money, dispense, return change, cancel/refund, restock.

**Entities:** `VendingMachine`, `Inventory`, `Product`, `Coin`, `State`.

**States:** `Idle → HasMoney → Dispensing → Idle`, plus `OutOfStock`.

For a few states, an `enum` with guarded methods is clean. Move to the State pattern when per-state behaviour grows.

```cpp
class VendingMachine {
    enum class State { IDLE, HAS_MONEY };
    struct Item { int price; int qty; };
    unordered_map<string, Item> inventory;
    State state = State::IDLE;
    int balance = 0;
public:
    void stock(const string& code, int price, int qty) { inventory[code] = {price, qty}; }

    void insert(int amount) {
        if (amount <= 0) throw invalid_argument("bad amount");
        balance += amount;
        state = State::HAS_MONEY;
    }

    int select(const string& code) {        // returns change
        if (state != State::HAS_MONEY) throw logic_error("insert money first");
        auto it = inventory.find(code);
        if (it == inventory.end() || it->second.qty == 0) throw runtime_error("sold out");
        if (balance < it->second.price) throw runtime_error("insufficient money");
        it->second.qty--;
        int change = balance - it->second.price;
        balance = 0;
        state = State::IDLE;
        return change;
    }

    int refund() {
        int r = balance;
        balance = 0;
        state = State::IDLE;
        return r;
    }
};
```

**Follow-ups**
- **Change with limited coins:** greedy can fail; use bounded coin-change DP and verify change *before* dispensing.
- **UPI/card:** `PaymentStrategy`.
- **Dispense hardware failure:** do not deduct; refund.

**🟠 TL;DR:** A small state machine plus inventory; validate everything before mutating.

**🟣 Key mappings:**
- Lifecycle → State
- Payment modes → Strategy
- Low stock alert → Observer
- Change → coin-change DP

---

### 🔵 Q15: Design Snake and Ladder.

**🟢 Polished answer:**

**Requirements:** N x N board, multiple players, dice, snakes and ladders, winner detection.

**Entities:** `Game`, `Board`, `Dice`, `Player`. A snake and a ladder are both just a **jump** from one cell to another.

```cpp
struct Dice {
    virtual ~Dice() = default;
    virtual int roll() = 0;
};

class Game {
    int last;
    unordered_map<int, int> jumps;       // start -> end
    deque<pair<string, int>> players;    // name, position
    Dice& dice;
public:
    Game(int cells, unordered_map<int, int> j, const vector<string>& names, Dice& d)
        : last(cells), jumps(move(j)), dice(d) {
        for (auto& n : names) players.push_back({n, 0});
    }

    optional<string> playTurn() {        // returns winner if any
        auto [name, pos] = players.front();
        players.pop_front();
        int next = pos + dice.roll();
        if (next <= last) {
            pos = jumps.count(next) ? jumps[next] : next;
        }
        players.push_back({name, pos});
        if (pos == last) return name;
        return nullopt;
    }
};
```

**Design points**
- `Dice` is an interface, so tests can use a fixed sequence.
- Validate the board: no cycles among jumps, no jump starting at the last cell.
- A `deque` gives natural turn rotation.

**Follow-ups:** multiple dice, extra turn on six, three sixes cancels, collision rules (put these in a `RuleStrategy`).

**🟠 TL;DR:** Map of jumps, queue of players, injectable dice.

**🟣 Key mappings:**
- Snake / ladder → jump map
- Turn order → queue
- Dice variants and rules → Strategy
- Testability → dependency injection

---

### 🔵 Q16: Design Tic-Tac-Toe with O(1) win detection.

**🟢 Polished answer:**

**Requirements:** N x N board, two players, validate moves, detect win or draw.

**Trick:** keep a running sum per row, column and diagonal. Player X adds +1, O adds -1. A sum with absolute value N means a win.

```cpp
class TicTacToe {
    int n, moves = 0, diag = 0, anti = 0;
    vector<int> rows, cols;
    vector<vector<int>> board;
public:
    enum class Result { ONGOING, WIN, DRAW };
    explicit TicTacToe(int size)
        : n(size), rows(size), cols(size), board(size, vector<int>(size, 0)) {}

    Result move(int r, int c, int player) {   // player is +1 or -1
        if (r < 0 || c < 0 || r >= n || c >= n || board[r][c] != 0)
            throw invalid_argument("bad move");
        board[r][c] = player;
        ++moves;
        rows[r] += player;
        cols[c] += player;
        if (r == c) diag += player;
        if (r + c == n - 1) anti += player;
        if (abs(rows[r]) == n || abs(cols[c]) == n || abs(diag) == n || abs(anti) == n)
            return Result::WIN;
        return moves == n * n ? Result::DRAW : Result::ONGOING;
    }
};
```

**Complexity:** O(1) per move, O(N) extra space besides the board.

**Class split for interviews:** `Game` (turns), `Board` (cells), `Player`, `WinningStrategy` (for K-in-a-row or more players).

**Caveat:** the counter trick works for two players. For more, keep a count per player per line.

**🟠 TL;DR:** Running counters per line give O(1) win checks.

**🟣 Key mappings:**
- Win rule → Strategy
- Human / bot → Player interface
- Undo → Command
- O(1) check → row, column, diagonal counters

---

### 🔵 Q17: Design a Chess game.

**🟢 Polished answer:**

**Entities:** `Game`, `Board`, `Cell`, `Piece` (King, Queen, Rook, Bishop, Knight, Pawn), `Player`, `Move`.

**Design**
- Each piece knows its **movement shape** through a virtual method.
- `Board` answers questions such as "is the path clear?".
- `Game` enforces turn order and check rules.

```cpp
struct Pos { int r, c; };
enum class Color { WHITE, BLACK };

struct Piece {
    Color color;
    explicit Piece(Color c) : color(c) {}
    virtual ~Piece() = default;
    virtual bool shapeOk(Pos from, Pos to) const = 0;
    virtual bool canJump() const { return false; }
};
struct Knight : Piece {
    using Piece::Piece;
    bool shapeOk(Pos a, Pos b) const override {
        return abs(a.r - b.r) * abs(a.c - b.c) == 2;
    }
    bool canJump() const override { return true; }
};
struct Bishop : Piece {
    using Piece::Piece;
    bool shapeOk(Pos a, Pos b) const override {
        return a.r != b.r && abs(a.r - b.r) == abs(a.c - b.c);
    }
};
```

**Move validation pipeline**
1. It is this player's turn.
2. Target does not hold a friendly piece.
3. Shape is legal.
4. Path is clear (unless the piece jumps).
5. The move does not leave your own king in check (apply, test, undo).

**Checkmate:** king is in check and no legal move exists. **Stalemate:** not in check and no legal move.

**Special moves:** castling, en passant, promotion. These need move history, so store `Move` objects (which also enables undo).

**🟠 TL;DR:** Polymorphic pieces, a board for path checks, a game class for rules, move history for undo.

**🟣 Key mappings:**
- Piece movement → polymorphism / Strategy
- Move history → Command / Memento
- Piece creation and promotion → Factory
- Game status → `enum` / State

---

### 🔵 Q18: Design a Logger framework.

**🟢 Polished answer:**

**Requirements:** levels (DEBUG, INFO, WARN, ERROR), multiple destinations (console, file, DB), configurable format, thread-safe, optionally asynchronous.

**Components:** `Logger`, `Sink` (destination), `Formatter`, `LogRecord`.

```cpp
enum class Level { DEBUG, INFO, WARN, ERROR };

struct Sink {
    virtual ~Sink() = default;
    virtual void write(const string& line) = 0;
};
struct ConsoleSink : Sink {
    void write(const string& line) override { cout << line << '\n'; }
};

class Logger {
    Level minLevel;
    vector<shared_ptr<Sink>> sinks;
    mutex m;
public:
    explicit Logger(Level l) : minLevel(l) {}
    void addSink(shared_ptr<Sink> s) {
        lock_guard<mutex> lk(m);
        sinks.push_back(move(s));
    }
    void log(Level l, const string& msg) {
        lock_guard<mutex> lk(m);
        if (l < minLevel) return;
        static const char* names[] = {"DEBUG", "INFO", "WARN", "ERROR"};
        string line = string("[") + names[(int)l] + "] " + msg;
        for (auto& s : sinks) s->write(line);
    }
};
```

**Async logging:** callers push records into a bounded queue; one worker writes them. Decide the full-queue policy (block or drop low-priority logs) and flush on shutdown.

**Pattern discussion:** many answers use Chain of Responsibility for levels. A simple threshold plus a list of sinks is usually cleaner; mention both.

**🟠 TL;DR:** Level filter, pluggable sinks and formatters, async queue for performance.

**🟣 Key mappings:**
- Destinations → Strategy / Observer
- Level handling → Chain of Responsibility
- Global logger → Singleton
- Non-blocking → producer-consumer

---

### 🔵 Q19: Explain structural patterns: Adapter, Decorator, Facade, Proxy, Composite.

**🟢 Polished answer:**

| Pattern | Purpose | Real example |
|---|---|---|
| Adapter | Convert one interface into another | Wrap a third-party payment SDK |
| Decorator | Add behaviour without subclass explosion | Coffee add-ons, stream compression |
| Facade | One simple entry to a complex subsystem | `OrderFacade.placeOrder()` |
| Proxy | Control access to an object | Lazy loading, caching, auth |
| Composite | Treat leaf and group uniformly | Files and folders |

**Decorator**

```cpp
struct Coffee {
    virtual ~Coffee() = default;
    virtual int cost() const = 0;
};
struct Espresso : Coffee { int cost() const override { return 100; } };

struct Milk : Coffee {
    unique_ptr<Coffee> base;
    explicit Milk(unique_ptr<Coffee> b) : base(move(b)) {}
    int cost() const override { return base->cost() + 20; }
};
```

**Adapter**

```cpp
struct LegacyGateway { bool makePayment(int paise) { return paise > 0; } };

struct Payment {
    virtual ~Payment() = default;
    virtual bool pay(double rupees) = 0;
};
struct GatewayAdapter : Payment {
    LegacyGateway g;
    bool pay(double rupees) override { return g.makePayment((int)llround(rupees * 100)); }
};
```

**How to tell them apart**
- **Adapter** changes the interface.
- **Decorator** keeps the interface and adds behaviour.
- **Proxy** keeps the interface and controls access.
- **Facade** defines a new, simpler interface over many classes.

**🟠 TL;DR:** Adapter converts, Decorator adds, Facade simplifies, Proxy guards, Composite nests.

**🟣 Key mappings:**
- Third-party library → Adapter
- Stackable features → Decorator
- Complex workflow → Facade
- Cache / auth / lazy load → Proxy
- Tree structure → Composite

---

### 🔵 Q20: How do you draw UML class and sequence diagrams in an interview?

**🟢 Polished answer:**

**Class box:** name, attributes, methods. Visibility: `+` public, `-` private, `#` protected.

**Relationship arrows**

| Relationship | UML notation |
|---|---|
| Inheritance | Solid line, hollow triangle |
| Implements interface | Dashed line, hollow triangle |
| Composition | Filled diamond at the owner |
| Aggregation | Hollow diamond at the owner |
| Association | Solid line |
| Dependency | Dashed line, open arrow |

**Example (text form)**

```text
ParkingLot  *-- Floor            (composition, 1 to many)
Floor       *-- Spot             (composition, 1 to many)
Ticket      --> Spot             (association)
ParkingLot  --> PricingStrategy  (uses an abstraction)
HourlyPricing ..|> PricingStrategy
```

**Sequence diagram** shows message order over time:

```text
User -> BookingService : book(seats)
BookingService -> SeatManager : lockSeats()
BookingService -> PaymentGateway : pay()
PaymentGateway --> BookingService : success
BookingService -> SeatManager : confirm()
BookingService --> User : ticket
```

**Interview tip:** draw only the 5 to 8 important classes, label multiplicity, and walk through one use case to prove the diagram works.

**🟠 TL;DR:** Classes and relationships show structure; a sequence diagram shows one flow.

**🟣 Key mappings:**
- Structure → class diagram
- Flow → sequence diagram
- Lifecycle → state diagram
- Actors and goals → use case diagram

---

### 🔵 Q21: Design a Notification System (email, SMS, push).

**🟢 Polished answer:**

**Requirements:** multiple channels, user preferences, templates, priority, retries, no duplicates.

**Components**
- `NotificationService`: orchestrates
- `Channel` interface: `EmailChannel`, `SmsChannel`, `PushChannel`
- `PreferenceStore`, `TemplateEngine`
- Queue + workers, retry policy, dead-letter queue

```cpp
struct Message { string id, userId, body; };

struct Channel {
    virtual ~Channel() = default;
    virtual bool send(const Message& m) = 0;
};

class NotificationService {
    unordered_map<string, shared_ptr<Channel>> channels;
    unordered_set<string> sent;          // idempotency keys
    mutex m;
public:
    void registerChannel(const string& name, shared_ptr<Channel> c) {
        lock_guard<mutex> lk(m);
        channels[name] = move(c);
    }
    bool notify(const Message& msg, const string& name, int maxTries = 3) {
        shared_ptr<Channel> ch;
        string key = msg.id + ":" + name;
        {
            lock_guard<mutex> lk(m);
            auto it = channels.find(name);
            if (it == channels.end() || !sent.insert(key).second) return false;
            ch = it->second;
        }
        for (int i = 0; i < maxTries; ++i)   // real system: exponential backoff
            if (ch->send(msg)) return true;
        lock_guard<mutex> lk(m);
        sent.erase(key);                     // allow a later retry
        return false;
    }
};
```

Note that the network call happens **outside** the lock.

**Follow-ups:** priority queues for OTPs, per-user rate limits, quiet hours, provider failover.

**🟠 TL;DR:** Channel interface, async queue, retries with backoff, idempotency key.

**🟣 Key mappings:**
- Channel type → Strategy + Factory
- Event triggers → Observer
- Extra behaviour (logging, retry) → Decorator
- Duplicates → idempotency key

---

### 🔵 Q22: Design a Thread Pool.

**🟢 Polished answer:**

**Why:** creating a thread per task is expensive and unbounded. A pool reuses a fixed set of workers.

```cpp
class ThreadPool {
    vector<thread> workers;
    queue<function<void()>> tasks;
    mutex m;
    condition_variable cv;
    bool stopping = false;

    void run() {
        while (true) {
            function<void()> task;
            {
                unique_lock<mutex> lk(m);
                cv.wait(lk, [&] { return stopping || !tasks.empty(); });
                if (stopping && tasks.empty()) return;
                task = move(tasks.front());
                tasks.pop();
            }
            task();                       // run outside the lock
        }
    }
public:
    explicit ThreadPool(size_t n) {
        for (size_t i = 0; i < n; ++i) workers.emplace_back([this] { run(); });
    }
    template <class F>
    auto submit(F f) -> future<decltype(f())> {
        using R = decltype(f());
        auto pt = make_shared<packaged_task<R()>>(move(f));
        auto fut = pt->get_future();
        {
            lock_guard<mutex> lk(m);
            if (stopping) throw runtime_error("pool stopped");
            tasks.push([pt] { (*pt)(); });
        }
        cv.notify_one();
        return fut;
    }
    ~ThreadPool() {
        { lock_guard<mutex> lk(m); stopping = true; }
        cv.notify_all();
        for (auto& t : workers) t.join();
    }
};
```

**Sizing:** CPU-bound work ≈ number of cores; I/O-bound work can use more.

**Follow-ups:** bounded queue with rejection policy, priorities, work stealing. A task that waits on another task in the same pool can deadlock it.

**🟠 TL;DR:** Fixed workers, shared task queue, condition variable, graceful shutdown.

**🟣 Key mappings:**
- Task → `function` (Command)
- Result → `future`
- Queue → producer-consumer
- Shutdown → flag + join

---

### 🔵 Q23: Design a Food Delivery app (Swiggy / Zomato).

**🟢 Polished answer:**

**Use cases:** search restaurants, manage cart, place order, assign delivery partner, track status.

**Entities:** `Customer`, `Restaurant`, `Menu`, `MenuItem`, `Cart`, `Order`, `DeliveryPartner`, `Payment`.

**Order lifecycle:** `PLACED → ACCEPTED → PREPARING → PICKED_UP → DELIVERED`, with `CANCELLED` allowed only before pickup.

```cpp
enum class OrderStatus { PLACED, ACCEPTED, PREPARING, PICKED_UP, DELIVERED, CANCELLED };

bool canMove(OrderStatus from, OrderStatus to) {
    using S = OrderStatus;
    static const map<S, set<S>> allowed = {
        {S::PLACED,    {S::ACCEPTED, S::CANCELLED}},
        {S::ACCEPTED,  {S::PREPARING, S::CANCELLED}},
        {S::PREPARING, {S::PICKED_UP, S::CANCELLED}},
        {S::PICKED_UP, {S::DELIVERED}},
    };
    auto it = allowed.find(from);
    return it != allowed.end() && it->second.count(to) > 0;
}
```

**Services:** `RestaurantService`, `OrderService`, `AssignmentService`, `PaymentService`, `NotificationService`.

**Design points**
- **Snapshot prices** in the order, so later menu changes do not alter it.
- Assignment through a Strategy (nearest, rating, batching).
- Assign a partner atomically so one person does not get two conflicting orders.
- A cart holds items from one restaurant.

**🟠 TL;DR:** Order state machine, strategy-based partner assignment, observers for tracking.

**🟣 Key mappings:**
- Order status → State
- Partner matching → Strategy
- Status updates → Observer
- Offers and taxes → Decorator / rule chain

---

### 🔵 Q24: Design a Ride-Sharing system (Uber / Ola).

**🟢 Polished answer:**

**Use cases:** rider requests a ride, system matches a driver, trip runs, fare computed, both rate.

**Entities:** `Rider`, `Driver`, `Vehicle`, `Trip`, `Location`, `MatchingStrategy`, `FareStrategy`.

**Trip states:** `REQUESTED → ASSIGNED → ONGOING → COMPLETED` or `CANCELLED`.

```cpp
struct Driver {
    int id; double x, y;
    atomic<bool> available{true};
    Driver(int i, double px, double py) : id(i), x(px), y(py) {}
};

Driver* matchNearest(const vector<unique_ptr<Driver>>& drivers, double x, double y) {
    vector<pair<double, Driver*>> c;
    for (auto& d : drivers)
        if (d->available) c.push_back({hypot(d->x - x, d->y - y), d.get()});
    sort(c.begin(), c.end());
    for (auto& [dist, d] : c) {
        bool expected = true;
        if (d->available.compare_exchange_strong(expected, false)) return d;  // claim
    }
    return nullptr;
}
```

The **compare-and-swap** guarantees two riders cannot claim the same driver.

**Scaling the search:** use a grid, quadtree or geohash instead of scanning all drivers. Location updates need synchronisation too.

**Fare:** base + distance + time, multiplied by surge.

**🟠 TL;DR:** Spatial index for drivers, atomic claim, trip state machine, strategies for matching and fare.

**🟣 Key mappings:**
- Matching → Strategy
- Fare / surge → Strategy or Decorator
- Trip status → State
- Location updates → Observer
- Double assignment → atomic CAS

---

### 🔵 Q25: Design an ATM.

**🟢 Polished answer:**

**Flow:** insert card → enter PIN → choose transaction → dispense/deposit → eject card.

**States:** `Idle`, `CardInserted`, `Authenticated`, `Transaction`, `OutOfService`.

**Components:** `ATM`, `CardReader`, `CashDispenser`, `BankService` (interface), `Transaction` (withdraw, deposit, balance).

**Cash dispensing** uses a chain of note handlers:

```cpp
optional<map<int, int>> dispense(map<int, int>& notes, int amount) {
    if (amount <= 0) return nullopt;
    map<int, int> used;
    for (auto it = notes.rbegin(); it != notes.rend() && amount > 0; ++it) {
        int take = min(amount / it->first, it->second);
        if (take > 0) { used[it->first] = take; amount -= take * it->first; }
    }
    if (amount != 0) return nullopt;                // nothing is changed
    for (auto& [d, k] : used) notes[d] -= k;        // commit
    return used;
}
```

**Caveat:** greedy can fail when a solution exists (amount 600 with one 500 note and three 200 notes). Use backtracking or DP for correctness.

**Consistency:** reserve/debit at the bank, dispense, then confirm. If dispensing fails, reverse the debit. Use a transaction ID for idempotency and keep an audit log.

**Security:** never store the PIN; the bank verifies it. Lock the card after repeated failures.

**🟠 TL;DR:** State pattern for the session, handler chain for notes, reversible bank transaction.

**🟣 Key mappings:**
- Session stages → State
- Note denominations → Chain of Responsibility
- Transaction types → Command / Strategy
- Bank integration → interface / Adapter

---

# 🟡 TOP 50: Strong Differentiators (Q26 to Q50)

---

### 🔵 Q26: Design an LFU Cache with O(1) operations.

**🟢 Polished answer:**

Evict the **least frequently used** key; break ties by least recently used. Keep one list per frequency and track `minFreq`.

```cpp
class LFUCache {
    struct Node { int val, freq; list<int>::iterator it; };
    int cap, minFreq = 0;
    unordered_map<int, Node> nodes;
    unordered_map<int, list<int>> byFreq;   // front = most recent

    void touch(int key) {
        Node& n = nodes[key];
        byFreq[n.freq].erase(n.it);
        if (byFreq[n.freq].empty()) {
            byFreq.erase(n.freq);
            if (minFreq == n.freq) ++minFreq;
        }
        ++n.freq;
        byFreq[n.freq].push_front(key);
        n.it = byFreq[n.freq].begin();
    }
public:
    explicit LFUCache(int c) : cap(c) {}
    int get(int key) {
        if (!nodes.count(key)) return -1;
        touch(key);
        return nodes[key].val;
    }
    void put(int key, int value) {
        if (cap <= 0) return;
        if (nodes.count(key)) { nodes[key].val = value; touch(key); return; }
        if ((int)nodes.size() == cap) {
            int victim = byFreq[minFreq].back();
            byFreq[minFreq].pop_back();
            if (byFreq[minFreq].empty()) byFreq.erase(minFreq);
            nodes.erase(victim);
        }
        byFreq[1].push_front(key);
        nodes[key] = {value, 1, byFreq[1].begin()};
        minFreq = 1;
    }
};
```

**Follow-up:** old popular keys can stay forever; age (decay) the frequencies.

**🟠 TL;DR:** Key map plus frequency buckets plus `minFreq`.

**🟣 Key mappings:**
- Lookup → hash map
- Tie-break → list order
- Victim → back of `minFreq` list

---

### 🔵 Q27: Design a Publish-Subscribe system (message broker).

**🟢 Polished answer:**

**Entities:** `Broker`, `Topic`, `Publisher`, `Subscriber`, `Message`.

**Key decision: push or pull?** Pull with a per-subscriber **offset** (Kafka style) handles slow consumers and replay well.

```cpp
class Topic {
    vector<string> logbook;
    unordered_map<string, size_t> offset;   // subscriber -> next index
    mutex m;
public:
    void publish(string msg) {
        lock_guard<mutex> lk(m);
        logbook.push_back(move(msg));
    }
    void subscribe(const string& id) {
        lock_guard<mutex> lk(m);
        offset.try_emplace(id, logbook.size());
    }
    optional<string> poll(const string& id) {
        lock_guard<mutex> lk(m);
        auto it = offset.find(id);
        if (it == offset.end() || it->second >= logbook.size()) return nullopt;
        return logbook[it->second++];
    }
};
```

**Delivery guarantees**
- **At-most-once:** advance offset before processing.
- **At-least-once:** advance after acknowledgement; consumers must be idempotent.
- **Exactly-once:** hard; usually at-least-once plus deduplication.

**Follow-ups:** retention, partitions for ordering and parallelism, consumer groups, dead-letter topic.

**🟠 TL;DR:** Append-only topic log with per-subscriber offsets.

**🟣 Key mappings:**
- Fan-out → Observer
- Replay → offsets
- Ordering → per partition
- Failures → retry + DLQ

---

### 🔵 Q28: Design an in-memory key-value store with TTL and transactions.

**🟢 Polished answer:**

**API:** `set`, `get`, `erase`, `begin`, `commit`, `rollback`.

**Transactions:** keep an **undo log** per nesting level that records the previous value of each key changed.

```cpp
class KVStore {
    unordered_map<string, string> data;
    vector<vector<pair<string, optional<string>>>> undo;

    void record(const string& k) {
        if (undo.empty()) return;
        auto it = data.find(k);
        undo.back().push_back({k, it == data.end() ? nullopt : optional<string>(it->second)});
    }
public:
    void set(const string& k, string v) { record(k); data[k] = move(v); }
    void erase(const string& k) { record(k); data.erase(k); }
    optional<string> get(const string& k) const {
        auto it = data.find(k);
        if (it == data.end()) return nullopt;
        return it->second;
    }
    void begin() { undo.push_back({}); }
    bool commit() {
        if (undo.empty()) return false;
        auto top = move(undo.back()); undo.pop_back();
        if (!undo.empty())     // parent must still be able to undo
            undo.back().insert(undo.back().end(), top.begin(), top.end());
        return true;
    }
    bool rollback() {
        if (undo.empty()) return false;
        for (auto it = undo.back().rbegin(); it != undo.back().rend(); ++it) {
            if (it->second) data[it->first] = *it->second;
            else data.erase(it->first);
        }
        undo.pop_back();
        return true;
    }
};
```

**TTL:** store `expiresAt`; delete lazily on read and sweep periodically.

**Limit:** this version is single-threaded. Real isolation needs locks or MVCC.

**🟠 TL;DR:** Hash map plus undo-log stack; lazy expiry.

**🟣 Key mappings:**
- Rollback → Memento-style undo log
- Nested transactions → stack
- Expiry → lazy + sweeper

---

### 🔵 Q29: Design a Library Management System.

**🟢 Polished answer:**

**Use cases:** search, borrow, return, reserve, fines.

**Entities:** `Book` (title, ISBN), `BookCopy` (physical item with barcode), `Member`, `Librarian`, `Loan`, `Reservation`, `Catalog`.

**Key insight:** separate `Book` from `BookCopy`; loans attach to copies, reservations to books.

**Rules**
- Copy states: `AVAILABLE`, `ISSUED`, `RESERVED`, `LOST`.
- Borrow limit per member (configurable by member type).
- Reservation queue is FIFO; notify the next member on return.
- Fine = overdue days × rate, via `FineStrategy`.

**Search:** indexes by title, author, ISBN (`unordered_multimap`).

**Concurrency:** check availability and issue the copy inside one lock or transaction.

**🟠 TL;DR:** Book vs copy, loan records, FIFO holds, fine strategy.

**🟣 Key mappings:**
- Fine → Strategy
- Availability alert → Observer
- Copy status → State
- Waiting list → queue

---

### 🔵 Q30: Design a Hotel Booking system.

**🟢 Polished answer:**

**Entities:** `Hotel`, `RoomType`, `Room`, `Guest`, `Booking`, `Payment`, `PricingStrategy`.

**Core problem: date overlap.** Treat stays as half-open intervals `[checkIn, checkOut)`. Two overlap if each starts before the other ends.

```cpp
struct Stay { int in, out; };   // day numbers, out is exclusive

bool overlaps(Stay a, Stay b) { return a.in < b.out && b.in < a.out; }

class RoomCalendar {
    map<int, int> booked;       // checkIn -> checkOut
public:
    bool book(Stay s) {
        if (s.in >= s.out) return false;
        auto next = booked.lower_bound(s.in);
        if (next != booked.end() && next->first < s.out) return false;
        if (next != booked.begin() && prev(next)->second > s.in) return false;
        booked[s.in] = s.out;
        return true;
    }
};
```

**Complexity:** O(log n) per booking.

**Better model:** reserve a **room type** (inventory count per date) and assign the physical room at check-in.

**Follow-ups:** cancellation policy, seasonal pricing, temporary hold during payment, overbooking policy.

**🟠 TL;DR:** Half-open intervals, ordered map for overlap, atomic reservation.

**🟣 Key mappings:**
- Pricing → Strategy
- Booking lifecycle → State
- Overlap → `map::lower_bound`
- Concurrency → per-room lock / DB transaction

---

### 🔵 Q31: Design a Meeting Room Scheduler / Calendar.

**🟢 Polished answer:**

**Use cases:** find a free room, book, cancel, invite attendees, recurring meetings.

**Entities:** `Room`, `Meeting`, `User`, `Calendar`, `Scheduler`, `RoomSelectionStrategy`.

**Flow**
1. Filter rooms by capacity and equipment.
2. Check overlap in each room's sorted calendar.
3. Choose using a strategy (smallest sufficient room is a good default).
4. Lock the room, **re-check**, then book.

**Overlap rule:** `start1 < end2 && start2 < end1`.

**Recurring meetings:** store the recurrence rule and expand occurrences for a bounded window; keep exceptions separately.

**Time zones:** store UTC, but keep the organiser's time zone for recurrence so daylight saving behaves correctly.

**Follow-up (DSA link):** minimum rooms needed = maximum overlapping meetings, solved with a min-heap of end times.

**🟠 TL;DR:** Sorted intervals per room, best-fit strategy, lock and re-check.

**🟣 Key mappings:**
- Room choice → Strategy
- Invites and reminders → Observer
- Conflicts → ordered map
- Recurrence → rule + exceptions

---

### 🔵 Q32: Design a Car Rental system.

**🟢 Polished answer:**

**Entities:** `Branch`, `Vehicle` (with type), `Customer`, `Reservation`, `Invoice`, `Payment`.

**Flow:** search by location and dates → reserve → pick up → return → bill.

**Vehicle states:** `AVAILABLE`, `RENTED`, `MAINTENANCE`. Future availability comes from **reservation intervals**, not only from the current status.

**Billing:** base rate (per day or km) + late fee + damage + add-ons (insurance, child seat).

**Design choices**
- `PricingStrategy` for daily, weekly, seasonal.
- Add-ons as line items (or Decorator).
- One-way rentals update the vehicle's branch on return.

**🟠 TL;DR:** Reservations as date intervals, pricing strategy, invoice with line items.

**🟣 Key mappings:**
- Rate plans → Strategy
- Add-ons → Decorator
- Vehicle status → State
- Vehicle creation → Factory

---

### 🔵 Q33: Design Amazon Locker.

**🟢 Polished answer:**

**Flow:** delivery agent requests a locker → system allocates the smallest fitting compartment → generates a pickup code → customer opens with the code → compartment is freed.

**Entities:** `LockerStation`, `Compartment` (size), `Package`, `Assignment`, `CodeGenerator`, `NotificationService`.

**Design points**
- **Best fit:** try the requested size, then larger ones.
- Free compartments in one set per size.
- Pickup code must be unpredictable (secure random), expiring, and rate-limited.
- Expired packages move to a return flow.
- Do not release the compartment until the door closes after pickup.

**Concurrency:** allocation must be atomic so two packages never get one compartment.

**🟠 TL;DR:** Size-wise free pools, best-fit allocation, expiring one-time code.

**🟣 Key mappings:**
- Allocation → Strategy
- Compartment status → State
- Code delivery → Observer
- Expiry → scheduled job

---

### 🔵 Q34: Design Inventory and Order Management. How do you avoid overselling?

**🟢 Polished answer:**

**Entities:** `Product`, `SKU`, `Warehouse`, `StockRecord`, `Order`, `Reservation`.

**Model:** `available = onHand - reserved`.

**Flow:** reserve on checkout → confirm on payment (reduce both) → release on cancel or timeout.

```cpp
class Stock {
    int onHand, reserved = 0;
    mutex m;
public:
    explicit Stock(int n) : onHand(n) {}
    bool reserve(int q) {
        lock_guard<mutex> lk(m);
        if (q <= 0 || onHand - reserved < q) return false;
        reserved += q;
        return true;
    }
    bool release(int q) {
        lock_guard<mutex> lk(m);
        if (q <= 0 || q > reserved) return false;
        reserved -= q;
        return true;
    }
    bool confirm(int q) {
        lock_guard<mutex> lk(m);
        if (q <= 0 || q > reserved) return false;
        reserved -= q;
        onHand -= q;
        return true;
    }
};
```

**In a database:** `UPDATE stock SET reserved = reserved + ? WHERE sku = ? AND on_hand - reserved >= ?`.

**Multi-item orders:** all-or-nothing through a transaction, locking SKUs in a fixed order.

**🟠 TL;DR:** Reserve, confirm, release, with atomic condition checks.

**🟣 Key mappings:**
- Low stock → Observer
- Warehouse choice → Strategy
- Order lifecycle → State
- Overselling → atomic reserve

---

### 🔵 Q35: Design a Shopping Cart with a discount / coupon engine.

**🟢 Polished answer:**

**Entities:** `Cart`, `CartItem`, `Product`, `Coupon`, `DiscountRule`, `PriceCalculator`.

```cpp
struct Cart { long long subtotal = 0; int items = 0; };

struct DiscountRule {
    virtual ~DiscountRule() = default;
    virtual long long discount(const Cart& c) const = 0;
};
struct FlatOff : DiscountRule {
    long long min, off;
    FlatOff(long long m, long long o) : min(m), off(o) {}
    long long discount(const Cart& c) const override { return c.subtotal >= min ? off : 0; }
};
struct PercentOff : DiscountRule {
    int pct; long long cap;
    PercentOff(int p, long long c) : pct(p), cap(c) {}
    long long discount(const Cart& c) const override {
        return min(cap, c.subtotal * pct / 100);
    }
};

long long bestPrice(const Cart& c, const vector<unique_ptr<DiscountRule>>& rules) {
    long long best = 0;
    for (auto& r : rules) best = max(best, r->discount(c));
    return max(0LL, c.subtotal - best);
}
```

**Clarify:** can coupons stack? In what order? Percent-then-flat differs from flat-then-percent.

**Also handle:** expiry, usage limits (atomic counter), revalidation at checkout, price snapshot.

**🟠 TL;DR:** Each discount is a rule object; a calculator applies a clear stacking policy.

**🟣 Key mappings:**
- Coupon types → Strategy
- Stacking → Decorator / chain
- Eligibility → Specification
- Money → integers

---

### 🔵 Q36: Design a Payment Processing system. What is idempotency?

**🟢 Polished answer:**

**Idempotency:** repeating the same request has the same effect as doing it once. It prevents double charges when a client retries.

**Entities:** `Payment`, `PaymentMethod`, `GatewayAdapter`, `PaymentService`, `LedgerEntry`.

**States:** `CREATED → PROCESSING → SUCCESS / FAILED`, then possibly `REFUNDED`. A timeout means **unknown**, not failed.

**Flow**
1. Client sends an idempotency key.
2. Insert a record with a **unique constraint** on the key.
3. If it exists, return the stored result (reject if the payload differs).
4. Call the gateway outside any DB transaction.
5. Store the outcome; reconcile unknown states through status queries and webhooks.

**Design points**
- Each gateway has an Adapter behind a common interface.
- Routing Strategy picks a gateway.
- Webhooks must be verified and idempotent.
- Keep an append-only, double-entry ledger.
- Never store raw card data; use tokens.

**🟠 TL;DR:** Unique idempotency key, explicit state machine, reconciliation.

**🟣 Key mappings:**
- Gateways → Adapter
- Method choice → Strategy / Factory
- Status → State
- Retries → idempotency key

---

### 🔵 Q37: Design a Job / Task Scheduler (delayed and recurring jobs).

**🟢 Polished answer:**

**Core:** a min-heap ordered by next run time, and a worker that sleeps until the earliest job is due or a new job arrives.

```cpp
class Scheduler {
    using Clock = chrono::steady_clock;
    struct Job {
        Clock::time_point at;
        function<void()> fn;
        bool operator>(const Job& o) const { return at > o.at; }
    };
    priority_queue<Job, vector<Job>, greater<Job>> pq;
    mutex m;
    condition_variable cv;
    bool stop = false;
    thread worker;

    void run() {
        unique_lock<mutex> lk(m);
        while (!stop) {
            if (pq.empty()) { cv.wait(lk); continue; }
            auto due = pq.top().at;
            if (Clock::now() < due) { cv.wait_until(lk, due); continue; }
            auto fn = pq.top().fn;
            pq.pop();
            lk.unlock();
            fn();
            lk.lock();
        }
    }
public:
    Scheduler() : worker([this] { run(); }) {}
    void schedule(chrono::milliseconds delay, function<void()> fn) {
        { lock_guard<mutex> lk(m); pq.push({Clock::now() + delay, move(fn)}); }
        cv.notify_one();
    }
    ~Scheduler() {
        { lock_guard<mutex> lk(m); stop = true; }
        cv.notify_one();
        worker.join();
    }
};
```

**Extensions:** hand jobs to a thread pool, reschedule recurring jobs, cancel by ID, persist jobs, retry with backoff.

**🟠 TL;DR:** Min-heap by time plus condition variable `wait_until`.

**🟣 Key mappings:**
- Next job → priority queue
- Sleep and wake → condition variable
- Job → Command
- Schedule type → Strategy

---

### 🔵 Q38: Design a File System (in memory).

**🟢 Polished answer:**

Use the **Composite** pattern: files and directories share a base type.

```cpp
struct Entry {
    string name;
    explicit Entry(string n) : name(move(n)) {}
    virtual ~Entry() = default;
    virtual size_t size() const = 0;
};
struct File : Entry {
    string content;
    using Entry::Entry;
    size_t size() const override { return content.size(); }
};
struct Directory : Entry {
    map<string, unique_ptr<Entry>> children;
    using Entry::Entry;
    size_t size() const override {
        size_t s = 0;
        for (auto& [n, c] : children) s += c->size();
        return s;
    }
    bool add(unique_ptr<Entry> e) {
        string key = e->name;
        return children.emplace(key, move(e)).second;
    }
};
```

**Operations:** `mkdir`, `ls`, `create`, `read`, `write`, `delete`, `move`, `find`.

**Edge cases:** duplicate names, moving a folder into its own subtree, permissions, symlink cycles.

**`find` filters:** combine criteria (name, size, extension) with the Specification pattern.

**🟠 TL;DR:** Tree of entries with Composite; ordered map for listing.

**🟣 Key mappings:**
- File / folder → Composite
- Search filters → Specification
- Operations over tree → Visitor
- Permissions → Proxy

---

### 🔵 Q39: Design a Text Editor with undo and redo.

**🟢 Polished answer:**

Use **Command** with two stacks.

```cpp
struct Edit {
    size_t pos;
    string removed, inserted;
};

class Editor {
    string text;
    vector<Edit> undoStack, redoStack;
public:
    void replace(size_t pos, size_t len, const string& s) {
        pos = min(pos, text.size());
        Edit e{pos, text.substr(pos, len), s};
        text.replace(pos, e.removed.size(), s);
        undoStack.push_back(e);
        redoStack.clear();               // new edit kills redo history
    }
    bool undo() {
        if (undoStack.empty()) return false;
        Edit e = undoStack.back(); undoStack.pop_back();
        text.replace(e.pos, e.inserted.size(), e.removed);
        redoStack.push_back(e);
        return true;
    }
    bool redo() {
        if (redoStack.empty()) return false;
        Edit e = redoStack.back(); redoStack.pop_back();
        text.replace(e.pos, e.removed.size(), e.inserted);
        undoStack.push_back(e);
        return true;
    }
    const string& value() const { return text; }
};
```

**Command vs Memento:** commands store the change (small); mementos store a snapshot (simple but heavy).

**Large documents:** use a gap buffer, rope or piece table instead of `string`.

**🟠 TL;DR:** Store reversible edits in undo and redo stacks.

**🟣 Key mappings:**
- Edit operation → Command
- Snapshot → Memento
- Character formatting → Flyweight
- Efficient editing → rope / gap buffer

---

### 🔵 Q40: Design Stack Overflow.

**🟢 Polished answer:**

**Use cases:** post question/answer, comment, vote, tag, accept answer, search, earn reputation and badges.

**Entities:** `User`, `Post` (base), `Question`, `Answer`, `Comment`, `Vote`, `Tag`, `Badge`.

**Design points**
- `Question` and `Answer` share body, author and votes.
- Store votes keyed by `(userId, postId)` to enforce one vote and allow changes.
- Only the question author can accept an answer.
- Reputation rules react to events (`Upvoted`, `Accepted`).
- Permissions depend on reputation thresholds.

**Search:** inverted index on tags and words.

**Concurrency:** update score counters atomically; the vote table is the source of truth.

**🟠 TL;DR:** Post hierarchy, unique vote records, event-driven reputation.

**🟣 Key mappings:**
- Reputation and badges → Observer
- Scoring rules → Strategy
- Votable / commentable → small interfaces
- Tag search → inverted index

---

### 🔵 Q41: Design a Digital Wallet.

**🟢 Polished answer:**

**Use cases:** add money, pay, transfer, view history.

**Entities:** `User`, `Wallet`, `Transaction`, `LedgerEntry`, `PaymentSource`.

**Rules**
- Money as integers.
- Balance never goes negative.
- A transfer is **atomic**: debit and credit both happen or neither.
- Ledger is append-only; corrections are new reversal entries.
- Every request has an idempotency key.

**Concurrency:** lock both wallets with `scoped_lock` (or lock DB rows in order of wallet ID) to avoid deadlock. Reject self-transfer.

**Audit:** the sum of ledger entries for a wallet must equal its cached balance.

**🟠 TL;DR:** Atomic transfer, immutable ledger, idempotency.

**🟣 Key mappings:**
- Funding sources → Strategy
- History → ledger
- Two wallets → ordered locking
- Retries → idempotency key

---

### 🔵 Q42: Design a Chat application (WhatsApp LLD).

**🟢 Polished answer:**

**Entities:** `User`, `Conversation` (direct or group), `Message`, `Membership`, `Connection`, `MessageRepository`.

**Flow:** send → validate membership → persist → assign sequence number → deliver to online members → queue for offline ones.

**Design points**
- Order by a **server sequence per conversation**, not client clocks.
- Client message ID prevents duplicates on retry.
- Status: `SENT → DELIVERED → READ`; for groups, track per member (last delivered and last read sequence).
- `ChatMediator` or `MessageRouter` avoids users referencing each other directly.

**Extensions:** media (store URL), typing indicator, end-to-end encryption.

**🟠 TL;DR:** Persist first, order per conversation, track receipts per member.

**🟣 Key mappings:**
- Routing → Mediator
- Delivery events → Observer
- Message types → Factory
- Receipts → State

---

### 🔵 Q43: Design a Traffic Signal control system.

**🟢 Polished answer:**

**Entities:** `Intersection`, `SignalGroup`, `Phase`, `Controller`, `Timer`, `Sensor`.

**Safety invariant:** conflicting directions are never green together. Model **phases** (sets of compatible greens) rather than independent lights.

**Cycle:** `GREEN → YELLOW → ALL_RED → next phase GREEN`.

**Design points**
- `TimingStrategy`: fixed, or adaptive using sensor counts.
- Emergency vehicle override goes through yellow and all-red safely.
- On failure, fall back to flashing red.
- Inject a clock for testability.

**🟠 TL;DR:** Phase-based state machine with a safety invariant and pluggable timing.

**🟣 Key mappings:**
- Light colour → State
- Timing → Strategy
- Sensors → Observer
- Emergency → Command / priority

---

### 🔵 Q44: Design an Object / Connection Pool.

**🟢 Polished answer:**

**Why:** connections are expensive to create and limited in number.

**API:** `acquire(timeout)` returns a handle that **returns itself automatically** (RAII).

```cpp
struct Connection { int id; };

class Pool {
    vector<unique_ptr<Connection>> idle;
    mutex m;
    condition_variable cv;
public:
    explicit Pool(int n) {
        for (int i = 0; i < n; ++i) idle.push_back(make_unique<Connection>(Connection{i}));
    }
    auto acquire(chrono::milliseconds timeout) {
        auto giveBack = [this](Connection* c) {
            { lock_guard<mutex> lk(m); idle.emplace_back(c); }
            cv.notify_one();
        };
        using Handle = unique_ptr<Connection, decltype(giveBack)>;
        unique_lock<mutex> lk(m);
        if (!cv.wait_for(lk, timeout, [&] { return !idle.empty(); }))
            return Handle(nullptr, giveBack);
        Connection* c = idle.back().release();
        idle.pop_back();
        return Handle(c, giveBack);
    }
};
```

**Lifetime rule:** the pool must outlive all handles.

**Extensions:** min/max size, health check, idle eviction, leak detection.

**🟠 TL;DR:** Bounded reusable objects, wait with timeout, auto-return through RAII.

**🟣 Key mappings:**
- Reuse → Object Pool
- Return → custom deleter
- Exhaustion → timeout
- Coordination → condition variable

---

### 🔵 Q45: Design a Circuit Breaker.

**🟢 Polished answer:**

Stops repeated calls to a failing dependency.

**States**
- **CLOSED:** calls pass; count failures.
- **OPEN:** fail fast until a cooldown expires.
- **HALF_OPEN:** allow a trial call; success closes, failure reopens.

```cpp
class CircuitBreaker {
    using Clock = chrono::steady_clock;
    enum class S { CLOSED, OPEN, HALF_OPEN };
    S state = S::CLOSED;
    int failures = 0, threshold;
    chrono::milliseconds cooldown;
    Clock::time_point openedAt{};
    mutex m;
public:
    CircuitBreaker(int t, chrono::milliseconds c) : threshold(t), cooldown(c) {}

    bool allowRequest() {
        lock_guard<mutex> lk(m);
        if (state == S::CLOSED) return true;
        if (state == S::OPEN && Clock::now() - openedAt >= cooldown) {
            state = S::HALF_OPEN;
            return true;                 // exactly one trial
        }
        return false;
    }
    void onSuccess() {
        lock_guard<mutex> lk(m);
        failures = 0;
        state = S::CLOSED;
    }
    void onFailure() {
        lock_guard<mutex> lk(m);
        if (state == S::HALF_OPEN || ++failures >= threshold) {
            state = S::OPEN;
            openedAt = Clock::now();
        }
    }
};
```

**Production notes:** use failure *rate* over a window; guard the half-open probe with a timeout; late results from old calls need handling.

**🟠 TL;DR:** Closed, open, half-open state machine that fails fast.

**🟣 Key mappings:**
- Behaviour → State
- Wrapping calls → Proxy / Decorator
- Recovery → cooldown + probe
- Pairs with → retry, timeout, fallback

---

### 🔵 Q46: Explain virtual functions, vtable, virtual destructor, object slicing and the diamond problem.

**🟢 Polished answer:**

- **vtable:** typical compilers keep a table of virtual function pointers per class; each object holds a hidden pointer to it. A virtual call is an indirect call. (This is an implementation detail, not required by the standard.)
- **Virtual destructor:** deleting a derived object through a base pointer without one is **undefined behaviour**.
- **`override`:** catches signature mistakes at compile time. **`final`:** prevents further overriding.
- **Object slicing:** copying a derived object into a base *value* drops the derived part. Pass by reference or pointer.
- **In constructors and destructors**, virtual calls do not dispatch to more-derived classes.
- **Diamond problem:** `D` inherits `B` and `C`, both inheriting `A`, giving two copies of `A`. Virtual inheritance keeps one.

```cpp
struct A { int x = 0; virtual ~A() = default; };
struct B : virtual A {};
struct C : virtual A {};
struct D : B, C {};      // exactly one A, so d.x is unambiguous
```

**🟠 TL;DR:** Use virtual destructors in polymorphic bases, avoid slicing, use virtual inheritance for diamonds.

**🟣 Key mappings:**
- Runtime dispatch → vtable
- Base pointer delete → virtual destructor
- Copy by value → slicing
- Shared grand-base → virtual inheritance

---

### 🔵 Q47: Explain RAII, smart pointers, move semantics and the Rule of 0/3/5.

**🟢 Polished answer:**

**RAII:** tie a resource to an object's lifetime; the destructor releases it, even when exceptions unwind the stack.

| Pointer | Ownership | Use |
|---|---|---|
| `unique_ptr` | Sole | Default choice |
| `shared_ptr` | Shared, reference counted | Genuinely shared lifetime |
| `weak_ptr` | Non-owning observer | Break cycles, caches, observers |

**Rules**
- **Rule of 3:** if you write a destructor, copy constructor or copy assignment, you likely need all three.
- **Rule of 5:** add move constructor and move assignment.
- **Rule of 0:** use standard members so you write none. Preferred.

**Move semantics:** transfers resources instead of copying. `std::move` only casts to an rvalue; the move constructor does the work. Mark moves `noexcept` so `vector` uses them on reallocation.

**Thread safety:** `shared_ptr` reference counting is thread-safe; the pointed object is not.

**🟠 TL;DR:** Destructors free resources; prefer `unique_ptr` and Rule of 0.

**🟣 Key mappings:**
- Lock → `lock_guard`
- Heap object → `unique_ptr`
- Cycle → `weak_ptr`
- Raw pointer → non-owning only

---

### 🔵 Q48: What are Dependency Injection and Inversion of Control?

**🟢 Polished answer:**

- **IoC:** the framework or caller controls wiring and flow, not the class itself.
- **DI:** a technique for IoC where dependencies are **passed in**.
- **DIP** (the SOLID principle) is about depending on abstractions; DI is how you supply them.

```cpp
struct Clock {
    virtual ~Clock() = default;
    virtual long now() const = 0;
};
struct FakeClock : Clock {
    long t = 0;
    long now() const override { return t; }
};
class Session {
    const Clock& clock;
    long expiry;
public:
    Session(const Clock& c, long ttl) : clock(c), expiry(c.now() + ttl) {}
    bool expired() const { return clock.now() >= expiry; }
};
```

**Types:** constructor (preferred), setter, method injection.

**Benefits:** testability, swappable implementations, visible dependencies.

**🟠 TL;DR:** Do not `new` your collaborators inside the class; receive them.

**🟣 Key mappings:**
- Constructor parameter → required dependency
- Setter → optional dependency
- Fake / mock → testing
- Composition root → `main`

---

### 🔵 Q49: Explain DRY, KISS, YAGNI, Law of Demeter, coupling and cohesion.

**🟢 Polished answer:**

| Principle | Meaning |
|---|---|
| DRY | One authoritative place for each piece of knowledge |
| KISS | Choose the simplest design that works |
| YAGNI | Do not build features you do not need yet |
| Law of Demeter | Talk to immediate collaborators, not strangers |
| High cohesion | A class's members belong together |
| Low coupling | Changes in one class rarely force changes in others |

**Demeter example:** replace `order.getCustomer().getWallet().deduct(x)` with `order.charge(x)`.

**DRY caution:** two similar-looking pieces that change for different reasons should stay separate.

**Tension:** Open/Closed invites abstraction; YAGNI resists it. Abstract where the interviewer signals change.

**🟠 TL;DR:** Keep it simple, do not duplicate knowledge, aim for high cohesion and low coupling.

**🟣 Key mappings:**
- Copy-paste → DRY
- Over-engineering → KISS / YAGNI
- Long call chains → Demeter
- God class → low cohesion

---

### 🔵 Q50: What code smells and anti-patterns should you avoid, and how do you refactor them?

**🟢 Polished answer:**

| Smell | Fix |
|---|---|
| God class | Extract classes by responsibility |
| Long method | Extract method |
| Type `switch` repeated everywhere | Polymorphism / Strategy |
| Long parameter list | Parameter object / Builder |
| Primitive obsession | Value types (`Money`, `Email`) |
| Feature envy | Move the method next to its data |
| Shotgun surgery | Gather scattered logic into one place |
| Singleton abuse | Dependency injection |
| Magic numbers | Named constants / `enum` |
| Deep inheritance | Composition |

**Safe refactoring:** write tests, change in small steps, keep behaviour unchanged, run tests after each step.

**🟠 TL;DR:** Spot the smell, apply the smallest refactoring, protect it with tests.

**🟣 Key mappings:**
- Big class → SRP
- Big switch → OCP
- Many params → Builder
- Global state → DI

---

# 🟢 TOP 100: Breadth and Depth (Q51 to Q100)

---

### 🔵 Q51: Design a Music Streaming service (Spotify LLD).

**🟢 Polished answer:**

**Entities:** `Song`, `Artist`, `Album`, `Playlist`, `User`, `Player`, `PlayQueue`.

**Player states:** `STOPPED`, `PLAYING`, `PAUSED`.

**Play order** is a Strategy: sequential, shuffle, repeat. Shuffle a copy of the queue so the playlist stays unchanged.

**Extensions:** search index, subscription limits (ads for free users through a Proxy), recommendations.

**🟠 TL;DR:** Player state machine, playlist model, pluggable play order.

**🟣 Key mappings:**
- Play / pause → State
- Shuffle / repeat → Strategy
- Next / previous → Iterator
- Free vs premium → Proxy

---

### 🔵 Q52: Design a Social Media feed (Twitter LLD).

**🟢 Polished answer:**

**API:** `post`, `follow`, `unfollow`, `getFeed(k)`.

**Model:** user → set of followees; user → tweets with increasing timestamps.

**Feed generation**
- **Pull (fan-out on read):** merge followees' recent tweets with a heap, O(F + k log F) for F followees.
- **Push (fan-out on write):** precompute feeds; fast reads, costly for celebrities.
- **Hybrid:** push for normal users, pull for celebrities.

Rank through a `FeedRankingStrategy` (chronological or scored).

**🟠 TL;DR:** Follow graph plus k-way merge; choose push, pull or hybrid.

**🟣 Key mappings:**
- Top k → heap
- Ranking → Strategy
- New post → Observer
- Followees → hash set

---

### 🔵 Q53: Design LinkedIn-style connections.

**🟢 Polished answer:**

**Entities:** `User`, `Profile`, `ConnectionRequest`, `Graph`, `Post`, `Job`.

**Request states:** `PENDING → ACCEPTED / REJECTED / WITHDRAWN`.

**Graph:** adjacency sets, undirected for connections and directed for follows.

**Degree of connection:** BFS up to depth 3, or bidirectional BFS for speed. Mutual connections = set intersection (iterate the smaller set).

**Care:** prevent duplicate requests (key on the unordered user pair), respect blocking and privacy.

**🟠 TL;DR:** Request state machine over an adjacency-set graph.

**🟣 Key mappings:**
- Degrees → BFS
- Mutuals → set intersection
- Request → State
- Alerts → Observer

---

### 🔵 Q54: Design an Airline Reservation system.

**🟢 Polished answer:**

**Entities:** `Flight` (route and number), `FlightInstance` (specific date), `Aircraft`, `Seat`, `FlightSeat`, `Passenger`, `Booking` (PNR), `Ticket`.

**Flow:** search → select fare and seat → hold → pay → issue ticket.

**Points**
- Separate `Flight` from `FlightInstance`, and `Seat` from `FlightSeat`.
- One booking can hold many passengers and segments.
- Fare classes and dynamic pricing through Strategy.
- Cancellation, refunds, waitlist.

**🟠 TL;DR:** Like BookMyShow, plus multiple segments and passengers.

**🟣 Key mappings:**
- Seat hold → TTL lock
- Fare → Strategy
- Booking status → State
- Delays → Observer

---

### 🔵 Q55: Design a Stock Exchange order matching engine.

**🟢 Polished answer:**

**Rule:** price-time priority. Best price first, then earliest order.

```cpp
struct Order { int id; long price; int qty; };

class OrderBook {
    map<long, deque<Order>, greater<long>> bids;   // highest first
    map<long, deque<Order>> asks;                  // lowest first
public:
    void buy(Order o) {
        while (o.qty > 0 && !asks.empty() && asks.begin()->first <= o.price) {
            auto& level = asks.begin()->second;
            Order& s = level.front();
            int traded = min(o.qty, s.qty);
            o.qty -= traded;
            s.qty -= traded;
            if (s.qty == 0) level.pop_front();
            if (level.empty()) asks.erase(asks.begin());
        }
        if (o.qty > 0) bids[o.price].push_back(o);
    }
};
```

`sell` mirrors `buy`. For O(1) cancel, use a `list` per price level and map order ID → iterator. Process each symbol on a single thread to avoid locks.

**🟠 TL;DR:** Two sorted maps of FIFO queues.

**🟣 Key mappings:**
- Best price → ordered map
- Time priority → FIFO
- Order types → Strategy
- Trade events → Observer

---

### 🔵 Q56: Design an Online Auction system.

**🟢 Polished answer:**

**Entities:** `Auction`, `Item`, `Bidder`, `Bid`.

**States:** `SCHEDULED → OPEN → CLOSED → SETTLED`.

**Rules**
- A bid must beat the current highest by a minimum increment; check and update under one lock.
- Use server time.
- Anti-sniping: extend the end time on late bids.
- Ties go to the earlier bid.

Auction types (English, Dutch, sealed bid) are strategies. Outbid users are notified.

**🟠 TL;DR:** Atomic bid validation and a timed state machine.

**🟣 Key mappings:**
- Auction type → Strategy
- Outbid alert → Observer
- Lifecycle → State
- Close time → scheduler

---

### 🔵 Q57: Design Cricinfo / Cricbuzz.

**🟢 Polished answer:**

**Entities:** `Match`, `Team`, `Player`, `Innings`, `Over`, `Ball`, `Scoreboard`, `Commentary`.

**Key idea:** every ball is an **event**. Scorecards, player stats and commentary are derived subscribers.

**Care:** wides and no-balls add runs but do not count as legal deliveries; strike rotation; corrections replay events.

Formats (T20, ODI, Test) are configuration or a `MatchRules` strategy.

**🟠 TL;DR:** Ball events drive observers that update views.

**🟣 Key mappings:**
- Live updates → Observer
- Format rules → Strategy
- Ball log → event sourcing
- Match status → State

---

### 🔵 Q58: Design a Coffee Machine.

**🟢 Polished answer:**

**Entities:** `CoffeeMachine`, `Recipe`, `IngredientStore`, `Outlet`.

**Key idea:** recipes are **data** (ingredient → quantity), so a new drink needs no new class.

**Concurrency:** multiple outlets share ingredients. Check all ingredients and deduct them atomically under one lock.

**Extensions:** add-ons, low-ingredient alerts, refill.

**🟠 TL;DR:** Data-driven recipes and atomic all-or-nothing deduction.

**🟣 Key mappings:**
- Drinks → Factory / data map
- Add-ons → Decorator
- Low stock → Observer
- Parallel outlets → mutex

---

### 🔵 Q59: Design a Restaurant Management system.

**🟢 Polished answer:**

**Entities:** `Table`, `Reservation`, `Menu`, `Order`, `OrderItem`, `Waiter`, `Chef`, `Bill`.

**Flow:** reserve or walk in → order → kitchen queue → serve → bill → free table.

**Points:** table allocation strategy (smallest fit), item-level status, price snapshot, split bill, taxes and tips as bill components.

**🟠 TL;DR:** Table allocation plus order-to-kitchen workflow.

**🟣 Key mappings:**
- Kitchen ticket → Command + queue
- Ready alert → Observer
- Item status → State
- Bill extras → Decorator

---

### 🔵 Q60: How do you design REST APIs for an LLD problem?

**🟢 Polished answer:**

- Nouns in paths: `POST /bookings`, `GET /bookings/{id}`, `DELETE /bookings/{id}`.
- **GET, PUT, DELETE** are idempotent by definition; **POST** is not, so accept an `Idempotency-Key`.
- Status codes: 201 created, 400 bad input, 401 unauthenticated, 403 forbidden, 404 missing, 409 conflict, 429 rate limited.
- Cursor pagination for large or changing lists.
- Consistent error body with code and message.
- Version the API and keep DTOs separate from domain objects.

**🟠 TL;DR:** Resource-oriented, correct verbs and codes, idempotent writes.

**🟣 Key mappings:**
- Seat taken → 409
- Retry safety → idempotency key
- Long lists → cursor
- Layering → controller, service, repository

---

### 🔵 Q61: How do you design a database schema in an LLD round?

**🟢 Polished answer:**

1. Turn entities into tables with primary keys.
2. One-to-many: foreign key on the many side. Many-to-many: junction table.
3. Normalise to 3NF first; denormalise only for a measured read need.
4. Add constraints (`UNIQUE`, `CHECK`, `NOT NULL`) to protect invariants.
5. Index according to queries; composite index column order matters.

**Example:** a unique constraint on `(show_id, seat_id)` in booked seats blocks double booking.

**🟠 TL;DR:** Model relations, enforce invariants in the DB, index for queries.

**🟣 Key mappings:**
- Many-to-many → junction table
- Invariant → constraint
- Slow filter → index
- Persistence code → Repository pattern

---

### 🔵 Q62: Optimistic vs pessimistic locking?

**🟢 Polished answer:**

- **Pessimistic:** lock first (`SELECT ... FOR UPDATE`). Best under high contention.
- **Optimistic:** no lock while reading; check a version on write and retry on failure. Best when conflicts are rare.

```sql
UPDATE account SET balance = ?, version = version + 1
WHERE id = ? AND version = ?;
```

Zero rows updated means someone else won. Re-read and retry with a limit.

**🟠 TL;DR:** Pessimistic blocks; optimistic detects and retries.

**🟣 Key mappings:**
- Hot seat sale → pessimistic / atomic update
- Profile edit → optimistic
- In memory → mutex vs CAS
- Deadlock risk → pessimistic

---

### 🔵 Q63: Design a URL Shortener (LLD).

**🟢 Polished answer:**

**Components:** `UrlService`, `IdGenerator`, `Encoder`, `UrlRepository`.

```cpp
string base62(unsigned long long id) {
    static const char* a =
        "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz";
    string s;
    do { s += a[id % 62]; id /= 62; } while (id);
    reverse(s.begin(), s.end());
    return s;
}
```

**Options:** counter (no collisions but guessable), random or hash (needs a collision check).

**Extras:** custom alias with a unique constraint, expiry, click analytics (async). 301 is cacheable; 302 lets you count more visits.

**🟠 TL;DR:** Unique ID → Base62 → stored mapping.

**🟣 Key mappings:**
- ID strategy → Strategy
- Storage → Repository
- Hot links → LRU cache
- Analytics → Observer / queue

---

### 🔵 Q64: Design Search Autocomplete.

**🟢 Polished answer:**

Use a **Trie**. Each node may cache its top k suggestions for fast reads.

```cpp
struct Trie {
    struct Node {
        map<char, unique_ptr<Node>> next;
        bool isWord = false;
    } root;

    void insert(const string& w) {
        Node* n = &root;
        for (char c : w) {
            auto& child = n->next[c];
            if (!child) child = make_unique<Node>();
            n = child.get();
        }
        n->isWord = true;
    }
    void collect(const Node* n, string& cur, vector<string>& out, size_t k) const {
        if (out.size() == k) return;
        if (n->isWord) out.push_back(cur);
        for (auto& [c, ch] : n->next) {
            cur.push_back(c);
            collect(ch.get(), cur, out, k);
            cur.pop_back();
        }
    }
    vector<string> suggest(const string& prefix, size_t k) const {
        const Node* n = &root;
        for (char c : prefix) {
            auto it = n->next.find(c);
            if (it == n->next.end()) return {};
            n = it->second.get();
        }
        vector<string> out;
        string cur = prefix;
        collect(n, cur, out, k);
        return out;
    }
};
```

The code returns lexicographic order; rank by frequency through cached top-k lists.

**🟠 TL;DR:** Trie with cached top suggestions.

**🟣 Key mappings:**
- Prefix lookup → Trie
- Ranking → Strategy / heap
- Updates → batch job
- Repeat queries → cache

---

### 🔵 Q65: Design a Bloom Filter.

**🟢 Polished answer:**

A bit array with k hash functions. It can return **false positives** but no false negatives for inserted items.

```cpp
class BloomFilter {
    vector<bool> bits;
    int k;
    size_t index(const string& s, int i) const {
        size_t h1 = hash<string>{}(s);
        size_t h2 = hash<string>{}(s + "#") | 1;
        return (h1 + i * h2) % bits.size();
    }
public:
    BloomFilter(size_t m, int hashes) : bits(m), k(hashes) {}
    void add(const string& s) { for (int i = 0; i < k; ++i) bits[index(s, i)] = true; }
    bool mightContain(const string& s) const {
        for (int i = 0; i < k; ++i)
            if (!bits[index(s, i)]) return false;
        return true;
    }
};
```

**Optimal k** ≈ (m / n) × ln 2, for m bits and n items. Plain filters do not support deletion; counting filters do.

**🟠 TL;DR:** Compact "definitely not / maybe" membership test.

**🟣 Key mappings:**
- Avoid disk reads → Bloom filter
- Deletion → counting variant
- Error rate → m, n, k

---

### 🔵 Q66: Implement Consistent Hashing.

**🟢 Polished answer:**

Place nodes on a hash ring; a key goes to the first node clockwise. Adding or removing a node moves only a fraction of keys. **Virtual nodes** balance load.

```cpp
class HashRing {
    map<size_t, string> ring;
    int vnodes;
public:
    explicit HashRing(int v) : vnodes(v) {}
    void add(const string& n) {
        for (int i = 0; i < vnodes; ++i) ring[hash<string>{}(n + "#" + to_string(i))] = n;
    }
    void remove(const string& n) {
        for (int i = 0; i < vnodes; ++i) ring.erase(hash<string>{}(n + "#" + to_string(i)));
    }
    optional<string> get(const string& key) const {
        if (ring.empty()) return nullopt;
        auto it = ring.lower_bound(hash<string>{}(key));
        if (it == ring.end()) it = ring.begin();
        return it->second;
    }
};
```

Across processes, use a stable hash function rather than `std::hash`, and handle collisions.

**🟠 TL;DR:** Sorted ring plus `lower_bound` with wrap-around.

**🟣 Key mappings:**
- Ring → ordered map
- Balance → virtual nodes
- Used in → caches, sharding

---

### 🔵 Q67: Design your own HashMap.

**🟢 Polished answer:**

Array of buckets with **separate chaining**; rehash when the load factor exceeds a threshold.

```cpp
class HashMap {
    vector<list<pair<int, int>>> b{8};
    size_t n = 0;
    size_t idx(int k) const { return hash<int>{}(k) % b.size(); }
    void rehash() {
        auto old = move(b);
        b.assign(old.size() * 2, {});
        for (auto& l : old)
            for (auto& kv : l) b[idx(kv.first)].push_back(kv);
    }
public:
    void put(int k, int v) {
        for (auto& kv : b[idx(k)]) if (kv.first == k) { kv.second = v; return; }
        b[idx(k)].push_back({k, v});
        if (++n > b.size() * 3 / 4) rehash();
    }
    optional<int> get(int k) const {
        for (auto& kv : b[idx(k)]) if (kv.first == k) return kv.second;
        return nullopt;
    }
    bool erase(int k) {
        auto& l = b[idx(k)];
        for (auto it = l.begin(); it != l.end(); ++it)
            if (it->first == k) { l.erase(it); --n; return true; }
        return false;
    }
};
```

**Average** O(1), worst O(n). Alternative: open addressing (better cache locality, needs tombstones). Concurrency: lock striping.

**🟠 TL;DR:** Buckets, chaining, resize on load factor.

**🟣 Key mappings:**
- Collision → chaining / probing
- Growth → rehash
- Threads → lock stripes

---

### 🔵 Q68: Implement a dynamic array (like `vector`).

**🟢 Polished answer:**

Keep `data`, `size`, `capacity`; double capacity when full, giving amortised O(1) `push_back`.

```cpp
template <typename T>
class Vec {
    unique_ptr<T[]> data;
    size_t n = 0, cap = 0;
public:
    void push_back(T v) {
        if (n == cap) {
            size_t nc = cap ? cap * 2 : 1;
            auto bigger = make_unique<T[]>(nc);
            for (size_t i = 0; i < n; ++i) bigger[i] = move(data[i]);
            data = move(bigger);
            cap = nc;
        }
        data[n++] = move(v);
    }
    T& at(size_t i) {
        if (i >= n) throw out_of_range("index");
        return data[i];
    }
    size_t size() const { return n; }
};
```

This version needs default-constructible `T`. The real `vector` uses raw storage with placement new and gives stronger exception guarantees. Reallocation invalidates references and iterators.

**🟠 TL;DR:** Geometric growth gives amortised constant append.

**🟣 Key mappings:**
- Growth → doubling
- Ownership → `unique_ptr<T[]>`
- Bounds → `at`

---

### 🔵 Q69: Implement a simplified `shared_ptr`.

**🟢 Polished answer:**

Object pointer plus a heap-allocated atomic counter shared by all copies.

```cpp
template <typename T>
class SharedPtr {
    T* ptr = nullptr;
    atomic<long>* count = nullptr;
    void release() {
        if (count && count->fetch_sub(1) == 1) { delete ptr; delete count; }
    }
public:
    SharedPtr() = default;
    explicit SharedPtr(T* p) : ptr(p), count(p ? new atomic<long>(1) : nullptr) {}
    SharedPtr(const SharedPtr& o) : ptr(o.ptr), count(o.count) { if (count) ++*count; }
    SharedPtr(SharedPtr&& o) noexcept : ptr(o.ptr), count(o.count) {
        o.ptr = nullptr; o.count = nullptr;
    }
    SharedPtr& operator=(SharedPtr o) noexcept {   // copy-and-swap
        swap(ptr, o.ptr);
        swap(count, o.count);
        return *this;
    }
    ~SharedPtr() { release(); }
    T* operator->() const { return ptr; }
    T& operator*() const { return *ptr; }
};
```

**Missing from the real one:** weak count, custom deleter, `make_shared`, and safety if `new` of the counter throws.

**🟠 TL;DR:** Atomic reference count; last owner deletes.

**🟣 Key mappings:**
- Self-assignment → copy-and-swap
- Thread-safe count → `atomic`
- Cycles → need `weak_ptr`

---

### 🔵 Q70: Design a Memory Pool allocator.

**🟢 Polished answer:**

Pre-allocate fixed-size blocks and keep a **free list**. Allocation and release are O(1) with no external fragmentation inside the pool.

```cpp
class MemoryPool {
    union Block { Block* next; alignas(max_align_t) unsigned char data[64]; };
    vector<Block> blocks;
    Block* head = nullptr;
public:
    explicit MemoryPool(size_t n) : blocks(n) {
        for (auto& b : blocks) { b.next = head; head = &b; }
    }
    void* allocate() {
        if (!head) return nullptr;
        Block* b = head;
        head = b->next;
        return b->data;
    }
    void deallocate(void* p) {
        if (!p) return;
        Block* b = reinterpret_cast<Block*>(p);
        b->next = head;
        head = b;
    }
};
```

Caller must avoid double free and foreign pointers. For threads, use a lock or per-thread pools.

**🟠 TL;DR:** Fixed blocks chained in a free list.

**🟣 Key mappings:**
- Frequent small objects → pool
- O(1) → free list head
- Contention → thread-local pools

---

### 🔵 Q71: Implement a Read-Write lock.

**🟢 Polished answer:**

Many readers or one writer. Block new readers while a writer waits, to avoid writer starvation.

```cpp
class RWLock {
    mutex m;
    condition_variable cv;
    int readers = 0, waitingWriters = 0;
    bool writing = false;
public:
    void lockRead() {
        unique_lock<mutex> lk(m);
        cv.wait(lk, [&] { return !writing && waitingWriters == 0; });
        ++readers;
    }
    void unlockRead() {
        lock_guard<mutex> lk(m);
        if (--readers == 0) cv.notify_all();
    }
    void lockWrite() {
        unique_lock<mutex> lk(m);
        ++waitingWriters;
        cv.wait(lk, [&] { return !writing && readers == 0; });
        --waitingWriters;
        writing = true;
    }
    void unlockWrite() {
        lock_guard<mutex> lk(m);
        writing = false;
        cv.notify_all();
    }
};
```

Writer preference can starve readers. In real code, use `std::shared_mutex`.

**🟠 TL;DR:** Count readers, flag the writer, wait on a condition.

**🟣 Key mappings:**
- Read-heavy → shared lock
- Starvation → writer preference
- Standard tool → `shared_mutex`

---

### 🔵 Q72: Implement a Semaphore.

**🟢 Polished answer:**

A counter of permits: `acquire` waits for a permit, `release` returns one.

```cpp
class Semaphore {
    int permits;
    mutex m;
    condition_variable cv;
public:
    explicit Semaphore(int p) : permits(p) {}
    void acquire() {
        unique_lock<mutex> lk(m);
        cv.wait(lk, [&] { return permits > 0; });
        --permits;
    }
    void release() {
        { lock_guard<mutex> lk(m); ++permits; }
        cv.notify_one();
    }
};
```

**Mutex vs semaphore:** a mutex has an owner that must unlock it; a semaphore has no owner and can be released by another thread. C++20 offers `counting_semaphore`.

**🟠 TL;DR:** Limits concurrent access to N.

**🟣 Key mappings:**
- Connection limit → counting semaphore
- Signalling → binary semaphore
- Ownership → mutex

---

### 🔵 Q73: Explain deadlock, livelock, starvation and the Dining Philosophers problem.

**🟢 Polished answer:**

- **Deadlock:** threads wait on each other forever.
- **Livelock:** threads keep reacting but make no progress.
- **Starvation:** a thread never gets the resource.

**Dining Philosophers:** each needs two forks; if all take the left one, deadlock.

**Solutions**
- Pick forks in a global order.
- Allow at most N - 1 philosophers to try.
- Use `scoped_lock`:

```cpp
void eat(mutex& left, mutex& right) {
    scoped_lock lk(left, right);
    // eat
}
```

`scoped_lock` avoids deadlock but does not by itself guarantee fairness.

**🟠 TL;DR:** Break circular wait; separately ensure fairness.

**🟣 Key mappings:**
- Circular wait → lock ordering
- Repeated retries → random backoff
- Unfair access → queue / ageing

---

### 🔵 Q74: Print numbers in order using two threads (odd / even).

**🟢 Polished answer:**

Use a shared counter and wait until it is your turn.

```cpp
void printOddEven(int n) {
    mutex m;
    condition_variable cv;
    int cur = 1;
    auto run = [&](int parity) {
        unique_lock<mutex> lk(m);
        while (true) {
            cv.wait(lk, [&] { return cur > n || cur % 2 == parity; });
            if (cur > n) return;
            cout << cur++ << '\n';
            cv.notify_all();
        }
    };
    thread odd(run, 1), even(run, 0);
    odd.join();
    even.join();
}
```

Generalise to k threads with `(cur - 1) % k == id`.

**🟠 TL;DR:** Turn condition plus condition variable.

**🟣 Key mappings:**
- Ordering → predicate on shared state
- Wake-up → `notify_all`
- Termination → upper-bound check

---

### 🔵 Q75: Explain `future`, `promise` and `async`.

**🟢 Polished answer:**

- **`promise`:** the producer sets a value or exception.
- **`future`:** the consumer waits and retrieves it once.
- **`async`:** runs a function and returns a future.
- **`packaged_task`:** wraps a callable so its result goes to a future.

```cpp
int parallelSum(const vector<int>& v) {
    auto mid = v.begin() + v.size() / 2;
    auto left = async(launch::async, [&] { return accumulate(v.begin(), mid, 0); });
    int right = accumulate(mid, v.end(), 0);
    return left.get() + right;
}
```

Without `launch::async`, execution may be deferred. A future from `async` blocks in its destructor. Use `shared_future` for multiple readers.

**🟠 TL;DR:** A one-time channel for an asynchronous result.

**🟣 Key mappings:**
- Simple task → `async`
- Manual completion → `promise`
- Thread pool → `packaged_task`

---

### 🔵 Q76: Explain Template Method, Iterator, Mediator, Chain of Responsibility and Visitor.

**🟢 Polished answer:**

| Pattern | Idea | Example |
|---|---|---|
| Template Method | Base fixes the steps, subclass fills some | Data parsers |
| Iterator | Traverse without exposing internals | Playlist |
| Mediator | Objects talk through a hub | Chat room |
| Chain of Responsibility | Pass along until handled | Approvals, middleware |
| Visitor | Add operations without changing element classes | Syntax tree, export |

**Trade-off:** Visitor makes new operations easy but new element types hard.

**Template Method vs Strategy:** inheritance versus composition.

**🟠 TL;DR:** Each pattern isolates one kind of variation: steps, traversal, communication, handlers or operations.

**🟣 Key mappings:**
- Fixed skeleton → Template Method
- Traversal → Iterator
- Many-to-many talk → Mediator
- Handler pipeline → Chain
- New operations → Visitor

---

### 🔵 Q77: Explain Flyweight, Bridge, Prototype and Memento.

**🟢 Polished answer:**

- **Flyweight:** share common immutable state to save memory (glyphs in an editor, tree types in a game).
- **Bridge:** separate two dimensions that vary independently (Remote × Device), avoiding class explosion.
- **Prototype:** create objects by cloning (`virtual unique_ptr<Shape> clone() const`).
- **Memento:** capture and restore state without exposing internals (game save).

**🟠 TL;DR:** Share, split, clone, snapshot.

**🟣 Key mappings:**
- Millions of similar objects → Flyweight
- Two independent axes → Bridge
- Costly setup → Prototype
- Undo checkpoint → Memento

---

### 🔵 Q78: Design a Rule Engine / Specification pattern.

**🟢 Polished answer:**

Make each condition a composable object, then combine with AND, OR, NOT.

```cpp
struct User { int age; int orders; };
using Spec = function<bool(const User&)>;

Spec both(Spec a, Spec b)   { return [=](const User& u) { return a(u) && b(u); }; }
Spec either(Spec a, Spec b) { return [=](const User& u) { return a(u) || b(u); }; }
Spec negate_(Spec a)        { return [=](const User& u) { return !a(u); }; }
```

**Engine:** an ordered list of `(Spec, Action, priority)`. Decide between first-match and all-match. Load rules from config to change behaviour without redeploying.

**🟠 TL;DR:** Small predicates combined into business rules.

**🟣 Key mappings:**
- Condition → Specification
- Tree of conditions → Composite
- Action → Command
- Conflicts → priority

---

### 🔵 Q79: Design a Workflow / State Machine engine.

**🟢 Polished answer:**

Represent transitions as **data**: `(state, event) → (nextState, action)`.

```cpp
class StateMachine {
    map<pair<string, string>, string> table;
    string state;
public:
    explicit StateMachine(string s) : state(move(s)) {}
    void add(const string& from, const string& ev, const string& to) {
        table[{from, ev}] = to;
    }
    bool fire(const string& ev) {
        auto it = table.find({state, ev});
        if (it == table.end()) return false;
        state = it->second;
        return true;
    }
    const string& current() const { return state; }
};
```

**Extensions:** guards, entry/exit actions, persistence, audit history, locking per instance.

**🟠 TL;DR:** A transition table is simple and configurable.

**🟣 Key mappings:**
- Few rich behaviours → State pattern
- Many simple transitions → table
- Invalid event → reject

---

### 🔵 Q80: Design a Feature Flag system.

**🟢 Polished answer:**

**Entities:** `Flag`, `Rule` (user, group, region, percentage), `Evaluator`, `ConfigStore`.

**Percentage rollout:** hash `flagName + userId` into 0 to 99 with a stable hash, and enable if below the percentage. The same user gets the same result, and increasing the percentage keeps earlier users enabled.

**Points:** local cache, safe default if the store is down, kill switch, audit log, remove stale flags.

**🟠 TL;DR:** Rules evaluated locally with deterministic bucketing.

**🟣 Key mappings:**
- Targeting → Strategy / Specification
- Updates → Observer
- Rollout → stable hash
- Outage → default value

---

### 🔵 Q81: Design a Metrics / Monitoring library.

**🟢 Polished answer:**

**Types:** `Counter` (only increases), `Gauge` (up and down), `Histogram` (bucketed values for percentiles).

**Components:** `Registry`, `Metric`, `Aggregator`, `Exporter`.

**Performance:** record with atomics or per-thread shards; export in the background. Never block the request path. Limit label cardinality.

**🟠 TL;DR:** Cheap recording, periodic aggregation and export.

**🟣 Key mappings:**
- Export targets → Strategy / Adapter
- Registry → Factory
- Hot counters → `atomic`
- Latency → histogram

---

### 🔵 Q82: How do you handle errors and exceptions in LLD (C++)?

**🟢 Polished answer:**

- **Expected outcomes** (lot full): return `optional` or a result type.
- **Exceptional failures** (broken invariant, I/O failure): throw.
- Throw by value, catch by `const&`.
- Do not let destructors throw.

**Exception safety levels**
1. **No-throw:** never fails.
2. **Strong:** succeeds or leaves state unchanged.
3. **Basic:** no leaks and object stays valid.

```cpp
enum class ParkError { LOT_FULL, DUPLICATE };
using ParkResult = variant<int, ParkError>;   // ticket id or error
```

C++23 adds `std::expected`.

**🟠 TL;DR:** Result types for normal failures, exceptions for the unexpected, RAII for safety.

**🟣 Key mappings:**
- Maybe a value → `optional`
- Value or reason → `variant` / `expected`
- Cleanup → RAII

---

### 🔵 Q83: How do you make a design testable?

**🟢 Polished answer:**

- Inject dependencies (clock, random, database, gateway) behind interfaces.
- Keep business logic separate from I/O.
- Avoid hidden globals.
- Test behaviour and invariants, not private details.

**Test cases to mention:** happy path, boundaries, invalid input, duplicate request, concurrent access.

```cpp
struct Random {
    virtual ~Random() = default;
    virtual int next() = 0;
};
struct FixedRandom : Random {
    int next() override { return 6; }   // deterministic dice
};
```

**Doubles:** stub returns data, fake is a working lightweight version, mock verifies interactions.

**🟠 TL;DR:** Inject the unpredictable and test through public behaviour.

**🟣 Key mappings:**
- Time → fake clock
- Dice → fixed random
- DB → in-memory repository
- Calls → mock

---

### 🔵 Q84: Design a Version Control system (mini Git).

**🟢 Polished answer:**

**Entities:** `Blob` (file content), `Tree` (directory), `Commit` (tree, parents, message), `Branch` (pointer to a commit), `HEAD`.

**Key idea:** content-addressed storage: the object ID is a hash of its content, so identical content is stored once.

**Operations:** add to staging, commit, branch (just a new pointer), checkout, log, merge.

**Merge:** find a common ancestor, then three-way merge; conflicting edits need the user. History is a DAG.

**🟠 TL;DR:** Immutable hashed objects, commit DAG, movable branch pointers.

**🟣 Key mappings:**
- Folder tree → Composite
- Snapshot → Memento
- History → DAG
- Merge method → Strategy

---

### 🔵 Q85: Design a Spreadsheet with formulas.

**🟢 Polished answer:**

**Entities:** `Sheet`, `Cell` (raw input, cached value), `Formula` (expression tree), dependency graph.

**On edit**
1. Parse the new formula and its references.
2. Reject cycles with DFS.
3. Update dependency edges.
4. Recompute affected cells in **topological order**.

Store sparse cells in a hash map. Undo uses Command.

**🟠 TL;DR:** Dependency DAG with topological recalculation.

**🟣 Key mappings:**
- Expression → Composite / Interpreter
- Change propagation → Observer
- Cycle → DFS
- Recalc order → topological sort

---

### 🔵 Q86: Design a Package / Task Dependency Resolver.

**🟢 Polished answer:**

Model packages as a graph and use **Kahn's algorithm**.

```cpp
optional<vector<int>> order(int n, const vector<pair<int, int>>& deps) {
    vector<vector<int>> g(n);
    vector<int> in(n, 0), out;
    for (auto [before, after] : deps) { g[before].push_back(after); ++in[after]; }
    queue<int> q;
    for (int i = 0; i < n; ++i) if (in[i] == 0) q.push(i);
    while (!q.empty()) {
        int u = q.front(); q.pop();
        out.push_back(u);
        for (int v : g[u]) if (--in[v] == 0) q.push(v);
    }
    if ((int)out.size() != n) return nullopt;   // cycle
    return out;
}
```

**Extensions:** version constraints (much harder), parallel install of all zero-in-degree nodes.

**🟠 TL;DR:** Topological sort, with cycle detection.

**🟣 Key mappings:**
- Dependencies → DAG
- Order → Kahn
- Parallelism → thread pool

---

### 🔵 Q87: Design a Drawing / Graphics Editor.

**🟢 Polished answer:**

**Entities:** `Canvas`, `Shape` (`Circle`, `Rect`, `Line`), `Group`, `Tool`, `Command`.

- `Shape` declares `draw`, `move`, `contains`, `clone`.
- `Group` is a Composite of shapes.
- Undo/redo through commands.
- Layers keep z-order; hit testing walks from the top.
- A `Renderer` interface separates shapes from the output technology.

**🟠 TL;DR:** Polymorphic shapes, grouping and reversible commands.

**🟣 Key mappings:**
- Grouping → Composite
- Copy/paste → Prototype
- Undo → Command
- Rendering backends → Bridge

---

### 🔵 Q88: Design the Snake game.

**🟢 Polished answer:**

**State:** snake body in a `deque`, occupied cells in a set, food, direction.

```cpp
class Snake {
    int h, w;
    deque<int> body{0};
    unordered_set<int> used{0};
public:
    Snake(int height, int width) : h(height), w(width) {}
    bool move(int dr, int dc, int food) {
        int r = body.front() / w + dr, c = body.front() % w + dc;
        if (r < 0 || c < 0 || r >= h || c >= w) return false;
        int head = r * w + c;
        if (head != food) { used.erase(body.back()); body.pop_back(); }
        if (used.count(head)) return false;
        body.push_front(head);
        used.insert(head);
        return true;
    }
};
```

Remove the tail **before** the collision check, because moving into the old tail cell is legal. A `false` result ends the game.

**🟠 TL;DR:** Deque for movement, set for O(1) collision.

**🟣 Key mappings:**
- Body → deque
- Collision → hash set
- Food placement → Strategy

---

### 🔵 Q89: Design Minesweeper.

**🟢 Polished answer:**

**Entities:** `Game`, `Board`, `Cell` (mine, revealed, flagged, adjacent count).

**Points**
- Place mines after the first click so it is always safe.
- Precompute adjacent counts.
- Revealing a zero cell expands neighbours with BFS (avoids deep recursion).
- Win when all non-mine cells are revealed.

`MinePlacementStrategy` allows fixed layouts in tests.

**🟠 TL;DR:** Grid model with BFS flood fill.

**🟣 Key mappings:**
- Flood reveal → BFS
- Game status → State
- Placement → Strategy

---

### 🔵 Q90: Design a Deck of Cards and Blackjack.

**🟢 Polished answer:**

**Generic layer:** `Card` (suit, rank), `Deck`, `Hand`, `Player`, `Dealer`. Game rules sit on top.

```cpp
int blackjackValue(const vector<int>& ranks) {   // 1 = Ace, 11..13 = face
    int sum = 0;
    bool ace = false;
    for (int r : ranks) { sum += min(r, 10); ace |= (r == 1); }
    return (ace && sum + 10 <= 21) ? sum + 10 : sum;
}
```

Shuffle with `std::shuffle` and `mt19937`; real-money games need a cryptographically secure source.

**🟠 TL;DR:** Reusable card model, rules separated per game.

**🟣 Key mappings:**
- Card creation → Factory
- Dealer behaviour → Strategy
- Round phases → State

---

### 🔵 Q91: Design Sudoku validation and solving.

**🟢 Polished answer:**

Keep **bitmasks** for each row, column and box. A digit is allowed if it is absent from all three. Box index = `(r / 3) * 3 + c / 3`.

**Solver:** backtracking, choosing the cell with the fewest candidates first.

**Classes:** `Board`, `Validator`, `SolverStrategy`, `Generator`. A generator removes numbers while checking the solution stays unique.

**🟠 TL;DR:** Bitmask constraints plus backtracking.

**🟣 Key mappings:**
- Fast check → bitmask
- Solver variants → Strategy
- Search → backtracking

---

### 🔵 Q92: Design a real-time Leaderboard.

**🟢 Polished answer:**

**API:** `update(player, score)`, `top(k)`, `remove(player)`.

```cpp
class Leaderboard {
    unordered_map<string, int> score;
    set<pair<int, string>> ranked;     // (-score, player)
public:
    void update(const string& p, int s) {
        auto it = score.find(p);
        if (it != score.end()) ranked.erase({-it->second, p});
        score[p] = s;
        ranked.insert({-s, p});
    }
    vector<string> top(int k) const {
        vector<string> out;
        for (auto it = ranked.begin(); it != ranked.end() && k-- > 0; ++it)
            out.push_back(it->second);
        return out;
    }
};
```

Update is O(log n). `std::set` cannot give a player's rank quickly; use an order-statistics tree, Fenwick tree over scores, or Redis sorted sets.

**🟠 TL;DR:** Hash map plus ordered set.

**🟣 Key mappings:**
- Lookup → hash map
- Ordering → set
- Rank query → Fenwick / order-statistics tree

---

### 🔵 Q93: Design a Subscription and Billing system.

**🟢 Polished answer:**

**Entities:** `Plan`, `Subscription`, `Invoice`, `Payment`, `UsageRecord`.

**States:** `TRIAL → ACTIVE → PAST_DUE → CANCELLED`.

**Points:** billing job creates one invoice per period (unique on subscription and period), proration on plan changes, retry schedule for failed payments, grace period, immutable invoices.

**🟠 TL;DR:** State machine plus idempotent periodic billing.

**🟣 Key mappings:**
- Pricing model → Strategy
- Renewal → scheduler
- Status → State
- Duplicate invoice → unique key

---

### 🔵 Q94: Design an Online Judge (LeetCode LLD).

**🟢 Polished answer:**

**Entities:** `Problem`, `TestCase`, `Submission`, `Judge`, `Executor`, `Contest`.

**Flow:** submit → queue → worker compiles → runs in a **sandbox** with time and memory limits → compares output → stores verdict.

**Points:** one `Executor` per language, output checker strategy (exact, tolerant, custom), network disabled, resource limits, contest ranking.

**🟠 TL;DR:** Queue-based judging with isolated execution.

**🟣 Key mappings:**
- Language → Factory
- Checker → Strategy
- Judge steps → Template Method
- Verdict → `enum`

---

### 🔵 Q95: Design a Download Manager.

**🟢 Polished answer:**

**Entities:** `DownloadTask`, `Chunk`, `Scheduler`, `ProtocolHandler`, `ProgressListener`.

**States:** `QUEUED → DOWNLOADING → PAUSED → COMPLETED / FAILED`.

**Points:** split files with HTTP range requests (if the server supports them), persist chunk offsets for resume, limit concurrency, verify checksum, check that the remote file has not changed before resuming.

**🟠 TL;DR:** Chunked, resumable tasks on a bounded pool.

**🟣 Key mappings:**
- Protocols → Strategy
- Progress → Observer
- Task status → State
- Parallel chunks → thread pool

---

### 🔵 Q96: Design a Collaborative Editor (Google Docs LLD).

**🟢 Polished answer:**

**Entities:** `Document`, `Session`, `Operation` (insert, delete), `Server`, `Cursor`.

**Problem:** concurrent edits must converge.

- **OT (Operational Transformation):** transform operations against concurrent ones; commonly coordinated by a central server.
- **CRDT:** data types that merge without conflicts; suits offline and peer-to-peer use, with more metadata.

**Points:** versioned operation log, periodic snapshots, per-user undo, presence.

**🟠 TL;DR:** Send operations, not whole documents; converge with OT or CRDT.

**🟣 Key mappings:**
- Edit → Command
- Broadcast → Observer
- Recovery → snapshot + log
- Conflict → OT / CRDT

---

### 🔵 Q97: Design a Load Balancer (LLD).

**🟢 Polished answer:**

**Components:** `LoadBalancer`, `Server`, `SelectionStrategy`, `HealthChecker`.

```cpp
class RoundRobin {
    vector<string> servers;
    atomic<size_t> next{0};
public:
    explicit RoundRobin(vector<string> s) : servers(move(s)) {}
    optional<string> pick() {
        if (servers.empty()) return nullopt;
        return servers[next++ % servers.size()];
    }
};
```

This assumes a fixed server list. Dynamic membership needs a lock or an atomically swapped snapshot.

**Other strategies:** weighted, least connections, IP or consistent hashing.

**🟠 TL;DR:** Pluggable selection over healthy servers.

**🟣 Key mappings:**
- Algorithm → Strategy
- Health changes → Observer
- Sticky sessions → consistent hashing

---

### 🔵 Q98: Design Access Control (roles and permissions).

**🟢 Polished answer:**

**RBAC:** `User → Role → Permission` (action on a resource).

**ABAC:** decisions from attributes, such as "owner can edit own post".

**Points:** deny by default, explicit deny overrides, role hierarchy without cycles, cache with invalidation, audit log, check on the server.

**API:** `bool can(userId, action, resource)`.

**🟠 TL;DR:** Roles group permissions; policies handle context.

**🟣 Key mappings:**
- Guarding calls → Proxy
- Policy rules → Specification
- Role hierarchy → Composite
- Fast checks → cache / bitset

---

### 🔵 Q99: When should you NOT use a design pattern?

**🟢 Polished answer:**

Skip a pattern when:
- There is only one implementation and no expected change.
- A function, lambda or `enum` solves it clearly.
- It adds indirection nobody can justify.
- The team would find it harder to debug.

**Say in the interview:** "I will keep this simple now. If a second pricing rule appears, this function can become a Strategy interface."

**Exception:** an interface at an external boundary (payment gateway, clock) is often worth it for testing.

**🟠 TL;DR:** Patterns solve problems; do not add them for show.

**🟣 Key mappings:**
- One variant → direct code
- Several varying behaviours → Strategy
- Simple callback → lambda
- Unsure → YAGNI

---

### 🔵 Q100: How do you handle requirement changes and defend trade-offs at the end of an LLD round?

**🟢 Polished answer:**

**When a new requirement arrives**
1. Restate it.
2. Name the classes affected.
3. Prefer adding an implementation over editing core logic.
4. Admit when the design needs refactoring, and explain the smallest change.

**When challenged**

Use: **choice → reason → cost → alternative**.

> "I used one lock per show. It is simple and isolates shows. A very popular show could still contend, so I would move to per-row locks if measurements showed it."

**Closing checklist**
- Core use cases work.
- Invariants and concurrency covered.
- Edge cases listed.
- Two or three extension points named.
- Honest note on what was skipped.

**🟠 TL;DR:** Stay calm, show extension points, state trade-offs openly.

**🟣 Key mappings:**
- New type → new subclass or strategy
- New rule → rule object
- Scale concern → finer locks, shards, database
- Pushback → trade-off, not defensiveness

---

## 🧭 Last-minute revision plan

| Priority | What to do |
|---|---|
| 1 | Re-write Q6, Q7, Q8 and Q10 from memory |
| 2 | Revise SOLID and patterns (Q2, Q4, Q5) |
| 3 | Practise locking (Q12, Q13) |
| 4 | Practise two timed problems using the Q1 framework |
