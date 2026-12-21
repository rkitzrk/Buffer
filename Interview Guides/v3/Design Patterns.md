# 🎯 Design Patterns in C++ — SDE Interview Prep (Top 100 Questions)

> **Assumptions used to prepare this guide (change them if your target differs):**
> - Language: **modern C++17** (C++20 features are flagged where used). Compile with `g++ -std=c++17 -Wall -Wextra -pthread file.cpp`.
> - Scope: GoF patterns + C++ idioms + concurrency patterns + Low-Level Design (LLD) problems + distributed-system patterns + principles.
> - Questions are **sorted by interview importance**. Related questions were **merged** into one.
> - **No question repeats across tiers:** Top 10 → Q11–25 → Q26–50 → Q51–100.

**Legend (color highlights):**
🟥 **Must-know** &nbsp;|&nbsp; 🟩 **Advantage / Good practice** &nbsp;|&nbsp; 🟨 **Pitfall / Watch out** &nbsp;|&nbsp; 🟦 **Interview tip**

**How to read each question:** `Q<Number>` → **Polished answer** → **TL;DR** → **Key mappings**.

## 📑 Table of Contents


**🟥 Part 1 — Top 10**

- [Q1: What are design patterns? Why do we use them, how are they classified, and when should you NOT use them?](#q1-what-are-design-patterns-why-do-we-use-them-how-are-they-classified-and-when-should-you-not-use-them)
- [Q2: Explain the SOLID principles with C++ examples. How do they relate to design patterns?](#q2-explain-the-solid-principles-with-c-examples-how-do-they-relate-to-design-patterns)
- [Q3: Implement a thread-safe Singleton in C++. Compare approaches, and explain the pitfalls and alternatives.](#q3-implement-a-thread-safe-singleton-in-c-compare-approaches-and-explain-the-pitfalls-and-alternatives)
- [Q4: Explain Factory Method vs Abstract Factory (and the Simple Factory). Show C++ code and say when to use each.](#q4-explain-factory-method-vs-abstract-factory-and-the-simple-factory-show-c-code-and-say-when-to-use-each)
- [Q5: Explain the Observer pattern. Implement it in C++ safely (lifetimes, re-entrancy) and discuss thread-safety.](#q5-explain-the-observer-pattern-implement-it-in-c-safely-lifetimes-re-entrancy-and-discuss-thread-safety)
- [Q6: Explain the Strategy pattern. Show three ways to implement it in C++ (virtual, std::function, templates).](#q6-explain-the-strategy-pattern-show-three-ways-to-implement-it-in-c-virtual-stdfunction-templates)
- [Q7: Explain the Decorator pattern with C++ code. How does it differ from inheritance?](#q7-explain-the-decorator-pattern-with-c-code-how-does-it-differ-from-inheritance)
- [Q8: Explain the Builder pattern with a C++ fluent implementation. When is it better than constructors?](#q8-explain-the-builder-pattern-with-a-c-fluent-implementation-when-is-it-better-than-constructors)
- [Q9: What is RAII? How do smart pointers (unique_ptr, shared_ptr, weak_ptr) express ownership in pattern-based designs?](#q9-what-is-raii-how-do-smart-pointers-unique_ptr-shared_ptr-weak_ptr-express-ownership-in-pattern-based-designs)
- [Q10: Explain the Adapter pattern (object vs class adapter) with C++ code and real-world examples.](#q10-explain-the-adapter-pattern-object-vs-class-adapter-with-c-code-and-real-world-examples)

**🟧 Part 2 — Q11–25**

- [Q11: Explain the State pattern. Implement a media player (Stopped / Playing / Paused) in C++.](#q11-explain-the-state-pattern-implement-a-media-player-stopped--playing--paused-in-c)
- [Q12: Explain the Command pattern. Implement undo/redo in C++.](#q12-explain-the-command-pattern-implement-undoredo-in-c)
- [Q13: Explain the Proxy pattern and its types (virtual, protection, caching, smart reference) with C++ code.](#q13-explain-the-proxy-pattern-and-its-types-virtual-protection-caching-smart-reference-with-c-code)
- [Q14: Compare Adapter, Facade, Proxy, Decorator (and Bridge). They all "wrap" something — how do you tell them apart?](#q14-compare-adapter-facade-proxy-decorator-and-bridge-they-all-wrap-something--how-do-you-tell-them-apart)
- [Q15: Explain the Template Method pattern. How does it relate to the NVI idiom and how does it differ from Strategy?](#q15-explain-the-template-method-pattern-how-does-it-relate-to-the-nvi-idiom-and-how-does-it-differ-from-strategy)
- [Q16: Explain the Prototype pattern. How do you implement clone() correctly in C++ (including a prototype registry)?](#q16-explain-the-prototype-pattern-how-do-you-implement-clone-correctly-in-c-including-a-prototype-registry)
- [Q17: Explain the Iterator pattern and how C++ STL iterators embody it. Write a custom iterator for a linked list.](#q17-explain-the-iterator-pattern-and-how-c-stl-iterators-embody-it-write-a-custom-iterator-for-a-linked-list)
- [Q18: Explain the Composite pattern with a C++ file-system example.](#q18-explain-the-composite-pattern-with-a-c-file-system-example)
- [Q19: What are Dependency Injection (DI) and Inversion of Control (IoC)? Show constructor injection and explain how it improves testability.](#q19-what-are-dependency-injection-di-and-inversion-of-control-ioc-show-constructor-injection-and-explain-how-it-improves-testability)
- [Q20: What is CRTP (Curiously Recurring Template Pattern)? Explain static polymorphism and mixins with C++ code.](#q20-what-is-crtp-curiously-recurring-template-pattern-explain-static-polymorphism-and-mixins-with-c-code)
- [Q21: What is the PIMPL idiom? Why use it and how do you implement it correctly with unique_ptr?](#q21-what-is-the-pimpl-idiom-why-use-it-and-how-do-you-implement-it-correctly-with-unique_ptr)
- [Q22: Explain Chain of Responsibility with a C++ example (approval chain / middleware).](#q22-explain-chain-of-responsibility-with-a-c-example-approval-chain--middleware)
- [Q23: Explain the Visitor pattern and double dispatch. Show the classic C++ version and the modern std::variant + std::visit version.](#q23-explain-the-visitor-pattern-and-double-dispatch-show-the-classic-c-version-and-the-modern-stdvariant--stdvisit-version)
- [Q24: Scenario cheat-sheet — "Which pattern would you use for …?" (rapid-fire pattern selection)](#q24-scenario-cheat-sheet--which-pattern-would-you-use-for--rapid-fire-pattern-selection)
- [Q25: LLD — Design a thread-safe Logging Framework in C++ using design patterns.](#q25-lld--design-a-thread-safe-logging-framework-in-c-using-design-patterns)

**🟨 Part 3 — Q26–50**

- [Q26: Explain the Memento pattern. How does it differ from Command-based undo? Show C++ code.](#q26-explain-the-memento-pattern-how-does-it-differ-from-command-based-undo-show-c-code)
- [Q27: Explain the Flyweight pattern. Show a C++ example that reduces memory usage.](#q27-explain-the-flyweight-pattern-show-a-c-example-that-reduces-memory-usage)
- [Q28: Explain the Bridge pattern. How does it differ from Adapter and Strategy? Show C++ code.](#q28-explain-the-bridge-pattern-how-does-it-differ-from-adapter-and-strategy-show-c-code)
- [Q29: Explain the Object Pool pattern. Implement a thread-safe pool in C++ using RAII.](#q29-explain-the-object-pool-pattern-implement-a-thread-safe-pool-in-c-using-raii)
- [Q30: What is type erasure in C++? Implement a small Drawable type-erased wrapper (Concept/Model idiom) and compare with inheritance.](#q30-what-is-type-erasure-in-c-implement-a-small-drawable-type-erased-wrapper-conceptmodel-idiom-and-compare-with-inheritance)
- [Q31: What is Policy-Based Design? Show how templates implement Strategy at compile time.](#q31-what-is-policy-based-design-show-how-templates-implement-strategy-at-compile-time)
- [Q32: Explain the Null Object pattern. How does it remove nullptr checks?](#q32-explain-the-null-object-pattern-how-does-it-remove-nullptr-checks)
- [Q33: Explain the Interpreter pattern. Build a small expression evaluator in C++.](#q33-explain-the-interpreter-pattern-build-a-small-expression-evaluator-in-c)
- [Q34: How do you build a self-registering (registry-based) factory in C++ so new types can be added without editing the factory?](#q34-how-do-you-build-a-self-registering-registry-based-factory-in-c-so-new-types-can-be-added-without-editing-the-factory)
- [Q35: Strategy vs State vs Command vs Template Method (and Bridge) — how do you differentiate patterns with similar class diagrams?](#q35-strategy-vs-state-vs-command-vs-template-method-and-bridge--how-do-you-differentiate-patterns-with-similar-class-diagrams)
- [Q36: Implement the Producer–Consumer pattern in C++ with a bounded blocking queue.](#q36-implement-the-producerconsumer-pattern-in-c-with-a-bounded-blocking-queue)
- [Q37: Implement a Thread Pool in C++ (Worker/Thread-Pool pattern). How does submit return a std::future?](#q37-implement-a-thread-pool-in-c-workerthread-pool-pattern-how-does-submit-return-a-stdfuture)
- [Q38: Explain the Reactor pattern (event loop) and sketch a minimal C++ implementation.](#q38-explain-the-reactor-pattern-event-loop-and-sketch-a-minimal-c-implementation)
- [Q39: What are common anti-patterns and design smells? How do you refactor them?](#q39-what-are-common-anti-patterns-and-design-smells-how-do-you-refactor-them)
- [Q40: LLD — Design a Vending Machine in C++ (State pattern).](#q40-lld--design-a-vending-machine-in-c-state-pattern)
- [Q41: LLD — Design an Elevator System in C++ (scheduling Strategy + per-elevator state).](#q41-lld--design-an-elevator-system-in-c-scheduling-strategy--per-elevator-state)
- [Q42: LLD — Design a Parking Lot in C++.](#q42-lld--design-a-parking-lot-in-c)
- [Q43: LLD — Design a Notification System (Email/SMS/Push) in C++.](#q43-lld--design-a-notification-system-emailsmspush-in-c)
- [Q44: LLD — Design an LRU Cache with a pluggable eviction policy in C++ (O(1) operations).](#q44-lld--design-an-lru-cache-with-a-pluggable-eviction-policy-in-c-o1-operations)
- [Q45: LLD — Design a Rate Limiter in C++ (Token Bucket vs Sliding Window) using Strategy.](#q45-lld--design-a-rate-limiter-in-c-token-bucket-vs-sliding-window-using-strategy)
- [Q46: LLD — Design Tic-Tac-Toe (extendable to N×N) in C++ with O(1) win detection.](#q46-lld--design-tic-tac-toe-extendable-to-nn-in-c-with-o1-win-detection)
- [Q47: How do you design a plugin architecture in C++ (interface + factory + dynamic loading)?](#q47-how-do-you-design-a-plugin-architecture-in-c-interface--factory--dynamic-loading)
- [Q48: Why "favor composition over inheritance"? Show an example and discuss when inheritance is still right.](#q48-why-favor-composition-over-inheritance-show-an-example-and-discuss-when-inheritance-is-still-right)
- [Q49: Explain MVC, MVP and MVVM. Show a tiny MVC in C++ with Observer.](#q49-explain-mvc-mvp-and-mvvm-show-a-tiny-mvc-in-c-with-observer)
- [Q50: Explain UML class-diagram relationships (association, aggregation, composition, dependency, inheritance, realization) and map each to C++ code.](#q50-explain-uml-class-diagram-relationships-association-aggregation-composition-dependency-inheritance-realization-and-map-each-to-c-code)

**🟪 Part 4 — Q51–100**

- [Q51: Mediator vs Observer — what is the difference? Implement a chat room (Mediator) in C++.](#q51-mediator-vs-observer--what-is-the-difference-implement-a-chat-room-mediator-in-c)
- [Q52: Explain the Repository and Unit of Work patterns. Show a C++ repository interface with an in-memory implementation.](#q52-explain-the-repository-and-unit-of-work-patterns-show-a-c-repository-interface-with-an-in-memory-implementation)
- [Q53: Dependency Injection vs Service Locator — which is better and why?](#q53-dependency-injection-vs-service-locator--which-is-better-and-why)
- [Q54: Explain the Specification pattern. Build composable business rules in C++.](#q54-explain-the-specification-pattern-build-composable-business-rules-in-c)
- [Q55: What is the Fluent Interface / Named Parameter idiom in C++? When is it useful?](#q55-what-is-the-fluent-interface--named-parameter-idiom-in-c-when-is-it-useful)
- [Q56: What is tag dispatching and if constexpr? When do you use them instead of virtual functions?](#q56-what-is-tag-dispatching-and-if-constexpr-when-do-you-use-them-instead-of-virtual-functions)
- [Q57: What is SFINAE and how do C++20 Concepts replace it?](#q57-what-is-sfinae-and-how-do-c20-concepts-replace-it)
- [Q58: What are Expression Templates? Show how they eliminate temporaries in vector math.](#q58-what-are-expression-templates-show-how-they-eliminate-temporaries-in-vector-math)
- [Q59: What is a Scope Guard (ScopeExit) and why is it useful? Implement it.](#q59-what-is-a-scope-guard-scopeexit-and-why-is-it-useful-implement-it)
- [Q60: Explain the copy-and-swap idiom. Why does it give strong exception safety?](#q60-explain-the-copy-and-swap-idiom-why-does-it-give-strong-exception-safety)
- [Q61: Explain the Rule of Zero, Three and Five.](#q61-explain-the-rule-of-zero-three-and-five)
- [Q62: Why must polymorphic base classes have virtual destructors? Explain object slicing and how it affects pattern implementations.](#q62-why-must-polymorphic-base-classes-have-virtual-destructors-explain-object-slicing-and-how-it-affects-pattern-implementations)
- [Q63: Explain the erase–remove idiom and other classic C++ STL idioms (swap trick, reserve, emplace).](#q63-explain-the-eraseremove-idiom-and-other-classic-c-stl-idioms-swap-trick-reserve-emplace)
- [Q64: Singleton variants — Monostate, Multiton, and how does a Singleton differ from a static class?](#q64-singleton-variants--monostate-multiton-and-how-does-a-singleton-differ-from-a-static-class)
- [Q65: What is the Double-Checked Locking problem? Show a correct C++11 implementation and explain why Meyers Singleton is simpler.](#q65-what-is-the-double-checked-locking-problem-show-a-correct-c11-implementation-and-explain-why-meyers-singleton-is-simpler)
- [Q66: What is Thread-Specific Storage (thread_local) and when would you use it as a pattern?](#q66-what-is-thread-specific-storage-thread_local-and-when-would-you-use-it-as-a-pattern)
- [Q67: Explain the Monitor Object and Readers–Writer Lock patterns with C++ code (shared_mutex).](#q67-explain-the-monitor-object-and-readerswriter-lock-patterns-with-c-code-shared_mutex)
- [Q68: Explain the Future/Promise pattern in C++ (std::async, std::promise, std::packaged_task).](#q68-explain-the-futurepromise-pattern-in-c-stdasync-stdpromise-stdpackaged_task)
- [Q69: Explain the Active Object pattern and implement it in C++.](#q69-explain-the-active-object-pattern-and-implement-it-in-c)
- [Q70: Explain Immutable Objects and Copy-on-Write (COW). When are they useful in concurrent designs?](#q70-explain-immutable-objects-and-copy-on-write-cow-when-are-they-useful-in-concurrent-designs)
- [Q71: Explain the Pipes-and-Filters pattern with a C++ pipeline.](#q71-explain-the-pipes-and-filters-pattern-with-a-c-pipeline)
- [Q72: Explain Event Sourcing and CQRS. Show a tiny event-sourced aggregate in C++.](#q72-explain-event-sourcing-and-cqrs-show-a-tiny-event-sourced-aggregate-in-c)
- [Q73: Implement the Circuit Breaker pattern in C++. Explain its states.](#q73-implement-the-circuit-breaker-pattern-in-c-explain-its-states)
- [Q74: Implement Retry with exponential backoff and jitter in C++. When should you NOT retry?](#q74-implement-retry-with-exponential-backoff-and-jitter-in-c-when-should-you-not-retry)
- [Q75: Explain the Saga pattern (orchestration vs choreography) with compensating transactions in C++.](#q75-explain-the-saga-pattern-orchestration-vs-choreography-with-compensating-transactions-in-c)
- [Q76: Explain API Gateway, Backend-for-Frontend (BFF) and Sidecar patterns.](#q76-explain-api-gateway-backend-for-frontend-bff-and-sidecar-patterns)
- [Q77: What are the Strangler Fig and Anti-Corruption Layer patterns for legacy migration?](#q77-what-are-the-strangler-fig-and-anti-corruption-layer-patterns-for-legacy-migration)
- [Q78: Explain caching patterns (cache-aside, read-through, write-through, write-back, write-around). Show cache-aside in C++.](#q78-explain-caching-patterns-cache-aside-read-through-write-through-write-back-write-around-show-cache-aside-in-c)
- [Q79: Show how load-balancing algorithms are implemented as Strategy (round-robin, least-connections) in C++.](#q79-show-how-load-balancing-algorithms-are-implemented-as-strategy-round-robin-least-connections-in-c)
- [Q80: What are the Transactional Outbox pattern and Idempotency keys? Why are they needed for reliable messaging?](#q80-what-are-the-transactional-outbox-pattern-and-idempotency-keys-why-are-they-needed-for-reliable-messaging)
- [Q81: Explain DRY, KISS, YAGNI and the Law of Demeter with C++ examples.](#q81-explain-dry-kiss-yagni-and-the-law-of-demeter-with-c-examples)
- [Q82: What are the GRASP principles?](#q82-what-are-the-grasp-principles)
- [Q83: Explain coupling and cohesion. How do patterns and C++ features reduce coupling?](#q83-explain-coupling-and-cohesion-how-do-patterns-and-c-features-reduce-coupling)
- [Q84: What is the Hollywood Principle ("Don't call us, we'll call you")? Which patterns embody it?](#q84-what-is-the-hollywood-principle-dont-call-us-well-call-you-which-patterns-embody-it)
- [Q85: How do you define "interfaces" in C++ (abstract classes, NVI, concepts)? When to use each?](#q85-how-do-you-define-interfaces-in-c-abstract-classes-nvi-concepts-when-to-use-each)
- [Q86: What is double dispatch / multiple dispatch? How can C++ emulate it beyond Visitor?](#q86-what-is-double-dispatch--multiple-dispatch-how-can-c-emulate-it-beyond-visitor)
- [Q87: Explain lazy initialization and memoization patterns in C++.](#q87-explain-lazy-initialization-and-memoization-patterns-in-c)
- [Q88: Creational patterns — how do you choose between Factory Method, Abstract Factory, Builder, Prototype and Singleton?](#q88-creational-patterns--how-do-you-choose-between-factory-method-abstract-factory-builder-prototype-and-singleton)
- [Q89: Pub/Sub vs Observer — implement a typed Event Bus in C++.](#q89-pubsub-vs-observer--implement-a-typed-event-bus-in-c)
- [Q90: How do you break circular dependencies between classes/headers in C++?](#q90-how-do-you-break-circular-dependencies-between-classesheaders-in-c)
- [Q91: How do design patterns improve testability? Show mocking with a hand-written test double.](#q91-how-do-design-patterns-improve-testability-show-mocking-with-a-hand-written-test-double)
- [Q92: What is the runtime cost of design patterns in C++? (virtual calls, std::function, shared_ptr, heap) How do you mitigate it?](#q92-what-is-the-runtime-cost-of-design-patterns-in-c-virtual-calls-stdfunction-shared_ptr-heap-how-do-you-mitigate-it)
- [Q93: Exception safety in design patterns — explain the guarantees, why two-phase initialization is an anti-pattern, and constructor failure handling.](#q93-exception-safety-in-design-patterns--explain-the-guarantees-why-two-phase-initialization-is-an-anti-pattern-and-constructor-failure-handling)
- [Q94: Build a generic, variadic factory with perfect forwarding in C++.](#q94-build-a-generic-variadic-factory-with-perfect-forwarding-in-c)
- [Q95: Design a priority task scheduler using the Command pattern in C++.](#q95-design-a-priority-task-scheduler-using-the-command-pattern-in-c)
- [Q96: Implement a finite state machine with std::variant and std::visit (type-safe State pattern).](#q96-implement-a-finite-state-machine-with-stdvariant-and-stdvisit-type-safe-state-pattern)
- [Q97: What is the Entity–Component–System (ECS) pattern and why is it used in games instead of deep inheritance?](#q97-what-is-the-entitycomponentsystem-ecs-pattern-and-why-is-it-used-in-games-instead-of-deep-inheritance)
- [Q98: Compare all forms of polymorphism in C++ — virtual functions, CRTP, templates/concepts, std::variant, type erasure, function pointers/std::function — and when to use each.](#q98-compare-all-forms-of-polymorphism-in-c--virtual-functions-crtp-templatesconcepts-stdvariant-type-erasure-function-pointersstdfunction--and-when-to-use-each)
- [Q99: Rapid-fire revision — one-line definitions of all 23 GoF patterns with a C++ hook.](#q99-rapid-fire-revision--one-line-definitions-of-all-23-gof-patterns-with-a-c-hook)
- [Q100: How should you approach and present a Low-Level Design / design-pattern interview round? (Framework, checklist, common mistakes)](#q100-how-should-you-approach-and-present-a-low-level-design--design-pattern-interview-round-framework-checklist-common-mistakes)

---

# 🟥 PART 1 — TOP 10 (Most Important)

---

### Q1: What are design patterns? Why do we use them, how are they classified, and when should you NOT use them?

**Polished answer:**

A **design pattern** is a *named, reusable solution template* to a recurring design problem in a given context. It is **not** finished code you copy-paste; it is a description of **roles, responsibilities and collaborations** between classes/objects that you adapt to your problem. The canonical catalogue is the **Gang of Four (GoF)** book — **23 patterns in 3 categories**:

| Category | Core question it answers | GoF patterns |
|---|---|---|
| 🟦 **Creational** (5) | *How are objects created?* | Singleton, Factory Method, Abstract Factory, Builder, Prototype |
| 🟩 **Structural** (7) | *How are classes/objects composed into larger structures?* | Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy |
| 🟨 **Behavioral** (11) | *How do objects communicate and share responsibility?* | Chain of Responsibility, Command, Interpreter, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor |

**Why use them**

1. **Shared vocabulary** — saying "use a Decorator here" replaces a paragraph of explanation.
2. **Proven trade-offs** — decades of experience about coupling, extensibility and testability.
3. **Design for change** — most patterns exist to satisfy the Open/Closed Principle (extend behaviour without editing existing code).
4. **Faster code reviews and onboarding** — intent is visible from the structure.

**Three levels (do not confuse them in interviews)**

| Level | Example | Scope |
|---|---|---|
| **Idiom** (language-specific) | RAII, copy-and-swap, PIMPL, erase–remove | One language (C++) |
| **Design pattern** | Observer, Strategy | Class/object collaboration |
| **Architectural pattern** | MVC, microservices, event sourcing | Whole system |

**The C++ twist (very important to say in an interview):** Some GoF patterns become *lighter* in modern C++:

- Lambdas + `std::function` → Strategy / Command / Observer without class hierarchies.
- Templates → *static polymorphism* (CRTP), policy-based design.
- `std::variant` + `std::visit` → Visitor without `accept()` boilerplate.
- RAII + smart pointers → deterministic resource and ownership management.

**Patterns already hiding inside the STL**

| STL feature | Pattern |
|---|---|
| `std::stack`, `std::queue`, `std::priority_queue` | **Adapter** (container adapters) |
| `begin()/end()`, iterators | **Iterator** |
| `std::sort(first, last, comp)` | **Strategy** (comparator) |
| `std::function`, `std::any` | **Type erasure** (Bridge-like) |
| `std::unique_ptr<T, Deleter>` | **Policy-based design** |
| `std::allocator` | **Abstract Factory / Policy** |
| `std::make_unique`, `std::make_shared` | **Factory** |

> 🟨 **When NOT to use patterns:** (1) the flexibility is hypothetical (**YAGNI**); (2) a plain function or lambda solves it; (3) the indirection (virtual calls, heap allocations, extra classes) costs more than it saves; (4) you are forcing a pattern because it "looks professional" — this is **over-engineering** and an anti-pattern itself.

> 🟦 **Interview tip:** Answer any pattern question in this order: **Problem → Pattern → Roles (UML in words) → C++ code → Trade-offs → Real-world usage.**

**TL;DR:** Design patterns are named, battle-tested solution templates (23 GoF: 5 creational, 7 structural, 11 behavioral) that give a shared vocabulary and make code easier to change. Use them to solve *real* flexibility problems, not to decorate simple code.

**Key mappings:**
- `Creational` → *object creation* → Singleton, Factory, Abstract Factory, Builder, Prototype
- `Structural` → *composition* → Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy
- `Behavioral` → *interaction* → Strategy, Observer, Command, State, Visitor, etc.
- `Idiom` → C++ only → RAII, PIMPL, CRTP, copy-and-swap
- `Over-engineering` → violates → YAGNI / KISS

---

### Q2: Explain the SOLID principles with C++ examples. How do they relate to design patterns?

**Polished answer:**

**SOLID** is a set of five guidelines for building maintainable object-oriented systems. Most design patterns are *recipes for satisfying them*.

| Letter | Principle | Meaning | Patterns that enforce it |
|---|---|---|---|
| **S** | Single Responsibility | A class has **one reason to change** | Facade, Strategy, Command |
| **O** | Open/Closed | **Open for extension, closed for modification** | Strategy, Decorator, Visitor, Factory |
| **L** | Liskov Substitution | A derived type must be usable wherever the base is expected **without breaking correctness** | Template Method, Composite |
| **I** | Interface Segregation | Prefer **many small interfaces** over one fat one | Adapter, Role interfaces |
| **D** | Dependency Inversion | Depend on **abstractions**, not concretions; high-level modules must not depend on low-level ones | Factory, DI, Strategy, Observer |

**S — Single Responsibility**

```cpp
// BAD: Report both models data AND knows how to persist it (2 reasons to change)
// GOOD: split responsibilities
class Report {
public:
    std::string body() const { return "Sales: 42"; }
};
class ReportSaver {                               // changes only if storage changes
public:
    void save(const Report& r, const std::string& path) const {
        std::ofstream(path) << r.body();
    }
};
```

**L — Liskov Substitution (classic trap: Square is-not-a Rectangle)**

```cpp
// VIOLATION: client code that assumes width and height are independent breaks.
struct Rectangle {
    virtual ~Rectangle() = default;
    virtual void setWidth(int w)  { w_ = w; }
    virtual void setHeight(int h) { h_ = h; }
    int area() const { return w_ * h_; }
protected: int w_ = 0, h_ = 0;
};
struct Square : Rectangle {                        // forces w_ == h_
    void setWidth(int w)  override { w_ = h_ = w; }
    void setHeight(int h) override { w_ = h_ = h; }
};
void resize(Rectangle& r) { r.setWidth(5); r.setHeight(4); /* expects area 20, Square gives 16 */ }

// FIX: don't model it as inheritance of mutable shapes. Use a common Shape { virtual double area() const; }
// with immutable Rectangle and Square implementations.
```

**I — Interface Segregation**

```cpp
// BAD: struct IMachine { virtual void print()=0; virtual void scan()=0; virtual void fax()=0; };
// A basic printer is forced to implement scan() and fax().
struct IPrinter { virtual ~IPrinter() = default; virtual void print() = 0; };
struct IScanner { virtual ~IScanner() = default; virtual void scan()  = 0; };
struct OfficePrinter : IPrinter { void print() override { /*...*/ } };
struct AllInOne : IPrinter, IScanner { void print() override {} void scan() override {} };
```

**O + D — Open/Closed and Dependency Inversion (complete, compilable)**

```cpp
#include <iostream>
#include <memory>
#include <string>
#include <vector>

// ---------- Open/Closed: add new shapes WITHOUT editing totalArea() ----------
struct Shape { virtual ~Shape() = default; virtual double area() const = 0; };
struct Circle : Shape {
    double r;
    explicit Circle(double r) : r(r) {}
    double area() const override { return 3.14159265 * r * r; }
};
struct Rect : Shape {
    double w, h;
    Rect(double w, double h) : w(w), h(h) {}
    double area() const override { return w * h; }
};
double totalArea(const std::vector<std::unique_ptr<Shape>>& shapes) {
    double sum = 0;
    for (const auto& s : shapes) sum += s->area();
    return sum;
}

// ---------- Dependency Inversion: high-level OrderService depends on an abstraction ----------
struct IMessageSender {
    virtual ~IMessageSender() = default;
    virtual void send(const std::string& to, const std::string& msg) = 0;
};
struct EmailSender : IMessageSender {
    void send(const std::string& to, const std::string& msg) override {
        std::cout << "email to " << to << ": " << msg << '\n';
    }
};
class OrderService {
    IMessageSender& sender_;                       // injected abstraction
public:
    explicit OrderService(IMessageSender& s) : sender_(s) {}
    void placeOrder(const std::string& user) { sender_.send(user, "Order placed"); }
};

int main() {
    std::vector<std::unique_ptr<Shape>> v;
    v.push_back(std::make_unique<Circle>(1.0));
    v.push_back(std::make_unique<Rect>(2.0, 3.0));
    std::cout << "Total area = " << totalArea(v) << '\n';

    EmailSender email;
    OrderService svc(email);                       // swap in SmsSender / FakeSender in tests
    svc.placeOrder("alice@example.com");
}
```

> 🟦 **Interview tip:** When asked "which SOLID principle is most important?", say **DIP + OCP**: they drive most patterns and make code testable (mock the abstraction).

**TL;DR:** SOLID = SRP (one reason to change), OCP (extend, don't edit), LSP (subtypes behave like their base), ISP (small interfaces), DIP (depend on abstractions). Patterns such as Strategy, Decorator, Factory and DI are concrete ways to achieve them.

**Key mappings:**
- `SRP` → split classes → Facade, Command
- `OCP` → add via new class → Strategy, Decorator, Visitor
- `LSP` → correct inheritance → Template Method, Composite
- `ISP` → role interfaces → `IPrinter` + `IScanner`
- `DIP` → inject abstractions → Dependency Injection, Factory

---

### Q3: Implement a thread-safe Singleton in C++. Compare approaches, and explain the pitfalls and alternatives.

**Polished answer:**

**Intent:** Guarantee **exactly one instance** of a class and provide a global access point.

**Approaches (best to worst in modern C++)**

| # | Approach | Thread-safe? | Verdict |
|---|---|---|---|
| 1 | **Meyers Singleton** (function-local `static`) | ✅ Yes since C++11 ("magic statics") | 🟩 **Preferred** — 3 lines, lazy, no manual locking |
| 2 | `std::call_once` + `std::once_flag` | ✅ Yes | 🟩 Good when construction needs arguments or explicit control |
| 3 | Double-Checked Locking (DCLP) with `std::atomic` | ✅ only if done *exactly* right | 🟨 Error-prone; avoid (see Q65) |
| 4 | Eager static member | ✅ (initialised before `main`) | 🟨 Static initialization order fiasco across translation units |
| 5 | "Leaky" singleton (`static T& t = *new T;`) | ✅ | 🟦 Avoids destruction-order problems; leak is intentional |

```cpp
#include <iostream>
#include <memory>
#include <mutex>
#include <string>

// ===== 1) Meyers Singleton (preferred) =====
class Config {
public:
    static Config& instance() {
        static Config inst;                 // initialized exactly once, thread-safe (C++11)
        return inst;
    }
    Config(const Config&)            = delete;   // no copies
    Config& operator=(const Config&) = delete;
    Config(Config&&)                 = delete;   // no moves
    Config& operator=(Config&&)      = delete;

    void set(const std::string& v) { value_ = v; }   // mutable state needs its OWN synchronization
    const std::string& get() const { return value_; }
private:
    Config() { std::cout << "Config constructed\n"; }
    std::string value_;
};

// ===== 2) call_once variant (construction with arguments) =====
class Registry {
public:
    static Registry& instance(const std::string& name = "default") {
        std::call_once(flag_, [&] { inst_.reset(new Registry(name)); });
        return *inst_;
    }
    const std::string& name() const { return name_; }
private:
    explicit Registry(std::string n) : name_(std::move(n)) {}
    static std::once_flag flag_;
    static std::unique_ptr<Registry> inst_;
    std::string name_;
};
std::once_flag Registry::flag_;
std::unique_ptr<Registry> Registry::inst_;

int main() {
    Config::instance().set("prod");
    std::cout << Config::instance().get() << '\n';
    std::cout << Registry::instance("main-registry").name() << '\n';
}
```

**Pitfalls interviewers love**

- 🟨 **Hidden global state** → tight coupling, hard to unit-test (cannot inject a mock).
- 🟨 **Static initialization order fiasco** — singleton used by another global's constructor in a different `.cpp`.
- 🟨 **Destruction order** — singleton destroyed before objects that still use it in their destructors.
- 🟨 **Thread-safe construction ≠ thread-safe usage** — the data inside still needs a mutex.
- 🟨 **Per-process only** — one instance per process, not per machine (shared libraries can even duplicate it).
- 🟨 Not copyable/movable: delete all four special members.

**Better alternative:** create the object once in `main()` (the *composition root*) and **pass it by reference / interface** (Dependency Injection, Q19). Keep Singleton only for truly process-wide resources (logger, hardware access).

**TL;DR:** Use a function-local `static` (Meyers Singleton) — C++11 guarantees thread-safe initialization. Delete copy/move, protect mutable state with a mutex, and prefer Dependency Injection over global access for testability.

**Key mappings:**
- `Meyers Singleton` → function-local `static`
- `Thread-safe init` → C++11 magic statics / `std::call_once`
- `Testability` → replace with DI + interface
- `Static init order fiasco` → lazy function-local static
- `Delete` → copy ctor, copy assign, move ctor, move assign

---

### Q4: Explain Factory Method vs Abstract Factory (and the Simple Factory). Show C++ code and say when to use each.

**Polished answer:**

| Pattern | What it is | Use when |
|---|---|---|
| **Simple Factory** (not GoF) | One function/class with `if/switch` that returns a product | Few product types, no extension needed |
| **Factory Method** | A **virtual method** in a base class that *subclasses override* to decide which product to create | A class cannot anticipate which objects it must create; let subclasses decide |
| **Abstract Factory** | An interface for creating **families of related objects** without naming concrete classes | Products must be consistent together (e.g., Windows widgets vs Mac widgets) |

**Key distinction:** *Factory Method* = **inheritance** (one product, subclass chooses). *Abstract Factory* = **composition** (a factory object that produces several related products).

```cpp
#include <iostream>
#include <memory>
#include <stdexcept>
#include <string>

// ================= Simple Factory (for reference) =================
struct Animal { virtual ~Animal() = default; virtual void speak() const = 0; };
struct Dog : Animal { void speak() const override { std::cout << "Woof\n"; } };
struct Cat : Animal { void speak() const override { std::cout << "Meow\n"; } };
std::unique_ptr<Animal> makeAnimal(const std::string& kind) {
    if (kind == "dog") return std::make_unique<Dog>();
    if (kind == "cat") return std::make_unique<Cat>();
    throw std::invalid_argument("unknown animal: " + kind);
}

// ================= Factory Method =================
struct Transport { virtual ~Transport() = default; virtual void deliver() const = 0; };
struct Truck : Transport { void deliver() const override { std::cout << "Deliver by land\n"; } };
struct Ship  : Transport { void deliver() const override { std::cout << "Deliver by sea\n"; } };

class Logistics {                                   // Creator
public:
    virtual ~Logistics() = default;
    void planDelivery() const {                     // business logic uses ONLY the interface
        auto t = createTransport();                 // <-- the factory method
        t->deliver();
    }
protected:
    virtual std::unique_ptr<Transport> createTransport() const = 0;
};
class RoadLogistics : public Logistics {
protected:
    std::unique_ptr<Transport> createTransport() const override { return std::make_unique<Truck>(); }
};
class SeaLogistics : public Logistics {
protected:
    std::unique_ptr<Transport> createTransport() const override { return std::make_unique<Ship>(); }
};

// ================= Abstract Factory (families) =================
struct Button   { virtual ~Button()   = default; virtual void paint() const = 0; };
struct Checkbox { virtual ~Checkbox() = default; virtual void paint() const = 0; };

struct WinButton   : Button   { void paint() const override { std::cout << "[Win button]\n"; } };
struct WinCheckbox : Checkbox { void paint() const override { std::cout << "[Win checkbox]\n"; } };
struct MacButton   : Button   { void paint() const override { std::cout << "(Mac button)\n"; } };
struct MacCheckbox : Checkbox { void paint() const override { std::cout << "(Mac checkbox)\n"; } };

struct GuiFactory {
    virtual ~GuiFactory() = default;
    virtual std::unique_ptr<Button>   makeButton()   const = 0;
    virtual std::unique_ptr<Checkbox> makeCheckbox() const = 0;
};
struct WinFactory : GuiFactory {
    std::unique_ptr<Button>   makeButton()   const override { return std::make_unique<WinButton>(); }
    std::unique_ptr<Checkbox> makeCheckbox() const override { return std::make_unique<WinCheckbox>(); }
};
struct MacFactory : GuiFactory {
    std::unique_ptr<Button>   makeButton()   const override { return std::make_unique<MacButton>(); }
    std::unique_ptr<Checkbox> makeCheckbox() const override { return std::make_unique<MacCheckbox>(); }
};
void renderUI(const GuiFactory& f) {                 // client never names a concrete class
    f.makeButton()->paint();
    f.makeCheckbox()->paint();
}

int main() {
    makeAnimal("dog")->speak();
    RoadLogistics().planDelivery();
    SeaLogistics().planDelivery();
    renderUI(WinFactory{});
    renderUI(MacFactory{});
}
```

> 🟩 **Advantages:** decouples client from concrete classes (DIP), centralizes creation, makes adding new products easy (OCP).
> 🟨 **Drawbacks:** more classes; adding a *new product kind* to an Abstract Factory forces changes in every concrete factory.
> 🟦 **Return `std::unique_ptr`** from factories: it expresses ownership transfer and converts to `shared_ptr` if needed. A self-registering generic factory is in Q34 and Q94.

**TL;DR:** Simple Factory = one `switch`. Factory Method = subclass decides *which one* product to create. Abstract Factory = an object that creates a *family* of compatible products. Return `unique_ptr` and keep clients dependent only on interfaces.

**Key mappings:**
- `Factory Method` → virtual `createX()` → inheritance
- `Abstract Factory` → family of products → composition
- `Return type` → `std::unique_ptr<Base>`
- `Cross-platform UI`, `DB drivers`, `serializers` → classic uses
- `Creator` + `Product` → roles in Factory Method

---

### Q5: Explain the Observer pattern. Implement it in C++ safely (lifetimes, re-entrancy) and discuss thread-safety.

**Polished answer:**

**Intent:** Define a **one-to-many dependency** so that when one object (the *Subject* / *Publisher*) changes state, all its dependents (*Observers* / *Subscribers*) are notified automatically.

**Roles:** `Subject` (keeps list of observers, `attach/detach/notify`), `Observer` (interface with `update()`), `ConcreteSubject`, `ConcreteObserver`.

**Design decisions**

| Decision | Options |
|---|---|
| Push vs Pull | Push sends the data in `update(value)`; pull lets the observer query the subject |
| Ownership | Subject must **not own** observers → store `weak_ptr` (or raw pointer + explicit `detach` in the observer's destructor) |
| Notification safety | **Copy the list before iterating** so observers may attach/detach during a callback |
| Threading | Lock to read/modify the list, **copy under lock, call callbacks outside the lock** (avoid deadlocks) |

```cpp
#include <algorithm>
#include <iostream>
#include <memory>
#include <string>
#include <vector>

class IObserver {
public:
    virtual ~IObserver() = default;
    virtual void update(const std::string& topic, double value) = 0;
};

class Subject {
    std::vector<std::weak_ptr<IObserver>> observers_;     // non-owning: no dangling pointers
public:
    void attach(const std::shared_ptr<IObserver>& o) { observers_.push_back(o); }

    void notify(const std::string& topic, double value) {
        // 1) prune dead observers   2) iterate a snapshot (callbacks may attach/detach)
        observers_.erase(std::remove_if(observers_.begin(), observers_.end(),
                         [](const std::weak_ptr<IObserver>& w) { return w.expired(); }),
                         observers_.end());
        auto snapshot = observers_;
        for (auto& w : snapshot)
            if (auto sp = w.lock()) sp->update(topic, value);
    }
};

class PriceDisplay : public IObserver {
public:
    void update(const std::string& t, double v) override { std::cout << "[Display] " << t << " = " << v << '\n'; }
};
class AlertBot : public IObserver {
    double limit_;
public:
    explicit AlertBot(double limit) : limit_(limit) {}
    void update(const std::string& t, double v) override {
        if (v > limit_) std::cout << "[ALERT] " << t << " crossed " << limit_ << '\n';
    }
};

int main() {
    Subject stock;
    auto display = std::make_shared<PriceDisplay>();
    stock.attach(display);
    {
        auto bot = std::make_shared<AlertBot>(100.0);
        stock.attach(bot);
        stock.notify("ACME", 105.5);          // both get it
    }                                          // bot destroyed -> automatically ignored
    stock.notify("ACME", 99.0);               // only display
}
```

**Lightweight modern variant (`std::function` + subscription token):**

```cpp
#include <functional>
#include <map>

class Signal {
    std::map<int, std::function<void(int)>> slots_;
    int next_ = 0;
public:
    int connect(std::function<void(int)> f) { slots_[next_] = std::move(f); return next_++; }
    void disconnect(int id) { slots_.erase(id); }
    void emit(int v) { auto copy = slots_; for (auto& [id, f] : copy) f(v); }
};
// Signal s; int id = s.connect([](int x){ std::cout << x; }); s.emit(7); s.disconnect(id);
```

> 🟨 **Pitfalls:** *lapsed listener* (forgot to detach → memory leak/dangling call), notification storms, re-entrancy (observer modifies subject), unspecified notification order, exceptions thrown by one observer stopping the others.
> 🟦 **Real-world:** GUI event listeners, MVC, stock tickers, Qt signals/slots, `boost::signals2`. See Q51 (Mediator vs Observer) and Q89 (Pub/Sub / Event Bus).

**TL;DR:** Observer = one-to-many notification. Store observers as `weak_ptr` (or detach in destructors), iterate a *snapshot* when notifying, and never invoke callbacks while holding the lock.

**Key mappings:**
- `Subject` → publisher → `attach / detach / notify`
- `Observer` → subscriber → `update()`
- `Lifetime safety` → `std::weak_ptr`
- `Callback style` → `std::function` / signals-slots
- `Thread safety` → copy list under lock, call outside lock

---

### Q6: Explain the Strategy pattern. Show three ways to implement it in C++ (virtual, `std::function`, templates).

**Polished answer:**

**Intent:** Define a **family of interchangeable algorithms**, encapsulate each one, and make them swappable at runtime (or compile time) **without changing the client**.

**Problem solved:** replaces large `if/else` or `switch` blocks that choose an algorithm (sorting, pricing, compression, payment, routing).

| Implementation | Binding | Cost | Best for |
|---|---|---|---|
| **1. Classic (virtual interface)** | Runtime | virtual call + heap object | Stateful strategies, many methods |
| **2. `std::function` / lambda** | Runtime | type-erased call (possible heap alloc) | Single-method strategies, quick callbacks |
| **3. Template parameter (policy)** | Compile time | Zero overhead (inlined) | Performance-critical, strategy known at compile time |

```cpp
#include <algorithm>
#include <functional>
#include <iostream>
#include <memory>
#include <vector>

// ---------- 1) Classic Strategy ----------
struct PaymentStrategy {
    virtual ~PaymentStrategy() = default;
    virtual void pay(double amount) const = 0;
};
struct CardPayment : PaymentStrategy {
    void pay(double a) const override { std::cout << "Paid " << a << " by card\n"; }
};
struct UpiPayment : PaymentStrategy {
    void pay(double a) const override { std::cout << "Paid " << a << " by UPI\n"; }
};
class Checkout {                                       // Context
    std::unique_ptr<PaymentStrategy> strategy_;
public:
    explicit Checkout(std::unique_ptr<PaymentStrategy> s) : strategy_(std::move(s)) {}
    void setStrategy(std::unique_ptr<PaymentStrategy> s) { strategy_ = std::move(s); }  // swap at runtime
    void pay(double amount) const { strategy_->pay(amount); }
};

// ---------- 2) std::function Strategy ----------
class Sorter {
    std::function<bool(int, int)> cmp_;
public:
    explicit Sorter(std::function<bool(int, int)> c) : cmp_(std::move(c)) {}
    void sort(std::vector<int>& v) const { std::sort(v.begin(), v.end(), cmp_); }
};

// ---------- 3) Template (compile-time) Strategy ----------
template <class Compare>
void sortWith(std::vector<int>& v, Compare cmp) { std::sort(v.begin(), v.end(), cmp); }

int main() {
    Checkout c(std::make_unique<CardPayment>());
    c.pay(100);
    c.setStrategy(std::make_unique<UpiPayment>());
    c.pay(250);

    std::vector<int> v{3, 1, 2};
    Sorter(std::greater<int>{}).sort(v);                    // 3 2 1
    sortWith(v, [](int a, int b) { return a < b; });         // 1 2 3
    for (int x : v) std::cout << x << ' ';
    std::cout << '\n';
}
```

> 🟩 **Advantages:** OCP-friendly (add a strategy without touching the client), removes conditionals, each algorithm testable in isolation.
> 🟨 **Drawbacks:** client must know which strategy to choose; more objects; overkill for 2 trivial variants.
> 🟦 **Strategy vs State:** the *client* chooses a strategy; a *state* switches itself (see Q35).

**TL;DR:** Strategy = pluggable algorithm behind an interface. Use virtual classes for stateful runtime swapping, `std::function`/lambdas for light callbacks, and templates when the choice is known at compile time and speed matters.

**Key mappings:**
- `Context` → holds strategy → `Checkout`, `Sorter`
- `Strategy` → interface → `PaymentStrategy`, comparator
- `std::sort(comp)` → built-in Strategy
- `Replaces` → `if/else`, `switch` on type
- `Compile-time` → template policy; `Runtime` → virtual / `std::function`

---

### Q7: Explain the Decorator pattern with C++ code. How does it differ from inheritance?

**Polished answer:**

**Intent:** Attach **additional responsibilities to an object dynamically**, by wrapping it in objects that share the same interface. It is a flexible alternative to subclassing for extending behaviour.

**Why not inheritance?** With *n* optional features, inheritance needs up to 2^n subclasses (`MilkSugarEspresso`, `MilkEspresso`, ...). Decorators **stack** at runtime: `Sugar(Milk(Espresso))`.

**Structure:** `Component` (interface) → `ConcreteComponent` (the real object) → `Decorator` (holds a `Component` and implements the same interface) → `ConcreteDecorators` (add behaviour before/after delegating).

```cpp
#include <iostream>
#include <memory>
#include <string>

struct Beverage {                                          // Component
    virtual ~Beverage() = default;
    virtual std::string description() const = 0;
    virtual double cost() const = 0;
};
struct Espresso : Beverage {                               // ConcreteComponent
    std::string description() const override { return "Espresso"; }
    double cost() const override { return 2.00; }
};

class AddOn : public Beverage {                            // Decorator base: HAS-A and IS-A Beverage
protected:
    std::unique_ptr<Beverage> inner_;
public:
    explicit AddOn(std::unique_ptr<Beverage> b) : inner_(std::move(b)) {}
};
struct Milk : AddOn {
    using AddOn::AddOn;
    std::string description() const override { return inner_->description() + ", Milk"; }
    double cost() const override { return inner_->cost() + 0.50; }
};
struct Sugar : AddOn {
    using AddOn::AddOn;
    std::string description() const override { return inner_->description() + ", Sugar"; }
    double cost() const override { return inner_->cost() + 0.20; }
};

int main() {
    std::unique_ptr<Beverage> drink = std::make_unique<Espresso>();
    drink = std::make_unique<Milk>(std::move(drink));      // wrap
    drink = std::make_unique<Sugar>(std::move(drink));     // wrap again
    std::cout << drink->description() << " = $" << drink->cost() << '\n';
}
```

**Where you already know it:** `std::istream` buffering wrappers, Java `BufferedReader(new FileReader(..))`, middleware chains, logging/caching/retry wrappers around a service interface.

> 🟩 **Advantages:** add/remove features at runtime, obeys SRP and OCP, combinable in any order.
> 🟨 **Drawbacks:** many small objects, order of wrapping matters, identity checks (`==`, `dynamic_cast`) see the wrapper, debugging deep stacks is harder.

**TL;DR:** Decorator wraps an object that has the same interface and adds behaviour before/after delegating. It replaces a combinatorial explosion of subclasses with runtime-composable wrappers.

**Key mappings:**
- `Decorator` → IS-A + HAS-A same interface
- `Stackable` → `Sugar(Milk(Espresso))`
- `Instead of` → subclass explosion
- `Real-world` → I/O streams, middleware, logging/caching wrappers
- `vs Proxy` → Decorator *adds* behaviour; Proxy *controls access* (Q14)

---

### Q8: Explain the Builder pattern with a C++ fluent implementation. When is it better than constructors?

**Polished answer:**

**Intent:** Separate the **construction of a complex object** from its representation, so the same process can create different representations — and, in practice, to avoid the **telescoping constructor** problem (constructors with 8 parameters, many optional).

**Use it when:** many optional parameters; the object must be **immutable** after creation; construction needs **validation** across fields; step-by-step assembly.

```cpp
#include <iostream>
#include <map>
#include <stdexcept>
#include <string>

class HttpRequest {
public:
    class Builder;                                          // nested builder has access to privates
    void print() const {
        std::cout << method_ << ' ' << url_ << " timeout=" << timeoutMs_ << "ms body=\"" << body_ << "\"\n";
        for (const auto& [k, v] : headers_) std::cout << "  " << k << ": " << v << '\n';
    }
    const std::string& url() const { return url_; }
private:
    HttpRequest() = default;                                // only Builder can create
    std::string method_ = "GET";
    std::string url_;
    std::map<std::string, std::string> headers_;
    std::string body_;
    int timeoutMs_ = 3000;
};

class HttpRequest::Builder {
    HttpRequest r_;
public:
    Builder& method(std::string m)                   { r_.method_ = std::move(m); return *this; }
    Builder& url(std::string u)                      { r_.url_ = std::move(u); return *this; }
    Builder& header(std::string k, std::string v)    { r_.headers_[std::move(k)] = std::move(v); return *this; }
    Builder& body(std::string b)                     { r_.body_ = std::move(b); return *this; }
    Builder& timeout(int ms)                         { r_.timeoutMs_ = ms; return *this; }

    HttpRequest build() {                                   // validate once, at the end
        if (r_.url_.empty()) throw std::invalid_argument("url is required");
        if (r_.method_ == "GET" && !r_.body_.empty()) throw std::invalid_argument("GET cannot have a body");
        return std::move(r_);
    }
};

int main() {
    HttpRequest req = HttpRequest::Builder()
                          .method("POST")
                          .url("https://api.example.com/users")
                          .header("Content-Type", "application/json")
                          .body("{\"name\":\"Asha\"}")
                          .timeout(5000)
                          .build();
    req.print();
}
```

**Variations**
- **Director:** a class that knows *recipes* (e.g., `buildGamingPC(builder)`).
- **Step builder / typestate:** use different return types so mandatory steps must be called in order (compile-time safety).
- **C++20 alternative:** designated initializers `Options{.timeout = 5, .retries = 3}` for simple aggregates.

> 🟩 **Advantages:** readable call sites, immutable products, central validation, no invalid half-built objects.
> 🟨 **Drawbacks:** extra boilerplate class; for 2–3 parameters a plain constructor is better.

**TL;DR:** Builder constructs complex objects step by step with a fluent interface and validates in `build()`. Prefer it over constructors when there are many optional parameters or you need an immutable, validated object.

**Key mappings:**
- `Fluent interface` → methods return `Builder&`
- `build()` → validate + return product
- `Private product ctor` → only Builder constructs
- `Solves` → telescoping constructors
- `Director` → optional "recipe" class

---

### Q9: What is RAII? How do smart pointers (`unique_ptr`, `shared_ptr`, `weak_ptr`) express ownership in pattern-based designs?

**Polished answer:**

**RAII (Resource Acquisition Is Initialization)** is *the* C++ idiom: tie the lifetime of a resource (memory, file, lock, socket, DB transaction) to the lifetime of an object. **Acquire in the constructor, release in the destructor.** Because destructors run during stack unwinding, cleanup happens **even when exceptions are thrown** — no `finally` needed.

| Resource | RAII wrapper |
|---|---|
| Heap memory | `std::unique_ptr`, `std::shared_ptr`, `std::vector` |
| Mutex | `std::lock_guard`, `std::unique_lock`, `std::scoped_lock` |
| File | `std::fstream`, custom handle |
| Thread | `std::jthread` (C++20) |
| Anything else | custom class or `ScopeExit` (Q59) |

**Smart pointers = ownership semantics encoded in the type**

| Type | Ownership | Cost | Use |
|---|---|---|---|
| `unique_ptr<T>` | **Exclusive**, movable not copyable | Zero overhead | **Default choice**; factories return it |
| `shared_ptr<T>` | **Shared**, ref-counted (atomic) | Control block + atomic ops | Genuinely shared lifetime (caches, graphs) |
| `weak_ptr<T>` | **Non-owning** observer of a `shared_ptr` | Small | Break cycles, observers, caches |
| raw `T*` / `T&` | **Non-owning** view | None | Parameters that do not take ownership |

```cpp
#include <cstdio>
#include <iostream>
#include <memory>
#include <mutex>
#include <stdexcept>

// ---- Custom RAII wrapper: move-only file handle ----
class FileHandle {
    std::FILE* f_;
public:
    FileHandle(const char* path, const char* mode) : f_(std::fopen(path, mode)) {
        if (!f_) throw std::runtime_error("cannot open file");
    }
    ~FileHandle() { if (f_) std::fclose(f_); }
    FileHandle(const FileHandle&) = delete;
    FileHandle& operator=(const FileHandle&) = delete;
    FileHandle(FileHandle&& o) noexcept : f_(o.f_) { o.f_ = nullptr; }
    FileHandle& operator=(FileHandle&& o) noexcept {
        if (this != &o) { if (f_) std::fclose(f_); f_ = o.f_; o.f_ = nullptr; }
        return *this;
    }
    void write(const char* s) { std::fputs(s, f_); }
};

// ---- unique_ptr with a custom deleter for a C resource ----
using FilePtr = std::unique_ptr<std::FILE, decltype(&std::fclose)>;

// ---- weak_ptr breaks the shared_ptr cycle ----
struct Child;
struct Parent { std::shared_ptr<Child> child; ~Parent() { std::cout << "Parent freed\n"; } };
struct Child  { std::weak_ptr<Parent> parent; ~Child()  { std::cout << "Child freed\n"; } };

std::mutex g_m;
int g_counter = 0;
void safeIncrement() {
    std::lock_guard<std::mutex> lock(g_m);   // unlocks even if an exception is thrown
    ++g_counter;
}

int main() {
    try {
        FileHandle f("/tmp/raii_demo.txt", "w");
        f.write("hello RAII\n");
    } catch (const std::exception& e) { std::cerr << e.what() << '\n'; }

    FilePtr fp(std::fopen("/tmp/raii_demo2.txt", "w"), &std::fclose);
    if (fp) std::fputs("custom deleter\n", fp.get());

    auto p = std::make_shared<Parent>();
    p->child = std::make_shared<Child>();
    p->child->parent = p;                    // weak: no cycle, both objects are freed
    safeIncrement();
}
```

**Rules of thumb (Core Guidelines):**
1. Never use naked `new`/`delete` — use `make_unique` / `make_shared`.
2. Pass `unique_ptr` **by value** to *sink* ownership; pass `T&` / `T*` to merely *use*.
3. `shared_ptr` is **not** the default — it costs atomics and blurs ownership.
4. Prefer **Rule of Zero** (Q61): hold resources in RAII members and write no special members.

**TL;DR:** RAII binds resource lifetime to object lifetime so cleanup is automatic and exception-safe. Use `unique_ptr` for exclusive ownership (default), `shared_ptr` for shared ownership, `weak_ptr` to observe or break cycles, and raw pointers/references only as non-owning views.

**Key mappings:**
- `RAII` → constructor acquires, destructor releases
- `unique_ptr` → exclusive owner; `shared_ptr` → shared; `weak_ptr` → non-owning
- `Locks` → `lock_guard`, `scoped_lock`
- `Cycles` → break with `weak_ptr`
- `Factories` → return `unique_ptr`

---

### Q10: Explain the Adapter pattern (object vs class adapter) with C++ code and real-world examples.

**Polished answer:**

**Intent:** Convert the interface of an existing class into the interface that clients **expect**, so classes with incompatible interfaces can work together. Think of a **power-plug adapter**.

**When to use:** integrating legacy code or a third-party library you cannot modify; making several unrelated classes conform to one interface.

| Variant | How | C++ mechanism |
|---|---|---|
| **Object adapter** (preferred) | Adapter *holds* the adaptee (composition) | member reference / `unique_ptr` |
| **Class adapter** | Adapter *inherits* from the adaptee | private/multiple inheritance |

```cpp
#include <iostream>
#include <string>

// ----- Legacy / third-party code we CANNOT change -----
class LegacyPrinter {
public:
    void printText(const char* s, int len) { std::cout << "[legacy] " << std::string(s, len) << '\n'; }
};

// ----- Interface our application expects (Target) -----
struct IPrinter {
    virtual ~IPrinter() = default;
    virtual void print(const std::string& text) = 0;
};

// ----- Object Adapter (composition) -----
class PrinterAdapter : public IPrinter {
    LegacyPrinter& legacy_;
public:
    explicit PrinterAdapter(LegacyPrinter& l) : legacy_(l) {}
    void print(const std::string& text) override {
        legacy_.printText(text.c_str(), static_cast<int>(text.size()));   // translate the call
    }
};

// ----- Class Adapter (private inheritance = "implemented in terms of") -----
class PrinterClassAdapter : public IPrinter, private LegacyPrinter {
public:
    void print(const std::string& text) override {
        printText(text.c_str(), static_cast<int>(text.size()));
    }
};

void appReport(IPrinter& p) { p.print("Quarterly report"); }      // client knows only IPrinter

int main() {
    LegacyPrinter legacy;
    PrinterAdapter a(legacy);
    appReport(a);
    PrinterClassAdapter b;
    appReport(b);
}
```

**Adapters in the wild:** `std::stack` / `std::queue` (adapt `deque`), `std::back_inserter`, `std::function` wrapping function pointers, `std::reverse_iterator`, wrapper for C APIs, `std::bind`.

> 🟩 **Advantages:** reuse existing code, SRP (conversion logic isolated), OCP (new adapters without touching clients).
> 🟨 **Drawbacks:** extra indirection; too many adapters signal that the interfaces should be redesigned. Distinguish from Bridge/Facade/Proxy in Q14.

**TL;DR:** Adapter translates one interface into another that the client expects. Prefer the *object* adapter (composition); it works with sealed/final adaptees and keeps the adaptee's interface hidden.

**Key mappings:**
- `Target` → interface the client wants → `IPrinter`
- `Adaptee` → existing incompatible class → `LegacyPrinter`
- `Adapter` → translator → `PrinterAdapter`
- `Container adapters` → `std::stack`, `std::queue`
- `Object adapter` → composition; `Class adapter` → inheritance

---

# 🟧 PART 2 — QUESTIONS 11–25 (Continuation)

---

### Q11: Explain the State pattern. Implement a media player (Stopped / Playing / Paused) in C++.

**Polished answer:**

**Intent:** Allow an object to **alter its behaviour when its internal state changes**; it appears to change its class. Instead of giant `switch(state)` statements in every method, each state is a class that implements the behaviour for that state and decides the next state.

**Roles:** `Context` (holds the current state, delegates calls), `State` interface (one method per event), `ConcreteState` (behaviour + transition).

```cpp
#include <iostream>

class Player;
struct State {
    virtual ~State() = default;
    virtual void play(Player&)  = 0;
    virtual void pause(Player&) = 0;
    virtual void stop(Player&)  = 0;
    virtual const char* name() const = 0;
};

class Player {                                              // Context
public:
    Player();
    void setState(State& s) { state_ = &s; std::cout << "  -> " << s.name() << '\n'; }
    void play()  { state_->play(*this); }
    void pause() { state_->pause(*this); }
    void stop()  { state_->stop(*this); }
private:
    State* state_;                                          // points to stateless singletons (safe to switch inside callbacks)
};

struct Stopped : State {
    static State& get() { static Stopped s; return s; }
    void play(Player& p) override;
    void pause(Player&) override { std::cout << "  (ignored: stopped)\n"; }
    void stop(Player&)  override { std::cout << "  (ignored: already stopped)\n"; }
    const char* name() const override { return "Stopped"; }
};
struct Playing : State {
    static State& get() { static Playing s; return s; }
    void play(Player&)  override { std::cout << "  (already playing)\n"; }
    void pause(Player& p) override;
    void stop(Player& p)  override { p.setState(Stopped::get()); }
    const char* name() const override { return "Playing"; }
};
struct Paused : State {
    static State& get() { static Paused s; return s; }
    void play(Player& p) override { p.setState(Playing::get()); }
    void pause(Player&)  override { std::cout << "  (already paused)\n"; }
    void stop(Player& p) override { p.setState(Stopped::get()); }
    const char* name() const override { return "Paused"; }
};

void Stopped::play(Player& p) { p.setState(Playing::get()); }
void Playing::pause(Player& p) { p.setState(Paused::get()); }
Player::Player() : state_(&Stopped::get()) {}

int main() {
    Player p;
    p.play();  p.pause();  p.play();  p.stop();  p.pause();
}
```

> 🟩 **Advantages:** removes state `switch` blocks, each state is isolated (SRP), new states = new class (OCP), illegal transitions are explicit.
> 🟨 **Drawbacks:** many small classes; overkill for 2–3 states. Modern alternative: table-driven FSM or `std::variant` FSM (Q96). Full LLD example: vending machine (Q40).

**TL;DR:** State moves state-dependent behaviour into state classes; the context delegates to the current state, and states trigger transitions. Use it whenever an object has many modes with different behaviour per event.

**Key mappings:**
- `Context` → `Player`; `State` → interface; `ConcreteState` → `Stopped/Playing/Paused`
- `Transition` → `context.setState(...)`
- `Replaces` → `switch(state)` blocks
- `Stateless states` → singletons / flyweights
- `Real-world` → TCP connection, vending machine, order lifecycle, game AI

---

### Q12: Explain the Command pattern. Implement undo/redo in C++.

**Polished answer:**

**Intent:** Encapsulate a **request as an object**, so you can parameterize clients with different requests, **queue** or **log** requests, and support **undo/redo**.

**Roles:** `Command` (interface: `execute()`, `undo()`), `ConcreteCommand` (binds a receiver + parameters), `Receiver` (does the real work), `Invoker` (stores/executes commands, keeps history), `Client` (creates commands).

```cpp
#include <iostream>
#include <memory>
#include <string>
#include <vector>

class Document {                                            // Receiver
    std::string text_;
public:
    void insert(size_t pos, const std::string& s) { text_.insert(pos, s); }
    void erase(size_t pos, size_t n)              { text_.erase(pos, n); }
    const std::string& text() const { return text_; }
};

struct Command {
    virtual ~Command() = default;
    virtual void execute() = 0;
    virtual void undo() = 0;
};

class InsertCommand : public Command {
    Document& doc_; size_t pos_; std::string s_;
public:
    InsertCommand(Document& d, size_t pos, std::string s) : doc_(d), pos_(pos), s_(std::move(s)) {}
    void execute() override { doc_.insert(pos_, s_); }
    void undo() override    { doc_.erase(pos_, s_.size()); }
};
class EraseCommand : public Command {
    Document& doc_; size_t pos_, n_; std::string removed_;
public:
    EraseCommand(Document& d, size_t pos, size_t n) : doc_(d), pos_(pos), n_(n) {}
    void execute() override { removed_ = doc_.text().substr(pos_, n_); doc_.erase(pos_, n_); }
    void undo() override    { doc_.insert(pos_, removed_); }
};

class History {                                             // Invoker
    std::vector<std::unique_ptr<Command>> done_, undone_;
public:
    void run(std::unique_ptr<Command> c) {
        c->execute();
        done_.push_back(std::move(c));
        undone_.clear();                                    // new action invalidates redo stack
    }
    void undo() {
        if (done_.empty()) return;
        auto c = std::move(done_.back()); done_.pop_back();
        c->undo();
        undone_.push_back(std::move(c));
    }
    void redo() {
        if (undone_.empty()) return;
        auto c = std::move(undone_.back()); undone_.pop_back();
        c->execute();
        done_.push_back(std::move(c));
    }
};

int main() {
    Document doc; History h;
    h.run(std::make_unique<InsertCommand>(doc, 0, "Hello"));
    h.run(std::make_unique<InsertCommand>(doc, 5, " World"));
    std::cout << doc.text() << '\n';          // Hello World
    h.undo();  std::cout << doc.text() << '\n';   // Hello
    h.redo();  std::cout << doc.text() << '\n';   // Hello World
    h.run(std::make_unique<EraseCommand>(doc, 0, 6));
    std::cout << doc.text() << '\n';          // World
    h.undo();  std::cout << doc.text() << '\n';   // Hello World
}
```

**Extensions:** **Macro command** (composite of commands), **command queue** / job scheduler (Q95), transaction log, remote procedure calls, GUI actions. In modern C++ a simple command can just be `std::function<void()>` (no undo).

> 🟩 **Advantages:** decouples invoker from receiver, undo/redo, logging/replay, queuing. 🟨 **Drawbacks:** many small classes; undo of non-reversible actions needs a snapshot (see Memento, Q26).

**TL;DR:** Command wraps a request (receiver + args) into an object with `execute()`/`undo()`, enabling queues, history, macros and undo/redo.

**Key mappings:**
- `Invoker` → `History`; `Receiver` → `Document`; `Command` → `InsertCommand`
- `Undo stack` + `Redo stack` → two vectors
- `Lambda` → lightweight command
- `Real-world` → editors, job queues, transactions, remote controls

---

### Q13: Explain the Proxy pattern and its types (virtual, protection, caching, smart reference) with C++ code.

**Polished answer:**

**Intent:** Provide a **surrogate or placeholder** for another object to **control access** to it. The proxy implements the *same interface* as the real subject.

| Proxy type | Purpose | Example |
|---|---|---|
| **Virtual proxy** | Lazy creation of an expensive object | Load a big image only when first drawn |
| **Protection proxy** | Access control / permissions | Check user role before delegating |
| **Remote proxy** | Local representative of a remote object | RPC stubs (gRPC client stub) |
| **Caching proxy** | Cache results | CDN / DB result cache |
| **Smart reference** | Extra bookkeeping on access | `shared_ptr` ref counting, locking proxy |
| **Logging proxy** | Audit every call | Trace wrapper |

```cpp
#include <iostream>
#include <memory>
#include <string>

struct Image {                                              // Subject
    virtual ~Image() = default;
    virtual void draw() const = 0;
};
class RealImage : public Image {                            // expensive object
    std::string file_;
public:
    explicit RealImage(std::string f) : file_(std::move(f)) { std::cout << "Loading " << file_ << " from disk...\n"; }
    void draw() const override { std::cout << "Drawing " << file_ << '\n'; }
};

// ---- Virtual proxy: creates RealImage only when really needed ----
class ImageProxy : public Image {
    std::string file_;
    mutable std::unique_ptr<RealImage> real_;               // mutable: lazy init inside const method
public:
    explicit ImageProxy(std::string f) : file_(std::move(f)) {}
    void draw() const override {
        if (!real_) real_ = std::make_unique<RealImage>(file_);
        real_->draw();
    }
};

// ---- Protection proxy ----
class SecuredImage : public Image {
    std::unique_ptr<Image> inner_; bool isAdmin_;
public:
    SecuredImage(std::unique_ptr<Image> i, bool admin) : inner_(std::move(i)), isAdmin_(admin) {}
    void draw() const override {
        if (!isAdmin_) { std::cout << "Access denied\n"; return; }
        inner_->draw();
    }
};

int main() {
    ImageProxy img("big_photo.png");            // nothing loaded yet
    std::cout << "gallery created\n";
    img.draw();                                 // loads now
    img.draw();                                 // reuses loaded image
    SecuredImage s(std::make_unique<ImageProxy>("secret.png"), false);
    s.draw();                                   // denied, and the file is never even loaded
}
```

> 🟩 **Advantages:** lazy init, security, caching, and remoting without changing the client or the real class. 🟨 **Drawbacks:** extra indirection and latency; response time can become unpredictable (first call slow). Compared with Decorator/Adapter/Facade in Q14.

**TL;DR:** Proxy is a stand-in with the same interface that controls access (lazy load, permissions, caching, remote calls) before delegating to the real object.

**Key mappings:**
- `Subject` → interface; `RealSubject` → real object; `Proxy` → controller
- `Virtual proxy` → lazy load; `Protection proxy` → auth; `Remote proxy` → RPC stub
- `mutable` + `unique_ptr` → lazy init in const methods
- `Smart pointers` → proxies for raw pointers

---

### Q14: Compare Adapter, Facade, Proxy, Decorator (and Bridge). They all "wrap" something — how do you tell them apart?

**Polished answer:**

All five are **structural** patterns that put an object in front of another. The difference is **intent**:

| Pattern | Intent | Interface of wrapper vs wrapped | Typical question it answers |
|---|---|---|---|
| **Adapter** | **Convert** an incompatible interface | **Different** (converted) | "How do I make this old class fit my interface?" |
| **Decorator** | **Add** behaviour dynamically | **Same** | "How do I add features without subclassing?" |
| **Proxy** | **Control access** (lazy, security, remote, cache) | **Same** | "How do I guard / defer / cache access?" |
| **Facade** | **Simplify** a complex subsystem with a high-level API | **New simpler** interface | "How do I hide 10 classes behind one entry point?" |
| **Bridge** | **Decouple** abstraction from implementation so both vary independently (designed up-front) | Two hierarchies | "How do I avoid an N×M class explosion?" (Q28) |

**Memory hook:** *Adapter changes it, Decorator adds to it, Proxy guards it, Facade simplifies it, Bridge splits it.*

**Facade in code:**

```cpp
#include <iostream>

// Complex subsystem classes
struct Amplifier { void on() { std::cout << "Amp on\n"; }  void setVolume(int v) { std::cout << "Volume " << v << '\n'; } };
struct Projector { void on() { std::cout << "Projector on\n"; } void wideScreen() { std::cout << "Widescreen\n"; } };
struct Lights    { void dim(int p) { std::cout << "Lights dim to " << p << "%\n"; } };

// Facade: one simple method hides the choreography
class HomeTheater {
    Amplifier amp_; Projector proj_; Lights lights_;
public:
    void watchMovie() {
        lights_.dim(10);
        proj_.on();  proj_.wideScreen();
        amp_.on();   amp_.setVolume(7);
        std::cout << "Enjoy the movie!\n";
    }
};
int main() { HomeTheater().watchMovie(); }
```

> 🟦 **Interview tip:** If asked "Decorator vs Proxy?" — structurally identical; say **intent differs**: Decorator is applied by the *client* to add responsibilities (stackable); Proxy usually *manages the lifecycle/access* of its subject and is often created by the system.
> 🟩 Facade *does not forbid* direct access to subsystem classes; it is a convenience, not a wall.

**TL;DR:** Adapter = convert interface, Decorator = add behaviour (same interface), Proxy = control access (same interface), Facade = simplify many classes into one API, Bridge = decouple two hierarchies.

**Key mappings:**
- `Adapter` → interface changes
- `Decorator` → behaviour added, stackable
- `Proxy` → access controlled (lazy/security/remote)
- `Facade` → subsystem simplified
- `Bridge` → abstraction × implementation hierarchies

---

### Q15: Explain the Template Method pattern. How does it relate to the NVI idiom and how does it differ from Strategy?

**Polished answer:**

**Intent:** Define the **skeleton of an algorithm** in a base-class method, deferring specific steps to subclasses. Subclasses redefine *steps* without changing the *structure* of the algorithm. This is the **Hollywood Principle**: "Don't call us, we'll call you" (Q84).

**C++ best practice — Non-Virtual Interface (NVI):** the public method is **non-virtual** (the template), the steps are **private/protected virtual** (hooks). The base class keeps control of the invariant sequence (pre/post conditions, logging, locking).

```cpp
#include <iostream>
#include <string>

class DataExporter {
public:
    virtual ~DataExporter() = default;
    void exportData(const std::string& path) {              // the TEMPLATE METHOD (non-virtual)
        open(path);
        writeHeader();                                      // hook with default behaviour
        writeBody();                                        // mandatory step
        close();
    }
private:
    void open(const std::string& p)  { std::cout << "open " << p << '\n'; }
    void close()                     { std::cout << "close\n"; }
    virtual void writeHeader()       { std::cout << "(no header)\n"; }   // optional hook
    virtual void writeBody() = 0;                                         // abstract step
};

class CsvExporter : public DataExporter {
    void writeHeader() override { std::cout << "id,name\n"; }
    void writeBody()   override { std::cout << "1,Asha\n2,Ravi\n"; }
};
class JsonExporter : public DataExporter {
    void writeBody() override { std::cout << "[{\"id\":1},{\"id\":2}]\n"; }
};

int main() {
    CsvExporter().exportData("a.csv");
    JsonExporter().exportData("a.json");
}
```

| | **Template Method** | **Strategy** |
|---|---|---|
| Mechanism | **Inheritance** | **Composition** |
| Varies | Steps of one algorithm | Whole algorithm |
| Binding | Compile-time (class chosen at creation) | Runtime-swappable |
| Coupling | Tighter (base-subclass) | Looser |

> 🟨 **Pitfalls:** fragile base class, subclasses must know which hooks to override, calling virtual functions from constructors/destructors does **not** dispatch to the derived class.

**TL;DR:** Template Method fixes the algorithm skeleton in a base class and lets subclasses fill in steps. In C++ make the skeleton non-virtual and the steps private virtual (NVI). Use Strategy instead if you need runtime swapping via composition.

**Key mappings:**
- `Template method` → non-virtual public function
- `Hooks / steps` → private virtual functions
- `NVI idiom` → public non-virtual, private virtual
- `Hollywood principle` → base class calls derived
- `vs Strategy` → inheritance vs composition

---

### Q16: Explain the Prototype pattern. How do you implement `clone()` correctly in C++ (including a prototype registry)?

**Polished answer:**

**Intent:** Create new objects by **copying an existing object (the prototype)** rather than constructing from scratch — especially useful when you only hold a **base-class pointer** and need a *polymorphic copy* (the copy constructor cannot be virtual, so we add a virtual `clone()` — the **virtual constructor idiom**).

**When to use:** object creation is expensive (parsing/loading), the exact concrete type is unknown at compile time, you want preconfigured templates (game enemies, document templates).

```cpp
#include <iostream>
#include <map>
#include <memory>
#include <string>

struct Shape {
    virtual ~Shape() = default;
    virtual std::unique_ptr<Shape> clone() const = 0;       // virtual copy constructor
    virtual void draw() const = 0;
};
class Circle : public Shape {
    double r_; std::string color_;
public:
    Circle(double r, std::string c) : r_(r), color_(std::move(c)) {}
    std::unique_ptr<Shape> clone() const override { return std::make_unique<Circle>(*this); }  // copy ctor
    void draw() const override { std::cout << color_ << " circle r=" << r_ << '\n'; }
    void setColor(std::string c) { color_ = std::move(c); }
};
class Rect : public Shape {
    double w_, h_;
public:
    Rect(double w, double h) : w_(w), h_(h) {}
    std::unique_ptr<Shape> clone() const override { return std::make_unique<Rect>(*this); }
    void draw() const override { std::cout << "rect " << w_ << "x" << h_ << '\n'; }
};

class ShapeRegistry {                                       // prototype manager
    std::map<std::string, std::unique_ptr<Shape>> protos_;
public:
    void add(const std::string& key, std::unique_ptr<Shape> p) { protos_[key] = std::move(p); }
    std::unique_ptr<Shape> create(const std::string& key) const { return protos_.at(key)->clone(); }
};

int main() {
    ShapeRegistry reg;
    reg.add("small-red-circle", std::make_unique<Circle>(1.0, "red"));
    reg.add("a4-rect", std::make_unique<Rect>(21.0, 29.7));

    auto s1 = reg.create("small-red-circle");
    auto s2 = reg.create("small-red-circle");               // independent copies
    s1->draw(); s2->draw();
    reg.create("a4-rect")->draw();
}
```

**Deep vs shallow copy:** if the class owns heap data, `clone()` must perform a **deep copy** (compiler-generated copy ctor is fine when members are value types / smart pointers with proper copy semantics; a `unique_ptr` member requires you to write the copy constructor yourself).

> 🟨 **C++ detail:** covariant return types do not work with `unique_ptr` (only raw pointers/references). The standard solution is the signature above, or a private `doClone()` returning a raw pointer wrapped by a public non-virtual `clone()` (NVI). CRTP can auto-generate `clone()` (Q20).

**TL;DR:** Prototype = polymorphic copy via a virtual `clone()` that calls the copy constructor; keep a registry of ready-made prototypes and clone them instead of rebuilding expensive objects.

**Key mappings:**
- `clone()` → virtual copy constructor
- `Registry` → map of name → prototype
- `Deep copy` → required for owning pointers
- `Return type` → `std::unique_ptr<Base>`
- `Use` → expensive construction, unknown concrete type

---

### Q17: Explain the Iterator pattern and how C++ STL iterators embody it. Write a custom iterator for a linked list.

**Polished answer:**

**Intent:** Provide a way to **access elements of an aggregate sequentially without exposing its underlying representation**. The STL turned this into the backbone of generic programming: algorithms (`std::find`, `std::sort`) work on *iterator ranges*, not containers.

**Iterator categories (increasing power):** Input → Forward → Bidirectional → Random-Access → (C++20) Contiguous. Output iterators are the write-only counterpart.

**What a custom iterator needs:** the five typedefs (`iterator_category`, `value_type`, `difference_type`, `pointer`, `reference`), `operator*`, `operator->`, `operator++` (pre & post), `==`, `!=`; the container provides `begin()` and `end()` so **range-for** works.

```cpp
#include <algorithm>
#include <cstddef>
#include <iostream>
#include <iterator>
#include <utility>

template <class T>
class LinkedList {
    struct Node { T val; Node* next; };
    Node* head_ = nullptr;
    Node* tail_ = nullptr;
public:
    LinkedList() = default;
    LinkedList(const LinkedList&) = delete;
    LinkedList& operator=(const LinkedList&) = delete;
    ~LinkedList() { while (head_) { Node* n = head_->next; delete head_; head_ = n; } }

    void push_back(T v) {
        Node* n = new Node{std::move(v), nullptr};
        if (tail_) tail_->next = n; else head_ = n;
        tail_ = n;
    }

    class iterator {
        Node* p_;
    public:
        using iterator_category = std::forward_iterator_tag;
        using value_type        = T;
        using difference_type   = std::ptrdiff_t;
        using pointer           = T*;
        using reference         = T&;

        explicit iterator(Node* p = nullptr) : p_(p) {}
        reference operator*()  const { return p_->val; }
        pointer   operator->() const { return &p_->val; }
        iterator& operator++()       { p_ = p_->next; return *this; }
        iterator  operator++(int)    { iterator t = *this; ++*this; return t; }
        bool operator==(const iterator& o) const { return p_ == o.p_; }
        bool operator!=(const iterator& o) const { return p_ != o.p_; }
    };
    iterator begin() { return iterator(head_); }
    iterator end()   { return iterator(nullptr); }
};

int main() {
    LinkedList<int> l;
    for (int i = 1; i <= 5; ++i) l.push_back(i * i);
    for (int x : l) std::cout << x << ' ';                  // range-for works
    std::cout << '\n';
    auto it = std::find(l.begin(), l.end(), 9);             // STL algorithms work too
    if (it != l.end()) std::cout << "found " << *it << '\n';
}
```

> 🟨 **Common follow-up — iterator invalidation:** `vector::push_back` may invalidate all iterators (reallocation); `erase` invalidates from the erase point; `list`/`map` iterators stay valid except for the erased element.
> 🟦 **C++20 ranges** and **generators (C++23 `std::generator`)** are the modern evolution of the same idea.

**TL;DR:** Iterator hides a container's internals behind a uniform traversal interface. In C++ implement the standard iterator typedefs and operators, expose `begin()/end()`, and your container works with range-for and every STL algorithm.

**Key mappings:**
- `Iterator` → pointer-like object: `*it`, `++it`, `it != end`
- `begin()/end()` → half-open range `[begin, end)`
- `iterator_category` → capabilities (forward, random-access...)
- `Algorithms` → operate on iterator pairs, not containers
- `Invalidation rules` → depend on container

---

### Q18: Explain the Composite pattern with a C++ file-system example.

**Polished answer:**

**Intent:** Compose objects into **tree structures** to represent part-whole hierarchies, and let clients treat **individual objects (leaves)** and **compositions (containers)** **uniformly** through one interface.

**Roles:** `Component` (common interface), `Leaf` (no children), `Composite` (stores children, forwards operations to them recursively).

**Use when:** file systems, UI widget trees, organization charts, scene graphs, expression trees, menus.

```cpp
#include <iostream>
#include <memory>
#include <string>
#include <vector>

struct FsNode {                                             // Component
    virtual ~FsNode() = default;
    virtual std::size_t size() const = 0;
    virtual void print(int indent = 0) const = 0;
};

class File : public FsNode {                                // Leaf
    std::string name_; std::size_t bytes_;
public:
    File(std::string n, std::size_t b) : name_(std::move(n)), bytes_(b) {}
    std::size_t size() const override { return bytes_; }
    void print(int indent = 0) const override {
        std::cout << std::string(indent, ' ') << name_ << " (" << bytes_ << " B)\n";
    }
};

class Directory : public FsNode {                           // Composite
    std::string name_;
    std::vector<std::unique_ptr<FsNode>> children_;
public:
    explicit Directory(std::string n) : name_(std::move(n)) {}
    Directory& add(std::unique_ptr<FsNode> c) { children_.push_back(std::move(c)); return *this; }
    std::size_t size() const override {                     // recursion hidden behind the interface
        std::size_t total = 0;
        for (const auto& c : children_) total += c->size();
        return total;
    }
    void print(int indent = 0) const override {
        std::cout << std::string(indent, ' ') << name_ << "/ (" << size() << " B)\n";
        for (const auto& c : children_) c->print(indent + 2);
    }
};

int main() {
    auto root = std::make_unique<Directory>("root");
    root->add(std::make_unique<File>("a.txt", 100));
    auto src = std::make_unique<Directory>("src");
    src->add(std::make_unique<File>("main.cpp", 2000)).add(std::make_unique<File>("util.h", 500));
    root->add(std::move(src));
    root->print();
    std::cout << "Total = " << root->size() << " bytes\n";
}
```

**Design choice — where do `add/remove` live?**
- *Transparency* (declare in `Component`): uniform but leaves get meaningless methods.
- *Safety* (declare only in `Composite`, as above): type-safe, clients must know which is which. 🟩 Usually preferred in C++.

> 🟨 **Pitfalls:** cycles in the tree (a node added to its own descendant), ownership of children (use `unique_ptr`), parent pointers should be non-owning raw/`weak_ptr`, deep recursion on very deep trees.

**TL;DR:** Composite lets leaves and containers share one interface so recursive tree operations (size, print, render) are written once. Containers own children via `unique_ptr` and forward calls recursively.

**Key mappings:**
- `Component` → `FsNode`; `Leaf` → `File`; `Composite` → `Directory`
- `Recursion` → container calls the same method on children
- `Ownership` → `vector<unique_ptr<Component>>`
- `Real-world` → GUI widgets, scene graphs, ASTs, org charts
- `Combines with` → Visitor, Iterator, Decorator

---

### Q19: What are Dependency Injection (DI) and Inversion of Control (IoC)? Show constructor injection and explain how it improves testability.

**Polished answer:**

- **Dependency Inversion Principle (DIP)** — a design *principle*: depend on abstractions.
- **Inversion of Control (IoC)** — a design *idea*: the framework/caller controls the flow and object creation, not your class ("Hollywood principle", Q84).
- **Dependency Injection (DI)** — a *technique* implementing IoC: a class **receives** its dependencies from outside instead of creating them with `new` or fetching them from a global.

**Three injection styles**

| Style | How | Verdict |
|---|---|---|
| **Constructor injection** | Dependencies are constructor arguments | 🟩 **Preferred**: object is always valid and immutable |
| **Setter injection** | Setter methods | 🟨 Allows half-configured objects; use for optional deps |
| **Interface / method injection** | Passed per call | Useful when the dependency varies per call |

**The wiring happens in one place — the *composition root*** (usually `main()`).

```cpp
#include <iostream>
#include <memory>
#include <string>

// ---------- abstractions ----------
struct IClock  { virtual ~IClock() = default; virtual int hourNow() const = 0; };
struct IMailer { virtual ~IMailer() = default; virtual void send(const std::string& to, const std::string& body) = 0; };

// ---------- production implementations ----------
struct SystemClock : IClock { int hourNow() const override { return 14; /* real code: read the OS clock */ } };
struct SmtpMailer  : IMailer {
    void send(const std::string& to, const std::string& body) override { std::cout << "SMTP -> " << to << ": " << body << '\n'; }
};

// ---------- business class: no 'new', no globals ----------
class SignupService {
    IClock& clock_; IMailer& mailer_;
public:
    SignupService(IClock& c, IMailer& m) : clock_(c), mailer_(m) {}      // constructor injection
    void signup(const std::string& email) {
        std::string greeting = clock_.hourNow() < 12 ? "Good morning" : "Hello";
        mailer_.send(email, greeting + "! Welcome aboard.");
    }
};

// ---------- test doubles ----------
struct FakeClock : IClock { int h; explicit FakeClock(int h) : h(h) {} int hourNow() const override { return h; } };
struct SpyMailer : IMailer {
    std::string lastBody;
    void send(const std::string&, const std::string& b) override { lastBody = b; }
};

int main() {
    // Composition root (production)
    SystemClock clock; SmtpMailer smtp;
    SignupService prod(clock, smtp);
    prod.signup("asha@example.com");

    // Unit test: deterministic, no network, no real clock
    FakeClock morning(9); SpyMailer spy;
    SignupService test(morning, spy);
    test.signup("test@example.com");
    std::cout << (spy.lastBody.rfind("Good morning", 0) == 0 ? "TEST PASS\n" : "TEST FAIL\n");
}
```

**Other C++ DI flavours**
- **Template (compile-time) DI:** `template <class Mailer> class SignupService` — zero virtual overhead.
- **`std::function` injection** for single-method dependencies.
- **DI containers** (e.g., Boost.DI) auto-wire constructors — useful in big systems, not required in interviews.

> 🟨 **Lifetime pitfall:** injecting a *reference* assumes the dependency outlives the consumer. Use `shared_ptr` when ownership is shared, `unique_ptr` when the consumer owns it.
> 🟦 **Service Locator** (global registry you *ask*) hides dependencies → usually an anti-pattern (Q53).

**TL;DR:** DI means passing dependencies in (preferably via the constructor) instead of creating or looking them up inside the class. It enables swapping implementations and unit testing with fakes. IoC is the broader idea; DIP is the principle.

**Key mappings:**
- `DIP` → principle; `IoC` → idea; `DI` → technique
- `Constructor injection` → preferred
- `Composition root` → `main()` wiring
- `Test doubles` → fake, stub, spy, mock
- `Avoid` → `new` inside business classes, global singletons

---

### Q20: What is CRTP (Curiously Recurring Template Pattern)? Explain static polymorphism and mixins with C++ code.

**Polished answer:**

**CRTP:** a class `Derived` inherits from a template base instantiated with **itself**: `class Derived : public Base<Derived>`. The base can then call derived members via `static_cast<Derived&>(*this)` — **resolved at compile time**, so there is **no vtable and no virtual call**, and the compiler can inline.

**Two main uses**
1. **Static polymorphism** — interface enforced at compile time, zero runtime overhead.
2. **Mixins / code injection** — add reusable functionality (instance counting, `operator!=` from `operator==`, `clone()`, comparison operators, `enable_shared_from_this`).

```cpp
#include <iostream>

// ---------- 1) Static polymorphism ----------
template <class Derived>
struct Shape {
    double area() const { return static_cast<const Derived*>(this)->areaImpl(); }
    void describe() const { std::cout << "area = " << area() << '\n'; }   // shared logic in base
};
struct Square : Shape<Square> {
    double s;
    explicit Square(double s) : s(s) {}
    double areaImpl() const { return s * s; }
};
struct Circle : Shape<Circle> {
    double r;
    explicit Circle(double r) : r(r) {}
    double areaImpl() const { return 3.14159265 * r * r; }
};
template <class T> void report(const Shape<T>& s) { s.describe(); }       // works for any Shape<T>, no virtuals

// ---------- 2) Mixin: instance counter ----------
template <class T>
struct InstanceCounter {
    static inline int count = 0;                                           // C++17 inline static
    InstanceCounter()                       { ++count; }
    InstanceCounter(const InstanceCounter&) { ++count; }
    ~InstanceCounter()                      { --count; }
};
struct Widget : InstanceCounter<Widget> {};
struct Gadget : InstanceCounter<Gadget> {};                                // separate counter per type

// ---------- 3) Mixin: derive != and > <= >= from < ----------
template <class T>
struct Comparable {
    friend bool operator>(const T& a, const T& b)  { return b < a; }
    friend bool operator<=(const T& a, const T& b) { return !(b < a); }
    friend bool operator>=(const T& a, const T& b) { return !(a < b); }
};
struct Version : Comparable<Version> {
    int major, minor;
    Version(int a, int b) : major(a), minor(b) {}
    friend bool operator<(const Version& a, const Version& b) {
        return a.major != b.major ? a.major < b.major : a.minor < b.minor;
    }
};

int main() {
    report(Square(3));
    report(Circle(1));
    { Widget a, b; Gadget g; std::cout << Widget::count << ' ' << Gadget::count << '\n'; }   // 2 1
    std::cout << Widget::count << '\n';                                                       // 0
    std::cout << (Version(2, 1) > Version(1, 9)) << '\n';                                     // 1
}
```

| | **Virtual (dynamic)** | **CRTP (static)** |
|---|---|---|
| Binding | Runtime | Compile time |
| Overhead | vtable pointer + indirect call | None |
| Heterogeneous container (`vector<Base*>`) | ✅ Yes | ❌ No (each `Shape<T>` is a different type) |
| Code size | Smaller | Template bloat possible |

> 🟨 **Pitfalls:** wrong template argument (`class A : Base<B>`) compiles but is UB; cannot store mixed types in one container; errors are verbose. C++20 `concepts` and "deducing this" (C++23) reduce the need for CRTP.

**TL;DR:** CRTP makes a base class aware of its derived type at compile time, giving static polymorphism (no virtual overhead) and a mixin mechanism for injecting reusable behaviour. Trade-off: no runtime heterogeneity.

**Key mappings:**
- `class D : Base<D>` → the "curious" recurrence
- `static_cast<Derived&>(*this)` → access derived
- `Static polymorphism` → compile-time dispatch, inlinable
- `Mixins` → counters, comparison operators, `clone()`
- `STL usage` → `std::enable_shared_from_this`

---

### Q21: What is the PIMPL idiom? Why use it and how do you implement it correctly with `unique_ptr`?

**Polished answer:**

**PIMPL (Pointer to IMPLementation)** — also called the *compiler firewall* or Bridge-for-compilation: the public class holds only a **pointer to an opaque nested struct** that contains the real members. The header exposes no private data or private includes.

**Benefits**

| Benefit | Why |
|---|---|
| 🟩 **Faster builds** | Changing private members only recompiles the `.cpp`, not every includer |
| 🟩 **Binary compatibility (stable ABI)** | The class size/layout never changes → safe for shared libraries |
| 🟩 **Hides implementation / third-party headers** | Users don't need to include them |

**Costs:** one extra heap allocation, one pointer indirection per call, more boilerplate.

**Key C++ trap:** with `unique_ptr<Impl>` the **destructor (and move operations) must be defined in the `.cpp`**, where `Impl` is a *complete* type; otherwise the compiler fails with "incomplete type" in the implicitly generated destructor.

```cpp
#include <iostream>
#include <memory>

// ============== widget.h (what clients see) ==============
class Widget {
public:
    Widget();
    ~Widget();                                              // declared here, defined in .cpp
    Widget(Widget&&) noexcept;                              // movable
    Widget& operator=(Widget&&) noexcept;
    Widget(const Widget&) = delete;                         // or implement deep copy in the .cpp
    Widget& operator=(const Widget&) = delete;
    void doWork();
private:
    struct Impl;                                            // forward declaration only
    std::unique_ptr<Impl> pimpl_;
};

// ============== widget.cpp (hidden from clients) ==============
struct Widget::Impl {
    int counter = 0;                                        // private data + heavy includes live here
    void work() { ++counter; std::cout << "work #" << counter << '\n'; }
};
Widget::Widget() : pimpl_(std::make_unique<Impl>()) {}
Widget::~Widget() = default;                                // Impl is complete here
Widget::Widget(Widget&&) noexcept = default;
Widget& Widget::operator=(Widget&&) noexcept = default;
void Widget::doWork() { pimpl_->work(); }

// ============== main.cpp ==============
int main() {
    Widget w;
    w.doWork();
    w.doWork();
}
```

> 🟨 Const-correctness leak: a `const` method can still mutate `*pimpl_` (pointer constness is shallow) — consider `std::experimental::propagate_const`.
> 🟦 Related: **Bridge** pattern (runtime), **Abstract interface + factory** as another way to hide implementation.

**TL;DR:** PIMPL hides private members behind an opaque `unique_ptr<Impl>` to cut compile-time dependencies and stabilise ABI. Define the destructor and move operations in the `.cpp` where `Impl` is complete.

**Key mappings:**
- `Impl` → forward-declared struct in header, defined in `.cpp`
- `unique_ptr<Impl>` → requires out-of-line destructor
- `Compiler firewall` → fewer rebuilds
- `ABI stability` → fixed class layout
- `Cost` → extra allocation + indirection

---

### Q22: Explain Chain of Responsibility with a C++ example (approval chain / middleware).

**Polished answer:**

**Intent:** Avoid coupling the **sender** of a request to its **receiver** by giving **more than one object a chance to handle it**. Handlers are linked; each either handles the request or passes it to the next one.

**Use when:** multiple objects may handle a request and the handler isn't known in advance; you want to issue a request without specifying the receiver; the set of handlers should be configurable at runtime.

**Real-world:** web middleware (auth → rate-limit → logging → handler), event bubbling in GUIs, exception handling (`catch` blocks), log-level filters, support escalation, loan approval.

```cpp
#include <iostream>
#include <memory>
#include <string>

class Approver {
    std::unique_ptr<Approver> next_;
public:
    virtual ~Approver() = default;
    Approver* setNext(std::unique_ptr<Approver> n) { next_ = std::move(n); return next_.get(); }   // returns next for chaining

    void handle(double amount) {
        if (canApprove(amount)) approve(amount);
        else if (next_)         next_->handle(amount);          // pass along the chain
        else                    std::cout << "Request of " << amount << " REJECTED (nobody can approve)\n";
    }
private:
    virtual bool canApprove(double amount) const = 0;
    virtual void approve(double amount) const = 0;
};

struct TeamLead : Approver {
    bool canApprove(double a) const override { return a <= 1000; }
    void approve(double a) const override { std::cout << "TeamLead approved " << a << '\n'; }
};
struct Manager : Approver {
    bool canApprove(double a) const override { return a <= 10000; }
    void approve(double a) const override { std::cout << "Manager approved " << a << '\n'; }
};
struct Director : Approver {
    bool canApprove(double a) const override { return a <= 100000; }
    void approve(double a) const override { std::cout << "Director approved " << a << '\n'; }
};

int main() {
    auto lead = std::make_unique<TeamLead>();
    lead->setNext(std::make_unique<Manager>())->setNext(std::make_unique<Director>());
    lead->handle(500);
    lead->handle(5000);
    lead->handle(50000);
    lead->handle(500000);
}
```

**Variants:** *pure* (exactly one handler handles) vs *pipeline/middleware* (every handler processes and passes on, like Decorator/Pipes-and-Filters, Q71). Modern C++: a `std::vector<std::function<bool(Request&)>>` that stops on the first `true`.

> 🟩 Decoupled sender/receiver, reorder or add handlers freely (SRP/OCP). 🟨 No guarantee the request is handled; hard to debug long chains; possible cycles.

**TL;DR:** Chain of Responsibility links handlers so a request travels until someone handles it. The sender doesn't know who handles it; handlers can be reconfigured at runtime. It's the basis of middleware pipelines.

**Key mappings:**
- `Handler` → `Approver` with `next_`
- `handle()` → handle or forward
- `Real-world` → middleware, event bubbling, log levels, support tiers
- `Variant` → vector of `std::function` handlers
- `Related` → Decorator, Pipes-and-Filters

---

### Q23: Explain the Visitor pattern and double dispatch. Show the classic C++ version and the modern `std::variant` + `std::visit` version.

**Polished answer:**

**Intent:** Represent an **operation to be performed on elements of an object structure** as a separate class, so you can **add new operations without modifying the element classes**.

**Problem:** C++ virtual functions dispatch on *one* object (the receiver). Visitor achieves **double dispatch**: the call depends on **both** the element type and the visitor type — via `element.accept(visitor)` calling `visitor.visit(*this)`.

**Trade-off (very frequent question):**
- Easy to add **new operations** (new visitor class) ✅
- Hard to add **new element types** (every visitor must change) ❌ — the opposite of ordinary virtual functions.

```cpp
#include <iostream>
#include <memory>
#include <string>
#include <variant>
#include <vector>

// =============== Classic Visitor on an expression tree ===============
struct Num; struct Add;
struct Visitor {
    virtual ~Visitor() = default;
    virtual void visit(const Num&) = 0;
    virtual void visit(const Add&) = 0;
};
struct Expr {
    virtual ~Expr() = default;
    virtual void accept(Visitor&) const = 0;                // 1st dispatch (on element)
};
struct Num : Expr {
    int value;
    explicit Num(int v) : value(v) {}
    void accept(Visitor& v) const override { v.visit(*this); }   // 2nd dispatch (on visitor)
};
struct Add : Expr {
    std::unique_ptr<Expr> l, r;
    Add(std::unique_ptr<Expr> a, std::unique_ptr<Expr> b) : l(std::move(a)), r(std::move(b)) {}
    void accept(Visitor& v) const override { v.visit(*this); }
};

struct Evaluator : Visitor {                                // a NEW operation without touching Expr classes
    int result = 0;
    void visit(const Num& n) override { result = n.value; }
    void visit(const Add& a) override {
        a.l->accept(*this); int left = result;
        a.r->accept(*this); result = left + result;
    }
};
struct Printer : Visitor {
    std::string out;
    void visit(const Num& n) override { out += std::to_string(n.value); }
    void visit(const Add& a) override { out += "("; a.l->accept(*this); out += " + "; a.r->accept(*this); out += ")"; }
};

// =============== Modern: std::variant + std::visit ===============
template <class... Ts> struct overloaded : Ts... { using Ts::operator()...; };
template <class... Ts> overloaded(Ts...) -> overloaded<Ts...>;        // C++17 deduction guide

struct Circle { double r; };
struct Rectangle { double w, h; };
using ShapeV = std::variant<Circle, Rectangle>;

double area(const ShapeV& s) {
    return std::visit(overloaded{
        [](const Circle& c)    { return 3.14159265 * c.r * c.r; },
        [](const Rectangle& r) { return r.w * r.h; }
    }, s);                                                  // compiler errors if a type is not handled
}

int main() {
    Add tree(std::make_unique<Num>(2), std::make_unique<Add>(std::make_unique<Num>(3), std::make_unique<Num>(4)));
    Evaluator e; tree.accept(e);
    Printer p;   tree.accept(p);
    std::cout << p.out << " = " << e.result << '\n';        // (2 + (3 + 4)) = 9

    std::vector<ShapeV> shapes{Circle{1.0}, Rectangle{2.0, 3.0}};
    for (const auto& s : shapes) std::cout << area(s) << '\n';
}
```

| | Classic Visitor | `std::variant` + `std::visit` |
|---|---|---|
| Open set of types | Closed after visitors written | Closed (the variant alternatives) |
| Boilerplate | `accept()` in every class | None |
| Dispatch | Virtual (runtime) | Compile-time generated jump table |
| Elements share a base class? | Required | Not required (value semantics) |

**TL;DR:** Visitor adds new operations to a class hierarchy without editing it by using double dispatch (`accept` → `visit`). It is great when the type set is stable and operations change often. In modern C++ prefer `std::variant` + `std::visit` with the `overloaded` helper.

**Key mappings:**
- `accept(Visitor&)` → 1st dispatch; `visitor.visit(*this)` → 2nd dispatch
- `Easy` → add operations; `Hard` → add element types
- `Modern C++` → `std::visit` + `overloaded` lambdas
- `Use` → ASTs, compilers, serializers, report generators
- `Alternative` → plain virtual functions when types change often

---

### Q24: Scenario cheat-sheet — "Which pattern would you use for …?" (rapid-fire pattern selection)

**Polished answer:**

Interviewers often describe a *problem* and expect you to name the pattern. Map **keywords → pattern**:

| If the problem says … | Use | Why |
|---|---|---|
| "Only **one instance** / global access" | **Singleton** (prefer DI) | Single shared resource |
| "Create objects but **don't know the exact class**" | **Factory Method** | Subclass/registry decides |
| "**Families** of related objects (Win/Mac, MySQL/Postgres)" | **Abstract Factory** | Consistent families |
| "Many **optional constructor parameters**, immutable object" | **Builder** | Step-by-step + validation |
| "Copy an object **without knowing its concrete type**" | **Prototype** | Polymorphic `clone()` |
| "Make an **incompatible interface** fit" | **Adapter** | Translation layer |
| "Add features **dynamically**, stackable, avoid subclass explosion" | **Decorator** | Wrap and extend |
| "Hide a **complex subsystem** behind a simple API" | **Facade** | Simplification |
| "**Lazy load / access control / remote / cache**" | **Proxy** | Controlled access |
| "**Tree**, part-whole, treat leaf and group the same" | **Composite** | Uniform interface |
| "Vary **abstraction and implementation** independently" | **Bridge** | Avoid N×M classes |
| "**Millions of similar objects**, memory problem" | **Flyweight** | Share intrinsic state |
| "**Swap algorithm** at runtime / remove big `if-else`" | **Strategy** | Interchangeable algorithms |
| "Behaviour **depends on object's state**" | **State** | State classes |
| "**Notify many** dependents when something changes" | **Observer** | Pub/Sub |
| "**Undo/redo, queue, log, macro** of requests" | **Command** | Request as object |
| "Same algorithm **skeleton**, steps differ" | **Template Method** | Base controls flow |
| "Request passes through **pipeline of handlers**" | **Chain of Responsibility** | Decoupled handlers |
| "New **operations on a class hierarchy** without editing it" | **Visitor** | Double dispatch |
| "**Snapshot / restore** state" | **Memento** | Encapsulated state capture |
| "Objects **talk to many others** (chat room, air-traffic control)" | **Mediator** | Central coordinator |
| "**Traverse** a collection without exposing internals" | **Iterator** | Uniform traversal |
| "Evaluate a **small grammar / DSL**" | **Interpreter** | Expression tree |
| "Avoid **`if (ptr != nullptr)`** everywhere" | **Null Object** | Do-nothing object |
| "Objects expensive to create, **reuse them** (DB connections, threads)" | **Object Pool** | Recycle |

> 🟦 **How to answer well:** name the pattern, state the **forces** (what varies, what must stay stable), draw the roles, and **mention a trade-off or a simpler alternative** (e.g., "a lambda would also do here").

**TL;DR:** Pattern selection = identify *what varies*, then pick the pattern that encapsulates it (algorithm → Strategy, state → State, creation → Factory/Builder, interface mismatch → Adapter, notification → Observer, request → Command).

**Key mappings:**
- `What varies?` → encapsulate it (GoF design principle)
- `Algorithm` → Strategy; `Behaviour by state` → State; `Creation` → Factory/Builder
- `Wrapper` → Adapter / Decorator / Proxy / Facade (by intent)
- `Notification` → Observer; `Request object` → Command
- `Always` → mention trade-offs and simpler alternatives

---

### Q25: LLD — Design a thread-safe Logging Framework in C++ using design patterns.

**Polished answer:**

**Requirements (clarify first):** multiple log levels (DEBUG/INFO/WARN/ERROR); multiple destinations (console, file, ...); level filtering; thread-safe; easy to add a new destination; a single global access point.

**Pattern mapping**

| Requirement | Pattern |
|---|---|
| One logger shared across the app | **Singleton** (Meyers) |
| Different destinations, add new ones easily | **Strategy** (`ILogSink`) / **Observer** (many sinks) |
| Create sinks from config | **Factory** |
| Filter by level / formatting | **Chain of Responsibility / Decorator** (optional extension) |
| Thread safety | **Monitor** (mutex around sinks) |

**Class design**

```
Logger (Singleton) ──has many──> ILogSink (interface)
                                   ├── ConsoleSink
                                   └── FileSink
Level enum: Debug < Info < Warn < Error
```

```cpp
#include <fstream>
#include <iostream>
#include <memory>
#include <mutex>
#include <string>
#include <vector>

enum class Level { Debug, Info, Warn, Error };
inline const char* toString(Level l) {
    switch (l) {
        case Level::Debug: return "DEBUG";
        case Level::Info:  return "INFO";
        case Level::Warn:  return "WARN";
        case Level::Error: return "ERROR";
    }
    return "?";
}

struct ILogSink {                                           // Strategy: where does the text go?
    virtual ~ILogSink() = default;
    virtual void write(Level, const std::string& line) = 0;
};
class ConsoleSink : public ILogSink {
public:
    void write(Level l, const std::string& line) override {
        (l >= Level::Warn ? std::cerr : std::cout) << line << '\n';
    }
};
class FileSink : public ILogSink {
    std::ofstream out_;
public:
    explicit FileSink(const std::string& path) : out_(path, std::ios::app) {}
    void write(Level, const std::string& line) override { out_ << line << '\n'; }
};

class Logger {                                              // Singleton + dispatcher
public:
    static Logger& instance() { static Logger inst; return inst; }
    Logger(const Logger&) = delete;
    Logger& operator=(const Logger&) = delete;

    void addSink(std::shared_ptr<ILogSink> s) { std::lock_guard<std::mutex> g(m_); sinks_.push_back(std::move(s)); }
    void setLevel(Level l)                    { std::lock_guard<std::mutex> g(m_); min_ = l; }

    void log(Level l, const std::string& msg) {
        std::lock_guard<std::mutex> g(m_);                  // serialize writes: lines never interleave
        if (l < min_) return;                               // cheap filter
        const std::string line = std::string("[") + toString(l) + "] " + msg;
        for (auto& s : sinks_) s->write(l, line);
    }
    void info(const std::string& m)  { log(Level::Info, m); }
    void error(const std::string& m) { log(Level::Error, m); }
    void debug(const std::string& m) { log(Level::Debug, m); }
private:
    Logger() = default;
    std::mutex m_;
    std::vector<std::shared_ptr<ILogSink>> sinks_;
    Level min_ = Level::Info;
};

int main() {
    auto& log = Logger::instance();
    log.addSink(std::make_shared<ConsoleSink>());
    log.addSink(std::make_shared<FileSink>("/tmp/app.log"));
    log.setLevel(Level::Info);
    log.debug("hidden: below the minimum level");
    log.info("server started");
    log.error("disk almost full");
}
```

**Extensions to discuss:** async logging (producer-consumer queue + background thread, Q36), log rotation, formatters (Strategy), structured/JSON logging, per-module loggers (Multiton, Q64), macros capturing `__FILE__`/`__LINE__`, lock-free ring buffer for low latency.

> 🟦 **Follow-up trap:** "Is holding a mutex during file I/O OK?" → It serializes all threads; for high throughput use an async queue so callers only enqueue.

**TL;DR:** A logging framework = Singleton `Logger` + Strategy-based sinks + level filtering, protected by a mutex. Mention async queue for performance and DI as the testable alternative to a global singleton.

**Key mappings:**
- `Logger` → Singleton; `ILogSink` → Strategy/Observer
- `Level filter` → early return (or Chain of Responsibility)
- `Thread safety` → mutex (or async queue)
- `Extend` → add sink without changing `Logger` (OCP)
- `Related` → Q3 Singleton, Q36 Producer–Consumer

---

# 🟨 PART 3 — QUESTIONS 26–50 (Continuation)

---

### Q26: Explain the Memento pattern. How does it differ from Command-based undo? Show C++ code.

**Polished answer:**

**Intent:** Capture and externalize an object's **internal state** *without violating encapsulation*, so the object can be **restored** to that state later.

**Roles:** `Originator` (creates and restores snapshots), `Memento` (opaque state holder — only the Originator can read it), `Caretaker` (stores mementos, never looks inside).

```cpp
#include <iostream>
#include <string>
#include <utility>
#include <vector>

class Editor {                                              // Originator
public:
    class Memento {                                         // opaque to everyone except Editor
        friend class Editor;
        std::string text_; std::size_t cursor_;
        Memento(std::string t, std::size_t c) : text_(std::move(t)), cursor_(c) {}
    };
    void type(const std::string& s) { text_.insert(cursor_, s); cursor_ += s.size(); }
    Memento save() const { return Memento(text_, cursor_); }
    void restore(const Memento& m) { text_ = m.text_; cursor_ = m.cursor_; }
    const std::string& text() const { return text_; }
private:
    std::string text_;
    std::size_t cursor_ = 0;
};

class History {                                             // Caretaker
    std::vector<Editor::Memento> stack_;
public:
    void push(Editor::Memento m) { stack_.push_back(std::move(m)); }
    bool undo(Editor& e) {
        if (stack_.empty()) return false;
        e.restore(stack_.back());
        stack_.pop_back();
        return true;
    }
};

int main() {
    Editor ed; History h;
    h.push(ed.save()); ed.type("Hello");
    h.push(ed.save()); ed.type(" World");
    std::cout << ed.text() << '\n';       // Hello World
    h.undo(ed); std::cout << ed.text() << '\n';   // Hello
    h.undo(ed); std::cout << ed.text() << "|\n";  // (empty)
}
```

| | **Memento undo** | **Command undo** |
|---|---|---|
| Stores | **Full/partial state snapshot** | The **operation** and how to reverse it |
| Memory | Higher (snapshots) | Lower (deltas) |
| Complexity | Simple, always correct | Need an inverse for every operation |
| Best for | Hard-to-invert operations, small state | Many fine-grained edits |

> 🟩 Commonly **combined**: Command stores a Memento of the state it changed. 🟨 Large snapshots are costly — use incremental/copy-on-write snapshots (Q70).

**TL;DR:** Memento saves an opaque snapshot of an object's state (without exposing internals) so it can be restored later — the basis of save points and undo, when inverting operations is hard.

**Key mappings:**
- `Originator` → creates/restores; `Memento` → opaque snapshot; `Caretaker` → stores history
- `Encapsulation` → `friend` class / private ctor
- `vs Command` → snapshot vs inverse operation
- `Use` → undo, checkpoints, transactions, game saves

---

### Q27: Explain the Flyweight pattern. Show a C++ example that reduces memory usage.

**Polished answer:**

**Intent:** Use **sharing** to support a very large number of fine-grained objects efficiently by separating their state:

- **Intrinsic state** — context-independent, **shared** and immutable (tree species, texture, font glyph shape).
- **Extrinsic state** — context-dependent, **passed in or stored outside** (x/y position, size).

A **Flyweight Factory** returns an existing shared flyweight if one with the same intrinsic state exists.

```cpp
#include <iostream>
#include <memory>
#include <string>
#include <unordered_map>
#include <vector>

struct TreeType {                                           // Flyweight: intrinsic, heavy, immutable
    std::string name, color, texture;                       // imagine a 2 MB texture here
    void draw(int x, int y) const { std::cout << name << " at (" << x << "," << y << ")\n"; }
};

class TreeTypeFactory {                                     // Flyweight Factory
    std::unordered_map<std::string, std::shared_ptr<const TreeType>> cache_;
public:
    std::shared_ptr<const TreeType> get(const std::string& name, const std::string& color, const std::string& tex) {
        auto& slot = cache_[name + "|" + color + "|" + tex];
        if (!slot) slot = std::make_shared<const TreeType>(TreeType{name, color, tex});
        return slot;
    }
    std::size_t distinctTypes() const { return cache_.size(); }
};

struct Tree {                                               // context: extrinsic state + pointer to flyweight
    int x, y;
    std::shared_ptr<const TreeType> type;
    void draw() const { type->draw(x, y); }
};

int main() {
    TreeTypeFactory factory;
    std::vector<Tree> forest;
    for (int i = 0; i < 100000; ++i)
        forest.push_back({i % 500, i / 500, factory.get(i % 2 ? "Oak" : "Pine", "green", "bark.png")});
    std::cout << "Trees: " << forest.size() << ", heavy TreeType objects: " << factory.distinctTypes() << '\n';  // 100000 vs 2
    forest[0].draw();
}
```

**Where seen:** text editors (one glyph object per character *shape*), game particles/tiles, string interning, `std::shared_ptr` caches, icon caches, Java `Integer` cache.

> 🟩 Huge memory savings. 🟨 More complexity; trades **CPU for RAM** (lookups); flyweights must be **immutable** (shared mutable state = bugs) and thread-safe.

**TL;DR:** Flyweight shares the heavy, immutable *intrinsic* data of many similar objects through a factory/cache, and keeps the small *extrinsic* data outside — turning millions of objects into a few shared ones plus lightweight contexts.

**Key mappings:**
- `Intrinsic` → shared; `Extrinsic` → per object
- `Factory + cache` → `unordered_map` of `shared_ptr<const T>`
- `Immutable` → must-have for shared objects
- `Use` → text glyphs, tiles, particles, string interning

---

### Q28: Explain the Bridge pattern. How does it differ from Adapter and Strategy? Show C++ code.

**Polished answer:**

**Intent:** **Decouple an abstraction from its implementation** so the two can vary **independently**. It prevents the *N × M* class explosion (e.g., 3 shapes × 3 renderers = 9 classes becomes 3 + 3).

**Roles:** `Abstraction` (high-level, holds a reference to the implementor), `RefinedAbstraction`, `Implementor` (low-level interface), `ConcreteImplementor`.

```cpp
#include <iostream>

// ---- Implementor hierarchy (HOW to draw) ----
struct Renderer {
    virtual ~Renderer() = default;
    virtual void renderCircle(double r) const = 0;
    virtual void renderRect(double w, double h) const = 0;
};
struct VectorRenderer : Renderer {
    void renderCircle(double r) const override { std::cout << "Vector circle r=" << r << '\n'; }
    void renderRect(double w, double h) const override { std::cout << "Vector rect " << w << "x" << h << '\n'; }
};
struct RasterRenderer : Renderer {
    void renderCircle(double r) const override { std::cout << "Pixels for circle r=" << r << '\n'; }
    void renderRect(double w, double h) const override { std::cout << "Pixels for rect " << w << "x" << h << '\n'; }
};

// ---- Abstraction hierarchy (WHAT to draw) ----
class Shape {
protected:
    const Renderer& renderer_;                              // the "bridge"
public:
    explicit Shape(const Renderer& r) : renderer_(r) {}
    virtual ~Shape() = default;
    virtual void draw() const = 0;
};
class Circle : public Shape {
    double r_;
public:
    Circle(const Renderer& rend, double r) : Shape(rend), r_(r) {}
    void draw() const override { renderer_.renderCircle(r_); }
};
class Rectangle : public Shape {
    double w_, h_;
public:
    Rectangle(const Renderer& rend, double w, double h) : Shape(rend), w_(w), h_(h) {}
    void draw() const override { renderer_.renderRect(w_, h_); }
};

int main() {
    VectorRenderer vec; RasterRenderer ras;
    Circle(vec, 2).draw();
    Circle(ras, 2).draw();
    Rectangle(vec, 3, 4).draw();
    Rectangle(ras, 3, 4).draw();         // new renderer or shape = ONE new class, not many
}
```

| | **Bridge** | **Adapter** | **Strategy** |
|---|---|---|---|
| When designed | **Up-front**, to let two hierarchies evolve | **After the fact**, to reconcile incompatible interfaces | Up-front, to swap an algorithm |
| Structure | Abstraction hierarchy + implementor hierarchy | Wrapper | Context + algorithm family |
| Focus | Structure / decoupling | Interface compatibility | Behaviour |

*(Structurally Bridge ≈ Strategy; the difference is intent and the presence of two hierarchies.)* The **PIMPL idiom** (Q21) is Bridge applied to compilation firewalls.

**TL;DR:** Bridge splits a class into an *abstraction* and an *implementation* hierarchy connected by composition, so both can be extended independently and N×M subclasses become N+M.

**Key mappings:**
- `Abstraction` → `Shape`; `Implementor` → `Renderer`
- `Bridge` → the reference/pointer between them
- `Solves` → class explosion
- `Examples` → drivers, UI toolkits across platforms, PIMPL
- `vs Adapter` → planned decoupling vs after-the-fact fix

---

### Q29: Explain the Object Pool pattern. Implement a thread-safe pool in C++ using RAII.

**Polished answer:**

**Intent:** Keep a set of **initialized, reusable objects** ready, so clients *borrow and return* them instead of paying repeated creation/destruction cost. Use for objects that are **expensive to create** or **limited in number**: DB connections, threads, sockets, large buffers, GPU resources.

**Key design points:** (1) **RAII handle** that returns the object automatically; (2) **reset** the object state on return; (3) define behaviour when empty (block, create more, or fail); (4) the pool must **outlive** all handles; (5) thread safety.

```cpp
#include <functional>
#include <iostream>
#include <memory>
#include <mutex>
#include <vector>

template <class T>
class ObjectPool {
    std::vector<std::unique_ptr<T>> free_;
    std::mutex m_;
public:
    using Handle = std::unique_ptr<T, std::function<void(T*)>>;   // returns object to pool on destruction

    Handle acquire() {
        std::unique_ptr<T> obj;
        {
            std::lock_guard<std::mutex> g(m_);
            if (!free_.empty()) { obj = std::move(free_.back()); free_.pop_back(); }
        }
        if (!obj) obj = std::make_unique<T>();                // grow on demand (could cap or block instead)
        return Handle(obj.release(), [this](T* p) {
            std::lock_guard<std::mutex> g(m_);
            free_.emplace_back(p);                            // give it back (reset state here if needed)
        });
    }
    std::size_t idle() { std::lock_guard<std::mutex> g(m_); return free_.size(); }
};

struct Connection {
    Connection() { std::cout << "(expensive) connection created\n"; }
    void query(const char* q) { std::cout << "run: " << q << '\n'; }
};

int main() {
    ObjectPool<Connection> pool;
    {
        auto c = pool.acquire();
        c->query("SELECT 1");
    }                                                         // auto-returned here
    {
        auto c = pool.acquire();                              // reused: no new construction message
        c->query("SELECT 2");
    }
    std::cout << "idle in pool: " << pool.idle() << '\n';
}
```

> 🟨 **Pitfalls:** leaking state between users (reset on return), pool exhaustion/deadlock, handles outliving the pool, stale/broken connections (validate before reuse). With modern allocators, pooling cheap objects can be *slower* — pool only what is genuinely expensive. Related: Thread Pool (Q37), Flyweight (Q27).

**TL;DR:** Object Pool recycles expensive objects: `acquire()` returns an RAII handle whose destructor puts the object back. Reset state on return, make it thread-safe, and ensure the pool outlives its handles.

**Key mappings:**
- `acquire/release` → RAII handle with custom deleter
- `Thread safety` → mutex around free list
- `Use` → DB connections, threads, buffers
- `Risks` → state leakage, exhaustion, dangling pool

---

### Q30: What is type erasure in C++? Implement a small `Drawable` type-erased wrapper (Concept/Model idiom) and compare with inheritance.

**Polished answer:**

**Type erasure** lets you treat **unrelated types that share a "shape" (same member functions)** uniformly at runtime **without requiring a common base class**, while keeping value semantics. The static type is *erased* behind a uniform interface. `std::function`, `std::any`, `std::shared_ptr`'s deleter are all type-erased.

**Idiom: External polymorphism / Concept–Model** — an internal abstract `Concept`, a templated `Model<T>` that wraps the user's object and forwards to it, and a non-template outer class owning `unique_ptr<Concept>`.

```cpp
#include <iostream>
#include <memory>
#include <type_traits>
#include <vector>

class Drawable {
    struct Concept {                                        // the erased interface
        virtual ~Concept() = default;
        virtual void draw() const = 0;
        virtual std::unique_ptr<Concept> clone() const = 0;
    };
    template <class T>
    struct Model final : Concept {                          // adapts any T that has draw()
        T obj;
        explicit Model(T o) : obj(std::move(o)) {}
        void draw() const override { obj.draw(); }
        std::unique_ptr<Concept> clone() const override { return std::make_unique<Model>(*this); }
    };
    std::unique_ptr<Concept> p_;
public:
    template <class T, class = std::enable_if_t<!std::is_same_v<std::decay_t<T>, Drawable>>>
    Drawable(T o) : p_(std::make_unique<Model<T>>(std::move(o))) {}
    Drawable(const Drawable& o) : p_(o.p_->clone()) {}     // value semantics: deep copy
    Drawable(Drawable&&) noexcept = default;
    Drawable& operator=(Drawable o) noexcept { p_ = std::move(o.p_); return *this; }
    void draw() const { p_->draw(); }
};

// Unrelated types: NO common base class, NO virtual functions
struct Circle { void draw() const { std::cout << "Circle\n"; } };
struct Square { void draw() const { std::cout << "Square\n"; } };
struct LegacyIcon { void draw() const { std::cout << "Icon (third-party)\n"; } };

int main() {
    std::vector<Drawable> scene;
    scene.push_back(Circle{});
    scene.push_back(Square{});
    scene.push_back(LegacyIcon{});
    for (const auto& d : scene) d.draw();
}
```

| | Inheritance (`Base*`) | Type erasure |
|---|---|---|
| Needs common base | ✅ Yes (intrusive) | ❌ No (non-intrusive) |
| Works with 3rd-party/primitive types | ❌ | ✅ |
| Value semantics (copyable) | Awkward (slicing, clone) | ✅ Natural |
| Cost | virtual call | virtual call + heap (small-buffer optimization can avoid it) |

**TL;DR:** Type erasure wraps any type that "quacks" the right way behind a stable runtime interface (Concept/Model), giving runtime polymorphism with value semantics and no inheritance requirement. `std::function`, `std::any`, `std::shared_ptr` use it.

**Key mappings:**
- `Concept` → abstract interface; `Model<T>` → adapter template; outer class → value wrapper
- `Duck typing` → at runtime via virtual calls
- `Std examples` → `std::function`, `std::any`, `shared_ptr` deleter
- `Cost` → heap allocation + indirection (SBO mitigates)

---

### Q31: What is Policy-Based Design? Show how templates implement Strategy at compile time.

**Polished answer:**

**Policy-based design** (popularised by Alexandrescu's *Modern C++ Design*) builds a class from **orthogonal, interchangeable behaviours (policies)** passed as **template parameters**. It is **compile-time Strategy**: the compiler inlines the chosen policy, so there is **zero runtime overhead** and no virtual functions.

**Policy requirements:** a class that provides the expected member functions (the policy's *interface* is implicit in C++17, explicit with C++20 `concepts`).

```cpp
#include <iostream>
#include <mutex>

// ----- Threading policies -----
struct NoLock {
    void lock() {}
    void unlock() {}
};
struct MutexLock {
    void lock()   { m_.lock(); }
    void unlock() { m_.unlock(); }
private:
    std::mutex m_;
};

// ----- Host class configured by a policy -----
template <class LockPolicy = NoLock>
class Counter {
    LockPolicy lock_;
    long n_ = 0;
public:
    void inc() { std::lock_guard<LockPolicy> g(lock_); ++n_; }
    long get() { std::lock_guard<LockPolicy> g(lock_); return n_; }
};

// ----- Another policy example: output formatting -----
struct PlainFormat { static std::string fmt(int v) { return std::to_string(v); } };
struct HexFormat   { static std::string fmt(int v) { char b[32]; std::snprintf(b, sizeof b, "0x%x", v); return b; } };

template <class Format>
struct Printer { void print(int v) const { std::cout << Format::fmt(v) << '\n'; } };

int main() {
    Counter<> single;                       // single-threaded: lock calls compile away
    Counter<MutexLock> shared;              // thread-safe version of the same class
    single.inc(); shared.inc();
    std::cout << single.get() << ' ' << shared.get() << '\n';
    Printer<PlainFormat>().print(255);
    Printer<HexFormat>().print(255);
}
```

**Standard library examples:** `std::unique_ptr<T, Deleter>`, `std::vector<T, Allocator>`, `std::map<K, V, Compare>`, `std::basic_string<Char, Traits>`.

| | Runtime Strategy (virtual) | Policy (template) |
|---|---|---|
| Choice made | Runtime | Compile time |
| Overhead | Virtual call | None (inlined) |
| Swappable at runtime | ✅ | ❌ |
| Binary size | Smaller | Larger (one instantiation per combination) |

> 🟨 Cons: code bloat, long error messages, policy classes must be in headers. Use C++20 `concept` to document the required interface.

**TL;DR:** Policy-based design = Strategy via template parameters: choose behaviours (locking, allocation, formatting) at compile time with zero runtime cost, at the price of flexibility and compile-time complexity.

**Key mappings:**
- `Policy` → template parameter with required member functions
- `Host class` → configured by policies (`Counter<MutexLock>`)
- `STL` → `Allocator`, `Compare`, `Deleter`, `Traits`
- `vs Strategy` → compile-time vs runtime

---

### Q32: Explain the Null Object pattern. How does it remove `nullptr` checks?

**Polished answer:**

**Intent:** Provide an object with **neutral ("do nothing") behaviour** that implements the expected interface, instead of using `nullptr` to represent "absence". Clients call it uniformly; **no `if (ptr)` checks**.

```cpp
#include <iostream>
#include <memory>
#include <string>

struct ILogger {
    virtual ~ILogger() = default;
    virtual void log(const std::string& msg) = 0;
};
struct ConsoleLogger : ILogger {
    void log(const std::string& m) override { std::cout << "LOG: " << m << '\n'; }
};
struct NullLogger : ILogger {                               // Null Object: safe no-op
    void log(const std::string&) override {}
};

class Service {
    std::shared_ptr<ILogger> logger_;
public:
    explicit Service(std::shared_ptr<ILogger> l = std::make_shared<NullLogger>()) : logger_(std::move(l)) {}
    void run() {
        logger_->log("run() called");                       // never null, no check needed
        std::cout << "working...\n";
    }
};

int main() {
    Service quiet;                                          // default: logs nothing
    Service loud(std::make_shared<ConsoleLogger>());
    quiet.run();
    loud.run();
}
```

**Alternatives & comparison**

| Option | Use when |
|---|---|
| **Null Object** | A harmless default behaviour exists (logger, empty iterator, guest user, no-op command) |
| `std::optional<T>` | A value may be absent and the **caller must decide** what to do |
| `nullptr` + check | Interfacing with C APIs |
| Exceptions | Absence is an error |

> 🟨 **Pitfall:** it can **hide bugs** (silent no-ops) — don't use it when absence should be flagged. Null Objects are typically stateless → make them singletons/flyweights.

**TL;DR:** Null Object is a do-nothing implementation of an interface used as a safe default, removing null checks and simplifying client code. Use `std::optional` when absence must be handled explicitly.

**Key mappings:**
- `NullLogger` → no-op implementing `ILogger`
- `Default argument` → Null Object instead of `nullptr`
- `vs optional` → default behaviour vs explicit absence
- `Removes` → scattered `if (ptr != nullptr)`

---

### Q33: Explain the Interpreter pattern. Build a small expression evaluator in C++.

**Polished answer:**

**Intent:** Given a **language**, define a representation for its **grammar** plus an interpreter that uses the representation to evaluate sentences. Each grammar rule becomes a **class**; a sentence is an **abstract syntax tree (AST)** built using **Composite**, evaluated recursively.

**Roles:** `AbstractExpression` (`interpret/eval`), `TerminalExpression` (numbers, variables), `NonTerminalExpression` (operators, containing sub-expressions), `Context` (variables).

**Use when:** the grammar is **small and stable** (rule engines, search filters, config expressions, simple DSLs). For complex grammars use a parser generator (ANTLR, Bison).

```cpp
#include <cctype>
#include <iostream>
#include <map>
#include <memory>
#include <sstream>
#include <stack>
#include <stdexcept>
#include <string>

using Env = std::map<std::string, double>;                  // Context: variable bindings

struct Expr {
    virtual ~Expr() = default;
    virtual double eval(const Env& env) const = 0;
};
using ExprPtr = std::unique_ptr<Expr>;

struct Num : Expr {                                         // Terminal
    double v;
    explicit Num(double x) : v(x) {}
    double eval(const Env&) const override { return v; }
};
struct Var : Expr {                                         // Terminal
    std::string name;
    explicit Var(std::string n) : name(std::move(n)) {}
    double eval(const Env& env) const override { return env.at(name); }
};
struct Add : Expr {                                         // Non-terminal
    ExprPtr l, r;
    Add(ExprPtr a, ExprPtr b) : l(std::move(a)), r(std::move(b)) {}
    double eval(const Env& e) const override { return l->eval(e) + r->eval(e); }
};
struct Mul : Expr {                                         // Non-terminal
    ExprPtr l, r;
    Mul(ExprPtr a, ExprPtr b) : l(std::move(a)), r(std::move(b)) {}
    double eval(const Env& e) const override { return l->eval(e) * r->eval(e); }
};

// Parse Reverse-Polish notation ("x 3 + 2 *") into an AST using a stack
ExprPtr parseRPN(const std::string& text) {
    std::stack<ExprPtr> st;
    std::istringstream in(text);
    std::string tok;
    while (in >> tok) {
        if (tok == "+" || tok == "*") {
            if (st.size() < 2) throw std::runtime_error("malformed expression");
            ExprPtr r = std::move(st.top()); st.pop();
            ExprPtr l = std::move(st.top()); st.pop();
            if (tok == "+") st.push(std::make_unique<Add>(std::move(l), std::move(r)));
            else            st.push(std::make_unique<Mul>(std::move(l), std::move(r)));
        } else if (std::isdigit(static_cast<unsigned char>(tok[0]))) {
            st.push(std::make_unique<Num>(std::stod(tok)));
        } else {
            st.push(std::make_unique<Var>(tok));
        }
    }
    if (st.size() != 1) throw std::runtime_error("malformed expression");
    return std::move(st.top());
}

int main() {
    ExprPtr ast = parseRPN("x 3 + 2 *");                    // (x + 3) * 2
    Env env{{"x", 4.0}};
    std::cout << ast->eval(env) << '\n';                    // 14
    env["x"] = 10;
    std::cout << ast->eval(env) << '\n';                    // 26
}
```

> 🟩 Easy to extend grammar (new class per rule). 🟨 Class explosion for big grammars; poor performance (tree walking); combine with **Visitor** (Q23) to add operations (print, optimize) without touching nodes.

**TL;DR:** Interpreter models each grammar rule as a class and evaluates a sentence by walking its AST (a Composite). It fits small, stable DSLs; use parser generators for anything large.

**Key mappings:**
- `Terminal` → `Num`, `Var`; `Non-terminal` → `Add`, `Mul`
- `Context` → variable map `Env`
- `AST` → Composite tree; `eval()` → recursive interpretation
- `Use` → rule engines, filters, query/DSL evaluators

---

### Q34: How do you build a self-registering (registry-based) factory in C++ so new types can be added without editing the factory?

**Polished answer:**

**Problem:** A simple factory with `if/else` violates the **Open/Closed Principle** — each new product forces you to edit the factory.

**Solution:** A **registry** (`map<string, creator-function>`) + each concrete class **registers itself** at program start through a static object. The factory never mentions concrete classes.

```cpp
#include <functional>
#include <iostream>
#include <memory>
#include <string>
#include <unordered_map>

struct Shape {
    virtual ~Shape() = default;
    virtual void draw() const = 0;
};

class ShapeFactory {
public:
    using Creator = std::function<std::unique_ptr<Shape>()>;
    static ShapeFactory& instance() { static ShapeFactory f; return f; }   // Meyers singleton avoids init-order fiasco

    bool registerType(const std::string& key, Creator c) { return map_.emplace(key, std::move(c)).second; }
    std::unique_ptr<Shape> create(const std::string& key) const {
        auto it = map_.find(key);
        return it == map_.end() ? nullptr : it->second();
    }
private:
    std::unordered_map<std::string, Creator> map_;
};

// Helper macro: defines a static bool whose initializer registers the class
#define REGISTER_SHAPE(KEY, TYPE) \
    namespace { [[maybe_unused]] const bool reg_##TYPE = ShapeFactory::instance().registerType( \
        KEY, [] { return std::make_unique<TYPE>(); }); }

// ---- these could live in separate .cpp files; the factory is never edited ----
struct Circle : Shape { void draw() const override { std::cout << "Circle\n"; } };
REGISTER_SHAPE("circle", Circle)

struct Square : Shape { void draw() const override { std::cout << "Square\n"; } };
REGISTER_SHAPE("square", Square)

int main() {
    for (const char* k : {"circle", "square", "hexagon"}) {
        if (auto s = ShapeFactory::instance().create(k)) s->draw();
        else std::cout << "unknown shape: " << k << '\n';
    }
}
```

> 🟨 **Pitfalls:** (1) **Static libraries:** the linker may drop an object file whose symbols seem unused, so the registration never runs → link with `--whole-archive` or use explicit registration. (2) Registration order across translation units is unspecified → the registry must be a function-local static (as above). (3) Duplicate keys → check the return value of `emplace`.
> 🟦 Generalised, variadic version in Q94; plugin loading with `dlopen` in Q47.

**TL;DR:** A registry factory maps string keys to creator lambdas, and each product self-registers via a static initializer, so adding a type means adding a file — no edits to the factory (OCP). Beware static-library dead-stripping and init order.

**Key mappings:**
- `Registry` → `unordered_map<string, std::function<unique_ptr<Base>()>>`
- `Self-registration` → static object / macro
- `Init order` → function-local static (Meyers)
- `Used by` → plugins, serializers, test frameworks (gtest registration)

---

### Q35: Strategy vs State vs Command vs Template Method (and Bridge) — how do you differentiate patterns with similar class diagrams?

**Polished answer:**

Many behavioural patterns share the same skeleton ("an object delegates to another object/interface"). **Intent and who drives the change** distinguish them.

| Pattern | Core idea | Who chooses / changes? | Knows about others? | Mechanism |
|---|---|---|---|---|
| **Strategy** | Interchangeable **algorithms** | **Client** picks it | Strategies are independent | Composition |
| **State** | Behaviour changes with **internal state** | **The object/states** switch themselves | States know successor states | Composition |
| **Command** | **Request as an object** (queue, log, undo) | Client builds, invoker runs later | Command knows receiver | Composition |
| **Template Method** | Fixed algorithm **skeleton**, variable steps | Chosen by **subclassing** | Base calls derived hooks | **Inheritance** |
| **Bridge** | Two hierarchies vary **independently** | Designer, up-front | Abstraction holds implementor | Composition |
| **Observer** | **Notify** dependents on change | Subject triggers | Subject knows only the interface | Composition |
| **Chain of Resp.** | Request travels along handlers | Handlers decide | Each knows `next` | Composition |

**One line each in C++:**

```cpp
// Strategy:  the CLIENT injects an algorithm
cart.setStrategy(std::make_unique<UpiPayment>());

// State:     the object changes its OWN behaviour by moving to another state
void Playing::pause(Player& p) { p.setState(Paused::get()); }

// Command:   a request becomes an object you can queue/undo
queue.push(std::make_unique<InsertCommand>(doc, 0, "Hi"));

// Template Method: base class fixes the order; subclass fills in steps
void exportData() { open(); writeBody(); close(); }   // writeBody() is virtual

// Observer:  one-to-many notification
subject.notify("price", 101.5);
```

**Diagnostic questions to ask yourself**
1. *Does the object switch behaviour by itself as it runs?* → **State**
2. *Does the caller pick between equivalent algorithms?* → **Strategy**
3. *Do I need to store/delay/undo an action?* → **Command**
4. *Is the order of steps fixed and only details vary?* → **Template Method**
5. *Do I need to broadcast an event?* → **Observer**

> 🟦 **Interview tip:** Say "same structure, different intent" — then give the *diagnostic question*, not just definitions.

**TL;DR:** Strategy = client-chosen algorithm; State = self-changing behaviour; Command = request as object; Template Method = inheritance-based skeleton; Observer = broadcast. Distinguish by intent and who triggers the change.

**Key mappings:**
- `Strategy` → algorithm swap (external)
- `State` → behaviour swap (internal)
- `Command` → request object (undo/queue)
- `Template Method` → inheritance skeleton
- `Bridge` → decoupled hierarchies

---

### Q36: Implement the Producer–Consumer pattern in C++ with a bounded blocking queue.

**Polished answer:**

**Problem:** One or more **producer** threads generate work; one or more **consumer** threads process it. A **bounded thread-safe queue** decouples their speeds and applies **back-pressure** (producers block when full; consumers block when empty).

**Primitives:** `std::mutex` + two `std::condition_variable`s (`notEmpty`, `notFull`) + predicate waits (guards against **spurious wakeups**). A `close()` flag enables graceful shutdown.

```cpp
#include <condition_variable>
#include <iostream>
#include <mutex>
#include <optional>
#include <queue>
#include <thread>

template <class T>
class BlockingQueue {
    std::queue<T> q_;
    std::mutex m_;
    std::condition_variable notEmpty_, notFull_;
    std::size_t cap_;
    bool closed_ = false;
public:
    explicit BlockingQueue(std::size_t cap) : cap_(cap) {}

    bool push(T v) {                                        // blocks while full; false if closed
        std::unique_lock<std::mutex> lk(m_);
        notFull_.wait(lk, [&] { return q_.size() < cap_ || closed_; });
        if (closed_) return false;
        q_.push(std::move(v));
        notEmpty_.notify_one();
        return true;
    }
    std::optional<T> pop() {                                // blocks while empty; nullopt when closed AND drained
        std::unique_lock<std::mutex> lk(m_);
        notEmpty_.wait(lk, [&] { return !q_.empty() || closed_; });
        if (q_.empty()) return std::nullopt;
        T v = std::move(q_.front());
        q_.pop();
        notFull_.notify_one();
        return v;
    }
    void close() {
        { std::lock_guard<std::mutex> g(m_); closed_ = true; }
        notEmpty_.notify_all();
        notFull_.notify_all();
    }
};

int main() {
    BlockingQueue<int> q(4);
    std::thread producer([&] {
        for (int i = 1; i <= 10; ++i) q.push(i);
        q.close();                                          // signal "no more items"
    });
    long sum = 0;
    std::thread consumer([&] {
        while (auto v = q.pop()) sum += *v;                 // exits when closed and empty
    });
    producer.join(); consumer.join();
    std::cout << "sum = " << sum << '\n';                   // 55
}
```

> 🟨 **Pitfalls:** `wait` without a predicate (lost/spurious wakeups); notifying while holding the lock unnecessarily; forgetting shutdown (consumers block forever); unbounded queues (memory blow-up). For max throughput consider lock-free/SPSC ring buffers.

**TL;DR:** Producer–Consumer uses a bounded queue guarded by a mutex and two condition variables to decouple threads and provide back-pressure; always wait with a predicate and provide a `close()` for clean shutdown.

**Key mappings:**
- `Bounded queue` → back-pressure
- `condition_variable + predicate` → no spurious-wakeup bugs
- `close()` → graceful termination
- `Used by` → thread pools (Q37), async logging (Q25), pipelines

---

### Q37: Implement a Thread Pool in C++ (Worker/Thread-Pool pattern). How does `submit` return a `std::future`?

**Polished answer:**

**Intent:** Create a fixed set of **worker threads once** and feed them tasks through a **queue**, avoiding the cost (and unbounded count) of creating a thread per task.

**Design:** workers loop: *wait for task → run it*. `submit(f, args...)` wraps the callable in a `std::packaged_task`, pushes a type-erased `std::function<void()>` to the queue, and returns the task's `std::future`. The destructor sets a `stop` flag, wakes workers, and **joins** them (RAII).

```cpp
#include <condition_variable>
#include <functional>
#include <future>
#include <iostream>
#include <memory>
#include <mutex>
#include <queue>
#include <stdexcept>
#include <thread>
#include <type_traits>
#include <vector>

class ThreadPool {
    std::vector<std::thread> workers_;
    std::queue<std::function<void()>> tasks_;
    std::mutex m_;
    std::condition_variable cv_;
    bool stop_ = false;
public:
    explicit ThreadPool(std::size_t n) {
        for (std::size_t i = 0; i < n; ++i)
            workers_.emplace_back([this] {
                for (;;) {
                    std::function<void()> task;
                    {
                        std::unique_lock<std::mutex> lk(m_);
                        cv_.wait(lk, [this] { return stop_ || !tasks_.empty(); });
                        if (stop_ && tasks_.empty()) return;        // drain remaining tasks, then exit
                        task = std::move(tasks_.front());
                        tasks_.pop();
                    }
                    task();                                          // run OUTSIDE the lock
                }
            });
    }

    template <class F, class... Args>
    auto submit(F&& f, Args&&... args) -> std::future<std::invoke_result_t<F, Args...>> {
        using R = std::invoke_result_t<F, Args...>;
        auto task = std::make_shared<std::packaged_task<R()>>(
            std::bind(std::forward<F>(f), std::forward<Args>(args)...));
        std::future<R> fut = task->get_future();
        {
            std::lock_guard<std::mutex> lk(m_);
            if (stop_) throw std::runtime_error("submit on stopped pool");
            tasks_.emplace([task] { (*task)(); });
        }
        cv_.notify_one();
        return fut;
    }

    ~ThreadPool() {
        { std::lock_guard<std::mutex> lk(m_); stop_ = true; }
        cv_.notify_all();
        for (auto& w : workers_) w.join();
    }
};

int main() {
    ThreadPool pool(4);
    std::vector<std::future<int>> results;
    for (int i = 1; i <= 8; ++i)
        results.push_back(pool.submit([](int x) { return x * x; }, i));
    for (auto& r : results) std::cout << r.get() << ' ';              // 1 4 9 16 25 36 49 64
    std::cout << '\n';
}
```

**Design discussion points:** pool size = `std::thread::hardware_concurrency()` for CPU-bound work (more for I/O-bound); **work stealing** (per-thread deques) reduces contention; exceptions thrown in tasks propagate through the future; **never block a worker waiting on another task in the same pool** (deadlock); task priorities → `priority_queue` (Q95).

**TL;DR:** A thread pool keeps N long-lived workers pulling tasks from a mutex/condvar-protected queue; `submit` returns a `std::future` through `packaged_task`; RAII destructor drains and joins.

**Key mappings:**
- `Workers` → threads looping on a queue
- `submit` → `packaged_task` + `future`
- `Shutdown` → stop flag + `notify_all` + join
- `Pitfall` → blocking tasks that wait on the same pool
- `Related` → Producer–Consumer (Q36), Active Object (Q69)

---

### Q38: Explain the Reactor pattern (event loop) and sketch a minimal C++ implementation.

**Polished answer:**

**Intent:** Handle **many concurrent I/O sources in a single thread** by **demultiplexing events** (`select/poll/epoll/kqueue`) and **dispatching** each ready event to a registered handler. Used by **nginx, Redis, Node.js, libuv, Boost.Asio, Netty**.

**Components**

| Component | Responsibility |
|---|---|
| **Handle** | OS resource (socket / file descriptor) |
| **Synchronous Event Demultiplexer** | Blocks until a handle is ready (`epoll_wait`, `poll`) |
| **Event Handler** | Callback interface for a handle |
| **Reactor** | Registers handlers, runs the loop: *wait → dispatch* |

**Reactor vs Proactor:** Reactor notifies you when a handle is **ready** (you then do the read/write); Proactor (Windows IOCP, `io_uring`, Asio) notifies you when the I/O operation has **completed**.

```cpp
#include <functional>
#include <iostream>
#include <poll.h>
#include <string>
#include <unistd.h>
#include <unordered_map>
#include <vector>

class Reactor {
    std::unordered_map<int, std::function<void(int)>> handlers_;   // fd -> callback
    bool running_ = true;
public:
    void add(int fd, std::function<void(int)> cb) { handlers_[fd] = std::move(cb); }
    void remove(int fd) { handlers_.erase(fd); }
    void stop() { running_ = false; }

    void run() {
        while (running_ && !handlers_.empty()) {
            std::vector<pollfd> fds;
            for (const auto& kv : handlers_) fds.push_back(pollfd{kv.first, POLLIN, 0});
            int n = ::poll(fds.data(), fds.size(), 1000);           // 1) demultiplex: block until ready
            if (n <= 0) continue;
            for (const auto& p : fds) {                              // 2) dispatch to handlers
                if (!(p.revents & POLLIN)) continue;
                auto it = handlers_.find(p.fd);
                if (it == handlers_.end()) continue;
                auto cb = it->second;                                // copy: handler may remove itself
                cb(p.fd);
            }
        }
    }
};

int main() {
    Reactor r;
    r.add(STDIN_FILENO, [&](int fd) {
        char buf[256];
        ssize_t n = ::read(fd, buf, sizeof buf - 1);
        if (n <= 0) { r.stop(); return; }
        buf[n] = '\0';
        std::string line(buf);
        std::cout << "got: " << line;
        if (line.rfind("quit", 0) == 0) r.stop();
    });
    std::cout << "type text (or 'quit'):\n";
    r.run();
}
```

> 🟩 No thread-per-connection → scales to 10k+ connections, no locks between handlers. 🟨 **Handlers must never block** (one slow handler stalls everyone); CPU-heavy work should be offloaded to a thread pool (Q37); one loop = one core (run one reactor per core, "multi-reactor"). Prefer **`epoll`** (O(1) readiness) over `poll`/`select` (O(n)) for many fds.

**TL;DR:** Reactor = one thread waits on many I/O sources (`epoll`) and dispatches ready events to handlers. It scales to many connections as long as handlers never block; offload heavy work to a thread pool.

**Key mappings:**
- `Demultiplexer` → `select/poll/epoll`
- `Handler` → callback per fd
- `Reactor` → ready-notification; `Proactor` → completion-notification
- `Used by` → nginx, Redis, libuv, Asio

---

### Q39: What are common anti-patterns and design smells? How do you refactor them?

**Polished answer:**

An **anti-pattern** is a commonly used "solution" that looks reasonable but produces **more problems than it solves**. Knowing them shows design maturity.

| Anti-pattern / smell | What it looks like | Why it hurts | Refactor to |
|---|---|---|---|
| 🟥 **God Object / Blob** | One class does everything (1000+ lines) | Violates SRP; untestable | Split by responsibility, Facade for the API |
| 🟥 **Singleton abuse / global state** | Everything calls `Manager::instance()` | Hidden dependencies, hard to test, hidden coupling | Dependency Injection (Q19) |
| 🟥 **Spaghetti code** | Tangled control flow, no structure | Unmaintainable | Extract functions/classes, apply patterns |
| **Golden Hammer** | Using the one familiar pattern/tool for everything | Wrong fit | Choose by forces (Q24) |
| **Over-engineering** | Factories of factories for 2 cases | Complexity, YAGNI | Simplest thing that works |
| **Premature optimization** | Micro-tuning before measuring | Complex code, no gain | Profile first |
| **Copy-paste programming** | Duplicated blocks | Bugs fixed in one place only (DRY) | Extract function/template/Template Method |
| **Shotgun surgery** | One change touches many classes | Poor cohesion | Move related behaviour together |
| **Feature envy** | Method uses another class's data more than its own | Misplaced behaviour | Move method (Law of Demeter, Q81) |
| **Anemic domain model** | Classes with only getters/setters; logic elsewhere | Not OO | Move behaviour into the objects |
| **Service Locator** | Classes pull dependencies from a global registry | Hidden dependencies | Constructor injection (Q53) |
| **Circular dependencies** | A includes B includes A | Build/coupling problems | Interfaces, forward declarations (Q90) |
| **Lava Flow** | Dead code nobody dares delete | Confusion | Delete + tests + version control |
| **Primitive obsession** | `int` for money/ID/angle | No type safety | Strong types / value objects |
| **Magic numbers** | `if (x == 42)` | Unreadable | `constexpr` named constants |
| **Raw `new`/`delete`, manual `free`** (C++) | Leaks and double-frees | UB, leaks | RAII / smart pointers (Q9) |
| **Two-phase initialization** | `Foo f; f.init();` | Objects in invalid state | Constructor establishes invariants (Q93) |

**Example — Singleton abuse → DI**

```cpp
// BEFORE: hidden global dependency, untestable
void OrderService::place() { Database::instance().save(order_); Logger::instance().log("saved"); }

// AFTER: explicit dependencies, mockable
class OrderService {
    IDatabase& db_; ILogger& log_;
public:
    OrderService(IDatabase& d, ILogger& l) : db_(d), log_(l) {}
    void place() { db_.save(order_); log_.log("saved"); }
};
```

**TL;DR:** Anti-patterns (God object, singleton abuse, over-engineering, copy-paste, service locator, raw ownership) are tempting shortcuts that raise coupling and cost. Recognize them by smell and refactor with SRP, DI, RAII and appropriate patterns.

**Key mappings:**
- `God Object` → split (SRP); `Singleton abuse` → DI
- `Copy-paste` → DRY via function/template
- `Over-engineering` → YAGNI/KISS
- `Raw new/delete` → RAII
- `Service Locator` → constructor injection

---

### Q40: LLD — Design a Vending Machine in C++ (State pattern).

**Polished answer:**

**Requirements (clarify):** items with code/price/quantity; accept money; select an item; dispense + return change; cancel with refund; handle out-of-stock and insufficient funds.

**Pattern:** **State** — behaviour of `insertMoney / select / cancel` depends on whether the machine is **Idle** (no money) or **HasMoney**. Extension states: `SoldOut`, `OutOfService`, `Dispensing`.

**Class design**

```
VendingMachine (Context) ──> VState (interface)
                               ├── IdleState
                               └── HasMoneyState
Inventory: map<code, Item{name, price, qty}>
```

```cpp
#include <iostream>
#include <map>
#include <string>

struct VendingMachine;
struct VState {
    virtual ~VState() = default;
    virtual void insertMoney(VendingMachine&, int cents) = 0;
    virtual void select(VendingMachine&, int code) = 0;
    virtual void cancel(VendingMachine&) = 0;
};

struct VendingMachine {                                     // Context (kept simple: public data)
    struct Item { std::string name; int price; int qty; };
    std::map<int, Item> items;
    int balance = 0;
    VState* state;

    VendingMachine();
    void addItem(int code, Item it) { items[code] = std::move(it); }
    void insertMoney(int c) { state->insertMoney(*this, c); }
    void select(int code)   { state->select(*this, code); }
    void cancel()           { state->cancel(*this); }
};

struct IdleState : VState {
    static VState& get() { static IdleState s; return s; }
    void insertMoney(VendingMachine& m, int c) override;
    void select(VendingMachine&, int) override { std::cout << "Insert money first\n"; }
    void cancel(VendingMachine&) override      { std::cout << "Nothing to cancel\n"; }
};
struct HasMoneyState : VState {
    static VState& get() { static HasMoneyState s; return s; }
    void insertMoney(VendingMachine& m, int c) override { m.balance += c; std::cout << "Balance: " << m.balance << '\n'; }
    void select(VendingMachine& m, int code) override {
        auto it = m.items.find(code);
        if (it == m.items.end())          { std::cout << "Invalid code\n"; return; }
        auto& item = it->second;
        if (item.qty == 0)                { std::cout << item.name << " is sold out\n"; return; }
        if (m.balance < item.price)       { std::cout << "Need " << item.price - m.balance << " more\n"; return; }
        --item.qty;
        std::cout << "Dispensing " << item.name << ", change " << m.balance - item.price << '\n';
        m.balance = 0;
        m.state = &IdleState::get();                         // transition
    }
    void cancel(VendingMachine& m) override {
        std::cout << "Refund " << m.balance << '\n';
        m.balance = 0;
        m.state = &IdleState::get();
    }
};
void IdleState::insertMoney(VendingMachine& m, int c) {
    m.balance += c;
    std::cout << "Balance: " << m.balance << '\n';
    m.state = &HasMoneyState::get();
}
VendingMachine::VendingMachine() : state(&IdleState::get()) {}

int main() {
    VendingMachine vm;
    vm.addItem(1, {"Cola", 150, 1});
    vm.addItem(2, {"Chips", 100, 5});
    vm.select(1);               // Insert money first
    vm.insertMoney(100);
    vm.select(1);               // Need 50 more
    vm.insertMoney(100);
    vm.select(1);               // Dispense, change 50
    vm.insertMoney(200);
    vm.select(1);               // sold out
    vm.cancel();                // refund 200
}
```

**Extensions:** coin denominations (Strategy for change-making: greedy), payment types (Strategy), maintenance/restock (Admin state), observer for low-stock alerts, thread safety (mutex), persistence of inventory.

**TL;DR:** Model the vending machine with the State pattern (Idle ↔ HasMoney, plus SoldOut/Maintenance), keep inventory in a map, and transitions inside state classes; add Strategy for payment/change and Observer for alerts.

**Key mappings:**
- `Context` → `VendingMachine`; `States` → Idle / HasMoney
- `Transition` → `m.state = &Other::get()`
- `Change-making` → Strategy; `Low stock alert` → Observer
- `Related` → Q11 State pattern

---

### Q41: LLD — Design an Elevator System in C++ (scheduling Strategy + per-elevator state).

**Polished answer:**

**Requirements:** multiple elevators; users press a floor button (hall call) or a destination button; dispatch the *best* elevator; elevators move one floor per tick, stop at requested floors; efficient direction handling (SCAN/LOOK algorithm).

**Patterns**

| Concern | Pattern |
|---|---|
| Which elevator serves a request? | **Strategy** (`ISchedulingStrategy`: nearest, least-loaded, zoned) |
| Elevator movement states (Idle/Up/Down, doors) | **State** |
| Display panels / notifications | **Observer** |
| Button presses | **Command** (queueable requests) |
| Controller access point | **Facade** (`Dispatcher`) |

```cpp
#include <cstdlib>
#include <iostream>
#include <memory>
#include <set>
#include <vector>

enum class Dir { Idle, Up, Down };

class Elevator {
    int id_, floor_ = 0;
    Dir dir_ = Dir::Idle;
    std::set<int> stops_;                                    // sorted unique stop floors (LOOK algorithm)
public:
    explicit Elevator(int id) : id_(id) {}
    int id() const { return id_; }
    int floor() const { return floor_; }
    Dir dir() const { return dir_; }
    std::size_t pending() const { return stops_.size(); }

    void addStop(int f) { if (f != floor_) stops_.insert(f); }

    void step() {                                            // one tick = one floor
        if (stops_.empty()) { dir_ = Dir::Idle; return; }
        if (dir_ == Dir::Idle) dir_ = (*stops_.begin() > floor_) ? Dir::Up : Dir::Down;
        if (dir_ == Dir::Up   && stops_.upper_bound(floor_) == stops_.end())   dir_ = Dir::Down;  // nothing above
        else if (dir_ == Dir::Down && stops_.lower_bound(floor_) == stops_.begin()) dir_ = Dir::Up; // nothing below
        floor_ += (dir_ == Dir::Up) ? 1 : -1;
        if (stops_.erase(floor_)) std::cout << "  Elevator " << id_ << " stops at floor " << floor_ << '\n';
        if (stops_.empty()) dir_ = Dir::Idle;
    }
};

struct ISchedulingStrategy {                                 // Strategy
    virtual ~ISchedulingStrategy() = default;
    virtual Elevator& pick(std::vector<Elevator>& elevators, int floor) = 0;
};
struct NearestElevatorStrategy : ISchedulingStrategy {
    Elevator& pick(std::vector<Elevator>& es, int floor) override {
        Elevator* best = &es.front();
        int bestCost = 1 << 30;
        for (auto& e : es) {
            int cost = std::abs(e.floor() - floor) + 2 * static_cast<int>(e.pending());  // distance + load penalty
            if (cost < bestCost) { bestCost = cost; best = &e; }
        }
        return *best;
    }
};

class Dispatcher {                                           // Facade / Controller
    std::vector<Elevator> elevators_;
    std::unique_ptr<ISchedulingStrategy> strategy_;
public:
    Dispatcher(int n, std::unique_ptr<ISchedulingStrategy> s) : strategy_(std::move(s)) {
        for (int i = 0; i < n; ++i) elevators_.emplace_back(i + 1);
    }
    void request(int floor) {
        Elevator& e = strategy_->pick(elevators_, floor);
        std::cout << "Request floor " << floor << " -> elevator " << e.id() << '\n';
        e.addStop(floor);
    }
    void tick() { for (auto& e : elevators_) e.step(); }
};

int main() {
    Dispatcher d(2, std::make_unique<NearestElevatorStrategy>());
    d.request(5);
    d.request(2);
    d.request(8);
    for (int t = 0; t < 10; ++t) d.tick();
}
```

**Discussion points:** **Concurrency** — requests arrive while elevators move (mutex or an event queue + single-threaded simulation loop); **door/overload/emergency** states; **peak-hour** strategies (zoning, destination dispatch); **fairness/starvation**; **observer** for floor displays; unit-test the strategy with fake elevators.

**TL;DR:** Elevator LLD = `Elevator` (state + sorted stops using LOOK), `Dispatcher` (Facade) + pluggable `SchedulingStrategy`, optional Observer for displays and Command for requests. Mention concurrency, safety states and scheduling trade-offs.

**Key mappings:**
- `Strategy` → which elevator; `State` → Idle/Up/Down/Doors
- `std::set<int>` → ordered stops (LOOK/SCAN)
- `Dispatcher` → Facade; `Request` → Command
- `Extensions` → zoning, priority, maintenance mode

---

### Q42: LLD — Design a Parking Lot in C++.

**Polished answer:**

**Requirements (clarify):** multiple vehicle types (bike, car, truck); spots per type; park → issue ticket; unpark → compute fee; reject when full; pricing may change (hourly, flat, weekend).

**Entities:** `Vehicle type`, `ParkingSpot`, `Ticket`, `ParkingLot`, `IPricing`.

**Patterns:** **Strategy** (pricing and spot-allocation), **Factory** (vehicles/spots), **Singleton or DI** (lot instance), **Observer** (display board of free spots).

```cpp
#include <algorithm>
#include <chrono>
#include <cmath>
#include <iostream>
#include <map>
#include <memory>
#include <optional>
#include <set>
#include <unordered_map>

enum class VType { Bike, Car, Truck };

struct Ticket { int id; int spot; VType type; };

struct IPricing {                                           // Strategy
    virtual ~IPricing() = default;
    virtual double fee(VType t, std::chrono::minutes stayed) const = 0;
};
struct HourlyPricing : IPricing {
    double fee(VType t, std::chrono::minutes stayed) const override {
        double rate = (t == VType::Bike) ? 10 : (t == VType::Car) ? 20 : 40;
        double hours = std::ceil(stayed.count() / 60.0);
        return rate * std::max(1.0, hours);                  // minimum one hour
    }
};

class ParkingLot {
    std::map<VType, std::set<int>> freeSpots_;               // sorted: lowest number = closest to entrance
    std::unordered_map<int, Ticket> active_;
    std::unique_ptr<IPricing> pricing_;
    int nextTicket_ = 1;
public:
    ParkingLot(int bikes, int cars, int trucks, std::unique_ptr<IPricing> p) : pricing_(std::move(p)) {
        int spot = 1;
        for (int i = 0; i < bikes;  ++i) freeSpots_[VType::Bike].insert(spot++);
        for (int i = 0; i < cars;   ++i) freeSpots_[VType::Car].insert(spot++);
        for (int i = 0; i < trucks; ++i) freeSpots_[VType::Truck].insert(spot++);
    }

    std::optional<Ticket> park(VType t) {
        auto& free = freeSpots_[t];
        if (free.empty()) return std::nullopt;               // lot full for this type
        int spot = *free.begin();
        free.erase(free.begin());
        Ticket tk{nextTicket_++, spot, t};
        active_[tk.id] = tk;
        return tk;
    }

    // stayed is passed in so the logic is deterministic and unit-testable (inject a Clock in production)
    std::optional<double> unpark(int ticketId, std::chrono::minutes stayed) {
        auto it = active_.find(ticketId);
        if (it == active_.end()) return std::nullopt;        // invalid/used ticket
        Ticket tk = it->second;
        active_.erase(it);
        freeSpots_[tk.type].insert(tk.spot);
        return pricing_->fee(tk.type, stayed);
    }
    std::size_t freeCount(VType t) { return freeSpots_[t].size(); }
};

int main() {
    ParkingLot lot(1, 2, 1, std::make_unique<HourlyPricing>());
    auto t1 = lot.park(VType::Car);
    auto t2 = lot.park(VType::Car);
    auto t3 = lot.park(VType::Car);                          // full -> nullopt
    std::cout << "t1 spot " << t1->spot << ", t2 spot " << t2->spot << ", t3 " << (t3 ? "ok" : "FULL") << '\n';
    auto fee = lot.unpark(t1->id, std::chrono::minutes(130));
    std::cout << "fee = " << *fee << " (3 started hours x 20)\n";
    std::cout << "free cars: " << lot.freeCount(VType::Car) << '\n';
}
```

**Discussion points:** multi-floor lots (nearest-to-entrance spot via `std::set`/min-heap per floor); **concurrency** (mutex per vehicle type, or lock striping); EV-charging spots; reservations; payment (Strategy); entry/exit gates as Commands; persistence of tickets; **O(log n)** park/unpark with `std::set`, O(1) with a stack/queue of free spots if "nearest" isn't needed.

**TL;DR:** Parking lot = per-type sorted free-spot sets + active tickets map + pluggable pricing Strategy; park/unpark are O(log n); discuss concurrency, multi-floor and extensibility.

**Key mappings:**
- `Strategy` → pricing (and allocation)
- `std::set` → nearest free spot
- `Ticket` → lookup via `unordered_map`
- `Singleton/DI` → single lot instance
- `Inject clock` → testability

---

### Q43: LLD — Design a Notification System (Email/SMS/Push) in C++.

**Polished answer:**

**Requirements:** send notifications through multiple **channels**; users pick preferred channels; adding a new channel must not require changing the core (OCP); **retry** on failures; optionally async.

**Patterns**

| Need | Pattern |
|---|---|
| Different delivery channels | **Strategy** (`INotificationChannel`) |
| Create channel from config string | **Factory** |
| Retry/logging/rate-limit around a channel | **Decorator** |
| Users subscribe to topics/events | **Observer** |
| Async delivery | **Producer–Consumer / thread pool** |

```cpp
#include <iostream>
#include <map>
#include <memory>
#include <stdexcept>
#include <string>
#include <vector>

struct INotificationChannel {                               // Strategy
    virtual ~INotificationChannel() = default;
    virtual void send(const std::string& user, const std::string& msg) = 0;
};
struct EmailChannel : INotificationChannel { void send(const std::string& u, const std::string& m) override { std::cout << "[EMAIL] " << u << ": " << m << '\n'; } };
struct SmsChannel   : INotificationChannel { void send(const std::string& u, const std::string& m) override { std::cout << "[SMS]   " << u << ": " << m << '\n'; } };
struct PushChannel  : INotificationChannel { void send(const std::string& u, const std::string& m) override { std::cout << "[PUSH]  " << u << ": " << m << '\n'; } };

// Factory
std::shared_ptr<INotificationChannel> makeChannel(const std::string& kind) {
    if (kind == "email") return std::make_shared<EmailChannel>();
    if (kind == "sms")   return std::make_shared<SmsChannel>();
    if (kind == "push")  return std::make_shared<PushChannel>();
    throw std::invalid_argument("unknown channel " + kind);
}

// Decorator: add retry behaviour to ANY channel
class RetryChannel : public INotificationChannel {
    std::shared_ptr<INotificationChannel> inner_; int attempts_;
public:
    RetryChannel(std::shared_ptr<INotificationChannel> c, int attempts) : inner_(std::move(c)), attempts_(attempts) {}
    void send(const std::string& u, const std::string& m) override {
        for (int i = 1; ; ++i) {
            try { inner_->send(u, m); return; }
            catch (const std::exception& e) {
                std::cout << "  attempt " << i << " failed: " << e.what() << '\n';
                if (i >= attempts_) throw;
            }
        }
    }
};

class NotificationService {
    std::map<std::string, std::vector<std::shared_ptr<INotificationChannel>>> prefs_;   // user -> channels
public:
    void subscribe(const std::string& user, std::shared_ptr<INotificationChannel> ch) { prefs_[user].push_back(std::move(ch)); }
    void notify(const std::string& user, const std::string& msg) {
        auto it = prefs_.find(user);
        if (it == prefs_.end()) return;
        for (auto& ch : it->second) ch->send(user, msg);
    }
};

int main() {
    NotificationService svc;
    svc.subscribe("asha", std::make_shared<RetryChannel>(makeChannel("email"), 3));
    svc.subscribe("asha", makeChannel("push"));
    svc.subscribe("ravi", makeChannel("sms"));
    svc.notify("asha", "Your order shipped");
    svc.notify("ravi", "OTP 4821");
}
```

**Discussion points:** templates per message type (Template Method / Builder), priority and de-duplication, **idempotency keys** (Q80), outbox for reliability, rate-limiting (Q45), async queue + worker pool, dead-letter queue, user opt-out, observability.

**TL;DR:** Channels are Strategies created by a Factory, wrapped with Decorators (retry, rate-limit, logging); the service maps users to channels (Observer-like subscription). New channel = one new class.

**Key mappings:**
- `Strategy` → channel; `Factory` → build from config
- `Decorator` → retry/log/limit; `Observer` → subscriptions
- `Async` → queue + workers
- `Reliability` → outbox + idempotency + DLQ

---

### Q44: LLD — Design an LRU Cache with a pluggable eviction policy in C++ (O(1) operations).

**Polished answer:**

**Classic LRU:** `get(key)` and `put(key, value)` in **O(1)**. Data structure: **hash map** (`key → list iterator`) + **doubly linked list** (most-recent at front). Accessing moves the node to the front (`std::list::splice` is O(1) and keeps iterators valid); eviction removes the back.

**Design extension (LLD):** separate the cache from the **eviction policy** → **Strategy** (LRU, FIFO, LFU).

```cpp
#include <iostream>
#include <list>
#include <memory>
#include <optional>
#include <string>
#include <unordered_map>

template <class K>
struct IEvictionPolicy {                                    // Strategy
    virtual ~IEvictionPolicy() = default;
    virtual void onInsert(const K&) = 0;
    virtual void onAccess(const K&) = 0;
    virtual K evict() = 0;                                  // choose + forget a victim
};

template <class K>
class LRUPolicy : public IEvictionPolicy<K> {
    std::list<K> order_;                                    // front = most recently used
    std::unordered_map<K, typename std::list<K>::iterator> pos_;
public:
    void onInsert(const K& k) override { order_.push_front(k); pos_[k] = order_.begin(); }
    void onAccess(const K& k) override { order_.splice(order_.begin(), order_, pos_[k]); }   // O(1) move to front
    K evict() override { K k = order_.back(); order_.pop_back(); pos_.erase(k); return k; }
};

template <class K>
class FIFOPolicy : public LRUPolicy<K> {                    // same structure, but access does NOT reorder
public:
    void onAccess(const K&) override {}
};

template <class K, class V>
class Cache {
    std::size_t cap_;
    std::unordered_map<K, V> data_;
    std::unique_ptr<IEvictionPolicy<K>> policy_;
public:
    Cache(std::size_t cap, std::unique_ptr<IEvictionPolicy<K>> p) : cap_(cap), policy_(std::move(p)) {}

    std::optional<V> get(const K& k) {
        auto it = data_.find(k);
        if (it == data_.end()) return std::nullopt;
        policy_->onAccess(k);
        return it->second;
    }
    void put(const K& k, V v) {
        auto it = data_.find(k);
        if (it != data_.end()) { it->second = std::move(v); policy_->onAccess(k); return; }
        if (data_.size() == cap_) data_.erase(policy_->evict());      // evict before inserting
        data_[k] = std::move(v);
        policy_->onInsert(k);
    }
};

int main() {
    Cache<int, std::string> c(2, std::make_unique<LRUPolicy<int>>());
    c.put(1, "one"); c.put(2, "two");
    c.get(1);                         // 1 is now most recent
    c.put(3, "three");                // evicts 2
    std::cout << (c.get(2) ? "2 present" : "2 evicted") << '\n';
    std::cout << (c.get(1) ? "1 present" : "1 evicted") << '\n';
}
```

**Discussion points:** thread safety (one mutex, or sharded caches with a lock per shard; `get` mutates the list so even reads need exclusive access); capacity 0 edge case; **TTL** expiry; LFU in O(1) (frequency buckets); write-through/write-back (Q78); memory-based limits; `std::list::splice` iterator-validity guarantee is the key trick.

**TL;DR:** LRU = `unordered_map` + doubly linked list for O(1) get/put; separate eviction into a Strategy so LRU/FIFO/LFU are interchangeable; protect with a mutex or shard for concurrency.

**Key mappings:**
- `O(1)` → hash map + list iterators; `splice` moves to front
- `Strategy` → `IEvictionPolicy` (LRU/FIFO/LFU)
- `Concurrency` → mutex or sharding
- `Extensions` → TTL, write-back, size-based capacity

---

### Q45: LLD — Design a Rate Limiter in C++ (Token Bucket vs Sliding Window) using Strategy.

**Polished answer:**

**Goal:** allow at most *N* requests per time window per client (API key/IP), protecting a service from abuse and overload.

| Algorithm | Idea | Pros | Cons |
|---|---|---|---|
| **Fixed window counter** | Count per time bucket | Simple, O(1) | Burst at window edges (2× limit) |
| **Sliding window log** | Keep timestamps in the window | Exact | O(N) memory per key |
| **Token bucket** | Tokens refill at rate *r*, capacity *B* | Allows bursts, O(1), most popular | Tuning |
| **Leaky bucket** | Constant drain rate | Smooth output | No bursts |

**Design:** `IRateLimiter::allow(key)` is the **Strategy** interface; inject a **clock** so tests are deterministic.

```cpp
#include <algorithm>
#include <deque>
#include <functional>
#include <iostream>
#include <memory>
#include <mutex>
#include <string>
#include <unordered_map>

using Clock = std::function<double()>;                      // seconds; injectable for tests

struct IRateLimiter {
    virtual ~IRateLimiter() = default;
    virtual bool allow(const std::string& key) = 0;
};

class TokenBucketLimiter : public IRateLimiter {
    struct Bucket { double tokens; double last; };
    double capacity_, refillPerSec_;
    Clock now_;
    std::unordered_map<std::string, Bucket> buckets_;
    std::mutex m_;
public:
    TokenBucketLimiter(double capacity, double refillPerSec, Clock c)
        : capacity_(capacity), refillPerSec_(refillPerSec), now_(std::move(c)) {}

    bool allow(const std::string& key) override {
        std::lock_guard<std::mutex> g(m_);
        double t = now_();
        auto [it, inserted] = buckets_.try_emplace(key, Bucket{capacity_, t});
        Bucket& b = it->second;
        b.tokens = std::min(capacity_, b.tokens + (t - b.last) * refillPerSec_);   // lazy refill
        b.last = t;
        if (b.tokens >= 1.0) { b.tokens -= 1.0; return true; }
        return false;
    }
};

class SlidingWindowLimiter : public IRateLimiter {
    int limit_; double windowSec_;
    Clock now_;
    std::unordered_map<std::string, std::deque<double>> log_;
    std::mutex m_;
public:
    SlidingWindowLimiter(int limit, double windowSec, Clock c) : limit_(limit), windowSec_(windowSec), now_(std::move(c)) {}
    bool allow(const std::string& key) override {
        std::lock_guard<std::mutex> g(m_);
        double t = now_();
        auto& q = log_[key];
        while (!q.empty() && q.front() <= t - windowSec_) q.pop_front();   // drop old timestamps
        if (static_cast<int>(q.size()) >= limit_) return false;
        q.push_back(t);
        return true;
    }
};

int main() {
    double fakeTime = 0;
    Clock clock = [&] { return fakeTime; };
    TokenBucketLimiter tb(3, 1.0, clock);                    // burst 3, refill 1 token/sec
    for (int i = 0; i < 5; ++i) std::cout << "req " << i << ": " << (tb.allow("user1") ? "ALLOW" : "DENY") << '\n';
    fakeTime = 2.0;                                          // 2 seconds later -> 2 tokens refilled
    std::cout << "after 2s: " << (tb.allow("user1") ? "ALLOW" : "DENY") << '\n';

    SlidingWindowLimiter sw(2, 10.0, clock);
    std::cout << sw.allow("k") << sw.allow("k") << sw.allow("k") << '\n';   // 110
}
```

**Distributed discussion:** use **Redis** with Lua script (atomic token-bucket), consistent hashing by key, local approximate limiters + periodic sync, return `429 Too Many Requests` + `Retry-After`, memory cleanup for idle keys, per-tier limits.

**TL;DR:** Rate limiter = Strategy (`allow(key)`) with token bucket (burst-friendly, O(1)) or sliding window (exact). Inject a clock for testing, lock per limiter (or shard), and use Redis for distributed limits.

**Key mappings:**
- `Token bucket` → lazy refill `tokens += elapsed × rate`
- `Sliding window` → deque of timestamps
- `Strategy` → `IRateLimiter`; `Clock` injection → testability
- `Distributed` → Redis + Lua, sharding by key

---

### Q46: LLD — Design Tic-Tac-Toe (extendable to N×N) in C++ with O(1) win detection.

**Polished answer:**

**Requirements:** N×N board; two players alternate; detect win/draw; players can be human or bot (extensible).

**Design:** `Board` (state + O(1) win check), `IPlayer` (**Strategy** for move selection: human, random, minimax), `Game` (controller/loop). Optional: **Observer** for UI updates, **Command** for undo.

**O(1) win detection trick:** keep counters per row, column and both diagonals; add **+1 for X** and **−1 for O**. If any counter's absolute value reaches N, that player wins. (Avoids scanning the board, O(N) → O(1) per move.)

```cpp
#include <cstdlib>
#include <iostream>
#include <memory>
#include <utility>
#include <vector>

class Board {
    int n_, moves_ = 0, diag_ = 0, anti_ = 0;
    std::vector<char> cell_;
    std::vector<int> row_, col_;
public:
    explicit Board(int n) : n_(n), cell_(n * n, '.'), row_(n, 0), col_(n, 0) {}
    int size() const { return n_; }
    bool full() const { return moves_ == n_ * n_; }
    bool empty(int r, int c) const { return r >= 0 && r < n_ && c >= 0 && c < n_ && cell_[r * n_ + c] == '.'; }

    bool play(int r, int c, char mark) {                     // returns true if this move wins
        int d = (mark == 'X') ? 1 : -1;
        cell_[r * n_ + c] = mark; ++moves_;
        row_[r] += d; col_[c] += d;
        if (r == c)          diag_ += d;
        if (r + c == n_ - 1) anti_ += d;
        return std::abs(row_[r]) == n_ || std::abs(col_[c]) == n_ || std::abs(diag_) == n_ || std::abs(anti_) == n_;
    }
    void print() const {
        for (int r = 0; r < n_; ++r) { for (int c = 0; c < n_; ++c) std::cout << cell_[r * n_ + c] << ' '; std::cout << '\n'; }
    }
};

struct IPlayer {                                            // Strategy
    virtual ~IPlayer() = default;
    virtual char mark() const = 0;
    virtual std::pair<int, int> chooseMove(const Board&) = 0;
};
class ScanBot : public IPlayer {                            // deterministic bot (swap with random / minimax)
    char m_; bool reverse_;
public:
    ScanBot(char m, bool reverse) : m_(m), reverse_(reverse) {}
    char mark() const override { return m_; }
    std::pair<int, int> chooseMove(const Board& b) override {
        int n = b.size();
        for (int i = 0; i < n * n; ++i) {
            int k = reverse_ ? n * n - 1 - i : i;
            if (b.empty(k / n, k % n)) return {k / n, k % n};
        }
        return {-1, -1};
    }
};

class Game {
    Board board_;
    std::vector<std::unique_ptr<IPlayer>> players_;
public:
    Game(int n, std::unique_ptr<IPlayer> a, std::unique_ptr<IPlayer> b) : board_(n) {
        players_.push_back(std::move(a)); players_.push_back(std::move(b));
    }
    void run() {
        for (int turn = 0; !board_.full(); ++turn) {
            IPlayer& p = *players_[turn % 2];
            auto [r, c] = p.chooseMove(board_);
            if (board_.play(r, c, p.mark())) {
                board_.print();
                std::cout << "Player " << p.mark() << " wins!\n";
                return;
            }
        }
        board_.print();
        std::cout << "Draw\n";
    }
};

int main() {
    Game g(3, std::make_unique<ScanBot>('X', false), std::make_unique<ScanBot>('O', true));
    g.run();
}
```

**Extensions:** minimax with alpha-beta (Strategy), undo via Command/Memento, network players, N-in-a-row (k < N) needs a different win check, game history (Observer), validation of illegal moves.

**TL;DR:** Tic-Tac-Toe = `Board` with row/column/diagonal counters (+1/−1) for O(1) win detection, `IPlayer` Strategy for human/bot, and a `Game` controller. Easily generalised to N×N.

**Key mappings:**
- `O(1) win` → counters with ±1 per player
- `Strategy` → `IPlayer::chooseMove`
- `Controller` → `Game`; `Undo` → Command/Memento
- `Scaling` → N×N board

---

### Q47: How do you design a plugin architecture in C++ (interface + factory + dynamic loading)?

**Polished answer:**

**Goal:** let third parties add features **without recompiling the host**, by loading shared libraries (`.so` / `.dll`) at runtime.

**Pattern combination:** **Abstract interface** (stable contract) + **Factory** (exported C function) + **Registry** (host keeps loaded plugins) + **RAII** (unload on destruction).

**Critical rule:** C++ has **no stable ABI** across compilers/standard-library versions and name-mangling differs → export the factory as **`extern "C"`**, expose a **pure-virtual interface** (no STL types across the boundary unless the same toolchain is guaranteed), and **destroy objects through the plugin's own destroy function** (the plugin's allocator must free what it allocated).

```cpp
// ===== plugin_api.h (shared contract, included by host and plugins) =====
struct IPlugin {
    virtual ~IPlugin() = default;
    virtual const char* name() const = 0;
    virtual void execute() = 0;
};
using CreateFn  = IPlugin* (*)();
using DestroyFn = void (*)(IPlugin*);

// ===== myplugin.cpp  ->  g++ -shared -fPIC myplugin.cpp -o myplugin.so =====
#include "plugin_api.h"
#include <iostream>
struct HelloPlugin : IPlugin {
    const char* name() const override { return "hello"; }
    void execute() override { std::cout << "Hello from plugin!\n"; }
};
extern "C" IPlugin* create_plugin()           { return new HelloPlugin; }
extern "C" void     destroy_plugin(IPlugin* p) { delete p; }

// ===== host.cpp  ->  g++ host.cpp -ldl =====
#include "plugin_api.h"
#include <dlfcn.h>
#include <memory>
#include <stdexcept>
#include <string>

class PluginHandle {                                        // RAII over dlopen/dlclose
    void* lib_ = nullptr;
    DestroyFn destroy_ = nullptr;
    IPlugin* plugin_ = nullptr;
public:
    explicit PluginHandle(const std::string& path) {
        lib_ = ::dlopen(path.c_str(), RTLD_NOW);
        if (!lib_) throw std::runtime_error(::dlerror());
        auto create = reinterpret_cast<CreateFn>(::dlsym(lib_, "create_plugin"));
        destroy_    = reinterpret_cast<DestroyFn>(::dlsym(lib_, "destroy_plugin"));
        if (!create || !destroy_) { ::dlclose(lib_); throw std::runtime_error("bad plugin"); }
        plugin_ = create();
    }
    ~PluginHandle() { if (plugin_) destroy_(plugin_); if (lib_) ::dlclose(lib_); }   // order: object first, then library
    PluginHandle(const PluginHandle&) = delete;
    PluginHandle& operator=(const PluginHandle&) = delete;
    IPlugin* operator->() { return plugin_; }
};

int main() {
    PluginHandle p("./myplugin.so");
    p->execute();
}
```

**Design checklist:** version the interface (`api_version()` exported symbol); sandboxing/permissions; error isolation (a plugin crash takes down the host unless out-of-process); **never unload while objects/threads from the plugin are alive**; discovery (scan a directory); Windows uses `LoadLibrary/GetProcAddress`.

**TL;DR:** Plugin architecture = stable pure-virtual interface + `extern "C"` create/destroy functions in shared libraries + host loader with RAII (`dlopen/dlclose`). Mind ABI stability, cross-boundary memory ownership and unload order.

**Key mappings:**
- `extern "C"` → stable symbol names
- `create/destroy pair` → same allocator frees the object
- `dlopen/dlsym` → load/lookup; `RAII` → unload
- `Versioning` → exported API version check
- `Related` → Factory (Q4, Q34), PIMPL (Q21)

---

### Q48: Why "favor composition over inheritance"? Show an example and discuss when inheritance is still right.

**Polished answer:**

**Inheritance** (IS-A) gives **white-box, compile-time, tight** reuse; **composition** (HAS-A) gives **black-box, runtime-flexible, loose** reuse.

| Problem with inheritance | Consequence |
|---|---|
| Tight coupling to base internals | **Fragile base class** — base changes break derived classes |
| Combinatorial subclass explosion | `FlyingSwimmingDuck`, `FlyingQuackingRubberDuck`... |
| Cannot change behaviour at runtime | Type is fixed at construction |
| Violates LSP easily | Square/Rectangle problem (Q2) |
| Exposes base interface | Clients see methods that don't make sense |

```cpp
#include <iostream>
#include <memory>

// Behaviours are separate, swappable components (Strategy via composition)
struct FlyBehavior   { virtual ~FlyBehavior() = default;   virtual void fly() const = 0; };
struct QuackBehavior { virtual ~QuackBehavior() = default; virtual void quack() const = 0; };
struct FlyWithWings : FlyBehavior   { void fly() const override { std::cout << "flap flap\n"; } };
struct NoFly        : FlyBehavior   { void fly() const override { std::cout << "can't fly\n"; } };
struct Quack        : QuackBehavior { void quack() const override { std::cout << "Quack!\n"; } };
struct Squeak       : QuackBehavior { void quack() const override { std::cout << "Squeak!\n"; } };

class Duck {
    std::unique_ptr<FlyBehavior> fly_;
    std::unique_ptr<QuackBehavior> quack_;
public:
    Duck(std::unique_ptr<FlyBehavior> f, std::unique_ptr<QuackBehavior> q) : fly_(std::move(f)), quack_(std::move(q)) {}
    void performFly()   const { fly_->fly(); }
    void performQuack() const { quack_->quack(); }
    void setFly(std::unique_ptr<FlyBehavior> f) { fly_ = std::move(f); }      // change behaviour at runtime
};

int main() {
    Duck mallard(std::make_unique<FlyWithWings>(), std::make_unique<Quack>());
    Duck rubber(std::make_unique<NoFly>(), std::make_unique<Squeak>());
    mallard.performFly(); mallard.performQuack();
    rubber.performFly();  rubber.performQuack();
    rubber.setFly(std::make_unique<FlyWithWings>());                          // a rocket-powered rubber duck!
    rubber.performFly();
}
```

**Related C++ ideas:** **private inheritance / member** for "implemented-in-terms-of"; **Entity-Component-System** in games (Q97); **mixins** (CRTP, Q20); **type erasure** (Q30).

**When inheritance is still right:** a true, stable **IS-A** relationship obeying LSP; polymorphic interface hierarchies (pure abstract base); Template Method skeletons; CRTP mixins; exception hierarchies.

**TL;DR:** Composition gives flexibility (swap parts at runtime), low coupling and fewer class explosions; use inheritance only for true IS-A relationships and abstract interfaces, not for code reuse.

**Key mappings:**
- `HAS-A` → composition; `IS-A` → inheritance
- `Strategy` → composition-based behaviour
- `Fragile base class` → inheritance risk
- `Guideline` → prefer composition, inherit from *interfaces*

---

### Q49: Explain MVC, MVP and MVVM. Show a tiny MVC in C++ with Observer.

**Polished answer:**

**Goal:** separate **data**, **presentation** and **user-input handling** (SRP) so each can change and be tested independently.

| | **MVC** | **MVP** | **MVVM** |
|---|---|---|---|
| **Model** | Data + business logic | Same | Same |
| **View** | Renders; *observes the Model* | **Passive**: forwards events to Presenter, no logic | Declarative UI **bound** to ViewModel |
| **Middle layer** | **Controller** handles input, updates Model | **Presenter** updates View directly through an interface | **ViewModel** exposes observable state + commands |
| **Communication** | View ← (Observer) ← Model | View ↔ Presenter (1:1, via interface) | **Two-way data binding** (View ↔ ViewModel) |
| **Testability** | Medium | High (mock the View interface) | High (ViewModel has no UI refs) |
| **Typical** | Web frameworks (Rails, Spring MVC), Qt model/view | Android (classic), WinForms | WPF, SwiftUI, Vue, Angular |

```cpp
#include <functional>
#include <iostream>
#include <vector>

class CounterModel {                                        // Model (Subject)
    int value_ = 0;
    std::vector<std::function<void(int)>> observers_;
public:
    void subscribe(std::function<void(int)> f) { observers_.push_back(std::move(f)); }
    void increment() { ++value_; for (auto& o : observers_) o(value_); }   // notify views
    int value() const { return value_; }
};

class CounterView {                                         // View (Observer)
public:
    explicit CounterView(CounterModel& m) { m.subscribe([](int v) { std::cout << "[View] counter = " << v << '\n'; }); }
};

class CounterController {                                   // Controller: input -> model
    CounterModel& model_;
public:
    explicit CounterController(CounterModel& m) : model_(m) {}
    void onButtonClick() { model_.increment(); }
};

int main() {
    CounterModel model;
    CounterView view(model);
    CounterController ctrl(model);
    ctrl.onButtonClick();
    ctrl.onButtonClick();
}
```

> 🟦 **Interview tip:** MVC = **Observer + Strategy (controller) + Composite (view tree)**. Mention that in web MVC the "View observing the Model" is replaced by the Controller choosing the View (request/response).

**TL;DR:** MVC splits Model/View/Controller with the View observing the Model; MVP makes the View passive behind an interface with a Presenter in charge; MVVM binds the View to an observable ViewModel. All aim at separation of concerns and testability.

**Key mappings:**
- `MVC` → View observes Model; Controller handles input
- `MVP` → passive View, Presenter mediates
- `MVVM` → data binding with ViewModel
- `Built from` → Observer, Strategy, Composite

---

### Q50: Explain UML class-diagram relationships (association, aggregation, composition, dependency, inheritance, realization) and map each to C++ code.

**Polished answer:**

LLD interviews expect you to **draw class diagrams** and justify relationships. The key is the **lifetime/ownership** meaning.

| Relationship | UML symbol (in words) | Meaning | Typical C++ |
|---|---|---|---|
| **Dependency** | dashed arrow → | "uses" temporarily (parameter/local) | Function parameter, local object, return type |
| **Association** | solid line | "knows about" long-lived link | Member **pointer/reference** (non-owning) |
| **Aggregation** | hollow diamond ◇ | **weak HAS-A**: part can outlive whole | `std::shared_ptr<Part>` / non-owning pointer to external object |
| **Composition** | filled diamond ◆ | **strong HAS-A**: part's lifetime = whole's lifetime | **Member by value**, or `std::unique_ptr` member |
| **Inheritance (generalization)** | solid line, hollow triangle | IS-A | `class D : public B` |
| **Realization** | dashed line, hollow triangle | Implements an interface | `class Impl : public IFace` (pure virtual base) |

```cpp
#include <memory>
#include <string>
#include <vector>

struct IShape { virtual ~IShape() = default; virtual double area() const = 0; };   // interface

class Circle : public IShape {                // Realization (implements IShape) / Inheritance
    double r_;
public:
    explicit Circle(double r) : r_(r) {}
    double area() const override { return 3.14159 * r_ * r_; }
};

class Engine {};
class Wheel {};
class Driver {};
class Report {};

class Car {
    Engine engine_;                           // COMPOSITION: Engine dies with Car (member by value)
    std::vector<std::unique_ptr<Wheel>> wheels_;   // COMPOSITION via unique_ptr (owns parts)
    Driver* driver_ = nullptr;                // ASSOCIATION: knows a Driver, does not own it
    std::vector<std::shared_ptr<Report>> history_; // AGGREGATION: reports can outlive the car (shared)
public:
    void assign(Driver* d) { driver_ = d; }
    void print(const Report& r) const {}      // DEPENDENCY: Report only used as a parameter
};
```

**Also mention:** **Multiplicity** (1, 0..1, 0..*) → `T`, `std::optional<T>`/pointer, `std::vector<T>`; **navigability** (who holds the pointer); **`<<interface>>`** stereotypes → pure abstract classes; **`{abstract}`** → pure virtual.

> 🟦 **Rule of thumb:** *Does the part make sense without the whole?* No → composition. Yes, and shared → aggregation. Just uses it briefly → dependency.

**TL;DR:** Dependency = uses briefly; association = holds a reference; aggregation = shared/weak ownership; composition = exclusive lifetime ownership; inheritance = IS-A; realization = implements an interface. In C++ compose with values/`unique_ptr`, aggregate with `shared_ptr`/pointers.

**Key mappings:**
- `Composition ◆` → member by value / `unique_ptr`
- `Aggregation ◇` → `shared_ptr` / external pointer
- `Association` → non-owning pointer/reference member
- `Dependency` → parameter / local
- `Realization` → implements abstract interface

---

# 🟪 PART 4 — QUESTIONS 51–100 (Continuation)

---

### Q51: Mediator vs Observer — what is the difference? Implement a chat room (Mediator) in C++.

**Polished answer:**

**Mediator** centralises **many-to-many communication** in one object so colleagues don't reference each other (reduces N² dependencies to N). **Observer** is a **one-to-many broadcast** where observers subscribe to a subject.

| | **Mediator** | **Observer** |
|---|---|---|
| Communication | Many ↔ many through a hub | One → many |
| Hub knows | Its colleagues (and may contain coordination logic) | Only an observer interface |
| Direction | Colleagues call the mediator; mediator calls colleagues | Subject calls observers |
| Logic location | **In the mediator** | In each observer |
| Examples | Chat room, air-traffic control, GUI dialog coordinating widgets | Event listeners, stock tickers |

```cpp
#include <iostream>
#include <string>
#include <vector>

class User;
class ChatRoom {                                            // Mediator
    std::vector<User*> users_;
public:
    void join(User* u) { users_.push_back(u); }
    void broadcast(const User* from, const std::string& msg);
};

class User {                                                // Colleague: knows ONLY the mediator
    std::string name_; ChatRoom& room_;
public:
    User(std::string n, ChatRoom& r) : name_(std::move(n)), room_(r) { room_.join(this); }
    const std::string& name() const { return name_; }
    void send(const std::string& m) { room_.broadcast(this, m); }
    void receive(const std::string& from, const std::string& m) const { std::cout << "  [" << name_ << "] " << from << ": " << m << '\n'; }
};

void ChatRoom::broadcast(const User* from, const std::string& msg) {
    for (auto* u : users_) if (u != from) u->receive(from->name(), msg);
}

int main() {
    ChatRoom room;
    User a("Asha", room), b("Ravi", room), c("Mia", room);
    a.send("Hello everyone");
    b.send("Hi Asha");
}
```

> 🟨 The mediator can grow into a **God object** — keep it focused. 🟩 Colleagues become reusable and easier to test.

**TL;DR:** Mediator is a central coordinator for many-to-many interactions (logic lives in the hub); Observer is a one-to-many event broadcast with subscriber-owned logic.

**Key mappings:**
- `Mediator` → hub/coordinator; `Colleague` → talks only to mediator
- `Observer` → subject/subscribers broadcast
- `Risk` → mediator becomes a God object
- `Examples` → chat room, air traffic control, dialog widgets

---

### Q52: Explain the Repository and Unit of Work patterns. Show a C++ repository interface with an in-memory implementation.

**Polished answer:**

**Repository:** a **collection-like abstraction** over persistent storage; domain code asks for entities (`find`, `save`, `remove`) without knowing whether the data lives in SQL, files or memory. Benefits: decouples domain from persistence (DIP), enables **in-memory fakes for tests**, centralises queries.

**Unit of Work:** tracks changes made during a business transaction and **commits them atomically** (or rolls back), so several repositories participate in one transaction.

```cpp
#include <functional>
#include <iostream>
#include <map>
#include <optional>
#include <string>
#include <vector>

struct User { int id; std::string name; };

template <class T, class Id>
struct IRepository {
    virtual ~IRepository() = default;
    virtual std::optional<T> find(Id id) const = 0;
    virtual void save(const T& e) = 0;
    virtual void remove(Id id) = 0;
};

class InMemoryUserRepo : public IRepository<User, int> {   // swap for SqlUserRepo in production
    std::map<int, User> db_;
public:
    std::optional<User> find(int id) const override {
        auto it = db_.find(id);
        return it == db_.end() ? std::nullopt : std::optional<User>(it->second);
    }
    void save(const User& u) override { db_[u.id] = u; }
    void remove(int id) override { db_.erase(id); }
};

class UnitOfWork {                                          // minimal: queue operations, run on commit
    std::vector<std::function<void()>> ops_;
public:
    void registerOp(std::function<void()> op) { ops_.push_back(std::move(op)); }
    void commit()   { for (auto& op : ops_) op(); ops_.clear(); }       // real impl: DB transaction BEGIN/COMMIT
    void rollback() { ops_.clear(); }
};

int main() {
    InMemoryUserRepo repo;
    UnitOfWork uow;
    uow.registerOp([&] { repo.save({1, "Asha"}); });
    uow.registerOp([&] { repo.save({2, "Ravi"}); });
    std::cout << "before commit: " << (repo.find(1) ? "found" : "none") << '\n';
    uow.commit();
    std::cout << "after commit: " << repo.find(1)->name << '\n';
}
```

**TL;DR:** Repository hides storage behind a collection-style interface (great for testing via fakes); Unit of Work groups changes into one atomic commit across repositories.

**Key mappings:**
- `Repository` → `find/save/remove` interface
- `Unit of Work` → transaction boundary
- `Testing` → in-memory fake repo
- `Related` → DIP, DAO, Data Mapper

---

### Q53: Dependency Injection vs Service Locator — which is better and why?

**Polished answer:**

| | **Dependency Injection** | **Service Locator** |
|---|---|---|
| How dependencies arrive | **Pushed in** (constructor) | **Pulled** from a global registry by the class |
| Dependencies visible in API? | ✅ Yes (constructor signature) | ❌ Hidden inside method bodies |
| Testability | Easy (pass fakes) | Must configure the global registry |
| Compile-time safety | ✅ Missing dependency = compile error | ❌ Runtime failure when not registered |
| Coupling | To abstractions only | To the locator itself |

```cpp
// Service Locator (hidden dependency, global state)
class OrderService {
public:
    void place() { auto& db = ServiceLocator::get<IDatabase>(); db.save(/*...*/); }   // what does this class need? who knows!
};

// Dependency Injection (explicit)
class OrderService2 {
    IDatabase& db_;
public:
    explicit OrderService2(IDatabase& db) : db_(db) {}
    void place() { db_.save(/*...*/); }
};
```

> 🟦 Service Locator is acceptable at the **composition root** or in legacy/framework code where DI is infeasible; elsewhere treat it as an anti-pattern.

**TL;DR:** Prefer DI: dependencies are explicit, compile-time checked and easy to fake. Service Locator hides them and relies on global state.

**Key mappings:**
- `DI` → push via constructor; `Locator` → pull from registry
- `Visibility` → explicit vs hidden
- `Rule` → locator only at the composition root

---

### Q54: Explain the Specification pattern. Build composable business rules in C++.

**Polished answer:**

**Intent:** Encapsulate a **business rule as an object/predicate** that can be combined with **AND / OR / NOT**, reused for validation, filtering and querying, and tested in isolation.

```cpp
#include <functional>
#include <iostream>
#include <string>
#include <vector>

template <class T>
class Spec {
    std::function<bool(const T&)> f_;
public:
    explicit Spec(std::function<bool(const T&)> f) : f_(std::move(f)) {}
    bool isSatisfiedBy(const T& x) const { return f_(x); }
    Spec operator&&(const Spec& o) const { auto a = f_, b = o.f_; return Spec([a, b](const T& x) { return a(x) && b(x); }); }
    Spec operator||(const Spec& o) const { auto a = f_, b = o.f_; return Spec([a, b](const T& x) { return a(x) || b(x); }); }
    Spec operator!() const { auto a = f_; return Spec([a](const T& x) { return !a(x); }); }
};

struct Product { std::string name, category; double price; };

int main() {
    Spec<Product> cheap([](const Product& p) { return p.price < 50; });
    Spec<Product> book([](const Product& p) { return p.category == "book"; });
    auto cheapBook = cheap && book;
    auto notBook   = !book;

    std::vector<Product> items{{"C++ Primer", "book", 45}, {"Laptop", "tech", 900}, {"Pen", "stationery", 2}};
    for (const auto& p : items)
        std::cout << p.name << ": cheapBook=" << cheapBook.isSatisfiedBy(p) << " notBook=" << notBook.isSatisfiedBy(p) << '\n';
}
```

**TL;DR:** Specification turns business rules into composable predicate objects (`&&`, `||`, `!`) reused across validation and filtering. In C++ lambdas in `std::function` make it concise.

**Key mappings:**
- `Specification` → predicate object `isSatisfiedBy`
- `Composite` → and/or/not combinators
- `Use` → validation, filtering, DDD queries

---

### Q55: What is the Fluent Interface / Named Parameter idiom in C++? When is it useful?

**Polished answer:**

**Fluent interface:** methods return `*this` (by reference) so calls chain: `obj.a().b().c()`. **Named parameter idiom** uses it to simulate named/optional arguments in C++ when a function or constructor has many optional parameters.

```cpp
#include <iostream>
#include <string>

class Options {
    int timeout_ = 30; int retries_ = 3; bool verbose_ = false; std::string proxy_;
public:
    Options& timeout(int t)             { timeout_ = t; return *this; }
    Options& retries(int r)             { retries_ = r; return *this; }
    Options& verbose(bool v = true)     { verbose_ = v; return *this; }
    Options& proxy(std::string p)       { proxy_ = std::move(p); return *this; }
    void show() const { std::cout << "timeout=" << timeout_ << " retries=" << retries_ << " verbose=" << verbose_ << " proxy=" << proxy_ << '\n'; }
};

// C++20 alternative for simple aggregates: designated initializers
struct Config { int timeout = 30; int retries = 3; bool verbose = false; };
// Config c{.timeout = 5, .verbose = true};

int main() { Options().timeout(10).verbose().proxy("localhost:8080").show(); }
```

> 🟨 Return `*this` by **reference**, not by value (copies, and chained mutation breaks). The mutable-options object is not the same as a **Builder** (Q8), which produces a separate immutable product.

**TL;DR:** Return `*this` from setters to chain calls and emulate named parameters; use C++20 designated initializers for plain structs.

**Key mappings:**
- `Chain` → `return *this`
- `Named parameters` → fluent setters / designated initializers
- `vs Builder` → builder creates a separate validated product

---

### Q56: What is tag dispatching and `if constexpr`? When do you use them instead of virtual functions?

**Polished answer:**

**Tag dispatching** selects an overload at **compile time** by passing an empty "tag" type (e.g., `std::random_access_iterator_tag`). `std::advance` and `std::distance` use it to choose O(1) vs O(n) algorithms. **`if constexpr` (C++17)** discards untaken branches at compile time, replacing most tag dispatch and SFINAE.

```cpp
#include <iostream>
#include <iterator>
#include <list>
#include <string>
#include <type_traits>
#include <vector>

// ---- Tag dispatching ----
template <class It> void advanceImpl(It& it, int n, std::random_access_iterator_tag) { it += n; }        // O(1)
template <class It> void advanceImpl(It& it, int n, std::input_iterator_tag)         { while (n--) ++it; } // O(n)
template <class It> void myAdvance(It& it, int n) {
    advanceImpl(it, n, typename std::iterator_traits<It>::iterator_category{});
}

// ---- if constexpr ----
template <class T> std::string toStr(const T& v) {
    if constexpr (std::is_arithmetic_v<T>) return std::to_string(v);
    else                                   return std::string(v);
}

int main() {
    std::vector<int> v{1, 2, 3, 4}; std::list<int> l{1, 2, 3, 4};
    auto a = v.begin(); myAdvance(a, 3);
    auto b = l.begin(); myAdvance(b, 3);
    std::cout << *a << ' ' << *b << ' ' << toStr(42) << ' ' << toStr("hi") << '\n';
}
```

**TL;DR:** Tag dispatching and `if constexpr` choose implementations at compile time with zero runtime cost; prefer `if constexpr` in C++17+, keep virtual functions for runtime polymorphism.

**Key mappings:**
- `Tag` → empty type used for overload selection
- `iterator_traits` → category tags
- `if constexpr` → compile-time branch pruning

---

### Q57: What is SFINAE and how do C++20 Concepts replace it?

**Polished answer:**

**SFINAE** (Substitution Failure Is Not An Error): when template argument substitution makes a declaration invalid, that overload is **silently removed** instead of causing an error. Used with `std::enable_if` to constrain templates. It works but yields unreadable code and errors. **C++20 Concepts** express constraints directly and give clear diagnostics.

```cpp
#include <concepts>
#include <iostream>
#include <type_traits>

// C++11/17 SFINAE
template <class T, std::enable_if_t<std::is_integral_v<T>, int> = 0>
T twice(T x) { return x * 2; }

// C++20 Concepts
template <class T>
concept Drawable = requires(const T& t) { { t.draw() } -> std::same_as<void>; };

template <Drawable T> void render(const T& t) { t.draw(); }

template <std::integral T> T thrice(T x) { return x * 3; }          // standard concept

struct Sprite { void draw() const { std::cout << "sprite\n"; } };

int main() {
    std::cout << twice(21) << ' ' << thrice(5) << '\n';
    render(Sprite{});
    // render(42);   // error: constraints not satisfied (clear message)
}
```

**TL;DR:** SFINAE removes non-viable templates through substitution failure (`enable_if`); Concepts (C++20) state requirements explicitly, giving readable code and error messages. Concepts also document the "interface" of compile-time polymorphism.

**Key mappings:**
- `enable_if` → SFINAE constraint; `requires` / `concept` → C++20
- `Static interface` → concept
- `Error messages` → concepts far clearer

---

### Q58: What are Expression Templates? Show how they eliminate temporaries in vector math.

**Polished answer:**

**Problem:** `a + b + c` with naive operator overloading creates a **temporary vector for each `+`** (allocation + multiple loops). **Expression templates** make `operator+` return a lightweight **expression object** that remembers the operands; evaluation is **deferred** and fused into **one loop** when assigned. Used by Eigen, Blaze, Boost.uBLAS.

```cpp
#include <cstddef>
#include <iostream>
#include <vector>

template <class E> struct Expr {                            // CRTP base
    const E& self() const { return static_cast<const E&>(*this); }
};
template <class L, class R> struct Add : Expr<Add<L, R>> {
    const L& l; const R& r;
    Add(const L& a, const R& b) : l(a), r(b) {}
    double operator[](std::size_t i) const { return l[i] + r[i]; }
    std::size_t size() const { return l.size(); }
};
struct Vec : Expr<Vec> {
    std::vector<double> d;
    explicit Vec(std::size_t n, double v = 0) : d(n, v) {}
    template <class E> Vec(const Expr<E>& e) : d(e.self().size()) {              // evaluation happens here: ONE loop
        for (std::size_t i = 0; i < d.size(); ++i) d[i] = e.self()[i];
    }
    double  operator[](std::size_t i) const { return d[i]; }
    double& operator[](std::size_t i)       { return d[i]; }
    std::size_t size() const { return d.size(); }
};
template <class L, class R> Add<L, R> operator+(const Expr<L>& l, const Expr<R>& r) { return Add<L, R>(l.self(), r.self()); }

int main() {
    Vec a(3, 1.0), b(3, 2.0), c(3, 3.0);
    Vec r = a + b + c;                                       // no temporary Vec; single fused loop
    std::cout << r[0] << ' ' << r[1] << ' ' << r[2] << '\n'; // 6 6 6
}
```

> 🟨 **Danger:** expression objects hold **references** to operands/temporaries; `auto e = a + b + c;` then using `e` later can dangle. Don't store expression templates with `auto`.

**TL;DR:** Expression templates build a compile-time expression tree and evaluate it lazily in one pass, removing temporaries — at the cost of complex code and dangling-reference hazards.

**Key mappings:**
- `Lazy evaluation` → expression object stores operands
- `CRTP` → base for expression types
- `Fused loop` → evaluated in the `Vec` constructor/assignment
- `Libraries` → Eigen, Blaze

---

### Q59: What is a Scope Guard (`ScopeExit`) and why is it useful? Implement it.

**Polished answer:**

A scope guard runs a **cleanup lambda when the scope exits** (normally or via exception) — RAII for ad-hoc cleanup, similar to Go's `defer`. It avoids writing a full RAII class for one-off resources and supports **`dismiss()`** for commit/rollback logic (rollback unless success).

```cpp
#include <iostream>
#include <utility>

template <class F>
class ScopeExit {
    F f_; bool active_ = true;
public:
    explicit ScopeExit(F f) : f_(std::move(f)) {}
    ScopeExit(ScopeExit&& o) noexcept : f_(std::move(o.f_)), active_(o.active_) { o.active_ = false; }
    ScopeExit(const ScopeExit&) = delete;
    ScopeExit& operator=(const ScopeExit&) = delete;
    ~ScopeExit() { if (active_) f_(); }
    void dismiss() { active_ = false; }
};
template <class F> ScopeExit(F) -> ScopeExit<F>;

bool transfer(bool fail) {
    std::cout << "begin tx\n";
    ScopeExit rollback([] { std::cout << "rollback tx\n"; });
    if (fail) return false;                                  // guard fires -> rollback
    std::cout << "commit tx\n";
    rollback.dismiss();                                      // success: cancel the rollback
    return true;
}

int main() { transfer(true); transfer(false); }
```

> 🟨 The cleanup callable must **not throw** (destructors are `noexcept` by default). `std::experimental::scope_exit` / `scope_fail` / `scope_success` exist in library fundamentals v3; Boost.ScopeExit and the GSL `finally` are alternatives.

**TL;DR:** ScopeExit runs a lambda in its destructor for exception-safe, ad-hoc cleanup; `dismiss()` turns it into rollback-on-failure.

**Key mappings:**
- `RAII` → destructor runs the cleanup
- `dismiss()` → commit path
- `Equivalent` → Go `defer`, Java `finally`

---

### Q60: Explain the copy-and-swap idiom. Why does it give strong exception safety?

**Polished answer:**

**Idea:** implement assignment by taking the argument **by value** (the copy is made *before* the function body), then **swapping** with it. The old data is destroyed when the parameter goes out of scope.

Benefits: (1) **strong exception guarantee** — if the copy throws, `*this` is untouched; (2) **self-assignment safe** without an `if (this != &o)` check; (3) one `operator=` handles both copy and move assignment; (4) no duplicated cleanup logic.

```cpp
#include <algorithm>
#include <utility>

class Buffer {
    std::size_t n_; int* p_;
public:
    explicit Buffer(std::size_t n = 0) : n_(n), p_(n ? new int[n]() : nullptr) {}
    Buffer(const Buffer& o) : n_(o.n_), p_(o.n_ ? new int[o.n_] : nullptr) { std::copy(o.p_, o.p_ + n_, p_); }
    Buffer(Buffer&& o) noexcept : n_(std::exchange(o.n_, 0)), p_(std::exchange(o.p_, nullptr)) {}
    ~Buffer() { delete[] p_; }

    Buffer& operator=(Buffer other) noexcept { swap(other); return *this; }      // by value: copy OR move constructed
    void swap(Buffer& o) noexcept { std::swap(n_, o.n_); std::swap(p_, o.p_); }
    friend void swap(Buffer& a, Buffer& b) noexcept { a.swap(b); }
};

int main() { Buffer a(4), b(8); a = b; a = std::move(b); }
```

**TL;DR:** Copy-and-swap: take the parameter by value, swap with it, let the old state die — strong exception safety, self-assignment safety and one operator for copy and move. (Prefer the **Rule of Zero** where possible.)

**Key mappings:**
- `operator=(T other)` → copy/move via constructor
- `swap` → `noexcept`
- `Guarantee` → strong exception safety

---

### Q61: Explain the Rule of Zero, Three and Five.

**Polished answer:**

| Rule | Statement |
|---|---|
| **Rule of Three** (C++98) | If you define a **destructor, copy constructor or copy assignment**, you probably need all three |
| **Rule of Five** (C++11) | Add the **move constructor and move assignment** → five special members |
| **Rule of Zero** 🟩 | Prefer classes that manage **no raw resources** and declare **none** of the five — let members (`std::string`, `vector`, `unique_ptr`) handle it |

```cpp
#include <memory>
#include <string>
#include <vector>

// Rule of Zero: compiler-generated copy/move/destructor are all correct
class Person {
    std::string name_;
    std::vector<std::string> tags_;
    std::unique_ptr<int> payload_;      // makes Person move-only automatically
public:
    explicit Person(std::string n) : name_(std::move(n)) {}
};

// Polymorphic base: the one place you declare a destructor on purpose
struct Base {
    virtual ~Base() = default;
    Base() = default;
    Base(const Base&) = default; Base& operator=(const Base&) = default;
    Base(Base&&) = default;      Base& operator=(Base&&) = default;
};
```

> 🟨 Declaring a destructor **suppresses implicit move operations** (copies are used silently — a performance trap). Use `= default` / `= delete` explicitly.

**TL;DR:** Prefer Rule of Zero (use RAII members); if you manage a resource yourself, define all five; declaring a destructor disables implicit moves.

**Key mappings:**
- `Zero` → no special members
- `Three` → dtor + copy ops; `Five` → + move ops
- `= default` / `= delete` → explicit intent

---

### Q62: Why must polymorphic base classes have virtual destructors? Explain object slicing and how it affects pattern implementations.

**Polished answer:**

- **Virtual destructor:** deleting a derived object through a base pointer **without** a virtual destructor is **undefined behaviour** (derived part never destroyed → leaks / UB). Every interface used in Factory, Strategy, Observer, etc. needs `virtual ~Base() = default;`. (`shared_ptr<Base>` created via `make_shared<Derived>` happens to call the right destructor, but don't rely on it.)
- **Object slicing:** copying a derived object **by value** into a base object copies only the base subobject — the derived data and virtual behaviour are lost.
- Avoid slicing: pass by reference/pointer, store `unique_ptr<Base>`, make the base **abstract** and **delete or protect** copy operations; use `clone()` (Q16) for polymorphic copies.

```cpp
#include <iostream>
#include <memory>
#include <vector>

struct Animal {
    virtual ~Animal() = default;                  // REQUIRED for polymorphic deletion
    virtual const char* sound() const { return "..."; }
};
struct Dog : Animal { const char* sound() const override { return "Woof"; } };

void byValue(Animal a)       { std::cout << a.sound() << '\n'; }   // slicing! prints "..."
void byRef(const Animal& a)  { std::cout << a.sound() << '\n'; }   // polymorphic: prints "Woof"

int main() {
    Dog d;
    byValue(d);
    byRef(d);
    std::vector<std::unique_ptr<Animal>> zoo;      // correct container for polymorphic objects
    zoo.push_back(std::make_unique<Dog>());
}
```

> 🟦 Also: **never call virtual functions in constructors/destructors** (dispatch goes to the class currently being constructed/destroyed); mark overrides with `override` and leaf classes with `final`.

**TL;DR:** Give polymorphic bases a virtual destructor; hold polymorphic objects via pointers/references (never by value) to avoid slicing.

**Key mappings:**
- `virtual ~Base()` → safe delete via base pointer
- `Slicing` → by-value copy loses derived part
- `Fix` → references, `unique_ptr<Base>`, `clone()`, abstract base

---

### Q63: Explain the erase–remove idiom and other classic C++ STL idioms (swap trick, `reserve`, `emplace`).

**Polished answer:**

`std::remove` / `std::remove_if` **do not shrink the container** — they move the kept elements to the front and return the new logical end. You must then call `erase` on the tail.

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> v{1, 2, 3, 4, 5, 6};

    // erase–remove idiom (C++98+)
    v.erase(std::remove_if(v.begin(), v.end(), [](int x) { return x % 2 == 0; }), v.end());   // {1,3,5}

    // C++20: one call
    // std::erase_if(v, [](int x) { return x % 2 == 0; });

    // Reserve: avoid reallocations when the size is known
    std::vector<int> big; big.reserve(1000);

    // Shrink to fit (C++11): v.shrink_to_fit();  (older "swap trick": std::vector<int>(v).swap(v);)

    // emplace_back constructs in place (no temporary)
    std::vector<std::pair<int, std::string>> p;
    p.emplace_back(1, "one");

    // Unique: sort + unique + erase
    std::vector<int> d{3, 1, 3, 2, 1};
    std::sort(d.begin(), d.end());
    d.erase(std::unique(d.begin(), d.end()), d.end());                                        // {1,2,3}

    for (int x : v) std::cout << x << ' ';
    std::cout << '\n';
}
```

> 🟨 For `std::list` use the member `list::remove` / `remove_if`; for associative containers use `erase(iterator)` in a loop with `it = c.erase(it)`.

**TL;DR:** `remove` only rearranges; chain `erase` to actually delete (C++20 has `std::erase_if`). Use `reserve`, `emplace_back`, and `shrink_to_fit` for memory efficiency.

**Key mappings:**
- `erase(remove_if(...), end)` → delete matching elements
- `std::erase_if` → C++20 one-liner
- `reserve` → avoid reallocation

---

### Q64: Singleton variants — Monostate, Multiton, and how does a Singleton differ from a static class?

**Polished answer:**

| Variant | Idea | Note |
|---|---|---|
| **Singleton** | One instance, global access | Object can implement interfaces, be lazily created, be mocked via DI |
| **Monostate** | **Many instances, shared static state** — all objects behave as one | Looks like normal objects; hard to subclass/mock |
| **Multiton** | A **map of named instances** (one per key) | Per-module loggers, per-tenant caches |
| **Static class / namespace functions** | No object at all | Cannot implement an interface or be injected; init order issues |

```cpp
#include <iostream>
#include <map>
#include <memory>
#include <mutex>
#include <string>

// ---- Monostate ----
class Settings {
    static inline std::string theme_ = "light";
public:
    void setTheme(const std::string& t) { theme_ = t; }
    const std::string& theme() const { return theme_; }
};

// ---- Multiton ----
class Logger {
public:
    static Logger& get(const std::string& name) {
        static std::map<std::string, std::unique_ptr<Logger>> pool;
        static std::mutex m;
        std::lock_guard<std::mutex> g(m);
        auto& slot = pool[name];
        if (!slot) slot.reset(new Logger(name));
        return *slot;
    }
    void log(const std::string& m) const { std::cout << '[' << name_ << "] " << m << '\n'; }
private:
    explicit Logger(std::string n) : name_(std::move(n)) {}
    std::string name_;
};

int main() {
    Settings a, b;
    a.setTheme("dark");
    std::cout << b.theme() << '\n';                         // dark: shared state
    Logger::get("net").log("connected");
    Logger::get("db").log("query");
}
```

**TL;DR:** Monostate shares static state across many objects; Multiton keeps one instance per key; a Singleton is an object (interface-capable, lazily built), unlike a static class.

**Key mappings:**
- `Monostate` → static members, many objects
- `Multiton` → `map<key, instance>`
- `Singleton vs static class` → object semantics (interfaces, lazy init)

---

### Q65: What is the Double-Checked Locking problem? Show a correct C++11 implementation and explain why Meyers Singleton is simpler.

**Polished answer:**

**Naive DCLP** checks a pointer without a lock, then locks and checks again. Before C++11 it was **broken**: the compiler/CPU may reorder "store pointer" before "finish constructing object", so another thread sees a non-null pointer to a **half-constructed object** (data race = UB).

**Correct in C++11:** use `std::atomic<T*>` with **acquire** loads and **release** stores:

```cpp
#include <atomic>
#include <iostream>
#include <mutex>

class Widget {
public:
    static Widget* get() {
        Widget* p = inst_.load(std::memory_order_acquire);              // fast path: no lock
        if (!p) {
            std::lock_guard<std::mutex> g(m_);
            p = inst_.load(std::memory_order_relaxed);                  // re-check under lock
            if (!p) {
                p = new Widget;
                inst_.store(p, std::memory_order_release);              // publish fully constructed object
            }
        }
        return p;
    }
    void hello() const { std::cout << "hello\n"; }
private:
    Widget() = default;
    static std::atomic<Widget*> inst_;
    static std::mutex m_;
};
std::atomic<Widget*> Widget::inst_{nullptr};
std::mutex Widget::m_;

int main() { Widget::get()->hello(); }
```

> 🟦 **Prefer** the Meyers Singleton or `std::call_once`: the compiler/library already implements this correctly (Q3). Also note this version never deletes the instance (intentional leak) unless you add cleanup.

**TL;DR:** DCLP is only correct with atomics (acquire/release); easier and safer to use function-local statics or `call_once`.

**Key mappings:**
- `acquire/release` → publish fully constructed object
- `Why broken pre-C++11` → reordering / no memory model
- `Preferred` → Meyers Singleton, `call_once`

---

### Q66: What is Thread-Specific Storage (`thread_local`) and when would you use it as a pattern?

**Polished answer:**

`thread_local` gives each thread its **own instance** of a variable — no locking needed. Patterns: **per-thread caches/arenas**, **per-thread RNG** (`std::mt19937` is not thread-safe), **error state** (like `errno`), **reusable scratch buffers**, thread-local logging context / request IDs.

```cpp
#include <iostream>
#include <random>
#include <thread>

int randomInt(int lo, int hi) {
    thread_local std::mt19937 rng{std::random_device{}()};     // one generator per thread, seeded once
    return std::uniform_int_distribution<int>(lo, hi)(rng);
}

thread_local int callCount = 0;                                 // each thread counts its own calls

int main() {
    auto work = [] { for (int i = 0; i < 3; ++i) { randomInt(1, 6); ++callCount; } std::cout << "thread calls: " << callCount << '\n'; };
    std::thread a(work), b(work);
    a.join(); b.join();
}
```

> 🟨 Cautions: destructors of thread-locals run at thread exit (order unspecified between TLS objects); thread pools **reuse threads**, so stale per-thread state can leak between tasks; overuse hides dependencies like globals do.

**TL;DR:** `thread_local` avoids contention by giving each thread private state (RNGs, caches, buffers); remember pooled threads keep their data between tasks.

**Key mappings:**
- `thread_local` → per-thread instance
- `Use` → RNG, scratch buffers, context IDs
- `Caution` → thread-pool reuse, destruction order

---

### Q67: Explain the Monitor Object and Readers–Writer Lock patterns with C++ code (`shared_mutex`).

**Polished answer:**

- **Monitor Object:** a class whose methods are **mutually exclusive** (one internal mutex) and that uses **condition variables** for waiting on state — the object encapsulates its own synchronization (e.g., `BlockingQueue` in Q36).
- **Readers–Writer lock:** allow **many concurrent readers OR one writer** — ideal for read-heavy shared data (config, caches, lookup tables). C++17: `std::shared_mutex` with `std::shared_lock` (read) and `std::unique_lock` (write).

```cpp
#include <iostream>
#include <mutex>
#include <optional>
#include <shared_mutex>
#include <string>
#include <unordered_map>

class RWMap {
    mutable std::shared_mutex m_;
    std::unordered_map<std::string, int> d_;
public:
    std::optional<int> get(const std::string& k) const {
        std::shared_lock<std::shared_mutex> lk(m_);              // many readers allowed
        auto it = d_.find(k);
        if (it == d_.end()) return std::nullopt;
        return it->second;
    }
    void put(const std::string& k, int v) {
        std::unique_lock<std::shared_mutex> lk(m_);              // exclusive writer
        d_[k] = v;
    }
};

int main() {
    RWMap m;
    m.put("a", 1);
    std::cout << *m.get("a") << '\n';
}
```

> 🟨 Writer starvation depends on implementation; `shared_mutex` has higher overhead than `mutex` — use it only when reads dominate and critical sections are non-trivial. Cannot upgrade a shared lock to exclusive without releasing it (deadlock risk).

**TL;DR:** Monitor = object with built-in mutex + condition variables; RW-lock = many readers or one writer via `shared_mutex`, worthwhile only for read-heavy workloads.

**Key mappings:**
- `shared_lock` → read; `unique_lock` → write
- `Monitor` → mutex + condvar inside the class
- `Pitfall` → no lock upgrade, overhead for short sections

---

### Q68: Explain the Future/Promise pattern in C++ (`std::async`, `std::promise`, `std::packaged_task`).

**Polished answer:**

A **future** is a read-only handle to a result that will be available later; a **promise** is the write end. They create a one-shot **channel** between threads, propagating **values or exceptions**.

| Tool | Use |
|---|---|
| `std::async(launch::async, f)` | Start a task, get a `future` (launch policy matters: default may run deferred!) |
| `std::promise<T>` / `future<T>` | Manually fulfil a value from another thread |
| `std::packaged_task<R()>` | Wrap a callable; run it where/when you want (thread pools, Q37) |
| `std::shared_future` | Multiple consumers of one result |

```cpp
#include <future>
#include <iostream>
#include <thread>

int slowSquare(int x) { std::this_thread::sleep_for(std::chrono::milliseconds(100)); return x * x; }

int main() {
    // 1) async
    std::future<int> f = std::async(std::launch::async, slowSquare, 7);

    // 2) promise/future
    std::promise<std::string> p;
    std::future<std::string> pf = p.get_future();
    std::thread t([&p] { p.set_value("done by worker"); });

    // 3) exception propagation
    auto bad = std::async(std::launch::async, []() -> int { throw std::runtime_error("boom"); });

    std::cout << f.get() << '\n';                            // blocks until ready: 49
    std::cout << pf.get() << '\n';
    try { bad.get(); } catch (const std::exception& e) { std::cout << "caught: " << e.what() << '\n'; }
    t.join();
}
```

> 🟨 A `future` returned by `std::async` **blocks in its destructor** until the task completes (so ignoring the result makes the call synchronous). `get()` can be called **once**. For composition (`then`, `when_all`) the standard lacks continuations (use Boost.Asio/folly/libunifex or C++20 coroutines).

**TL;DR:** Future/Promise passes a result (or exception) between threads once; use `async` for simple tasks, `promise` for manual completion, `packaged_task` for pools; mind the blocking destructor and single `get()`.

**Key mappings:**
- `promise` → producer end; `future` → consumer end
- `async` → default policy pitfall
- `Exceptions` → propagate via `get()`

---

### Q69: Explain the Active Object pattern and implement it in C++.

**Polished answer:**

**Intent:** Decouple **method invocation** from **execution** by giving an object its **own thread and a request queue**. Callers enqueue requests (returns a `future`) and the object's private thread executes them **one at a time** — no locks needed *inside* the object because only one thread touches its state.

**Components:** Proxy (public methods) → Activation queue → Scheduler (worker thread) → Servant (real logic) → Future.

```cpp
#include <condition_variable>
#include <functional>
#include <future>
#include <iostream>
#include <memory>
#include <mutex>
#include <queue>
#include <thread>

class ActiveObject {
    std::queue<std::function<void()>> q_;
    std::mutex m_;
    std::condition_variable cv_;
    bool done_ = false;
    std::thread worker_;                                    // declared LAST so everything else is ready before it starts

    void run() {
        for (;;) {
            std::function<void()> job;
            {
                std::unique_lock<std::mutex> lk(m_);
                cv_.wait(lk, [&] { return done_ || !q_.empty(); });
                if (done_ && q_.empty()) return;
                job = std::move(q_.front()); q_.pop();
            }
            job();
        }
    }
public:
    ActiveObject() : worker_([this] { run(); }) {}
    ~ActiveObject() {
        { std::lock_guard<std::mutex> g(m_); done_ = true; }
        cv_.notify_one();
        worker_.join();
    }
    template <class F>
    auto enqueue(F f) -> std::future<decltype(f())> {
        using R = decltype(f());
        auto task = std::make_shared<std::packaged_task<R()>>(std::move(f));
        auto fut = task->get_future();
        { std::lock_guard<std::mutex> g(m_); q_.push([task] { (*task)(); }); }
        cv_.notify_one();
        return fut;
    }
};

class BankAccount : private ActiveObject {                  // all state touched ONLY by the private worker thread
    int balance_ = 0;
public:
    std::future<void> deposit(int x) { return enqueue([this, x] { balance_ += x; }); }
    std::future<int>  balance()      { return enqueue([this] { return balance_; }); }
};

int main() {
    BankAccount acc;
    acc.deposit(100);
    acc.deposit(50);
    std::cout << acc.balance().get() << '\n';               // 150 (requests run in FIFO order)
}
```

**TL;DR:** Active Object = private thread + request queue; callers get futures, state is accessed by one thread so no data races. A building block of actor-style concurrency.

**Key mappings:**
- `Proxy` → public async methods; `Scheduler` → worker thread
- `Servant` → state touched by one thread only
- `Future` → result channel
- `Related` → Actor model, thread pool, event loop

---

### Q70: Explain Immutable Objects and Copy-on-Write (COW). When are they useful in concurrent designs?

**Polished answer:**

- **Immutable object:** state cannot change after construction (`const` members / no setters). Immutable objects are **inherently thread-safe** (no writes → no races), can be shared freely, and are safe hash-map keys. Changes produce **new objects** (e.g., `withName("x")`).
- **Copy-on-Write:** share one buffer among copies; **copy only when someone mutates** and the buffer is shared. Cheap copies, lazy duplication. Persistent data structures and snapshot-style reads (RCU) build on this.

```cpp
#include <iostream>
#include <memory>
#include <string>

// Immutable value object
class Money {
    const long cents_; const std::string cur_;
public:
    Money(long c, std::string cur) : cents_(c), cur_(std::move(cur)) {}
    Money plus(const Money& o) const { return Money(cents_ + o.cents_, cur_); }   // returns a NEW object
    long cents() const { return cents_; }
};

// Copy-on-Write string (single-threaded illustration)
class CowString {
    std::shared_ptr<std::string> d_;
public:
    explicit CowString(std::string s) : d_(std::make_shared<std::string>(std::move(s))) {}
    const std::string& str() const { return *d_; }
    void append(const std::string& x) {
        if (d_.use_count() > 1) d_ = std::make_shared<std::string>(*d_);          // detach before writing
        d_->append(x);
    }
};

int main() {
    CowString a("hello"), b = a;                             // share
    b.append(" world");                                      // b detaches, a unchanged
    std::cout << a.str() << " | " << b.str() << '\n';
    std::cout << Money(100, "INR").plus(Money(50, "INR")).cents() << '\n';
}
```

> 🟨 `use_count()` checks are **not atomic with the subsequent write** → this COW is not thread-safe as written (that's why C++11 forbade COW `std::string`). For concurrency, publish **immutable snapshots** via `std::atomic<std::shared_ptr<const T>>` (C++20) or RCU.

**TL;DR:** Immutable objects are thread-safe by construction; COW shares data until a write forces a copy — great for read-heavy snapshots, but implement it carefully in multi-threaded code.

**Key mappings:**
- `Immutable` → const members, "with-er" methods
- `COW` → `shared_ptr` + detach on write
- `Concurrency` → atomic snapshot publication / RCU

---

### Q71: Explain the Pipes-and-Filters pattern with a C++ pipeline.

**Polished answer:**

**Intent:** Break processing into **independent stages (filters)** connected by **pipes** (data flows from one filter's output to the next's input). Each filter does **one transformation**, can be tested alone, reordered, reused or run in parallel (each stage in its own thread with queues between them). Examples: Unix pipelines (`cat | grep | sort`), compilers, image-processing chains, ETL, middleware.

```cpp
#include <algorithm>
#include <cctype>
#include <functional>
#include <iostream>
#include <string>
#include <vector>

using Filter = std::function<std::string(std::string)>;

class Pipeline {
    std::vector<Filter> filters_;
public:
    Pipeline& add(Filter f) { filters_.push_back(std::move(f)); return *this; }
    std::string run(std::string in) const {
        for (const auto& f : filters_) in = f(std::move(in));        // pipe: output of one = input of next
        return in;
    }
};

int main() {
    Pipeline p;
    p.add([](std::string s) { s.erase(0, s.find_first_not_of(' ')); return s; })                       // trim left
     .add([](std::string s) { std::transform(s.begin(), s.end(), s.begin(), [](unsigned char c) { return std::toupper(c); }); return s; })
     .add([](std::string s) { return s + "!"; });
    std::cout << p.run("   hello pipeline") << '\n';             // HELLO PIPELINE!
}
```

**Parallel variant:** one thread per stage connected by `BlockingQueue`s (Q36) → pipeline parallelism. **C++20 ranges** use the same idea: `v | views::filter(...) | views::transform(...)`.

**TL;DR:** Pipes-and-Filters chains single-purpose transformation stages; in C++ it can be a vector of `std::function`s, queues between threads, or C++20 range pipelines.

**Key mappings:**
- `Filter` → one transformation; `Pipe` → data connection
- `Parallelism` → thread per stage + queues
- `C++20` → `ranges` and `|` operator

---

### Q72: Explain Event Sourcing and CQRS. Show a tiny event-sourced aggregate in C++.

**Polished answer:**

- **Event Sourcing:** instead of storing the **current state**, store the **append-only sequence of events** that led to it. Current state = **fold/replay** of events. Gives a complete **audit log**, time travel, easy debugging, and rebuildable read models. **Snapshots** speed up replay.
- **CQRS (Command Query Responsibility Segregation):** separate the **write model** (commands that validate and emit events) from the **read model(s)** (denormalised projections optimised for queries). Often combined with event sourcing and eventual consistency.

```cpp
#include <iostream>
#include <stdexcept>
#include <variant>
#include <vector>

struct Deposited { int amount; };
struct Withdrawn { int amount; };
using Event = std::variant<Deposited, Withdrawn>;

class Account {
    std::vector<Event> log_;                                 // the source of truth
    int balance_ = 0;                                        // derived state
    void apply(const Event& e) {
        if (auto* d = std::get_if<Deposited>(&e)) balance_ += d->amount;
        else if (auto* w = std::get_if<Withdrawn>(&e)) balance_ -= w->amount;
    }
public:
    void deposit(int a) { record(Deposited{a}); }
    void withdraw(int a) {                                   // command: validate, THEN emit event
        if (a > balance_) throw std::runtime_error("insufficient funds");
        record(Withdrawn{a});
    }
    int balance() const { return balance_; }
    static Account replay(const std::vector<Event>& events) { Account a; for (auto& e : events) a.record(e); return a; }
    const std::vector<Event>& events() const { return log_; }
private:
    void record(const Event& e) { apply(e); log_.push_back(e); }
};

int main() {
    Account a; a.deposit(100); a.withdraw(30);
    Account rebuilt = Account::replay(a.events());           // state rebuilt purely from events
    std::cout << a.balance() << ' ' << rebuilt.balance() << '\n';   // 70 70
}
```

> 🟨 Costs: eventual consistency, event schema evolution/versioning, replay time (use snapshots), harder simple queries (hence CQRS read models), GDPR deletion challenges.

**TL;DR:** Event sourcing stores immutable events and derives state by replay; CQRS splits writes (commands → events) from optimised read models. Great audit/time-travel, but adds complexity and eventual consistency.

**Key mappings:**
- `Event log` → source of truth; `State` → fold of events
- `CQRS` → separate command and query models
- `Snapshots` → speed up replay

---

### Q73: Implement the Circuit Breaker pattern in C++. Explain its states.

**Polished answer:**

**Problem:** repeatedly calling a failing downstream service wastes resources, adds latency and causes **cascading failures**. A circuit breaker **fails fast** after repeated failures and probes for recovery.

| State | Behaviour |
|---|---|
| **Closed** | Calls pass through; failures counted. At threshold → **Open** |
| **Open** | Calls **rejected immediately** until a cooldown elapses → **Half-Open** |
| **Half-Open** | Allow a trial call. Success → **Closed**; failure → **Open** again |

```cpp
#include <chrono>
#include <iostream>
#include <mutex>
#include <stdexcept>

class CircuitBreaker {
    enum class S { Closed, Open, HalfOpen };
    S s_ = S::Closed;
    int fails_ = 0;
    const int threshold_;
    const std::chrono::milliseconds cooldown_;
    std::chrono::steady_clock::time_point openedAt_{};
    std::mutex m_;

    void onSuccess() { std::lock_guard<std::mutex> g(m_); fails_ = 0; s_ = S::Closed; }
    void onFailure() {
        std::lock_guard<std::mutex> g(m_);
        if (s_ == S::HalfOpen || ++fails_ >= threshold_) { s_ = S::Open; openedAt_ = std::chrono::steady_clock::now(); }
    }
public:
    CircuitBreaker(int threshold, std::chrono::milliseconds cooldown) : threshold_(threshold), cooldown_(cooldown) {}

    template <class F>
    auto call(F&& f) -> decltype(f()) {
        {
            std::lock_guard<std::mutex> g(m_);
            if (s_ == S::Open) {
                if (std::chrono::steady_clock::now() - openedAt_ >= cooldown_) s_ = S::HalfOpen;   // probe
                else throw std::runtime_error("circuit open: failing fast");
            }
        }
        try { auto r = f(); onSuccess(); return r; }
        catch (...) { onFailure(); throw; }
    }
};

int main() {
    CircuitBreaker cb(2, std::chrono::milliseconds(200));
    auto flaky = []() -> int { throw std::runtime_error("service down"); };
    for (int i = 0; i < 4; ++i) {
        try { cb.call(flaky); }
        catch (const std::exception& e) { std::cout << "call " << i << ": " << e.what() << '\n'; }
    }
}
```

**Pair with:** timeouts, retries with backoff (Q74), bulkheads, fallbacks (cached/default response). Libraries: Resilience4j, Polly, Hystrix.

**TL;DR:** Circuit Breaker counts failures; when a threshold is hit it opens and fails fast, then half-opens after a cooldown to test recovery — preventing cascading failures.

**Key mappings:**
- `Closed → Open → Half-Open → Closed`
- `Fail fast` → reject while open
- `Pair with` → timeout, retry, fallback, bulkhead

---

### Q74: Implement Retry with exponential backoff and jitter in C++. When should you NOT retry?

**Polished answer:**

**Retry** handles **transient** failures (timeouts, 503, connection reset). **Exponential backoff** doubles the wait each attempt; **jitter** (randomisation) prevents the **thundering herd** where all clients retry in lockstep.

```cpp
#include <chrono>
#include <iostream>
#include <random>
#include <stdexcept>
#include <thread>

template <class F>
auto retry(F f, int maxAttempts, std::chrono::milliseconds base) -> decltype(f()) {
    std::mt19937 rng{std::random_device{}()};
    for (int attempt = 1;; ++attempt) {
        try { return f(); }
        catch (const std::exception&) {
            if (attempt >= maxAttempts) throw;                          // give up: propagate
            auto cap = base * (1 << (attempt - 1));                      // base, 2×base, 4×base ...
            std::uniform_int_distribution<long long> d(0, cap.count());  // "full jitter"
            std::this_thread::sleep_for(std::chrono::milliseconds(d(rng)));
        }
    }
}

int main() {
    int calls = 0;
    int result = retry([&] {
        if (++calls < 3) throw std::runtime_error("transient");
        return 42;
    }, 5, std::chrono::milliseconds(10));
    std::cout << "result=" << result << " after " << calls << " calls\n";
}
```

**Do NOT retry** when: the error is **permanent** (400/404/validation); the operation is **not idempotent** (charging a card twice) unless you use an **idempotency key** (Q80); the circuit is open (Q73); you've exceeded an overall **deadline/retry budget** (retries multiply load).

**TL;DR:** Retry transient failures with capped exponential backoff plus jitter; only retry idempotent operations and respect deadlines and circuit breakers.

**Key mappings:**
- `Backoff` → delay doubles each attempt
- `Jitter` → random delay to avoid synchronised retries
- `Idempotency` → prerequisite for safe retries

---

### Q75: Explain the Saga pattern (orchestration vs choreography) with compensating transactions in C++.

**Polished answer:**

In microservices there is **no distributed ACID transaction** across services. A **Saga** is a sequence of **local transactions**; if one fails, previously completed steps are undone through **compensating transactions** (semantic undo: refund, release stock) — achieving **eventual consistency**.

| Style | How | Pros / Cons |
|---|---|---|
| **Orchestration** | A central coordinator tells each service what to do and runs compensations | Clear flow, easy to monitor / single coordinator to build and scale |
| **Choreography** | Services react to each other's **events** | Loosely coupled / flow hard to follow, cyclic dependencies |

```cpp
#include <functional>
#include <iostream>
#include <stdexcept>
#include <string>
#include <vector>

struct SagaStep { std::string name; std::function<void()> action, compensate; };

class Saga {                                                // orchestrator
    std::vector<SagaStep> steps_;
public:
    Saga& add(std::string n, std::function<void()> a, std::function<void()> c) { steps_.push_back({std::move(n), std::move(a), std::move(c)}); return *this; }
    bool run() {
        std::size_t done = 0;
        try {
            for (; done < steps_.size(); ++done) { std::cout << "DO   " << steps_[done].name << '\n'; steps_[done].action(); }
            return true;
        } catch (const std::exception& e) {
            std::cout << "FAIL " << steps_[done].name << " (" << e.what() << ") -> compensating\n";
            for (std::size_t i = done; i-- > 0;) { std::cout << "UNDO " << steps_[i].name << '\n'; steps_[i].compensate(); }   // reverse order
            return false;
        }
    }
};

int main() {
    Saga order;
    order.add("reserve stock", [] {}, [] {})
         .add("charge card", [] { throw std::runtime_error("card declined"); }, [] {})
         .add("ship order", [] {}, [] {});
    std::cout << (order.run() ? "order placed" : "order cancelled") << '\n';
}
```

> 🟨 Compensations must be **idempotent** and **retryable**; sagas lack isolation (other transactions can see intermediate state) → use semantic locks / pending states.

**TL;DR:** Saga = chain of local transactions with compensating actions for rollback; orchestrated (central coordinator) or choreographed (events). Delivers eventual consistency without distributed locking.

**Key mappings:**
- `Local transaction` → one service step
- `Compensation` → semantic undo in reverse order
- `Orchestration` vs `Choreography`
- `Idempotency` → required for retries

---

### Q76: Explain API Gateway, Backend-for-Frontend (BFF) and Sidecar patterns.

**Polished answer:**

| Pattern | What it is | Responsibilities / Why |
|---|---|---|
| **API Gateway** | Single **entry point** to many microservices | Routing, auth, rate limiting, TLS termination, aggregation, caching. Relates to **Facade** / **Proxy** |
| **Backend-for-Frontend (BFF)** | **One gateway per client type** (web, mobile, TV) | Tailors payloads to each UI; avoids one-size-fits-all API |
| **Sidecar** | A helper process deployed **alongside** a service in the same pod/host | Cross-cutting concerns (logging, mTLS, service discovery, config) without changing the service. Basis of **service mesh** (Envoy/Istio) |
| **Ambassador** | Sidecar acting as outbound proxy | Retries, circuit breaking for calls leaving the service |
| **Service Mesh** | Network of sidecars + control plane | Uniform traffic policy, observability |

**Mapping to classic patterns:** Gateway = Facade + Proxy (+ Chain of Responsibility for filters); Sidecar = Decorator/Proxy at process level.

**TL;DR:** API Gateway = single front door; BFF = a gateway per client type; Sidecar = co-deployed helper for cross-cutting concerns (service mesh).

**Key mappings:**
- `Gateway` → Facade/Proxy at system level
- `BFF` → per-client API
- `Sidecar` → cross-cutting concerns outside the service

---

### Q77: What are the Strangler Fig and Anti-Corruption Layer patterns for legacy migration?

**Polished answer:**

- **Strangler Fig:** migrate a legacy system **incrementally**: put a **facade/router** in front, route one feature at a time to the new implementation, and eventually retire the old one. Avoids risky big-bang rewrites; rollback is trivial (route back).
- **Anti-Corruption Layer (ACL):** a **translation layer** (Adapter + Facade) between your clean domain model and a legacy/external system's model, so the legacy design's concepts don't "corrupt" the new code.

```cpp
#include <iostream>
#include <string>

// Legacy world (ugly DTO we cannot change)
struct LegacyCustomerRec { char fullName[64]; int statusCode; };     // statusCode: 1=active, 2=blocked

// Clean domain model
enum class Status { Active, Blocked };
struct Customer { std::string name; Status status; };

// ACL: the ONLY place that knows both models
class CustomerTranslator {
public:
    static Customer toDomain(const LegacyCustomerRec& r) {
        return {r.fullName, r.statusCode == 1 ? Status::Active : Status::Blocked};
    }
};

int main() {
    LegacyCustomerRec rec{"Asha Rao", 1};
    Customer c = CustomerTranslator::toDomain(rec);
    std::cout << c.name << (c.status == Status::Active ? " (active)\n" : " (blocked)\n");
}
```

**TL;DR:** Strangler Fig replaces a legacy system piece by piece behind a routing facade; an Anti-Corruption Layer translates between legacy and new models to protect your domain design.

**Key mappings:**
- `Strangler` → incremental routing + retire old code
- `ACL` → Adapter/Translator at the boundary
- `Benefit` → low-risk migration

---

### Q78: Explain caching patterns (cache-aside, read-through, write-through, write-back, write-around). Show cache-aside in C++.

**Polished answer:**

| Pattern | Read path | Write path | Trade-offs |
|---|---|---|---|
| **Cache-aside (lazy loading)** | App checks cache → on miss loads DB → fills cache | App writes DB, **invalidates/updates** cache | Simple, most common; stale data risk; cache stampede on cold keys |
| **Read-through** | Cache itself loads from DB on miss | — | Cleaner app code; needs smart cache layer |
| **Write-through** | — | Write goes to cache **and** DB synchronously | Consistent; slower writes |
| **Write-back (write-behind)** | — | Write cache, **flush to DB later** | Fast writes; data-loss risk on crash |
| **Write-around** | — | Write DB only (skip cache) | Avoids polluting cache with write-once data; first read misses |

```cpp
#include <iostream>
#include <optional>
#include <string>
#include <unordered_map>

std::unordered_map<int, std::string> g_db{{1, "Asha"}, {2, "Ravi"}};     // pretend database
std::unordered_map<int, std::string> g_cache;

std::optional<std::string> dbLoad(int id) {
    std::cout << "  (DB hit for " << id << ")\n";
    auto it = g_db.find(id);
    return it == g_db.end() ? std::nullopt : std::optional<std::string>(it->second);
}

std::optional<std::string> getUser(int id) {                          // CACHE-ASIDE
    if (auto it = g_cache.find(id); it != g_cache.end()) return it->second;   // hit
    auto row = dbLoad(id);                                            // miss -> load
    if (row) g_cache[id] = *row;                                      // populate
    return row;
}
void updateUser(int id, const std::string& name) { g_db[id] = name; g_cache.erase(id); }   // invalidate on write

int main() {
    getUser(1); getUser(1);                                           // one DB hit
    updateUser(1, "Asha R."); std::cout << *getUser(1) << '\n';
}
```

**Concerns to mention:** **TTL** and eviction (LRU, Q44), **cache stampede** (request coalescing / locking / jittered TTL), **consistency** (invalidate vs update), hot keys, negative caching.

**TL;DR:** Cache-aside = app manages cache (check → load → populate; invalidate on write). Write-through/back trade latency vs durability; guard against stampedes and stale data.

**Key mappings:**
- `Cache-aside` → app controlled; `Read/Write-through` → cache controlled
- `Write-back` → async flush, risk of loss
- `Hard problems` → invalidation, stampede

---

### Q79: Show how load-balancing algorithms are implemented as Strategy (round-robin, least-connections) in C++.

**Polished answer:**

A load balancer picks a backend per request. Different algorithms = interchangeable **Strategies**.

| Algorithm | Idea | Best when |
|---|---|---|
| Round-robin | Rotate sequentially | Homogeneous servers, similar request cost |
| Weighted round-robin | Rotate proportional to weights | Heterogeneous capacity |
| Least connections | Choose server with fewest active requests | Long/variable request durations |
| IP/consistent hashing | Hash key → server | Session affinity / cache locality |
| Random / power-of-two-choices | Pick 2 random, take the less loaded | Large scale, low coordination |

```cpp
#include <algorithm>
#include <iostream>
#include <memory>
#include <string>
#include <vector>

struct Server { std::string name; int active = 0; };

struct IBalancer {
    virtual ~IBalancer() = default;
    virtual Server& pick(std::vector<Server>& servers) = 0;
};
class RoundRobin : public IBalancer {
    std::size_t next_ = 0;
public:
    Server& pick(std::vector<Server>& s) override { return s[next_++ % s.size()]; }
};
class LeastConnections : public IBalancer {
public:
    Server& pick(std::vector<Server>& s) override {
        return *std::min_element(s.begin(), s.end(), [](const Server& a, const Server& b) { return a.active < b.active; });
    }
};

int main() {
    std::vector<Server> pool{{"A", 0}, {"B", 5}, {"C", 1}};
    std::unique_ptr<IBalancer> lb = std::make_unique<RoundRobin>();
    for (int i = 0; i < 4; ++i) std::cout << lb->pick(pool).name << ' ';          // A B C A
    lb = std::make_unique<LeastConnections>();                                    // swap strategy at runtime
    std::cout << "| " << lb->pick(pool).name << '\n';                             // A
}
```

**TL;DR:** Each balancing algorithm is a Strategy implementing `pick(servers)`; add health checks, weights and consistent hashing as new strategies without changing the balancer.

**Key mappings:**
- `Strategy` → `IBalancer::pick`
- `Round-robin` → index modulo; `Least-conn` → min active
- `Extras` → health checks, weights, consistent hashing

---

### Q80: What are the Transactional Outbox pattern and Idempotency keys? Why are they needed for reliable messaging?

**Polished answer:**

**Dual-write problem:** a service must update its **database** *and* publish a **message**; if one succeeds and the other fails, the system becomes inconsistent.

- **Transactional Outbox:** write the business change **and** an `outbox` row (the message) in the **same local DB transaction**. A separate **relay/poller** (or CDC like Debezium) publishes outbox rows to the broker and marks them sent. → **at-least-once** delivery.
- **Idempotency keys / idempotent consumer:** because delivery can be duplicated (retries, at-least-once), the consumer stores processed **message/request IDs** and **ignores repeats**, making processing effectively **exactly-once**.

```cpp
#include <iostream>
#include <string>
#include <unordered_set>

class PaymentProcessor {
    std::unordered_set<std::string> processed_;                       // in production: DB table with unique constraint
public:
    bool charge(const std::string& idempotencyKey, int amount) {
        if (!processed_.insert(idempotencyKey).second) {              // already seen -> do nothing
            std::cout << "duplicate " << idempotencyKey << " ignored\n";
            return false;
        }
        std::cout << "charged " << amount << " for " << idempotencyKey << '\n';
        return true;
    }
};

int main() {
    PaymentProcessor p;
    p.charge("order-123", 500);
    p.charge("order-123", 500);                                       // network retry -> safe
}
```

**TL;DR:** Outbox guarantees a message is saved atomically with the DB change (publish later, at-least-once); idempotency keys make duplicate deliveries harmless.

**Key mappings:**
- `Outbox` → same transaction + relay
- `Delivery` → at-least-once
- `Idempotency key` → dedupe on the consumer
- `Related` → Saga, retry, event sourcing

---

### Q81: Explain DRY, KISS, YAGNI and the Law of Demeter with C++ examples.

**Polished answer:**

| Principle | Meaning | Violation smell |
|---|---|---|
| **DRY** — Don't Repeat Yourself | One authoritative place for each piece of knowledge | Copy-pasted logic |
| **KISS** — Keep It Simple | Prefer the simplest design that works | Patterns for 2 cases |
| **YAGNI** — You Aren't Gonna Need It | Don't build features/abstractions "just in case" | Unused extension points |
| **Law of Demeter** ("don't talk to strangers") | A method should call only: itself, its parameters, its members, objects it creates | Chains like `a.getB().getC().doIt()` |

```cpp
// Law of Demeter violation: caller knows the internal structure
// customer.getWallet().getCard().charge(50);

// Fix: tell, don't ask — Customer exposes behaviour
class Customer {
    /* Wallet wallet_; */
public:
    bool pay(double amount) { /* internally: wallet_.card().charge(amount); */ return true; }
};
// customer.pay(50);
```

**TL;DR:** DRY (single source of truth), KISS (simple design), YAGNI (no speculative features), Demeter (talk only to immediate friends — "tell, don't ask").

**Key mappings:**
- `DRY` → extract function/template
- `KISS/YAGNI` → avoid over-engineering
- `Demeter` → hide internals, expose behaviour

---

### Q82: What are the GRASP principles?

**Polished answer:**

**GRASP** (General Responsibility Assignment Software Patterns, Craig Larman) guides **who should be responsible for what** in OO design.

| Principle | Idea |
|---|---|
| **Information Expert** | Assign a responsibility to the class that **has the information** needed |
| **Creator** | Class B creates A if B contains/aggregates/closely uses A |
| **Controller** | A non-UI object handles system events (coordinator for a use case) |
| **Low Coupling** | Minimise dependencies between classes |
| **High Cohesion** | Keep a class's responsibilities focused and related |
| **Polymorphism** | Use polymorphic operations instead of type `switch`es |
| **Pure Fabrication** | Invent a class (not from the domain) to achieve low coupling/high cohesion (e.g., Repository) |
| **Indirection** | Add an intermediary to decouple (Mediator, Adapter) |
| **Protected Variations** | Wrap points of likely change behind a stable interface |

**TL;DR:** GRASP = nine responsibility-assignment heuristics; the key ones are Information Expert, Low Coupling, High Cohesion and Protected Variations.

**Key mappings:**
- `Information Expert` → data owner does the work
- `Pure Fabrication` → Repository, Service classes
- `Protected Variations` → interfaces around change

---

### Q83: Explain coupling and cohesion. How do patterns and C++ features reduce coupling?

**Polished answer:**

- **Cohesion** — how strongly the responsibilities of **one module** belong together (aim **high**).
- **Coupling** — how much **modules depend on each other** (aim **low**).

**Types of coupling (worst → best):** content (touching internals) → common/global data → control (passing flags) → stamp (passing whole structs) → **data (only needed values)** → message/interface.

**Ways to reduce coupling in C++**
- Depend on **interfaces** (abstract classes/concepts), not concrete types (DIP, Q2).
- **Dependency Injection** (Q19) rather than `new`/globals.
- **Forward declarations** + **PIMPL** (Q21) to cut include dependencies.
- **Observer / events** (Q5, Q89) instead of direct calls.
- **Facade** (Q14) to hide subsystems; **Law of Demeter** (Q81).
- Avoid `friend` and public data members; use `const&` parameters.

**TL;DR:** Aim for high cohesion within modules and low coupling between them; depend on abstractions, inject dependencies, hide internals and use events/Facade/PIMPL to cut dependencies.

**Key mappings:**
- `High cohesion` → single responsibility
- `Low coupling` → interfaces + DI
- `Compile-time coupling` → forward declarations, PIMPL

---

### Q84: What is the Hollywood Principle ("Don't call us, we'll call you")? Which patterns embody it?

**Polished answer:**

The **Hollywood Principle** is Inversion of Control: a **low-level component** hands control to a **high-level framework**, which calls the component at the right time — instead of components calling the framework. It prevents **dependency cycles** between layers.

**Patterns/mechanisms that use it:** **Template Method** (base class calls overridden hooks), **Observer / callbacks / event handlers**, **Strategy** (context calls your strategy), **Dependency Injection** (container calls your constructor), plugin systems, GUI event loops.

```cpp
#include <functional>
#include <iostream>

class Button {
    std::function<void()> onClick_;
public:
    void setOnClick(std::function<void()> f) { onClick_ = std::move(f); }     // you register ...
    void simulateClick() { if (onClick_) onClick_(); }                         // ... the framework calls you
};

int main() {
    Button b;
    b.setOnClick([] { std::cout << "clicked!\n"; });
    b.simulateClick();
}
```

**TL;DR:** The Hollywood Principle inverts control: you supply code and the framework calls it when needed (callbacks, Template Method, Observer, DI).

**Key mappings:**
- `IoC` → framework calls your code
- `Mechanisms` → callbacks, hooks, listeners, DI
- `Benefit` → decoupled layers

---

### Q85: How do you define "interfaces" in C++ (abstract classes, NVI, concepts)? When to use each?

**Polished answer:**

C++ has no `interface` keyword; use:

| Mechanism | Polymorphism | Use when |
|---|---|---|
| **Abstract class** (pure virtual + virtual dtor) | Runtime | Heterogeneous collections, plugin boundaries, DI of services |
| **NVI** (public non-virtual calls private virtual) | Runtime | You want the base class to enforce pre/post-conditions and keep the virtual part private |
| **Templates + Concepts** (C++20) | Compile-time | Performance-critical generic code, no inheritance needed |
| **Type erasure** (`std::function`, Concept/Model) | Runtime, no inheritance | Value semantics, third-party types |

```cpp
#include <concepts>
#include <iostream>
#include <string>

// Abstract interface with NVI
class Exporter {
public:
    virtual ~Exporter() = default;
    void exportTo(const std::string& path) {          // public, non-virtual: invariant enforced here
        if (path.empty()) return;
        doExport(path);
        std::cout << "exported to " << path << '\n';
    }
private:
    virtual void doExport(const std::string& path) = 0;
};
struct CsvExporter : Exporter { void doExport(const std::string&) override { /* write csv */ } };

// Compile-time interface via concept
template <class T>
concept Serializable = requires(const T& t) { { t.serialize() } -> std::convertible_to<std::string>; };
template <Serializable T> void save(const T& t) { std::cout << t.serialize() << '\n'; }
struct Point { std::string serialize() const { return "1,2"; } };

int main() { CsvExporter().exportTo("a.csv"); save(Point{}); }
```

**TL;DR:** Use abstract classes (with virtual destructors) for runtime interfaces, NVI to keep invariants, and concepts/templates for zero-cost compile-time interfaces.

**Key mappings:**
- `Interface` → pure virtual class
- `NVI` → public non-virtual + private virtual
- `Concepts` → compile-time interface

---

### Q86: What is double dispatch / multiple dispatch? How can C++ emulate it beyond Visitor?

**Polished answer:**

C++ virtual functions dispatch on **one** argument (the object). **Double dispatch** chooses behaviour based on the **dynamic types of two objects** (e.g., Asteroid × Ship collision). Options: **Visitor-style double virtual call**, `dynamic_cast` chains (fragile), `std::variant` + `std::visit` with two variants (multi-dispatch in C++17), or a **dispatch table** keyed by `std::type_index`.

```cpp
#include <iostream>

struct Asteroid; struct Ship;
struct GameObject {
    virtual ~GameObject() = default;
    virtual void collide(GameObject& other) = 0;           // 1st dispatch (on this)
    virtual void collideWith(Asteroid&) = 0;               // 2nd dispatch (on other)
    virtual void collideWith(Ship&) = 0;
};
struct Asteroid : GameObject {
    void collide(GameObject& o) override { o.collideWith(*this); }
    void collideWith(Asteroid&) override { std::cout << "asteroid hits asteroid\n"; }
    void collideWith(Ship&) override     { std::cout << "ship hits asteroid\n"; }
};
struct Ship : GameObject {
    void collide(GameObject& o) override { o.collideWith(*this); }
    void collideWith(Asteroid&) override { std::cout << "asteroid hits ship\n"; }
    void collideWith(Ship&) override     { std::cout << "ship hits ship\n"; }
};

int main() {
    Asteroid a; Ship s;
    GameObject& x = a; GameObject& y = s;
    x.collide(y);                                           // both types resolved at runtime
    y.collide(x);
}
```

**TL;DR:** Double dispatch picks behaviour based on two runtime types, emulated with two chained virtual calls (Visitor), type-indexed tables or two-variant `std::visit`. It is the mechanism behind Visitor.

**Key mappings:**
- `1st virtual call` → on receiver; `2nd` → on argument
- `Modern` → `std::visit(f, v1, v2)`
- `Trade-off` → adding a type touches every class

---

### Q87: Explain lazy initialization and memoization patterns in C++.

**Polished answer:**

- **Lazy initialization:** delay creating an expensive object until first use. In C++: **function-local static** (thread-safe since C++11), `std::call_once`, `std::optional` member, `unique_ptr` created on first access (virtual proxy, Q13).
- **Memoization:** cache a pure function's results keyed by its arguments.

```cpp
#include <iostream>
#include <mutex>
#include <optional>
#include <string>
#include <unordered_map>

class Report {
    mutable std::optional<std::string> cached_;             // lazy member
    mutable std::once_flag once_;
public:
    const std::string& text() const {                       // thread-safe lazy init
        std::call_once(once_, [this] { std::cout << "(building report...)\n"; cached_ = "BIG REPORT"; });
        return *cached_;
    }
};

unsigned long long fib(int n) {                             // memoization
    static std::unordered_map<int, unsigned long long> memo;
    if (n < 2) return n;
    if (auto it = memo.find(n); it != memo.end()) return it->second;
    return memo[n] = fib(n - 1) + fib(n - 2);
}

int main() {
    Report r;
    r.text(); r.text();                                     // built once
    std::cout << fib(80) << '\n';
}
```

> 🟨 Memoization with a `static` map is **not thread-safe** — guard with a mutex or use per-thread caches; unbounded caches leak memory (use LRU, Q44).

**TL;DR:** Lazy init delays costly construction until needed (`static` local / `call_once`); memoization caches pure function results — make both thread-safe and bounded.

**Key mappings:**
- `Lazy` → local static, `call_once`, `optional`
- `Memoization` → map cache for pure functions
- `Pitfall` → races, unbounded growth

---

### Q88: Creational patterns — how do you choose between Factory Method, Abstract Factory, Builder, Prototype and Singleton?

**Polished answer:**

| Question | Choose |
|---|---|
| I need **exactly one** shared instance | **Singleton** (or DI of a single object) |
| I don't know **which subclass** to instantiate | **Factory Method** |
| I need **families** of products that must match | **Abstract Factory** |
| The object has **many parts/options**, must be validated/immutable | **Builder** |
| Creating from scratch is **expensive** or I only have a base pointer | **Prototype** |
| Creating the object is **expensive but reusable** | **Object Pool** |
| Type is chosen from a **string/config at runtime** | **Registry factory** (Q34) |

**Relationships:** Abstract Factories are often implemented with Factory Methods (or Prototypes); Builders can create Composites; factories/builders/prototypes can themselves be Singletons or DI-provided.

**TL;DR:** Singleton = one instance; Factory Method = subclass picks the type; Abstract Factory = families; Builder = complex step-by-step; Prototype = copy; Pool = reuse.

**Key mappings:**
- `Which class?` → Factory Method
- `Which family?` → Abstract Factory
- `How to assemble?` → Builder
- `Copy existing?` → Prototype

---

### Q89: Pub/Sub vs Observer — implement a typed Event Bus in C++.

**Polished answer:**

| | **Observer** | **Publish/Subscribe (Event Bus)** |
|---|---|---|
| Coupling | Observer knows the Subject | Publisher and subscriber **don't know each other** — only the bus/topic/event type |
| Mediator | None (subject holds observers) | **Broker / bus** in the middle |
| Sync/async | Usually synchronous | Often asynchronous, can cross processes (Kafka, MQTT) |
| Filtering | Limited | By topic / event type |

```cpp
#include <functional>
#include <iostream>
#include <string>
#include <typeindex>
#include <unordered_map>
#include <vector>

class EventBus {
    std::unordered_map<std::type_index, std::vector<std::function<void(const void*)>>> subs_;
public:
    template <class E>
    void subscribe(std::function<void(const E&)> handler) {
        subs_[typeid(E)].push_back([h = std::move(handler)](const void* p) { h(*static_cast<const E*>(p)); });
    }
    template <class E>
    void publish(const E& event) const {
        auto it = subs_.find(typeid(E));
        if (it == subs_.end()) return;
        for (const auto& h : it->second) h(&event);
    }
};

struct OrderPlaced { int id; };
struct UserSignedUp { std::string email; };

int main() {
    EventBus bus;
    bus.subscribe<OrderPlaced>([](const OrderPlaced& e) { std::cout << "Billing: invoice for order " << e.id << '\n'; });
    bus.subscribe<OrderPlaced>([](const OrderPlaced& e) { std::cout << "Shipping: pack order " << e.id << '\n'; });
    bus.subscribe<UserSignedUp>([](const UserSignedUp& e) { std::cout << "Mail: welcome " << e.email << '\n'; });
    bus.publish(OrderPlaced{7});
    bus.publish(UserSignedUp{"asha@example.com"});
}
```

> 🟨 Not thread-safe as written (lock around subscribe; copy handlers before publishing, Q5). Distributed buses need ordering, delivery guarantees, dead-letter queues and schema versioning.

**TL;DR:** Pub/Sub puts a bus between publishers and subscribers so neither knows the other; Observer is the direct subject→observer form. A typed bus keys handlers by event type.

**Key mappings:**
- `Observer` → direct; `Pub/Sub` → via broker
- `Typed bus` → `type_index` → handler list
- `Scale-out` → Kafka/RabbitMQ/MQTT

---

### Q90: How do you break circular dependencies between classes/headers in C++?

**Polished answer:**

**Two kinds of cycles:** (1) **Include cycles** (`a.h` ↔ `b.h`) → compile errors; (2) **Design cycles** (A uses B and B uses A) → tight coupling; (3) **Ownership cycles** (`shared_ptr` ↔ `shared_ptr`) → memory leaks.

**Fixes**

| Technique | How |
|---|---|
| **Forward declaration** | `class B;` in `a.h`, use `B*`/`B&` there, include `b.h` only in `a.cpp` |
| **Extract an interface** (DIP) | A depends on `IB`; B implements it → cycle becomes one-directional |
| **Move shared code** to a third module | Both depend on it |
| **Observer / callbacks** | Lower layer notifies upper layer without knowing it |
| **`weak_ptr`** for back-references | Breaks ownership cycle (Q9) |
| **PIMPL** | Hide dependencies in the `.cpp` (Q21) |

```cpp
#include <iostream>
#include <memory>
#include <string>

struct IOrderListener {                                      // interface extracted: Order no longer needs Customer
    virtual ~IOrderListener() = default;
    virtual void onOrderPlaced(int orderId) = 0;
};

class Order {
    IOrderListener* listener_;                               // depends on an interface only
public:
    explicit Order(IOrderListener* l) : listener_(l) {}
    void place(int id) { if (listener_) listener_->onOrderPlaced(id); }
};
class Customer : public IOrderListener {                     // Customer -> Order (one direction in the design)
    std::string name_;
public:
    explicit Customer(std::string n) : name_(std::move(n)) {}
    void onOrderPlaced(int id) override { std::cout << name_ << " notified of order " << id << '\n'; }
};

int main() { Customer c("Asha"); Order o(&c); o.place(42); }
```

**TL;DR:** Break cycles with forward declarations (headers), interfaces/DIP and events (design), and `weak_ptr` (ownership). Keep dependencies pointing one way.

**Key mappings:**
- `Header cycle` → forward declaration
- `Design cycle` → interface extraction / observer
- `Ownership cycle` → `weak_ptr`

---

### Q91: How do design patterns improve testability? Show mocking with a hand-written test double.

**Polished answer:**

Testable design = **seams** where you can substitute collaborators: **DI + interfaces** (Strategy/Factory), no hidden globals (avoid Singleton/Service Locator), **time/randomness/IO injected** (Clock, RNG, FileSystem interfaces).

**Test double types:** **Dummy** (unused filler), **Stub** (canned answers), **Fake** (working lightweight implementation, e.g., in-memory repo), **Spy** (records calls), **Mock** (pre-programmed expectations, verifies interactions — GoogleMock).

```cpp
#include <cassert>
#include <iostream>
#include <string>
#include <vector>

struct IEmailSender {
    virtual ~IEmailSender() = default;
    virtual bool send(const std::string& to, const std::string& body) = 0;
};

class PasswordResetService {
    IEmailSender& mail_;
public:
    explicit PasswordResetService(IEmailSender& m) : mail_(m) {}
    bool reset(const std::string& email) {
        if (email.find('@') == std::string::npos) return false;           // validation
        return mail_.send(email, "Reset your password");
    }
};

struct SpyEmailSender : IEmailSender {                      // spy: records interactions
    std::vector<std::string> recipients;
    bool send(const std::string& to, const std::string&) override { recipients.push_back(to); return true; }
};

int main() {
    SpyEmailSender spy;
    PasswordResetService svc(spy);
    assert(svc.reset("a@b.com"));
    assert(!svc.reset("not-an-email"));
    assert(spy.recipients.size() == 1 && spy.recipients[0] == "a@b.com");   // verify behaviour
    std::cout << "all tests passed\n";

    // GoogleMock equivalent:
    // struct MockSender : IEmailSender { MOCK_METHOD(bool, send, (const std::string&, const std::string&), (override)); };
    // EXPECT_CALL(mock, send("a@b.com", _)).WillOnce(Return(true));
}
```

**TL;DR:** Depend on interfaces and inject collaborators so tests can substitute fakes/spies/mocks; avoid singletons and globals; inject time and I/O.

**Key mappings:**
- `Seam` → interface + injection point
- `Doubles` → dummy, stub, fake, spy, mock
- `Tools` → GoogleTest/GoogleMock

---

### Q92: What is the runtime cost of design patterns in C++? (virtual calls, `std::function`, `shared_ptr`, heap) How do you mitigate it?

**Polished answer:**

| Feature | Cost | Mitigation |
|---|---|---|
| **Virtual call** | Indirect call via vtable; blocks inlining; possible cache/branch-predictor misses | `final` classes/methods (enables **devirtualization**); CRTP/templates (Q20); batch work by type |
| **Heap allocation** (factories, decorators, `make_shared`) | malloc latency, fragmentation, poor locality | Object pools (Q29), arenas, `std::pmr`, value semantics, small-buffer optimisation |
| **`std::function`** | Type-erased indirect call; may heap-allocate large captures | Templates/`auto` for hot paths; `function_ref`; keep captures small |
| **`shared_ptr`** | Atomic ref-count inc/dec, control block, 2 pointers | `unique_ptr` by default; pass `const&`/raw pointers for non-owning use; `make_shared` |
| **Deep decorator/CoR chains** | Many nested virtual calls | Flatten, compile-time composition |
| **Pointer-chasing (trees, `list`)** | Cache misses dominate | Contiguous storage (`vector`), data-oriented design, ECS (Q97) |

```cpp
// final lets the compiler devirtualize: no vtable lookup when the static type is known
struct Codec { virtual ~Codec() = default; virtual int decode(int x) const = 0; };
struct FastCodec final : Codec { int decode(int x) const override { return x + 1; } };
int run(const FastCodec& c) { return c.decode(41); }    // direct, inlinable call
```

> 🟦 **Golden rule:** *measure first* (profiler, benchmark). Choose clarity and correctness first; use static polymorphism only on proven hot paths.

**TL;DR:** Patterns cost indirection, allocation and atomics. Mitigate with `final`, templates/CRTP, pools, `unique_ptr`, value types and cache-friendly layouts — but only after profiling.

**Key mappings:**
- `Virtual` → `final`, CRTP
- `Allocation` → pools/arenas
- `std::function` → templates on hot paths
- `shared_ptr` → atomic overhead, prefer `unique_ptr`

---

### Q93: Exception safety in design patterns — explain the guarantees, why two-phase initialization is an anti-pattern, and constructor failure handling.

**Polished answer:**

**Exception-safety guarantees**

| Level | Promise |
|---|---|
| **Nothrow** | Never throws (`noexcept`) — destructors, swap, move |
| **Strong** | Operation either **succeeds fully or has no effect** (commit-or-rollback) — e.g., copy-and-swap (Q60) |
| **Basic** | No leaks, invariants preserved, but state may change |
| **None** | Leaks/corruption possible 🟥 |

**Constructors may throw** — that's the correct way to report failure: if a constructor throws, the object never exists and its **destructor is not called**, but **fully constructed members/bases are destroyed** — which is why **RAII members** make constructors exception-safe automatically.

```cpp
#include <memory>
#include <stdexcept>
#include <string>

// ANTI-PATTERN: two-phase init — object exists in an invalid state; every method must check initialized_
class BadConn {
    bool ok_ = false;
public:
    BadConn() = default;
    bool init(const std::string& s) { ok_ = !s.empty(); return ok_; }
    void query() { if (!ok_) throw std::logic_error("not initialized"); }
};

// GOOD: the constructor establishes the invariant or throws
class Conn {
    std::unique_ptr<int> handle_;                           // RAII member: freed even if a later line throws
    std::string url_;
public:
    explicit Conn(std::string url) : handle_(std::make_unique<int>(1)), url_(std::move(url)) {
        if (url_.empty()) throw std::invalid_argument("empty url");     // handle_ is cleaned up automatically
    }
    void query() { /* always valid */ }
};

// Factory alternative when exceptions are disabled: return optional / expected
// std::optional<Conn> Conn::tryCreate(std::string url);

int main() { try { Conn c(""); } catch (const std::exception&) {} Conn ok("db://x"); ok.query(); }
```

**Rules:** never throw from destructors (they are `noexcept`); mark moves/swap `noexcept` (containers use `move_if_noexcept`); use RAII for every resource; for patterns like Observer, decide how to handle one observer throwing (catch & log, so the others still run).

**TL;DR:** Aim for strong or at least basic guarantees via RAII and copy-and-swap; let constructors throw to enforce invariants and avoid two-phase init; keep destructors, swap and moves `noexcept`.

**Key mappings:**
- `Strong` → commit-or-rollback; `Basic` → no leaks
- `Constructor failure` → members cleaned, destructor not run
- `Avoid` → `init()` methods, throwing destructors

---

### Q94: Build a generic, variadic factory with perfect forwarding in C++.

**Polished answer:**

A registry factory (Q34) whose creators accept **constructor arguments**. The factory is parameterised on the base type and the argument types; each derived type registers a lambda that forwards arguments to its constructor.

```cpp
#include <functional>
#include <iostream>
#include <memory>
#include <string>
#include <unordered_map>

template <class Base, class... Args>
class Factory {
    using Creator = std::function<std::unique_ptr<Base>(Args...)>;
    std::unordered_map<std::string, Creator> creators_;
public:
    template <class Derived>
    void add(const std::string& key) {
        creators_[key] = [](Args... args) { return std::make_unique<Derived>(std::forward<Args>(args)...); };
    }
    std::unique_ptr<Base> create(const std::string& key, Args... args) const {
        auto it = creators_.find(key);
        if (it == creators_.end()) return nullptr;
        return it->second(std::forward<Args>(args)...);
    }
};

struct Shape { virtual ~Shape() = default; virtual double area() const = 0; };
struct Circle : Shape { double r; explicit Circle(double r) : r(r) {} double area() const override { return 3.14159 * r * r; } };
struct Square : Shape { double s; explicit Square(double s) : s(s) {} double area() const override { return s * s; } };

int main() {
    Factory<Shape, double> f;
    f.add<Circle>("circle");
    f.add<Square>("square");
    for (auto k : {"circle", "square"}) std::cout << k << " area = " << f.create(k, 2.0)->area() << '\n';
}
```

Also useful: `std::make_unique<T>(args...)` itself is a variadic perfect-forwarding factory — know how `std::forward` preserves value category (lvalue/rvalue).

**TL;DR:** A variadic template factory stores `std::function<unique_ptr<Base>(Args...)>` creators and forwards constructor arguments with `std::forward`, giving a type-safe, extensible registry.

**Key mappings:**
- `Variadic templates` → `Args...`
- `Perfect forwarding` → `std::forward<Args>(args)...`
- `Registry` → map of key → creator

---

### Q95: Design a priority task scheduler using the Command pattern in C++.

**Polished answer:**

**Command** objects represent tasks; a **scheduler** stores them in a **priority queue** (and optionally a delay/time dimension) and a worker executes the highest-priority task first. Equal priorities keep **FIFO** order using a **sequence number**.

```cpp
#include <functional>
#include <iostream>
#include <queue>
#include <string>
#include <vector>

struct Task {
    int priority;                                           // larger = more urgent
    unsigned long seq;                                      // tie-breaker for FIFO among equals
    std::string name;
    std::function<void()> run;                              // the Command
};
struct TaskCmp {
    bool operator()(const Task& a, const Task& b) const {
        if (a.priority != b.priority) return a.priority < b.priority;     // max-heap by priority
        return a.seq > b.seq;                                              // earlier seq first
    }
};

class Scheduler {
    std::priority_queue<Task, std::vector<Task>, TaskCmp> pq_;
    unsigned long next_ = 0;
public:
    void submit(std::string name, int priority, std::function<void()> fn) {
        pq_.push(Task{priority, next_++, std::move(name), std::move(fn)});
    }
    void runAll() {
        while (!pq_.empty()) {
            Task t = pq_.top(); pq_.pop();
            std::cout << "running " << t.name << " (p=" << t.priority << ")\n";
            t.run();
        }
    }
};

int main() {
    Scheduler s;
    s.submit("email", 1, [] {});
    s.submit("payment", 10, [] {});
    s.submit("report", 1, [] {});
    s.submit("alert", 10, [] {});
    s.runAll();                                              // payment, alert, email, report
}
```

**Extensions:** time-based scheduling (min-heap by `run_at`), thread-safe with mutex + condition variable (`wait_until`), cancellation tokens, periodic tasks, starvation prevention (priority aging), integrate with thread pool (Q37).

**TL;DR:** Wrap work as Command objects, order them in a `priority_queue` with a sequence tie-breaker for FIFO, and execute; add timers, threads and cancellation as extensions.

**Key mappings:**
- `Command` → `std::function<void()>` task
- `Priority queue` → O(log n) push/pop
- `Seq number` → stable FIFO among equals

---

### Q96: Implement a finite state machine with `std::variant` and `std::visit` (type-safe State pattern).

**Polished answer:**

Model each **state** as a type and each **event** as a type; a `variant` holds the *current state*. A **transition function** (overload set) maps `(State, Event) → State`. The compiler guarantees every state is handled via `std::visit`, and states can carry data (no heap, no virtuals).

```cpp
#include <iostream>
#include <variant>

struct Idle {};
struct Running { int ticks = 0; };
struct Done {};
using State = std::variant<Idle, Running, Done>;

struct Start {}; struct Tick {}; struct Stop {};
using Event = std::variant<Start, Tick, Stop>;

struct Transition {
    State operator()(Idle, Start) const { return Running{}; }
    State operator()(Running r, Tick) const { if (++r.ticks >= 3) return Done{}; return r; }
    State operator()(Running, Stop) const { return Done{}; }
    template <class S, class E> State operator()(S s, E) const { return s; }       // all other pairs: ignore
};

State next(const State& s, const Event& e) { return std::visit(Transition{}, s, e); }

struct NameOf {
    const char* operator()(const Idle&) const { return "Idle"; }
    const char* operator()(const Running&) const { return "Running"; }
    const char* operator()(const Done&) const { return "Done"; }
};

int main() {
    State s = Idle{};
    for (Event e : {Event{Start{}}, Event{Tick{}}, Event{Tick{}}, Event{Tick{}}, Event{Stop{}}}) {
        s = next(s, e);
        std::cout << std::visit(NameOf{}, s) << '\n';
    }
}
```

| | Classic State pattern (Q11) | `variant` FSM |
|---|---|---|
| Allocation | Objects/pointers | Stack, no heap |
| Adding a state | New class (OCP) | Edit variant + transition set |
| Exhaustiveness | Runtime | Compile-time |
| Best for | Open-ended behaviour | Closed, well-defined state sets |

**TL;DR:** A `variant` of state structs plus a `visit`-based transition function gives a type-safe, allocation-free FSM with compile-time exhaustiveness checks.

**Key mappings:**
- `State` → variant alternative; `Event` → variant alternative
- `Transition` → `visit(overloaded, state, event)`
- `Benefit` → no virtuals, no heap

---

### Q97: What is the Entity–Component–System (ECS) pattern and why is it used in games instead of deep inheritance?

**Polished answer:**

**ECS** applies *composition over inheritance* (Q48) and **data-oriented design**:

- **Entity** — just an **ID**.
- **Component** — **plain data** (Position, Velocity, Health), no behaviour.
- **System** — **logic** that iterates over all entities having certain components (MovementSystem processes Position + Velocity).

**Why:** avoids deep hierarchies (`Enemy → FlyingEnemy → ShootingFlyingEnemy`), allows runtime composition (add/remove abilities), and stores components in **contiguous arrays** → **cache-friendly** iteration and easy parallelism. Libraries: EnTT, flecs.

```cpp
#include <iostream>
#include <unordered_map>

using Entity = unsigned;
struct Position { float x, y; };
struct Velocity { float dx, dy; };

struct World {
    std::unordered_map<Entity, Position> positions;          // component stores (real ECS: dense arrays/sparse sets)
    std::unordered_map<Entity, Velocity> velocities;
    Entity next = 0;
    Entity create() { return next++; }
};

void movementSystem(World& w, float dt) {                    // system: works on entities that have BOTH components
    for (auto& [e, v] : w.velocities)
        if (auto it = w.positions.find(e); it != w.positions.end()) {
            it->second.x += v.dx * dt;
            it->second.y += v.dy * dt;
        }
}

int main() {
    World w;
    Entity player = w.create(), tree = w.create();
    w.positions[player] = {0, 0}; w.velocities[player] = {1, 2};
    w.positions[tree]   = {5, 5};                            // no Velocity -> never moves
    movementSystem(w, 1.0f);
    std::cout << w.positions[player].x << ',' << w.positions[player].y << '\n';   // 1,2
}
```

**TL;DR:** ECS = entities are IDs, components are data, systems are logic over component sets. It replaces inheritance trees with composition and yields cache-friendly, parallel-friendly code.

**Key mappings:**
- `Entity` → ID; `Component` → data; `System` → behaviour
- `Benefits` → composition, cache locality
- `Libraries` → EnTT, flecs

---

### Q98: Compare all forms of polymorphism in C++ — virtual functions, CRTP, templates/concepts, `std::variant`, type erasure, function pointers/`std::function` — and when to use each.

**Polished answer:**

| Technique | Binding | Open to new types? | Heterogeneous container? | Overhead | Use when |
|---|---|---|---|---|---|
| **Virtual functions** | Runtime | ✅ Yes (open set) | ✅ `vector<unique_ptr<Base>>` | vtable + indirect call + heap | Plugin/DI boundaries, many types, unknown at compile time |
| **CRTP** | Compile time | ✅ (each type compiled) | ❌ (distinct types) | None | Hot paths, mixins, static interfaces |
| **Templates + Concepts** | Compile time | ✅ | ❌ | None (bloat risk) | Generic algorithms, containers |
| **`std::variant` + `visit`** | Runtime (closed set) | ❌ Closed set (known types) | ✅ `vector<variant<...>>` | Jump table, **no heap** | Finite known alternatives (AST nodes, events, FSM) |
| **Type erasure** | Runtime | ✅ Non-intrusive | ✅ | Indirect call (+heap/SBO) | Value semantics, unrelated/third-party types |
| **Function pointer / `std::function`** | Runtime | ✅ | ✅ | Indirect call | Single-method callbacks |
| **Overloading** | Compile time | — | — | None | Different argument types |

```cpp
// One idea ("area of a shape") in three styles:
// 1) virtual:   struct Shape { virtual double area() const = 0; };   -> vector<unique_ptr<Shape>>
// 2) variant:   using Shape = std::variant<Circle, Rect>;            -> std::visit([](auto& s){ return s.area(); }, shape)
// 3) template:  template<class S> double total(const std::vector<S>& v)   // homogeneous, fastest
```

> 🟦 **Decision guide:** *Open set of types at runtime?* → virtual/type erasure. *Closed set known now?* → `variant`. *Everything known at compile time and speed matters?* → templates/CRTP. *Just one callback?* → `std::function`/lambda.

**TL;DR:** Pick runtime polymorphism (virtual/type erasure) for open type sets, `variant` for closed sets, and templates/CRTP for zero-overhead compile-time polymorphism.

**Key mappings:**
- `Open set` → virtual / type erasure
- `Closed set` → `variant`
- `Compile-time` → templates, concepts, CRTP
- `Callback` → `std::function`

---

### Q99: Rapid-fire revision — one-line definitions of all 23 GoF patterns with a C++ hook.

**Polished answer:**

| # | Pattern | One-liner | C++ hook |
|---|---|---|---|
| 1 | **Singleton** | One instance, global access | Meyers static local |
| 2 | **Factory Method** | Subclass decides which product to create | `virtual unique_ptr<T> create()` |
| 3 | **Abstract Factory** | Create families of related objects | Factory interface with several `make*()` |
| 4 | **Builder** | Step-by-step construction of complex objects | Fluent `Builder&` + `build()` |
| 5 | **Prototype** | Clone existing objects | `virtual clone()` |
| 6 | **Adapter** | Convert one interface to another | Wrapper holding the adaptee |
| 7 | **Bridge** | Decouple abstraction from implementation | Abstraction holds `Implementor&` / PIMPL |
| 8 | **Composite** | Tree of uniformly treated objects | `vector<unique_ptr<Component>>` |
| 9 | **Decorator** | Add behaviour by wrapping | Wrapper with same interface |
| 10 | **Facade** | Simple API over a complex subsystem | One class orchestrating subsystem calls |
| 11 | **Flyweight** | Share intrinsic state among many objects | Factory + `shared_ptr<const T>` cache |
| 12 | **Proxy** | Stand-in controlling access | Same interface, lazy/secured delegation |
| 13 | **Chain of Responsibility** | Pass request along handlers | `next_` pointer / vector of handlers |
| 14 | **Command** | Request as an object (undo/queue) | `execute()/undo()` or `std::function` |
| 15 | **Interpreter** | Evaluate a grammar via AST | Expression class hierarchy |
| 16 | **Iterator** | Sequential access without exposing internals | `begin()/end()` + iterator class |
| 17 | **Mediator** | Central hub for object interaction | Chat-room class |
| 18 | **Memento** | Save/restore object state | Opaque snapshot class (`friend`) |
| 19 | **Observer** | One-to-many change notification | `weak_ptr` list / signals |
| 20 | **State** | Behaviour varies with state | State classes or `variant` FSM |
| 21 | **Strategy** | Interchangeable algorithms | Interface, `std::function` or template policy |
| 22 | **Template Method** | Algorithm skeleton, steps overridden | NVI: public non-virtual + private virtual |
| 23 | **Visitor** | Add operations without changing classes | `accept/visit` or `std::visit` |

**Mnemonic for categories:** *Creational* = "make it", *Structural* = "wire it", *Behavioral* = "make it talk".

**TL;DR:** 5 creational (Singleton, Factory Method, Abstract Factory, Builder, Prototype), 7 structural (Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy), 11 behavioral (Chain, Command, Interpreter, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor).

**Key mappings:**
- `Creational` → object creation; `Structural` → composition; `Behavioral` → interaction
- `Most asked` → Singleton, Factory, Observer, Strategy, Decorator, Builder, Adapter
- `Modern C++` → lambdas, `variant`, RAII replace many class hierarchies

---

### Q100: How should you approach and present a Low-Level Design / design-pattern interview round? (Framework, checklist, common mistakes)

**Polished answer:**

**A 45–60 minute framework**

| Step | Time | What to do |
|---|---|---|
| 1. **Clarify requirements** | 5 min | Functional vs non-functional, scale, actors, constraints, what's *out* of scope. Confirm the language (C++) |
| 2. **Identify entities & relationships** | 5 min | Nouns → classes; verbs → methods; draw has-a / is-a (Q50) |
| 3. **Define interfaces & public API** | 5 min | Signatures first; what must be extensible? |
| 4. **Identify what varies → pick patterns** | 5 min | Strategy (algorithms), State (modes), Observer (events), Factory (creation), Decorator (add-ons)... justify each (Q24) |
| 5. **Write core code** | 15–20 min | Compilable skeleton of the main flow; RAII, `unique_ptr`, `const`-correctness, virtual destructors |
| 6. **Walk through a scenario** | 5 min | Trace one request end-to-end; handle edge cases |
| 7. **Discuss extensions & trade-offs** | 5 min | Concurrency, persistence, scaling, testing, failure handling |

**Checklist of "senior signals" in C++**
- 🟩 Ownership is explicit (`unique_ptr`, references for non-owning).
- 🟩 Interfaces have **virtual destructors**; use `override`/`final`.
- 🟩 Dependencies are **injected**, not global (Q19).
- 🟩 Thread-safety considered (which state is shared? which lock?) (Q36, Q37).
- 🟩 Time/randomness/IO injectable for tests (Q91).
- 🟩 Mention **SOLID** violations you avoided (Q2) and simpler alternatives (lambda instead of a class hierarchy).
- 🟩 State **complexities** (e.g., O(1) LRU, O(log n) parking).

**Common mistakes**
- 🟨 Jumping into code without clarifying requirements.
- 🟨 Forcing patterns everywhere (over-engineering, Q39).
- 🟨 God classes; public data members; raw `new`/`delete`.
- 🟨 Ignoring concurrency and error handling.
- 🟨 Not stating trade-offs ("why Strategy and not an `if`?").

**Frequently asked follow-ups (prepare answers)**
1. *Singleton in a multithreaded program?* → Meyers + mutex for state (Q3, Q65).
2. *How would you unit-test this?* → DI + test doubles (Q19, Q91).
3. *How do you add a new type without modifying existing code?* → OCP via polymorphism/registry (Q34).
4. *Virtual vs templates here?* → open vs closed set, performance (Q98, Q92).
5. *What happens if two threads call this at once?* → identify shared state, locks, atomics (Q36, Q67).
6. *How would you scale it to multiple machines?* → statelessness, cache, queue, idempotency (Q78, Q80).

**Study plan (suggested order):** Top 10 → implement each from memory → Q11–25 → solve 4–5 LLD problems (Q25, Q40–Q46) timed → concurrency set (Q36–Q38, Q65–Q69) → skim Q51–Q100 for breadth.

**TL;DR:** Clarify → model entities → define interfaces → choose patterns by *what varies* → write clean RAII-based C++ → trace a scenario → discuss concurrency, testing and trade-offs. Justify every pattern and avoid over-engineering.

**Key mappings:**
- `Framework` → requirements → entities → API → patterns → code → trace → extend
- `Senior signals` → ownership, DI, thread-safety, testability, complexity
- `Avoid` → over-engineering, God classes, ignoring concurrency

---

# ✅ END OF GUIDE

> **Final revision checklist:** Can you write **Singleton, Factory, Observer, Strategy, Decorator, Builder, Adapter, Command, State** from memory in C++? Can you explain **RAII, SOLID, DI** in 60 seconds each? Can you solve **LRU Cache, Logger, Parking Lot, Vending Machine, Elevator, Rate Limiter** end-to-end? If yes — you are interview-ready. 🚀
