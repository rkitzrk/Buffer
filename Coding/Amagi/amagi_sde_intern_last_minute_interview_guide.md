# Amagi Labs — SDE Intern Last-Minute Revision Guide
**Interview Date:** 18th Dec 2026, 8:30 AM | **Role:** SDE Intern (5 Months, Bengaluru)  
**Candidate:** Kumaresh R (VIT Amaravati, B.Tech CSE, CGPA 9.09)

---

## 1. 60-Second Cheat Sheet: Know Amagi & The Role
* **What Amagi does:** Emmy-winning cloud platform powering the modern video economy (broadcast + streaming workflows, automated playout, real-time ad monetization).
* **Scale:** 9,000+ channels, 300+ distributors, 500,000+ hours of content, 26B+ ad impressions. Clients: CBS, BBC, NBC, NBA, DAZN, Olympics, Super Bowl.
* **Your Role Focus:** Moving customers onto **Amagi Now** (advancing from semi-automated to **full automation**), validation/regression checks, performance/load testing, API testing, Linux log troubleshooting, and collaborating with dev teams.
* **Your Unfair Advantage:**
  * **Linux & Shell:** You literally built a POSIX Unix shell (`ShellX`) + Bash test suite.
  * **Backend & Systems:** C++17 Kafka-to-Postgres service (`HPE Authorization Service`).
  * **Testing & Validation:** Oracle/property testing + ASan/UBSan (`LexiCore`).
  * **APIs:** REST APIs, JWT auth, timeouts & fallbacks (`Invest-Tracker`).

---

## 2. Scripted Opener: "Tell Me About Yourself" (60–75 sec)
> *"Hi, I'm Kumaresh, a final-year B.Tech CSE student at VIT Amaravati with a 9.09 CGPA. I'm a systems-oriented software engineer who enjoys building reliable backend tools and validating them thoroughly.*
>
> *Recently, during my Career Preview Program at HPE, I built a C++17 payment Authorization Service that consumes Kafka events, runs a single-round-trip parameterized PostgreSQL validation query, and uses a thread pool and RAII connection pool to keep the consumer non-blocking.*
>
> *Outside of that, I love low-level Linux and testing: I built **ShellX**, a POSIX Unix shell in C++20 with pipes, redirection, and signal handling validated by a 22-case Bash test suite; **LexiCore**, a fuzzy search engine verified with randomized oracle tests under ASan/UBSan; and **Invest-Tracker**, a full-stack REST API app with JWT auth and upstream timeout fallbacks. I've also solved 1,000+ DSA problems, reaching Specialist on Codeforces.*
>
> *What excites me about Amagi is the scale of your cloud media workflows—and this role specifically blends automation, Linux troubleshooting, API validation, and software engineering, which is right in my sweet spot."*

---

## 3. Project Deep-Dives (Scripts + Tough Follow-Ups)

### A. HPE Authorization Service (C++17, Kafka, PostgreSQL)
**30-Second Pitch:**
> *"It's a C++17 microservice using `librdkafka` and `libpqxx`. It consumes `payment_initiated` events, validates user existence, intent, amount, card expiry, and wallet balance in PostgreSQL via a single 4-table `LEFT JOIN`, and publishes to `payment_authorized` or `payment_failed`. Unparseable JSON goes to a Dead-Letter Topic (`payment_initiated.DLT`). To avoid blocking the Kafka consumer on DB I/O, I decoupled processing with a C++ thread pool and a thread-safe connection pool using RAII guards."*

**Likely Follow-Up Questions & Scripted Answers:**
1. **Why a thread pool instead of processing directly in the consumer thread?**
   * *Script:* "If the consumer thread blocks on a slow DB query, it stops polling Kafka, which can trigger a consumer group rebalance and tank throughput. With `enqueue_detach`, the consumer hands off the payload immediately and keeps polling."
2. **Tell me about a tricky bug you fixed here.**
   * *Script:* "We hit false 'amount mismatch' failures because `std::to_string(double)` produced floating-point noise like `13644.959999` against Postgres `numeric(15,2)`. I fixed it by formatting the amount with `std::fixed << std::setprecision(2)` and comparing against `pi.amount::text`."
3. **How do you prevent connection leaks and SQL injection?**
   * *Script:* "For leaks, I wrapped borrowed connections in an RAII `ConnectionGuard` so the destructor always returns the connection to the pool—even on exceptions. For SQL injection, I used `libpqxx`'s server-side parameterized queries (`exec_params`) with explicit `$n::uuid` casts."
4. **Honest Trade-Offs (Say this if probed on reliability/scale—shows senior-level maturity):**
   * *Delivery guarantee:* "Right now it uses `librdkafka`'s default auto-commit, so if a pod crashes with tasks in the unbounded thread-pool queue, messages can be lost; on replay, duplicates can happen. My next step would be manual offset commits after publish, a bounded queue for backpressure, and idempotency keyed on `transaction_id`."
   * *Concurrency/Double-spend:* "The service only checks balance; debiting happens downstream in the persistence worker, so concurrent payments from one wallet could both pass without a balance reservation or `SELECT FOR UPDATE`."

---

### B. ShellX — Unix Shell (C++20, Linux/POSIX) *(Highlight for Amagi's Linux/Shell requirement!)*
**30-Second Pitch:**
> *"ShellX is a Linux shell in C++20 built directly on POSIX syscalls—`fork`, `execvp`, `waitpid`, `pipe`, `dup2`, and `sigaction`. It supports built-ins (`cd`, `pwd`, `exit`, `jobs`), I/O redirection (`>`, `>>`, `<`), multi-stage pipelines up to 16 commands, and background jobs, verified by a 22-case Bash black-box test suite."*

**Likely Follow-Up Questions & Scripted Answers:**
1. **Why did your pipeline hang initially, and how did you fix it?**
   * *Script:* "A reader on a pipe only receives EOF when *all* write-end file descriptors are closed. Because the parent kept pipe write ends open after forking, downstream commands like `wc -l` hung forever. The fix was a strict rule: every child closes all pipe fds after `dup2`, and the parent closes all pipe fds immediately after forking."
2. **Why is your `SIGCHLD` handler flag-only, and why `_exit()` instead of `exit()`?**
   * *Script:* "Only async-signal-safe functions can run in a signal handler, and calling `waitpid(-1)` inside `SIGCHLD` could steal the foreground child's status and cause `ECHILD`. So the handler only sets a `volatile sig_atomic_t` flag, and the main REPL loop reaps background jobs safely. For `_exit()`, if `execvp()` fails in a child, calling `exit()` would flush inherited `stdio` buffers a second time—`_exit()` terminates cleanly without double-flushing."
3. **Why must `cd` be a built-in?**
   * *Script:* "Working directory is per-process. If `cd` ran in a forked child, only the child's directory would change and the parent shell would stay where it was."

---

### C. LexiCore — Fuzzy Search Engine (C++20, Testing & Benchmarking)
**30-Second Pitch:**
> *"LexiCore answers exact, prefix, and fuzzy queries over an 88,344-word dictionary using a hash set, Trie, and BK-tree with custom Levenshtein distance and `std::unique_ptr` ownership. On 1,000 seeded queries, it achieved 271x speedup for exact, 49x for prefix, and 2.4x for fuzzy over linear scan."*

**Likely Follow-Up Questions & Scripted Answers:**
1. **How did you prove your BK-tree pruning never drops valid matches?**
   * *Script:* "I wrote a differential oracle test (`linearFuzzySearch`) and ran 200 randomized queries across 500 random words and 4 edit-distance thresholds, plus 1,000-case property tests for Levenshtein symmetry and triangle inequality—all passing cleanly under ASan and UBSan."
2. **Why can't BK-tree search use a bounded edit distance?**
   * *Script:* "BK-tree pruning relies on the triangle-inequality range `[d - k, d + k]`. A bounded edit distance returns a sentinel (`k + 1`) when the true distance is larger, which corrupts the range and silently skips valid subtrees."
3. **Why did you shuffle words before inserting into the BK-tree?**
   * *Script:* "Sorted input creates skewed, deep trees. Shuffling with a fixed seed reduced the max depth on our 88K dictionary from 27 down to 19."

---

### D. Invest-Tracker (React, Node/Express, Supabase, REST APIs)
**30-Second Pitch:**
> *"A full-stack portfolio tracker where users track stocks and precious metals. Express validates Supabase JWTs in middleware, scopes queries by `user_id`, and integrates Finnhub, MetalPriceAPI, and Marketaux with 7-second timeouts and a buy-price fallback so an upstream API outage never blocks adding a holding."*

**Likely Follow-Up Questions & Scripted Answers:**
1. **How does authentication and data isolation work?**
   * *Script:* "The React Axios interceptor attaches `Bearer <access_token>`. Express middleware validates it via `supabase.auth.getUser(token)`, attaches `req.user`, and every DB query filters by `.eq('user_id', req.user.id)`. For production hardening, I'd also enforce PostgreSQL Row-Level Security (RLS) so a missed app-level filter can never leak data."

---

## 4. Role-Specific Technical Rapid-Fire (Amagi JD Focus)

### A. Linux, Log Analysis & Shell Scripting
* **Tail & filter live logs for errors with context:**
  ```bash
  tail -f app.log | grep -iE "error|exception|timeout" -C 3
  ```
* **Count top 5 error types in a log file:**
  ```bash
  grep "ERROR" app.log | awk '{print $4}' | sort | uniq -c | sort -nr | head -5
  ```
* **Check what is using port 8080 / high CPU / disk space:**
  * Port: `ss -tulpn | grep 8080` or `lsof -i :8080`
  * CPU/Memory: `top` / `htop`, `ps aux --sort=-%cpu | head -10`, `free -h`
  * Disk: `df -h` (filesystem), `du -sh *` (directory size)
* **Process states:** `R` (Running), `S` (Interruptible sleep), `D` (Uninterruptible I/O sleep), `Z` (Zombie—exited, waiting for parent `waitpid`), `T` (Stopped).
* **Safe Bash script header:** `set -euo pipefail` (`-e` exit on error, `-u` error on unset var, `-o pipefail` fail if any command in a pipe fails).

### B. API Testing (`curl`, Postman, REST)
* **Testing a POST endpoint with `curl`:**
  ```bash
  curl -i -X POST https://api.example.com/v1/migrate \
    -H "Authorization: Bearer $TOKEN" \
    -H "Content-Type: application/json" \
    -d '{"customerId":"123","dryRun":true}'
  ```
* **Key HTTP Status Codes:**
  * `200 OK`, `201 Created`, `204 No Content`
  * `400 Bad Request`, `401 Unauthorized` (not authenticated), `403 Forbidden` (authenticated, no permission), `404 Not Found`, `409 Conflict`, `429 Too Many Requests`
  * `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable`, `504 Gateway Timeout`
* **Idempotency:** `GET`, `PUT`, `DELETE` are idempotent (repeating them produces the same state). `POST` is not—unless you pass an `Idempotency-Key` header.

### C. Testing, QA & Migration Automation (Core to this Role!)
* **Question: "How would you design an automated migration pipeline to move customers onto Amagi Now?"**
  * *Scripted 5-Step Framework:*
    1. **Pre-Migration Validation (Dry Run):** Run automated schema, config, and dependency checks against the customer cohort before touching production.
    2. **Idempotent Execution:** Make migration scripts idempotent and resumable (checkpointing state) so a network blip doesn't leave a customer half-migrated.
    3. **Automated Post-Migration Verification:** Compare source vs. target state (checksums, API health checks, smoke tests, channel/workflow parity).
    4. **Regression & Load Testing:** Run automated regression suites and simulate peak load (latency p95/p99, error rates, resource usage) before sign-off.
    5. **Rollback & Observability:** Always have a tested rollback path, structured logs, and clear JIRA/alerting on any anomaly.
* **Testing Types (1-liner definitions):**
  * **Unit:** Tests a single function/class in isolation (fast, mocked dependencies).
  * **Integration:** Tests interactions between components (e.g., API + DB + Kafka).
  * **Regression:** Re-running existing tests after a change to ensure nothing broke.
  * **Smoke vs. Sanity:** Smoke = broad, shallow check ("does the build start?"); Sanity = narrow, deep check after a specific bug fix.
  * **Load vs. Stress:** Load = expected peak traffic; Stress = pushing beyond limits to find the breaking point and verify graceful recovery.

### D. Core CS & C++ Quick Refresh
* **OOP 4 Pillars:** Encapsulation, Abstraction, Inheritance, Polymorphism (compile-time: overloading/templates; runtime: `virtual` functions + vtable).
* **C++ Smart Pointers:** `unique_ptr` (exclusive ownership, zero overhead), `shared_ptr` (ref-counted shared ownership), `weak_ptr` (breaks cyclic references).
* **RAII:** Resource Acquisition Is Initialization—tie resource lifetime (memory, locks, DB connections, file descriptors) to object scope so destructors clean up automatically.
* **Process vs. Thread:** Process has isolated address space (heavy); threads share heap/code/fds within a process, own stack/registers (lightweight, need mutexes/atomics).
* **Deadlock 4 Conditions:** Mutual Exclusion, Hold and Wait, No Preemption, Circular Wait. (Fix: lock ordering or timeouts).
* **SQL:** `INNER JOIN` (matches only) vs `LEFT JOIN` (all left rows + matching right or `NULL`). **ACID:** Atomicity, Consistency, Isolation, Durability. **Indexing:** B-Tree speeds up reads (`O(log n)`), slows down writes, uses extra space.

---

## 5. Behavioral & "The Amagi Way" (STAR Scripts)

### 1. "Why Amagi? Why this SDE Intern role?"
> *"Amagi powers mission-critical live broadcasts like the Olympics and Super Bowl at massive cloud scale—where reliability isn't optional. This SDE Intern role sits right at the intersection of software engineering, automation, Linux systems, and quality—specifically taking customer migrations on Amagi Now from semi-automated to fully automated. Given my background building a C++17 Kafka service, a POSIX shell, and automated test suites, I can contribute quickly while learning cloud media workflows at scale."*

### 2. Value: *Think Macro, Do Micro* (Big vision + relentless precision)
* **Story (HPE Amount-Mismatch Bug):**
  * **S/T:** Our payment authorization service needed to validate transactions accurately at high throughput, but valid payments were failing with "amount mismatch."
  * **A:** Instead of brushing it off as bad test data, I traced the exact bytes between C++ `double` formatting and PostgreSQL `numeric(15,2)`. I saw `std::to_string` introducing floating-point drift (`13644.959999`) and fixed it by formatting to 2 decimals and comparing against `pi.amount::text`.
  * **R:** Eliminated the false rejections and ensured financial validation matched the database's exact precision.

### 3. Value: *Have Fun with Challenges* (Obstacles as opportunities)
* **Story (ShellX Pipeline Hang):**
  * **S/T:** Multi-stage pipelines like `cat file | grep foo | wc -l` froze indefinitely in ShellX.
  * **A:** Rather than guessing, I traced file descriptor ownership across `fork()` and `dup2()` and realized the parent still held pipe write ends open, blocking EOF. I enforced a strict fd-closure rule across parent and children and added multi-stage pipe cases to my 22-test Bash suite.
  * **R:** Every pipeline terminated cleanly with zero hangs, and it deepened my understanding of Linux internals.

### 4. Value: *Be Vulnerable, Be You* (Admitting a mistake / learning fast)
* **Story (LexiCore BK-Tree Sentinel & Oracle Testing):**
  * **S/T:** While optimizing fuzzy search, I initially considered using a bounded edit distance inside the BK-tree to save CPU.
  * **A:** When I analyzed the pruning math and wrote a randomized linear-scan oracle, I realized a bounded sentinel corrupts the triangle-inequality interval `[d-k, d+k]` and silently drops valid matches. I owned the mistake, switched BK search to true edit distance, and documented the invariant directly in the code.
  * **R:** All 29 unit, oracle, and property tests passed cleanly under ASan/UBSan.

### 5. Value: *Goodness Wins* (Integrity, even when it's harder)
* **Story (Honest Engineering Trade-offs):**
  * **S/T:** When building projects under tight deadlines, it's tempting to claim "100% production-ready" or hide edge cases.
  * **A:** I make it a habit to explicitly document known limitations—for example, in Invest-Tracker, adding a 7-second timeout and buy-price fallback so users aren't blocked during a Finnhub outage, while being transparent about what still needs RLS or automated tests.
  * **R:** It builds trust with teammates and makes handoffs and code reviews much faster.

---

## 6. Smart Questions to Ask the Interviewer
1. *"What are the biggest bottlenecks right now in moving customer migrations onto Amagi Now from semi-automated to fully automated?"*
2. *"What does a typical week look like for an SDE Intern on this team—how is time split between building automation frameworks, writing tests, and troubleshooting live migrations?"*
3. *"What makes an intern stand out in their first 30 to 60 days at Amagi?"*

---

## 7. Tomorrow Morning (8:30 AM) Checklist
* [ ] Re-read your **60-second intro** out loud twice.
* [ ] Keep **2 copies of your resume** + college ID + pen/notepad ready.
* [ ] If asked a coding/DSA question: **Clarify constraints → Brute force → Optimize → Dry run edge cases → Code cleanly.**
* [ ] If you don't know a specific tool (e.g., a proprietary Amagi tool), say: *"I haven't used X directly, but conceptually it's similar to Y that I've used—here's how I'd approach it."*

**You've got strong systems fundamentals, real C++/Linux depth, and 1,000+ DSA problems behind you. Stay calm, think out loud, and good luck!**