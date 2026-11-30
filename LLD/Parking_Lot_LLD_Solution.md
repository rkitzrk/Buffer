# Parking Lot: Complete LLD Solution + How to Answer in the Interview

Language: **C++17**. The code below was compiled with `g++ -std=c++17 -Wall -Wextra -pthread` (zero warnings) and run. The real output is in Section 8.
How to use this file: read Sections 1-5 (the interview script), type out Section 6 (the code) yourself in order, then read Sections 7-10 (explanations and follow-up answers).

---

## 1. How the 45-60 minute interview should flow

| Time | What you do | What you produce |
|---|---|---|
| 0-5 min | Clarify requirements, state assumptions | A short requirements list on the board |
| 5-10 min | Identify entities, relationships, sketch class diagram | Boxes and arrows |
| 10-15 min | Define public API and decide patterns | `park()`, `unpark()`, 2 Strategy interfaces |
| 15-40 min | Write code: enums, then entities, then strategies, then `ParkingLot` | Compiling-quality code |
| 40-50 min | Run through a demo, walk the edge cases | `main()` + verbal trace |
| 50-60 min | Extensibility + concurrency + follow-ups | Spoken answers |

**Golden rule:** talk while you work. Interviewers grade your reasoning, not just the final code.

---

## 2. Step 1: Clarify requirements (say this out loud)

### What to say
> "Before I design, I'd like to clarify the scope so I don't build the wrong thing. Can I ask a few questions?"

### Questions to ask, and the assumptions to state
| Question | Assumption I'll state if interviewer says "your call" |
|---|---|
| Who uses it? | Drivers via entry/exit gate. Attendants/admin are out of scope. |
| What vehicle types? | Motorcycle, Car, Truck |
| Spot types? | Small, Medium, Large |
| Can a smaller vehicle use a bigger spot? | Yes (bike can take any spot, car medium or large, truck large only), picking the **smallest fitting** spot to save big spots |
| Multiple floors? | Yes |
| How is a spot chosen? | Lowest floor first; best-fit within the floor. Should be pluggable. |
| Pricing? | Hourly rate by vehicle type, rounded **up** to the next hour, minimum 1 hour. Should be pluggable. |
| Payment processing? | Out of scope. I only calculate the fee and return a receipt. |
| Ticket? | Issued on entry; required to exit. A ticket can only be used once. |
| Concurrency? | Multiple gates operate at once, so it must be thread-safe. |
| Persistence/UI? | Out of scope. In-memory only. |

### Write these on the board as the requirements
**Functional**
1. Park a vehicle: find a suitable free spot, mark it occupied, issue a ticket.
2. Unpark: validate the ticket, free the spot, compute the fee, return a receipt.
3. Report free spots per type.
4. Reject: lot full, same vehicle parked twice, invalid/used ticket.

**Non-functional**
- Thread-safe, extensible (new vehicle types, fee rules, allocation rules), testable.

---

## 3. Step 2: Identify entities (nouns) and relationships

### What to say
> "Let me underline the nouns in the requirements: Vehicle, ParkingSpot, ParkingFloor, ParkingLot, Ticket, Receipt, and fee/allocation rules. The rules sound like *behaviors that can change*, so I'll model them as Strategies instead of hard-coding them."

### Entities and their single responsibility (SRP)
| Class | Responsibility |
|---|---|
| `Vehicle` | Holds plate + type (immutable data) |
| `ParkingSpot` | Knows its type, whether it's occupied, and whether a vehicle fits |
| `ParkingFloor` | Owns a group of spots |
| `Ticket` / `Receipt` | Plain data records (entry proof / exit bill) |
| `FeeStrategy` (interface) | "Given a ticket and exit time, what is the fee?" |
| `SpotAllocationStrategy` (interface) | "Which free spot should this vehicle get?" |
| `ParkingLot` | Coordinator/facade: public API, owns floors, tickets, thread safety |

### Class diagram (draw this)
```
                         +-----------------------------+
                         |         ParkingLot          |
                         +-----------------------------+
                         | - floors_ : vector<Floor>   |<>----------+ composition
                         | - allocator_ : unique_ptr   |            |
                         | - feeStrategy_ : unique_ptr |            v
                         | - activeTickets_ : map      |    +----------------+
                         | - parkedPlates_ : set       |    |  ParkingFloor  |
                         | - mu_ : mutex               |    +----------------+
                         +-----------------------------+    | - spots_       |<>--- ParkingSpot
                         | + park(Vehicle): optional<T>|    +----------------+      (composition)
                         | + unpark(ticketId): Receipt |
                         | + freeSpots(): map          |
                         +--------+-----------+--------+
                                  |           |
                     uses (DIP)   |           |  uses (DIP)
                                  v           v
                +---------------------+   +---------------------------+
                |  <<interface>>      |   |  <<interface>>            |
                |  FeeStrategy        |   |  SpotAllocationStrategy   |
                +---------------------+   +---------------------------+
                          ^                           ^
                          |                           |
                 HourlyFeeStrategy          NearestBestFitStrategy

   Ticket, Receipt: plain structs (data).   Vehicle: immutable value class.
```

### Relationships to say out loud
- `ParkingLot` **composes** floors, and floors **compose** spots: they have no meaning without the lot.
- `ParkingLot` **depends on abstractions** (`FeeStrategy`, `SpotAllocationStrategy`), not concrete classes. That is **Dependency Inversion**.
- Concrete strategies **realize** (implement) the interfaces.

---

## 4. Step 3: API and design decisions (say these, they score points)

### Public API
```cpp
std::optional<Ticket> park(const Vehicle& v, TimePoint now = system_clock::now());
Receipt               unpark(const std::string& ticketId, TimePoint now = system_clock::now());
std::map<SpotType,int> freeSpots() const;
```

### Decisions and the one-line justification for each
| Decision | Justification to say |
|---|---|
| `park()` returns `std::optional<Ticket>` | "A full lot is a **normal outcome**, not an error, so I return empty instead of throwing." |
| Throw `invalid_argument` for double-park / bad ticket | "These are **caller mistakes or bad input**, so exceptions make sense." |
| `now` is a parameter with a default | "Injecting time makes the fee logic **deterministically testable** without `sleep`." |
| Fee rule = `FeeStrategy` | "Pricing changes often (weekend rates, flat fees) so it must be swappable: **Open/Closed**." |
| Allocation rule = `SpotAllocationStrategy` | "Tomorrow they may want 'closest to elevator' or 'fill floor by floor'. Swap the strategy, no change to `ParkingLot`." |
| `enum class` for types | "Type-safe fixed categories, no magic strings." |
| Spot fit uses numeric ordering of `SpotType` | "Small=1, Medium=2, Large=3, so `canFit` is one comparison, not a table." |
| One coarse `std::mutex` in `ParkingLot` | "Simple and **provably correct** first. I can discuss finer locking if asked." |
| Compute fee **before** releasing the spot | "If fee calculation throws, no state has changed (**exception safety**)." |
| `parkedPlates_` set | "O(1) detection of the same vehicle parking twice." |
| **No** `VehicleFactory` | "Vehicle is a data class with an enum, so a factory would be over-engineering (**YAGNI**). If vehicles gained different *behavior*, I'd subclass and add a factory." |

### Patterns used (and the honest answer on *why*)
1. **Strategy** x2 (fee, allocation): behavior that varies and must be swappable.
2. **Facade** (`ParkingLot`): the client sees 3 methods, not floors/spots/tickets.
3. **Dependency Injection**: strategies passed through the constructor.

> Say: "I deliberately used only the patterns that earn their place. I'm not forcing Singleton or Factory here."

---

## 5. Step 4: What to say while coding (narration script)

1. **Enums first:** "I'll start with `VehicleType` and `SpotType`, plus a helper `minSpotFor` that says the minimum spot size a vehicle needs."
2. **`ParkingSpot`:** "It guards its own invariant: occupying an occupied spot throws, so a bug elsewhere can't silently double-book."
3. **`ParkingFloor`:** "A thin container that assigns spot ids per floor."
4. **Records:** "`Ticket` and `Receipt` are plain structs; they carry data only."
5. **Strategies:** "Interfaces first, then one implementation each."
6. **`ParkingLot`:** "Lock once at the top of each public method, validate, mutate, return."
7. **`main`:** "I'll demo happy path, full lot, double park, reused ticket, and a race."

---

## 6. The code (type it in this order; the parts concatenate into one file)

### Part 1: includes, enums, `Vehicle`
```cpp
#include <algorithm>
#include <atomic>
#include <chrono>
#include <iostream>
#include <map>
#include <memory>
#include <mutex>
#include <optional>
#include <stdexcept>
#include <string>
#include <thread>
#include <unordered_map>
#include <unordered_set>
#include <vector>

using TimePoint = std::chrono::system_clock::time_point;

// ---------- Enums ----------
enum class VehicleType { MOTORCYCLE, CAR, TRUCK };
enum class SpotType { SMALL = 1, MEDIUM = 2, LARGE = 3 };

inline SpotType minSpotFor(VehicleType t) {
    switch (t) {
        case VehicleType::MOTORCYCLE: return SpotType::SMALL;
        case VehicleType::CAR:        return SpotType::MEDIUM;
        case VehicleType::TRUCK:      return SpotType::LARGE;
    }
    throw std::invalid_argument("unknown vehicle type");
}

// ---------- Vehicle ----------
class Vehicle {
    std::string plate_;
    VehicleType type_;
public:
    Vehicle(std::string plate, VehicleType type) : plate_(std::move(plate)), type_(type) {
        if (plate_.empty()) throw std::invalid_argument("plate cannot be empty");
    }
    const std::string& plate() const { return plate_; }
    VehicleType type() const { return type_; }
};
```

### Part 2: `ParkingSpot`, `ParkingFloor`
```cpp
// ---------- ParkingSpot ----------
class ParkingSpot {
    int id_;
    int floor_;
    SpotType type_;
    bool occupied_ = false;
public:
    ParkingSpot(int id, int floor, SpotType type) : id_(id), floor_(floor), type_(type) {}
    int id() const { return id_; }
    int floor() const { return floor_; }
    SpotType type() const { return type_; }
    bool isFree() const { return !occupied_; }
    bool canFit(VehicleType v) const {
        return static_cast<int>(type_) >= static_cast<int>(minSpotFor(v));
    }
    void occupy() {
        if (occupied_) throw std::logic_error("spot already occupied");
        occupied_ = true;
    }
    void release() {
        if (!occupied_) throw std::logic_error("spot already free");
        occupied_ = false;
    }
};

// ---------- ParkingFloor ----------
class ParkingFloor {
    int number_;
    std::vector<ParkingSpot> spots_;
public:
    explicit ParkingFloor(int number) : number_(number) {}
    void addSpot(SpotType t) {
        spots_.emplace_back(static_cast<int>(spots_.size()), number_, t);
    }
    int number() const { return number_; }
    std::vector<ParkingSpot>& spots() { return spots_; }
    const std::vector<ParkingSpot>& spots() const { return spots_; }
};
```

### Part 3: `Ticket`, `Receipt`, and the strategies
```cpp
// ---------- Ticket / Receipt ----------
struct Ticket {
    std::string id;
    std::string plate;
    VehicleType vehicleType;
    int floor;
    int spotId;
    TimePoint entryTime;
};
struct Receipt {
    std::string ticketId;
    std::string plate;
    long long minutes;
    double fee;
};

// ---------- Strategy: fee ----------
class FeeStrategy {
public:
    virtual ~FeeStrategy() = default;
    virtual double calculate(const Ticket& t, TimePoint exitTime) const = 0;
};

class HourlyFeeStrategy : public FeeStrategy {
    std::map<VehicleType, double> ratePerHour_;
public:
    HourlyFeeStrategy()
        : ratePerHour_{{VehicleType::MOTORCYCLE, 10.0},
                       {VehicleType::CAR, 20.0},
                       {VehicleType::TRUCK, 50.0}} {}
    double calculate(const Ticket& t, TimePoint exitTime) const override {
        long long mins = std::chrono::duration_cast<std::chrono::minutes>(exitTime - t.entryTime).count();
        if (mins < 0) throw std::invalid_argument("exit time is before entry time");
        long long hours = std::max(1LL, (mins + 59) / 60);   // ceil, minimum 1 hour
        return static_cast<double>(hours) * ratePerHour_.at(t.vehicleType);
    }
};

// ---------- Strategy: spot allocation ----------
class SpotAllocationStrategy {
public:
    virtual ~SpotAllocationStrategy() = default;
    virtual ParkingSpot* find(std::vector<ParkingFloor>& floors, VehicleType type) = 0;
};

// Lowest floor first; on that floor pick the smallest spot that still fits (best fit).
class NearestBestFitStrategy : public SpotAllocationStrategy {
public:
    ParkingSpot* find(std::vector<ParkingFloor>& floors, VehicleType type) override {
        for (auto& floor : floors) {
            ParkingSpot* best = nullptr;
            for (auto& s : floor.spots()) {
                if (!s.isFree() || !s.canFit(type)) continue;
                if (!best || s.type() < best->type()) best = &s;
            }
            if (best) return best;
        }
        return nullptr;
    }
};
```

### Part 4: `ParkingLot` (the facade)
```cpp
// ---------- ParkingLot (facade + coordinator) ----------
class ParkingLot {
    std::vector<ParkingFloor> floors_;                 // never resized after construction
    std::unique_ptr<SpotAllocationStrategy> allocator_;
    std::unique_ptr<FeeStrategy> feeStrategy_;
    std::unordered_map<std::string, Ticket> activeTickets_;   // ticketId -> Ticket
    std::unordered_set<std::string> parkedPlates_;            // prevents double parking
    int nextTicketId_ = 1;
    mutable std::mutex mu_;
public:
    ParkingLot(std::vector<ParkingFloor> floors,
               std::unique_ptr<SpotAllocationStrategy> allocator,
               std::unique_ptr<FeeStrategy> feeStrategy)
        : floors_(std::move(floors)),
          allocator_(std::move(allocator)),
          feeStrategy_(std::move(feeStrategy)) {}

    // returns nullopt if lot is full; throws if the same vehicle is already parked
    std::optional<Ticket> park(const Vehicle& v, TimePoint now = std::chrono::system_clock::now()) {
        std::lock_guard<std::mutex> lock(mu_);
        if (parkedPlates_.count(v.plate()))
            throw std::invalid_argument("vehicle already parked: " + v.plate());
        ParkingSpot* spot = allocator_->find(floors_, v.type());
        if (!spot) return std::nullopt;
        spot->occupy();
        Ticket t{"T" + std::to_string(nextTicketId_++), v.plate(), v.type(),
                 spot->floor(), spot->id(), now};
        parkedPlates_.insert(v.plate());
        activeTickets_.emplace(t.id, t);
        return t;
    }

    // throws on invalid / already used ticket
    Receipt unpark(const std::string& ticketId, TimePoint now = std::chrono::system_clock::now()) {
        std::lock_guard<std::mutex> lock(mu_);
        auto it = activeTickets_.find(ticketId);
        if (it == activeTickets_.end())
            throw std::invalid_argument("invalid or already used ticket: " + ticketId);
        const Ticket& t = it->second;
        double fee = feeStrategy_->calculate(t, now);   // compute first: if it throws, state is untouched
        long long mins = std::chrono::duration_cast<std::chrono::minutes>(now - t.entryTime).count();
        floors_.at(t.floor).spots().at(t.spotId).release();
        parkedPlates_.erase(t.plate);
        Receipt r{t.id, t.plate, mins, fee};
        activeTickets_.erase(it);
        return r;
    }

    std::map<SpotType, int> freeSpots() const {
        std::lock_guard<std::mutex> lock(mu_);
        std::map<SpotType, int> m{{SpotType::SMALL, 0}, {SpotType::MEDIUM, 0}, {SpotType::LARGE, 0}};
        for (const auto& f : floors_)
            for (const auto& s : f.spots())
                if (s.isFree()) ++m[s.type()];
        return m;
    }
};
```

### Part 5: demo `main`
```cpp
void printAvailability(const ParkingLot& lot) {
    auto m = lot.freeSpots();
    std::cout << "  Free -> SMALL:" << m[SpotType::SMALL] << " MEDIUM:" << m[SpotType::MEDIUM]
              << " LARGE:" << m[SpotType::LARGE] << "\n";
}

std::vector<ParkingFloor> buildFloors() {
    std::vector<ParkingFloor> floors;
    ParkingFloor f0(0);
    f0.addSpot(SpotType::SMALL);  f0.addSpot(SpotType::SMALL);
    f0.addSpot(SpotType::MEDIUM); f0.addSpot(SpotType::MEDIUM);
    f0.addSpot(SpotType::LARGE);
    ParkingFloor f1(1);
    f1.addSpot(SpotType::SMALL);
    f1.addSpot(SpotType::MEDIUM); f1.addSpot(SpotType::MEDIUM);
    f1.addSpot(SpotType::LARGE);
    floors.push_back(std::move(f0));
    floors.push_back(std::move(f1));
    return floors;
}

int main() {
    using namespace std::chrono;
    ParkingLot lot(buildFloors(), std::make_unique<NearestBestFitStrategy>(),
                   std::make_unique<HourlyFeeStrategy>());
    TimePoint t0 = system_clock::now();

    std::cout << "Initial\n"; printAvailability(lot);

    auto t1 = lot.park(Vehicle("KA01-CAR", VehicleType::CAR), t0);
    std::cout << "Parked CAR: ticket " << t1->id << " floor " << t1->floor << " spot " << t1->spotId << "\n";
    auto t2 = lot.park(Vehicle("KA02-BIKE", VehicleType::MOTORCYCLE), t0);
    std::cout << "Parked BIKE: ticket " << t2->id << " floor " << t2->floor << " spot " << t2->spotId << "\n";
    auto t3 = lot.park(Vehicle("KA03-TRK", VehicleType::TRUCK), t0);
    std::cout << "Parked TRUCK: ticket " << t3->id << " floor " << t3->floor << " spot " << t3->spotId << "\n";
    printAvailability(lot);

    try { lot.park(Vehicle("KA01-CAR", VehicleType::CAR), t0); }
    catch (const std::exception& e) { std::cout << "Expected error: " << e.what() << "\n"; }

    Receipt r = lot.unpark(t1->id, t0 + hours(3) + minutes(10));
    std::cout << "Unpark " << r.plate << ": " << r.minutes << " min, fee = " << r.fee << " (expect 80)\n";

    try { lot.unpark(t1->id, t0 + hours(4)); }
    catch (const std::exception& e) { std::cout << "Expected error: " << e.what() << "\n"; }

    Receipt r2 = lot.unpark(t2->id, t0 + minutes(5));
    std::cout << "Unpark " << r2.plate << ": " << r2.minutes << " min, fee = " << r2.fee << " (expect 10, min 1 hr)\n";
    printAvailability(lot);

    // Concurrency test: 2 LARGE spots total, 1 used -> only 1 more truck can park
    std::cout << "Concurrency test (1 LARGE spot left, 8 threads race)\n";
    std::atomic<int> ok{0}, full{0};
    std::vector<std::thread> ts;
    for (int i = 0; i < 8; ++i) {
        ts.emplace_back([&, i] {
            auto t = lot.park(Vehicle("TRK-" + std::to_string(i), VehicleType::TRUCK), t0);
            if (t) ++ok; else ++full;
        });
    }
    for (auto& th : ts) th.join();
    std::cout << "  parked=" << ok << " rejected=" << full << " (expect 1 and 7)\n";
    return 0;
}
```

Build and run: `g++ -std=c++17 -Wall -Wextra -pthread parking.cpp -o parking && ./parking`

---

## 7. Walkthrough of the code (use this to explain it to the interviewer)

### 7.1 How `park()` works
1. Lock the mutex (one thread at a time inside the lot).
2. If the plate is already in `parkedPlates_`, throw (same vehicle can't be in two spots).
3. Ask the allocation strategy for a spot. If it returns `nullptr`, the lot is full, so return `nullopt`.
4. `spot->occupy()`, create a `Ticket` with a fresh id, record it, return it.

Key point to say: *the search and the occupy happen inside the same lock.* That avoids the **check-then-act race** where two threads both see the same spot free.

### 7.2 How `NearestBestFitStrategy` picks a spot
- Iterate floors from the lowest. On each floor, scan all free spots that fit, keep the **smallest type** that fits.
- Return the first floor that has any candidate.
- Complexity: O(total spots) per park in the worst case.
- Trace from the demo: the car (needs MEDIUM) got floor 0 spot 2 (MEDIUM), not the LARGE spot. The bike got spot 0 (SMALL). The truck got the only LARGE on floor 0.

### 7.3 How `unpark()` works
1. Lock. Look up the ticket; missing means invalid **or already used** (we erase on exit), so throw.
2. Compute the fee first. Only then release the spot, remove the plate, erase the ticket.
3. Fee rule: minutes rounded up to hours, minimum 1 hour. 190 minutes gives 4 hours, and 4 x 20 = 80. 5 minutes gives 1 hour, so 10.

### 7.4 Why `std::vector<ParkingSpot>` pointers are safe
`allocator_->find()` returns a raw pointer into a floor's vector. That is safe because **no spots are added after construction** and everything runs under the lot's mutex. If the interviewer asks "what if floors can be added at runtime?", answer: "Then I'd store spots by `unique_ptr`, or return a spot id instead of a pointer, so reallocation can't invalidate it."

### 7.5 Complexity summary
| Operation | Time | Notes |
|---|---|---|
| `park` | O(S) | S = total spots (scan); O(1) for ticket/plate maps |
| `unpark` | O(1) | direct lookup by ticket id, direct index into floor/spot |
| `freeSpots` | O(S) | scan; could be O(1) with maintained counters |

---

## 8. Verified output (from a real run)

```
Initial
  Free -> SMALL:3 MEDIUM:4 LARGE:2
Parked CAR: ticket T1 floor 0 spot 2
Parked BIKE: ticket T2 floor 0 spot 0
Parked TRUCK: ticket T3 floor 0 spot 4
  Free -> SMALL:2 MEDIUM:3 LARGE:1
Expected error: vehicle already parked: KA01-CAR
Unpark KA01-CAR: 190 min, fee = 80 (expect 80)
Expected error: invalid or already used ticket: T1
Unpark KA02-BIKE: 5 min, fee = 10 (expect 10, min 1 hr)
  Free -> SMALL:3 MEDIUM:4 LARGE:1
Concurrency test (1 LARGE spot left, 8 threads race)
  parked=1 rejected=7 (expect 1 and 7)
```
This covers: normal parking, best-fit, double-park, fee rounding, minimum fee, ticket reuse, and a race where exactly one of 8 threads wins the last LARGE spot.

---

## 9. Edge cases checklist (say these before the interviewer asks)
- Lot full: returns empty optional.
- Same vehicle parks twice: rejected.
- Invalid ticket / ticket used twice: rejected.
- Exit time earlier than entry time: fee strategy throws.
- Empty plate: constructor throws.
- Vehicle type with no fee configured: `ratePerHour_.at()` throws (fails loudly instead of charging 0).
- Bike in a LARGE spot when no SMALL is free: allowed by design (assumption stated up front).
- Concurrency: two gates racing for the last spot: exactly one wins (tested).

---

## 10. Follow-up questions and model answers

**Q1. How would you add a new vehicle type, e.g. Bus?**
> "Add `BUS` to `VehicleType`, add its case in `minSpotFor`, and add its rate in the fee strategy. To be honest, that touches three places because I used an enum plus switch. If new types changed often, I'd move this into a configuration table, a `map<VehicleType, VehicleSpec>` holding min spot size and rate, so adding a type becomes a data change, not a code change."

**Q2. Weekend or peak pricing?**
> "Write a new `FeeStrategy` such as `PeakHourFeeStrategy` and inject it into `ParkingLot`. No existing class changes: Open/Closed. For combining rules I could wrap strategies with a Decorator."

**Q3. Different spot-allocation rule (closest to the entrance)?**
> "New `SpotAllocationStrategy` implementation. `ParkingLot` doesn't change."

**Q4. Multiple entry/exit gates?**
> "Gates are just clients calling `park()`/`unpark()` on the same lot, which is already thread-safe. If I needed gate-specific behavior (a gate near floor 2), I'd add a `Gate` entity and pass it to the allocation strategy."

**Q5. Your single mutex limits throughput. How would you improve it?**
> "First measure, because a coarse lock is correct and usually fast enough since the critical section is tiny. If it became a bottleneck: (a) keep a **per-type free-spot structure** (e.g., a queue/set of free spot ids per `SpotType`) so allocation is O(1) instead of scanning; (b) use **per-floor locks**, always acquired in floor order to avoid deadlock; (c) use `std::atomic` flags per spot with compare-and-swap for lock-free claiming. I'd start with (a)."

**Q6. Payment?**
> "Add a `PaymentService` interface and a `PaymentStrategy` (cash, card, UPI). `unpark` would produce the `Receipt`, then the gate calls payment, and only then opens. I'd keep it out of `ParkingLot` for SRP."

**Q7. Lost ticket?**
> "Look up the active ticket by plate through `parkedPlates_`. I'd change that to a `plate -> ticketId` map and charge a lost-ticket penalty via the fee strategy."

**Q8. Reservations / EV charging / handicapped spots?**
> "Add attributes to `ParkingSpot` (e.g., `SpotFeature` flags) and a requirement on the request. The allocation strategy filters by them. Reservations need a `Reservation` entity with a time window and a status."

**Q9. Why Strategy and not if/else?**
> "The rules are expected to change independently, and if/else would force edits to `ParkingLot` for every change, risking regressions. Strategy isolates each rule and lets me unit-test it alone."

**Q10. Why not make `ParkingLot` a Singleton?**
> "A global instance hides dependencies and makes tests share state. One lot object is created in `main` and passed where needed. If a single instance is truly required, I'd enforce it at the composition root, not with a global."

**Q11. How would you test it?**
> "Unit-test `HourlyFeeStrategy` with fixed timestamps (boundary cases: 0, 1, 59, 60, 61 minutes). Unit-test `NearestBestFitStrategy` on hand-built floors. Integration-test `ParkingLot` for full lot and ticket reuse. A multi-threaded stress test checks no spot is double-booked. Because `now` is injected, none of it needs `sleep`."

**Q12. Scale to a chain of lots in many cities?**
> "That's a High-Level Design question. Each lot becomes a service instance with its own state or database, plus a directory service for lot lookup. I'd keep this LLD as the core of one lot service."

---

## 11. Common mistakes to avoid on this problem
1. Starting to code before asking questions.
2. Making `Car`, `Bike`, `Truck` subclasses with **no behavior difference**. That is inheritance for its own sake. An enum is enough here.
3. Putting fee calculation and spot search inside `ParkingLot` with `if/else`.
4. Returning raw `bool` for failures with no reason, or crashing on invalid input.
5. Ignoring "two cars arrive at once".
6. Marking the spot occupied *outside* the lock used for searching (race condition).
7. Forgetting the virtual destructor on the strategy interfaces.
8. Over-engineering with Singleton + Factory + Observer + Builder just to show off patterns.
9. Silence while coding.

---

## 12. 60-second closing summary to say at the end
> "To summarize: `ParkingLot` is a facade exposing `park`, `unpark` and `freeSpots`. It owns floors and spots by composition. The two rules likely to change, fee calculation and spot allocation, are Strategies injected through the constructor, so the lot follows Open/Closed and Dependency Inversion. The lot is protected by one mutex that covers search and occupy together, which prevents double-booking, and I verified that with a multi-threaded test. Failures are modelled deliberately: a full lot returns an empty optional, while invalid tickets and double parking throw. For extension, new vehicle types, pricing, or allocation rules touch one class each, and if throughput mattered I'd move to per-type free lists and finer locking."

---

## 13. Practice tasks (do these before moving on)
1. Retype Section 6 from scratch without looking. Time yourself (goal: under 30 min).
2. Add a `FlatRateFeeStrategy` (fixed fee per entry) and swap it in `main`.
3. Add a `FloorFillStrategy` (fill floor 1 before floor 0) and swap it in.
4. Add `BUS` with a config-table approach (see Q1).
5. Add a `plate -> ticketId` lookup and implement lost-ticket exit.
6. Write unit tests for the fee boundaries (0, 59, 60, 61, 120 minutes).

When you're done, ask for the next project (Tic-Tac-Toe or Library Management).
