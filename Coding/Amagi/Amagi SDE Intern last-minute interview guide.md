# Amagi SDE Intern: last-minute interview guide

For Kumaresh R · Interview 18 December 2026, 8:30 AM

## Tonight’s plan

1. **Confirm the venue or meeting link now.** The notice lists interviews at VIT Vellore campus, and you are at VIT Amaravati. Ask your placement cell whether you attend online or in person.
2. Read the next section (resume risks). This matters most.
3. Say the introduction and four project pitches aloud twice.
4. Revise testing, API and Linux. This is a QA, automation and migration role more than a pure development role.
5. Skim CS basics, then sleep.

Text in \[brackets\] is for you to fill in. Say only what is true for you.

## Fix these before you walk in

Your project notes show places where the resume or demo could be challenged.

| Claim or area | What the notes show | Safe thing to say |
| --- | --- | --- |
| Validation in “one round trip” | Card payments run a second query for the current date | “One JOIN fetches the validation data; cards need one extra date query.” |
| Trie prefix is “O(k)” | O(k) only reaches the prefix node; collecting words costs extra | “O(k) to find the node, plus the cost of collecting results.” |
| Autocomplete order | Takes the first N in hash-map order, then sorts | “It is not guaranteed to return the alphabetically first N. I would fix that with ordered traversal.” |
| Benchmarks | The notes say each configuration was timed once, although the results file says median of 5 | “Mean latency over 1,000 seeded queries.” Do not say median of 5. |
| Portfolio gain/loss | Price is fetched only when a holding is added; refresh is never started | “Live refresh is not wired up yet.” |
| Portfolio demo | Price history is random data; some pages call routes that do not exist | Do not present charts or calendar as real data. |
| 10,000 RPS (payment gateway) | A target only, with no recorded result | Do not claim it. |
| Your HPE role | Not stated in the notes | Know exactly what you wrote and what teammates wrote. |

Also click through your Live Demo tonight.

## The company and the role

Amagi is a cloud platform for broadcast and streaming media: live production, playout, distribution and ad monetisation. **Amagi NOW** is its unified platform that brings these workflows together. The role is about moving customers onto Amagi NOW and proving nothing broke: automation, validation, regression, load testing and defect tracking.

## Opening scripts

### Tell me about yourself (about 60 seconds)

“I’m Kumaresh, a B.Tech CSE student at VIT Amaravati, graduating in 2027, with a CGPA of 9.09. I mostly work in C++ and Linux. In HPE’s Career Preview Program I worked on an authorization service for a payment gateway that reads Kafka events, validates them against PostgreSQL and publishes the result. On my own I built a Unix shell, a fuzzy search engine and a portfolio tracker. I also do competitive programming, with over 1,000 problems solved. What interests me now is not only making software work but proving that it works, which is why this role appeals to me.”

### Why Amagi?

“Amagi runs video workflows where failure is visible immediately: a broken channel is something viewers see. It is moving customers onto Amagi NOW, and a migration is only successful if it is verified. I want to learn how that is done at real scale.”

### Your background is development. Why a testing and migration role?

“The bugs I learned the most from were ones where the code looked right. In my payment service, a formatting difference made a valid amount look like a mismatch. Testing and automation are engineering work: I would be writing code that checks systems, and I’d learn how large systems fail.”

### What do you know about this role?

“Running migration cycles for customer groups, validating and signing off each one, building automation so fewer steps are manual, load testing, and tracking defects with developers.”

## Project 1: Authorization service (HPE)

### Pitch

“It is a C++17 service in a payment gateway. It consumes payment events from Kafka, hands each to a thread pool, checks user, intent, amount, payment method, card expiry and balance in PostgreSQL, then publishes to an authorized or failed topic. Messages it cannot parse go to a dead-letter topic. My part was \[your exact part; team size\].”

### Follow-ups

**Why a thread pool?** “So the consumer thread never waits on the database. It reads, enqueues and continues.”

**The hardest bug?** “Valid payments failed with amount mismatch. std::to\_string printed the double with six decimals, which did not match the stored two-decimal value. I formatted to two decimals and compared as text. For money, I would use integer paise or a decimal type.”

**How did you prevent SQL injection?** “Parameterized queries with exec\_params and UUID casts.”

**What are its weaknesses?** “Offsets auto-commit before processing finishes, so a crash can lose payments. The task queue is unbounded. A replay can authorize twice because there is no idempotency check. I would commit offsets manually after a confirmed publish, bound the queue and deduplicate on transaction ID.” Note that with parallel workers, manual commits must only advance past offsets that are fully done.

**100 workers but how many DB connections?** “The code defaults to 100 each, but the deployment sets 20 connections, so up to 80 workers wait.”

**Can two payments overspend one wallet?** “Yes. This service only reads the balance; the debit happens later downstream. It needs a reservation or an atomic conditional update.”

**Did you test it?** “This service has no automated tests, which is a gap. I would unit test each rejection reason, then run integration tests with real Kafka and Postgres, including database-down and duplicate-message cases.”

## Project 2: ShellX

Lead with this one: it shows Linux, processes and shell testing.

### Pitch

“ShellX is a Unix shell in C++20 using POSIX calls. It forks and execs commands, supports redirection, multi-stage pipes, background jobs and signal handling, and has a 22-case bash black-box test suite.”

### Follow-ups

**Why close unused pipe ends?** “A reader gets EOF only when every write end is closed. If the parent keeps one open, the pipeline hangs.”

**Why does the SIGCHLD handler only set a flag?** “Few functions are safe inside a signal handler, and calling waitpid there could reap the foreground child before the main code does.”

**Why \_exit?** “So the child does not flush the parent’s copied stdio buffers a second time.”

**fork vs exec?** “fork duplicates the process; exec replaces its program. cd must be a built-in because a child cannot change the parent’s directory.”

**Limitations?** “No process groups, so Ctrl+C can reach background jobs. No backgrounded pipelines, globbing or variables.”

**A bug you know of?** A missing command should exit with 127, but the notes observed 126, because perror can overwrite errno before it is checked. The fix is to save errno first. **Reproduce it before you mention it:** `echo nosuchcmd | ./shellx >/dev/null 2>&1; echo $?`

## Project 3: LexiCore

### Pitch

“A C++20 search engine over 88,344 words. A hash set handles exact match, a trie handles prefixes and a BK-tree handles typos using Levenshtein distance. I compared each with a linear scan: about 271x faster for exact, 49x for prefix and 2.4x for fuzzy.”

### Follow-ups

**How does a BK-tree prune?** “Each child edge is its distance from the parent. If the query is d from a node and I allow n errors, the triangle inequality means matches can only be in edges d−n to d+n.”

**Why only 2.4x for fuzzy?** “With two errors allowed, many branches are still visited, and each visit computes edit distance. A SymSpell-style index is something I would try; I have not built it.”

**Why shuffle before insertion?** “Sorted input gives a less balanced tree. Depth was 27 in file order and 19 shuffled.”

**Why not the bounded edit distance in the tree?** “It returns a placeholder above the limit, and pruning needs the true distance.”

**How do you know it is correct?** “I compare BK-tree results with a brute-force linear scan on random words and queries. That is a test oracle.” This idea is useful for migrations too: compare the old system’s output with the new one’s.

## Project 4: Invest-Tracker

### Pitch

“A React and Express app with Supabase for login and Postgres. Users record stock, gold and silver holdings and see value, gain or loss and allocation. External APIs supply prices and news, with 7-second timeouts on the price calls.”

### Follow-ups

**How does auth work?** “The frontend sends the Supabase JWT; Express middleware validates it with Supabase, and queries filter by user ID.”

**What if Finnhub is down?** “Adding a stock still works: the buy price is stored as the current price.”

**What is CORS?** “A browser rule that blocks cross-origin responses unless the server allows that origin.”

**What would you fix?** “Allow-list the fields on update, stop logging token fragments, validate input, add a scheduled price refresh and add tests.” Also check the gold conversion: the code divides by 28.34, while a troy ounce is 31.1035 g.

## Testing and QA answers

- **Verification vs validation:** verification asks if we built it to the spec; validation asks if it meets the user’s need.
- **Levels:** unit, integration, system, acceptance. Keep many unit tests, fewer integration tests and fewest end-to-end tests.
- **Smoke vs sanity:** smoke is a quick check that the build is usable; sanity is a narrow check of a specific fix or area.
- **Regression vs retesting:** retesting confirms the bug is fixed; regression confirms nothing else broke.
- **Black box vs white box:** testing behaviour from outside vs testing with knowledge of the code.
- **Boundary and equivalence:** for a 1 to 100 field, test 0, 1, 2, 99, 100, 101, plus one value from each valid and invalid class.
- **Severity vs priority:** severity is impact; priority is urgency. A misspelt company name on the home page is low severity, high priority.
- **Bug life cycle:** new, assigned, open, fixed, retest, closed, or reopened.
- **Good bug report:** title, environment, steps, expected, actual, logs or screenshot, severity, reproducibility.
- **Flaky test:** passes and fails without code changes. Check timing, shared data, test order and external services.
- **Mock vs stub:** a stub returns canned data; a mock also checks how it was called.
- **Frameworks:** GoogleTest (C++), JUnit (Java), pytest (Python), Selenium or Playwright (UI). Say which you have used. LexiCore uses plain assert, which is disabled in Release builds with NDEBUG.

### Performance testing

- Load is expected traffic, stress is beyond the limit, spike is a sudden jump, soak is long duration.
- Measure throughput, p50, p95 and p99 latency, error rate, CPU, memory and queue lag.
- Method: set a target, get a baseline, increase load step by step, find the bottleneck, fix, repeat.
- JMeter is a common tool. Claim hands-on use only if you have run it.

### How would you test a login page or video player?

Use this order: functional, negative, boundary, security, performance, compatibility.

- **Login:** valid and invalid credentials, empty fields, lockout, session expiry, injection, HTTPS, many simultaneous logins.
- **Video player:** play, pause, seek, audio and video sync, subtitles, quality switching on a slow network, network loss, ads starting and ending correctly, different devices.

## Migration testing (prepare this well)

### How would you verify a customer migration?

“First I would list what must be the same: channels, assets, metadata, schedules, ad markers, configuration and permissions. Before migrating I would take a snapshot and run a dry run. After migrating I would compare counts, then field values and checksums, then run functional and regression checks such as playback and schedule correctness. I would run old and new in parallel if possible, keep a rollback plan and record a sign-off report. I would automate the comparisons so every customer gets the same checks.”

### How would you automate a semi-automated process?

“Write down every manual step, automate the repetitive and error-prone ones first, make each step safe to re-run, log everything, add validation gates between steps and leave human approval for risky actions.”

### A migration fails halfway. What do you do?

“Stop, check the logs for the last successful step, assess customer impact, then resume if steps are idempotent or roll back. Then record the defect and add a check for it.”

### Find records missing after migration

```sql
SELECT s.id FROM source_assets s
LEFT JOIN target_assets t ON t.id = s.id
WHERE t.id IS NULL;
```

## API testing, curl and Postman

This is in the job description and not on your resume, so type these once tonight.

```bash
curl -i https://api.github.com/users/octocat
curl -s -o /dev/null -w "%{http_code} %{time_total}\n" https://api.github.com
curl -X POST "$URL" -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" -d '{"name":"demo"}'
```

Postman test script:

```javascript
pm.test("status is 200", () => pm.response.to.have.status(200));
pm.test("has id", () => pm.expect(pm.response.json()).to.have.property("id"));
```

- **Methods:** GET reads, POST creates, PUT replaces, PATCH partly updates, DELETE removes. GET, PUT and DELETE are idempotent; POST is not by default.
- **Codes:** 200 OK, 201 created, 204 no content, 400 bad request, 401 unauthenticated, 403 forbidden, 404 not found, 409 conflict, 429 rate limited, 500 server error, 502 bad gateway, 503 unavailable, 504 gateway timeout.
- **What to check:** status, body and schema, headers, auth, invalid input, duplicates and response time.

## Linux, logs and shell

| Need | Command |
| --- | --- |
| Follow a log | `tail -f app.log` |
| Errors with context | `grep -n -C 3 ERROR app.log` |
| Process and CPU | `ps aux`, `top` |
| Memory and disk | `free -h`, `df -h`, `du -sh *` |
| Listening ports | `ss -ltnp` |
| Service logs | `journalctl -u name -f` |
| Permissions | `chmod 755 file`, `chown user file` |
| Stop a process | `kill PID` first, `kill -9 PID` last |

Most frequent errors in a log:

```bash
grep ERROR app.log | sed 's/^[^ ]* [^ ]* //' | sort | uniq -c | sort -rn | head
```

Health check with retries:

```bash
#!/usr/bin/env bash
set -euo pipefail
url="${1:?usage: check.sh URL}"
for i in 1 2 3; do
  if curl -fsS --max-time 5 "$url" >/dev/null; then echo OK; exit 0; fi
  sleep $((i * 2))
done
echo FAIL >&2
exit 1
```

Know `$?`, `$1`, `$@`, quoting, `2>&1` and exit code 0 meaning success.

**A service is slow or down. How do you troubleshoot?** “Confirm the symptom and when it started, check recent changes, check the process and port, read the logs, check CPU, memory, disk and network, then dependencies. Narrow it down, fix or roll back, and document it.”

## CS quick revision

### OOP

- **Encapsulation:** data with controlled access, like your Trie class.
- **Abstraction:** expose what, hide how.
- **Inheritance:** reuse through an is-a relationship.
- **Polymorphism:** overloading is compile time; overriding with virtual functions is run time, usually through a vtable.
- **Virtual destructor:** needed when deleting a derived object through a base pointer.
- **Abstract class:** has a pure virtual function.
- **RAII:** a resource is released when its object is destroyed, like your connection guard.
- **SOLID:** single responsibility, open/closed, Liskov, interface segregation, dependency inversion.

### OS, database and network

- Threads share memory; processes are isolated.
- A mutex has an owner; a semaphore counts permits.
- Deadlock needs mutual exclusion, hold and wait, no preemption and circular wait.
- A zombie has exited but not been reaped; an orphan’s parent has exited.
- ACID is atomicity, consistency, isolation, durability.
- Indexes speed reads and add write and storage cost.
- WHERE filters rows; HAVING filters groups.
- TCP is reliable and ordered; UDP is neither but has less overhead.
- Opening a URL: DNS, TCP or QUIC, TLS, HTTP request, response, render.

### Streaming basics

HLS and DASH split video into small segments listed in a manifest, served through a CDN, with quality switching by bandwidth. Playout sends a scheduled channel to air. FAST means free ad-supported streaming TV. SSAI inserts ads into the stream on the server.

## Coding

With your practice, spend little time here. Rehearse two sum, valid parentheses, first non-repeating character, reverse a linked list, merge intervals, LRU cache and second highest salary in SQL:

```sql
SELECT MAX(salary) FROM emp
WHERE salary < (SELECT MAX(salary) FROM emp);
```

Before coding, ask about inputs and edge cases. After coding, state complexity and list test cases. That last step counts in a QA-leaning role.

## Behavioral scripts

### A challenge you solved

“In the authorization service, valid payments were rejected for amount mismatch. I traced it to how the double was converted to text, changed the comparison to a fixed two-decimal format and learned to treat money and formats carefully.”

### A mistake or something you missed

“In LexiCore my tests passed, but autocomplete did not guarantee the alphabetically first results, because my test dictionaries were too small to show it. I now test with realistic data and compare against a simple reference.” Reproduce this first with `prefix a 5`.

### Teamwork or disagreement

“In \[project\], \[teammate\] and I disagreed about \[issue\]. I \[what you did: listened, tested both, agreed on criteria\]. The result was \[outcome\].” Use a real event.

### Learning something quickly

“For the HPE service I had to work with \[the tools that were new to you\]. I built a small version first, read the documentation and then integrated it.”

### Strength and weakness

“My strength is debugging down to the cause. My weakness is that I have left tests until late; my payment service has none. I now want tests written alongside the feature.” Use it only if it matches you.

### Other short ones

- **Five years:** “A strong engineer who owns a system end to end, including its quality.”
- **Manual, repetitive work?** “Yes. I need to do it to understand it, and then I would automate what I safely can.”
- **JIRA, Confluence, Agile:** “\[I have used them / I have not used them professionally\], and I know tickets move through a sprint board and decisions are documented.”
- **AI tools:** “I use \[tools\] for \[tasks\], and I verify the output by running and testing it.”
- **Relocation and dates:** “I can work in Bengaluru from \[date\] to \[date\].” The internship is 5 months.

### Amagi values

| Value | Story to use |
| --- | --- |
| Be Vulnerable, Be You | The LexiCore miss |
| Goodness Wins | Stating a project’s limits honestly |
| Have Fun with Challenges | The amount-mismatch bug |
| Think Macro, Do Micro | ShellX: a whole shell, with care over every pipe descriptor |

## Questions to ask them

1. Which migration steps are still manual, and which would an intern work on?
2. How do you decide a customer migration is ready for sign-off?
3. What does a strong intern achieve in five months?

## Morning checklist

- Resume copies, college ID and pen, or laptop, charger, camera and network if online.
- GitHub and Live Demo open and checked.
- If you do not know an answer: “I haven’t used that. Here is how I would approach it.”
