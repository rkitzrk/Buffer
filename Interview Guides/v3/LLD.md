# 📘 LLD (Low-Level Design) Interview Questions for SDE Prep

**100 unique questions, ranked by interview importance. Code is in Java** (import lines are left out; they come from `java.util`, `java.util.concurrent`, `java.util.function`, `java.time` and `java.io`).

| Tier | Questions | When to study |
|---|---|---|
| 🔴 **Top 10** | Q1 – Q10 | Must know. Study even if you have only 2–3 days |
| 🟠 **Top 25** | Q11 – Q25 | Very likely to come up |
| 🟡 **Top 50** | Q26 – Q50 | Strong preparation, SDE-2 and above |
| 🟢 **Top 100** | Q51 – Q100 | Breadth, rarer problems and follow-ups |

**Legend:** 🔵 Question  •  🟢 Polished answer  •  🟠 TL;DR  •  🟣 Key mappings

> **Note on ranking:** the order is a judgment based on commonly reported interview and machine-coding questions, not on measured frequency data. Companies differ, so move questions up if your target company is known for them.

---

# 🔴 TOP 10 (Q1 – Q10)

---

### 🔵 Q1: How do you approach any LLD interview problem? (What is LLD, and how is it different from HLD?)

**🟢 Polished answer:**

**LLD vs HLD**

| Aspect | HLD (High-Level Design) | LLD (Low-Level Design) |
|---|---|---|
| Focus | Services, databases, queues, scaling | Classes, interfaces, methods, relationships |
| Output | Architecture diagram | Class diagram and working code |
| Typical concern | Availability, throughput, partitioning | Extensibility, readability, thread safety |

**My 7-step framework (for a 45–60 minute round)**

1. **Clarify requirements (5 min).** Ask about actors, core use cases, scale of a single process, and what is out of scope. Write down 4–6 functional requirements and confirm them.
2. **Identify entities (5 min).** Nouns in the requirements become candidate classes (`Vehicle`, `Ticket`, `Spot`). Verbs become methods (`park`, `pay`).
3. **Define relationships (5 min).** Decide "is-a" (inheritance), "has-a" (composition or aggregation), and "uses-a" (dependency). Prefer composition.
4. **Define the public API first (5 min).** For example `Ticket park(Vehicle v)` and `Receipt exit(String ticketId)`. This keeps the design driven by behaviour.
5. **Apply patterns only where something varies (5 min).** Pricing rules that change → Strategy. Object creation by type → Factory. Lifecycle with rules → State. Notify many listeners → Observer.
6. **Code the core flow (20 min).** Entities, then services, then a small `main` that demonstrates the happy path and one failure path.
7. **Harden and extend (5–10 min).** Discuss concurrency, invalid input, exceptions, and how a new requirement would fit in.

**What interviewers score**

- Did you ask before assuming?
- Does each class have one clear job?
- Can a new type or rule be added without editing many files?
- Does the code run?
- Can you explain trade-offs, including what you chose not to do?

**Opening line you can use:**
"Before designing, I'd like to confirm the scope. I'll list the use cases I plan to support, and you can tell me what to add or drop."

**🟠 TL;DR:**

> Clarify → entities → relationships → APIs → patterns (only where needed) → code the core flow → concurrency and extensibility.

**🟣 Key mappings:**

- Nouns → classes
- Verbs → methods
- "Multiple ways to do X" → Strategy
- "Status changes" → State
- "Notify others" → Observer
- "Create by type" → Factory

---

### 🔵 Q2: Explain the SOLID principles with real examples of violations and fixes.

**🟢 Polished answer:**

**S — Single Responsibility Principle**

A class should have only one reason to change.

- **Violation:** `Invoice` calculates totals, saves to the database, and prints a PDF.
- **Fix:** `Invoice` (data and totals), `InvoiceRepository` (persistence), `InvoicePrinter` (output).

**O — Open/Closed Principle**

Open for extension, closed for modification.

- **Violation:** `if (type.equals("CARD")) ... else if (type.equals("UPI")) ...` grows with every new payment type.
- **Fix:** a `PaymentMethod` interface. A new type is a new class.

```java
interface PaymentMethod { void pay(long amountPaise); }

class CardPayment implements PaymentMethod {
    public void pay(long amountPaise) { System.out.println("Card: " + amountPaise); }
}

class UpiPayment implements PaymentMethod {
    public void pay(long amountPaise) { System.out.println("UPI: " + amountPaise); }
}

class Checkout {
    void complete(PaymentMethod method, long amountPaise) { method.pay(amountPaise); }
}
```

**L — Liskov Substitution Principle**

A subtype must work anywhere its parent type is expected, without surprising the caller.

- **Violation:** `Square extends Rectangle`. Setting the width also changes the height, so code that expects a rectangle breaks.
- **Violation:** `Penguin extends Bird` where `Bird.fly()` throws an exception.
- **Fix:** model the capability separately (`Flyable`), or make both `Square` and `Rectangle` implement `Shape`.

**I — Interface Segregation Principle**

Clients should not depend on methods they do not use.

- **Violation:** `Worker { work(); eat(); }` forces a `Robot` to implement `eat()`.
- **Fix:** split into `Workable` and `Eatable`.

**D — Dependency Inversion Principle**

High-level code should depend on abstractions, not concrete classes.

- **Violation:** `OrderService` does `new MySqlOrderRepository()` inside itself.
- **Fix:** inject an `OrderRepository` interface through the constructor.

```java
interface OrderRepository { void save(String orderId); }

class OrderService {
    private final OrderRepository repo;
    OrderService(OrderRepository repo) { this.repo = repo; }
    void place(String orderId) { repo.save(orderId); }
}
```

**Trade-off to mention**

SOLID applied blindly creates many tiny classes and interfaces. I add an abstraction when there is real or clearly expected variation.

**🟠 TL;DR:**

> S: one reason to change. O: add, don't edit. L: subtypes must behave. I: small interfaces. D: depend on abstractions.

**🟣 Key mappings:**

- SRP → separate service, repository, formatter
- OCP → Strategy, Factory, Decorator
- LSP → correct inheritance; composition when "is-a" is fake
- ISP → role interfaces
- DIP → constructor injection, easy mocking in tests

---

### 🔵 Q3: Design a Parking Lot system.

**🟢 Polished answer:**

**1. Requirements**

- Multiple floors, each with spots of types: bike, car, truck.
- On entry: assign a free spot and issue a ticket.
- On exit: calculate the fee by duration, take payment, free the spot.
- Multiple entry and exit gates work at the same time.

**2. Core entities**

- `Vehicle` (number, type)
- `ParkingSpot` (id, floor, type)
- `Ticket` (id, vehicle, spot, entry time)
- `PricingStrategy` (hourly, flat, weekend)
- `ParkingLot` (facade over the whole flow)

**3. Code**

```java
enum VehicleType { BIKE, CAR, TRUCK }

record Vehicle(String number, VehicleType type) {}

record ParkingSpot(String id, int floor, VehicleType type) {}

record Ticket(String id, Vehicle vehicle, ParkingSpot spot, Instant entry) {}

interface PricingStrategy {
    long feePaise(Ticket ticket, Instant exit);
}

class HourlyPricing implements PricingStrategy {
    private final Map<VehicleType, Long> ratePerHour;

    HourlyPricing(Map<VehicleType, Long> ratePerHour) { this.ratePerHour = ratePerHour; }

    public long feePaise(Ticket t, Instant exit) {
        long minutes = Duration.between(t.entry(), exit).toMinutes();
        long hours = Math.max(1, (minutes + 59) / 60);   // round up, minimum 1 hour
        return hours * ratePerHour.get(t.vehicle().type());
    }
}

class ParkingLot {
    private final Map<VehicleType, Queue<ParkingSpot>> free = new EnumMap<>(VehicleType.class);
    private final Map<String, Ticket> active = new ConcurrentHashMap<>();
    private final PricingStrategy pricing;

    ParkingLot(List<ParkingSpot> spots, PricingStrategy pricing) {
        for (VehicleType type : VehicleType.values()) free.put(type, new ConcurrentLinkedQueue<>());
        spots.forEach(s -> free.get(s.type()).add(s));
        this.pricing = pricing;
    }

    Ticket park(Vehicle v) {
        ParkingSpot spot = free.get(v.type()).poll();   // atomic: two gates never get one spot
        if (spot == null) throw new IllegalStateException("No spot for " + v.type());
        Ticket ticket = new Ticket(UUID.randomUUID().toString(), v, spot, Instant.now());
        active.put(ticket.id(), ticket);
        return ticket;
    }

    long exit(String ticketId) {
        Ticket ticket = active.remove(ticketId);        // atomic: a ticket is used only once
        if (ticket == null) throw new IllegalArgumentException("Invalid or used ticket");
        long fee = pricing.feePaise(ticket, Instant.now());
        free.get(ticket.spot().type()).add(ticket.spot());
        return fee;
    }
}
```

**4. Design decisions to say out loud**

- **Strategy** for pricing, so weekend or EV pricing needs no change in `ParkingLot`.
- **Money as `long` paise**, never `double`.
- **Concurrent queues** instead of one big lock.

**5. Likely follow-ups**

- *Nearest spot to the gate?* Keep a `TreeSet` or priority queue per gate, ordered by distance, with a shared lock or claim step.
- *Payment fails at exit?* Do not free the spot until payment succeeds. Move the ticket to a `PAYMENT_PENDING` state instead of removing it immediately.
- *Bike may use a car spot?* Add a `SpotAllocationStrategy` with a fallback order.
- *Display boards?* Observer on spot availability changes.

**🟠 TL;DR:**

> `ParkingLot` + `Spot` + `Ticket` + `PricingStrategy`. Claim spots atomically and keep money in integer units.

**🟣 Key mappings:**

- Pricing rules → Strategy
- Spot allocation → Strategy
- Availability display → Observer
- Double allocation → concurrent queue or lock
- Whole system entry point → Facade

---

### 🔵 Q4: Which design patterns matter most in LLD, and how do you decide which one to use?

**🟢 Polished answer:**

**Three families**

- **Creational** (how objects are made): Singleton, Factory Method, Abstract Factory, Builder, Prototype.
- **Structural** (how objects are combined): Adapter, Decorator, Facade, Proxy, Composite, Bridge, Flyweight.
- **Behavioural** (how objects interact): Strategy, Observer, State, Command, Chain of Responsibility, Template Method.

**Decision table (learn this first)**

| Signal in the problem | Pattern | Example |
|---|---|---|
| Several interchangeable algorithms | Strategy | Pricing, split type, matching driver |
| Behaviour depends on current status | State | Vending machine, order lifecycle |
| Many parties react to an event | Observer | Notifications, stock price alerts |
| Creation depends on a type or config | Factory | Vehicle or notification creation |
| Many optional constructor fields | Builder | HTTP request, user profile |
| Add features in layers | Decorator | Pizza toppings, logging wrapper |
| Third-party interface does not fit | Adapter | Payment gateway integration |
| Simplify a complex subsystem | Facade | `BookingService` |
| Undo, queue, or log actions | Command | Text editor, job queue |
| Pass a request along handlers | Chain of Responsibility | Log levels, approvals |

**Strategy and Factory together (the most common pair)**

```java
interface SplitStrategy { long[] split(long total, int people); }

class EqualSplit implements SplitStrategy {
    public long[] split(long total, int people) {
        long[] shares = new long[people];
        for (int i = 0; i < people; i++) {
            shares[i] = total / people + (i < total % people ? 1 : 0);
        }
        return shares;
    }
}

class SplitFactory {
    private final Map<String, Supplier<SplitStrategy>> registry = Map.of("EQUAL", EqualSplit::new);

    SplitStrategy create(String type) {
        Supplier<SplitStrategy> supplier = registry.get(type);
        if (supplier == null) throw new IllegalArgumentException("Unknown split: " + type);
        return supplier.get();
    }
}
```

**How I decide**

1. What is likely to change?
2. Isolate that part behind an interface.
3. Name the pattern only after the problem justifies it.

**Common mistake:** forcing five patterns into a small design. Two well-chosen patterns usually score better.

**🟠 TL;DR:**

> Find what varies and hide it behind an interface. Strategy, Factory, Observer, State and Singleton cover most LLD rounds.

**🟣 Key mappings:**

- Algorithm varies → Strategy
- State varies → State
- Type to create varies → Factory
- Listeners vary → Observer
- Optional features vary → Decorator

---

### 🔵 Q5: Design an LRU (Least Recently Used) Cache with O(1) get and put.

**🟢 Polished answer:**

**1. Requirements**

- Fixed capacity.
- `get(key)` and `put(key, value)` in O(1) average time.
- When full, evict the least recently used entry.
- Safe for multiple threads.

**2. Data structures**

- **HashMap** (key → node) gives O(1) lookup.
- **Doubly linked list** keeps usage order and gives O(1) removal.
- **Sentinel head and tail** remove null checks.

**3. Code**

```java
class LRUCache<K, V> {
    private class Node {
        K key; V value; Node prev, next;
        Node(K key, V value) { this.key = key; this.value = value; }
    }

    private final int capacity;
    private final Map<K, Node> map = new HashMap<>();
    private final Node head = new Node(null, null);  // most recent side
    private final Node tail = new Node(null, null);  // least recent side

    LRUCache(int capacity) {
        if (capacity <= 0) throw new IllegalArgumentException("capacity must be positive");
        this.capacity = capacity;
        head.next = tail;
        tail.prev = head;
    }

    public synchronized V get(K key) {
        Node node = map.get(key);
        if (node == null) return null;
        unlink(node);
        addFirst(node);
        return node.value;
    }

    public synchronized void put(K key, V value) {
        Node node = map.get(key);
        if (node != null) {
            node.value = value;
            unlink(node);
        } else {
            if (map.size() == capacity) {
                Node lru = tail.prev;
                unlink(lru);
                map.remove(lru.key);       // this is why the node stores its key
            }
            node = new Node(key, value);
            map.put(key, node);
        }
        addFirst(node);
    }

    private void unlink(Node n) { n.prev.next = n.next; n.next.prev = n.prev; }

    private void addFirst(Node n) {
        n.next = head.next; n.prev = head;
        head.next.prev = n; head.next = n;
    }
}
```

**4. Follow-ups**

- **Why not a read-write lock?** `get` also modifies the list, so it is a write.
- **Higher concurrency?** Split into segments by key hash, each with its own lock and capacity. Eviction then becomes approximately LRU.
- **Pluggable eviction (LRU, LFU, FIFO)?** Define `EvictionPolicy<K> { keyAccessed(K); K evict(); }` and inject it.
- **TTL (expiry)?** Store `expiresAt` in the node, check on read, and optionally clean up in a background thread.
- **Shortcut in Java:** `LinkedHashMap` with `accessOrder = true` and `removeEldestEntry`. Mention it, then implement it manually if asked.

**🟠 TL;DR:**

> HashMap + doubly linked list. Move to front on access, evict from the tail, lock both reads and writes.

**🟣 Key mappings:**

- O(1) lookup → HashMap
- O(1) reorder and delete → doubly linked list
- Swappable eviction → Strategy
- Contention → lock striping

---

### 🔵 Q6: Design a movie ticket booking system (BookMyShow). How do you prevent double booking?

**🟢 Polished answer:**

**1. Requirements**

- Search movies by city; view shows and seat layout.
- Select seats, hold them for a few minutes, pay, confirm.
- Two users must never get the same seat.

**2. Entities**

`City → Theatre → Screen → Seat`, and `Movie → Show → ShowSeat`.

The important idea: **availability belongs to `ShowSeat`, not `Seat`**. The same physical seat is free for one show and booked for another.

**3. Seat lifecycle**

`AVAILABLE → LOCKED (with expiry) → BOOKED`, and `LOCKED → AVAILABLE` on timeout or payment failure.

**4. Code (all-or-nothing seat lock)**

```java
enum SeatState { AVAILABLE, LOCKED, BOOKED }

class ShowSeat {
    SeatState state = SeatState.AVAILABLE;
    String userId;
    Instant lockExpiry;

    boolean isFree(Instant now) {
        return state == SeatState.AVAILABLE
            || (state == SeatState.LOCKED && now.isAfter(lockExpiry));
    }
}

class Show {
    private final Map<String, ShowSeat> seats = new HashMap<>();
    private static final Duration HOLD = Duration.ofMinutes(5);

    Show(List<String> seatIds) { seatIds.forEach(id -> seats.put(id, new ShowSeat())); }

    synchronized boolean lock(List<String> ids, String userId) {
        Instant now = Instant.now();
        for (String id : ids) {                          // first check everything
            ShowSeat s = seats.get(id);
            if (s == null || !s.isFree(now)) return false;
        }
        for (String id : ids) {                          // then change everything
            ShowSeat s = seats.get(id);
            s.state = SeatState.LOCKED;
            s.userId = userId;
            s.lockExpiry = now.plus(HOLD);
        }
        return true;
    }

    synchronized boolean confirm(List<String> ids, String userId) {
        Instant now = Instant.now();
        for (String id : ids) {
            ShowSeat s = seats.get(id);
            if (s == null || s.state != SeatState.LOCKED
                    || !userId.equals(s.userId) || now.isAfter(s.lockExpiry)) return false;
        }
        ids.forEach(id -> seats.get(id).state = SeatState.BOOKED);
        return true;
    }
}
```

**5. With multiple servers**

An in-memory lock is not enough. Options:

- **Database conditional update:** `UPDATE show_seat SET status='LOCKED' ... WHERE id IN (...) AND status='AVAILABLE'`, then verify the affected row count equals the seat count, otherwise roll back.
- **Optimistic locking** with a `version` column.
- **Redis** `SET key value NX EX 300` per seat, with the database still enforcing the final rule.

**6. Edge cases**

- Payment succeeds after the hold expired → try to re-acquire; if not possible, refund automatically.
- Duplicate payment callback → use an idempotency key.

**🟠 TL;DR:**

> Model `ShowSeat`, hold seats with a TTL, and make check-and-lock atomic (in-process lock, or a conditional database update when distributed).

**🟣 Key mappings:**

- Per-show availability → `ShowSeat`
- Temporary hold → lock with expiry
- Double booking → atomic check-and-set
- Payment types → Strategy
- Booking confirmation messages → Observer

---

### 🔵 Q7: Design an Elevator system.

**🟢 Polished answer:**

**1. Requirements**

- N elevators serve M floors.
- **External request:** floor plus direction (hall button).
- **Internal request:** destination floor (car button).
- Minimise waiting time and avoid starvation.

**2. Entities**

`Elevator`, `Direction`, `ElevatorController`, `DispatchStrategy`, `Request`, `Door`, `Display`.

**3. Movement algorithm (LOOK, a variant of SCAN)**

Keep moving in the current direction while there are stops ahead, then reverse. This prevents zig-zagging and starvation.

**4. Code**

```java
enum Direction { UP, DOWN, IDLE }

class Elevator {
    private int floor = 0;
    private Direction direction = Direction.IDLE;
    private final TreeSet<Integer> stops = new TreeSet<>();

    synchronized void addStop(int target) {
        if (target != floor) stops.add(target);
    }

    synchronized void step() {                 // called once per time tick
        if (stops.isEmpty()) { direction = Direction.IDLE; return; }

        boolean above = stops.higher(floor) != null;
        boolean below = stops.lower(floor) != null;

        if (direction == Direction.IDLE) direction = above ? Direction.UP : Direction.DOWN;
        else if (direction == Direction.UP && !above) direction = Direction.DOWN;
        else if (direction == Direction.DOWN && !below) direction = Direction.UP;

        floor += direction == Direction.UP ? 1 : -1;
        if (stops.remove(floor)) System.out.println("Doors open at " + floor);
    }

    synchronized int cost(int from, Direction wanted) {
        int distance = Math.abs(floor - from);
        if (direction == Direction.IDLE) return distance;
        boolean onTheWay = direction == wanted
            && (direction == Direction.UP ? from >= floor : from <= floor);
        return onTheWay ? distance : distance + 100;   // simple penalty
    }
}

interface DispatchStrategy {
    Elevator choose(List<Elevator> cars, int floor, Direction direction);
}

class NearestCar implements DispatchStrategy {
    public Elevator choose(List<Elevator> cars, int floor, Direction direction) {
        return cars.stream()
                   .min(Comparator.comparingInt((Elevator e) -> e.cost(floor, direction)))
                   .orElseThrow();
    }
}

class ElevatorController {
    private final List<Elevator> cars;
    private final DispatchStrategy strategy;

    ElevatorController(List<Elevator> cars, DispatchStrategy strategy) {
        this.cars = cars;
        this.strategy = strategy;
    }

    void hallCall(int floor, Direction direction) {
        strategy.choose(cars, floor, direction).addStop(floor);
    }
}
```

**5. Follow-ups**

- **Stricter direction handling:** keep separate up and down hall-call queues, so a car going up does not stop for a "down" call.
- **Modes** (maintenance, fire, overload): use the State pattern.
- **Zoning:** some cars serve only floors 1–20.
- **Peak hours:** swap the dispatch strategy at runtime.

**🟠 TL;DR:**

> Controller dispatches with a Strategy; each elevator serves its sorted stops in one direction before reversing.

**🟣 Key mappings:**

- Car selection → Strategy
- Movement and modes → State
- Floor displays → Observer
- Ordered stops → `TreeSet`
- No starvation → SCAN / LOOK

---

### 🔵 Q8: Design Splitwise (expense sharing), including debt simplification.

**🟢 Polished answer:**

**1. Requirements**

- Users and groups.
- Add an expense paid by one user and split equally, by exact amounts, or by percentage.
- Show who owes whom.
- Simplify debts to reduce the number of payments.

**2. Entities**

`User`, `Group`, `Expense`, `Split`, `SplitStrategy`, `BalanceSheet`.

**3. Code**

```java
record Transfer(String from, String to, long paise) {}

class BalanceSheet {
    // positive: others owe this user; negative: this user owes others
    private final Map<String, Long> net = new HashMap<>();

    synchronized void addExpense(String payer, Map<String, Long> shares) {
        long total = shares.values().stream().mapToLong(Long::longValue).sum();
        net.merge(payer, total, Long::sum);
        shares.forEach((user, share) -> net.merge(user, -share, Long::sum));
    }

    synchronized List<Transfer> simplify() {
        record Entry(String user, long amount) {}
        Comparator<Entry> largest = Comparator.comparingLong(Entry::amount).reversed();
        PriorityQueue<Entry> creditors = new PriorityQueue<>(largest);
        PriorityQueue<Entry> debtors = new PriorityQueue<>(largest);

        net.forEach((user, amt) -> {
            if (amt > 0) creditors.add(new Entry(user, amt));
            else if (amt < 0) debtors.add(new Entry(user, -amt));
        });

        List<Transfer> result = new ArrayList<>();
        while (!creditors.isEmpty() && !debtors.isEmpty()) {
            Entry c = creditors.poll(), d = debtors.poll();
            long paid = Math.min(c.amount(), d.amount());
            result.add(new Transfer(d.user(), c.user(), paid));
            if (c.amount() > paid) creditors.add(new Entry(c.user(), c.amount() - paid));
            if (d.amount() > paid) debtors.add(new Entry(d.user(), d.amount() - paid));
        }
        return result;
    }
}
```

**4. Points to explain**

- **Split types** are a `SplitStrategy` that turns a total into per-user shares and validates them (exact amounts add to the total; percentages add to 100).
- **Rounding:** store integer paise and hand out the leftover paise one by one.
- **Complexity of simplification:** O(n log n), at most n − 1 transfers.
- **Honesty point:** this greedy method is not guaranteed to give the true minimum number of transfers. Finding the exact minimum is NP-hard.
- **Audit:** never edit history silently. Record reversal entries for edits and deletes.

**🟠 TL;DR:**

> Keep a net balance per user, use Strategy for split types, and greedily match the largest debtor with the largest creditor.

**🟣 Key mappings:**

- Equal / exact / percent → Strategy
- Expense creation → Factory
- Debt simplification → two max-heaps
- Money → integer paise
- Notify members → Observer

---

### 🔵 Q9: Design a Rate Limiter.

**🟢 Polished answer:**

**1. Requirements**

- Limit requests per client (user, API key, or IP).
- Decide quickly: allow or reject (HTTP 429).
- Support different algorithms and limits per client tier.
- Thread safe.

**2. Algorithms**

| Algorithm | Idea | Pros | Cons |
|---|---|---|---|
| Fixed window | Count per time window | Very simple | Up to 2x burst at window edges |
| Sliding window log | Store every timestamp | Accurate | High memory |
| Sliding window counter | Weight two windows | Cheap and close | Approximate |
| Token bucket | Refill tokens at a steady rate | Allows controlled bursts | Needs tuning |
| Leaky bucket | Drain queue at a fixed rate | Smooth output | Bursts wait or drop |

**3. Code (token bucket)**

```java
interface RateLimiter { boolean allow(String key); }

class TokenBucketLimiter implements RateLimiter {
    private static class Bucket {
        double tokens;
        long lastRefill;
        Bucket(double tokens, long now) { this.tokens = tokens; this.lastRefill = now; }
    }

    private final double capacity;
    private final double refillPerSecond;
    private final Map<String, Bucket> buckets = new ConcurrentHashMap<>();

    TokenBucketLimiter(double capacity, double refillPerSecond) {
        this.capacity = capacity;
        this.refillPerSecond = refillPerSecond;
    }

    public boolean allow(String key) {
        Bucket b = buckets.computeIfAbsent(key, k -> new Bucket(capacity, System.nanoTime()));
        synchronized (b) {                               // lock only this client
            long now = System.nanoTime();
            double elapsed = (now - b.lastRefill) / 1_000_000_000.0;
            b.tokens = Math.min(capacity, b.tokens + elapsed * refillPerSecond);
            b.lastRefill = now;
            if (b.tokens < 1) return false;
            b.tokens -= 1;
            return true;
        }
    }
}
```

**4. Follow-ups**

- **Lazy refill** avoids a background thread.
- **Memory:** evict idle buckets.
- **Distributed:** keep counters in Redis and update them atomically with a Lua script.
- **Redis down:** decide between fail-open (availability) and fail-closed (protection).
- **Response:** return `429` with a `Retry-After` header.

**🟠 TL;DR:**

> Token bucket per key, lazy refill, per-bucket locking. Use Redis with atomic scripts when distributed.

**🟣 Key mappings:**

- Algorithm choice → Strategy (`RateLimiter` interface)
- Limit by tier → Factory / config
- Gateway check → Chain of Responsibility (middleware)
- Distributed atomicity → Redis Lua

---

### 🔵 Q10: How do you handle concurrency and thread safety in an LLD?

**🟢 Polished answer:**

**1. Find the problem first**

A race condition needs **shared mutable state**. I list that state (seats, inventory, balances) and protect the **invariant**, for example "a seat has at most one owner".

The classic bug is **check-then-act**: two threads both see "available" and both book.

**2. Tools, from simplest to strongest**

| Tool | Use when |
|---|---|
| Immutability | Data never changes after creation |
| Thread confinement | Only one thread owns the data |
| `AtomicInteger`, CAS (compare-and-swap) | Single variable updates |
| `ConcurrentHashMap.compute` | Atomic update of one key |
| `synchronized` | Simple critical section |
| `ReentrantLock` | Need timeout, `tryLock`, fairness, or interruptibility |
| `ReadWriteLock` | Many reads, few writes |
| `Semaphore` | Limit number of concurrent users of a resource |
| `BlockingQueue` | Producer-consumer handoff |

**3. Code**

```java
class Inventory {
    private final Map<String, Integer> stock = new ConcurrentHashMap<>();

    void add(String sku, int qty) { stock.merge(sku, qty, Integer::sum); }

    boolean reserve(String sku, int qty) {
        boolean[] ok = {false};
        stock.computeIfPresent(sku, (k, current) -> {   // atomic per key
            if (current < qty) return current;
            ok[0] = true;
            return current - qty;
        });
        return ok[0];
    }
}

class Counter {
    private final AtomicInteger value = new AtomicInteger();

    boolean incrementUpTo(int limit) {
        while (true) {
            int current = value.get();
            if (current >= limit) return false;
            if (value.compareAndSet(current, current + 1)) return true;
        }
    }
}
```

**4. Rules I follow**

- Lock the **smallest scope** that still protects the invariant.
- Never call slow or external services (payment, network) while holding a lock.
- If several locks are needed, always take them in a **fixed order** to avoid deadlock.
- A concurrent collection does **not** make a multi-step sequence atomic.
- With multiple servers, in-process locks do not work. Use database constraints, conditional updates, or a distributed lock.

**5. Optimistic vs pessimistic (short answer)**

Optimistic: assume no conflict, verify at write time, retry. Pessimistic: lock first. Choose by how often conflicts happen.

**🟠 TL;DR:**

> Identify shared mutable state, make check-and-update atomic, lock narrowly, and order locks consistently.

**🟣 Key mappings:**

- Counters → Atomic / CAS
- Per-key update → `ConcurrentHashMap.compute`
- Read-heavy → `ReadWriteLock`
- Resource pool → `Semaphore`
- Hand-off between threads → `BlockingQueue`
- Multiple servers → database or distributed lock

---

# 🟠 TOP 25 (Q11 – Q25)

---

### 🔵 Q11: Explain the four pillars of OOP. How are abstraction and encapsulation different?

**🟢 Polished answer:**

**The four pillars**

1. **Encapsulation:** keep data and the methods that change it together, and control access.
2. **Abstraction:** expose what an object does and hide how it does it.
3. **Inheritance:** a class reuses and specialises another class.
4. **Polymorphism:** one interface, many behaviours.

**Abstraction vs encapsulation**

| | Abstraction | Encapsulation |
|---|---|---|
| Question it answers | What can it do? | How is its state protected? |
| Level | Design | Implementation |
| Tools | Interfaces, abstract classes | `private` fields, validated methods |

**Polymorphism types**

- **Compile-time (overloading):** same method name, different parameters.
- **Runtime (overriding):** the subclass method is chosen by the actual object type.

```java
interface Shape { double area(); }                       // abstraction

record Circle(double r) implements Shape {
    public double area() { return Math.PI * r * r; }     // polymorphism
}

class Account {
    private long balance;                                // encapsulation

    void withdraw(long amount) {
        if (amount <= 0 || amount > balance) throw new IllegalArgumentException("invalid amount");
        balance -= amount;
    }
}
```

**Good point to add:** a class with getters and setters for every field is not really encapsulated. Expose behaviour (`withdraw`) instead of raw state (`setBalance`).

**🟠 TL;DR:**

> Encapsulation protects state, abstraction hides complexity, inheritance reuses, polymorphism swaps behaviour.

**🟣 Key mappings:**

- Private fields → encapsulation
- Interface → abstraction
- `extends` → inheritance
- Overriding → runtime polymorphism
- Overloading → compile-time polymorphism

---

### 🔵 Q12: Composition vs inheritance, and interface vs abstract class. When do you use each?

**🟢 Polished answer:**

**Composition vs inheritance**

- **Inheritance ("is-a")** is fixed at compile time and couples the child to the parent's internals.
- **Composition ("has-a")** lets you assemble and swap behaviour at runtime.

**The class explosion problem:** `FlyingSwimmingDuck`, `FlyingDuck`, `SwimmingDuck`... With composition, a `Duck` simply holds a `FlyBehavior` and a `SwimBehavior`.

```java
interface FlyBehavior { String fly(); }

class Duck {
    private FlyBehavior flyBehavior;
    Duck(FlyBehavior flyBehavior) { this.flyBehavior = flyBehavior; }
    void setFlyBehavior(FlyBehavior fb) { this.flyBehavior = fb; }
    String performFly() { return flyBehavior.fly(); }
}
```

**Interface vs abstract class (Java)**

| | Interface | Abstract class |
|---|---|---|
| Purpose | Capability or contract | Shared base for related classes |
| Instance state | No (constants only) | Yes |
| Constructors | No | Yes |
| Multiple | A class can implement many | A class can extend only one |
| Method bodies | `default`, `static`, `private` methods | Any |

**Rule of thumb**

- Unrelated classes need the same capability → **interface** (`Comparable`).
- Related classes share state and code → **abstract class**.
- Unsure → start with an interface and composition.

**🟠 TL;DR:**

> Prefer composition over inheritance. Interface for "can do", abstract class for "is a kind of, with shared code".

**🟣 Key mappings:**

- Swappable behaviour → composition + Strategy
- Fixed algorithm skeleton → abstract class + Template Method
- Cross-cutting capability → interface
- Fragile base class → favour composition

---

### 🔵 Q13: Explain UML class relationships and the diagrams you would draw in an interview.

**🟢 Polished answer:**

**Relationships, weakest to strongest**

| Relationship | Meaning | Example | UML symbol |
|---|---|---|---|
| Dependency | Uses temporarily | `OrderService` uses `EmailSender` as a parameter | Dashed arrow |
| Association | Knows about | `Doctor` and `Patient` | Solid line |
| Aggregation | Has, but parts live on | `Team` has `Player` | Hollow diamond |
| Composition | Owns, parts die with it | `Order` owns `OrderLine` | Filled diamond |
| Inheritance | Is-a | `Car` extends `Vehicle` | Solid line, hollow triangle |
| Realization | Implements | `CardPayment` implements `Payment` | Dashed line, hollow triangle |

**Multiplicity:** `1`, `0..1`, `*`, `1..*`.

**Which diagrams**

- **Class diagram:** static structure. Almost always useful.
- **Sequence diagram:** the order of calls for one flow such as "book a ticket".
- **State diagram:** lifecycle, such as order or elevator states.
- **Use case diagram:** actors and goals. Rarely needed in coding rounds.

**Example sketch in text**

```text
ParkingLot  "1" *-- "many" ParkingSpot      (composition)
Ticket      "1" --> "1"    Vehicle          (association)
ParkingLot  -->  <<interface>> PricingStrategy
HourlyPricing ..|> PricingStrategy          (realization)
```

**Interview tip:** do not spend time on perfect notation. Show the key classes, relationships and multiplicity, then move to code.

**🟠 TL;DR:**

> Know aggregation vs composition (does the part survive the whole?). Draw class diagrams for structure, sequence for flow, state for lifecycle.

**🟣 Key mappings:**

- Part dies with owner → composition
- Part survives → aggregation
- Call order → sequence diagram
- Status transitions → state diagram

---

### 🔵 Q14: Design a Vending Machine.

**🟢 Polished answer:**

**Requirements**

- Select a product, insert money, dispense, return change, allow cancel.
- Handle out-of-stock and insufficient money.

**States:** `IDLE → HAS_MONEY → DISPENSING → IDLE`.

**Why the State pattern:** without it every method has a long `if` or `switch` on status. With it each state decides which actions are legal.

```java
interface MachineState {
    default void insert(VendingMachine m, int amount) { throw new IllegalStateException("cannot insert now"); }
    default void select(VendingMachine m, String code) { throw new IllegalStateException("cannot select now"); }
    default int cancel(VendingMachine m) { throw new IllegalStateException("cannot cancel now"); }
}

class IdleState implements MachineState {
    public void insert(VendingMachine m, int amount) {
        m.balance += amount;
        m.state = new HasMoneyState();
    }
}

class HasMoneyState implements MachineState {
    public void insert(VendingMachine m, int amount) { m.balance += amount; }

    public void select(VendingMachine m, String code) {
        int stock = m.stock.getOrDefault(code, 0);
        if (stock == 0) throw new IllegalStateException("out of stock");
        int price = m.price.get(code);
        if (m.balance < price) throw new IllegalStateException("insufficient money");
        m.stock.put(code, stock - 1);
        System.out.println("Dispensed " + code + ", change " + (m.balance - price));
        m.balance = 0;
        m.state = new IdleState();
    }

    public int cancel(VendingMachine m) {
        int refund = m.balance;
        m.balance = 0;
        m.state = new IdleState();
        return refund;
    }
}

class VendingMachine {
    MachineState state = new IdleState();
    int balance;
    final Map<String, Integer> stock = new HashMap<>();
    final Map<String, Integer> price = new HashMap<>();

    synchronized void insert(int amount) { state.insert(this, amount); }
    synchronized void select(String code) { state.select(this, code); }
    synchronized int cancel() { return state.cancel(this); }
}
```

**Follow-ups**

- **Exact change not available:** keep coin inventory, compute change before dispensing, refuse the sale if impossible.
- **Multiple payment modes:** `PaymentStrategy`.
- **Admin restock:** separate admin interface.
- **Hardware failure:** add an `OutOfService` state and refund.

**🟠 TL;DR:**

> Model each status as a State class; the machine delegates every action to its current state.

**🟣 Key mappings:**

- Legal actions per status → State
- Payment modes → Strategy
- One physical machine, one user at a time → `synchronized`
- Change-making → coin inventory

---

### 🔵 Q15: Design Snake and Ladder.

**🟢 Polished answer:**

**Requirements**

- Board of size N (usually 100), configurable snakes and ladders, 2 or more players.
- Turn based; dice roll; first to reach the last cell wins.
- Clarify: must the roll be exact? Extra turn on a six?

**Key simplification:** snakes and ladders are both just **jumps** (`start → end`). One map handles both.

```java
interface Dice { int roll(); }

class FairDice implements Dice {
    private final Random random = new Random();
    public int roll() { return random.nextInt(6) + 1; }
}

class Board {
    private final int size;
    private final Map<Integer, Integer> jumps;

    Board(int size, Map<Integer, Integer> jumps) {
        this.size = size;
        this.jumps = Map.copyOf(jumps);
    }

    int size() { return size; }

    int move(int from, int steps) {
        int to = from + steps;
        if (to > size) return from;              // exact roll needed
        return jumps.getOrDefault(to, to);
    }
}

class Game {
    private final Board board;
    private final Dice dice;
    private final Deque<String> turns = new ArrayDeque<>();
    private final Map<String, Integer> position = new HashMap<>();

    Game(Board board, Dice dice, List<String> players) {
        this.board = board;
        this.dice = dice;
        players.forEach(p -> { turns.add(p); position.put(p, 0); });
    }

    String play() {
        while (true) {
            String player = turns.poll();
            int next = board.move(position.get(player), dice.roll());
            position.put(player, next);
            if (next == board.size()) return player;
            turns.add(player);
        }
    }
}
```

**Why `Dice` is an interface:** tests can inject a fixed sequence, and crooked or multiple dice need no game changes.

**Follow-ups:** validate that jumps do not form cycles, that no jump starts at the last cell, and that each cell has only one jump.

**🟠 TL;DR:**

> Players in a queue, jumps in one map, dice behind an interface.

**🟣 Key mappings:**

- Turn order → `Deque`
- Snakes + ladders → single jump map
- Dice variants → Strategy
- Testability → dependency injection

---

### 🔵 Q16: Design Tic-Tac-Toe with O(1) win detection.

**🟢 Polished answer:**

**Requirements:** N × N board, two players, alternate turns, detect win or draw, reject invalid moves.

**O(1) trick:** keep a counter for each row, each column and both diagonals. Add +1 for player X and -1 for player O. A player wins when any counter reaches +N or -N.

```java
class TicTacToe {
    private final int n;
    private final int[][] board;          // 0 empty, 1 = X, -1 = O
    private final int[] rows, cols;
    private int diag, anti, moves, turn = 1;
    private boolean over;

    TicTacToe(int n) {
        this.n = n;
        board = new int[n][n];
        rows = new int[n];
        cols = new int[n];
    }

    String move(int r, int c) {
        if (over) throw new IllegalStateException("game over");
        if (r < 0 || c < 0 || r >= n || c >= n || board[r][c] != 0)
            throw new IllegalArgumentException("invalid move");

        int player = turn;
        board[r][c] = player;
        moves++;
        rows[r] += player;
        cols[c] += player;
        if (r == c) diag += player;
        if (r + c == n - 1) anti += player;

        if (Math.abs(rows[r]) == n || Math.abs(cols[c]) == n
                || Math.abs(diag) == n || Math.abs(anti) == n) {
            over = true;
            return player == 1 ? "X wins" : "O wins";
        }
        if (moves == n * n) { over = true; return "draw"; }
        turn = -turn;
        return "continue";
    }
}
```

**Extensions**

- More than 2 players: one counter array per player.
- "K in a row" on a big board: a `WinStrategy` that scans outward from the last move in 4 directions.
- Bot player: a `Player` interface with `nextMove(board)`.
- Undo: keep a stack of moves and reverse the counters.

**🟠 TL;DR:**

> Signed counters for rows, columns and diagonals give O(1) win checks.

**🟣 Key mappings:**

- Win rule variants → Strategy
- Human vs bot → polymorphic `Player`
- Undo → Command / move stack
- O(n) scan → O(1) counters

---

### 🔵 Q17: Design an ATM.

**🟢 Polished answer:**

**Requirements**

- Insert card, verify PIN, check balance, withdraw, deposit.
- Dispense notes of available denominations.
- Never lose money or debit without dispensing.

**Entities:** `ATM`, `Card`, `Account`, `BankService` (interface to the bank), `CashDispenser`, `ATMState`, `Transaction`.

**States:** `IDLE → CARD_INSERTED → AUTHENTICATED → TRANSACTION → IDLE`.

**Cash dispensing with Chain of Responsibility**

```java
class NoteHandler {
    private final int value;
    private final int count;
    private final NoteHandler next;

    NoteHandler(int value, int count, NoteHandler next) {
        this.value = value;
        this.count = count;
        this.next = next;
    }

    // fills the plan; returns false if the amount cannot be made
    boolean plan(int amount, Map<Integer, Integer> out) {
        int max = Math.min(amount / value, count);
        for (int use = max; use >= 0; use--) {
            int rest = amount - use * value;
            boolean ok = rest == 0 || (next != null && next.plan(rest, out));
            if (ok) {
                if (use > 0) out.put(value, use);
                return true;
            }
        }
        return false;
    }
}
```

The backtracking matters: with limited notes, a pure greedy choice can fail even when a valid combination exists (for example 600 from one 500 and three 200s).

**Safe withdrawal order**

1. Plan the notes (no money moves yet).
2. Ask the bank to **hold or debit** with a unique transaction ID.
3. Dispense.
4. Confirm; if the dispense fails, **reverse** the debit.

**Security points:** never store or log the PIN, let the bank verify it, block the card after repeated failures, keep an audit log.

**🟠 TL;DR:**

> State pattern for the session, Chain of Responsibility for notes, and debit with reversal for safety.

**🟣 Key mappings:**

- Session steps → State
- Denominations → Chain of Responsibility
- Bank integration → interface / Adapter
- Failure after debit → compensating transaction
- Retries → idempotency key

---

### 🔵 Q18: Design a Notification Service (email, SMS, push).

**🟢 Polished answer:**

**Requirements**

- Send through multiple channels.
- Respect user preferences and templates.
- Retry failures, avoid duplicates, support priority.

**Design**

- `NotificationChannel` interface, one implementation per channel (**Strategy**).
- `ChannelRegistry` or factory to look up channels.
- `PreferenceService` decides which channels a user wants.
- A queue decouples the caller from slow providers.

```java
enum ChannelType { EMAIL, SMS, PUSH }

record Notification(String id, String userId, String message) {}

interface NotificationChannel {
    ChannelType type();
    void send(Notification n);
}

class NotificationService {
    private final Map<ChannelType, NotificationChannel> channels = new EnumMap<>(ChannelType.class);
    private final Function<String, Set<ChannelType>> preferences;
    private final Set<String> delivered = ConcurrentHashMap.newKeySet();

    NotificationService(List<NotificationChannel> list, Function<String, Set<ChannelType>> preferences) {
        list.forEach(c -> channels.put(c.type(), c));
        this.preferences = preferences;
    }

    void notify(Notification n) {
        for (ChannelType type : preferences.apply(n.userId())) {
            String key = n.id() + ":" + type;
            if (!delivered.add(key)) continue;           // already sent
            try {
                channels.get(type).send(n);
            } catch (RuntimeException e) {
                delivered.remove(key);                   // allow a retry
                System.err.println("retry later: " + key);
            }
        }
    }
}
```

**Production concerns**

- Retries with exponential backoff, then a **dead-letter queue**.
- Separate queues per priority, so OTPs are not stuck behind marketing messages.
- Fallback provider (**Adapter** per vendor).
- Rate limits per user and per provider.
- Deduplication store with a TTL (the in-memory set here is for one process only).

**🟠 TL;DR:**

> One interface per channel, preferences decide routing, a queue with retries and idempotency handles reliability.

**🟣 Key mappings:**

- Channels → Strategy
- Vendor SDKs → Adapter
- Channel creation → Factory
- Event triggers → Observer / Pub-Sub
- Extra behaviour (retry, logging) → Decorator

---

### 🔵 Q19: Design a Logger framework.

**🟢 Polished answer:**

**Requirements**

- Levels: DEBUG, INFO, WARN, ERROR.
- Configurable minimum level.
- Multiple destinations (console, file) and formats.
- Thread safe and low overhead.

**Design:** `Logger` → `Formatter` + list of `Appender`s.

```java
enum Level { DEBUG, INFO, WARN, ERROR }

record LogEvent(Instant time, Level level, String thread, String message) {}

interface Formatter { String format(LogEvent e); }

interface Appender { void append(String line); }

class ConsoleAppender implements Appender {
    public synchronized void append(String line) { System.out.println(line); }
}

class Logger {
    private volatile Level threshold;
    private final Formatter formatter;
    private final List<Appender> appenders = new CopyOnWriteArrayList<>();

    Logger(Level threshold, Formatter formatter) {
        this.threshold = threshold;
        this.formatter = formatter;
    }

    void addAppender(Appender a) { appenders.add(a); }
    void setThreshold(Level level) { threshold = level; }

    void log(Level level, Supplier<String> message) {
        if (level.ordinal() < threshold.ordinal()) return;   // message never built
        LogEvent e = new LogEvent(Instant.now(), level, Thread.currentThread().getName(), message.get());
        String line = formatter.format(e);
        appenders.forEach(a -> a.append(line));
    }
}
```

**Follow-ups**

- **Async logging:** an appender that puts lines on a bounded `BlockingQueue`, drained by one writer thread. Decide whether to block or drop when full, and flush on shutdown.
- **File rotation** by size or date.
- **Singleton?** A `LoggerFactory` that caches loggers by name is better than one global instance.
- **Masking** of passwords and card numbers.

**🟠 TL;DR:**

> Level filter, formatter, and pluggable appenders; go async with a bounded queue when I/O is slow.

**🟣 Key mappings:**

- Destinations → Strategy / Observer-like appender list
- Level handlers → Chain of Responsibility (classic variant)
- Async write → Producer-Consumer
- Logger lookup → Factory + registry

---

### 🔵 Q20: How do you implement a thread-safe Singleton? What are its drawbacks?

**🟢 Polished answer:**

**1. Enum (simplest and safest)**

```java
enum ConfigRegistry {
    INSTANCE;
    private final Map<String, String> values = new ConcurrentHashMap<>();
    String get(String key) { return values.get(key); }
}
```

Handles serialization and reflection attacks for you.

**2. Initialization-on-demand holder (lazy, no locking code)**

```java
class ConnectionManager {
    private ConnectionManager() {}

    private static class Holder {
        static final ConnectionManager INSTANCE = new ConnectionManager();
    }

    static ConnectionManager get() { return Holder.INSTANCE; }
}
```

The JVM guarantees that class initialization is thread safe.

**3. Double-checked locking**

```java
class Cache {
    private static volatile Cache instance;          // volatile is mandatory
    private Cache() {}

    static Cache get() {
        Cache local = instance;
        if (local == null) {
            synchronized (Cache.class) {
                local = instance;
                if (local == null) instance = local = new Cache();
            }
        }
        return local;
    }
}
```

Without `volatile`, another thread may see a reference to a partly constructed object.

**Drawbacks**

- Hidden global dependency.
- Hard to mock and test.
- Shared mutable state between tests.
- One instance per class loader, **not** one per cluster.

**Better alternative:** create one instance at startup and **inject** it. A DI container does this for you.

**🟠 TL;DR:**

> Use enum or holder idiom; double-checked locking needs `volatile`. Prefer injecting one instance over global access.

**🟣 Key mappings:**

- Serialization-safe → enum
- Lazy without locks → holder idiom
- Lazy with arguments → double-checked locking
- Testability → dependency injection

---

### 🔵 Q21: Strategy vs State vs Template Method: how are they different?

**🟢 Polished answer:**

| | Strategy | State | Template Method |
|---|---|---|---|
| Intent | Swap an algorithm | Change behaviour as status changes | Fix the steps, vary some of them |
| Mechanism | Composition | Composition | Inheritance |
| Who chooses | Client or configuration | The states or the context | The subclass |
| Implementations know each other? | No | Often yes (they trigger transitions) | No |
| Changes at runtime? | Can | Usually does | No |

**Strategy vs State:** the class diagrams look almost identical. The difference is **intent**. A sorting strategy does not decide what the next strategy is. A `HasMoney` state does decide that the next state is `Idle`.

```java
abstract class DataImporter {
    final void run() {          // Template Method: fixed skeleton
        String raw = read();
        String parsed = parse(raw);
        save(parsed);
    }

    abstract String read();
    abstract String parse(String raw);

    void save(String data) { System.out.println("saved " + data); }
}
```

**Choosing**

- "Payment by card or UPI" → Strategy.
- "Order is created, paid, shipped" → State.
- "Every report is fetch, transform, export" → Template Method.

**🟠 TL;DR:**

> Strategy = choose how. State = behaviour by status. Template Method = same skeleton, different steps.

**🟣 Key mappings:**

- Algorithm family → Strategy
- Lifecycle → State
- Workflow skeleton → Template Method
- Composition vs inheritance → Strategy/State vs Template

---

### 🔵 Q22: Design a Chess game.

**🟢 Polished answer:**

**Requirements:** two players, legal move validation per piece, turns, capture, check, checkmate, stalemate. Clarify whether castling, en passant and promotion are needed.

**Entities:** `Game`, `Board`, `Cell`/`Position`, `Piece` (King, Queen, Rook, Bishop, Knight, Pawn), `Player`, `Move`.

```java
enum Color { WHITE, BLACK }

record Position(int row, int col) {}

abstract class Piece {
    final Color color;
    Piece(Color color) { this.color = color; }
    abstract boolean canMove(Board board, Position from, Position to);
}

class Board {
    private final Piece[][] cells = new Piece[8][8];

    Piece at(Position p) { return cells[p.row()][p.col()]; }
    void set(Position p, Piece piece) { cells[p.row()][p.col()] = piece; }

    boolean pathClear(Position a, Position b) {
        int dr = Integer.signum(b.row() - a.row()), dc = Integer.signum(b.col() - a.col());
        for (int r = a.row() + dr, c = a.col() + dc; r != b.row() || c != b.col(); r += dr, c += dc) {
            if (cells[r][c] != null) return false;
        }
        return true;
    }
}

class Rook extends Piece {
    Rook(Color c) { super(c); }

    boolean canMove(Board board, Position from, Position to) {
        boolean straight = (from.row() == to.row()) ^ (from.col() == to.col());
        Piece target = board.at(to);
        return straight && board.pathClear(from, to) && (target == null || target.color != color);
    }
}
```

**Move validation pipeline**

1. Correct player's turn and own piece.
2. Piece-specific geometry and clear path.
3. Simulate the move; reject if own king is in check.
4. Apply, record in history, check for mate or stalemate.

**Checkmate:** the king is in check **and** no legal move removes the check. Stalemate: not in check but no legal move.

**Patterns:** Command for moves and undo, Factory for board setup.

**🟠 TL;DR:**

> Polymorphic pieces own movement rules; the `Game` owns turn, check and end-of-game rules.

**🟣 Key mappings:**

- Piece behaviour → polymorphism
- Move history / undo → Command, Memento
- Setup → Factory
- Game status → State or enum

---

### 🔵 Q23: Design a ride-sharing service (Uber/Ola).

**🟢 Polished answer:**

**Requirements**

- Rider requests a trip; system matches an available nearby driver.
- Trip lifecycle and fare calculation.
- One driver cannot be assigned to two riders.

**Entities:** `Rider`, `Driver`, `Vehicle`, `Trip`, `Location`, `MatchingStrategy`, `FareStrategy`.

**Trip states:** `REQUESTED → ASSIGNED → ARRIVED → STARTED → COMPLETED`, with `CANCELLED` from early states.

```java
record Location(double x, double y) {
    double distanceTo(Location o) { return Math.hypot(x - o.x, y - o.y); }
}

class Driver {
    final String id;
    volatile Location location;
    private final AtomicBoolean available = new AtomicBoolean(true);

    Driver(String id, Location location) { this.id = id; this.location = location; }

    boolean isAvailable() { return available.get(); }
    boolean tryClaim() { return available.compareAndSet(true, false); }
    void release() { available.set(true); }
}

interface MatchingStrategy {
    Optional<Driver> match(Collection<Driver> drivers, Location pickup);
}

class NearestDriver implements MatchingStrategy {
    public Optional<Driver> match(Collection<Driver> drivers, Location pickup) {
        return drivers.stream()
            .filter(Driver::isAvailable)
            .sorted(Comparator.comparingDouble((Driver d) -> d.location.distanceTo(pickup)))
            .filter(Driver::tryClaim)       // skips drivers claimed by another request
            .findFirst();
    }
}
```

**Follow-ups**

- **Scale of search:** use a grid, geohash or quadtree instead of scanning all drivers.
- **Surge pricing:** a `FareStrategy` decorator or multiplier.
- **Driver rejects or times out:** release and try the next candidate.
- **Live tracking:** Observer / publish-subscribe.

**🟠 TL;DR:**

> Matching and fare are strategies, trip is a state machine, and the driver is claimed with compare-and-set.

**🟣 Key mappings:**

- Matching → Strategy
- Fare and surge → Strategy / Decorator
- Trip lifecycle → State
- Double assignment → CAS
- Nearby search → geohash / quadtree

---

### 🔵 Q24: Implement a bounded blocking queue (Producer-Consumer).

**🟢 Polished answer:**

**Behaviour:** producers wait when the queue is full; consumers wait when it is empty.

```java
class BoundedBlockingQueue<T> {
    private final Deque<T> items = new ArrayDeque<>();
    private final int capacity;
    private final ReentrantLock lock = new ReentrantLock();
    private final Condition notFull = lock.newCondition();
    private final Condition notEmpty = lock.newCondition();

    BoundedBlockingQueue(int capacity) { this.capacity = capacity; }

    void put(T item) throws InterruptedException {
        lock.lockInterruptibly();
        try {
            while (items.size() == capacity) notFull.await();   // while, not if
            items.addLast(item);
            notEmpty.signal();
        } finally {
            lock.unlock();
        }
    }

    T take() throws InterruptedException {
        lock.lockInterruptibly();
        try {
            while (items.isEmpty()) notEmpty.await();
            T item = items.removeFirst();
            notFull.signal();
            return item;
        } finally {
            lock.unlock();
        }
    }
}
```

**Why these details matter**

- **`while` not `if`:** threads can wake up spuriously, or another thread may take the slot first.
- **Two conditions:** wakes only the right kind of thread.
- **`finally`:** the lock is released even on exceptions.
- **`await` releases the lock** while sleeping and reacquires it on wake.

**With `synchronized`:** use `wait()` and `notifyAll()`.

**Shutdown:** send a "poison pill" item per consumer, or interrupt the threads.

**In real code:** use `ArrayBlockingQueue` or `LinkedBlockingQueue`.

**🟠 TL;DR:**

> One lock, two conditions, wait in a loop, signal after every change.

**🟣 Key mappings:**

- Full queue → `notFull.await()`
- Empty queue → `notEmpty.await()`
- Back-pressure → bounded capacity
- Used in → loggers, thread pools, message queues

---

### 🔵 Q25: Design a Library Management System.

**🟢 Polished answer:**

**Requirements**

- Search books by title, author, ISBN.
- Borrow, return, reserve; limit books per member; fines for late return.
- Librarian manages inventory.

**Key modelling insight:** separate **`Book`** (title, author, ISBN) from **`BookCopy`** (barcode, status). Members borrow a copy, not a title.

```java
enum CopyStatus { AVAILABLE, LOANED, RESERVED, LOST }

record Book(String isbn, String title, String author) {}

class BookCopy {
    final String barcode;
    final Book book;
    CopyStatus status = CopyStatus.AVAILABLE;
    BookCopy(String barcode, Book book) { this.barcode = barcode; this.book = book; }
}

record Loan(BookCopy copy, String memberId, LocalDate due) {}

class LendingService {
    private static final int MAX_LOANS = 5;
    private final Map<String, Loan> loansByBarcode = new HashMap<>();

    synchronized Loan checkout(BookCopy copy, String memberId) {
        long count = loansByBarcode.values().stream().filter(l -> l.memberId().equals(memberId)).count();
        if (count >= MAX_LOANS) throw new IllegalStateException("loan limit reached");
        if (copy.status != CopyStatus.AVAILABLE) throw new IllegalStateException("not available");
        copy.status = CopyStatus.LOANED;
        Loan loan = new Loan(copy, memberId, LocalDate.now().plusDays(14));
        loansByBarcode.put(copy.barcode, loan);
        return loan;
    }

    synchronized long returnCopy(String barcode, LocalDate today, long finePerDay) {
        Loan loan = loansByBarcode.remove(barcode);
        if (loan == null) throw new IllegalArgumentException("no active loan");
        loan.copy().status = CopyStatus.AVAILABLE;
        return Math.max(0, ChronoUnit.DAYS.between(loan.due(), today)) * finePerDay;
    }
}
```

**Extensions**

- Reservation queue per ISBN (FIFO); on return, mark `RESERVED` and notify the next member.
- `FineStrategy` for member types.
- Search with in-memory indexes: title → books, author → books.

**🟠 TL;DR:**

> Book is metadata, BookCopy is the physical item, Loan links a copy to a member.

**🟣 Key mappings:**

- Title vs item → `Book` / `BookCopy`
- Fines → Strategy
- "Book is available" alert → Observer
- Search → index maps / Repository

---

# 🟡 TOP 50 (Q26 – Q50)

---

### 🔵 Q26: Design an in-memory Publish-Subscribe system (message queue like Kafka).

**🟢 Polished answer:**

**Requirements:** create topics, publish, subscribe, ordered delivery per topic, slow consumers must not block others, replay.

**Core idea:** a topic is an **append-only log**, and each consumer group keeps its own **offset**.

```java
class Topic {
    private final List<String> log = new ArrayList<>();
    private final Map<String, Integer> offsets = new HashMap<>();

    synchronized void publish(String message) {
        log.add(message);
        notifyAll();
    }

    synchronized String poll(String group) throws InterruptedException {
        while (offsets.getOrDefault(group, 0) >= log.size()) wait();
        int offset = offsets.getOrDefault(group, 0);
        offsets.put(group, offset + 1);
        return log.get(offset);
    }

    synchronized void seek(String group, int offset) {
        if (offset < 0 || offset > log.size()) throw new IllegalArgumentException("bad offset");
        offsets.put(group, offset);
        notifyAll();
    }
}
```

**Discussion points**

- **Partitions** allow parallelism; ordering is only guaranteed within a partition.
- **Delivery semantics:** commit offset before processing = at-most-once; after processing = at-least-once. The code above commits on read, so it is at-most-once. Add an explicit `ack` for at-least-once.
- **Push vs pull:** pull gives natural back-pressure.
- **Retention:** trim old entries and store a base offset.
- **Poison messages:** retry limit, then dead-letter topic.

**🟠 TL;DR:**

> Append-only log per topic plus an offset per consumer group; acknowledgement timing decides delivery guarantees.

**🟣 Key mappings:**

- Pub-Sub → Observer at system level
- Replay → offsets
- Parallelism → partitions
- At-least-once → ack after processing + idempotent consumer

---

### 🔵 Q27: Design an in-memory key-value store with TTL and transactions.

**🟢 Polished answer:**

**Requirements:** `set`, `get`, `delete`, expiry per key, `begin`, `commit`, `rollback` (nested).

**Approach**

- Main map: key → (value, expiry).
- **Lazy expiry** on read, plus an optional periodic sweeper.
- Transactions as a **stack of undo logs**.

```java
class KVStore {
    private record Entry(String value, long expiresAt) {}

    private final Map<String, Entry> data = new HashMap<>();
    private final Deque<Map<String, Optional<Entry>>> undo = new ArrayDeque<>();

    synchronized void set(String key, String value, long ttlMillis) {
        remember(key);
        data.put(key, new Entry(value, System.currentTimeMillis() + ttlMillis));
    }

    synchronized void delete(String key) {
        remember(key);
        data.remove(key);
    }

    synchronized String get(String key) {
        Entry e = data.get(key);
        if (e == null || e.expiresAt() <= System.currentTimeMillis()) return null;
        return e.value();
    }

    synchronized void begin() { undo.push(new HashMap<>()); }

    synchronized void rollback() {
        if (undo.isEmpty()) throw new IllegalStateException("no transaction");
        undo.pop().forEach((k, old) -> {
            if (old.isPresent()) data.put(k, old.get());
            else data.remove(k);
        });
    }

    synchronized void commit() {
        if (undo.isEmpty()) throw new IllegalStateException("no transaction");
        Map<String, Optional<Entry>> top = undo.pop();
        if (!undo.isEmpty()) top.forEach(undo.peek()::putIfAbsent);   // merge into parent
    }

    private void remember(String key) {
        if (!undo.isEmpty()) undo.peek().putIfAbsent(key, Optional.ofNullable(data.get(key)));
    }
}
```

**Limitation to state:** this is one shared transaction stack with no isolation between clients. Real isolation needs per-session buffers or MVCC (multi-version concurrency control).

**🟠 TL;DR:**

> HashMap with lazy expiry; transactions are a stack of "previous value" logs.

**🟣 Key mappings:**

- Expiry → lazy check + sweeper
- Rollback → undo log / Memento
- Persistence → write-ahead log
- Isolation → MVCC

---

### 🔵 Q28: Design a Task / Job Scheduler.

**🟢 Polished answer:**

**Requirements:** run a task at a given time, repeat periodically, cancel, use a pool of workers, survive task failures.

**Structure:** a **delay queue** ordered by next run time, plus worker threads.

```java
class Job implements Delayed {
    final Runnable task;
    final long periodMillis;           // 0 means run once
    volatile boolean cancelled;
    private final long runAt;

    Job(Runnable task, long delayMillis, long periodMillis) {
        this.task = task;
        this.periodMillis = periodMillis;
        this.runAt = System.currentTimeMillis() + delayMillis;
    }

    public long getDelay(TimeUnit unit) {
        return unit.convert(runAt - System.currentTimeMillis(), TimeUnit.MILLISECONDS);
    }

    public int compareTo(Delayed other) {
        return Long.compare(runAt, ((Job) other).runAt);
    }
}

class Scheduler {
    private final DelayQueue<Job> queue = new DelayQueue<>();
    private final ExecutorService workers = Executors.newFixedThreadPool(4);

    void submit(Job job) { queue.put(job); }

    void start() {
        Thread dispatcher = new Thread(() -> {
            try {
                while (true) {
                    Job job = queue.take();
                    if (!job.cancelled) workers.execute(() -> execute(job));
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });
        dispatcher.start();
    }

    private void execute(Job job) {
        try { job.task.run(); }
        catch (RuntimeException e) { System.err.println("job failed: " + e.getMessage()); }
        if (job.periodMillis > 0 && !job.cancelled) {
            Job next = new Job(job.task, job.periodMillis, job.periodMillis);
            queue.put(next);
        }
    }
}
```

**Follow-ups**

- A real `cancel` should use a job ID and a handle that stays valid across repeats.
- **Dependencies:** a DAG with topological order.
- **Persistence:** store jobs in a database so restarts do not lose them.
- **Distributed:** workers claim rows with `SELECT ... FOR UPDATE SKIP LOCKED` or a lease.

**🟠 TL;DR:**

> Min-heap by run time (`DelayQueue`) feeding a worker pool; reschedule periodic jobs after they run.

**🟣 Key mappings:**

- Time ordering → priority queue
- Task object → Command
- Dependencies → DAG
- Recurrence rules → Strategy

---

### 🔵 Q29: Design a food delivery system (Swiggy/Zomato).

**🟢 Polished answer:**

**Actors:** customer, restaurant, delivery partner.

**Entities:** `Restaurant`, `Menu`, `MenuItem`, `Cart`, `Order`, `OrderItem`, `DeliveryPartner`, `Payment`.

**Order lifecycle:** `PLACED → ACCEPTED → PREPARING → PICKED_UP → DELIVERED`, or `CANCELLED` before pickup.

```java
enum OrderStatus {
    PLACED, ACCEPTED, PREPARING, PICKED_UP, DELIVERED, CANCELLED;

    Set<OrderStatus> next() {
        return switch (this) {
            case PLACED -> Set.of(ACCEPTED, CANCELLED);
            case ACCEPTED -> Set.of(PREPARING, CANCELLED);
            case PREPARING -> Set.of(PICKED_UP, CANCELLED);
            case PICKED_UP -> Set.of(DELIVERED);
            default -> Set.of();
        };
    }
}

class FoodOrder {
    private OrderStatus status = OrderStatus.PLACED;

    synchronized void moveTo(OrderStatus target) {
        if (!status.next().contains(target))
            throw new IllegalStateException(status + " cannot move to " + target);
        status = target;
    }
}
```

**Key decisions**

- **Snapshot prices** in `OrderItem`; menu price changes must not alter past orders.
- One cart holds items from **one restaurant** (confirm this rule).
- `PartnerAssignmentStrategy`: nearest, least loaded, batching.
- `PricingStrategy`: items + delivery fee + tax - coupon.
- Observer to notify all three actors on status changes.

**🟠 TL;DR:**

> Order state machine at the centre, strategies for assignment and pricing, price snapshot in order lines.

**🟣 Key mappings:**

- Status rules → State / transition table
- Partner assignment → Strategy
- Notifications → Observer
- Price history → snapshot

---

### 🔵 Q30: Design a Hotel Booking system.

**🟢 Polished answer:**

**Requirements:** search by city and dates, book a room type, cancel, no overbooking.

**Modelling choice:** book a **room type** for a date range, and assign the physical room at check-in.

**Overlap rule:** two date ranges `[in, out)` overlap if `in1 < out2` and `in2 < out1`. Check-out day is free for a new check-in.

```java
class RoomTypeInventory {
    private final int totalRooms;
    private final Map<LocalDate, Integer> booked = new HashMap<>();

    RoomTypeInventory(int totalRooms) { this.totalRooms = totalRooms; }

    synchronized boolean reserve(LocalDate in, LocalDate out) {
        if (!in.isBefore(out)) throw new IllegalArgumentException("invalid range");
        for (LocalDate d = in; d.isBefore(out); d = d.plusDays(1)) {
            if (booked.getOrDefault(d, 0) >= totalRooms) return false;
        }
        for (LocalDate d = in; d.isBefore(out); d = d.plusDays(1)) {
            booked.merge(d, 1, Integer::sum);
        }
        return true;
    }
}
```

**Discussion**

- In a database: one inventory row per (hotel, room type, date), updated in a transaction with `booked < total`.
- Pending payment holds expire.
- `PricingStrategy` for season and weekend; `CancellationPolicy` for refunds.
- Deliberate overbooking is a business rule, so keep the limit configurable.

**🟠 TL;DR:**

> Track inventory per room type per date and reserve all nights atomically.

**🟣 Key mappings:**

- Date overlap → half-open ranges
- Rates → Strategy
- Refunds → policy object
- Concurrency → transaction / conditional update

---

### 🔵 Q31: Design a shopping cart and order management system (e-commerce).

**🟢 Polished answer:**

**Entities:** `Product`, `Cart`, `CartItem`, `Order`, `OrderLine`, `Inventory`, `Payment`, `Shipment`.

**Checkout flow**

1. Validate cart and re-read current prices.
2. **Reserve** inventory with an expiry.
3. Create the order as `PENDING_PAYMENT`.
4. Take payment with an idempotency key.
5. Success: confirm the reservation. Failure or timeout: release it.

```java
class Cart {
    private final Map<String, Integer> items = new LinkedHashMap<>();

    void add(String sku, int qty) {
        if (qty <= 0) throw new IllegalArgumentException("qty must be positive");
        items.merge(sku, qty, Integer::sum);
    }

    void remove(String sku) { items.remove(sku); }

    long total(Function<String, Long> pricePaise) {
        return items.entrySet().stream()
                    .mapToLong(e -> pricePaise.apply(e.getKey()) * e.getValue())
                    .sum();
    }
}
```

**Trade-offs**

- Reserve at checkout, not at "add to cart", or stock gets locked by idle users.
- Across services use a **Saga**: each step has a compensating action.
- Discounts form a pipeline of rules.
- `Order` is immutable in its lines; only status changes.

**🟠 TL;DR:**

> Cart is mutable intent; order is a snapshot. Reserve, pay, confirm or release.

**🟣 Key mappings:**

- Discounts → Strategy / Chain
- Order lifecycle → State
- Multi-service consistency → Saga
- Duplicate clicks → idempotency key

---

### 🔵 Q32: Design a payment processing system. How do you guarantee a user is not charged twice?

**🟢 Polished answer:**

**Requirements:** multiple providers, multiple methods, retries, refunds, audit trail.

**Idempotency:** the client sends a unique key per logical payment. The server stores the key with the result; a repeat returns the stored result.

```java
record PaymentRequest(String idempotencyKey, long amountPaise) {}

record PaymentResult(String status, String providerRef) {}

interface PaymentGateway { PaymentResult charge(PaymentRequest request); }

class PaymentService {
    private final PaymentGateway gateway;
    private final Map<String, CompletableFuture<PaymentResult>> results = new ConcurrentHashMap<>();

    PaymentService(PaymentGateway gateway) { this.gateway = gateway; }

    PaymentResult pay(PaymentRequest request) {
        CompletableFuture<PaymentResult> mine = new CompletableFuture<>();
        CompletableFuture<PaymentResult> existing = results.putIfAbsent(request.idempotencyKey(), mine);
        if (existing != null) return existing.join();        // same key: same answer
        try {
            mine.complete(gateway.charge(request));          // no map lock during network call
        } catch (RuntimeException e) {
            mine.complete(new PaymentResult("UNKNOWN", null));
        }
        return mine.join();
    }
}
```

**Important points**

- A **timeout is not a failure**. Mark it `UNKNOWN`, then query the provider or wait for the webhook.
- In production, store keys in a database with a **unique constraint**, and check that a repeated key has the same request body.
- Keep an append-only **ledger**.
- **Adapter** per provider; **Factory** or routing strategy to choose one.

**🟠 TL;DR:**

> Idempotency key with a unique constraint, explicit `UNKNOWN` state, reconciliation with the provider.

**🟣 Key mappings:**

- Providers → Adapter + Strategy
- Duplicate requests → idempotency key
- Payment status → State
- History → ledger

---

### 🔵 Q33: Design an in-memory file system.

**🟢 Polished answer:**

**Operations:** `mkdir`, `createFile`, `read`, `write`, `ls`, `delete`, `move`.

**Pattern:** **Composite**. Files and directories share one base type, so tree operations are uniform.

```java
abstract class FsNode {
    final String name;
    FsNode(String name) { this.name = name; }
    abstract long size();
}

class FileNode extends FsNode {
    private final StringBuilder content = new StringBuilder();
    FileNode(String name) { super(name); }
    void append(String text) { content.append(text); }
    long size() { return content.length(); }
}

class Directory extends FsNode {
    private final Map<String, FsNode> children = new TreeMap<>();
    Directory(String name) { super(name); }

    void add(FsNode node) {
        if (children.putIfAbsent(node.name, node) != null)
            throw new IllegalArgumentException("already exists: " + node.name);
    }

    FsNode child(String name) { return children.get(name); }
    List<String> ls() { return List.copyOf(children.keySet()); }
    long size() { return children.values().stream().mapToLong(FsNode::size).sum(); }
}
```

**Follow-ups**

- **Path resolution:** split on `/` and walk the tree.
- **`move`:** reject moving a directory into its own subtree.
- **Search by name or extension:** `Specification` filters or Visitor.
- **Concurrency:** a read-write lock per file system is simplest; per-node locks need a fixed ordering.
- **Permissions:** Proxy.

**🟠 TL;DR:**

> Composite tree of `FsNode`; directories hold children in a sorted map.

**🟣 Key mappings:**

- File/folder uniformity → Composite
- Traversal and search → Visitor / Specification
- Access control → Proxy
- Sorted `ls` → `TreeMap`

---

### 🔵 Q34: Simple Factory vs Factory Method vs Abstract Factory?

**🟢 Polished answer:**

| Type | What it is | Use when |
|---|---|---|
| Simple Factory (idiom) | One method with a type switch or registry | Small, stable set of types |
| Factory Method | Subclasses decide which product to create | A framework has a flow but the product varies |
| Abstract Factory | Creates a **family** of related products | Products must match each other |

```java
interface Button { String render(); }
interface Checkbox { String render(); }

interface UiFactory {                 // Abstract Factory
    Button button();
    Checkbox checkbox();
}

class DarkUiFactory implements UiFactory {
    public Button button() { return () -> "dark button"; }
    public Checkbox checkbox() { return () -> "dark checkbox"; }
}

abstract class Dialog {
    abstract Button createButton();               // Factory Method
    String show() { return createButton().render(); }
}
```

**Trade-off:** Abstract Factory makes adding a **new family** easy, but adding a **new product type** means changing every factory.

**Avoiding the switch:** register suppliers in a map, so a new type is one registration.

**🟠 TL;DR:**

> Factory Method creates one product through overriding; Abstract Factory creates matching families.

**🟣 Key mappings:**

- Type string → Simple Factory / registry
- Framework hook → Factory Method
- Themes, cloud providers, database drivers → Abstract Factory
- Client independence → DIP

---

### 🔵 Q35: Implement the Observer pattern. What can go wrong?

**🟢 Polished answer:**

```java
interface StockObserver { void onPrice(String symbol, long price); }

class StockTicker {
    private final List<StockObserver> observers = new CopyOnWriteArrayList<>();

    Runnable subscribe(StockObserver o) {
        observers.add(o);
        return () -> observers.remove(o);          // unsubscribe handle
    }

    void publish(String symbol, long price) {
        for (StockObserver o : observers) {
            try { o.onPrice(symbol, price); }
            catch (RuntimeException e) { System.err.println("observer failed: " + e.getMessage()); }
        }
    }
}
```

**Push vs pull:** push sends the data with the event; pull sends a signal and the observer reads what it needs.

**Common problems**

- **Memory leaks** when observers never unsubscribe.
- One **slow or failing** observer delays the rest.
- **Ordering** between observers should not be relied upon.
- **Cascading updates** and loops.
- Concurrent modification while iterating (solved here with copy-on-write).

**Fixes:** unsubscribe handles, try/catch per observer, async dispatch with an executor.

**Observer vs Pub-Sub:** in Observer the subject knows its observers; in Pub-Sub a broker sits between them.

**🟠 TL;DR:**

> Subject keeps a list of listeners; isolate failures, allow unsubscribe, go async if slow.

**🟣 Key mappings:**

- UI events, price alerts → Observer
- Broker in between → Pub-Sub
- Read-heavy listener list → `CopyOnWriteArrayList`
- Leak prevention → unsubscribe

---

### 🔵 Q36: Explain the Decorator pattern with an example.

**🟢 Polished answer:**

**Intent:** add responsibilities to an object at runtime by wrapping it in objects with the same interface.

**Problem it solves:** subclassing every combination (`CheeseOlivePizza`, `CheesePizza`...) explodes.

```java
interface Pizza { int cost(); String description(); }

class Margherita implements Pizza {
    public int cost() { return 200; }
    public String description() { return "Margherita"; }
}

abstract class Topping implements Pizza {
    protected final Pizza base;
    Topping(Pizza base) { this.base = base; }
}

class Cheese extends Topping {
    Cheese(Pizza base) { super(base); }
    public int cost() { return base.cost() + 50; }
    public String description() { return base.description() + ", cheese"; }
}

class Olives extends Topping {
    Olives(Pizza base) { super(base); }
    public int cost() { return base.cost() + 30; }
    public String description() { return base.description() + ", olives"; }
}
```

Usage: `Pizza p = new Olives(new Cheese(new Margherita()));` costs 280.

**Real uses:** `BufferedReader(new FileReader(...))`, adding logging, caching, retry or metrics around a service.

**Drawbacks:** many small objects, order can matter, harder debugging, identity checks fail on wrapped objects.

**🟠 TL;DR:**

> Same interface, wrap and add behaviour, stack in any combination.

**🟣 Key mappings:**

- Toppings, add-ons → Decorator
- Java I/O streams → Decorator
- Cross-cutting concerns → Decorator
- OCP → add features without editing the base

---

### 🔵 Q37: When would you use the Builder pattern?

**🟢 Polished answer:**

**Use it when** an object has many fields, several optional ones, needs validation, and should be immutable.

**Problem:** telescoping constructors like `new Request(url, null, null, 30, true)` are unreadable and error-prone.

```java
class HttpCall {
    private final String url;
    private final String method;
    private final int timeoutMillis;

    private HttpCall(Builder b) {
        url = b.url;
        method = b.method;
        timeoutMillis = b.timeoutMillis;
    }

    static Builder builder(String url) { return new Builder(url); }

    static class Builder {
        private final String url;                 // required
        private String method = "GET";            // optional with default
        private int timeoutMillis = 3000;

        private Builder(String url) { this.url = url; }
        Builder method(String m) { method = m; return this; }
        Builder timeout(int ms) { timeoutMillis = ms; return this; }

        HttpCall build() {
            if (url == null || url.isBlank()) throw new IllegalStateException("url required");
            if (timeoutMillis <= 0) throw new IllegalStateException("timeout must be positive");
            return new HttpCall(this);
        }
    }
}
```

**Builder vs Factory:** Factory decides **which** class to create; Builder controls **how** one complex object is assembled.

**When not to:** two or three required fields. Use a constructor or a `record`.

**🟠 TL;DR:**

> Fluent, step-by-step construction with validation for immutable objects with many optional fields.

**🟣 Key mappings:**

- Many optional params → Builder
- Immutability → `final` fields
- Validation → `build()`
- Which type → Factory, how to assemble → Builder

---

### 🔵 Q38: Adapter vs Facade vs Proxy vs Decorator?

**🟢 Polished answer:**

All four wrap something. The **intent** differs.

| Pattern | Intent | Interface | Example |
|---|---|---|---|
| Adapter | Make an incompatible interface fit | Changes it | Wrap a vendor payment SDK |
| Facade | Simplify a subsystem | New simpler one | `OrderFacade.placeOrder()` |
| Proxy | Control access | Same | Lazy loading, auth, caching, remote stub |
| Decorator | Add behaviour | Same | Compression on a stream |

```java
interface SmsSender { void send(String to, String text); }

class LegacySmsClient {
    void dispatch(String payload) { System.out.println(payload); }
}

class LegacySmsAdapter implements SmsSender {           // Adapter
    private final LegacySmsClient client = new LegacySmsClient();
    public void send(String to, String text) { client.dispatch(to + "|" + text); }
}

class AuthSmsProxy implements SmsSender {               // Proxy
    private final SmsSender real;
    private final boolean allowed;
    AuthSmsProxy(SmsSender real, boolean allowed) { this.real = real; this.allowed = allowed; }

    public void send(String to, String text) {
        if (!allowed) throw new SecurityException("not allowed");
        real.send(to, text);
    }
}
```

**Proxy vs Decorator:** a proxy decides **whether or when** the real object is reached; a decorator **adds** to what it does.

**🟠 TL;DR:**

> Adapter converts, Facade simplifies, Proxy guards, Decorator extends.

**🟣 Key mappings:**

- Third-party mismatch → Adapter
- Many steps, one call → Facade
- Lazy / auth / cache → Proxy
- Stackable features → Decorator

---

### 🔵 Q39: How do you implement undo and redo? (Command and Memento patterns)

**🟢 Polished answer:**

**Command:** turn each action into an object with `execute` and `undo`. Keep two stacks.

```java
interface Command { void execute(); void undo(); }

class AppendText implements Command {
    private final StringBuilder doc;
    private final String text;
    AppendText(StringBuilder doc, String text) { this.doc = doc; this.text = text; }
    public void execute() { doc.append(text); }
    public void undo() { doc.setLength(doc.length() - text.length()); }
}

class History {
    private final Deque<Command> undo = new ArrayDeque<>();
    private final Deque<Command> redo = new ArrayDeque<>();

    void run(Command c) {
        c.execute();
        undo.push(c);
        redo.clear();                     // a new action invalidates redo
    }

    void undo() {
        if (undo.isEmpty()) return;
        Command c = undo.pop();
        c.undo();
        redo.push(c);
    }

    void redo() {
        if (redo.isEmpty()) return;
        Command c = redo.pop();
        c.execute();
        undo.push(c);
    }
}
```

**Memento:** save a snapshot of state and restore it.

**Command vs Memento:** Command stores the **operation** (low memory, needs a correct inverse). Memento stores the **state** (simple, more memory). Many systems combine them with periodic snapshots.

**🟠 TL;DR:**

> Two stacks of commands; clear redo on a new action.

**🟣 Key mappings:**

- Undo / redo → Command
- Snapshot restore → Memento
- Job queues, macros → Command
- Audit log → stored commands

---

### 🔵 Q40: Explain Chain of Responsibility with an example.

**🟢 Polished answer:**

**Intent:** pass a request through a sequence of handlers; each one handles it, passes it on, or stops it. The sender does not know who will handle it.

```java
abstract class Approver {
    private Approver next;
    Approver then(Approver next) { this.next = next; return next; }

    String handle(int amount) {
        if (canApprove(amount)) return name() + " approved";
        return next == null ? "rejected" : next.handle(amount);
    }

    abstract boolean canApprove(int amount);
    abstract String name();
}

class Manager extends Approver {
    boolean canApprove(int amount) { return amount <= 10_000; }
    String name() { return "Manager"; }
}

class Director extends Approver {
    boolean canApprove(int amount) { return amount <= 100_000; }
    String name() { return "Director"; }
}
```

**Two styles**

- **First match wins:** approvals, cash dispensing.
- **Pipeline, all run:** auth → rate limit → validation → handler (servlet filters, middleware).

**Watch out:** decide what happens when nobody handles the request, and keep the order explicit and testable.

**🟠 TL;DR:**

> Linked handlers; add, remove or reorder steps without touching the sender.

**🟣 Key mappings:**

- Approvals → first match
- Middleware and filters → pipeline
- Log levels → handler chain
- ATM notes → chain

---

### 🔵 Q41: What are Dependency Injection and Inversion of Control?

**🟢 Polished answer:**

**Three related terms**

- **DIP (principle):** depend on abstractions.
- **IoC (idea):** a framework or caller controls creation and flow, not your class.
- **DI (technique):** dependencies are passed in from outside.

**Injection types**

- **Constructor (preferred):** dependencies are required, `final`, and visible.
- **Setter:** for optional dependencies.
- **Field:** convenient but hides dependencies and hurts testing.

```java
interface Clock2 { long now(); }

class TokenService {
    private final Clock2 clock;
    TokenService(Clock2 clock) { this.clock = clock; }
    boolean expired(long expiresAt) { return clock.now() >= expiresAt; }
}

class Demo {
    public static void main(String[] args) {
        TokenService test = new TokenService(() -> 1000L);   // fake time
        System.out.println(test.expired(999));
    }
}
```

**Benefits:** testability, swappable implementations, one place for wiring.

**Smell:** a constructor with eight dependencies means the class does too much.

**🟠 TL;DR:**

> Do not `new` your collaborators inside business classes; receive them through the constructor.

**🟣 Key mappings:**

- Principle → DIP
- Technique → DI
- Framework control → IoC (for example Spring)
- Testing → inject fakes

---

### 🔵 Q42: Explain DRY, KISS, YAGNI and the Law of Demeter.

**🟢 Polished answer:**

- **DRY (Don't Repeat Yourself):** each piece of **knowledge** has one home. Two blocks that look alike but change for different reasons are not duplication.
- **KISS (Keep It Simple):** choose the simplest design that meets the requirements.
- **YAGNI (You Aren't Gonna Need It):** do not build features or abstractions for imagined futures.
- **Law of Demeter:** talk only to your direct collaborators.

**Law of Demeter example**

- **Bad:** `order.getCustomer().getWallet().getBalance()` ties the caller to the whole object graph.
- **Better:** `order.canBePaidByCustomer()`.

**The tension with OCP:** OCP suggests extension points, YAGNI says not to add them early. I add one when the interviewer signals variation ("we may add more payment types"), or when the second case actually appears.

**🟠 TL;DR:**

> One source of truth, simplest solution, no speculative features, no long getter chains.

**🟣 Key mappings:**

- Repeated rule → DRY
- Over-engineering → KISS, YAGNI
- Getter chains → Law of Demeter
- Ask for data → replace with "tell, don't ask"

---

### 🔵 Q43: What are cohesion and coupling?

**🟢 Polished answer:**

- **Cohesion:** how closely the parts of one class belong together. **Higher is better.**
- **Coupling:** how much one class depends on the details of another. **Lower is better.**

**Low cohesion sign:** a `Utils` or `Manager` class that handles users, emails and reports.

**Tight coupling signs**

- Reading another class's fields or internal collections.
- Creating concrete dependencies inside business logic.
- One change forces edits in many places.
- Passing flags that control the other method's logic.

**How to improve**

1. Split classes by responsibility.
2. Depend on small interfaces.
3. Communicate by events where the caller does not need the result.
4. Keep data and the behaviour that uses it together.
5. Return unmodifiable views of internal collections.

**Interview framing:** "If the pricing rule changes, how many classes do I edit?" The ideal answer is one.

**🟠 TL;DR:**

> Aim for high cohesion and loose coupling so changes stay local.

**🟣 Key mappings:**

- God class → low cohesion
- Concrete `new` → tight coupling
- Events → loose coupling
- SRP → cohesion; DIP → coupling

---

### 🔵 Q44: Which code smells do you look for, and how do you refactor them?

**🟢 Polished answer:**

| Smell | Refactoring |
|---|---|
| Long method | Extract method |
| God class | Extract class |
| Type switch repeated in many places | Replace conditional with polymorphism |
| Long parameter list | Parameter object or Builder |
| Primitive obsession (`String email`, `double money`) | Value objects |
| Feature envy (method uses another class's data) | Move method |
| Shotgun surgery (one change, many files) | Gather the logic in one place |
| Deep nesting | Guard clauses |

**Value object example**

```java
record Money(long paise, String currency) {
    Money {
        if (paise < 0) throw new IllegalArgumentException("negative amount");
    }

    Money plus(Money other) {
        if (!currency.equals(other.currency)) throw new IllegalArgumentException("currency mismatch");
        return new Money(paise + other.paise, currency);
    }
}
```

**Safe process:** write or confirm tests → make one small change → run tests → repeat. Refactoring changes structure, not behaviour.

**🟠 TL;DR:**

> Spot the smell, apply a small named refactoring, keep tests green.

**🟣 Key mappings:**

- Repeated `switch` → polymorphism
- Money and IDs → value objects
- Big class → SRP
- Safety net → unit tests

---

### 🔵 Q45: What causes deadlock, and how do you prevent it?

**🟢 Polished answer:**

**Four conditions (all must hold)**

1. Mutual exclusion.
2. Hold and wait.
3. No preemption.
4. Circular wait.

Break any one and deadlock cannot happen.

**Classic case:** transfer A → B and B → A at the same time, each locking the source first.

**Fix: global lock ordering**

```java
class BankAccount {
    final long id;
    long balance;
    BankAccount(long id, long balance) { this.id = id; this.balance = balance; }
}

class TransferService {
    void transfer(BankAccount from, BankAccount to, long amount) {
        if (from.id == to.id) return;
        BankAccount first = from.id < to.id ? from : to;
        BankAccount second = first == from ? to : from;
        synchronized (first) {
            synchronized (second) {
                if (amount <= 0 || from.balance < amount) throw new IllegalStateException("rejected");
                from.balance -= amount;
                to.balance += amount;
            }
        }
    }
}
```

**Other techniques:** `tryLock` with timeout and backoff, one coarser lock, no external calls while locked, lock-free structures.

**Related terms:** **livelock** (threads keep reacting but make no progress), **starvation** (a thread never gets the resource).

**Detecting:** thread dump (`jstack`).

**🟠 TL;DR:**

> Circular wait is easiest to break: always acquire locks in the same order.

**🟣 Key mappings:**

- Multiple locks → ordering
- Waiting forever → `tryLock` timeout
- Diagnosis → thread dump
- Unfairness → fair lock

---

### 🔵 Q46: Design a Thread Pool.

**🟢 Polished answer:**

**Parts:** a bounded task queue, fixed worker threads, a submit method, a rejection policy and shutdown.

```java
class SimpleThreadPool {
    private final BlockingQueue<Runnable> queue;
    private final List<Thread> workers = new ArrayList<>();
    private volatile boolean running = true;

    SimpleThreadPool(int threads, int queueSize) {
        queue = new ArrayBlockingQueue<>(queueSize);
        for (int i = 0; i < threads; i++) {
            Thread t = new Thread(this::work);
            workers.add(t);
            t.start();
        }
    }

    synchronized void submit(Runnable task) {
        if (!running) throw new RejectedExecutionException("shut down");
        if (!queue.offer(task)) throw new RejectedExecutionException("queue full");
    }

    synchronized void shutdown() { running = false; }     // queued tasks still run

    private void work() {
        while (running || !queue.isEmpty()) {
            try {
                Runnable task = queue.poll(100, TimeUnit.MILLISECONDS);
                if (task != null) task.run();
            } catch (InterruptedException e) {
                return;
            } catch (RuntimeException e) {
                System.err.println("task failed: " + e.getMessage());   // worker survives
            }
        }
    }
}
```

**Sizing:** CPU-bound ≈ number of cores; I/O-bound can be larger, roughly cores × (1 + wait time / compute time).

**Rejection policies:** abort, caller runs, drop oldest, block.

**Java note:** `newFixedThreadPool` uses an unbounded queue, so production code often configures `ThreadPoolExecutor` directly.

**🟠 TL;DR:**

> Bounded queue + reusable workers + clear rejection and shutdown behaviour.

**🟣 Key mappings:**

- Task → Command
- Queue → Producer-Consumer
- Overload → rejection policy
- Reuse → Object Pool idea

---

### 🔵 Q47: Optimistic vs pessimistic locking at the database level?

**🟢 Polished answer:**

**Pessimistic:** lock the row before changing it.

```sql
BEGIN;
SELECT quantity FROM inventory WHERE sku = 'A1' FOR UPDATE;
UPDATE inventory SET quantity = quantity - 1 WHERE sku = 'A1';
COMMIT;
```

**Optimistic:** do not lock; detect conflicts with a version.

```sql
UPDATE inventory
SET quantity = quantity - 1, version = version + 1
WHERE sku = 'A1' AND version = 7 AND quantity > 0;
-- 0 rows updated means conflict or no stock: re-read, then retry or fail
```

| | Optimistic | Pessimistic |
|---|---|---|
| Best when | Conflicts are rare | Conflicts are frequent |
| Cost | Retries | Waiting, possible deadlocks |
| Example | Profile edit | Hot account balance |

**Shortcut:** for a simple decrement, one atomic statement with `WHERE quantity > 0` is enough.

**Also mention:** isolation levels and keeping transactions short (never wait for user input inside one).

**🟠 TL;DR:**

> Rare conflicts → version check and retry. Frequent conflicts → lock the row.

**🟣 Key mappings:**

- `version` column → optimistic
- `FOR UPDATE` → pessimistic
- Java equivalent → CAS vs `synchronized`
- JPA → `@Version`

---

### 🔵 Q48: Design a meeting room scheduler.

**🟢 Polished answer:**

**Requirements:** N rooms, book a time slot with attendee count, no overlaps, cancel, find free rooms.

**Efficient overlap check:** keep each room's meetings in a `TreeMap` by start time. Only the neighbours can overlap: O(log n).

```java
class MeetingRoom {
    final String id;
    final int capacity;
    private final TreeMap<Instant, Instant> meetings = new TreeMap<>();   // start -> end

    MeetingRoom(String id, int capacity) { this.id = id; this.capacity = capacity; }

    synchronized boolean book(Instant start, Instant end) {
        if (!start.isBefore(end)) throw new IllegalArgumentException("invalid slot");
        Map.Entry<Instant, Instant> previous = meetings.floorEntry(start);
        if (previous != null && previous.getValue().isAfter(start)) return false;
        Instant nextStart = meetings.ceilingKey(start);
        if (nextStart != null && nextStart.isBefore(end)) return false;
        meetings.put(start, end);
        return true;
    }

    synchronized void cancel(Instant start) { meetings.remove(start); }
}
```

**Extensions**

- `RoomSelectionStrategy`: smallest room that fits.
- Recurring meetings: expand occurrences and book all or none.
- Notifications to attendees (Observer).
- Store times in UTC; convert for display.

**🟠 TL;DR:**

> Sorted map per room; check only the previous and next meetings.

**🟣 Key mappings:**

- Overlap → `floorEntry` / `ceilingKey`
- Room choice → Strategy
- Recurrence → rule object
- Invites → Observer

---

### 🔵 Q49: How do you design the data layer? (Schema design and Repository pattern)

**🟢 Polished answer:**

**Layering**

`Controller → Service → Repository → Database`

- Controller: input and output only.
- Service: business rules and transactions.
- Repository: data access behind an interface.

```java
record User(String id, String email) {}

interface UserRepository {
    void save(User user);
    Optional<User> findById(String id);
}

class InMemoryUserRepository implements UserRepository {
    private final Map<String, User> store = new ConcurrentHashMap<>();
    public void save(User user) { store.put(user.id(), user); }
    public Optional<User> findById(String id) { return Optional.ofNullable(store.get(id)); }
}
```

In a machine-coding round the in-memory version is usually enough, and it can be swapped for a database later.

**Schema steps**

1. Entities → tables; choose primary keys.
2. 1:N → foreign key; N:M → join table.
3. Normalise to remove duplication; denormalise deliberately for read speed.
4. Add **constraints** (unique, not null, check). They are your last line of defence.
5. Index by actual query patterns; indexes cost write speed.

**Example:** `booking_seat(show_id, seat_id, booking_id)` with a unique key on `(show_id, seat_id)` prevents double booking even if application code has a bug.

**🟠 TL;DR:**

> Keep business logic away from storage; let constraints enforce invariants; index for real queries.

**🟣 Key mappings:**

- Storage abstraction → Repository
- N:M → join table
- Invariants → constraints
- Fast reads → indexes

---

### 🔵 Q50: How do you design clean APIs for your LLD (method signatures and REST)?

**🟢 Polished answer:**

**Method-level**

- Names state intent: `reserveSeats`, not `process`.
- Accept value objects, not many primitives.
- Return meaningful types; use `Optional` for "may not exist".
- Fail with specific exceptions.
- Do not expose internal collections.

**REST-level**

| Action | Endpoint |
|---|---|
| Create booking | `POST /bookings` |
| Read booking | `GET /bookings/{id}` |
| Cancel | `POST /bookings/{id}/cancel` |
| List | `GET /users/{id}/bookings?limit=20&cursor=abc` |

**Status codes:** `201` created, `400` bad input, `401` not authenticated, `403` not allowed, `404` not found, `409` conflict (seat taken), `429` rate limited.

**Idempotency:** `GET`, `PUT` and `DELETE` are idempotent by definition; `POST` needs an `Idempotency-Key` header if retries are possible.

**Also:** versioning, pagination, consistent error body, and never trusting client-sent prices.

**🟠 TL;DR:**

> Intent-revealing names, small inputs and outputs, correct status codes, safe retries.

**🟣 Key mappings:**

- Conflict → `409`
- Retry safety → idempotency key
- Large lists → cursor pagination
- Internal model ≠ API model → DTO

---

# 🟢 TOP 100 (Q51 – Q100)

---

### 🔵 Q51: Design a URL shortener (class-level design).

**🟢 Polished answer:**

**Operations:** `shorten(longUrl)`, `resolve(code)`, optional custom alias and expiry.

**Code generation:** take a unique counter and encode it in **Base62** (`0-9a-zA-Z`). Seven characters give about 3.5 trillion codes.

```java
class UrlShortener {
    private static final String ALPHABET =
        "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ";
    private final AtomicLong counter = new AtomicLong(1);
    private final Map<String, String> byCode = new ConcurrentHashMap<>();

    String shorten(String url) {
        long id = counter.getAndIncrement();
        StringBuilder code = new StringBuilder();
        while (id > 0) {
            code.append(ALPHABET.charAt((int) (id % 62)));
            id /= 62;
        }
        String result = code.reverse().toString();
        byCode.put(result, url);
        return result;
    }

    Optional<String> resolve(String code) { return Optional.ofNullable(byCode.get(code)); }
}
```

**Discussion:** sequential codes are guessable (use random codes with a uniqueness check if that matters); validate URLs; cache hot codes; `301` is cached by browsers, `302` lets you count clicks.

**🟠 TL;DR:**

> Unique ID → Base62 → map lookup.

**🟣 Key mappings:**

- Code generation → Strategy
- Uniqueness → counter / unique constraint
- Hot links → LRU cache
- Click analytics → async events

---

### 🔵 Q52: Design a car rental system.

**🟢 Polished answer:**

**Entities:** `Branch`, `Vehicle`, `VehicleType`, `Customer`, `Reservation`, `Invoice`, `PricingStrategy`.

**Flow:** search by branch, type and dates → reserve → pick up → return → bill.

**Availability:** a vehicle is free if no active reservation overlaps the requested range (`start1 < end2 && start2 < end1`).

**Design points**

- Reserve by **category**, assign the exact car at pickup.
- `Reservation` states: `BOOKED → ACTIVE → COMPLETED / CANCELLED`.
- Charges = base rate + late fee + damage + add-ons. Model add-ons as a list of charge rules.
- One-way rentals move the vehicle's home branch and affect future availability.
- Keep a cleaning or maintenance buffer between rentals.

**🟠 TL;DR:**

> Date-range availability, reservation state machine, composable charges.

**🟣 Key mappings:**

- Pricing → Strategy
- Add-ons → Decorator or line items
- Vehicle creation → Factory
- Overlap → interval check

---

### 🔵 Q53: Design an online auction system.

**🟢 Polished answer:**

**Entities:** `User`, `Item`, `Auction`, `Bid`.

**Rule:** a bid is valid only if the auction is open and it beats the current highest by the minimum increment.

```java
class Auction {
    private final Instant endsAt;
    private final long minIncrement;
    private long highest;
    private String winner;

    Auction(Instant endsAt, long startPrice, long minIncrement) {
        this.endsAt = endsAt;
        this.highest = startPrice;
        this.minIncrement = minIncrement;
    }

    synchronized boolean bid(String userId, long amount) {
        if (Instant.now().isAfter(endsAt) || amount < highest + minIncrement) return false;
        highest = amount;
        winner = userId;
        return true;
    }
}
```

**Follow-ups:** notify outbid users (Observer); anti-sniping by extending the end time; proxy (auto) bidding with a maximum amount; keep full bid history; use server time only.

**🟠 TL;DR:**

> Atomic compare-and-update of the highest bid, plus notifications.

**🟣 Key mappings:**

- Outbid alerts → Observer
- Auction types (English, Dutch) → Strategy
- Status → State
- Race between bids → lock or conditional update

---

### 🔵 Q54: Design Stack Overflow.

**🟢 Polished answer:**

**Entities:** `User`, `Question`, `Answer`, `Comment`, `Vote`, `Tag`, `Badge`.

**Relationships:** `Question` 1—N `Answer`; `Question` N—M `Tag`; both `Question` and `Answer` can be voted on and commented on, so give them a common `Post` base.

**Rules**

- One vote per user per post (unique key `user + post`); changing the vote adjusts the score by the difference.
- Only the question's author can accept an answer, and only one.
- Reputation is updated from events (upvote received, answer accepted).
- Privileges depend on reputation.

**Design:** `VotingService`, `ReputationService` (Observer on vote events), `SearchService` with a tag index, `BadgeRule` interface for badges.

**🟠 TL;DR:**

> Shared `Post` abstraction, idempotent voting, reputation driven by events.

**🟣 Key mappings:**

- Reputation and badges → Observer
- Badge conditions → Strategy / rules
- Permissions → Proxy or policy
- Tag search → inverted index

---

### 🔵 Q55: Design a task management board (Trello/Jira).

**🟢 Polished answer:**

**Entities:** `Board`, `List` (column), `Card`, `User`, `Comment`, `Activity`.

**Operations:** create and move cards, assign users, set due dates, view history.

**Ordering cards:** avoid renumbering every card on each drag. Use gapped positions (1000, 2000, ...) or fractional ranks, and rebalance rarely.

**Concurrent edits:** keep a `version` on each card; reject stale updates.

**Workflow rules (Jira):** an allowed-transitions table per project, so `DONE → TODO` can be forbidden.

**Also:** composition (`Board` owns lists), permissions per board (owner, editor, viewer), and an append-only activity log.

**🟠 TL;DR:**

> Hierarchy of board, list, card; gapped ranking; versioned updates.

**🟣 Key mappings:**

- Workflow → State / transition table
- Activity and alerts → Observer
- Undo move → Command
- Lost updates → optimistic locking

---

### 🔵 Q56: Design a social media news feed (Twitter-like).

**🟢 Polished answer:**

**Operations:** `post`, `follow`, `unfollow`, `getFeed` (latest K).

**Merge approach (pull):** each user's posts are a time-ordered list; merge followees' latest posts with a max-heap, like merging K sorted lists.

**Push vs pull**

| | Push (fan-out on write) | Pull (fan-out on read) |
|---|---|---|
| Read | Fast | Slower |
| Write | Expensive for popular users | Cheap |

**Hybrid:** push for normal users, pull for accounts with huge follower counts.

**Classes:** `User`, `Post`, `FollowGraph`, `FeedService`, `RankingStrategy` (time or relevance). Use cursor pagination.

**🟠 TL;DR:**

> K-way merge with a heap; choose push, pull or hybrid based on follower counts.

**🟣 Key mappings:**

- Latest K → heap
- Ranking → Strategy
- New post → Observer / Pub-Sub
- Pagination → cursor

---

### 🔵 Q57: Design a chat application (WhatsApp-like).

**🟢 Polished answer:**

**Entities:** `User`, `Conversation` (direct or group), `Message`, `Participant`, `DeliveryReceipt`.

**Message status:** `SENT → DELIVERED → READ`, tracked **per recipient** in groups.

**Design**

- A `ChatService` persists first, then delivers.
- Online users get a push over a persistent connection (WebSocket); offline users receive pending messages on reconnect.
- Order messages by a **per-conversation sequence number**, not client clocks.
- A client-generated message ID removes duplicates on retry.
- Content types (text, image, file) as subtypes; store media separately and send a reference.

**🟠 TL;DR:**

> Persist, deliver, acknowledge; sequence per conversation and dedupe by message ID.

**🟣 Key mappings:**

- Central routing → Mediator
- Online delivery → Observer
- Message types → polymorphism / Factory
- Receipts → State

---

### 🔵 Q58: Design Amazon Locker.

**🟢 Polished answer:**

**Entities:** `LockerStation`, `Locker` (size S/M/L), `Package`, `PickupCode`.

**Flow:** agent requests a locker → smallest free locker that fits → code sent to customer → customer enters code → door opens → locker freed.

**Design points**

- `AllocationStrategy`: best fit, falling back to the next larger size.
- Locker states: `FREE`, `RESERVED`, `OCCUPIED`, `OUT_OF_SERVICE`.
- Pickup codes are random (`SecureRandom`), single use, with expiry and limited attempts.
- Expired packages are flagged for return.
- Claim the locker atomically so two agents do not get the same one.

**🟠 TL;DR:**

> Best-fit allocation plus a secure, expiring one-time code.

**🟣 Key mappings:**

- Allocation → Strategy
- Locker lifecycle → State
- Code delivery → Observer / notification service
- Race → atomic claim

---

### 🔵 Q59: Design a coffee vending machine.

**🟢 Polished answer:**

**Requirements:** several beverages from shared ingredients, multiple outlets serving in parallel, refill and low-stock alerts.

**Key point:** consume **all** ingredients of a recipe atomically, or none.

```java
class IngredientStore {
    private final Map<String, Integer> stock = new HashMap<>();

    synchronized void refill(String item, int qty) { stock.merge(item, qty, Integer::sum); }

    synchronized boolean consume(Map<String, Integer> recipe) {
        for (var e : recipe.entrySet())
            if (stock.getOrDefault(e.getKey(), 0) < e.getValue()) return false;
        recipe.forEach((item, qty) -> stock.merge(item, -qty, Integer::sum));
        return true;
    }
}
```

**Design:** recipes are data (config), so a new drink needs no new class. A `Semaphore` limits concurrent outlets. Observer raises low-stock alerts.

**🟠 TL;DR:**

> Data-driven recipes and all-or-nothing ingredient consumption.

**🟣 Key mappings:**

- Outlets → `Semaphore`
- Add-ons → Decorator
- Low stock → Observer
- Machine status → State

---

### 🔵 Q60: Design a traffic signal control system.

**🟢 Polished answer:**

**States:** `RED → GREEN → YELLOW → RED`.

```java
enum Light {
    RED, GREEN, YELLOW;

    Light next() {
        return switch (this) {
            case RED -> GREEN;
            case GREEN -> YELLOW;
            case YELLOW -> RED;
        };
    }
}
```

**Design**

- An `IntersectionController` owns all signals and gives green to **one phase** (a set of non-conflicting directions) at a time.
- Add an all-red clearance interval between phases.
- `TimingStrategy`: fixed, time-of-day, or sensor based.
- Emergency override pre-empts the cycle safely (yellow, then all red, then green).
- On fault, fall back to blinking red.

**Invariant:** conflicting directions are never green together. Enforce it in one place.

**🟠 TL;DR:**

> One controller enforces safety; signals are state machines; timing is pluggable.

**🟣 Key mappings:**

- Light cycle → State
- Durations → Strategy
- Coordination → Mediator
- Emergency → priority override

---

### 🔵 Q61: Design a cricket scoreboard (Cricbuzz).

**🟢 Polished answer:**

**Entities:** `Match`, `Innings`, `Over`, `Ball`, `Team`, `Player`, `ScoreCard`.

**Event-driven approach:** each ball is an immutable event (runs, extra type, wicket). Everything else is **derived** from the event list.

**Rules to handle**

- Wides and no-balls add runs but do not count as legal deliveries.
- Strike changes on odd runs and at the end of an over.
- A wicket brings in the next batter.

**Observers:** batter statistics, bowler statistics, commentary, live push to users. A new statistic is a new observer.

**Corrections:** append a correction event and recompute, instead of editing totals by hand.

**🟠 TL;DR:**

> Ball events are the source of truth; scoreboards are observers.

**🟣 Key mappings:**

- Stats updates → Observer
- Formats (T20, ODI) → configuration / Strategy
- History → event sourcing
- Undo wrong ball → replay events

---

### 🔵 Q62: Design a music streaming player (Spotify-like).

**🟢 Polished answer:**

**Entities:** `User`, `Song`, `Artist`, `Album`, `Playlist`, `Player`, `PlayQueue`.

**Relationships:** a playlist **aggregates** songs (songs exist without it).

**Player states:** `STOPPED`, `PLAYING`, `PAUSED`.

**Play order strategies:** sequential, shuffle, repeat one, repeat all.

```java
interface PlayOrder { int next(int current, int size); }

class Sequential implements PlayOrder {
    public int next(int current, int size) { return (current + 1) % size; }
}

class RepeatOne implements PlayOrder {
    public int next(int current, int size) { return current; }
}
```

**Shuffle without repeats:** shuffle a copy of the list once (Fisher-Yates) and walk it.

**Also:** recommendation behind an interface, subscription tiers controlling ads and skips.

**🟠 TL;DR:**

> Player state machine plus a pluggable play-order strategy.

**🟣 Key mappings:**

- Shuffle / repeat → Strategy
- Play / pause → State
- Playlist folders → Composite
- Now-playing UI → Observer

---

### 🔵 Q63: Design a text editor (document model and cursor).

**🟢 Polished answer:**

**Operations:** insert, delete, move cursor, format, save.

**Data structure choices**

| Structure | Strength |
|---|---|
| Two stacks / gap buffer | Fast edits at the cursor |
| Rope | Very large documents |
| Piece table | Cheap undo and large files |

**Two-stack model:** characters left of the cursor in one stack, right in another. Insert, delete and single-step moves are O(1).

**Formatting:** share immutable style objects (font, size, colour) across characters or ranges (**Flyweight**) instead of copying them per character.

**Also:** Command for undo and redo (see Q39), autosave on a background thread, `Exporter` interface for formats.

**🟠 TL;DR:**

> Pick a buffer structure for cheap edits; share styles; wrap edits in commands.

**🟣 Key mappings:**

- Shared styles → Flyweight
- Undo → Command
- Export formats → Strategy
- Cursor edits → gap buffer / two stacks

---

### 🔵 Q64: Design a spreadsheet with formulas (Excel-like).

**🟢 Polished answer:**

**Entities:** `Sheet`, `Cell`, `Value`, `Expression`.

**Core problem:** dependencies. If `C1 = A1 + B1`, changing `A1` must update `C1`.

**Design**

- Each cell stores its formula, cached value, precedents and **dependents**.
- On edit: parse the formula → update edges → **detect cycles** with DFS (reject them) → recompute dependents in **topological order**.
- Formulas become an expression tree (**Composite** / Interpreter): `Number`, `Reference`, `Add`, `Sum(range)`.
- Store only non-empty cells in a map (sparse grid).

**Errors:** division by zero and bad references are values (`#DIV/0!`, `#REF!`) that propagate, not crashes.

**🟠 TL;DR:**

> Dependency graph + cycle detection + topological recalculation.

**🟣 Key mappings:**

- Formula tree → Composite / Interpreter
- Recalculation → Observer over a DAG
- Circular reference → DFS
- Sparse data → HashMap

---

### 🔵 Q65: Design an LFU (Least Frequently Used) cache with O(1) operations.

**🟢 Polished answer:**

**Structures:** key → value, key → frequency, frequency → ordered set of keys, plus `minFrequency`. Ties are broken by least recent use.

```java
class LFUCache {
    private final int capacity;
    private int min;
    private final Map<Integer, Integer> values = new HashMap<>();
    private final Map<Integer, Integer> freq = new HashMap<>();
    private final Map<Integer, LinkedHashSet<Integer>> groups = new HashMap<>();

    LFUCache(int capacity) { this.capacity = capacity; }

    int get(int key) {
        if (!values.containsKey(key)) return -1;
        touch(key);
        return values.get(key);
    }

    void put(int key, int value) {
        if (capacity <= 0) return;
        if (values.containsKey(key)) {
            values.put(key, value);
            touch(key);
            return;
        }
        if (values.size() == capacity) {
            int victim = groups.get(min).iterator().next();
            groups.get(min).remove(victim);
            values.remove(victim);
            freq.remove(victim);
        }
        values.put(key, value);
        freq.put(key, 1);
        groups.computeIfAbsent(1, k -> new LinkedHashSet<>()).add(key);
        min = 1;
    }

    private void touch(int key) {
        int f = freq.get(key);
        groups.get(f).remove(key);
        if (f == min && groups.get(f).isEmpty()) min++;
        freq.put(key, f + 1);
        groups.computeIfAbsent(f + 1, k -> new LinkedHashSet<>()).add(key);
    }
}
```

**Trade-off:** old popular keys can stay forever; fix with frequency ageing.

**🟠 TL;DR:**

> Group keys by frequency and track the minimum frequency.

**🟣 Key mappings:**

- O(1) eviction → `minFrequency`
- Tie break → `LinkedHashSet`
- Policy swap → Strategy
- Stale popularity → decay

---

### 🔵 Q66: Design a hit counter (requests in the last 5 minutes).

**🟢 Polished answer:**

**Ring buffer of 300 one-second buckets.** Memory stays constant no matter how much traffic arrives.

```java
class HitCounter {
    private final long[] times = new long[300];
    private final int[] counts = new int[300];

    synchronized void hit(long second) {
        int i = (int) (second % 300);
        if (times[i] != second) {
            times[i] = second;
            counts[i] = 0;
        }
        counts[i]++;
    }

    synchronized int count(long second) {
        int total = 0;
        for (int i = 0; i < 300; i++)
            if (second - times[i] < 300) total += counts[i];
        return total;
    }
}
```

**Assumption:** timestamps are in seconds and never go backwards.

**Higher load:** use `LongAdder` per bucket, or shard counters and sum them.

**🟠 TL;DR:**

> Fixed ring of time buckets; reset a bucket when its second changes.

**🟣 Key mappings:**

- Sliding window → ring buffer
- Constant memory → bucketing
- Related → rate limiter
- Hot counter → `LongAdder`

---

### 🔵 Q67: Design a HashMap from scratch.

**🟢 Polished answer:**

**Parts:** array of buckets, hash function, collision handling, resizing.

```java
class MyHashMap<K, V> {
    private static class Node<K, V> {
        final K key; V value; Node<K, V> next;
        Node(K k, V v, Node<K, V> n) { key = k; value = v; next = n; }
    }

    private Node<K, V>[] table = newTable(16);
    private int size;

    void put(K key, V value) {
        int i = index(key, table.length);
        for (Node<K, V> n = table[i]; n != null; n = n.next)
            if (Objects.equals(n.key, key)) { n.value = value; return; }
        table[i] = new Node<>(key, value, table[i]);
        if (++size > table.length * 3 / 4) resize();
    }

    V get(K key) {
        for (Node<K, V> n = table[index(key, table.length)]; n != null; n = n.next)
            if (Objects.equals(n.key, key)) return n.value;
        return null;
    }

    private int index(K key, int length) {
        int h = Objects.hashCode(key);
        return (h ^ (h >>> 16)) & (length - 1);
    }

    private void resize() {
        Node<K, V>[] bigger = newTable(table.length * 2);
        for (Node<K, V> head : table)
            for (Node<K, V> n = head; n != null; n = n.next) {
                int i = index(n.key, bigger.length);
                bigger[i] = new Node<>(n.key, n.value, bigger[i]);
            }
        table = bigger;
    }

    @SuppressWarnings("unchecked")
    private static <K, V> Node<K, V>[] newTable(int n) { return (Node<K, V>[]) new Node[n]; }
}
```

**Discuss:** load factor 0.75; O(1) average, O(n) worst case; Java's `HashMap` turns long chains into red-black trees; chaining vs open addressing.

**🟠 TL;DR:**

> Buckets + chaining + resize at load factor.

**🟣 Key mappings:**

- Collisions → chaining / probing
- Fast modulo → power-of-two size
- Correct keys → `equals` and `hashCode`
- Thread safety → `ConcurrentHashMap`

---

### 🔵 Q68: Design an autocomplete (typeahead) system.

**🟢 Polished answer:**

**Structure:** a **Trie**; each word has a frequency. Return the top K words for a prefix.

```java
class Autocomplete {
    private static class Node {
        final Map<Character, Node> next = new HashMap<>();
        String word;
        int frequency;
    }

    private final Node root = new Node();

    void record(String word) {
        Node node = root;
        for (char c : word.toCharArray()) node = node.next.computeIfAbsent(c, k -> new Node());
        node.word = word;
        node.frequency++;
    }

    List<String> suggest(String prefix, int k) {
        Node node = root;
        for (char c : prefix.toCharArray()) {
            node = node.next.get(c);
            if (node == null) return List.of();
        }
        List<Node> found = new ArrayList<>();
        collect(node, found);
        found.sort((a, b) -> b.frequency - a.frequency);
        return found.stream().limit(k).map(n -> n.word).toList();
    }

    private void collect(Node node, List<Node> out) {
        if (node.word != null) out.add(node);
        node.next.values().forEach(child -> collect(child, out));
    }
}
```

**Optimise:** cache top K at every node (faster reads, costlier updates); debounce on the client; `RankingStrategy` for recency or personalisation.

**🟠 TL;DR:**

> Trie for prefixes, cached top-K for speed.

**🟣 Key mappings:**

- Prefix search → Trie
- Top K → heap or cache
- Ranking → Strategy
- Updates → offline batch

---

### 🔵 Q69: Design a digital wallet (Paytm-like).

**🟢 Polished answer:**

**Operations:** add money, pay, transfer, statement.

**Core idea:** a **double-entry ledger**. Every transfer writes a debit and a credit that sum to zero. Balance is derived from entries (and cached).

**Invariants**

- Balance never negative.
- Each transaction ID applies once (idempotency).
- Entries are immutable; refunds are new entries.

**Concurrency:** lock both accounts in ID order (see Q45), or use a database transaction with conditional debit.

**Classes:** `Wallet`, `LedgerEntry`, `Transaction`, `TransferService`, `LimitPolicy` (daily limits, KYC level).

**🟠 TL;DR:**

> Immutable double-entry ledger, atomic transfers, idempotent transaction IDs.

**🟣 Key mappings:**

- Audit → ledger
- Limits → Strategy / policy chain
- Deadlock → lock ordering
- Status → State

---

### 🔵 Q70: Design a stock exchange order matching engine.

**🟢 Polished answer:**

**Order book per symbol:** buy orders (highest price first) and sell orders (lowest price first), with **price-time priority**.

**Match rule:** trade while best bid ≥ best ask.

```java
class Order {
    final long price, seq;
    int quantity;
    Order(long price, long seq, int quantity) { this.price = price; this.seq = seq; this.quantity = quantity; }
}

class OrderBook {
    private final PriorityQueue<Order> buys = new PriorityQueue<>(
        Comparator.<Order>comparingLong(o -> -o.price).thenComparingLong(o -> o.seq));
    private final PriorityQueue<Order> sells = new PriorityQueue<>(
        Comparator.<Order>comparingLong(o -> o.price).thenComparingLong(o -> o.seq));

    synchronized void add(Order order, boolean buy) {
        (buy ? buys : sells).add(order);
        match();
    }

    private void match() {
        while (!buys.isEmpty() && !sells.isEmpty() && buys.peek().price >= sells.peek().price) {
            Order b = buys.peek(), s = sells.peek();
            int qty = Math.min(b.quantity, s.quantity);
            long price = b.seq < s.seq ? b.price : s.price;    // resting order's price
            b.quantity -= qty;
            s.quantity -= qty;
            System.out.println("trade " + qty + " @ " + price);
            if (b.quantity == 0) buys.poll();
            if (s.quantity == 0) sells.poll();
        }
    }
}
```

**Extensions:** market orders, cancel by ID (map + price-level lists), one single-threaded matcher per symbol.

**🟠 TL;DR:**

> Two priority queues with price-time priority; partial fills.

**🟣 Key mappings:**

- Priority → heaps / `TreeMap`
- Order types → Strategy
- Trade events → Observer
- Scaling → partition by symbol

---

### 🔵 Q71: Design a warehouse inventory management system.

**🟢 Polished answer:**

**Entities:** `Warehouse`, `Bin`, `Product`, `StockRecord`, `StockMovement`.

**Stock is split into** `onHand`, `reserved`, and `available = onHand - reserved`.

**Operations:** receive, reserve, pick, ship, transfer, adjust.

**Design points**

- Every change is a `StockMovement` (audit trail).
- `AllocationStrategy`: FIFO, FEFO (first expiry, first out), or nearest warehouse.
- Low-stock threshold triggers reorder (Observer).
- Transfers between warehouses have an `IN_TRANSIT` state.
- Updates are atomic per (warehouse, SKU).

**🟠 TL;DR:**

> Track on-hand vs reserved and log every movement.

**🟣 Key mappings:**

- Picking order → Strategy
- Reorder → Observer
- History → append-only log
- Concurrency → per-SKU locking

---

### 🔵 Q72: Design a restaurant management system.

**🟢 Polished answer:**

**Entities:** `Table`, `Reservation`, `Menu`, `Order`, `KitchenTicket`, `Bill`, staff roles.

**Flow:** reserve or walk in → assign table → take order → kitchen queue → serve → bill → free table.

**Design points**

- Table states: `FREE`, `RESERVED`, `OCCUPIED`, `CLEANING`.
- Table assignment: smallest table that fits the party.
- Each order becomes commands in the kitchen queue, grouped by station.
- Bill = items + tax + service charge + discounts, as separate rules.
- Split bill reuses split strategies (see Q8).

**🟠 TL;DR:**

> Table state machine, kitchen queue, rule-based billing.

**🟣 Key mappings:**

- Kitchen tickets → Command + queue
- Table lifecycle → State
- Billing → Strategy / Decorator
- "Order ready" → Observer

---

### 🔵 Q73: Design an airline reservation system.

**🟢 Polished answer:**

**Separate** `Flight` (schedule: AI101 daily) from `FlightInstance` (a specific date with its own seats).

**Entities:** `Airport`, `Aircraft`, `FlightInstance`, `FlightSeat`, `Passenger`, `Booking` (PNR), `Itinerary`.

**Design points**

- A booking may have several passengers and several legs; confirm all legs or none.
- Seats are held with expiry, like Q6.
- `FarePricingStrategy` for class, demand and date.
- Cancellation and refund policies as objects.
- Schedule changes notify affected passengers.
- Search for connections is a graph search with minimum layover time.

**🟠 TL;DR:**

> Flight vs flight instance; atomic multi-leg booking.

**🟣 Key mappings:**

- Fares → Strategy
- Multi-leg → Composite itinerary
- Delays → Observer
- Seat race → hold + atomic confirm

---

### 🔵 Q74: Design a deck of cards and Blackjack.

**🟢 Polished answer:**

**Generic layer:** `Card`, `Deck`, `Hand`. **Game layer:** Blackjack rules on top.

```java
enum Suit { CLUBS, DIAMONDS, HEARTS, SPADES }

record Card(Suit suit, int rank) {}     // rank 1..13

class Deck {
    private final Deque<Card> cards;

    Deck() {
        List<Card> list = new ArrayList<>();
        for (Suit s : Suit.values())
            for (int r = 1; r <= 13; r++) list.add(new Card(s, r));
        Collections.shuffle(list);
        cards = new ArrayDeque<>(list);
    }

    Card draw() { return cards.pop(); }
}

class BlackjackScorer {
    static int score(List<Card> hand) {
        int total = 0;
        boolean ace = false;
        for (Card c : hand) {
            total += Math.min(c.rank(), 10);
            if (c.rank() == 1) ace = true;
        }
        return ace && total + 10 <= 21 ? total + 10 : total;
    }
}
```

**Also:** dealer rule (hit until 17) as a strategy; multiple decks as a "shoe"; inject the random source for tests.

**🟠 TL;DR:**

> Keep card classes generic and put game rules in separate classes.

**🟣 Key mappings:**

- Game rules → Strategy
- Deck creation → Factory
- Round phases → State
- Reuse → separate generic and game layers

---

### 🔵 Q75: Design the Snake game (Nokia style).

**🟢 Polished answer:**

**Structures:** a `Deque` for the body (add head, remove tail) and a `HashSet` for O(1) collision checks.

```java
class SnakeGame {
    private final int width, height;
    private final Deque<Integer> body = new ArrayDeque<>();
    private final Set<Integer> occupied = new HashSet<>();

    SnakeGame(int width, int height) {
        this.width = width;
        this.height = height;
        body.addFirst(0);
        occupied.add(0);
    }

    boolean move(int dRow, int dCol, int food) {
        int head = body.peekFirst();
        int r = head / width + dRow, c = head % width + dCol;
        if (r < 0 || r >= height || c < 0 || c >= width) return false;
        int next = r * width + c;
        if (next != food) occupied.remove(body.pollLast());   // tail moves first
        if (!occupied.add(next)) return false;
        body.addFirst(next);
        return true;
    }
}
```

**Subtle case:** moving into the cell the tail is leaving is legal, so remove the tail before the collision check.

**Extensions:** wrap-around walls (strategy), food spawner, speed levels, block 180-degree turns.

**🟠 TL;DR:**

> Deque + set; handle the tail before checking self-collision.

**🟣 Key mappings:**

- Body → `Deque`
- Collision → `HashSet`
- Wall behaviour → Strategy
- Food creation → Factory

---

### 🔵 Q76: Design Minesweeper.

**🟢 Polished answer:**

**Entities:** `Board`, `Cell` (mine, adjacent count, hidden/revealed/flagged), `Game`.

**Rules**

- Place mines **after the first click** so the first move is always safe.
- Precompute each cell's adjacent mine count.
- Revealing a zero cell expands to its neighbours with **BFS** (avoids deep recursion).
- Win when revealed safe cells equal total cells minus mines.

```text
reveal(start):
  queue = [start]
  while queue is not empty:
    cell = queue.pop()
    skip if revealed or flagged
    reveal it
    if cell.adjacentMines == 0: add all hidden neighbours to queue
```

**🟠 TL;DR:**

> Grid of cells, lazy mine placement, BFS flood fill.

**🟣 Key mappings:**

- Expansion → BFS
- Cell visibility → State
- Difficulty levels → configuration
- UI refresh → Observer

---

### 🔵 Q77: Design a coupon and discount engine.

**🟢 Polished answer:**

**Each coupon = conditions + action.**

```java
record CartSummary(long totalPaise, boolean firstOrder) {}

interface Discount {
    boolean applies(CartSummary cart);
    long amount(CartSummary cart);
}

class FlatOff implements Discount {
    private final long minimum, off;
    FlatOff(long minimum, long off) { this.minimum = minimum; this.off = off; }
    public boolean applies(CartSummary c) { return c.totalPaise() >= minimum; }
    public long amount(CartSummary c) { return Math.min(off, c.totalPaise()); }
}

class DiscountEngine {
    long best(CartSummary cart, List<Discount> discounts) {
        return discounts.stream()
                        .filter(d -> d.applies(cart))
                        .mapToLong(d -> d.amount(cart))
                        .max()
                        .orElse(0);
    }
}
```

**Clarify:** can coupons stack, and in what order? Add validity dates, per-user and global usage limits (decrement atomically), and a maximum cap for percentage offers.

**🟠 TL;DR:**

> Coupons are pluggable rules; stacking policy is a separate decision.

**🟣 Key mappings:**

- Discount types → Strategy
- Stacking → Chain / Decorator
- Conditions → Specification
- Usage limit → atomic counter

---

### 🔵 Q78: Design a rule engine using the Specification pattern.

**🟢 Polished answer:**

**Goal:** combine business conditions with AND, OR, NOT without nested `if` blocks.

```java
interface Spec<T> {
    boolean test(T item);

    default Spec<T> and(Spec<T> other) { return x -> test(x) && other.test(x); }
    default Spec<T> or(Spec<T> other) { return x -> test(x) || other.test(x); }
    default Spec<T> not() { return x -> !test(x); }
}

record Applicant(int age, long income, boolean defaulted) {}

class LoanRules {
    static final Spec<Applicant> ADULT = a -> a.age() >= 18;
    static final Spec<Applicant> EARNS = a -> a.income() >= 500_000;
    static final Spec<Applicant> DEFAULTER = a -> a.defaulted();
    static final Spec<Applicant> ELIGIBLE = ADULT.and(EARNS).and(DEFAULTER.not());
}
```

**Beyond code:** rules loaded from config need a parser into a Composite tree, priorities, conflict handling and an explanation of which rule failed.

**🟠 TL;DR:**

> Small predicates composed into bigger rules.

**🟣 Key mappings:**

- Rule tree → Composite
- Filters → Specification
- Rule sequence → Chain of Responsibility
- Config rules → Interpreter

---

### 🔵 Q79: Design a generic workflow / state machine engine.

**🟢 Polished answer:**

**Idea:** transitions are **data**: `(current state, event) → next state`.

```java
class StateMachine<S, E> {
    private final Map<S, Map<E, S>> table = new HashMap<>();
    private S current;

    StateMachine(S initial) { current = initial; }

    void allow(S from, E event, S to) {
        table.computeIfAbsent(from, k -> new HashMap<>()).put(event, to);
    }

    synchronized S fire(E event) {
        S next = table.getOrDefault(current, Map.of()).get(event);
        if (next == null) throw new IllegalStateException(event + " not allowed in " + current);
        current = next;
        return current;
    }
}
```

**Extensions:** guards (conditions), entry and exit actions, persisted state with a version, audit history.

**Table vs State pattern:** use a table when transitions matter most; use State classes when each state has rich behaviour.

**🟠 TL;DR:**

> Configure transitions in a map and reject everything else.

**🟣 Key mappings:**

- Order, ticket, approval flows → state machine
- Side effects → actions / Observer
- Guards → Strategy
- Restart safety → persisted state

---

### 🔵 Q80: Design a Circuit Breaker.

**🟢 Polished answer:**

**Purpose:** stop calling a failing dependency so it can recover and your threads are not stuck.

**States**

- `CLOSED`: calls pass; count failures.
- `OPEN`: fail fast until a cool-down ends.
- `HALF_OPEN`: allow one trial call; success closes, failure reopens.

```java
class CircuitBreaker {
    private final int threshold;
    private final long cooldownNanos;
    private int failures;
    private long openedAt;
    private boolean open, trialRunning;

    CircuitBreaker(int threshold, Duration cooldown) {
        this.threshold = threshold;
        this.cooldownNanos = cooldown.toNanos();
    }

    <T> T call(Supplier<T> action) {
        boolean trial = false;
        synchronized (this) {
            if (open) {
                if (trialRunning || System.nanoTime() - openedAt < cooldownNanos)
                    throw new IllegalStateException("circuit open");
                trialRunning = trial = true;
            }
        }
        try {
            T result = action.get();                 // outside the lock
            synchronized (this) { failures = 0; open = false; }
            return result;
        } catch (RuntimeException e) {
            synchronized (this) {
                if (trial || ++failures >= threshold) { open = true; openedAt = System.nanoTime(); }
            }
            throw e;
        } finally {
            if (trial) synchronized (this) { trialRunning = false; }
        }
    }
}
```

**Also:** timeouts, fallbacks and failure-rate windows. Libraries such as Resilience4j provide these.

**🟠 TL;DR:**

> Closed → open on failures → half-open trial → closed.

**🟣 Key mappings:**

- States → State
- Wrapping a call → Proxy / Decorator
- Degraded response → fallback
- Related → retry, timeout, bulkhead

---

### 🔵 Q81: Design a retry mechanism with exponential backoff.

**🟢 Polished answer:**

```java
class Retrier {
    <T> T run(Callable<T> action, int maxAttempts, long baseMillis) throws Exception {
        if (maxAttempts < 1) throw new IllegalArgumentException("maxAttempts must be at least 1");
        for (int attempt = 1; ; attempt++) {
            try {
                return action.call();
            } catch (IOException e) {                         // retry only transient errors
                if (attempt == maxAttempts) throw e;
                long cap = Math.min(30_000, baseMillis << Math.min(attempt - 1, 20));
                Thread.sleep(ThreadLocalRandom.current().nextLong(cap + 1));   // full jitter
            }
        }
    }
}
```

**Rules**

- Retry only **transient** errors, not validation failures.
- The operation must be **idempotent**.
- **Jitter** stops many clients retrying at the same moment.
- Cap attempts and delay; respect `Retry-After`.
- Avoid retrying at every layer, or load multiplies.

**🟠 TL;DR:**

> Bounded attempts, growing random delay, only for safe and transient cases.

**🟣 Key mappings:**

- Delay policy → Strategy
- Wrap any call → Decorator
- Persistent failure → dead-letter / circuit breaker
- Safety → idempotency

---

### 🔵 Q82: Design a database connection pool (Object Pool pattern).

**🟢 Polished answer:**

**Why:** connections are expensive to open and limited in number.

```java
class Pool<T> {
    private final BlockingQueue<T> idle;

    Pool(int size, Supplier<T> factory) {
        idle = new ArrayBlockingQueue<>(size);
        for (int i = 0; i < size; i++) idle.add(factory.get());
    }

    T borrow(long timeoutMillis) throws InterruptedException {
        T item = idle.poll(timeoutMillis, TimeUnit.MILLISECONDS);
        if (item == null) throw new IllegalStateException("pool exhausted");
        return item;
    }

    void release(T item) { idle.offer(item); }
}
```

**Production concerns:** validate connections before lending; reset state (rollback, autocommit); replace broken ones; detect leaks; guard against double release; return in `finally` or via `AutoCloseable`; min and max size.

**🟠 TL;DR:**

> Fixed set of reusable objects in a blocking queue with borrow timeout.

**🟣 Key mappings:**

- Reuse → Object Pool
- Creation → Factory
- Return on close → Proxy
- Waiting → `BlockingQueue` / `Semaphore`

---

### 🔵 Q83: Design a distributed unique ID generator (Snowflake).

**🟢 Polished answer:**

**64-bit layout:** 1 sign bit, 41 bits timestamp (milliseconds), 10 bits machine ID, 12 bits sequence. That allows 4096 IDs per millisecond per machine.

```java
class Snowflake {
    private static final long EPOCH = 1_700_000_000_000L;
    private final long machineId;
    private long lastMillis = -1, sequence;

    Snowflake(long machineId) {
        if (machineId < 0 || machineId > 1023) throw new IllegalArgumentException("bad machine id");
        this.machineId = machineId;
    }

    synchronized long nextId() {
        long now = System.currentTimeMillis();
        if (now < lastMillis) throw new IllegalStateException("clock moved backwards");
        if (now == lastMillis) {
            sequence = (sequence + 1) & 4095;
            if (sequence == 0) while ((now = System.currentTimeMillis()) <= lastMillis) Thread.onSpinWait();
        } else {
            sequence = 0;
        }
        lastMillis = now;
        return ((now - EPOCH) << 22) | (machineId << 12) | sequence;
    }
}
```

**Alternatives:** UUID (random, larger), database sequences (central), ranges handed to each server.

**🟠 TL;DR:**

> Time + machine + sequence gives roughly time-ordered unique IDs.

**🟣 Key mappings:**

- Ordering → timestamp prefix
- Uniqueness across nodes → machine ID
- Clock skew → main risk
- One instance per process → injected singleton

---

### 🔵 Q84: Design a feature flag system.

**🟢 Polished answer:**

**Need:** turn features on or off without deploying; roll out gradually.

```java
record Flag(String name, boolean enabled, int percent, Set<String> allowList) {}

class FeatureFlags {
    private final Map<String, Flag> flags = new ConcurrentHashMap<>();

    void update(Flag flag) { flags.put(flag.name(), flag); }

    boolean isOn(String name, String userId) {
        Flag f = flags.get(name);
        if (f == null || !f.enabled()) return false;        // safe default
        if (f.allowList().contains(userId)) return true;
        return Math.floorMod((name + ":" + userId).hashCode(), 100) < f.percent();
    }
}
```

**Design points:** stable hashing keeps a user's experience consistent; cache locally and refresh by push or poll; audit changes; delete stale flags.

**🟠 TL;DR:**

> Flag rules evaluated locally with a stable percentage hash.

**🟣 Key mappings:**

- Targeting rules → Strategy / Specification
- Live updates → Observer
- Missing flag → default off
- Rollout → consistent bucketing

---

### 🔵 Q85: Design a multithreaded web crawler.

**🟢 Polished answer:**

**Parts:** URL frontier (queue), visited set, worker pool, fetcher and parser interfaces.

```java
class Crawler {
    private final Function<String, List<String>> linkFetcher;
    private final Set<String> visited = ConcurrentHashMap.newKeySet();
    private final ExecutorService pool = Executors.newFixedThreadPool(8);
    private final Phaser pending = new Phaser(1);

    Crawler(Function<String, List<String>> linkFetcher) { this.linkFetcher = linkFetcher; }

    Set<String> crawl(String seed) {
        submit(seed);
        pending.arriveAndAwaitAdvance();   // wait until all tasks finish
        pool.shutdown();
        return visited;
    }

    private void submit(String url) {
        if (!visited.add(url)) return;     // atomic de-duplication
        pending.register();
        pool.execute(() -> {
            try { linkFetcher.apply(url).forEach(this::submit); }
            finally { pending.arriveAndDeregister(); }
        });
    }
}
```

**Note:** this is for one small crawl (a `Phaser` allows at most 65,535 parties).

**Add:** depth limit, `robots.txt`, per-host rate limit, URL normalisation, timeouts.

**🟠 TL;DR:**

> Thread pool + concurrent visited set + correct completion detection.

**🟣 Key mappings:**

- Dedup → concurrent set
- Fetch / parse → Strategy
- Politeness → rate limiter
- Completion → `Phaser` / counter

---

### 🔵 Q86: Template Method: how do hooks work, and what are its risks?

**🟢 Polished answer:**

A base class defines the algorithm; subclasses fill in steps.

- **Abstract step:** must be overridden.
- **Hook:** has a default; may be overridden.

```java
abstract class Beverage {
    final void prepare() {
        boilWater();
        brew();
        if (wantsCondiments()) addCondiments();
    }

    private void boilWater() { System.out.println("boiling"); }
    abstract void brew();
    void addCondiments() {}
    boolean wantsCondiments() { return false; }       // hook
}

class Tea extends Beverage {
    void brew() { System.out.println("steeping tea"); }
}
```

**Risks:** tight coupling to the base class, confusing control flow with many hooks, one inheritance slot used up. If steps need to be mixed freely, inject strategies instead.

**🟠 TL;DR:**

> Final skeleton, overridable steps.

**🟣 Key mappings:**

- Parsers, report generators → Template Method
- "Don't call us, we'll call you" → IoC
- Mix-and-match steps → Strategy
- Protect order → `final`

---

### 🔵 Q87: Explain the Composite pattern.

**🟢 Polished answer:**

**Intent:** treat single objects and groups of objects in the same way (part-whole tree).

```java
interface Component { long price(); }

record Item(long price) implements Component {}

class Box implements Component {
    private final List<Component> children = new ArrayList<>();
    void add(Component c) { children.add(c); }
    public long price() { return children.stream().mapToLong(Component::price).sum(); }
}
```

**Uses:** file systems, UI widget trees, organisation charts, menus and submenus, expression trees.

**Design choice:** putting `add` and `remove` on the common interface makes it uniform but lets leaves receive invalid calls. Keeping them on the composite is safer.

**Watch out:** cycles and very deep recursion.

**🟠 TL;DR:**

> One interface for leaf and container; recursion does the rest.

**🟣 Key mappings:**

- Tree structures → Composite
- Operations over the tree → Visitor
- Traversal → Iterator
- Folder/file → classic example

---

### 🔵 Q88: Prototype pattern: shallow copy vs deep copy?

**🟢 Polished answer:**

**Prototype:** create new objects by copying a configured one.

- **Shallow copy:** nested objects are shared.
- **Deep copy:** nested mutable objects are copied too.

```java
class Document {
    private final String title;
    private final List<StringBuilder> sections;

    Document(String title, List<StringBuilder> sections) {
        this.title = title;
        this.sections = sections;
    }

    Document deepCopy() {
        List<StringBuilder> copy = new ArrayList<>();
        for (StringBuilder s : sections) copy.add(new StringBuilder(s));
        return new Document(title, copy);
    }
}
```

**Java note:** avoid `Cloneable`; its design is awkward. Prefer a copy constructor or a copy method. Immutable fields (like `String`) can be shared safely.

**Uses:** game entity templates, document templates, expensive-to-load configurations.

**🟠 TL;DR:**

> Copy a template; deep-copy anything mutable.

**🟣 Key mappings:**

- Costly creation → Prototype
- Shared nested state → shallow copy bug
- Copy constructor → preferred
- Registry of templates → Factory + Prototype

---

### 🔵 Q89: Explain the Bridge pattern. How is it different from Adapter?

**🟢 Polished answer:**

**Bridge:** separate two dimensions that vary independently, connected by composition.

Without it, shapes × renderers needs one class per pair.

```java
interface Renderer { String circle(int radius); }

class SvgRenderer implements Renderer {
    public String circle(int r) { return "<circle r='" + r + "'/>"; }
}

abstract class Figure {
    protected final Renderer renderer;
    Figure(Renderer renderer) { this.renderer = renderer; }
    abstract String draw();
}

class Disc extends Figure {
    Disc(Renderer renderer) { super(renderer); }
    String draw() { return renderer.circle(5); }
}
```

**Bridge vs Adapter:** Bridge is planned **up front** to let both sides grow. Adapter is applied **afterwards** to make existing incompatible code work.

**Other example:** message type (alert, reminder) × channel (SMS, email).

**🟠 TL;DR:**

> Two independent hierarchies joined by a reference.

**🟣 Key mappings:**

- M × N classes → Bridge
- Retrofit → Adapter
- Implementation swap → composition
- Drivers / platforms → Bridge

---

### 🔵 Q90: Explain the Visitor pattern and double dispatch.

**🟢 Polished answer:**

**Intent:** add new operations over a fixed set of types without editing them.

**Double dispatch:** the call depends on both the element type (`accept`) and the visitor type (`visit`).

```java
interface NodeVisitor<R> {
    R number(int value);
    R add(Node left, Node right);
}

interface Node { <R> R accept(NodeVisitor<R> v); }

record Num(int value) implements Node {
    public <R> R accept(NodeVisitor<R> v) { return v.number(value); }
}

record Sum(Node left, Node right) implements Node {
    public <R> R accept(NodeVisitor<R> v) { return v.add(left, right); }
}

class Evaluator implements NodeVisitor<Integer> {
    public Integer number(int value) { return value; }
    public Integer add(Node l, Node r) { return l.accept(this) + r.accept(this); }
}
```

**Trade-off:** new operations are easy, new element types are hard.

**Modern Java:** sealed interfaces with pattern-matching `switch` often replace Visitor.

**🟠 TL;DR:**

> Move operations out of a stable type hierarchy.

**🟣 Key mappings:**

- AST, file tree, tax by item type → Visitor
- Stable types, growing operations → good fit
- Growing types → poor fit
- Java 21 → sealed + `switch`

---

### 🔵 Q91: Mediator vs Observer?

**🟢 Polished answer:**

- **Mediator:** objects talk through a central coordinator that contains the interaction rules.
- **Observer:** a subject broadcasts; listeners decide what to do.

```java
class ChatRoom {
    private final Map<String, Consumer<String>> members = new HashMap<>();

    void join(String name, Consumer<String> inbox) { members.put(name, inbox); }

    void send(String from, String message) {
        members.forEach((name, inbox) -> {
            if (!name.equals(from)) inbox.accept(from + ": " + message);
        });
    }
}
```

**Benefit of Mediator:** turns a many-to-many web into many-to-one.

**Risk:** the mediator becomes a god class. Split by responsibility.

**Examples:** air traffic control, chat room, elevator controller, UI dialog coordinating widgets.

**🟠 TL;DR:**

> Mediator coordinates; Observer announces.

**🟣 Key mappings:**

- Complex interactions → Mediator
- One-to-many events → Observer
- Too much logic in one place → god class
- Elevator / traffic controller → Mediator

---

### 🔵 Q92: How do you design an immutable class, and why?

**🟢 Polished answer:**

**Steps**

1. Make the class `final`.
2. Make all fields `private final`.
3. No setters.
4. Copy mutable inputs and never leak mutable internals.
5. Do not let `this` escape the constructor.

```java
final class Order {
    private final String id;
    private final List<String> items;

    Order(String id, List<String> items) {
        this.id = id;
        this.items = List.copyOf(items);       // defensive, unmodifiable copy
    }

    List<String> items() { return items; }

    Order withItem(String item) {
        List<String> next = new ArrayList<>(items);
        next.add(item);
        return new Order(id, next);
    }
}
```

**Benefits:** thread safe without locks, safe as map keys, easy to reason about.

**Note:** `record` fields are final, but a mutable list inside a record is still mutable unless you copy it.

**🟠 TL;DR:**

> Final everything and defensive copies.

**🟣 Key mappings:**

- Thread safety → immutability
- Updates → `with...` methods
- Value objects → `record`
- Many fields → Builder

---

### 🔵 Q93: Explain the `equals` and `hashCode` contract and why it matters in LLD.

**🟢 Polished answer:**

**Contract**

- Equal objects **must** have equal hash codes.
- Unequal objects may share a hash code.
- `equals` is reflexive, symmetric, transitive, consistent, and false for `null`.

```java
final class SeatId {
    private final String screen;
    private final int number;

    SeatId(String screen, int number) { this.screen = screen; this.number = number; }

    @Override public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof SeatId other)) return false;
        return number == other.number && screen.equals(other.screen);
    }

    @Override public int hashCode() { return Objects.hash(screen, number); }
}
```

**What breaks:** override only `equals` and a `HashMap` lookup may miss the key. Mutate a field used in the hash and the entry is effectively lost.

**Entities vs value objects:** entities compare by ID; value objects compare by all values.

**🟠 TL;DR:**

> Override both together, using immutable fields.

**🟣 Key mappings:**

- HashMap keys → correct contract
- Value object → `record`
- Entity → identity by ID
- Sorting → `compareTo` consistent with `equals`

---

### 🔵 Q94: How do you design error and exception handling?

**🟢 Polished answer:**

**Principles**

- Fail fast: validate at the boundary.
- Use **domain exceptions** with useful context.
- Catch only where you can do something.
- Never swallow exceptions.
- Do not use exceptions for normal control flow.

```java
class BookingException extends RuntimeException {
    BookingException(String message) { super(message); }
}

class SeatUnavailableException extends BookingException {
    SeatUnavailableException(String seatId) { super("Seat not available: " + seatId); }
}
```

**Checked vs unchecked (Java):** checked for recoverable conditions the caller must handle; unchecked for programming errors and most domain rule failures.

**At the API edge:** map exceptions to status codes and a consistent body; hide stack traces from users; log once with a correlation ID.

**Cleanup:** `try-with-resources` and `finally`; leave state consistent after a failure.

**🟠 TL;DR:**

> Specific exceptions, handled at the right layer, with state left consistent.

**🟣 Key mappings:**

- Domain errors → custom hierarchy
- Resources → try-with-resources
- "Not found" → `Optional`
- Transient errors → retry

---

### 🔵 Q95: How do you make your design testable?

**🟢 Polished answer:**

**Design choices that enable testing**

- Inject dependencies, including **time** and **randomness**.
- Keep business logic free of I/O.
- Prefer small pure methods.
- Avoid static mutable state.

```java
class SessionPolicy {
    private final Supplier<Instant> clock;
    SessionPolicy(Supplier<Instant> clock) { this.clock = clock; }

    boolean isExpired(Instant createdAt) {
        return clock.get().isAfter(createdAt.plus(Duration.ofMinutes(30)));
    }
}
```

A test passes a fixed clock, so no `sleep` is needed.

**Test list to mention**

1. Happy path.
2. Boundaries (empty, full, exactly at the limit).
3. Invalid input.
4. Failure of a dependency (using a fake).
5. Concurrency (many threads; assert the invariant).

**Test doubles:** stub returns data, mock verifies calls, fake is a working light implementation.

**🟠 TL;DR:**

> Inject anything unpredictable and test behaviour and boundaries.

**🟣 Key mappings:**

- DI → testability
- Clock / random → injected
- Repository → in-memory fake
- Race conditions → stress test

---

### 🔵 Q96: Print numbers in order using multiple threads (odd/even).

**🟢 Polished answer:**

**Using semaphores:** each thread waits for its permit, then releases the other.

```java
class OddEven {
    private final Semaphore odd = new Semaphore(1);
    private final Semaphore even = new Semaphore(0);

    void print(int start, int max, Semaphore mine, Semaphore other) {
        for (int i = start; i <= max; i += 2) {
            mine.acquireUninterruptibly();
            System.out.println(i);
            other.release();
        }
    }

    void run(int max) throws InterruptedException {
        Thread a = new Thread(() -> print(1, max, odd, even));
        Thread b = new Thread(() -> print(2, max, even, odd));
        a.start();
        b.start();
        a.join();
        b.join();
    }
}
```

**Alternatives:** `synchronized` with `wait`/`notifyAll` and a shared counter; `ReentrantLock` with conditions.

**N threads:** an array of N semaphores; thread i releases thread (i + 1) % N.

**🟠 TL;DR:**

> Hand a permit back and forth.

**🟣 Key mappings:**

- Turn taking → `Semaphore`
- Wait for condition → `wait` / `await`
- One-time gate → `CountDownLatch`
- Same family → FooBar, H2O problems

---

### 🔵 Q97: Implement a read-write lock.

**🟢 Polished answer:**

**Rules:** many readers **or** one writer. Waiting writers block new readers so writers do not starve.

```java
class SimpleReadWriteLock {
    private int readers, waitingWriters;
    private boolean writing;

    synchronized void lockRead() throws InterruptedException {
        while (writing || waitingWriters > 0) wait();
        readers++;
    }

    synchronized void unlockRead() {
        if (--readers == 0) notifyAll();
    }

    synchronized void lockWrite() throws InterruptedException {
        waitingWriters++;
        try {
            while (writing || readers > 0) wait();
            writing = true;
        } finally {
            waitingWriters--;
            if (!writing) notifyAll();        // interrupted: let readers continue
        }
    }

    synchronized void unlockWrite() {
        writing = false;
        notifyAll();
    }
}
```

**Trade-off:** writer preference can starve readers under constant writes. This version is not reentrant.

**In real code:** `ReentrantReadWriteLock` or `StampedLock`.

**🟠 TL;DR:**

> Count readers, flag the writer, and give waiting writers priority.

**🟣 Key mappings:**

- Read-heavy data → read-write lock
- Starvation → fairness policy
- Optimistic reads → `StampedLock`
- Snapshot reads → copy-on-write

---

### 🔵 Q98: How does `ConcurrentHashMap` work, and when is it not enough?

**🟢 Polished answer:**

**How it works (Java 8+)**

- Array of bins.
- An empty bin is filled using **CAS**.
- A non-empty bin is updated while synchronising on its first node.
- Reads generally do not lock.
- Long chains become trees; resizing is shared among threads.
- `null` keys and values are not allowed.

**Not enough when:** you combine calls.

```java
class Visits {
    private final Map<String, Integer> counts = new ConcurrentHashMap<>();

    void broken(String k) { counts.put(k, counts.getOrDefault(k, 0) + 1); }   // lost updates

    void correct(String k) { counts.merge(k, 1, Integer::sum); }              // atomic
}
```

**Also:** iterators are weakly consistent; `size()` is only a moment-in-time value; invariants across two keys need an external lock.

**vs `Collections.synchronizedMap`:** that one locks the whole map.

**🟠 TL;DR:**

> Fine-grained and fast per key; use `compute` or `merge` for compound updates.

**🟣 Key mappings:**

- Atomic update → `compute` / `merge`
- Lazy init → `computeIfAbsent`
- Cross-key invariant → lock
- Hot counters → `LongAdder`

---

### 🔵 Q99: Explain the Iterator and Null Object patterns.

**🟢 Polished answer:**

**Iterator:** walk a collection without exposing its internal structure.

```java
class Range implements Iterable<Integer> {
    private final int from, to;
    Range(int from, int to) { this.from = from; this.to = to; }

    public Iterator<Integer> iterator() {
        return new Iterator<>() {
            private int current = from;
            public boolean hasNext() { return current < to; }
            public Integer next() {
                if (!hasNext()) throw new NoSuchElementException();
                return current++;
            }
        };
    }
}
```

**Null Object:** provide a "do nothing" implementation instead of `null`.

```java
interface AuditLog { void record(String event); }

class NoOpAuditLog implements AuditLog {
    public void record(String event) {}
}
```

**Caution:** a Null Object can hide a real configuration error. Use it only when doing nothing is valid.

**🟠 TL;DR:**

> Iterator hides structure; Null Object removes null checks.

**🟣 Key mappings:**

- For-each support → `Iterable`
- Fail-fast iteration → modification count
- Optional behaviour → Null Object
- Optional value → `Optional`

---

### 🔵 Q100: What mistakes commonly fail an LLD round, and how do you review your own design before finishing?

**🟢 Polished answer:**

**Common mistakes**

1. Coding before clarifying requirements.
2. One god class holding all the logic.
3. Deep inheritance where composition fits.
4. Forcing patterns to look impressive.
5. Ignoring concurrency where state is shared.
6. Using `double` for money.
7. No invalid-input handling.
8. Spending too long on diagrams and leaving no running code.
9. Silence: not explaining decisions.
10. Defending a design instead of adapting to feedback.

**Five-minute self-review**

- **Requirements:** does every agreed use case work end to end?
- **Change test:** add one new type or rule. How many classes change?
- **Concurrency test:** what if two users do this at the same instant?
- **Failure test:** what if a dependency times out halfway?
- **Readability test:** do names explain intent without comments?

**Closing line you can use:**
"The core flow works. With more time I would add persistence, more tests, and finer-grained locking."

**🟠 TL;DR:**

> Clarify, keep it simple and runnable, then stress the design with change, concurrency and failure.

**🟣 Key mappings:**

- God class → SRP
- New requirement → OCP
- Shared state → thread safety
- Partial failure → compensation
- Communication → scored as much as code

---

## ✅ Suggested study plan

| Order | Focus | Questions |
|---|---|---|
| 1 | Method and fundamentals | Q1, Q2, Q4, Q10, Q11 – Q13 |
| 2 | Core design problems (code them without looking) | Q3, Q5 – Q9 |
| 3 | Next set of problems and concurrency | Q14 – Q25 |
| 4 | Patterns, principles and more designs | Q26 – Q50 |
| 5 | Breadth and follow-ups | Q51 – Q100 |

**Practice tip:** set a 60-minute timer, write code that compiles and runs, then add one new requirement and see how much you have to change.
