# Amagi interview revision guide

Dec 16, 2026 · @RK

## Introduction and HR

Say answers in your own words, and check every **\[check\]** against your code or plans before using it.

**Tell me about yourself.** I'm Kumaresh, a B.Tech CSE student at VIT-AP with a 9.09 CGPA, graduating in June 2027. In HPE's Career Preview Program I built a payment authorization service in C++17 with Kafka and PostgreSQL. I've also built a Unix shell, a fuzzy search engine and a portfolio tracker in React and Express. I've solved over 1,000 DSA problems.

**Your profile is backend. Why testing and migration?**\
I enjoy backend work, and part of that is proving it works. I checked my search engine against a brute-force version and wrote 22 black-box tests for my shell. Migration needs both: automation code and careful verification.

**Why Amagi?**\
Amagi runs the systems behind streaming and broadcast channels, where a mistake is visible to viewers. Moving customers onto Amagi NOW is a real reliability problem, and I want to work on it.

**What is your weakness?**\
My testing experience is from my own projects. I haven't used load-testing tools in a team, so I'm learning tools like JMeter and k6. **\[check\]**

**Can you move to Bengaluru for the 5-month internship?**\
Yes. I'll confirm the dates with my college. **\[check\]**

## Testing and QA

**What is software testing?**\
Checking that software does what it should, and finding where it fails before users do. Verification asks "are we building it right?"; validation asks "are we building the right thing?"

**What are the levels of testing?**\
Unit tests check one function or class. Integration tests check parts working together, such as a service and its database. System tests check the whole product. Acceptance testing confirms it meets the user's need.

**Smoke, sanity and regression?**\
Smoke: a quick check that the build's main paths work. Sanity: a narrow check of one fix or feature. Regression: re-running tests to make sure a change didn't break old behaviour.

**Black-box vs white-box?**\
Black-box tests inputs and outputs without seeing the code. White-box uses knowledge of the code to cover branches and paths.

**Equivalence partitioning and boundary values?**\
Split inputs into groups that behave alike, then test the edges. If an amount must be 1 to 1000, I test 0, 1, 2, 999, 1000 and 1001, plus negative and non-numeric input.

**Severity vs priority?**\
Severity is how bad the damage is; priority is how soon to fix it. A misspelt company name on the home page is low severity but high priority.

**What goes in a bug report, and what is its life cycle?** Title, environment, steps, expected result, actual result, logs, severity. Life cycle: New, Assigned, In progress, Fixed, Retest, then Closed or Reopened.

**Load, stress, spike and soak testing?**\
Load: expected traffic. Stress: beyond the limit, to see how it fails. Spike: a sudden jump. Soak: long duration, to find leaks. I'd measure p95 latency, throughput, error rate, CPU and memory.

**What would you automate?**\
Stable, repeated and high-risk checks such as regression and API tests. I'd keep exploratory and one-off checks manual. Common tools: pytest, GoogleTest, JUnit, Selenium, Postman, JMeter. Only claim what you've used.

**How did you test your projects?**\
For LexiCore I compared BK-tree results with a linear scan over 500 words, 200 queries and 4 thresholds, ran 1,000 property-test cases, and ran the tests under ASan and UBSan. For ShellX I wrote 22 black-box cases.

**Write test cases for your authorization service.** The table shows what a correct system should do. **\[check\]** which of these yours handles.

| Case | Expected |
| --- | --- |
| Valid payment | Authorized event |
| Amount equals balance | Authorized |
| Amount above balance | Failed |
| Expired payment | Failed |
| Amount differs from the intent | Failed |
| Unsupported method | Failed |
| Unreadable message | Dead-letter topic |
| Same event delivered twice | Processed once |
| Two payments on one balance at once | Balance never overspent |
| Database down | Message kept and retried |

**How would you verify a customer was migrated correctly?** Snapshot the old setup first. After migrating, compare record counts and field values for configuration, content and schedules. Then smoke-test the main flows, check logs, and get sign-off. Keep a rollback ready, and automate the comparison so every customer gets the same checks.

## APIs

**What is an API? What is REST?**\
An API is a contract for how programs talk to each other. REST is a style over HTTP where URLs name resources, methods name actions, and each request carries what the server needs (stateless).

**GET, POST, PUT, PATCH, DELETE?**\
GET reads, POST creates, PUT replaces, PATCH changes part, DELETE removes.

**What is idempotent?**\
Sending a request twice has the same effect as once. GET, PUT and DELETE are meant to be idempotent; POST is not. For payments, an idempotency key stops a double charge.

| Code | Meaning |
| --- | --- |
| 200 / 201 / 204 | OK / created / no content |
| 400 | Bad request |
| 401 | Not authenticated |
| 403 | Authenticated but not allowed |
| 404 / 409 | Not found / conflict |
| 429 | Too many requests |
| 500 | Server error |
| 502 / 503 / 504 | Bad gateway / unavailable / gateway timeout |

**What is a JWT?**\
A signed token with a header, payload and signature. The server verifies the signature and expiry, then trusts the user ID inside. It is signed, not encrypted, so it must not hold secrets.

**What is CORS?**\
A browser rule: a page can read a response from another origin only if that server allows it with headers. I fixed this for new frontend domains in Invest-Tracker. It doesn't protect the API from curl.

**How do you test an API?**\
Check status code, response body and schema, and response time. Try valid, missing, wrong-type and boundary inputs, no token, an expired token, another user's data, and repeated requests.

```bash
curl -i -X POST https://api.example.com/holdings \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"symbol":"INFY","quantity":5}'
```

`-i` shows response headers, `-X` sets the method, `-H` adds a header, `-d` sends a body, `-v` shows the full exchange. In Postman, know collections, environment variables and test scripts.

**What do you focus on when creating an API?** Clear resource names, correct methods and status codes, input validation, authentication, consistent errors, pagination, timeouts, logging and versioning.

**How do you debug a production problem?** Find what changed and who is affected. Read logs and metrics around that time, follow one request ID, and reproduce it outside production. Roll back if users are hurt, then fix and add a regression test.

**What is a transaction?** A group of database operations that all succeed or all fail. ACID means atomic, consistent, isolated, durable. **\[check\]** where your code uses one before saying you did.

## Node and Express

**What is Node.js?**\
A JavaScript runtime built on the V8 engine. It uses non-blocking I/O, so it suits servers that spend most of their time waiting on databases and APIs.

**It is single-threaded, so how does it handle many requests?** Your JavaScript runs on one thread. Slow I/O is handed to the operating system or libuv's thread pool, and the event loop runs the callback when it finishes. Heavy CPU work blocks everyone, so move it to worker threads.

**What prints here?**

```js
console.log('A');
setTimeout(() => console.log('B'), 0);
Promise.resolve().then(() => console.log('C'));
console.log('D');
```

A, D, C, B. Synchronous code runs first, then promise callbacks, then timers.

**Callbacks, promises, async/await?** A callback is a function run later. A promise is an object for a future result. `async/await` is cleaner syntax over promises; use `try/catch` for errors. `Promise.all` rejects on the first failure; `Promise.allSettled` waits for every result.

**What is middleware?** A function that runs between request and response. It can read or change the request, respond, or call `next()`. Order matters: authentication comes before protected routes.

```js
async function auth(req, res, next) {
  const token = req.headers.authorization?.split(' ')[1];
  if (!token) return res.status(401).json({ error: 'No token' });
  const { data, error } = await supabase.auth.getUser(token);
  if (error) return res.status(401).json({ error: 'Invalid token' });
  req.user = data.user;
  next();
}
```

This is one way to validate a Supabase token. **\[check\]** which method your code uses.

**How do you handle errors in Express?** With a last middleware that takes `(err, req, res, next)`. Express 5 forwards errors from async handlers; in Express 4 you catch them and call `next(err)`.

**What if a third-party API is slow or down?** In Invest-Tracker I set a 7-second timeout on upstream calls. If a stock quote fails, the app falls back to the buy price so the user can still add the holding.

**Where do API keys go?** In environment variables on the server, never in React code or Git.

**dependencies vs devDependencies?** The first are needed to run the app; the second only to build or test it. `package-lock.json` pins exact versions.

## React

**What is React?**\
A library for building interfaces from reusable components. You describe the screen for the current data, and React updates it when the data changes.

**Props vs state?**\
Props come from the parent and are read-only. State belongs to the component, and changing it causes a re-render.

**What is the virtual DOM?**\
An in-memory description of the UI. On a change, React compares the new one with the old one and updates only what differs in the real DOM.

**Why do list items need keys?**\
Keys tell React which item is which between renders. Use a stable ID, not the index, if the list can reorder.

**Why not change state directly?**\
React won't know it changed. Use the setter with a new object or array: `setItems(prev => [...prev, item])`.

**Explain useEffect.**\
It syncs a component with something outside React, such as an API or timer. No dependency array: runs after every render. `[]`: after the first mount. `[id]`: also when `id` changes. The returned function cleans up. In development, Strict Mode runs it an extra time.

```jsx
const [data, setData] = useState(null);
const [error, setError] = useState(null);

useEffect(() => {
  const controller = new AbortController();
  fetch('/api/holdings', { signal: controller.signal })
    .then(res => { if (!res.ok) throw new Error(res.status); return res.json(); })
    .then(setData)
    .catch(err => { if (err.name !== 'AbortError') setError(err); });
  return () => controller.abort();
}, []);
```

`fetch` does not reject on 404 or 500, so check `res.ok`. Show loading, error and empty states.

**useMemo, useCallback, useRef?** `useMemo` caches a computed value. `useCallback` caches a function. `useRef` holds a value or DOM node without causing a re-render.

**Controlled component?** A form input whose value comes from state and updates through `onChange`.

**How do you share data between components?** Lift state to the common parent. If it has to pass through many layers (prop drilling), use Context.

**How would you test a React app?** React Testing Library with Jest or Vitest for components, and Playwright or Cypress for full user flows.

## Your projects

**Explain the HPE service.** It consumes payment events from Kafka, validates intent, amount, method, expiry and balance in PostgreSQL, and publishes authorized or failed events. A pool of 100 worker threads does the database work so the consumer never blocks, and unreadable messages go to a dead-letter topic.

**Tell me about a bug you fixed.** Valid payments were failing with an amount mismatch. The cause was how a double was formatted. I compared the stored amount as text at 2 decimals. For money I'd prefer integer paise or a decimal type throughout.

**When do you commit Kafka offsets?** **\[check\]**\
The safe way is to commit after the result is saved and published, and only up to the last offset with nothing unfinished before it. Messages can then repeat, so processing must be idempotent. If your code doesn't do this, call it a gap and give this fix.

**What stops two payments spending the same balance?** **\[check\]** In a transaction, lock the row with `SELECT ... FOR UPDATE`, or update with `WHERE balance >= amount` and check that a row changed.

**Explain your Unix shell.** It forks a child, runs the command with `execvp` and waits with `waitpid`. Pipes use `pipe` and `dup2`, and unused ends are closed so readers get end-of-file. The SIGCHLD handler only sets a flag, because few functions are safe inside a signal handler.

**How does the BK-tree work?**\
Children are grouped by edit distance from the parent. If the query is at distance d and I allow k errors, I only visit children at d−k to d+k, by the triangle inequality. Fuzzy gained only 2.4x because many branches still need visiting.

**Explain Invest-Tracker.**\
It's a React and Express app with Supabase PostgreSQL. Users record stock, gold and silver holdings and see value, gain or loss, allocation and news. Express validates the login token and scopes every query to that user.

## Linux, DSA and CS basics

Commands to know: `grep`, `awk`, `sed`, `tail -f`, `ps`, `top`, `kill`, `lsof`, `ss`, `df`, `du`, `chmod`.

Top 5 error messages in a log:

```bash
grep 'ERROR' app.log | sed 's/.*ERROR//' | sort | uniq -c | sort -rn | head -5
```

| Topic | One-line answer |
| --- | --- |
| Process vs thread | Processes have separate memory; threads share their process's memory |
| Mutex vs semaphore | A mutex is owned by one thread; a semaphore counts permits |
| Deadlock | Threads waiting on each other; avoid with a fixed lock order |
| Index | Faster reads, at the cost of space and slower writes |
| OOP pillars | Encapsulation, abstraction, inheritance, polymorphism |
| TCP vs UDP | TCP is reliable and ordered; UDP is faster with no guarantee |

DSA warm-up: anagrams, sort characters by frequency, sort words without built-ins, delete a BST node, GCD and LCM. Say the approach, complexity and edge cases aloud.

**Study order:** tonight, introduction and projects. Tomorrow, testing and APIs first, then Node, React and Linux. Friday, reread only the bold questions.

Reported past questions: [2026 experience](https://www.geeksforgeeks.org/interview-experiences/amigo-media-labs-interview-experience-for-software-intern/), [2024 experience](https://www.geeksforgeeks.org/interview-experiences/amagi-interview-experience-for-software-developer-intern/). This year's questions may differ.
