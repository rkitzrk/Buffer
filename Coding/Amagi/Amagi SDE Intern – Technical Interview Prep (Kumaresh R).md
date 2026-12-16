# Amagi SDE Intern: Technical Interview Prep

*Prepared for Kumaresh R · Interview: 18 Dec 2026, 8:30 AM, VIT Vellore*

## 0. Read this first

- The title says “SDE Intern”, but the job description is really **test automation, QA and customer migration** (moving customers onto Amagi Now, validation, regression, sign-off, load testing). Expect questions on testing, Linux, shell, logs, API testing (curl/Postman), OOP, light DSA, and your projects.
- All scripted answers below are built **only from your resume**. Anything in \[square brackets\] is a detail only you know, so fill it in with something true. Interviewers dig into projects, so never claim something you didn’t do.
- Use the scripts as a skeleton and say them in your own words. Don’t memorise word for word.
- You have two days. Suggested split: **16 Dec**: sections 3, 4, 5 plus hands-on with curl. **17 Dec**: sections 6, 7, 8, 9, then a mock run out loud and sleep.

## 1. What they are really hiring for

**Your strengths (lean on these):**

- Real testing instincts already on your resume: oracle/differential testing (LexiCore), 1,000-case property tests, ASan/UBSan runs, a 22-case black-box suite (ShellX), seeded benchmarks.
- Linux and POSIX depth (fork/exec/pipes/signals), which maps directly to “Linux fundamentals” and troubleshooting.
- Backend and event-driven work (Kafka, PostgreSQL, REST, JWT), which maps to API and migration validation.
- Strong CS fundamentals and C++ (the JD lists C++ as acceptable).

**Your gaps (prepare honest answers, see section 9):** Postman/curl is not on your resume, no Python, no JIRA/Confluence, no formal load-testing tool, no “shell scripting” line (ShellX is a shell *implementation*, which is different).

## 2. Your 60-second pitch (Tell me about yourself)

> I’m Kumaresh, a third-year CSE student at VIT Amagi’s neighbour campus in Amaravati, CGPA 9.09. I’m a competitive programmer: Specialist on Codeforces and over a thousand problems solved. But what I enjoy most is making systems *correct and reliable*. At HPE’s career preview program I built a Kafka-based authorization service in C++ for a payment gateway, and a lot of that work was finding and fixing correctness bugs, like a false amount-mismatch caused by floating-point formatting. In my projects I test heavily: LexiCore’s fuzzy search is validated against a linear-scan oracle and property tests under sanitizers, and my Unix shell has a 22-case black-box suite. This role’s mix of automation, validation and troubleshooting is exactly the kind of work I want to do, and Amagi’s scale, 9,000+ channels, is the kind of system where careful testing matters.

*(Fix the college wording to match how you actually introduce VIT-AP/Amaravati. Keep it under a minute.)*

## 3. Testing fundamentals: questions and answers

**Q1. Explain the testing pyramid.**

> Many fast unit tests at the base, fewer integration tests in the middle, and a small number of end-to-end tests on top. The lower layers are cheap, fast and stable; end-to-end tests are slow and brittle, so I keep them for critical user flows. In LexiCore my tests are mostly unit and property level, while in the HPE service the interesting bugs only showed up at integration level, where Kafka, the thread pool and PostgreSQL interact.

**Q2. Smoke vs sanity vs regression testing?**

> Smoke is a quick check that the build is basically alive, e.g. the service starts and a health endpoint returns 200. Sanity is a narrow check that a specific fix or change works. Regression is re-running existing tests to make sure old behaviour didn’t break. For migrations I’d run smoke right after a customer is moved, then a regression suite before sign-off.

**Q3. Black-box vs white-box testing?**

> Black-box tests behaviour from inputs and outputs without looking at the code. White-box uses knowledge of the internals to cover branches and paths. My ShellX suite is black-box: 22 cases that run commands, pipelines and redirections and compare output. For LexiCore I used white-box thinking too, since I knew BK-tree pruning depends on the triangle inequality, so I tested thresholds around the pruning boundary.

**Q4. How do you design test cases for a feature?**

> I use equivalence partitioning and boundary value analysis, then add negative cases and state or ordering cases. Take the payment authorization: amount just below, equal to and just above the available balance; zero and negative amounts; an expiry exactly now, yesterday and tomorrow; unsupported payment method; missing fields; and duplicate events. Then I think about what can go wrong between components: a DB timeout, a malformed Kafka message.

**Q5. What goes into a good bug report? Severity vs priority?**

> Title, environment and version, exact steps to reproduce, expected vs actual result, logs or screenshots, and frequency. Severity is the technical impact (data loss, crash), priority is how urgently the business wants it fixed. A typo on the home page can be low severity but high priority; a crash in a rarely used admin screen can be high severity but lower priority. I also add what I already ruled out, which saves developers time.

**Q6. What should be automated and what shouldn’t?**

> Automate things that are repetitive, stable, high-value or run often: regression suites, smoke checks, data validation, and anything that must be consistent across many customers. Don’t automate one-off checks, rapidly changing UI, or exploratory testing where human judgment finds the surprises. Automation also needs maintenance, so I judge the payoff before writing it.

**Q7. How do you handle flaky tests?**

> First confirm it’s flaky by re-running and looking at logs. Common causes are timing and sleeps, shared state, test ordering, network dependency, and race conditions. I fix the root cause (wait on a condition instead of sleeping, isolate data, mock the external call) rather than just adding retries. Retries can hide real bugs, so I track flaky tests separately. I hit this in Invest-Tracker: upstream APIs can be slow or down, so I added 7-second timeouts and a fallback instead of letting calls hang.

**Q8. Performance vs load vs stress vs soak vs spike testing?**

> Performance is the umbrella term. Load testing checks behaviour at expected traffic. Stress pushes beyond capacity to find the breaking point and how it fails. Soak runs for hours to find leaks and degradation. Spike is a sudden jump in traffic. I watch p50, p95 and p99 latency (not just the average), throughput, error rate, and CPU, memory and connection usage. Tools I know of are JMeter, k6 and Locust. \[Say honestly whether you have used any.\] I have done benchmarking: LexiCore’s numbers come from 1,000 seeded queries so runs are repeatable.

**Q9. How would you test a customer migration from the old platform to a new one?**

> Think in phases. *Before*: inventory what the customer has, take a snapshot or backup, and define a rollback plan. *During*: run the migration with logs and a dry-run mode where possible, and make steps idempotent so a failed run can be safely re-run. *After*: validate that data and config match (record counts, checksums or sampled field-by-field comparison), run smoke and functional checks on the new platform, then a regression suite, compare behaviour old vs new, and finish with a documented sign-off. Every defect gets logged with the customer or cohort it affects. Cohorts help because I can migrate a small group first and learn before scaling.

**Q10. The JD says the migration is semi-automated today. How would you move toward full automation?**

> I’d start by writing down every manual step and who does it. Then I’d turn each step into a small script or function with clear inputs, outputs and exit codes, make each one idempotent and loggable, and chain them in an orchestrator. Validation becomes automatic gates: if a check fails, the pipeline stops and reports rather than continuing. I’d add a dry-run mode, retries only for safe operations, and a summary report per customer for sign-off. Automate the most frequent and error-prone steps first.

**Q11. What is differential or oracle testing?**

> You compare a fast or complex implementation against a simple, obviously correct reference on the same inputs. I did exactly this in LexiCore: the BK-tree fuzzy search was compared against a linear scan across 500 words × 200 queries × 4 thresholds. If they ever disagreed, the pruning logic was wrong. This is useful in migration too: compare old-system output with new-system output.

**Q12. How do you decide when to stop testing?**

> You can’t test everything, so I go risk-based: test the highest-impact and most-changed areas first, track defect discovery rate, and stop when critical paths pass, there are no open high-severity bugs, and the remaining risk is documented and accepted by the team.

## 4. Project-linked questions with scripted answers

### 4.1 HPE Authorization Service (your strongest story)

**Q. Walk me through it.**

> It’s a C++17 service in a payment gateway. It consumes payment events from Kafka using librdkafka, validates intent, amount, payment method, expiry and the account balance in PostgreSQL via libpqxx, and then publishes either an authorized or a failed event. To keep the consumer from blocking on DB work, I used a thread pool of 100 workers and a thread-safe connection pool with RAII guards so connections always return to the pool. Unparseable messages go to a dead-letter topic.

**Q. How would you test this service?**

> *Unit*: each validation rule alone, including boundaries (amount equal to balance, expiry exactly now). *Integration*: a real Kafka topic and a test PostgreSQL with known data, send events, assert the outcome events. *Negative*: malformed JSON, missing fields, unknown account, DB down, to confirm they land in the failed or dead-letter path rather than crashing. *Concurrency*: many events at once to check pool exhaustion, lost connections and result ordering. *Load*: measure throughput and latency as event rate grows. *Idempotency*: the same event delivered twice, since Kafka can redeliver.

**Q. Tell me about the amount-mismatch bug.**

> Valid payments were being rejected with an amount mismatch. The cause was double formatting: the same amount could be printed differently, so comparing the event amount to the stored one gave false mismatches. I fixed it by comparing the stored amount as text at 2 decimals. \[Add the concrete example you saw, e.g. a value that printed unexpectedly.\] The lesson I took away is that money shouldn’t be compared as floating point. Today I’d use integer minor units (paise or cents) or a decimal type. Also, a bug like this is only found by testing with realistic values, not just round numbers.

**Q. Why a 4-table LEFT JOIN in one query?**

> The service needs intent, method, account and balance data for every event. Four separate queries would mean four round trips per message, which adds latency under load and holds a connection longer. One parameterized query returns everything in one round trip, and parameterization also prevents SQL injection. LEFT JOIN matters because a missing row should show up as NULL so I can return a specific failure reason instead of dropping the event.

**Q. What can go wrong with a thread pool and connection pool?**

> Pool exhaustion if connections aren’t returned (which RAII guards solve by releasing on scope exit, even on exceptions), data races on shared state, deadlocks if locks are held across I/O, and unbounded queue growth if workers fall behind. To test: stress it with more tasks than workers, inject exceptions mid-task, and check that pool size returns to its original value afterwards.

**Q. Why a dead-letter topic?**

> One bad message must not block the partition or crash the consumer. Routing it to a dead-letter topic preserves it for debugging and replay and keeps good traffic flowing. It’s a good QA habit as well: failures are visible and countable, not silently dropped.

### 4.2 LexiCore: fuzzy search engine

**Q. Walk me through it.**

> A C++20 search engine over an 88,344-word dictionary. A hash set handles exact match, a trie handles prefix search in O(k), and a BK-tree with a custom Levenshtein distance handles fuzzy search. Nodes are owned by std::unique\_ptr to avoid leaks.

**Q. How do you know the BK-tree is correct?**

> I compared it against a linear-scan oracle that checks every word, across 500 words × 200 queries × 4 thresholds, plus 1,000-case property tests. The property I checked is that the set of results must be identical to the oracle’s. Pruning bugs only drop results, so this kind of comparison is what catches them.

**Q. What did ASan/UBSan give you?**

> AddressSanitizer catches memory errors such as out-of-bounds access, use-after-free and leaks. UndefinedBehaviorSanitizer catches things like signed overflow. My test binaries ran clean under both, which gives much more confidence than “the output looked right”. I’d bring the same idea to a CI pipeline: run the test suite with sanitizers on every change.

**Q. How reliable are your benchmark numbers?**

> I used 1,000 seeded queries so the run is reproducible, and reported mean latency: 271x faster for exact, 49x for prefix and 2.4x for fuzzy over linear scan at 88K words. Mean alone hides tail latency, so for a real system I’d also report p95 and p99 and warm up the cache first. \[Mention if you did any of this.\]

### 4.3 ShellX: Unix shell (best bridge to Linux questions)

**Q. Walk me through it.**

> A shell in C++20 on raw POSIX calls: fork(), execvp(), waitpid(). It supports built-ins, redirection (>, >>, <) and multi-stage pipelines with pipe() and dup2(), plus background jobs and signal handling.

**Q. Describe a tough bug.**

> In pipelines, a downstream command like `wc` would hang forever. The reason is EOF: a reader only sees EOF when *every* write end of the pipe is closed, and if any process still holds an unused fd open, it waits. The fix was to make every process close the pipe fds it doesn’t use. This is a common class of bug in real systems too: leaked file descriptors cause hangs that look random.

**Q. How do you handle background jobs?**

> A SIGCHLD handler only sets a flag, because only async-signal-safe functions may run inside a handler. The REPL loop then checks the flag and reaps children with waitpid(WNOHANG), which avoids zombie processes. I also handle SIGINT so Ctrl+C kills the foreground child but not the shell.

**Q. Why \_exit() after a failed exec()?**

> After fork(), the child has a copy of the parent’s buffered stdio. If exec fails and the child calls exit(), it flushes that buffer, so output appears twice. \_exit() skips the flush.

**Q. How did you test it?**

> A 22-case black-box suite that runs commands and compares output and exit status: built-ins, redirection, pipelines, background jobs and error cases. \[Add 1–2 specific cases, and a bug the suite caught.\]

### 4.4 Invest-Tracker

**Q. Walk me through it and how it handles failures.**

> A React frontend, Express backend and Supabase PostgreSQL. Users record stock and gold/silver holdings and see value, gain/loss, an allocation chart and news. It integrates Finnhub, MetalPriceAPI and Marketaux behind my REST endpoints. Upstream calls have 7-second timeouts, and if the stock quote API is down, a buy-price fallback means the user can still add a holding.

**Q. How does authentication work, and how would you test it?**

> The frontend sends a Supabase JWT; Express middleware validates it and every query is scoped by user ID. Tests I would run with curl or Postman: no token gives 401; invalid or expired token gives 401; and most importantly, user A requesting user B’s holdings must not return B’s data. \[Say which of these you actually checked.\]

**Q. Tell me about the CORS issue.**

> After deploying frontend and backend as separate Vercel projects, browser requests from the new frontend domain were blocked because the backend didn’t list that origin. The server responded, but the browser refused to expose the response. I fixed the allowed origins. It also taught me that curl worked fine while the browser failed, since CORS is enforced by browsers, not servers. Useful when debugging.

## 5. Linux, shell scripting and log analysis

**Q. Commands you should be able to explain:**

- `grep -rn 'ERROR' /var/log/app/` (search), `grep -c`, `grep -v`, `grep -i`
- `tail -f app.log` (follow live), `head`, `less`, `wc -l`
- `awk`, `sed`, `sort | uniq -c | sort -rn` (counts and top-N)
- `ps aux`, `top`, `kill`, `lsof -p <pid>`, `ss -tulpn` (open ports)
- `df -h`, `du -sh`, `free -m` (disk and memory)
- `chmod`, `chown`, `find`, `systemctl status`, `journalctl -u <service>`
- `$?` exit code, `set -euo pipefail`, `|`, `>`, `2>&1`

**Q. A service is unresponsive. How do you troubleshoot?**

> I work from outside in. Is the process running (ps, systemctl)? Is it listening on the expected port (ss)? Check resources: CPU, memory, disk full, open file descriptors. Read the latest logs around the time it failed and look for the first error, not the last. Check dependencies (DB, network). Ask what changed recently (deploy, config). Then reproduce in a safer environment and write up what I found. I like logs the most because they show the sequence of events.

**Q. Count ERROR lines per hour from a log like `2026-12-16 10:23:45 ERROR ...`**

```bash
awk '/ERROR/ {print substr($1" "$2,1,13)}' app.log | sort | uniq -c
```

> I take the date plus the first two digits of the time, which gives the hour, then sort and count.

**Q. Write a script that checks a list of customers and reports pass/fail.**

```bash
#!/usr/bin/env bash
set -euo pipefail
while read -r id; do
  code=$(curl -s -o /dev/null -w '%{http_code}' "https://host.example/api/customers/$id/health")
  if [ "$code" = "200" ]; then echo "$id PASS"; else echo "$id FAIL($code)"; fi
done < cohort.txt
```

> This is the shape of a migration validation check: loop over a cohort, test, report, and make the exit status usable by an automation pipeline.

**Q. Why do you know Linux well?**

> Building ShellX meant working with processes, file descriptors, pipes and signals directly, so I understand what shells and tools like `grep | sort` are doing under the hood. Bash scripting I use day to day. \[Be honest about how much.\]

## 6. API testing (curl / Postman)

**Q. What would you check when testing a REST API?**

> Correct status codes, response body and schema, headers, error handling for bad input, authentication and authorization, idempotency, pagination, and response time. For each endpoint I test the happy path, missing and invalid fields, boundary values, and unauthorized access.

**Q. Status codes you should know:** 200 OK, 201 Created, 204 No Content, 400 bad request, 401 not authenticated, 403 authenticated but not allowed, 404 not found, 409 conflict, 429 rate limited, 500 server error, 502/503/504 gateway or availability issues.

**Q. Idempotency?**

> Repeating the request gives the same end state. GET, PUT and DELETE are idempotent; POST generally isn’t. It matters for migrations and retries: if a call times out and I retry, I must not create duplicates.

**Q. Show me curl.**

```bash
curl -i https://api.example.com/holdings
curl -i -X POST https://api.example.com/holdings -H 'Content-Type: application/json' -H 'Authorization: Bearer <token>' -d '{"symbol":"AAPL","qty":5}'
curl -s -o /dev/null -w '%{http_code} %{time_total}s\n' https://api.example.com/health
```

> `-i` shows headers, `-X` sets the method, `-H` adds headers, `-d` the body, and `-w` prints a timing or status summary.

**Q. Postman features?** Collections, environment variables (dev/staging), pre-request scripts, tests with `pm.test(...)` assertions, and running a collection from the command line with Newman for CI. **Do this today:** build a small Postman collection against your Invest-Tracker backend with a few assertions. Then you can truthfully say you have used it.

## 7. OOP, DSA and live coding

**Q. Four OOP pillars with an example.**

> Encapsulation: the connection pool hides its internals behind acquire/release. Abstraction: callers use a simple interface without knowing the details. Inheritance: reuse behaviour from a base class. Polymorphism: one interface, different behaviour, e.g. different validators behind a common interface. Prefer composition over inheritance when the relationship isn’t a true “is-a”.

**Q. What is RAII?**

> A C++ idiom where a resource’s lifetime is tied to an object’s scope. The constructor acquires, the destructor releases. My connection pool guards use it so a connection always returns even if an exception is thrown. Mention unique\_ptr as the same idea.

**Q. Process vs thread, deadlock, mutex vs semaphore.** Know the one-line definitions. Deadlock needs four conditions: mutual exclusion, hold and wait, no preemption, circular wait. Prevent by consistent lock ordering.

**Live coding tips:** the DSA will probably be easy to medium, which suits you. The key tip: think aloud, state the approach and complexity first, and **test your own code aloud with edge cases** (empty input, one element, duplicates, large values). For this role, that testing habit is what they are watching for.

## 8. Behavioral questions (STAR format)

Structure: **S**ituation (1 sentence), **T**ask, **A**ction (the longest part, say “I”), **R**esult (with a number or lesson).

**Why do you want this role, given that you’re a strong competitive programmer?**

> Competitive programming taught me to think about edge cases and correctness under pressure, and that’s the skill testing needs. At HPE and in my projects, my favourite moments were finding the bug that only appears in odd conditions. This role lets me combine automation, Linux and systems work on live products, and the mentorship over five months is something I value at this stage.

**Why Amagi?**

> Amagi runs video workflows for major broadcasters at huge scale, 9,000+ channels, so reliability really matters. The values “Think Macro, Do Micro” and “Have Fun with Challenges” match how I work: I plan the big picture but check the small details, like closing every unused pipe fd in my shell. \[Add something you genuinely read about Amagi.\]

**Tell me about a time you debugged a hard problem.** *(ShellX EOF hang)*

> **S:** My shell’s pipelines would hang. **T:** Find out why `cmd1 | cmd2` never finished. **A:** I reduced it to a 2-stage pipe, checked which processes were alive, and reasoned that a reader waits for EOF only when all write ends are closed. I found that child processes kept unused pipe fds open. **R:** I made every process close unused fds, the hang disappeared, and I added test cases for multi-stage pipelines so it can’t regress.

**Tell me about learning something quickly.** *(HPE)*

> **S:** At HPE I had to work with Kafka, librdkafka and libpqxx, which were new to me, in a remote setting. **A:** I started with the smallest working consumer, then added validation and the DB, reading docs and testing each step. **R:** I delivered a working authorization service with a thread pool and connection pool. \[Add something specific you struggled with.\]

**Tell me about a mistake or failure.**

> Choose one real example. Options: a contest where you lost rating, or the CORS issue after deployment. Structure: what you got wrong, how you found out, what you changed, and what you do differently now. Example: “I deployed Invest-Tracker without checking the frontend’s production domain against my CORS settings. Requests failed in the browser. I fixed it and now I test the deployed environment, not only localhost, before calling something done.”

**Tell me about a disagreement or feedback you received.**

> &#91;Not on your resume, so use a real story from a team project, a code review, or a mentor at HPE.\] Keep it calm: you listened, you tested the idea with data, and the outcome improved. Avoid blaming anyone.

**How do you handle pressure, deadlines or many tasks?**

> &#91;Use a real exam, contest or project crunch.\] Shape: list what must be done, do the highest-risk item first, communicate early if something will slip, and finish with a quick check. For this role: I’d prioritise tests on the most critical migration paths first.

**Where do you see yourself in a few years?**

> I want to become an engineer who builds reliable automation and understands the system deeply, starting with this internship, then growing into ownership of a pipeline or platform area.

## 9. Handling your gaps honestly

**“Have you used Postman/JIRA/Python/JMeter?”**

> If not: “I haven’t used it in a project yet, but I’ve done \[curl-based API checks / the same idea in X\]. I’ve started learning it and I pick up tools quickly: at HPE I learned Kafka and libpqxx from scratch.” Short, honest, then bridge to something real. Never bluff: a follow-up question exposes it immediately.

**“Your resume is C++ heavy. Can you automate in Python or shell?”**

> “I’m strongest in C++, but the same ideas carry over: I understand processes, I/O and testing. I’m comfortable with shell basics and \[am learning Python/pytest\].” Before the interview, write one 20-line Python or bash script that calls an API and checks results, so this answer is true.

**“You haven’t done QA formally.”**

> “True, not as a job. But the testing I’ve done is quite rigorous: oracle tests, property tests, sanitizers, and a black-box suite. I want to learn the formal side: test plans, bug tracking and regression pipelines.”

## 10. Questions to ask them

- What does a typical migration cycle look like, and which steps are still manual today?
- How is a customer cohort chosen, and what does sign-off require?
- What does the testing stack look like (languages, frameworks, CI)?
- What would a successful five months look like for an intern on this team?
- How do interns work with developers when they file defects?

## 11. Final checklist (night before)

- Re-read your own resume line by line. Anything on it can be asked about.
- Rehearse the pitch, the HPE story, the LexiCore oracle story and the ShellX EOF story out loud, 2 minutes each.
- Hands-on: run 5 curl commands, make one Postman collection, write one bash validation script.
- Be ready to explain every number on your resume (88,344 words, 100 workers, 22 cases, 271x/49x/2.4x).
- Test your laptop, charger, and ID, and join early if it’s online. The interview starts at 8:30 AM.
- Mindset: when you don’t know something, say what you do know, how you’d find out, and stay calm. They hire interns for how they learn.

All the best!
