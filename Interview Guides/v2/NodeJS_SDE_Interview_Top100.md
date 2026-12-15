# 🟢 **Node.js SDE Interview Prep — Top 100 Questions (with Coding)**

> 📌 **How this file is organised:** Questions are sorted by interview importance. Each tier continues from the previous one with **no repeats** (similar ideas were merged into a single question).

| Tier | Questions | Priority |
|------|-----------|----------|
| 🔴 **Top 10** | Q1 – Q10 | Must-know. Asked in almost every interview |
| 🟠 **Top 25** | Q11 – Q25 | Very high. Asked in most interviews |
| 🟡 **Top 50** | Q26 – Q50 | High. Mid/senior rounds and coding rounds |
| 🔵 **Top 100** | Q51 – Q100 | Depth, system design, tricky and rapid-fire topics |

> 🎨 **Highlight legend** (Markdown has no true text colours, so emoji badges and callouts are used so it renders everywhere):
> 🔴 = must-know · 🟠 = very important · 🟡 = important · 🔵 = good-to-know · 💡 = interview tip · ⚠️ = common trap · ✅ = best practice · 🧪 = coding

**Format of every question:** `Q<Number>: Question` → **Polished answer** → **TL;DR** → **Key mappings**

---

# 🔴 **PART 1 — TOP 10 (Q1 – Q10)**

---

## 🔴 **Q1: What is Node.js, how does it work internally, and why is it fast for I/O-heavy applications?**

**Polished answer:**

**Node.js** is an open-source, cross-platform **JavaScript runtime** that lets you run JavaScript outside the browser. It is **not** a language and **not** a framework.

**🧱 Main building blocks**

1. **V8 engine (Google):** compiles JavaScript to machine code with a JIT compiler.
2. **libuv (C library):** provides the **event loop**, async I/O (network, file system, DNS, timers) and a **thread pool** (default size 4).
3. **Node core APIs and C++ bindings:** `fs`, `http`, `net`, `crypto`, `stream`, etc. These connect your JavaScript to libuv and the OS.
4. **npm:** the package ecosystem.

**⚙️ How a request is processed**

```
 Client requests ─►  [ Event Queue ]
                          │
                  ┌───────▼────────┐
                  │   EVENT LOOP   │  (single main thread runs your JS)
                  └───┬────────┬───┘
         non-blocking │        │ heavy/blocking work (fs, crypto, dns, zlib)
        network I/O   │        ▼
   (epoll/kqueue/IOCP)│   [ libuv thread pool (4 threads) ]
                      ▼        │
              OS handles it    └─► callback pushed back to the queue
```

* Your JS code runs on **one main thread**. When it starts an I/O operation, Node hands it to the OS or the thread pool and **moves on** without waiting.
* When the operation finishes, its **callback is queued**, and the event loop runs it when the call stack is empty.
* So one thread can handle **thousands of concurrent connections**. There is no thread-per-request memory and no context-switching cost.

**✅ Why it is good for I/O-bound work:** most web servers spend their time *waiting* (DB, network, disk). Node uses that wait time to serve other requests.

**⚠️ Where it is weak:** CPU-bound work (image processing, large JSON parsing, heavy crypto loops) blocks the single thread. See Q4 and Q11.

**🧪 Minimal server**

```js
const http = require('node:http');

const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({ message: 'Hello from Node', url: req.url }));
});

server.listen(3000, () => console.log('Listening on http://localhost:3000'));
```

> 💡 **Interview tip:** Say *"Node is single-threaded for JavaScript execution, but not single-threaded overall. libuv uses a thread pool and the OS kernel for async I/O."*

**TL;DR:**
Node.js = **V8 + libuv + core APIs**. A single JS thread plus an **event loop** and non-blocking I/O handles many connections efficiently. It is great for I/O-bound work and poor for CPU-bound work unless offloaded.

**Key mappings:**
- `V8` → executes and JIT-compiles JavaScript
- `libuv` → event loop, async I/O, thread pool
- `Event loop` → picks queued callbacks when the stack is empty
- `Thread pool (4)` → fs, crypto, zlib, dns.lookup
- `I/O-bound` → Node's sweet spot; `CPU-bound` → needs worker threads or other services

---

## 🔴 **Q2: Explain the Node.js event loop phases and the execution order of `process.nextTick`, Promises, `setTimeout`, and `setImmediate`.**

**Polished answer:**

**The event loop phases** (each phase has its own FIFO callback queue):

| # | Phase | What runs here |
|---|-------|----------------|
| 1 | **Timers** | Callbacks of `setTimeout` and `setInterval` whose time has elapsed |
| 2 | **Pending callbacks** | Some deferred system callbacks (e.g. certain TCP errors) |
| 3 | **Idle, prepare** | Internal use only |
| 4 | **Poll** | Retrieves new I/O events and runs I/O callbacks. It may *block here waiting* if nothing else is scheduled |
| 5 | **Check** | `setImmediate` callbacks |
| 6 | **Close callbacks** | `socket.on('close')` and similar |

**Between every callback** (since Node 11) Node drains two special queues, in this order:

1. **`process.nextTick` queue** (highest priority)
2. **Microtask queue** (Promise `.then`/`await` continuations, `queueMicrotask`)

**Priority order for a single tick:**
`synchronous code` → `process.nextTick` → `Promise microtasks` → `timers` → `poll (I/O)` → `setImmediate` → `close`

**🧪 Example**

```js
console.log('1: sync start');

setTimeout(() => console.log('5: setTimeout 0'), 0);
setImmediate(() => console.log('6: setImmediate'));

Promise.resolve().then(() => console.log('4: promise microtask'));
process.nextTick(() => console.log('3: nextTick'));

console.log('2: sync end');
```

**Output:** `1 → 2 → 3 → 4 → 5 → 6`

**⚠️ Subtle point:** from the *main module*, `setTimeout(0)` vs `setImmediate` order is **non-deterministic** (it depends on process performance). Inside an **I/O callback**, `setImmediate` always runs first:

```js
const fs = require('node:fs');
fs.readFile(__filename, () => {
  setTimeout(() => console.log('timeout'), 0);
  setImmediate(() => console.log('immediate')); // always first here
});
```

**⚠️ Danger:** recursive `process.nextTick` can **starve** the event loop (I/O never gets a turn). Prefer `setImmediate` for recursion that should yield.

**TL;DR:**
Sync code → `nextTick` → Promises → timers → I/O poll → `setImmediate` → close. `nextTick` and microtasks drain between each callback.

**Key mappings:**
- `process.nextTick` → runs before promises, after the current operation
- `Promise.then / await` → microtask queue
- `setTimeout(fn, 0)` → timers phase (min about 1 ms)
- `setImmediate` → check phase (right after poll)
- `Poll phase` → where I/O callbacks run and the loop may wait

---

## 🔴 **Q3: Compare callbacks, Promises, and async/await. How do you avoid callback hell and handle errors in each?**

**Polished answer:**

**1️⃣ Callbacks (error-first convention)**

```js
fs.readFile('a.txt', 'utf8', (err, data) => {
  if (err) return console.error(err); // always handle err first
  console.log(data);
});
```
Problem: nesting deeper and deeper (**callback hell / pyramid of doom**), scattered error handling and inversion of control.

**2️⃣ Promises** represent a future value with three states: **pending → fulfilled / rejected**. They are chainable and have a single `.catch`.

```js
const fsp = require('node:fs/promises');

fsp.readFile('a.txt', 'utf8')
  .then(text => fsp.writeFile('b.txt', text.toUpperCase()))
  .then(() => console.log('done'))
  .catch(err => console.error('failed', err))
  .finally(() => console.log('cleanup'));
```

**3️⃣ async/await** is syntactic sugar over Promises. It reads like synchronous code and uses `try/catch`.

```js
async function convert() {
  try {
    const text = await fsp.readFile('a.txt', 'utf8');
    await fsp.writeFile('b.txt', text.toUpperCase());
  } catch (err) {
    console.error('failed', err);
  } finally {
    console.log('cleanup');
  }
}
```

**🔁 Converting callback APIs to promises**

```js
const { promisify } = require('node:util');
const readFileP = promisify(fs.readFile);
```

**⚡ Sequential vs parallel (very common trap)**

```js
// ❌ Sequential: about 2 s total
const a = await fetchA();
const b = await fetchB();

// ✅ Parallel: about 1 s total
const [a2, b2] = await Promise.all([fetchA(), fetchB()]);
```

**⚠️ Common mistakes**
- `await` inside `forEach` does **not** wait. Use `for...of` or `Promise.all(arr.map(...))`.
- Forgetting `return` in `.then` chains.
- Unhandled rejections: Node 15+ crashes the process on them by default.

**TL;DR:**
Callbacks → nested and hard to manage. Promises → chainable with `.catch`. async/await → cleanest, uses `try/catch`. Use `Promise.all` for independent tasks.

**Key mappings:**
- `err-first callback` → `(err, data) => {}`
- `Promise states` → pending, fulfilled, rejected
- `util.promisify` → callback API to Promise API
- `Promise.all` → run in parallel, fail-fast
- `async function` → always returns a Promise

---

## 🔴 **Q4: What is the difference between blocking and non-blocking code? How do you handle CPU-intensive tasks in Node.js?**

**Polished answer:**

**Blocking** = the JS thread waits until an operation finishes, and nothing else can run. **Non-blocking** = the operation is delegated and a callback or promise resolves later.

```js
// ❌ Blocking: freezes the whole server while reading
const data = fs.readFileSync('big.file');

// ✅ Non-blocking
const data2 = await fs.promises.readFile('big.file');
```

**🧨 Blocking the event loop by CPU work**

```js
const http = require('node:http');

function fib(n) { return n < 2 ? n : fib(n - 1) + fib(n - 2); }

http.createServer((req, res) => {
  if (req.url === '/fib') return res.end(String(fib(45))); // ⛔ blocks everyone
  res.end('fast route');                                    // stuck while /fib runs
}).listen(3000);
```

**✅ Solutions for CPU-bound work (best first)**

1. **Worker Threads** (same process, separate V8 isolate and event loop):

```js
// server.js
const { Worker } = require('node:worker_threads');

function runFib(n) {
  return new Promise((resolve, reject) => {
    const w = new Worker('./fib-worker.js', { workerData: n });
    w.once('message', resolve);
    w.once('error', reject);
  });
}
// fib-worker.js
const { parentPort, workerData } = require('node:worker_threads');
const fib = n => (n < 2 ? n : fib(n - 1) + fib(n - 2));
parentPort.postMessage(fib(workerData));
```

2. **Child process or separate microservice** for heavy or isolated jobs.
3. **Message queue + background workers** (BullMQ, RabbitMQ).
4. **Chunking:** split work and yield with `setImmediate` between chunks.
5. **Native addon or WebAssembly** for raw speed.

> 💡 Note: `cluster` improves *throughput* across cores but does not fix one slow request blocking its own worker.

**TL;DR:**
Never run long synchronous work on the main thread. Use **async APIs for I/O** and **worker threads or queues for CPU work**.

**Key mappings:**
- `readFileSync` → blocking
- `fs.promises.readFile` → non-blocking
- `worker_threads` → CPU parallelism inside one process
- `setImmediate` chunking → cooperative yielding
- `Event loop lag` → symptom of blocking

---

## 🔴 **Q5: Explain CommonJS vs ES Modules in Node.js, and how module loading and caching work.**

**Polished answer:**

| Feature | **CommonJS (CJS)** | **ES Modules (ESM)** |
|---|---|---|
| Syntax | `require()` / `module.exports` | `import` / `export` |
| Loading | **Synchronous** | **Asynchronous** (static analysis) |
| Evaluated | At runtime, can be conditional | Imports are hoisted and static |
| Exports | Copy of values (an object) | **Live bindings** |
| `__dirname`, `__filename` | ✅ available | ❌ use `import.meta.url` |
| Top-level `await` | ❌ | ✅ |
| Enable | default (`.js`, `.cjs`) | `.mjs` or `"type": "module"` in `package.json` |

**🧪 CJS**

```js
// math.js
const add = (a, b) => a + b;
module.exports = { add };

// app.js
const { add } = require('./math');
console.log(add(2, 3));
```

**🧪 ESM**

```js
// math.mjs
export const add = (a, b) => a + b;
export default function mul(a, b) { return a * b; }

// app.mjs
import mul, { add } from './math.mjs';
import { readFile } from 'node:fs/promises';
const text = await readFile(new URL('./a.txt', import.meta.url), 'utf8');
```

**📦 How `require` works (5 steps)**
1. **Resolve** the path (core module → relative or absolute file → `node_modules` lookup walking up directories).
2. **Load** the file contents.
3. **Wrap** in a function `(exports, require, module, __filename, __dirname) => {...}`.
4. **Execute.**
5. **Cache** `module.exports` in `require.cache`. Later `require` calls return the **same object** (this is why modules act like singletons).

> ⚠️ Gotchas: mixing CJS and ESM (you can `import` CJS, but you cannot `require()` an ESM file in older Node versions). Circular dependencies return partially filled exports (see Q42).

**TL;DR:**
CJS = sync, dynamic, cached by `require.cache`. ESM = async, static, live bindings, top-level `await`. Prefer ESM for new projects.

**Key mappings:**
- `module.exports` → what `require` returns
- `require.cache` → module singleton cache
- `"type": "module"` → treat `.js` as ESM
- `import.meta.url` → ESM replacement for `__filename`
- `Live binding` → imported value reflects later changes in the exporter

---

## 🔴 **Q6: What is middleware in Express? Build a REST API with CRUD, validation, and centralized error handling.**

**Polished answer:**

**Middleware** = a function `(req, res, next)` that runs between the incoming request and the final handler. It can read or modify `req`/`res`, end the response, or call `next()` to pass control. Order of registration **matters**.

**Types:** application-level, router-level, built-in (`express.json()`), third-party (`helmet`, `cors`, `morgan`), **error-handling** (4 args: `err, req, res, next`).

**🧪 Full example**

```js
const express = require('express');
const app = express();

app.use(express.json());                       // built-in body parser

// custom logger middleware
app.use((req, res, next) => {
  const start = Date.now();
  res.on('finish', () => console.log(`${req.method} ${req.url} ${res.statusCode} ${Date.now() - start}ms`));
  next();
});

// in-memory "DB"
let todos = [];
let nextId = 1;

// validation middleware
const validateTodo = (req, res, next) => {
  if (typeof req.body.title !== 'string' || !req.body.title.trim()) {
    return res.status(400).json({ error: 'title is required' });
  }
  next();
};

// async wrapper so thrown errors reach the error handler
const wrap = fn => (req, res, next) => Promise.resolve(fn(req, res, next)).catch(next);

app.get('/todos', (req, res) => res.json(todos));

app.get('/todos/:id', (req, res) => {
  const todo = todos.find(t => t.id === Number(req.params.id));
  if (!todo) return res.status(404).json({ error: 'Not found' });
  res.json(todo);
});

app.post('/todos', validateTodo, (req, res) => {
  const todo = { id: nextId++, title: req.body.title.trim(), done: false };
  todos.push(todo);
  res.status(201).json(todo);
});

app.put('/todos/:id', validateTodo, (req, res) => {
  const todo = todos.find(t => t.id === Number(req.params.id));
  if (!todo) return res.status(404).json({ error: 'Not found' });
  Object.assign(todo, { title: req.body.title, done: !!req.body.done });
  res.json(todo);
});

app.delete('/todos/:id', (req, res) => {
  const before = todos.length;
  todos = todos.filter(t => t.id !== Number(req.params.id));
  if (todos.length === before) return res.status(404).json({ error: 'Not found' });
  res.status(204).end();
});

// 404 for unknown routes
app.use((req, res) => res.status(404).json({ error: 'Route not found' }));

// centralized error handler: MUST have 4 params and be registered LAST
app.use((err, req, res, next) => {
  console.error(err);
  res.status(err.status || 500).json({ error: err.message || 'Internal Server Error' });
});

app.listen(3000);
```

**✅ Best practices:** keep handlers thin (controller → service → repository), use schema validation (Zod/Joi), return consistent error shapes, and use correct status codes.

> ⚠️ In Express 4, errors thrown inside **async** handlers are *not* auto-forwarded, so use a wrapper like `wrap`. Express 5 handles rejected promises automatically.

**TL;DR:**
Middleware = `(req, res, next)` pipeline. Order matters. Error middleware has 4 args and goes last. Use `next(err)` to forward errors.

**Key mappings:**
- `next()` → continue to the next middleware
- `next(err)` → jump to the error handler
- `express.json()` → parse JSON bodies
- `req.params / req.query / req.body` → path, query string, body
- `201, 204, 400, 404, 500` → created, no content, bad request, not found, server error

---

## 🔴 **Q7: What are Streams and Buffers in Node.js? Explain stream types, `pipe`, and backpressure.**

**Polished answer:**

**Buffer:** a fixed-size chunk of **raw binary memory** outside the V8 heap. It is used to handle TCP data, files, images, and so on.

```js
const buf = Buffer.from('Hello', 'utf8');
console.log(buf);                 // <Buffer 48 65 6c 6c 6f>
console.log(buf.toString('hex')); // 48656c6c6f
```

**Stream:** processes data **piece by piece** instead of loading it all into memory. This gives **low memory use** and **faster time-to-first-byte**.

**4 types**
1. **Readable** (`fs.createReadStream`, `http` request on the server)
2. **Writable** (`fs.createWriteStream`, `http` response on the server)
3. **Duplex** (both, e.g. a TCP socket)
4. **Transform** (a Duplex that modifies data, e.g. `zlib.createGzip`)

**❌ Bad: loads the whole file into RAM**

```js
http.createServer(async (req, res) => {
  const data = await fs.promises.readFile('video.mp4'); // 2 GB in memory!
  res.end(data);
});
```

**✅ Good: streaming with `pipeline`**

```js
const { pipeline } = require('node:stream/promises');
const fs = require('node:fs');
const zlib = require('node:zlib');

await pipeline(
  fs.createReadStream('big.log'),
  zlib.createGzip(),
  fs.createWriteStream('big.log.gz')
);
// handles errors and cleans up all streams automatically
```

**🌊 Backpressure:** when the consumer (writable) is slower than the producer (readable), the writable's internal buffer fills up (`highWaterMark`, default 16 KB for byte streams). `write()` then returns `false`, which signals *"stop sending"*, and the producer waits for the `'drain'` event.

```js
function writeMany(writable, data) {
  for (const chunk of data) {
    if (!writable.write(chunk)) {
      writable.once('drain', () => writeMany(writable, data.slice(data.indexOf(chunk) + 1)));
      return;
    }
  }
}
```
`pipe()` and `pipeline()` handle backpressure automatically. Prefer **`pipeline`** over `pipe` because `pipe` does not propagate errors or destroy streams on failure.

**Modes of Readable:** *paused* (default, use `read()`) and *flowing* (`'data'` events or `pipe`).

**TL;DR:**
Buffers hold binary data. Streams process data in chunks, saving memory. Use `stream.pipeline` and respect backpressure (`write()` returning `false` then wait for `'drain'`).

**Key mappings:**
- `Buffer` → raw bytes
- `Readable / Writable / Duplex / Transform` → the 4 stream types
- `highWaterMark` → internal buffer threshold
- `'drain'` → writable is ready again
- `pipeline` → safe piping with error handling

---

## 🔴 **Q8: How do you handle errors properly in Node.js (sync, async, process-level, and Express)?**

**Polished answer:**

**1️⃣ Distinguish error types**
- **Operational errors** (expected at runtime): invalid input, DB down, timeout, file not found. Handle and respond gracefully.
- **Programmer errors** (bugs): `TypeError`, undefined access. Log them, then **crash and restart** (the process may be in an unknown state).

**2️⃣ Synchronous code:** `try/catch`.

**3️⃣ Async code:** `try/catch` with `await`, or `.catch()`. For callbacks, check `err` first. **Never** throw inside a callback that isn't wrapped (it cannot be caught by an outer `try/catch`).

**4️⃣ EventEmitter:** an `'error'` event with **no listener throws** and can crash the process.

```js
emitter.on('error', err => console.error(err));
```

**5️⃣ Custom error classes**

```js
class AppError extends Error {
  constructor(message, status = 500, isOperational = true) {
    super(message);
    this.name = this.constructor.name;
    this.status = status;
    this.isOperational = isOperational;
    Error.captureStackTrace(this, this.constructor);
  }
}
class NotFoundError extends AppError {
  constructor(what = 'Resource') { super(`${what} not found`, 404); }
}
```

**6️⃣ Express centralised handling**

```js
const wrap = fn => (req, res, next) => fn(req, res, next).catch(next);

app.get('/users/:id', wrap(async (req, res) => {
  const user = await db.findUser(req.params.id);
  if (!user) throw new NotFoundError('User');
  res.json(user);
}));

app.use((err, req, res, next) => {
  if (!err.isOperational) console.error('BUG:', err);
  res.status(err.status || 500).json({
    error: err.isOperational ? err.message : 'Internal Server Error',
  });
});
```

**7️⃣ Process-level safety nets (log, then exit gracefully)**

```js
process.on('unhandledRejection', (reason) => {
  console.error('Unhandled Rejection:', reason);
  throw reason;                       // becomes uncaughtException
});
process.on('uncaughtException', (err) => {
  console.error('Uncaught Exception:', err);
  server.close(() => process.exit(1)); // let PM2, Docker or Kubernetes restart it
});
```

> ⚠️ Do **not** keep running after `uncaughtException`. State may be corrupt.

**TL;DR:**
Use `try/catch` plus `await`, custom error classes, one central Express error handler, handle `'error'` events, and treat `uncaughtException` or `unhandledRejection` as "log and restart".

**Key mappings:**
- `Operational error` → expected, handle it
- `Programmer error` → bug, restart
- `next(err)` → forward to the Express error handler
- `unhandledRejection` → rejected promise with no catch
- `Error.captureStackTrace` → cleaner stack traces for custom errors

---

## 🔴 **Q9: What is the EventEmitter in Node.js? Show how to use it and explain common pitfalls.**

**Polished answer:**

`EventEmitter` (from `node:events`) implements the **observer / pub-sub pattern**. Many core classes (`http.Server`, `streams`, `process`) inherit from it.

**Core API:** `on`/`addListener`, `once`, `emit`, `off`/`removeListener`, `removeAllListeners`, `listenerCount`, `prependListener`.

**🧪 Example**

```js
const EventEmitter = require('node:events');

class OrderService extends EventEmitter {
  placeOrder(order) {
    // ... save order
    this.emit('order:placed', order);   // notify listeners
  }
}

const svc = new OrderService();

svc.on('order:placed', o => console.log('Send email for', o.id));
svc.on('order:placed', o => console.log('Update inventory for', o.id));
svc.once('order:placed', () => console.log('First order bonus!'));
svc.on('error', err => console.error('Service error:', err.message));

svc.placeOrder({ id: 101 });
```

**Key behaviours**
- Listeners run **synchronously**, in **registration order**, when `emit` is called.
- `emit` returns `true` if there were listeners.
- Pass data as extra args: `emit('x', a, b)`.
- Use `events.once(emitter, 'name')` to **await** an event (promise-based).

**⚠️ Pitfalls**
1. **Memory leaks:** adding listeners repeatedly (e.g. in a loop or per-request). Node warns at more than 10 listeners (`MaxListenersExceededWarning`). Always `off()` when done.
2. **Unhandled `'error'` event** throws and crashes the process.
3. **Async listeners:** `emit` does not wait for them, and their errors will not propagate to the emitter.
4. `this` inside arrow vs normal function listeners (normal functions get `this` = emitter).

```js
const { once } = require('node:events');
const [data] = await once(svc, 'order:placed'); // awaiting an event
```

**TL;DR:**
`EventEmitter` = built-in pub/sub. `on` to subscribe, `emit` to publish. Listeners run synchronously in order. Always handle `'error'` and remove unused listeners.

**Key mappings:**
- `on / once / off` → subscribe, subscribe once, unsubscribe
- `emit` → trigger listeners synchronously
- `'error' event` → must have a listener
- `setMaxListeners` → adjust the leak warning threshold
- `events.once()` → promise form

---

## 🔴 **Q10: How do you implement authentication and authorization in Node.js (JWT, sessions, password hashing)?**

**Polished answer:**

**Authentication** = *who are you?* **Authorization** = *what are you allowed to do?*

**🔑 Password storage:** never store plaintext. Use a slow, salted hash: **bcrypt** (or argon2, scrypt).

**Two main approaches**

| | **Session (stateful)** | **JWT (stateless)** |
|---|---|---|
| State stored | Server (memory, Redis) | In the token itself |
| Client holds | Session ID cookie | Signed token |
| Revocation | Easy (delete session) | Harder (needs a blocklist or short expiry) |
| Scaling | Needs shared store | Easy horizontally |

**🧪 JWT flow with Express**

```js
const express = require('express');
const bcrypt = require('bcrypt');
const jwt = require('jsonwebtoken');

const app = express();
app.use(express.json());

const SECRET = process.env.JWT_SECRET;          // never hard-code
const users = new Map();                        // demo store

app.post('/register', async (req, res) => {
  const { email, password } = req.body;
  if (users.has(email)) return res.status(409).json({ error: 'Exists' });
  const passwordHash = await bcrypt.hash(password, 12);   // salt included
  users.set(email, { email, passwordHash, role: 'user' });
  res.status(201).json({ ok: true });
});

app.post('/login', async (req, res) => {
  const { email, password } = req.body;
  const user = users.get(email);
  const ok = user && await bcrypt.compare(password, user.passwordHash);
  if (!ok) return res.status(401).json({ error: 'Invalid credentials' }); // same message for both cases
  const token = jwt.sign({ sub: user.email, role: user.role }, SECRET, { expiresIn: '15m' });
  res.json({ token });
});

// authentication middleware
function authenticate(req, res, next) {
  const header = req.headers.authorization || '';
  const token = header.startsWith('Bearer ') ? header.slice(7) : null;
  if (!token) return res.status(401).json({ error: 'Missing token' });
  try {
    req.user = jwt.verify(token, SECRET);       // checks signature and expiry
    next();
  } catch {
    res.status(401).json({ error: 'Invalid or expired token' });
  }
}

// authorization middleware (RBAC)
const authorize = (...roles) => (req, res, next) =>
  roles.includes(req.user.role) ? next() : res.status(403).json({ error: 'Forbidden' });

app.get('/me', authenticate, (req, res) => res.json(req.user));
app.delete('/admin/users/:id', authenticate, authorize('admin'), (req, res) => res.sendStatus(204));
```

**✅ Best practices**
- Short-lived **access token** (about 15 min) plus a **refresh token** (httpOnly, Secure, SameSite cookie, rotated, stored hashed server-side).
- Always use HTTPS. Never put sensitive data in the JWT payload (it is only encoded, **not encrypted**).
- Pin the algorithm on verify (`{ algorithms: ['HS256'] }`) to avoid `alg` confusion attacks.
- Rate-limit login, and add lockout or MFA for sensitive apps.

**401 vs 403:** 401 = not authenticated. 403 = authenticated but not allowed.

**TL;DR:**
Hash passwords with **bcrypt**, issue **JWT** (short expiry) or sessions, verify in an `authenticate` middleware, and enforce roles in an `authorize` middleware.

**Key mappings:**
- `bcrypt.hash / compare` → slow salted password hashing
- `jwt.sign / verify` → create and validate a token
- `Bearer <token>` → standard Authorization header
- `401 / 403` → unauthenticated / forbidden
- `RBAC` → role-based access control

---

# 🟠 **PART 2 — TOP 25 (Q11 – Q25) · continuation after Top 10**

---

## 🟠 **Q11: What is the difference between `cluster`, `worker_threads`, and `child_process`? When do you use each?**

**Polished answer:**

| | **cluster** | **worker_threads** | **child_process** |
|---|---|---|---|
| Unit | Multiple **processes** (forked Node servers) | Multiple **threads** in one process | Any external **process** (Node or not) |
| Memory | Separate | Separate heap, can share `SharedArrayBuffer` | Separate |
| Communication | IPC messages | `postMessage`, shared memory | IPC, stdin/stdout |
| Main use | Use **all CPU cores for a web server** | **CPU-bound** JS tasks | Run shell commands, other languages, isolation |
| Overhead | High (process) | Lower | High |

**🧪 cluster: one worker per core**

```js
const cluster = require('node:cluster');
const os = require('node:os');
const http = require('node:http');

if (cluster.isPrimary) {
  for (let i = 0; i < os.availableParallelism(); i++) cluster.fork();
  cluster.on('exit', (worker) => {
    console.log(`Worker ${worker.process.pid} died, restarting`);
    cluster.fork();                       // self-healing
  });
} else {
  http.createServer((req, res) => res.end(`handled by ${process.pid}`)).listen(3000);
}
```
The primary distributes incoming connections (round-robin on Linux) to workers that **share the same port**.

**🧪 child_process: run an external command**

```js
const { execFile, spawn, fork } = require('node:child_process');
execFile('ls', ['-la'], (err, stdout) => console.log(stdout));
const child = fork('./task.js');          // Node child with an IPC channel
child.send({ job: 1 });
child.on('message', m => console.log('result', m));
```

**Choosing**
- Web server on a multi-core box → **cluster** (or PM2 cluster mode, or run multiple containers).
- Heavy computation (image resize, parsing, hashing) → **worker_threads** (ideally in a worker pool).
- Run `ffmpeg`, Python scripts, shell tools → **child_process**.

> ⚠️ In-memory state (sessions, caches) is **not shared** between cluster workers, so use Redis or a DB.

**TL;DR:**
`cluster` = scale a server across cores (processes). `worker_threads` = parallel CPU work (threads). `child_process` = run external programs or isolate work.

**Key mappings:**
- `cluster.fork()` → spawn a worker process
- `os.availableParallelism()` → number of usable cores
- `new Worker(file)` → thread
- `spawn / exec / execFile / fork` → child process variants
- `IPC` → inter-process communication via messages

---

## 🟠 **Q12: What is the libuv thread pool? Which operations use it, and how can you tune it?**

**Polished answer:**

**libuv** keeps a **pool of worker threads (default 4)** for operations that have **no non-blocking OS API**, or are CPU-heavy. Network I/O (TCP/UDP, HTTP) does **not** use the pool because it uses OS async primitives (epoll, kqueue, IOCP).

**Uses the thread pool**
- Most **`fs`** operations
- **`dns.lookup`** (uses `getaddrinfo`)
- **`crypto`**: `pbkdf2`, `scrypt`, `randomBytes`, `randomFill`
- **`zlib`** compression

**Does NOT use it:** sockets, HTTP, `dns.resolve*` (uses c-ares), timers.

**🧪 Demonstration: 5 pbkdf2 calls with a pool of 4**

```js
const crypto = require('node:crypto');
const start = Date.now();
for (let i = 1; i <= 5; i++) {
  crypto.pbkdf2('pw', 'salt', 500_000, 64, 'sha512', () =>
    console.log(`task ${i}: ${Date.now() - start}ms`));
}
// tasks 1-4 finish together; task 5 finishes noticeably later (waited for a free thread)
```

**Tuning**

```bash
UV_THREADPOOL_SIZE=16 node app.js   # max 1024; must be set before the pool is first used
```

**⚠️ Why it matters:** many concurrent `bcrypt` or `fs` calls can saturate the pool and **delay unrelated** operations such as DNS lookups, so it looks like "random slowness".

> 💡 Increasing beyond the number of CPU cores helps I/O-heavy tasks but not CPU-heavy ones.

**TL;DR:**
libuv's pool (default 4 threads) serves fs, crypto, zlib and `dns.lookup`. Raise it with `UV_THREADPOOL_SIZE` when those operations queue up.

**Key mappings:**
- `UV_THREADPOOL_SIZE` → pool size (default 4, max 1024)
- `fs, crypto, zlib, dns.lookup` → pooled
- `net/http sockets` → OS async, not pooled
- `Pool saturation` → hidden latency source

---

## 🟠 **Q13: Explain `Promise.all`, `allSettled`, `race`, `any`, and how to limit concurrency when processing many async tasks.**

**Polished answer:**

| Method | Resolves when | Rejects when |
|---|---|---|
| `Promise.all` | **all** fulfil (array of values) | **first** rejection (fail-fast) |
| `Promise.allSettled` | **all** settle (array of `{status, value/reason}`) | never |
| `Promise.race` | **first** settles (either way) | first settles with rejection |
| `Promise.any` | **first fulfils** | **all** reject (`AggregateError`) |

```js
const results = await Promise.allSettled([fetchA(), fetchB(), fetchC()]);
const ok = results.filter(r => r.status === 'fulfilled').map(r => r.value);

// timeout via race
const withTimeout = (p, ms) =>
  Promise.race([p, new Promise((_, rej) => setTimeout(() => rej(new Error('timeout')), ms))]);
```

**🧪 Problem:** `Promise.all(urls.map(fetch))` with 10,000 URLs opens 10,000 connections at once, which can exhaust sockets, memory, or hit rate limits. **Limit concurrency.**

```js
async function mapWithLimit(items, limit, worker) {
  const results = new Array(items.length);
  let index = 0;

  async function runner() {
    while (true) {
      const i = index++;                   // safe: single-threaded, no await between read and increment
      if (i >= items.length) return;
      results[i] = await worker(items[i], i);
    }
  }
  await Promise.all(Array.from({ length: Math.min(limit, items.length) }, runner));
  return results;
}

// usage: at most 5 requests in flight
const pages = await mapWithLimit(urls, 5, url => fetch(url).then(r => r.json()));
```
In production, use **`p-limit`** or **`p-queue`**.

**TL;DR:**
`all` = fail-fast, `allSettled` = collect everything, `race` = first to settle, `any` = first success. Cap parallelism with a small worker-pool pattern or `p-limit`.

**Key mappings:**
- `Promise.all` → all or nothing
- `Promise.allSettled` → never rejects
- `Promise.any` → first success
- `AggregateError` → all promises in `any` failed
- `p-limit` → concurrency limiter library

---

## 🟠 **Q14: Explain `package.json`, `package-lock.json`, semantic versioning, `dependencies` vs `devDependencies`, and npm vs yarn vs pnpm.**

**Polished answer:**

**`package.json`** is the project manifest: name, version, `scripts`, `main`/`exports`, `type`, `engines`, `dependencies`, `devDependencies`, `peerDependencies`, `optionalDependencies`.

**`package-lock.json`** records the **exact resolved version tree** (plus integrity hashes), so every install is **reproducible**. Commit it. In CI use **`npm ci`** (clean, strict, faster) instead of `npm install`.

**Semantic versioning: MAJOR.MINOR.PATCH**
- `^1.2.3` → `>=1.2.3 <2.0.0` (minor and patch updates allowed)
- `~1.2.3` → `>=1.2.3 <1.3.0` (patch only)
- `1.2.3` → exact
- MAJOR = breaking changes, MINOR = new backward-compatible features, PATCH = bug fixes.

**Dependency types**
- `dependencies` → needed at **runtime** (express, pg)
- `devDependencies` → build and test only (jest, eslint, typescript). Skipped with `npm install --omit=dev`
- `peerDependencies` → host app must provide it (plugins, e.g. a React component library)

**Useful commands**

```bash
npm init -y
npm install express             # adds to dependencies
npm install -D jest             # devDependency
npm ci                          # reproducible install for CI
npm outdated && npm audit fix
npx cowsay hi                   # run a package binary without installing globally
npm run build                   # custom script
```

**npm vs yarn vs pnpm**
- **npm:** default, bundled with Node.
- **yarn:** faster early on, workspaces and Plug'n'Play (Berry).
- **pnpm:** content-addressable store plus hard links, so **saves disk space**, is fast, and has **strict** node_modules (no phantom dependencies).

**TL;DR:**
`package.json` declares what you want, the lockfile pins what you got. Use `npm ci` in CI. `^` allows minor updates, `~` only patches. pnpm is the most space-efficient.

**Key mappings:**
- `^ / ~` → version range operators
- `npm ci` → clean install from the lockfile
- `devDependencies` → not needed in production
- `peerDependencies` → host-provided packages
- `npx` → execute a package binary

---

## 🟠 **Q15: How do you manage configuration and environment variables in Node.js?**

**Polished answer:**

Follow the **12-factor app** principle: **config lives in the environment**, never in code or Git.

**Reading env vars:** `process.env.NAME` (always a **string** or `undefined`).

```js
const port = Number(process.env.PORT) || 3000;
const isProd = process.env.NODE_ENV === 'production';
```

**Loading from a file in development**
- `dotenv`: `require('dotenv').config()` loads `.env`.
- Node 20.6+ built-in: `node --env-file=.env app.js`.

**✅ Validate config at startup (fail fast)**

```js
// config.js
const { z } = require('zod');

const schema = z.object({
  NODE_ENV: z.enum(['development', 'test', 'production']).default('development'),
  PORT: z.coerce.number().default(3000),
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
});

const parsed = schema.safeParse(process.env);
if (!parsed.success) {
  console.error('Invalid environment:', parsed.error.flatten().fieldErrors);
  process.exit(1);
}
module.exports = Object.freeze(parsed.data);
```

**Rules**
- Add `.env` to `.gitignore`. Commit a `.env.example` with fake values.
- Production secrets come from a **secret manager** (AWS Secrets Manager, Vault, Kubernetes Secrets), not from files in the image.
- `NODE_ENV=production` enables optimisations (Express caches views, libraries skip dev logic).
- Never log secrets.

**TL;DR:**
Use environment variables, validate them once at startup, keep secrets out of Git, and use a secret manager in production.

**Key mappings:**
- `process.env` → env variables (strings)
- `.env / dotenv / --env-file` → dev-time loading
- `NODE_ENV` → mode switch
- `12-factor` → config in the environment
- `zod / joi` → config validation

---

## 🟠 **Q16: How does memory management and garbage collection work in Node.js? How do you detect and fix memory leaks?**

**Polished answer:**

**V8 heap layout (generational GC)**
- **New space (young generation):** small, short-lived objects. Collected frequently by the fast **Scavenge** (minor GC).
- **Old space:** objects that survived two scavenges. Collected by **Mark-Sweep-Compact**, which is incremental, concurrent and parallel to reduce pauses.
- **Large object, code, map spaces**, plus **off-heap memory** (Buffers, native memory), shown in `process.memoryUsage()` as `external` and `arrayBuffers`.

```js
console.log(process.memoryUsage()); // rss, heapTotal, heapUsed, external, arrayBuffers
```
Default old-space limit depends on Node version and system memory. Raise it with `node --max-old-space-size=4096 app.js` (MB).

**🕳️ Common leak causes**
1. **Global variables or unbounded caches / Maps** that only grow.
2. **Listeners never removed** (`emitter.on` in a loop or per request).
3. **Closures** that hold references to large objects.
4. **Timers or intervals** never cleared (`setInterval`).
5. Storing request objects or sessions in memory forever.
6. Unresolved Promises holding large contexts.

**🔍 Detection**
- Watch `heapUsed` trend rising after GC (a sawtooth that keeps climbing).
- `node --inspect app.js` then **Chrome DevTools → Memory**: take **heap snapshots**, compare them, and look at **retainers**.
- `--heapsnapshot-signal=SIGUSR2`, `v8.writeHeapSnapshot()`, **clinic.js doctor / heapprofiler**, **0x**.
- Load test with **autocannon** while observing memory.

**🛠️ Fixes**
- Use **bounded caches** (LRU with max size / TTL, see Q48).
- `WeakMap` / `WeakRef` for metadata attached to objects.
- Remove listeners, `clearInterval`, `AbortController` for cleanup.
- Use streams instead of loading big files.

```js
// Leak example
const cache = {};
app.get('/user/:id', async (req, res) => {
  cache[req.params.id] = await loadUser(req.params.id);  // grows forever
  res.json(cache[req.params.id]);
});
```

**TL;DR:**
V8 uses generational GC (scavenge for young, mark-sweep for old). Leaks come from unbounded caches, listeners, closures and timers. Find them with heap snapshots and fix with bounded or weak references.

**Key mappings:**
- `heapUsed` → JS heap in use
- `Scavenge / Mark-Sweep` → minor / major GC
- `--max-old-space-size` → raise the heap limit
- `Heap snapshot` → compare snapshots to find leaks
- `WeakMap` → entry disappears when the key is collected

---

## 🟠 **Q17: How do you work with the file system in Node.js (sync vs async, large files, directories)?**

**Polished answer:**

Three API flavours in `fs`:
1. **Callback:** `fs.readFile(path, cb)`
2. **Promise:** `require('node:fs/promises')` ✅ recommended
3. **Sync:** `fs.readFileSync` (blocks, so fine only at startup or in CLI scripts)

**🧪 Common operations**

```js
const fs = require('node:fs/promises');
const path = require('node:path');

// read, write, append
const text = await fs.readFile(path.join(__dirname, 'a.txt'), 'utf8');
await fs.writeFile('out.json', JSON.stringify({ a: 1 }, null, 2));
await fs.appendFile('log.txt', 'line\n');

// directories
await fs.mkdir('data/logs', { recursive: true });
const entries = await fs.readdir('data', { withFileTypes: true });
for (const e of entries) console.log(e.name, e.isDirectory() ? 'dir' : 'file');

// metadata, existence, delete, rename
const st = await fs.stat('a.txt');            // st.size, st.mtime, st.isFile()
await fs.access('a.txt').then(() => true, () => false); // exists?
await fs.rm('data', { recursive: true, force: true });
await fs.rename('old.txt', 'new.txt');
```

**📏 Large files:** stream instead of reading fully (see Q7).

```js
const { createReadStream } = require('node:fs');
const readline = require('node:readline');

const rl = readline.createInterface({ input: createReadStream('huge.log'), crlfDelay: Infinity });
let count = 0;
for await (const line of rl) if (line.includes('ERROR')) count++;
console.log('errors:', count);
```

**✅ Tips**
- Use `path.join` / `path.resolve` (not string concatenation).
- Avoid check-then-act races (`exists` then `read`). Just attempt the operation and handle `ENOENT`.
- Watch files: `fs.watch` (platform-dependent, so consider `chokidar`).
- Write atomically: write to a temp file, then `rename`.

**TL;DR:**
Use `fs/promises` for normal work, streams or `readline` for big files, and never use sync methods inside request handlers.

**Key mappings:**
- `fs/promises` → promise-based API
- `fs.createReadStream` → chunked reading
- `{ recursive: true }` → mkdir -p / rm -rf
- `ENOENT` → no such file
- `path.join` → safe path building

---

## 🟠 **Q18: How do you create an HTTP server using only the core `http` module (routing, JSON body parsing, status codes)?**

**Polished answer:**

Frameworks like Express are thin layers over `http.createServer`. Knowing the raw version shows you understand what they do.

```js
const http = require('node:http');
const { URL } = require('node:url');

const items = new Map([[1, { id: 1, name: 'pen' }]]);

function readJson(req) {
  return new Promise((resolve, reject) => {
    let body = '';
    req.on('data', chunk => {
      body += chunk;
      if (body.length > 1e6) { reject(Object.assign(new Error('Payload too large'), { status: 413 })); req.destroy(); }
    });
    req.on('end', () => {
      try { resolve(body ? JSON.parse(body) : {}); }
      catch { reject(Object.assign(new Error('Invalid JSON'), { status: 400 })); }
    });
    req.on('error', reject);
  });
}

function send(res, status, data) {
  res.writeHead(status, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify(data));
}

const server = http.createServer(async (req, res) => {
  try {
    const url = new URL(req.url, `http://${req.headers.host}`);
    const parts = url.pathname.split('/').filter(Boolean);      // ['items', '1']

    if (req.method === 'GET' && url.pathname === '/items')
      return send(res, 200, [...items.values()]);

    if (req.method === 'GET' && parts[0] === 'items' && parts[1]) {
      const item = items.get(Number(parts[1]));
      return item ? send(res, 200, item) : send(res, 404, { error: 'Not found' });
    }

    if (req.method === 'POST' && url.pathname === '/items') {
      const body = await readJson(req);
      const id = Math.max(0, ...items.keys()) + 1;
      items.set(id, { id, name: body.name });
      return send(res, 201, items.get(id));
    }

    send(res, 404, { error: 'Route not found' });
  } catch (err) {
    send(res, err.status || 500, { error: err.message });
  }
});

server.listen(3000);
```

**Key points:** `req` is a **Readable stream**, `res` is a **Writable stream**. Always set `Content-Type`, handle errors, cap body size, and call `res.end()` exactly once.

**TL;DR:**
`http.createServer((req, res) => ...)`. Parse the URL and method yourself, collect the body from the stream, and write headers plus `res.end()`.

**Key mappings:**
- `req (IncomingMessage)` → readable stream
- `res (ServerResponse)` → writable stream
- `res.writeHead(status, headers)` → set status and headers
- `new URL()` → parse path and query
- `413 / 400` → payload too large / bad JSON

---

## 🟠 **Q19: What are REST API design best practices (resources, status codes, versioning, pagination, idempotency)?**

**Polished answer:**

**1️⃣ Resources (nouns), HTTP methods (verbs)**

| Action | Request | Success status |
|---|---|---|
| List | `GET /users` | 200 |
| Read | `GET /users/42` | 200 |
| Create | `POST /users` | **201** + `Location` header |
| Replace | `PUT /users/42` | 200 / 204 |
| Partial update | `PATCH /users/42` | 200 |
| Delete | `DELETE /users/42` | **204** |

**2️⃣ Status codes:** `200` OK, `201` Created, `204` No Content, `400` Bad Request, `401` Unauthenticated, `403` Forbidden, `404` Not Found, `409` Conflict, `422` Validation error, `429` Too Many Requests, `500` Server error, `503` Unavailable.

**3️⃣ Idempotency and safety**
- **Safe:** GET, HEAD (no state change).
- **Idempotent:** GET, PUT, DELETE (repeating gives the same end state). POST and PATCH are generally **not**.
- Make POSTs idempotent with an **`Idempotency-Key`** header (see Q61).

**4️⃣ Pagination, filtering, sorting:** `GET /orders?status=paid&sort=-createdAt&limit=20&cursor=abc` (see Q53).

**5️⃣ Versioning:** `/v1/users` (simple, popular) or header-based. Never break existing clients inside a version.

**6️⃣ Consistent error format**

```json
{ "error": { "code": "VALIDATION_ERROR", "message": "email is invalid", "details": [{ "field": "email" }] } }
```

**7️⃣ Other:** plural nouns, nested resources only one level deep (`/users/42/orders`), HTTPS, rate limits, caching headers (`ETag`, `Cache-Control`), HATEOAS if needed, OpenAPI documentation (Q76).

**TL;DR:**
Nouns for resources, correct verbs and status codes, consistent errors, pagination, versioning, idempotency for unsafe retries.

**Key mappings:**
- `POST → 201` / `DELETE → 204`
- `401 vs 403` → who are you vs not allowed
- `PUT` → idempotent replace
- `ETag` → conditional caching
- `Idempotency-Key` → safe retries

---

## 🟠 **Q20: How do you connect Node.js to a database? Explain connection pooling, transactions, and SQL vs NoSQL choices.**

**Polished answer:**

**Drivers and tools**
- **SQL (PostgreSQL / MySQL):** `pg`, `mysql2`; query builders (`knex`); ORMs (`Prisma`, `Sequelize`, `TypeORM`, `Drizzle`).
- **NoSQL:** MongoDB (`mongodb` driver, `Mongoose`), Redis (`ioredis`), DynamoDB SDK.

**🏊 Connection pooling:** opening a DB connection per request is slow and exhausts the DB. A **pool** keeps a set of reusable connections.

```js
const { Pool } = require('pg');
const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  max: 10,                       // pool size (tune relative to DB capacity and instance count)
  idleTimeoutMillis: 30_000,
  connectionTimeoutMillis: 5_000,
});

// simple query: pool checks out and releases automatically
const { rows } = await pool.query('SELECT * FROM users WHERE id = $1', [id]); // parameterised: prevents SQL injection
```

**🔁 Transactions: all or nothing (ACID)**

```js
async function transfer(from, to, amount) {
  const client = await pool.connect();         // MUST use the same connection for the whole transaction
  try {
    await client.query('BEGIN');
    await client.query('UPDATE accounts SET balance = balance - $1 WHERE id = $2', [amount, from]);
    await client.query('UPDATE accounts SET balance = balance + $1 WHERE id = $2', [amount, to]);
    await client.query('COMMIT');
  } catch (e) {
    await client.query('ROLLBACK');
    throw e;
  } finally {
    client.release();                          // always return it to the pool
  }
}
```

**SQL vs NoSQL**

| SQL | NoSQL (document) |
|---|---|
| Fixed schema, joins, strong ACID transactions | Flexible schema, horizontal scaling, nested data |
| Reporting, finance, relational data | Content, catalogs, event data, caching |

**✅ Tips:** parameterised queries only, index frequently queried columns, avoid N+1 queries (Q56), handle pool exhaustion and timeouts, run migrations in CI/CD.

**TL;DR:**
Use a pool (never one connection per request), parameterised queries, transactions on a single checked-out client, and pick SQL for relational and ACID needs, NoSQL for flexible or scale-out data.

**Key mappings:**
- `Pool` → reusable connections
- `$1, $2` → parameter placeholders
- `BEGIN / COMMIT / ROLLBACK` → transaction control
- `client.release()` → return the connection
- `ORM vs query builder` → abstraction vs control

---

## 🟠 **Q21: How do you test a Node.js application (unit, integration, mocking, API tests)?**

**Polished answer:**

**Test pyramid:** many fast **unit** tests, fewer **integration** tests (with real DB, often in Docker), few **end-to-end** tests.

**Tools:** **Jest** or **Vitest** (runner and assertions and mocks), **Mocha + Chai + Sinon**, **node:test** (built-in, Node 18+), **Supertest** (HTTP assertions), **Testcontainers** (real DB in tests), **nock / msw** (HTTP mocking).

**🧪 Unit test with mocking (Jest)**

```js
// userService.js
module.exports = ({ userRepo, mailer }) => ({
  async register(email) {
    if (await userRepo.findByEmail(email)) throw new Error('exists');
    const user = await userRepo.create({ email });
    await mailer.sendWelcome(email);
    return user;
  },
});

// userService.test.js
const makeService = require('./userService');

test('registers a new user and sends email', async () => {
  const userRepo = { findByEmail: jest.fn().mockResolvedValue(null), create: jest.fn().mockResolvedValue({ id: 1 }) };
  const mailer = { sendWelcome: jest.fn().mockResolvedValue() };
  const svc = makeService({ userRepo, mailer });          // dependency injection makes mocking easy

  await expect(svc.register('a@b.com')).resolves.toEqual({ id: 1 });
  expect(mailer.sendWelcome).toHaveBeenCalledWith('a@b.com');
});

test('rejects duplicate email', async () => {
  const svc = makeService({ userRepo: { findByEmail: jest.fn().mockResolvedValue({}) }, mailer: {} });
  await expect(svc.register('a@b.com')).rejects.toThrow('exists');
});
```

**🧪 API test with Supertest** (export `app` without calling `listen`)

```js
const request = require('supertest');
const app = require('./app');

test('POST /todos validates input', async () => {
  const res = await request(app).post('/todos').send({}).expect(400);
  expect(res.body.error).toMatch(/title/);
});
```

**✅ Practices:** AAA (Arrange-Act-Assert), isolate tests (reset DB or use transactions), no real network calls in unit tests, test error paths, run in CI with coverage, use fake timers (`jest.useFakeTimers()`) for time logic.

**TL;DR:**
Unit-test business logic with injected mocks, integration-test routes with Supertest and a real or containerised DB, and run everything in CI.

**Key mappings:**
- `jest.fn() / jest.mock()` → mock functions and modules
- `supertest` → test HTTP without opening a port
- `Dependency Injection` → easy mocking
- `node:test` → built-in runner
- `Testcontainers` → disposable real services

---

## 🟠 **Q22: How do you secure a Node.js/Express application (OWASP essentials)?**

**Polished answer:**

**Checklist with code**

```js
const express = require('express');
const helmet = require('helmet');
const cors = require('cors');
const rateLimit = require('express-rate-limit');
const hpp = require('hpp');

const app = express();
app.disable('x-powered-by');
app.use(helmet());                                      // secure headers (CSP, HSTS, noSniff, ...)
app.use(cors({ origin: ['https://myapp.com'], credentials: true })); // explicit allow-list, never '*' with credentials
app.use(express.json({ limit: '100kb' }));              // body size limit
app.use(hpp());                                         // HTTP parameter pollution
app.use('/api/', rateLimit({ windowMs: 15 * 60 * 1000, max: 300 }));
app.use('/api/login', rateLimit({ windowMs: 15 * 60 * 1000, max: 10 })); // brute-force protection
```

**Threats and defences**

| Threat | Defence |
|---|---|
| **Injection** (SQL/NoSQL/command) | Parameterised queries, validate input (Zod/Joi), never build queries from raw strings, avoid `exec` with user input |
| **XSS** | Escape output, CSP header, sanitise HTML (`DOMPurify`), httpOnly cookies |
| **CSRF** | SameSite cookies, CSRF tokens for cookie-based auth |
| **Broken auth** | bcrypt/argon2, short JWT expiry, MFA, rate limit, secure cookie flags |
| **Sensitive data exposure** | HTTPS/TLS, no secrets in code or logs, env or secret manager |
| **Vulnerable dependencies** | `npm audit`, Dependabot/Renovate, lockfile, minimal deps |
| **SSRF / path traversal** | Validate URLs and allow-lists; `path.resolve` and check prefix |
| **DoS** | Rate limiting, body limits, timeouts, avoid ReDoS-prone regex |
| **Misconfiguration** | Don't leak stack traces in production, run as non-root, least privilege |

**Cookie flags:** `httpOnly: true, secure: true, sameSite: 'lax' | 'strict'`.

**NoSQL injection example**

```js
// ❌ body { "email": { "$ne": null } } bypasses the check
User.findOne({ email: req.body.email, password: req.body.password });
// ✅ validate types first (z.string()), or use express-mongo-sanitize
```

**TL;DR:**
Helmet, strict CORS, validation, parameterised queries, rate limiting, secure cookies and auth, dependency audits, and no secrets or stack traces leaking.

**Key mappings:**
- `helmet` → security headers
- `CORS allow-list` → restrict browser origins
- `rate-limit` → brute-force and DoS control
- `Parameterised query` → SQL injection fix
- `npm audit` → vulnerable dependency check

---

## 🟠 **Q23: How do you implement graceful shutdown, logging, health checks, and process management (PM2) in production?**

**Polished answer:**

**1️⃣ Graceful shutdown:** on `SIGTERM` (sent by Docker, Kubernetes and PM2): stop accepting new connections, finish in-flight requests, close DB, Redis and queues, then exit.

```js
const server = app.listen(3000);
let shuttingDown = false;

async function shutdown(signal) {
  if (shuttingDown) return;
  shuttingDown = true;
  console.log(`${signal} received, shutting down`);

  const force = setTimeout(() => process.exit(1), 10_000);  // hard deadline
  force.unref();

  server.close(async () => {                  // stops new connections, waits for in-flight
    await Promise.allSettled([pool.end(), redis.quit()]);
    process.exit(0);
  });
  server.closeIdleConnections?.();            // Node 18.2+: drop idle keep-alive sockets
}
process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));
```

**2️⃣ Health endpoints**
- **Liveness** `/healthz`: process is up (restart if it fails).
- **Readiness** `/readyz`: dependencies OK (route traffic only when ready). Return **503 during shutdown**.

```js
app.get('/healthz', (req, res) => res.send('ok'));
app.get('/readyz', async (req, res) => {
  try { await pool.query('SELECT 1'); res.send('ready'); }
  catch { res.status(503).send('not ready'); }
});
```

**3️⃣ Logging:** use structured JSON logs (**pino** is the fastest; **winston** is flexible), with levels, request IDs and no secrets. Write to **stdout** and let the platform collect it.

```js
const pino = require('pino');
const logger = pino({ level: process.env.LOG_LEVEL || 'info' });
logger.info({ userId: 5, reqId: 'abc' }, 'order created');
```

**4️⃣ Process management**
- **PM2:** `pm2 start app.js -i max` (cluster mode), auto-restart, log rotation, `pm2 reload` (zero-downtime), ecosystem file.
- **Containers:** Docker plus Kubernetes/ECS restart policies replace PM2 in most modern setups (one process per container).
- Never rely on `nodemon` in production.

**TL;DR:**
Handle `SIGTERM`: `server.close()`, close resources, exit. Expose liveness and readiness probes, log structured JSON to stdout, and let PM2 or the orchestrator restart and scale.

**Key mappings:**
- `SIGTERM / SIGINT` → polite termination signals
- `server.close()` → stop accepting, finish active
- `liveness / readiness` → alive vs ready for traffic
- `pino / winston` → loggers
- `pm2 -i max` → one worker per core

---

## 🟠 **Q24: How do you use Redis for caching in Node.js? Explain cache-aside, TTL, and invalidation.**

**Polished answer:**

**Redis** is an in-memory key-value store with sub-millisecond latency. Uses: **cache**, **sessions**, **rate limiting**, **pub/sub**, **queues**, **distributed locks**.

**Cache-aside (lazy loading), the most common pattern**
1. Check cache. **Hit** → return.
2. **Miss** → read DB → store in cache with **TTL** → return.

```js
const Redis = require('ioredis');
const redis = new Redis(process.env.REDIS_URL);

async function getProduct(id) {
  const key = `product:${id}`;
  const cached = await redis.get(key);
  if (cached) return JSON.parse(cached);

  const product = await db.products.findById(id);
  if (product) await redis.set(key, JSON.stringify(product), 'EX', 300); // TTL 5 min
  return product;
}

async function updateProduct(id, data) {
  const updated = await db.products.update(id, data);
  await redis.del(`product:${id}`);                       // invalidate on write
  return updated;
}
```

**Strategies**
- **Write-through:** write cache and DB together. **Write-behind:** write cache, flush to DB later. **Read-through:** cache layer loads data itself.
- **Invalidation:** TTL, explicit delete on write, versioned keys (`product:v2:42`).

**⚠️ Problems and fixes**
- **Cache stampede** (a hot key expires and 1000 requests hit the DB). Use locking or request coalescing, TTL jitter, and early refresh.
- **Cache penetration** (queries for non-existent keys). Cache the "null" result briefly, or use a Bloom filter.
- **Stale data:** pick TTLs deliberately.
- Eviction policy: `maxmemory-policy allkeys-lru`.

**Request coalescing (in-process)**

```js
const inflight = new Map();
function coalesce(key, loader) {
  if (!inflight.has(key)) inflight.set(key, loader().finally(() => inflight.delete(key)));
  return inflight.get(key);
}
```

**TL;DR:**
Check Redis first, fall back to the DB, store with a TTL, and delete on writes. Guard against stampedes and stale data.

**Key mappings:**
- `cache-aside` → app manages the cache
- `TTL / EX` → expiry
- `Stampede` → many misses at once
- `LRU` → evict least recently used
- `ioredis` → popular Redis client

---

## 🟠 **Q25: How do you build real-time features in Node.js (WebSockets, Socket.IO, SSE, long polling)?**

**Polished answer:**

| Technique | Direction | Notes |
|---|---|---|
| **Polling / long polling** | client → server repeated | Simple, wasteful, works everywhere |
| **Server-Sent Events (SSE)** | server → client only | Plain HTTP, auto-reconnect, great for feeds and notifications |
| **WebSocket** | **full duplex** | Persistent TCP connection, low overhead, chat and games |
| **Socket.IO** | full duplex + extras | Rooms, namespaces, auto-reconnect, fallbacks, acks |

**🧪 WebSocket server (`ws`)**

```js
const { WebSocketServer } = require('ws');
const wss = new WebSocketServer({ port: 8080 });

wss.on('connection', (socket) => {
  socket.isAlive = true;
  socket.on('pong', () => (socket.isAlive = true));
  socket.on('message', (data) => {
    for (const client of wss.clients)                    // broadcast
      if (client.readyState === 1) client.send(data.toString());
  });
});

// heartbeat: remove dead connections
setInterval(() => {
  wss.clients.forEach(s => { if (!s.isAlive) return s.terminate(); s.isAlive = false; s.ping(); });
}, 30_000);
```

**🧪 Socket.IO rooms**

```js
const { Server } = require('socket.io');
const io = new Server(httpServer, { cors: { origin: 'https://myapp.com' } });

io.use((socket, next) => verifyJwt(socket.handshake.auth.token) ? next() : next(new Error('unauthorized')));

io.on('connection', (socket) => {
  socket.on('join', room => socket.join(room));
  socket.on('chat', ({ room, text }) => io.to(room).emit('chat', { user: socket.id, text }));
});
```

**🧪 SSE**

```js
app.get('/events', (req, res) => {
  res.set({ 'Content-Type': 'text/event-stream', 'Cache-Control': 'no-cache', Connection: 'keep-alive' });
  res.flushHeaders();
  const t = setInterval(() => res.write(`data: ${JSON.stringify({ time: Date.now() })}\n\n`), 1000);
  req.on('close', () => clearInterval(t));
});
```

**📈 Scaling WebSockets:** connections are **stateful**. With several Node instances you need a **Redis adapter** (`@socket.io/redis-adapter`) or pub/sub so a message sent on instance A reaches clients on instance B, plus **sticky sessions** at the load balancer (for Socket.IO with long-polling fallback), authentication on connect, and backpressure checks (`socket.bufferedAmount`).

**TL;DR:**
Use WebSocket or Socket.IO for two-way real-time, SSE for one-way push. Scale across instances with a Redis pub/sub adapter.

**Key mappings:**
- `ws` → lightweight WebSocket library
- `Socket.IO rooms` → group broadcasting
- `SSE (text/event-stream)` → server push over HTTP
- `Heartbeat ping/pong` → detect dead connections
- `Redis adapter` → cross-instance messaging

---

# 🟡 **PART 3 — TOP 50 (Q26 – Q50) · continuation after Top 25**

---

## 🟡 **Q26: When should you use Node.js, and when should you avoid it? Compare it with Java and Python.**

**Polished answer:**

**✅ Great fit**
- REST and GraphQL APIs, BFF and API gateways
- Real-time apps (chat, notifications, collaboration, live dashboards)
- Streaming and proxying data
- Microservices, serverless functions (fast cold start)
- Tooling and CLIs, SSR and full-stack JS or TypeScript (shared language and types)
- High-concurrency, I/O-bound workloads

**❌ Poor fit**
- Heavy CPU-bound computation (video encoding, ML training, scientific computing) unless offloaded
- Systems requiring strong multi-threaded shared-memory models
- Very complex, long-lived enterprise domains where team prefers strongly-typed ecosystems (though TypeScript narrows this gap)

| | **Node.js** | **Java (Spring)** | **Python (Django/FastAPI)** |
|---|---|---|---|
| Concurrency model | Event loop + async I/O | Thread-per-request (or virtual threads, reactive) | Threads limited by GIL; asyncio |
| CPU-bound | Weak (workers) | Strong | Weak (use C extensions, multiprocessing) |
| Startup / memory | Light, fast | Heavier | Medium |
| Ecosystem | npm (huge) | Mature enterprise | Data science and ML strength |
| Typing | JS / TypeScript | Static | Dynamic (type hints) |

> 💡 Interview framing: *"I choose Node when the workload is I/O-bound and the team benefits from one language across the stack. For CPU-heavy parts I offload to worker threads or a dedicated service."*

**TL;DR:**
Node shines for I/O-heavy, real-time, API and tooling work. It struggles with CPU-heavy tasks unless you offload them.

**Key mappings:**
- `I/O-bound` → Node strength
- `CPU-bound` → offload to workers or services
- `npm` → largest package ecosystem
- `Full-stack JS` → shared language and types
- `Cold start` → good for serverless

---

## 🟡 **Q27: What are the Node.js global objects and the `process` object? What are `__dirname`, `global`, `globalThis`, and `process.exit()` vs `process.exitCode`?**

**Polished answer:**

**Globals:** `global` / `globalThis`, `process`, `Buffer`, `console`, `setTimeout / setInterval / setImmediate`, `queueMicrotask`, `URL`, `URLSearchParams`, `TextEncoder`, `AbortController`, `fetch`, `structuredClone`.

**Module-scoped (not true globals):** `require`, `module`, `exports`, `__dirname`, `__filename` (CJS only).

**`process` essentials**

```js
process.argv            // ['node path', 'script path', ...args]
process.env             // environment variables
process.cwd()           // current working directory (differs from __dirname!)
process.pid / process.platform / process.version / process.versions
process.uptime()
process.memoryUsage()
process.hrtime.bigint() // high-resolution timer (nanoseconds)
process.stdin / stdout / stderr
process.on('SIGTERM' | 'exit' | 'uncaughtException' | 'unhandledRejection', handler)
```

**`process.exit(code)` vs `process.exitCode`**
- `process.exit(1)` terminates **immediately**. Pending async work (flushing logs, open writes) can be **lost**.
- `process.exitCode = 1` lets the event loop **drain naturally**, then exits with that code. ✅ Safer.

**`__dirname` vs `process.cwd()`:** `__dirname` is the folder of the **current file**, while `cwd()` is where the **command was run**.

**TL;DR:**
`process` exposes args, env, signals and exit control. Prefer `process.exitCode` over `process.exit()` so pending work finishes. `__dirname` is per-file, `cwd()` is per-launch.

**Key mappings:**
- `process.argv` → CLI arguments
- `process.hrtime.bigint()` → precise timing
- `process.exitCode` → graceful exit status
- `globalThis` → standard global reference
- `__dirname` → directory of the current CJS file

---

## 🟡 **Q28: How do you parse request bodies and handle file uploads (multer, streaming, S3) in Node.js?**

**Polished answer:**

**Body parsers (Express)**
- `express.json()` → `application/json`
- `express.urlencoded({ extended: true })` → HTML form posts
- **Multipart** (`multipart/form-data`, files) needs **multer**, **busboy** or **formidable**.

**🧪 multer (disk storage with limits and type check)**

```js
const multer = require('multer');
const path = require('node:path');
const crypto = require('node:crypto');

const upload = multer({
  storage: multer.diskStorage({
    destination: 'uploads/',
    filename: (req, file, cb) =>
      cb(null, crypto.randomUUID() + path.extname(file.originalname)),   // never trust the original name
  }),
  limits: { fileSize: 5 * 1024 * 1024, files: 1 },                       // 5 MB
  fileFilter: (req, file, cb) =>
    ['image/png', 'image/jpeg'].includes(file.mimetype) ? cb(null, true) : cb(new Error('Only PNG/JPEG')),
});

app.post('/avatar', upload.single('avatar'), (req, res) => {
  res.status(201).json({ file: req.file.filename, size: req.file.size });
});
```

**✅ Production approach: presigned URL upload straight to S3** (the file never passes through your server)

```js
const { S3Client, PutObjectCommand } = require('@aws-sdk/client-s3');
const { getSignedUrl } = require('@aws-sdk/s3-request-presigner');
const s3 = new S3Client({ region: 'ap-south-1' });

app.post('/uploads/sign', authenticate, async (req, res) => {
  const key = `users/${req.user.sub}/${crypto.randomUUID()}`;
  const url = await getSignedUrl(s3, new PutObjectCommand({ Bucket: process.env.BUCKET, Key: key, ContentType: req.body.type }), { expiresIn: 300 });
  res.json({ url, key });
});
```

**⚠️ Security:** validate MIME type **and** magic bytes, set size limits, randomise names (avoid path traversal), store outside the web root, virus-scan if required, and stream large files with `busboy` instead of buffering in memory (`multer.memoryStorage()` is risky for big files).

**TL;DR:**
JSON and URL-encoded bodies use built-in parsers. Files need multer or busboy with limits and validation. Prefer presigned URLs to cloud storage for scale.

**Key mappings:**
- `multipart/form-data` → file upload encoding
- `multer.single / array / fields` → upload handlers
- `limits.fileSize` → size cap
- `Presigned URL` → direct client-to-S3 upload
- `req.file` → uploaded file metadata

---

## 🟡 **Q29: How do you write a custom Transform stream and use `stream.pipeline` with async generators?**

**Polished answer:**

**🧪 Custom Transform (uppercase + line counter)**

```js
const { Transform } = require('node:stream');
const { pipeline } = require('node:stream/promises');
const fs = require('node:fs');

class Upper extends Transform {
  _transform(chunk, encoding, callback) {
    this.push(chunk.toString().toUpperCase());
    callback();                               // signal chunk done (callback(err) to fail)
  }
  _flush(callback) {                          // called at the end
    this.push('\n-- END --\n');
    callback();
  }
}

await pipeline(fs.createReadStream('in.txt'), new Upper(), fs.createWriteStream('out.txt'));
```

**🧪 Async generator as a transform (modern and concise)**

```js
async function* parseCsvLines(source) {
  let leftover = '';
  for await (const chunk of source) {
    const lines = (leftover + chunk).split('\n');
    leftover = lines.pop();                   // the last piece may be incomplete
    for (const line of lines) yield line.split(',');
  }
  if (leftover) yield leftover.split(',');
}

await pipeline(
  fs.createReadStream('data.csv', { encoding: 'utf8' }),
  parseCsvLines,
  async function* (rows) { for await (const r of rows) yield JSON.stringify(r) + '\n'; },
  fs.createWriteStream('data.ndjson')
);
```

**Object mode:** `new Transform({ objectMode: true, transform(obj, _, cb) { cb(null, { ...obj, seen: true }); } })` lets streams carry JS objects instead of bytes/strings.

**✅ Why `pipeline` over `pipe`:** propagates errors, destroys all streams on failure, returns a promise, and handles backpressure.

**Readable from iterable:** `Readable.from(['a', 'b'])`. **Stream to string:** `for await (const c of stream) s += c`.

**TL;DR:**
Implement `_transform` (and `_flush`) or use async generators, and wire stages with `stream/promises.pipeline` for safe, backpressure-aware processing.

**Key mappings:**
- `_transform(chunk, enc, cb)` → per-chunk processing
- `_flush` → final data at end
- `objectMode` → JS objects in streams
- `Readable.from()` → stream from iterable
- `pipeline` → error-safe composition

---

## 🟡 **Q30: How do OAuth 2.0 / OpenID Connect work, and how do you implement social login and RBAC in Node.js (Passport)?**

**Polished answer:**

**OAuth 2.0** = *delegated authorization* (an app gets limited access to your resources without your password). **OpenID Connect (OIDC)** adds an **identity layer** (an `id_token` JWT saying who the user is).

**Authorization Code flow (with PKCE for public clients)**

```
1. User clicks "Login with Google" → app redirects to provider /authorize (client_id, redirect_uri, scope, state, code_challenge)
2. User authenticates and consents at the provider
3. Provider redirects back: /callback?code=XYZ&state=...
4. Server exchanges code (+ client_secret or code_verifier) at /token → access_token, id_token, refresh_token
5. Server verifies the id_token, finds or creates the local user, issues its own session or JWT
```
Always verify `state` (CSRF protection) and use PKCE.

**🧪 Passport.js example (Google)**

```js
const passport = require('passport');
const { Strategy: GoogleStrategy } = require('passport-google-oauth20');

passport.use(new GoogleStrategy({
  clientID: process.env.GOOGLE_ID,
  clientSecret: process.env.GOOGLE_SECRET,
  callbackURL: '/auth/google/callback',
}, async (accessToken, refreshToken, profile, done) => {
  const user = await Users.upsert({ provider: 'google', providerId: profile.id, email: profile.emails[0].value });
  done(null, user);
}));

app.get('/auth/google', passport.authenticate('google', { scope: ['profile', 'email'] }));
app.get('/auth/google/callback',
  passport.authenticate('google', { session: false, failureRedirect: '/login' }),
  (req, res) => res.redirect(`/app?token=${signJwt(req.user)}`)   // prefer httpOnly cookie in real apps
);
```

**RBAC / ABAC**
- **RBAC:** roles to permissions (`admin`, `editor`). Middleware `authorize('admin')` (Q10).
- **ABAC / policy:** decisions based on attributes (`user.id === resource.ownerId`). Libraries: **CASL**, **Casbin**.
- Always check **ownership** on resources (prevents IDOR: Insecure Direct Object Reference).

**TL;DR:**
OAuth2 = delegated access, OIDC = identity. Use Authorization Code + PKCE, verify `state` and `id_token`, then map to your own user and roles.

**Key mappings:**
- `Authorization Code + PKCE` → safest browser and mobile flow
- `id_token` → OIDC identity proof
- `state` → CSRF guard in the flow
- `Passport strategy` → pluggable auth provider
- `IDOR` → missing ownership check

---

## 🟡 **Q31: How do microservices communicate in Node.js, and what resilience patterns (timeouts, retries, circuit breaker) do you use?**

**Polished answer:**

**Communication styles**
- **Synchronous:** REST/HTTP, **gRPC** (fast, typed, Protocol Buffers, Q63), GraphQL federation.
- **Asynchronous (events/messages):** RabbitMQ, Kafka, SQS/SNS, NATS, Redis streams. This gives loose coupling and better resilience.

**Patterns**
- **API Gateway / BFF:** single entry point (routing, auth, rate-limit).
- **Service discovery and load balancing** (Kubernetes DNS, Consul).
- **Saga** for distributed transactions (choreography or orchestration), **Outbox** for reliable event publishing (Q93).
- **Database per service**, **CQRS / event sourcing** where useful.

**Resilience essentials**
1. **Timeouts** on every outbound call.
2. **Retries with exponential backoff and jitter**, only for idempotent operations.
3. **Circuit breaker:** after N failures stop calling for a cooldown (closed → open → half-open).
4. **Bulkheads** (limit concurrency per dependency), **fallbacks**, **idempotency keys**.

**🧪 Circuit breaker (minimal)**

```js
class CircuitBreaker {
  constructor(fn, { failureThreshold = 5, resetMs = 10_000 } = {}) {
    Object.assign(this, { fn, failureThreshold, resetMs, failures: 0, state: 'CLOSED', openedAt: 0 });
  }
  async call(...args) {
    if (this.state === 'OPEN') {
      if (Date.now() - this.openedAt < this.resetMs) throw new Error('Circuit open');
      this.state = 'HALF_OPEN';                       // allow a trial request
    }
    try {
      const result = await this.fn(...args);
      this.failures = 0; this.state = 'CLOSED';
      return result;
    } catch (err) {
      if (++this.failures >= this.failureThreshold || this.state === 'HALF_OPEN') {
        this.state = 'OPEN'; this.openedAt = Date.now();
      }
      throw err;
    }
  }
}
const breaker = new CircuitBreaker((id) => fetch(`http://inventory/items/${id}`, { signal: AbortSignal.timeout(2000) }));
```
Libraries: **opossum** (circuit breaker), **axios-retry**, **cockatiel**.

**TL;DR:**
Prefer async messaging for decoupling, sync calls with timeouts, retries and circuit breakers for resilience, and sagas or outbox for cross-service consistency.

**Key mappings:**
- `Circuit breaker` → stop calling failing services
- `Exponential backoff + jitter` → smart retries
- `Saga` → distributed transaction pattern
- `Bulkhead` → isolate resource usage
- `gRPC / Kafka / RabbitMQ` → RPC and messaging options

---

## 🟡 **Q32: How do you run background jobs and use message queues (BullMQ, RabbitMQ, Kafka) in Node.js?**

**Polished answer:**

**Why queues?** Move slow or unreliable work (emails, video processing, reports, webhooks) **out of the request cycle**: respond fast, retry on failure, smooth traffic spikes, scale workers independently.

**Choosing**

| Tool | Best for |
|---|---|
| **BullMQ** (Redis) | Job queues with retries, delays, priorities, repeatable jobs, rate limit |
| **RabbitMQ** | Complex routing (exchanges), task queues, acks |
| **Kafka** | High-throughput event streaming, replay, ordered partitions, analytics |
| **SQS / Pub/Sub** | Managed cloud queues |

**🧪 BullMQ**

```js
const { Queue, Worker } = require('bullmq');
const connection = { host: '127.0.0.1', port: 6379 };

// producer (API server)
const emailQueue = new Queue('email', { connection });
app.post('/signup', async (req, res) => {
  const user = await createUser(req.body);
  await emailQueue.add('welcome', { userId: user.id }, {
    attempts: 5, backoff: { type: 'exponential', delay: 2000 },
    removeOnComplete: 1000, removeOnFail: 5000,
  });
  res.status(201).json(user);                 // does not wait for the email
});

// consumer (separate process)
new Worker('email', async (job) => {
  await sendWelcomeEmail(job.data.userId);
}, { connection, concurrency: 10 });
```

**Delivery guarantees:** most queues give **at-least-once** delivery, so duplicates can happen and consumers must be **idempotent** (e.g. dedupe by job ID, use unique constraints). Use a **dead-letter queue (DLQ)** for poison messages.

**Kafka note:** consumers in a **consumer group** share partitions; ordering is guaranteed **per partition** (choose the key wisely).

**TL;DR:**
Offload slow work to a queue with retries, backoff and a DLQ. Make consumers idempotent. BullMQ for simple Redis-based jobs, RabbitMQ for routing, Kafka for streams.

**Key mappings:**
- `At-least-once` → possible duplicates
- `DLQ` → parking lot for failed messages
- `BullMQ attempts/backoff` → retry config
- `Kafka partition key` → ordering guarantee
- `Idempotent consumer` → safe to process twice

---

## 🟡 **Q33: Which design patterns are commonly used in Node.js (Singleton, Factory, Observer, Strategy, Middleware, DI)?**

**Polished answer:**

**Singleton:** the module cache makes every `require`d module a natural singleton.

```js
// db.js
const { Pool } = require('pg');
module.exports = new Pool({ connectionString: process.env.DATABASE_URL }); // one pool for the whole app
```

**Factory:** create objects without exposing construction details.

```js
function createLogger(type) {
  switch (type) {
    case 'json': return { log: (m) => console.log(JSON.stringify({ m })) };
    case 'pretty': return { log: (m) => console.log(`[LOG] ${m}`) };
    default: throw new Error('unknown logger');
  }
}
```

**Observer:** `EventEmitter` (Q9).

**Strategy:** swap algorithms at runtime.

```js
const paymentStrategies = {
  card: (amt) => chargeCard(amt),
  upi: (amt) => chargeUpi(amt),
  wallet: (amt) => chargeWallet(amt),
};
const pay = (method, amt) => (paymentStrategies[method] ?? (() => { throw new Error('bad method'); }))(amt);
```

**Middleware / Chain of Responsibility:** Express and Koa pipelines (Q50).

**Dependency Injection:** pass dependencies in, so code is testable (see Q21, Q34).

**Repository:** hides data-access details behind an interface. **Decorator**, **Adapter** (wrap a third-party SDK behind your own interface), **Proxy** (caching or access control).

**⚠️ Warning:** the module-cache singleton is **per process**, so with `cluster` or multiple pods you have multiple "singletons".

**TL;DR:**
Node modules are singletons by default. Use Factory, Strategy, Observer (EventEmitter), Middleware chains, Repository and DI to keep code flexible and testable.

**Key mappings:**
- `Module cache` → natural singleton
- `EventEmitter` → Observer
- `Express middleware` → Chain of Responsibility
- `Repository` → data-access abstraction
- `DI` → inject, don't import, dependencies

---

## 🟡 **Q34: How do you structure a large Node.js project (layered architecture, controller-service-repository, dependency injection)?**

**Polished answer:**

**Layered (3-tier) architecture**

```
src/
├── app.js                # builds the Express app (no listen), easy to test
├── server.js             # listen and graceful shutdown
├── config/               # validated env config
├── modules/
│   └── users/
│       ├── user.routes.js      # URL → controller mapping
│       ├── user.controller.js  # HTTP concerns: parse req, call service, shape res
│       ├── user.service.js     # business logic (framework-agnostic)
│       ├── user.repository.js  # DB access only
│       ├── user.schema.js      # validation (Zod)
│       └── user.test.js
├── middlewares/          # auth, error, rate-limit
├── lib/                  # logger, db, redis, queue clients
└── utils/
```

**Responsibilities**
- **Route:** wiring only.
- **Controller:** thin, translates HTTP to a service call.
- **Service:** business rules, orchestration and transactions (no `req`/`res`).
- **Repository:** queries. Swappable and mockable.

**🧪 Wiring with manual DI (composition root)**

```js
// container.js
const userRepository = new UserRepository(db);
const userService = new UserService({ userRepository, mailer });
const userController = new UserController(userService);
module.exports = { userController };

// user.routes.js
router.post('/', validate(createUserSchema), wrap(userController.create));
```

**✅ Principles:** separation of concerns, single responsibility, dependency inversion, feature-based (modular) folders instead of type-based at scale, keep config and secrets out of code, one place for error handling, and consider NestJS if you want DI and structure built in (Q87).

**TL;DR:**
Separate HTTP (controller), business logic (service) and data access (repository), wire them with DI in one composition root, and group code by feature.

**Key mappings:**
- `Controller` → HTTP layer
- `Service` → business rules
- `Repository` → persistence
- `Composition root` → where dependencies are assembled
- `app.js / server.js split` → testability

---

## 🟡 **Q35: Compare Express, Fastify, Koa, Hapi, and NestJS. How do you choose?**

**Polished answer:**

| Framework | Characteristics | Choose when |
|---|---|---|
| **Express** | Minimal, biggest ecosystem, middleware model, mature | Default, quick APIs, huge community |
| **Fastify** | **Fastest** of the common ones, schema-based validation and serialization (JSON Schema), encapsulated plugins, built-in logger (pino) | Performance-sensitive APIs |
| **Koa** | From the Express authors; `async/await`-first, `ctx` object, onion middleware, tiny core | Clean minimal design, you assemble your own stack |
| **Hapi** | Config-driven, built-in auth and validation, enterprise focus | Large teams wanting convention |
| **NestJS** | Opinionated, **TypeScript**, Angular-style modules, **DI**, decorators, works on Express or Fastify | Large apps and teams, microservices, structure and testability |

**Fastify example**

```js
const fastify = require('fastify')({ logger: true });

fastify.post('/users', {
  schema: { body: { type: 'object', required: ['email'], properties: { email: { type: 'string', format: 'email' } } },
            response: { 201: { type: 'object', properties: { id: { type: 'integer' } } } } },
}, async (req, reply) => reply.code(201).send({ id: 1 }));

fastify.listen({ port: 3000 });
```

**Koa onion model:** `await next()` lets downstream run, then code after it runs on the way back up.

**Decision hint:** small or medium API → Express or Fastify; high-throughput → Fastify; big team and long-lived code → NestJS.

**TL;DR:**
Express = ubiquitous and flexible, Fastify = fast and schema-driven, Koa = minimalist modern core, NestJS = structured and enterprise-scale.

**Key mappings:**
- `Express` → ecosystem
- `Fastify` → speed and schemas
- `Koa` → async onion middleware
- `NestJS` → DI and modules
- `JSON Schema` → Fastify validation and serialization

---

## 🟡 **Q36: How do you use TypeScript with Node.js? What are its benefits and how do you set it up?**

**Polished answer:**

**Benefits:** compile-time type safety, autocomplete and refactoring, self-documenting APIs, fewer runtime bugs, shared types between frontend and backend.

**Setup**

```bash
npm i -D typescript @types/node tsx
npx tsc --init
```

**Typical `tsconfig.json`**

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "outDir": "dist",
    "rootDir": "src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "sourceMap": true
  },
  "include": ["src"]
}
```

**Scripts:** `"dev": "tsx watch src/server.ts"`, `"build": "tsc"`, `"start": "node dist/server.js"`. Node 22+ can strip types experimentally, and `ts-node` is an alternative.

**🧪 Typed Express handler**

```ts
import express, { Request, Response, NextFunction } from 'express';
import { z } from 'zod';

const CreateUser = z.object({ email: z.string().email(), age: z.number().int().min(18) });
type CreateUserDto = z.infer<typeof CreateUser>;   // runtime validation and static type from one schema

interface User extends CreateUserDto { id: number }

const app = express();
app.use(express.json());

app.post('/users', (req: Request<{}, User, unknown>, res: Response<User | { error: string }>, next: NextFunction) => {
  const parsed = CreateUser.safeParse(req.body);
  if (!parsed.success) return res.status(400).json({ error: parsed.error.message });
  res.status(201).json({ id: 1, ...parsed.data });
});
```

**⚠️ Key point:** TypeScript types are **erased at runtime**. External input (HTTP bodies, env, DB rows) must still be **validated at runtime** (Zod, io-ts, class-validator).

**Good-to-know features:** `unknown` over `any`, generics, discriminated unions, `satisfies`, utility types (`Partial`, `Pick`, `Omit`), declaration merging (extend `Express.Request` with `user`).

**TL;DR:**
TypeScript adds static safety on top of Node. Compile to JS, run with `tsx` in dev, and still validate untrusted data at runtime.

**Key mappings:**
- `@types/node` → Node typings
- `tsx / ts-node` → run TS directly
- `strict: true` → recommended safety level
- `z.infer` → type from the schema
- `Types erased at runtime` → validate external input

---

## 🟡 **Q37: How do you optimize the performance of a Node.js application?**

**Polished answer:**

**Measure first** (profile, then optimise): load test with **autocannon / k6 / wrk**, profile with `--prof`, **clinic.js**, **0x**, and use APM (Datadog, New Relic, OpenTelemetry).

**Checklist (highest impact first)**

1. **Never block the event loop:** no sync fs/crypto in handlers; offload CPU to workers (Q4); avoid huge `JSON.parse/stringify` in one go (stream or chunk).
2. **Database:** indexes, avoid N+1, select only the needed columns, pagination, connection pooling, read replicas.
3. **Caching:** Redis, in-memory LRU, HTTP caching (`ETag`, `Cache-Control`), CDN for static assets.
4. **Concurrency:** `Promise.all` for independent I/O (with limits); cluster or horizontal scaling to use all cores.
5. **Payload:** `compression` middleware or (better) gzip/brotli at the reverse proxy; send less data (field selection, pagination).
6. **HTTP:** keep-alive agents for outbound calls, HTTP/2 at the proxy, timeouts.
7. **Streaming** large responses instead of buffering.
8. **Logging:** async fast logger (pino), avoid `console.log` in hot paths.
9. **Code-level:** avoid memory churn in hot loops, use `Map/Set` appropriately, avoid `delete` on hot objects, pre-compile regexes, use `Buffer` and `TypedArray` for binary.
10. **Runtime:** `NODE_ENV=production`, current LTS Node version, tune heap and thread pool where justified.
11. Serve static files with **Nginx/CDN**, not Node.

**🧪 Quick load test**

```bash
npx autocannon -c 100 -d 30 http://localhost:3000/api/items
```

**Metrics to track:** p50/p95/p99 latency, throughput (RPS), error rate, event loop lag, heap usage, GC pauses, DB query time.

**TL;DR:**
Profile, keep the loop free, fix DB access, cache aggressively, stream and compress, scale horizontally, and verify with load tests and event loop metrics.

**Key mappings:**
- `autocannon / k6` → load testing
- `clinic.js / 0x` → profiling and flamegraphs
- `p95/p99` → tail latency
- `Event loop lag` → blocking indicator
- `Cache + index + pool` → typical big wins

---

## 🟡 **Q38: How do you debug and profile a Node.js application (inspect, breakpoints, CPU profiling, flamegraphs)?**

**Polished answer:**

**Debugging**
- `node --inspect app.js` (or `--inspect-brk` to pause on the first line), then open `chrome://inspect` or attach **VS Code** (launch config or "JavaScript Debug Terminal").
- Breakpoints, conditional breakpoints, **logpoints**, watch expressions, call stack, async stack traces.
- `debugger;` statement triggers a breakpoint when a debugger is attached.
- Good logging: structured logs with request IDs (see Q23, Q60).
- Node's **`--trace-warnings`**, **`--trace-uncaught`**, **`NODE_DEBUG=http,net`** for internals, and `--enable-source-maps` for TypeScript traces.

**CPU profiling and flamegraphs**

```bash
node --prof app.js                 # V8 tick profile
node --prof-process isolate-*.log  # human readable summary

npx clinic doctor -- node app.js   # diagnoses event loop, CPU, I/O, memory
npx clinic flame -- node app.js    # flamegraph
npx 0x app.js                      # flamegraph
```
Read a flamegraph: **wide blocks = time spent**, so optimise the widest functions.

**Programmatic measurement**

```js
const { performance, monitorEventLoopDelay } = require('node:perf_hooks');

performance.mark('start');
await work();
performance.mark('end');
performance.measure('work', 'start', 'end');
console.log(performance.getEntriesByName('work')[0].duration);

const h = monitorEventLoopDelay({ resolution: 20 });
h.enable();
setInterval(() => console.log('p99 loop delay ms', h.percentile(99) / 1e6), 5000);
```

**Memory:** heap snapshots in DevTools (Q16), `process.memoryUsage()`.

**Production:** use APM and OpenTelemetry traces, and the diagnostic report (`--report-on-fatalerror`, `process.report.writeReport()`).

**TL;DR:**
`--inspect` for breakpoints, `clinic`/`0x`/`--prof` for CPU flamegraphs, `perf_hooks` for timing and loop lag, heap snapshots for memory.

**Key mappings:**
- `--inspect / --inspect-brk` → attach a debugger
- `Flamegraph` → wide frames = hot code
- `perf_hooks` → built-in timing API
- `monitorEventLoopDelay` → loop lag histogram
- `--enable-source-maps` → readable TS stack traces

---

## 🟡 **Q39: What Node.js-specific vulnerabilities should you know (prototype pollution, ReDoS, path traversal, command injection, insecure deserialization)?**

**Polished answer:**

**1️⃣ Prototype pollution:** attacker-controlled keys such as `__proto__` modify `Object.prototype`, affecting every object.

```js
// ❌ vulnerable deep merge
function merge(t, s) { for (const k in s) typeof s[k] === 'object' ? merge(t[k] ??= {}, s[k]) : (t[k] = s[k]); return t; }
merge({}, JSON.parse('{"__proto__":{"isAdmin":true}}'));
console.log({}.isAdmin); // true
```
✅ Defence: skip `__proto__`, `constructor`, `prototype` keys; use `Object.create(null)` or `Map`; validate with schemas; keep libraries (lodash etc.) updated; `node --disable-proto=delete`.

**2️⃣ ReDoS (Regex Denial of Service):** catastrophic backtracking such as `/^(a+)+$/` on `"aaaa...!"` freezes the event loop. ✅ Avoid nested quantifiers, cap input length, use `safe-regex` or **RE2** (`re2` package).

**3️⃣ Path traversal:** `GET /files?name=../../etc/passwd`

```js
const base = path.resolve('/srv/files');
const target = path.resolve(base, req.query.name);
if (!target.startsWith(base + path.sep)) return res.sendStatus(400);   // ✅
```

**4️⃣ Command injection:** never pass user input to `exec` (shell). Use `execFile` / `spawn` with an **argument array** and no shell.

```js
exec(`convert ${userFile} out.png`);                // ❌
execFile('convert', [userFile, 'out.png']);         // ✅
```

**5️⃣ Insecure deserialization / `eval`:** never `eval`, `new Function`, `vm` with untrusted code. Avoid `node-serialize`-style libraries.

**6️⃣ SSRF:** validate and allow-list URLs the server fetches (block internal IPs such as 169.254.169.254).

**7️⃣ Timing attacks:** compare secrets with `crypto.timingSafeEqual`.

**8️⃣ Supply chain:** typosquatting, malicious install scripts (Q86).

**TL;DR:**
Block `__proto__` keys, avoid catastrophic regex, resolve and verify file paths, use `execFile` with arrays, never eval user data, allow-list outbound URLs.

**Key mappings:**
- `__proto__` → prototype pollution vector
- `ReDoS` → regex that hangs the loop
- `path.resolve + startsWith` → traversal guard
- `execFile / spawn` → safe command execution
- `timingSafeEqual` → constant-time comparison

---

## 🟡 **Q40: What is `AsyncLocalStorage` and how do you propagate request context (request ID, user) without passing it everywhere?**

**Polished answer:**

**Problem:** in a concurrent server you want a **request ID** or **user** available in loggers, services and DB layers without threading a `ctx` parameter through every function. Global variables break because requests interleave.

**`AsyncLocalStorage`** (`node:async_hooks`) keeps a store **bound to the async execution chain**, similar to thread-local storage in other languages.

```js
const { AsyncLocalStorage } = require('node:async_hooks');
const crypto = require('node:crypto');

const als = new AsyncLocalStorage();

// middleware: start a context for each request
app.use((req, res, next) => {
  const store = { requestId: req.headers['x-request-id'] || crypto.randomUUID(), userId: null };
  als.run(store, next);                    // everything called inside next() sees this store
});

app.use((req, res, next) => {              // after auth
  const store = als.getStore();
  if (store && req.user) store.userId = req.user.sub;
  next();
});

// anywhere deep in the code, no parameters needed
function log(message) {
  const ctx = als.getStore() ?? {};
  console.log(JSON.stringify({ message, requestId: ctx.requestId, userId: ctx.userId }));
}

async function createOrder() {
  await db.insert('orders', {});
  log('order created');                    // still has the right requestId after await
}
```

**Use cases:** correlation IDs for logs and traces, multi-tenant context, per-request DB transactions, OpenTelemetry context propagation.

**Notes:** small overhead; contexts can be lost with some non-promise-aware libraries or custom queues (use `AsyncResource` to bind callbacks). Libraries like **cls-hooked** were the older approach.

**TL;DR:**
`AsyncLocalStorage.run(store, fn)` gives every async call inside `fn` access to the same context via `getStore()`. It is perfect for request IDs and tenant info.

**Key mappings:**
- `als.run(store, cb)` → create a context
- `als.getStore()` → read the current context
- `Correlation ID` → trace a request across logs
- `AsyncResource` → manual context binding
- `async_hooks` → underlying module

---

## 🟡 **Q41: How do you use the `crypto` module (hashing, HMAC, random values, encryption)?**

**Polished answer:**

```js
const crypto = require('node:crypto');
```

**1️⃣ Hashing (integrity, fingerprints; NOT for passwords)**

```js
const sha = crypto.createHash('sha256').update('hello').digest('hex');
```

**2️⃣ HMAC (message authentication, webhook signatures)**

```js
const sig = crypto.createHmac('sha256', process.env.WEBHOOK_SECRET).update(rawBody).digest('hex');
const valid = crypto.timingSafeEqual(Buffer.from(sig), Buffer.from(receivedSig)); // constant-time compare
// (check lengths first: timingSafeEqual throws if lengths differ)
```

**3️⃣ Secure random**

```js
crypto.randomBytes(32).toString('hex');   // tokens
crypto.randomUUID();                      // UUID v4
crypto.randomInt(0, 1_000_000);           // OTP (never Math.random for security)
```

**4️⃣ Password hashing (slow, salted):** `crypto.scrypt` (built-in), or bcrypt and argon2 packages.

```js
const salt = crypto.randomBytes(16);
const hash = crypto.scryptSync('password', salt, 64);
```

**5️⃣ Symmetric encryption (AES-256-GCM: authenticated encryption)**

```js
function encrypt(plaintext, key) {                       // key: 32 bytes
  const iv = crypto.randomBytes(12);                     // unique per message
  const cipher = crypto.createCipheriv('aes-256-gcm', key, iv);
  const enc = Buffer.concat([cipher.update(plaintext, 'utf8'), cipher.final()]);
  return Buffer.concat([iv, cipher.getAuthTag(), enc]).toString('base64');
}
function decrypt(payload, key) {
  const buf = Buffer.from(payload, 'base64');
  const iv = buf.subarray(0, 12), tag = buf.subarray(12, 28), data = buf.subarray(28);
  const decipher = crypto.createDecipheriv('aes-256-gcm', key, iv);
  decipher.setAuthTag(tag);
  return Buffer.concat([decipher.update(data), decipher.final()]).toString('utf8');
}
```

**6️⃣ Asymmetric:** `generateKeyPairSync('rsa' | 'ed25519')`, `sign` / `verify`, `publicEncrypt`.

**Rules:** don't invent your own crypto, never reuse an IV with the same key, prefer GCM over CBC, keep keys in a KMS or secret manager, and avoid MD5 and SHA-1 for security.

**TL;DR:**
Hash with SHA-256, sign with HMAC, use `randomBytes` and `randomInt` for secrets, scrypt or bcrypt for passwords, and AES-256-GCM for encryption.

**Key mappings:**
- `createHash` → one-way digest
- `createHmac` → keyed signature
- `randomBytes / randomInt` → secure randomness
- `AES-GCM + IV + authTag` → authenticated encryption
- `timingSafeEqual` → constant-time compare

---

## 🟡 **Q42: What is the difference between `module.exports` and `exports`? How do circular dependencies and the module resolution algorithm work?**

**Polished answer:**

**`exports` is just a reference to `module.exports`** (initially the same empty object). `require` returns **`module.exports`**.

```js
exports.a = 1;                     // ✅ adds property to the shared object
module.exports = { b: 2 };         // ✅ replaces the export (now `exports` is disconnected)
exports = { c: 3 };                // ❌ only rebinds the local variable, so nothing is exported
```

**Circular dependency**

```js
// a.js
exports.loaded = false;
const b = require('./b');
console.log('in a, b.loaded =', b.loaded);
exports.loaded = true;

// b.js
const a = require('./a');          // gets a's PARTIAL exports (loaded === false)
console.log('in b, a.loaded =', a.loaded);
exports.loaded = true;
```
`require('./a')` from `b` returns whatever `a` has exported **so far**. Fixes: restructure to remove the cycle (extract shared code to a third module), require lazily inside functions, or use dependency injection. In ESM, live bindings help, but accessing a not-yet-initialised binding throws a `ReferenceError` (TDZ).

**Resolution algorithm for `require(X)`**
1. **Core module** (`fs`, `node:http`) → return it.
2. If `X` starts with `./`, `../` or `/` → resolve as **file** (`X`, `X.js`, `X.json`, `X.node`) then as **directory** (`X/package.json` "main", then `X/index.js`).
3. Otherwise → look in `./node_modules`, `../node_modules`, `../../node_modules`... up to the root, then global folders.
4. Not found → `MODULE_NOT_FOUND`.

**Tools:** `require.resolve('pkg')` shows the resolved path. `require.cache` can be cleared (e.g. in hot reload).

**TL;DR:**
`exports` points at `module.exports`, so never reassign it. Cycles give partial exports. `require` resolves core modules, then files and directories, then walks up `node_modules`.

**Key mappings:**
- `exports = ...` → does nothing for consumers
- `module.exports = ...` → replaces what is exported
- `Circular require` → partial object
- `require.resolve` → see the resolved path
- `node_modules walk-up` → package lookup order

---

## 🟡 **Q43: What are the key ES Modules features in Node.js (top-level await, `import.meta`, dual packages, `exports` map, CJS interop)?**

**Polished answer:**

**Enable ESM:** `.mjs`, or `"type": "module"` in `package.json`.

**Top-level `await`**

```js
import { readFile } from 'node:fs/promises';
const config = JSON.parse(await readFile(new URL('./config.json', import.meta.url), 'utf8'));
```

**`__dirname` replacement**

```js
import { fileURLToPath } from 'node:url';
import path from 'node:path';
const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);
// Node 20.11+: import.meta.dirname and import.meta.filename
```

**Differences to remember**
- File extensions are **mandatory** in relative imports (`./util.js`).
- Imports are **static and hoisted**. For dynamic loading use `await import('./x.js')`.
- Strict mode always on; no `require`, `module`, `__dirname`.
- ESM can `import` CJS (module.exports becomes the default export; named exports are detected only sometimes). CJS can load ESM only via dynamic `import()` (newer Node versions also allow `require(esm)` in some cases).
- JSON import: `import data from './d.json' with { type: 'json' };`

**`exports` map in `package.json` (publishing libraries)**

```json
{
  "name": "my-lib",
  "type": "module",
  "exports": {
    ".": { "import": "./dist/index.js", "require": "./dist/index.cjs" },
    "./utils": "./dist/utils.js"
  }
}
```
It defines the public entry points (consumers cannot deep-import private files) and enables **dual packages** (ESM + CJS).

**Dynamic import in CJS**

```js
(async () => { const { default: chalk } = await import('chalk'); })();
```

**TL;DR:**
ESM = static `import`, top-level await, `import.meta.url`, mandatory extensions, and `exports` maps for dual publishing. Interop with CJS works, with some limits.

**Key mappings:**
- `"type": "module"` → treat `.js` as ESM
- `import.meta.url / dirname` → current-file info
- `await import()` → dynamic import
- `exports` field → public API map
- `Dual package` → ships ESM and CJS

---

## 🟡 **Q44: Which core JavaScript concepts are asked in Node.js interviews (closures, `this`, prototypes, hoisting, scope, event loop in JS, currying)?**

**Polished answer:**

**Closures:** a function remembers variables from the scope where it was **defined**, even after that scope has finished.

```js
function counter() { let n = 0; return () => ++n; }
const c = counter(); c(); c(); // 2 (n is private)
```
Classic trap:

```js
for (var i = 0; i < 3; i++) setTimeout(() => console.log(i)); // 3 3 3 (var is function-scoped)
for (let j = 0; j < 3; j++) setTimeout(() => console.log(j)); // 0 1 2 (let is block-scoped, new binding per iteration)
```

**Hoisting:** declarations are moved up. `var` is initialised as `undefined`; `let`/`const` are hoisted but in the **Temporal Dead Zone** (access throws); function declarations are fully hoisted; function expressions are not.

**`this` rules (in order):** `new` binding → explicit (`call/apply/bind`) → implicit (method owner `obj.fn()`) → default (`undefined` in strict mode, global otherwise). **Arrow functions** have no own `this` (lexical).

```js
const o = { name: 'A', regular() { return this.name; }, arrow: () => this.name };
o.regular(); // 'A'     o.arrow(); // undefined (this is not o)
```

**Prototypes:** objects inherit through the prototype chain. `class` is syntax sugar over prototypes.

```js
function Animal(n) { this.n = n; }
Animal.prototype.speak = function () { return this.n + ' speaks'; };
class Dog extends Animal { speak() { return super.speak() + ' woof'; } }
```

**Other favourites:** `==` vs `===`, `null` vs `undefined`, `Map/Set/WeakMap`, shallow vs deep copy (`structuredClone`), destructuring, spread/rest, optional chaining `?.`, nullish coalescing `??`, generators and iterators, `Symbol`, immutability (`Object.freeze`), pass-by-value vs reference semantics, **debounce/throttle** (Q47), currying and memoization (Q98).

**TL;DR:**
Know closures, scope and hoisting (TDZ), the four `this` rules and arrow behaviour, prototype inheritance, and the usual `var`-in-loop trap.

**Key mappings:**
- `Closure` → function plus its defining scope
- `TDZ` → let/const before initialisation
- `bind / call / apply` → explicit `this`
- `Arrow function` → lexical `this`
- `Prototype chain` → inheritance mechanism

---

## 🟡 **Q45: 🧪 Implement your own `EventEmitter` from scratch.**

**Polished answer:**

Requirements to cover: `on`, `once`, `off`, `emit` (returns boolean), `error` event behaviour, listener order, and safe removal during emit.

```js
class MyEmitter {
  #events = new Map();                           // eventName -> array of listeners

  on(event, listener) {
    if (typeof listener !== 'function') throw new TypeError('listener must be a function');
    if (!this.#events.has(event)) this.#events.set(event, []);
    this.#events.get(event).push(listener);
    return this;                                 // chainable
  }

  once(event, listener) {
    const wrapper = (...args) => {
      this.off(event, wrapper);
      listener.apply(this, args);
    };
    wrapper.original = listener;                 // so off(event, listener) still works
    return this.on(event, wrapper);
  }

  off(event, listener) {
    const list = this.#events.get(event);
    if (!list) return this;
    const idx = list.findIndex(l => l === listener || l.original === listener);
    if (idx !== -1) list.splice(idx, 1);
    if (list.length === 0) this.#events.delete(event);
    return this;
  }

  emit(event, ...args) {
    const list = this.#events.get(event);
    if (!list || list.length === 0) {
      if (event === 'error') throw args[0] instanceof Error ? args[0] : new Error('Unhandled error event');
      return false;
    }
    for (const l of [...list]) l.apply(this, args);   // copy: listeners may remove themselves during emit
    return true;
  }

  listenerCount(event) { return this.#events.get(event)?.length ?? 0; }
}

// test
const e = new MyEmitter();
e.once('hi', n => console.log('once', n));
e.on('hi', n => console.log('on', n));
e.emit('hi', 1);   // once 1, on 1
e.emit('hi', 2);   // on 2
```

**Why copy the array?** If a `once` listener removes itself while `emit` is iterating, mutating the same array would skip the next listener.

**TL;DR:**
Map of event name to listener array. `once` wraps the listener to auto-remove. `emit` iterates over a **copy** and throws on an unhandled `'error'`.

**Key mappings:**
- `Map<event, listeners[]>` → storage
- `once wrapper` → auto-unsubscribe
- `[...list]` → safe iteration during removal
- `Return this` → chaining
- `emit('error')` → throws if no listener

---

## 🟡 **Q46: 🧪 Implement `promisify` and polyfills for `Promise.all` and `Promise.race`.**

**Polished answer:**

**`promisify` (error-first callbacks)**

```js
function promisify(fn) {
  return function (...args) {
    return new Promise((resolve, reject) => {
      fn.call(this, ...args, (err, ...values) => {
        if (err) return reject(err);
        resolve(values.length > 1 ? values : values[0]);
      });
    });
  };
}

const readFileP = promisify(require('node:fs').readFile);
console.log(await readFileP(__filename, 'utf8'));
```

**`Promise.all` polyfill**

```js
function promiseAll(iterable) {
  return new Promise((resolve, reject) => {
    const items = Array.from(iterable);
    const results = new Array(items.length);
    let remaining = items.length;
    if (remaining === 0) return resolve([]);

    items.forEach((item, i) => {
      Promise.resolve(item).then(value => {       // wrap so plain values work too
        results[i] = value;                       // keep ORIGINAL order, not completion order
        if (--remaining === 0) resolve(results);
      }, reject);                                 // first rejection wins
    });
  });
}

promiseAll([1, Promise.resolve(2), new Promise(r => setTimeout(() => r(3), 100))]).then(console.log); // [1,2,3]
```

**`Promise.race` polyfill**

```js
const promiseRace = (iterable) =>
  new Promise((resolve, reject) => {
    for (const item of iterable) Promise.resolve(item).then(resolve, reject);   // first to settle wins
  });
```

**`allSettled` polyfill (bonus)**

```js
const allSettled = (ps) => Promise.all([...ps].map(p =>
  Promise.resolve(p).then(value => ({ status: 'fulfilled', value }), reason => ({ status: 'rejected', reason }))));
```

**Edge cases to mention:** empty input, non-promise values, order preservation, rejection after resolution is ignored (a promise settles once).

**TL;DR:**
`promisify` wraps an error-first callback in a Promise. `all` counts completions and stores results by index. `race` resolves or rejects with the first settled input.

**Key mappings:**
- `new Promise((res, rej) => ...)` → constructor wrapper
- `results[i]` → preserve order
- `remaining counter` → detect completion
- `Promise.resolve(x)` → normalise non-promises
- `Settles once` → later results are ignored

---

## 🟡 **Q47: 🧪 Implement `debounce`, `throttle`, and a `retry` helper with exponential backoff, jitter, and timeout (using `AbortController`).**

**Polished answer:**

**Debounce:** run only after the calls **stop** for `wait` ms (search box, resize).

```js
function debounce(fn, wait) {
  let timer;
  const debounced = function (...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), wait);
  };
  debounced.cancel = () => clearTimeout(timer);
  return debounced;
}
```

**Throttle:** run at most **once per interval** (scroll, rate-limit).

```js
function throttle(fn, interval) {
  let last = 0;
  return function (...args) {
    const now = Date.now();
    if (now - last >= interval) { last = now; return fn.apply(this, args); }
  };
}
```

**Retry with exponential backoff, jitter and per-attempt timeout**

```js
const sleep = (ms) => new Promise(r => setTimeout(r, ms));

async function retry(fn, { retries = 5, baseMs = 200, maxMs = 5000, timeoutMs = 3000, shouldRetry = () => true } = {}) {
  let attempt = 0;
  while (true) {
    const ac = new AbortController();
    const timer = setTimeout(() => ac.abort(new Error('timeout')), timeoutMs);
    try {
      return await fn({ signal: ac.signal, attempt });
    } catch (err) {
      if (attempt >= retries || !shouldRetry(err)) throw err;
      const exp = Math.min(maxMs, baseMs * 2 ** attempt);
      const delay = Math.random() * exp;                  // "full jitter": avoids thundering herd
      await sleep(delay);
      attempt++;
    } finally {
      clearTimeout(timer);
    }
  }
}

// usage
const data = await retry(
  ({ signal }) => fetch('https://api.example.com/data', { signal }).then(r => { if (!r.ok) throw Object.assign(new Error('HTTP ' + r.status), { status: r.status }); return r.json(); }),
  { shouldRetry: (e) => !e.status || e.status >= 500 }     // never retry 4xx
);
```

**Why jitter?** Without it, thousands of clients retry at the same instants and hammer the recovering server.

**Only retry** idempotent operations or those protected by an idempotency key.

**TL;DR:**
Debounce waits for quiet, throttle limits frequency, and retry uses backoff times jitter plus `AbortController` timeouts and never retries non-retryable errors.

**Key mappings:**
- `debounce` → trailing-edge, wait for silence
- `throttle` → at most once per interval
- `2 ** attempt` → exponential backoff
- `Jitter` → randomise the delay
- `AbortController` → cancel timed-out work

---

## 🟡 **Q48: 🧪 Implement an LRU Cache with O(1) `get` and `put`.**

**Polished answer:**

**Idea:** a `Map` in JavaScript **preserves insertion order**. On each access, delete and re-insert the key so the **most recent is last**. The **first key** is the least recently used, so evict it when over capacity.

```js
class LRUCache {
  constructor(capacity, ttlMs = 0) {
    if (capacity <= 0) throw new RangeError('capacity must be > 0');
    this.capacity = capacity;
    this.ttlMs = ttlMs;
    this.map = new Map();               // key -> { value, expiresAt }
  }

  get(key) {
    if (!this.map.has(key)) return undefined;
    const entry = this.map.get(key);
    if (entry.expiresAt && entry.expiresAt < Date.now()) {   // optional TTL
      this.map.delete(key);
      return undefined;
    }
    this.map.delete(key);               // refresh recency
    this.map.set(key, entry);
    return entry.value;
  }

  put(key, value) {
    if (this.map.has(key)) this.map.delete(key);
    else if (this.map.size >= this.capacity) {
      const oldest = this.map.keys().next().value;            // least recently used
      this.map.delete(oldest);
    }
    this.map.set(key, { value, expiresAt: this.ttlMs ? Date.now() + this.ttlMs : 0 });
  }
}

const cache = new LRUCache(2);
cache.put('a', 1); cache.put('b', 2);
cache.get('a');          // 1   (a becomes most recent)
cache.put('c', 3);       // evicts 'b'
console.log(cache.get('b')); // undefined
```

**Complexity:** `Map` operations are O(1) on average, so `get` and `put` are **O(1)**.

**Alternative (classic interview version):** hash map plus **doubly linked list** (head = most recent, tail = least recent). Move nodes on access, remove the tail on eviction.

**In production:** use `lru-cache` or Redis (`maxmemory-policy allkeys-lru`). Remember this cache is **per-process**.

**TL;DR:**
A `Map` keeps insertion order, so delete and re-set on access and evict `map.keys().next().value`. All operations are O(1).

**Key mappings:**
- `Map insertion order` → recency tracking
- `delete + set` → move to most recent
- `keys().next().value` → LRU key
- `Doubly linked list + hash` → classic alternative
- `TTL` → time-based expiry extension

---

## 🟡 **Q49: 🧪 Implement a rate limiter middleware (fixed window, sliding window, token bucket).**

**Polished answer:**

**Algorithms**

| Algorithm | Behaviour | Pros / cons |
|---|---|---|
| **Fixed window** | N requests per calendar window | Simple. Burst at window edges (2N in a short time) |
| **Sliding window log** | Keep timestamps; count those within the last window | Accurate, more memory |
| **Token bucket** | Bucket refills at rate r up to capacity C; each request takes 1 token | Allows controlled **bursts**, smooth, very common |
| **Leaky bucket** | Requests drain at a constant rate | Smooths output |

**🧪 Token bucket middleware (in-memory)**

```js
function tokenBucketLimiter({ capacity = 10, refillPerSec = 5, keyFn = req => req.ip } = {}) {
  const buckets = new Map();           // key -> { tokens, last }

  // cleanup so the Map does not leak
  setInterval(() => {
    const cutoff = Date.now() - 10 * 60_000;
    for (const [k, b] of buckets) if (b.last < cutoff) buckets.delete(k);
  }, 60_000).unref();

  return (req, res, next) => {
    const key = keyFn(req);
    const now = Date.now();
    const b = buckets.get(key) ?? { tokens: capacity, last: now };

    // refill based on elapsed time
    b.tokens = Math.min(capacity, b.tokens + ((now - b.last) / 1000) * refillPerSec);
    b.last = now;

    if (b.tokens < 1) {
      const retryAfter = Math.ceil((1 - b.tokens) / refillPerSec);
      res.set('Retry-After', String(retryAfter));
      buckets.set(key, b);
      return res.status(429).json({ error: 'Too Many Requests' });
    }
    b.tokens -= 1;
    buckets.set(key, b);
    res.set('X-RateLimit-Remaining', String(Math.floor(b.tokens)));
    next();
  };
}

app.use('/api', tokenBucketLimiter({ capacity: 20, refillPerSec: 10 }));
```

**🌐 Distributed version (multiple instances):** state must be shared, so use **Redis** with an **atomic Lua script** or `INCR` + `EXPIRE` (fixed window):

```js
async function fixedWindow(redis, key, limit, windowSec) {
  const count = await redis.incr(key);
  if (count === 1) await redis.expire(key, windowSec);
  return count <= limit;
}
```
Libraries: `express-rate-limit` with `rate-limit-redis`, `rate-limiter-flexible`.

**Tips:** identify clients by API key or user ID (not only IP behind proxies, see `trust proxy` in Q97), return `429` with `Retry-After`, and use stricter limits on login and expensive endpoints.

**TL;DR:**
Token bucket = refill over time, spend a token per request, `429` when empty. Use Redis atomic ops to share limits across instances.

**Key mappings:**
- `Token bucket` → burst-friendly limiter
- `429 + Retry-After` → standard response
- `INCR + EXPIRE` → simple Redis fixed window
- `Lua script` → atomic multi-step Redis logic
- `trust proxy` → correct client IP behind a proxy

---

## 🟡 **Q50: 🧪 Implement an Express/Koa-style middleware pipeline (`compose`) from scratch.**

**Polished answer:**

**Idea:** each middleware receives `(ctx, next)`. Calling `next()` runs the **next** middleware and returns a promise. Code after `await next()` runs on the way back (the **onion model**).

```js
function compose(middlewares) {
  for (const fn of middlewares) if (typeof fn !== 'function') throw new TypeError('middleware must be a function');

  return function run(ctx, finalHandler) {
    let index = -1;

    function dispatch(i) {
      if (i <= index) return Promise.reject(new Error('next() called multiple times'));
      index = i;
      const fn = i === middlewares.length ? finalHandler : middlewares[i];
      if (!fn) return Promise.resolve();
      try {
        return Promise.resolve(fn(ctx, () => dispatch(i + 1)));   // wrap sync and async functions
      } catch (err) {
        return Promise.reject(err);
      }
    }
    return dispatch(0);
  };
}

// usage
const app = compose([
  async (ctx, next) => { const t = Date.now(); await next(); console.log(`took ${Date.now() - t}ms`); }, // 1: before and after
  async (ctx, next) => { ctx.user = { id: 1 }; await next(); },                                           // 2
  async (ctx, next) => { if (!ctx.user) throw new Error('unauthorised'); await next(); },                  // 3
]);

app({ path: '/hello' }, async (ctx) => console.log('final handler for', ctx.path, ctx.user))
  .catch(err => console.error('pipeline error:', err.message));
```

**Execution order:** `1-before → 2-before → 3-before → final → 3-after → 2-after → 1-after`.

**Express-style (callback) variant**

```js
function runStack(stack, req, res) {
  let i = 0;
  const next = (err) => {
    const layer = stack[i++];
    if (!layer) return err ? res.end('Error: ' + err.message) : res.end('Not found');
    try {
      if (err) { layer.length === 4 ? layer(err, req, res, next) : next(err); }   // error middleware has 4 params
      else if (layer.length < 4) layer(req, res, next);
      else next();
    } catch (e) { next(e); }
  };
  next();
}
```

**TL;DR:**
`dispatch(i)` calls middleware `i` with a `next` that dispatches `i+1`. Guard against double `next()`, and return promises so `await next()` forms the onion.

**Key mappings:**
- `dispatch(i)` → recursion over the middleware array
- `next()` → run the downstream middleware
- `Onion model` → code before and after `await next()`
- `fn.length === 4` → Express error middleware detection
- `index guard` → prevents multiple `next()` calls

---

# 🔵 **PART 4 — TOP 100 (Q51 – Q100) · continuation after Top 50**

---

## 🔵 **Q51: 🧪 Predict the output: async ordering puzzles (nextTick, microtasks, timers, `await`, `forEach`).**

**Polished answer:**

**Rules to apply:** (1) sync code first, (2) `nextTick` queue, (3) microtasks (promise reactions, code after `await`), (4) timers / immediates. Code *after* `await` is a microtask. The body of `new Promise(executor)` runs **synchronously**.

**Puzzle 1**

```js
async function a() { console.log('a1'); await b(); console.log('a2'); }
async function b() { console.log('b'); }

console.log('start');
setTimeout(() => console.log('timeout'), 0);
a();
new Promise(r => { console.log('p1'); r(); }).then(() => console.log('p2'));
process.nextTick(() => console.log('tick'));
console.log('end');
```
**Output:** `start, a1, b, p1, end, tick, a2, p2, timeout`

*Why:* `a()` runs synchronously until the first `await` (printing `a1`, then `b`). The continuation `a2` is queued as a microtask first, and `p2` second. `tick` runs before microtasks. `timeout` goes last.

**Puzzle 2: microtasks run between timers (Node 11+)**

```js
setTimeout(() => console.log('t1'), 0);
setTimeout(() => { console.log('t2'); Promise.resolve().then(() => console.log('m')); }, 0);
setTimeout(() => console.log('t3'), 0);
```
**Output:** `t1, t2, m, t3` (before Node 11 it was `t1, t2, t3, m`).

**Puzzle 3: `forEach` does not await**

```js
[1, 2, 3].forEach(async (n) => { await null; console.log(n); });
console.log('done');
```
**Output:** `done, 1, 2, 3`. Fix: `for (const n of arr) await ...` (sequential) or `await Promise.all(arr.map(async n => ...))` (parallel).

**Puzzle 4: closures and timers**

```js
for (var i = 0; i < 3; i++) setTimeout(() => console.log(i), 0);     // 3 3 3
for (let j = 0; j < 3; j++) setTimeout(() => console.log(j), 0);     // 0 1 2
```

**Puzzle 5: `then` ordering**

```js
Promise.resolve().then(() => console.log(1)).then(() => console.log(3));
Promise.resolve().then(() => console.log(2)).then(() => console.log(4));
```
**Output:** `1, 2, 3, 4` (the two chains interleave one step at a time).

**Puzzle 6: returning a promise inside `then` costs extra ticks**

```js
Promise.resolve().then(() => Promise.resolve('x')).then(v => console.log('A', v));
Promise.resolve().then(() => 1).then(() => 2).then(() => 3).then(() => console.log('B'));
// B logs before A, because adopting a returned promise takes two additional microtask turns
```

**TL;DR:**
Sync → `nextTick` → microtasks (incl. post-`await`) → timers → `setImmediate`. `forEach` ignores async callbacks. `var` in loops shares one binding.

**Key mappings:**
- `Promise executor` → runs synchronously
- `After await` → microtask
- `nextTick` → before promise microtasks
- `forEach + async` → not awaited
- `var vs let` → shared vs per-iteration binding

---

## 🔵 **Q52: 🧪 Count word frequencies in a multi-GB file using streams, and return the top N words.**

**Polished answer:**

**Constraints:** the file may not fit in memory, so process line by line. Also, a **word can be split across two chunks** if you handle raw chunks yourself, so `readline` solves that for lines.

```js
const fs = require('node:fs');
const readline = require('node:readline');

async function topWords(file, n = 10) {
  const freq = new Map();
  const rl = readline.createInterface({
    input: fs.createReadStream(file, { encoding: 'utf8', highWaterMark: 1 << 20 }), // 1 MB chunks
    crlfDelay: Infinity,
  });

  for await (const line of rl) {                    // backpressure-aware async iteration
    const words = line.toLowerCase().match(/[a-z0-9']+/g);
    if (!words) continue;
    for (const w of words) freq.set(w, (freq.get(w) ?? 0) + 1);
  }

  return [...freq.entries()]
    .sort((a, b) => b[1] - a[1] || a[0].localeCompare(b[0]))   // count desc, then alphabetical
    .slice(0, n);
}

topWords('./big.txt', 5).then(console.table);
```

**Complexity:** time O(total words), memory O(unique words), not the file size.

**If unique words are also huge:** (a) hash-partition words into K temporary files, count each partition, merge; (b) use approximate **Count-Min Sketch** plus a heap; (c) use a **min-heap of size N** instead of sorting everything:

```js
// top-N with a min-heap avoids sorting all entries: O(U log N)
```

**Manual chunk version (shows the boundary problem)**

```js
let leftover = '';
stream.on('data', chunk => {
  const text = leftover + chunk;
  const idx = text.search(/\s\S*$/);               // last whitespace boundary
  const complete = text.slice(0, idx + 1);
  leftover = text.slice(idx + 1);                  // incomplete trailing word carried over
  count(complete);
});
stream.on('end', () => count(leftover));
```

**TL;DR:**
Stream with `readline`, update a `Map` per word, then sort or heap the top N. Memory depends on unique words, not file size.

**Key mappings:**
- `readline + for await` → line streaming with backpressure
- `Map<word, count>` → frequency table
- `Leftover buffer` → handle split words
- `Min-heap size N` → efficient top-N
- `highWaterMark` → chunk size

---

## 🔵 **Q53: Offset vs cursor (keyset) pagination: which is better and how do you implement it?**

**Polished answer:**

| | **Offset / limit** | **Cursor / keyset** |
|---|---|---|
| Query | `LIMIT 20 OFFSET 10000` | `WHERE (created_at, id) < ($1, $2) ORDER BY created_at DESC, id DESC LIMIT 20` |
| Performance | Gets **slower with depth** (DB scans and discards rows) | **Constant** (uses index) |
| Consistency | Duplicates or skips if rows are inserted or deleted while paging | Stable |
| Jump to page N | ✅ | ❌ (next or previous only) |
| Best for | Small datasets, admin tables | Feeds, infinite scroll, large tables, APIs |

**🧪 Offset**

```js
app.get('/posts', async (req, res) => {
  const page = Math.max(1, Number(req.query.page) || 1);
  const limit = Math.min(100, Number(req.query.limit) || 20);     // cap the page size
  const { rows } = await pool.query('SELECT * FROM posts ORDER BY id DESC LIMIT $1 OFFSET $2', [limit, (page - 1) * limit]);
  res.json({ page, limit, data: rows });
});
```

**🧪 Cursor (keyset)**: needs a **unique, indexed, stable sort key**.

```js
app.get('/posts', async (req, res) => {
  const limit = Math.min(100, Number(req.query.limit) || 20);
  const cursor = req.query.cursor
    ? JSON.parse(Buffer.from(req.query.cursor, 'base64url').toString())   // opaque token { createdAt, id }
    : null;

  const params = [limit + 1];                                              // fetch one extra to know if there is a next page
  let where = '';
  if (cursor) { where = 'WHERE (created_at, id) < ($2, $3)'; params.push(cursor.createdAt, cursor.id); }

  const { rows } = await pool.query(
    `SELECT * FROM posts ${where} ORDER BY created_at DESC, id DESC LIMIT $1`, params);

  const hasNext = rows.length > limit;
  const data = hasNext ? rows.slice(0, limit) : rows;
  const last = data[data.length - 1];
  const nextCursor = hasNext ? Buffer.from(JSON.stringify({ createdAt: last.created_at, id: last.id })).toString('base64url') : null;

  res.json({ data, nextCursor });
});
```
Index: `CREATE INDEX ON posts (created_at DESC, id DESC);`

**TL;DR:**
Offset is simple but slow and unstable for large or changing data. Cursor pagination uses an indexed sort key, so it stays fast and consistent.

**Key mappings:**
- `OFFSET n` → scans n rows, so slow at depth
- `Keyset condition` → `(created_at, id) < (...)`
- `limit + 1` → cheap "has next page" check
- `Opaque cursor` → base64 token, client does not parse
- `Composite index` → matches the sort order

---

## 🔵 **Q54: How do you validate and sanitise input in Node.js (Joi, Zod, express-validator, JSON Schema)?**

**Polished answer:**

**Rule:** never trust any external input (body, query, params, headers, cookies, files, env). Validate **shape, type, range, format** at the edge; **sanitise** where output goes to HTML/SQL/shell; use **allow-lists** over deny-lists.

**🧪 Reusable Zod validation middleware**

```js
const { z } = require('zod');

const validate = (schemas) => (req, res, next) => {
  const errors = [];
  for (const part of ['params', 'query', 'body']) {
    if (!schemas[part]) continue;
    const r = schemas[part].safeParse(req[part]);
    if (!r.success) errors.push(...r.error.issues.map(i => ({ in: part, path: i.path.join('.'), message: i.message })));
    else req[part] = r.data;                         // use the parsed (coerced and stripped) data
  }
  return errors.length ? res.status(422).json({ error: 'ValidationError', details: errors }) : next();
};

const createUser = {
  body: z.object({
    email: z.string().trim().toLowerCase().email(),
    password: z.string().min(8).max(72),
    age: z.coerce.number().int().min(18).optional(),
    role: z.enum(['user', 'editor']).default('user'),    // never allow 'admin' from the client
  }).strict(),                                           // reject unknown fields (mass assignment protection)
};
const listUsers = { query: z.object({ page: z.coerce.number().int().min(1).default(1), limit: z.coerce.number().int().max(100).default(20) }) };

app.post('/users', validate(createUser), handler);
app.get('/users', validate(listUsers), handler);
```

**Joi equivalent:** `Joi.object({ email: Joi.string().email().required() })`, with `schema.validate(data, { abortEarly: false, stripUnknown: true })`.

**Sanitisation**
- HTML: `sanitize-html` / `DOMPurify` (server-side with jsdom).
- NoSQL: `express-mongo-sanitize`, or enforce string types.
- SQL: **parameterised queries** (not string cleaning).
- Files: validate MIME and magic bytes (Q28).

**Fastify:** JSON Schema validation built in (Ajv), fastest option.

**TL;DR:**
Validate at the boundary with a schema library (Zod or Joi), reject unknown fields, coerce types, return `400/422` with details, and sanitise per sink (HTML, SQL, shell).

**Key mappings:**
- `safeParse` → returns a result instead of throwing
- `.strict() / stripUnknown` → block extra fields
- `z.coerce` → convert query strings to numbers
- `422` → semantic validation error
- `Mass assignment` → client sets fields it should not

---

## 🔵 **Q55: What are the key Mongoose/MongoDB concepts (schemas, validation, indexes, `populate`, `lean`, aggregation, transactions)?**

**Polished answer:**

**🧪 Schema, model, validation, hooks**

```js
const mongoose = require('mongoose');
const { Schema } = mongoose;

const userSchema = new Schema({
  email: { type: String, required: true, unique: true, lowercase: true, trim: true, match: /^\S+@\S+\.\S+$/ },
  passwordHash: { type: String, required: true, select: false },       // excluded from queries by default
  role: { type: String, enum: ['user', 'admin'], default: 'user' },
}, { timestamps: true });

userSchema.index({ createdAt: -1 });                                    // add indexes for query patterns
userSchema.pre('save', async function () { if (this.isModified('passwordHash')) { /* hash */ } });
const User = mongoose.model('User', userSchema);

const postSchema = new Schema({
  author: { type: Schema.Types.ObjectId, ref: 'User', index: true },
  title: String,
  tags: [String],
});
const Post = mongoose.model('Post', postSchema);
```

**Querying**

```js
// populate = application-level join; lean = plain JS objects (skips hydration, much faster for read-only)
const posts = await Post.find({ tags: 'node' })
  .select('title author')
  .populate('author', 'email')
  .sort('-createdAt')
  .limit(20)
  .lean();

// aggregation pipeline
const stats = await Post.aggregate([
  { $match: { tags: 'node' } },
  { $group: { _id: '$author', count: { $sum: 1 } } },
  { $sort: { count: -1 } },
  { $limit: 5 },
]);
```

**Transactions** (need a replica set)

```js
const session = await mongoose.startSession();
await session.withTransaction(async () => {
  await Account.updateOne({ _id: a }, { $inc: { bal: -50 } }, { session });
  await Account.updateOne({ _id: b }, { $inc: { bal: 50 } }, { session });
});
session.endSession();
```

**Design: embed vs reference**
- **Embed** data that is read together and bounded (address inside user).
- **Reference** when data is large, unbounded or shared (comments, orders), because of the 16 MB document limit.

**Performance:** index query fields (use `explain()`), use compound indexes (ESR rule: Equality, Sort, Range), project only needed fields, avoid unbounded arrays, and use `lean()`.

**TL;DR:**
Define schemas with validation and indexes, use `populate` for references, `lean()` for fast reads, aggregation for analytics, and sessions for transactions. Choose embedding or referencing by access pattern.

**Key mappings:**
- `populate` → join-like reference loading
- `lean()` → plain objects, faster
- `index / explain()` → performance tuning
- `$match / $group` → aggregation stages
- `Embed vs reference` → data modelling choice

---

## 🔵 **Q56: What is the N+1 query problem? How do you use ORMs (Prisma, Sequelize), migrations, and DataLoader to avoid it?**

**Polished answer:**

**N+1 problem:** 1 query to fetch N parents, then **N more queries** (one per parent) to fetch children. 100 posts means 101 queries.

```js
// ❌ N+1
const posts = await db.post.findMany();
for (const p of posts) p.author = await db.user.findUnique({ where: { id: p.authorId } });
```

**Fixes**

```js
// ✅ 1) Eager loading / join (Prisma include, Sequelize include, Mongoose populate)
const posts = await prisma.post.findMany({ include: { author: { select: { id: true, name: true } } } });

// ✅ 2) Batch with IN (2 queries total)
const ids = [...new Set(posts.map(p => p.authorId))];
const authors = await prisma.user.findMany({ where: { id: { in: ids } } });
const byId = new Map(authors.map(a => [a.id, a]));
posts.forEach(p => (p.author = byId.get(p.authorId)));

// ✅ 3) DataLoader: automatically batches and caches per request (great for GraphQL)
const DataLoader = require('dataloader');
const userLoader = new DataLoader(async (ids) => {
  const users = await prisma.user.findMany({ where: { id: { in: [...ids] } } });
  const map = new Map(users.map(u => [u.id, u]));
  return ids.map(id => map.get(id) ?? null);          // results MUST be in the same order as ids
});
const author = await userLoader.load(post.authorId);  // many .load calls in one tick become one query
```

**ORM overview**
- **Prisma:** schema file, generated type-safe client, migrations (`prisma migrate dev`), great DX.
- **Sequelize / TypeORM:** classic ORMs (decorators and models). **Drizzle / Kysely / Knex:** lighter, SQL-close.

**Migrations:** version-controlled schema changes (`up` and `down`), run in CI/CD before deploying. Make them **backwards compatible** (expand, migrate, contract) for zero-downtime deploys.

**Other DB performance habits:** indexes on foreign keys and filter columns, `EXPLAIN ANALYZE`, select only needed columns, paginate, batch inserts (`createMany`), and avoid ORM abstractions for complex reporting queries (use raw SQL).

**TL;DR:**
N+1 = one query per row. Fix with joins (`include`), `IN` batching or DataLoader. Use migrations for schema changes and always check the query count.

**Key mappings:**
- `include / populate` → eager loading
- `WHERE id IN (...)` → batching
- `DataLoader` → per-request batch and cache
- `Migration up/down` → versioned schema
- `EXPLAIN ANALYZE` → query plan inspection

---

## 🔵 **Q57: How do you scale a Node.js application horizontally (load balancing, stateless design, sticky sessions, autoscaling)?**

**Polished answer:**

**Vertical scaling:** bigger machine (limited). **Horizontal scaling:** more instances behind a **load balancer** (Nginx, HAProxy, AWS ALB, Kubernetes Service).

```
Clients ─► Load Balancer ─► Node instance 1 ─┐
                          ├► Node instance 2 ─┼─► Redis (sessions, cache, pub/sub) ─► DB (primary + replicas)
                          └► Node instance 3 ─┘
```

**Requirements**
1. **Stateless services:** no user state in process memory. Store sessions in Redis, uploads in S3, and use JWT.
2. **Shared services:** DB, cache and queue are external.
3. **Idempotent and concurrency-safe** operations (instances may process the same message).
4. **Health checks** so the LB removes unhealthy nodes (Q23).
5. **Graceful shutdown** for rolling deploys.

**Load balancing algorithms:** round-robin, least connections, IP hash, weighted.

**Sticky sessions (session affinity):** needed for stateful protocols such as Socket.IO long-polling. Avoid for plain HTTP APIs because it creates uneven load.

**Scaling inside one machine:** cluster or PM2 (Q11), or one container per core.

**Autoscaling:** Kubernetes **HPA** on CPU, memory or custom metrics (RPS, queue length). For Node, also watch **event loop lag**.

**Bottleneck order to think about:** the DB is usually first, so use caching, read replicas, connection poolers (PgBouncer), sharding, and queues to absorb spikes. Remember that **N instances x pool size** must stay below the DB connection limit.

**Global scale:** CDN for static content, multi-region, edge caching, and rate limiting at the edge.

**TL;DR:**
Make instances stateless, put shared state in Redis, DB and S3, add a load balancer with health checks, autoscale on real metrics, and watch the database as the usual bottleneck.

**Key mappings:**
- `Stateless` → any instance can serve any request
- `Sticky sessions` → needed for WebSocket fallbacks
- `HPA` → Kubernetes autoscaler
- `Read replica / PgBouncer` → DB scaling aids
- `N x pool size` → connection budget

---

## 🔵 **Q58: What are best practices for Dockerising a Node.js application?**

**Polished answer:**

**🧪 Production-grade multi-stage Dockerfile**

```dockerfile
# ---- build stage ----
FROM node:lts-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci                         # includes devDependencies for build
COPY . .
RUN npm run build && npm prune --omit=dev

# ---- runtime stage ----
FROM node:lts-alpine AS runtime
ENV NODE_ENV=production
WORKDIR /app
COPY --from=build --chown=node:node /app/node_modules ./node_modules
COPY --from=build --chown=node:node /app/dist ./dist
COPY --from=build --chown=node:node /app/package.json ./
USER node                          # do not run as root
EXPOSE 3000
HEALTHCHECK --interval=30s CMD wget -qO- http://localhost:3000/healthz || exit 1
CMD ["node", "dist/server.js"]     # NOT "npm start": npm does not forward SIGTERM to Node
```

**`.dockerignore`:** `node_modules`, `.git`, `.env`, `Dockerfile`, `*.log`, `coverage`.

**✅ Best practices**
1. **Multi-stage builds** → small images (no dev tools or source).
2. **Copy `package*.json` first**, then install, then copy source (layer caching).
3. `npm ci --omit=dev` for deterministic and lean installs.
4. **Pin the base image** (tag or digest), use `-alpine` or `-slim` (note: Alpine uses musl, so a few native modules need `-slim`).
5. **Non-root user**, read-only filesystem where possible, no secrets in the image (use env or secret mounts).
6. **PID 1 and signals:** run `node` directly, handle `SIGTERM` (Q23), or use `--init` or `tini`.
7. One process per container. Scale with replicas instead of PM2 inside.
8. Set memory-aware options: `--max-old-space-size` below the container limit.
9. Scan images (`trivy`, `docker scout`).
10. Use logs to stdout and health checks.

**TL;DR:**
Multi-stage build, cached `npm ci`, non-root user, run `node` directly as PID 1 with graceful shutdown, and keep secrets out of the image.

**Key mappings:**
- `Multi-stage` → build tools do not ship to production
- `.dockerignore` → smaller context, no secrets
- `USER node` → least privilege
- `CMD ["node", ...]` → proper signal handling
- `HEALTHCHECK` → container liveness

---

## 🔵 **Q59: How would you set up CI/CD and zero-downtime deployment for a Node.js service?**

**Polished answer:**

**CI pipeline stages:** install (`npm ci`, cached) → lint (ESLint) and format → type-check → unit tests → integration tests (service containers) → security (`npm audit`, SAST, image scan) → build Docker image → push to registry.

**🧪 GitHub Actions**

```yaml
name: ci
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env: { POSTGRES_PASSWORD: test }
        ports: ['5432:5432']
        options: >-
          --health-cmd pg_isready --health-interval 5s --health-retries 10
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 'lts/*', cache: npm }
      - run: npm ci
      - run: npm run lint && npm run typecheck
      - run: npm test -- --coverage
        env: { DATABASE_URL: postgres://postgres:test@localhost:5432/postgres }
      - run: npm audit --audit-level=high
```

**CD strategies for zero downtime**
- **Rolling update:** replace instances gradually (Kubernetes default). Needs **readiness probes** and **graceful shutdown**.
- **Blue/green:** run the new version alongside, then switch traffic (instant rollback).
- **Canary:** send 1-5% of traffic to the new version, watch metrics, then ramp up.
- **PM2 `reload`** for VM-based setups (restarts workers one at a time).

**Database changes:** use **expand / contract migrations** (add the column, deploy code that writes both, backfill, switch reads, drop the old column later) so old and new code run against the same schema.

**Safety nets:** feature flags, automatic rollback on failing health checks or error-rate alerts, versioned image tags (git SHA), immutable builds, secrets from a manager, and a smoke-test stage after deploy.

**TL;DR:**
Automate lint, test, scan and build on every push. Deploy with rolling, blue/green or canary releases using readiness probes, graceful shutdown and backward-compatible migrations.

**Key mappings:**
- `npm ci + cache` → fast, reproducible CI
- `Readiness probe` → traffic only when ready
- `Blue/green` → switch and instant rollback
- `Canary` → gradual exposure
- `Expand/contract` → safe schema evolution

---

## 🔵 **Q60: How do you add observability to Node.js (structured logging, metrics, distributed tracing, alerting)?**

**Polished answer:**

**Three pillars**

1. **Logs:** structured JSON with level, timestamp, `requestId`, `userId`, service name (pino, winston). Redact secrets. Ship to ELK / Loki / CloudWatch.
2. **Metrics:** numeric time series: request rate, error rate, latency histograms (RED method), saturation (CPU, heap, **event loop lag**, DB pool usage). Expose in **Prometheus** format via `prom-client`.
3. **Traces:** follow one request across services (spans). **OpenTelemetry** is the standard, and context propagates via the `traceparent` header.

**🧪 Pino with request logging and redaction**

```js
const pino = require('pino');
const pinoHttp = require('pino-http');
const logger = pino({ redact: ['req.headers.authorization', 'req.headers.cookie', '*.password'] });
app.use(pinoHttp({ logger, genReqId: req => req.headers['x-request-id'] || crypto.randomUUID() }));
```

**🧪 Prometheus metrics**

```js
const client = require('prom-client');
client.collectDefaultMetrics();                          // heap, GC, event loop lag, CPU
const httpDuration = new client.Histogram({
  name: 'http_request_duration_seconds', help: 'HTTP latency',
  labelNames: ['method', 'route', 'status'], buckets: [0.01, 0.05, 0.1, 0.3, 1, 3],
});
app.use((req, res, next) => {
  const end = httpDuration.startTimer();
  res.on('finish', () => end({ method: req.method, route: req.route?.path ?? 'unknown', status: res.statusCode }));
  next();
});
app.get('/metrics', async (req, res) => { res.set('Content-Type', client.register.contentType); res.end(await client.register.metrics()); });
```
(Use the **route pattern** and not the raw URL as a label to avoid **high-cardinality** explosions.)

**🧪 OpenTelemetry auto-instrumentation** (load before the app: `node --require ./tracing.js app.js`)

```js
const { NodeSDK } = require('@opentelemetry/sdk-node');
const { getNodeAutoInstrumentations } = require('@opentelemetry/auto-instrumentations-node');
new NodeSDK({ instrumentations: [getNodeAutoInstrumentations()] }).start();
```

**Alerting:** on symptoms (error rate, p99 latency, saturation) with SLOs, not on every CPU blip. Add dashboards (Grafana), error tracking (Sentry), and an on-call runbook.

**TL;DR:**
Structured logs with correlation IDs, Prometheus metrics (including event loop lag), OpenTelemetry traces, and symptom-based alerts.

**Key mappings:**
- `pino` → fast JSON logger
- `prom-client` → Prometheus metrics
- `OpenTelemetry` → vendor-neutral tracing
- `RED` → Rate, Errors, Duration
- `High cardinality` → too many label values, which is dangerous

---

## 🔵 **Q61: What is idempotency in APIs and how do you implement an `Idempotency-Key` for POST requests (payments)?**

**Polished answer:**

**Problem:** network timeouts and client retries can cause the **same POST** to run twice (double charge). **Idempotency** makes repeated identical requests produce **one** effect.

**Design**
1. The client sends `Idempotency-Key: <uuid>` (one per logical operation).
2. The server stores `key → { requestHash, status, response }`.
3. First request: **atomically claim** the key, process, and save the response.
4. Repeat with the same key: return the **saved response** without re-executing. If the key is reused with a **different payload**, return `422`/`409`. If the first request is still in progress, return `409` (or wait).

```js
const crypto = require('node:crypto');

function idempotent(redis, ttlSec = 24 * 3600) {
  return async (req, res, next) => {
    const key = req.get('Idempotency-Key');
    if (!key) return res.status(400).json({ error: 'Idempotency-Key header required' });

    const redisKey = `idem:${req.user.sub}:${key}`;                       // scope per user
    const hash = crypto.createHash('sha256').update(JSON.stringify(req.body)).digest('hex');

    // atomic claim: only the first request wins
    const claimed = await redis.set(redisKey, JSON.stringify({ state: 'processing', hash }), 'EX', ttlSec, 'NX');
    if (!claimed) {
      const saved = JSON.parse(await redis.get(redisKey));
      if (saved.hash !== hash) return res.status(422).json({ error: 'Key reused with different payload' });
      if (saved.state === 'processing') return res.status(409).json({ error: 'Request in progress' });
      return res.status(saved.status).set('Idempotent-Replay', 'true').json(saved.body);
    }

    // capture the response to store it
    const origJson = res.json.bind(res);
    res.json = async (body) => {
      await redis.set(redisKey, JSON.stringify({ state: 'done', hash, status: res.statusCode, body }), 'EX', ttlSec);
      return origJson(body);
    };
    next();
  };
}
app.post('/payments', authenticate, idempotent(redis), createPaymentHandler);
```

**Additional layers:** database **unique constraint** on the business key (e.g. `order_id`) as the final guarantee, idempotent consumers for queues (dedupe by message ID), and PUT and DELETE are naturally idempotent.

**TL;DR:**
Require an `Idempotency-Key`, atomically claim it (`SET NX`), store the response, and replay it for duplicates. Back it with unique DB constraints.

**Key mappings:**
- `Idempotency-Key` → client-generated unique ID
- `SET ... NX EX` → atomic claim with expiry
- `Replay` → same response for the same key
- `422/409` → payload mismatch / in progress
- `Unique constraint` → last line of defence

---

## 🔵 **Q62: How do you build a GraphQL API in Node.js? Explain schema, resolvers, N+1, and GraphQL vs REST.**

**Polished answer:**

**GraphQL:** a query language and runtime where the **client specifies exactly the fields** it needs from a **single endpoint** with a **strongly typed schema**.

**🧪 Apollo Server**

```js
const { ApolloServer } = require('@apollo/server');
const { startStandaloneServer } = require('@apollo/server/standalone');

const typeDefs = `#graphql
  type User { id: ID!  name: String!  posts: [Post!]! }
  type Post { id: ID!  title: String!  author: User! }
  type Query { user(id: ID!): User  posts(limit: Int = 10): [Post!]! }
  type Mutation { createPost(title: String!, authorId: ID!): Post! }
`;

const resolvers = {
  Query: {
    user: (_, { id }, { db }) => db.users.byId(id),
    posts: (_, { limit }, { db }) => db.posts.latest(limit),
  },
  Mutation: {
    createPost: (_, args, { db, user }) => {
      if (!user) throw new Error('Unauthenticated');
      return db.posts.create(args);
    },
  },
  Post: { author: (post, _, { loaders }) => loaders.user.load(post.authorId) },   // DataLoader solves N+1
  User: { posts: (user, _, { db }) => db.posts.byAuthor(user.id) },
};

const server = new ApolloServer({ typeDefs, resolvers });
startStandaloneServer(server, { context: async ({ req }) => ({ db, user: await authFromHeader(req), loaders: makeLoaders() }) });
```

**Query example**

```graphql
query { posts(limit: 5) { title author { name } } }
```

**Operations:** Query (read), Mutation (write), Subscription (real-time over WebSocket).

**Comparison**

| REST | GraphQL |
|---|---|
| Many endpoints, fixed responses | One endpoint, client-shaped responses |
| Over- and under-fetching | Fetch exactly what is needed |
| HTTP caching is easy | Caching is harder (persisted queries, CDN tricks) |
| Simple, ubiquitous | Flexible but needs care |

**Production concerns:** N+1 (DataLoader), **query depth and complexity limits** (prevent abuse), pagination (Relay cursor connections), auth per field or resolver, disable introspection in production if needed, error handling, and persisted queries.

**TL;DR:**
GraphQL gives typed, client-driven queries on one endpoint. Resolvers fetch data, DataLoader fixes N+1, and depth or complexity limits protect the server.

**Key mappings:**
- `typeDefs` → schema
- `resolvers` → field fetching logic
- `context` → per-request shared data
- `DataLoader` → batching
- `Depth/complexity limit` → abuse protection

---

## 🔵 **Q63: What is gRPC and when would you choose it over REST in a Node.js microservice architecture?**

**Polished answer:**

**gRPC** = RPC framework on **HTTP/2** with **Protocol Buffers** (binary, schema-first). Supports unary, **server streaming**, **client streaming** and **bidirectional streaming**.

**🧪 `greeter.proto`**

```proto
syntax = "proto3";
package greeter;

service Greeter {
  rpc SayHello (HelloRequest) returns (HelloReply);
  rpc Countdown (CountRequest) returns (stream CountReply);   // server streaming
}
message HelloRequest { string name = 1; }
message HelloReply   { string message = 1; }
message CountRequest { int32 from = 1; }
message CountReply   { int32 value = 1; }
```

**Server and client (`@grpc/grpc-js`, `@grpc/proto-loader`)**

```js
const grpc = require('@grpc/grpc-js');
const loader = require('@grpc/proto-loader');
const pkg = grpc.loadPackageDefinition(loader.loadSync('greeter.proto')).greeter;

// server
const server = new grpc.Server();
server.addService(pkg.Greeter.service, {
  SayHello: (call, cb) => cb(null, { message: `Hello ${call.request.name}` }),
  Countdown: (call) => {
    let n = call.request.from;
    const t = setInterval(() => {
      call.write({ value: n-- });
      if (n < 0) { clearInterval(t); call.end(); }
    }, 500);
  },
});
server.bindAsync('0.0.0.0:50051', grpc.ServerCredentials.createInsecure(), () => {});

// client
const client = new pkg.Greeter('localhost:50051', grpc.credentials.createInsecure());
client.SayHello({ name: 'Ada' }, (err, reply) => console.log(reply.message));
```

| | **gRPC** | **REST/JSON** |
|---|---|---|
| Payload | Binary, compact, fast | Text JSON |
| Contract | `.proto` with codegen | OpenAPI (optional) |
| Streaming | Native | Awkward (SSE/WebSocket) |
| Browser support | Needs gRPC-Web | Native |
| Debuggability | Harder (binary) | Easy (curl) |

**Choose gRPC** for internal service-to-service calls, low latency, strict contracts, polyglot teams and streaming. **Choose REST** for public APIs, browsers and simplicity.

**Always:** set **deadlines** (timeouts), use TLS or mTLS, and implement retries on idempotent calls only.

**TL;DR:**
gRPC = HTTP/2 plus Protobuf with typed contracts and streaming. Great for internal microservices. REST remains better for public and browser-facing APIs.

**Key mappings:**
- `.proto` → contract definition
- `Unary / streaming` → four call types
- `HTTP/2 + Protobuf` → performance
- `Deadline` → gRPC timeout
- `gRPC-Web` → browser support layer

---

## 🔵 **Q64: What is event-driven architecture, and how do you use Redis Pub/Sub vs Redis Streams vs Kafka in Node.js?**

**Polished answer:**

**Event-driven architecture:** services communicate by **publishing events** ("OrderPlaced") and other services **react**. Benefits: loose coupling, scalability, resilience, easy extension. Costs: eventual consistency, harder debugging and tracing, ordering and duplicates to handle.

**🧪 Redis Pub/Sub (fire-and-forget)**

```js
const Redis = require('ioredis');
const pub = new Redis(), sub = new Redis();      // a subscriber connection cannot run other commands

sub.subscribe('orders');
sub.on('message', (channel, msg) => console.log(channel, JSON.parse(msg)));
await pub.publish('orders', JSON.stringify({ type: 'OrderPlaced', id: 42 }));
```
⚠️ If no subscriber is listening at that moment, the message is **lost** (no persistence, no ack).

**🧪 Redis Streams (durable, consumer groups)**

```js
await redis.xadd('orders', '*', 'data', JSON.stringify({ id: 42 }));
await redis.xgroup('CREATE', 'orders', 'billing', '$', 'MKSTREAM').catch(() => {});
const res = await redis.xreadgroup('GROUP', 'billing', 'worker-1', 'COUNT', 10, 'BLOCK', 5000, 'STREAMS', 'orders', '>');
// process each entry, then: await redis.xack('orders', 'billing', id);
```

| | Redis Pub/Sub | Redis Streams | Kafka |
|---|---|---|---|
| Durability | None | Persisted | Persisted, replicated, replayable |
| Consumer groups | No | Yes | Yes (partitions) |
| Throughput | Moderate | High | Very high |
| Best for | Cache invalidation, WebSocket fan-out, notifications | Lightweight durable queues | Event backbone, analytics, event sourcing |

**Design rules:** events are **immutable facts** (past tense), include `eventId`, `type`, `version`, `timestamp`; consumers must be **idempotent**; use a **DLQ**; version schemas; use the **outbox pattern** for reliable publish (Q93).

**TL;DR:**
Publish immutable events and let services react. Use Pub/Sub for ephemeral fan-out, Streams for durable lightweight queues, and Kafka for large-scale replayable event logs.

**Key mappings:**
- `PUBLISH / SUBSCRIBE` → ephemeral messaging
- `XADD / XREADGROUP / XACK` → Redis Streams
- `Consumer group` → competing consumers
- `Idempotent consumer` → safe duplicates
- `Event vs command` → fact vs request

---

## 🔵 **Q65: Explain HTTP keep-alive, agents, connection pooling, HTTP/2, and server timeouts in Node.js.**

**Polished answer:**

**Keep-alive:** reuse a TCP (and TLS) connection for many requests, avoiding repeated handshakes.

**Outbound (client) side:** `http.Agent` manages sockets.

```js
const http = require('node:http');
const https = require('node:https');
const agent = new https.Agent({ keepAlive: true, maxSockets: 50, maxFreeSockets: 10, timeout: 60_000 });
https.get('https://api.example.com', { agent }, res => { /* ... */ });
```
- Recent Node versions use keep-alive on the global agent by default. Older ones do not, so check and set it explicitly.
- Libraries: **undici** (powers Node's built-in `fetch`, with pooling and pipelining), **axios** with a custom agent, `got`.
- Always set **timeouts**: `AbortSignal.timeout(ms)` for fetch, `timeout` for sockets.

**Inbound (server) timeouts**

```js
const server = http.createServer(app);
server.keepAliveTimeout = 65_000;   // > load balancer idle timeout (AWS ALB default is 60 s), else you get random 502s
server.headersTimeout   = 66_000;   // must be > keepAliveTimeout
server.requestTimeout   = 30_000;   // max time to receive the full request (slowloris defence)
server.setTimeout(0);               // per-socket inactivity timeout (0 = disabled)
```

**Classic production bug:** Node closes an idle keep-alive connection (default 5 s) just as the load balancer reuses it, giving intermittent `502/ECONNRESET`. Fix by making Node's `keepAliveTimeout` **longer** than the LB's idle timeout.

**HTTP/2:** multiplexing many streams on one connection, header compression, server push (deprecated). Node has `http2` module (`http2.createSecureServer`). In practice, terminate HTTP/2 at **Nginx or the load balancer**, and speak HTTP/1.1 to Node.

**Limits:** `server.maxConnections`, `server.maxHeadersCount`, `--max-http-header-size`.

**TL;DR:**
Use keep-alive agents for outbound calls, set explicit timeouts, and make the server's `keepAliveTimeout` exceed the load balancer's idle timeout to avoid random 502s.

**Key mappings:**
- `http.Agent({ keepAlive })` → socket reuse
- `keepAliveTimeout` → idle socket lifetime
- `headersTimeout / requestTimeout` → slow-client protection
- `undici` → modern HTTP client under `fetch`
- `HTTP/2` → multiplexing, usually terminated at the proxy

---

## 🔵 **Q66: What modern built-in features does recent Node.js offer (fetch, test runner, `--watch`, `--env-file`, `node:` prefix, permissions, etc.)?**

**Polished answer:**

Newer Node versions reduce the need for third-party packages. Always confirm availability against your target LTS version in the official docs.

**🧪 Examples**

```js
// 1) Global fetch (undici based)
const res = await fetch('https://api.github.com/users/octocat', { signal: AbortSignal.timeout(5000) });
const user = await res.json();

// 2) Built-in test runner
// math.test.js  →  run with: node --test
const test = require('node:test');
const assert = require('node:assert/strict');
test('adds', () => assert.equal(1 + 1, 2));
test('async', async () => assert.deepEqual(await Promise.resolve({ a: 1 }), { a: 1 }));

// 3) CLI args parser
const { parseArgs } = require('node:util');
const { values } = parseArgs({ options: { port: { type: 'string', short: 'p' }, verbose: { type: 'boolean' } } });

// 4) structuredClone (deep copy)
const copy = structuredClone({ a: new Date(), b: new Map([[1, 2]]) });

// 5) Timers as promises
const { setTimeout: sleep } = require('node:timers/promises');
await sleep(500);

// 6) Streams to promises
const { pipeline } = require('node:stream/promises');
```

**CLI flags:** `node --watch app.js` (auto-restart, replaces nodemon in many cases), `node --env-file=.env app.js`, `node --test --experimental-test-coverage`, `--inspect`, `--enable-source-maps`.

**Other capabilities to know:** the `node:` import prefix (`import fs from 'node:fs'`, which makes it explicit that it is a core module), `AbortSignal.any/timeout`, `Array.prototype.at / toSorted / findLast`, `Object.groupBy` (in newer versions), single-executable applications (SEA), an experimental **permission model** (`--permission`, restrict fs and network access), a built-in WebSocket client in recent versions, and experimental SQLite and TypeScript type-stripping support in the newest releases.

> 💡 Interview tip: mention these to show you stay current, and acknowledge versions: *"depending on the Node version, I'd verify availability."*

**TL;DR:**
Modern Node ships fetch, a test runner, watch mode, env-file loading, `parseArgs`, `structuredClone`, and timer promises, which often removes the need for extra dependencies.

**Key mappings:**
- `fetch` → built-in HTTP client
- `node --test` → built-in test runner
- `--watch / --env-file` → dev conveniences
- `node:` prefix → explicit core module
- `util.parseArgs` → argument parsing

---

## 🔵 **Q67: How do Node.js releases and LTS work, and how do you plan upgrades?**

**Polished answer:**

**Release model**
- A new **major** version is released about **twice a year** (April and October).
- **Even-numbered** majors become **LTS** (Long-Term Support) in October: *Current → Active LTS → Maintenance → End-of-Life* (roughly 30 months of support in total).
- **Odd-numbered** majors are short-lived "Current" releases (not for production).
- Check the official release schedule at nodejs.org for exact dates and which version is the current LTS.

**Production rule:** run an **Active or Maintenance LTS**. Plan the upgrade **before** EOL, because after EOL you receive **no security patches**.

**Upgrade plan**
1. Read release notes and the breaking-changes list.
2. Update `engines` in `package.json`; add `.nvmrc` or `.node-version`.
3. Run the CI matrix on the old and new versions.
4. Update dependencies (native addons often need a rebuild: `npm rebuild`).
5. Fix deprecations (look for warnings with `node --trace-deprecation`).
6. Canary or staged rollout, and monitor performance and memory.
7. Update Docker base images.

**Tools:** `nvm`, `fnm`, `volta`, `n` (version managers), `engines` and `engine-strict`, **Renovate / Dependabot**.

**Semver note:** Node itself keeps backward compatibility inside a major line, but native modules (N-API vs older NAN) can break across majors. N-API addons are ABI-stable.

**TL;DR:**
Use even-numbered LTS lines in production, upgrade before EOL, test via a CI version matrix, pin versions with `.nvmrc`, and roll out gradually.

**Key mappings:**
- `LTS` → Long-Term Support (even majors)
- `EOL` → no more security fixes
- `nvm / fnm / volta` → version managers
- `engines` → declare supported Node versions
- `N-API` → ABI-stable native addons

---

## 🔵 **Q68: 🧪 How do you build a command-line tool in Node.js (`process.argv`, `readline`, shebang, npm `bin`)?**

**Polished answer:**

**🧪 `cli.js`**

```js
#!/usr/bin/env node
// ^ shebang: lets the OS run it with node (chmod +x cli.js)
const { parseArgs } = require('node:util');
const readline = require('node:readline/promises');
const fs = require('node:fs/promises');

const { values, positionals } = parseArgs({
  allowPositionals: true,
  options: {
    help: { type: 'boolean', short: 'h' },
    output: { type: 'string', short: 'o', default: 'out.txt' },
    upper: { type: 'boolean' },
  },
});

if (values.help || positionals.length === 0) {
  console.log('Usage: mytool [--upper] [-o file] <input-file>');
  process.exit(values.help ? 0 : 1);
}

async function main() {
  const [input] = positionals;
  let text;
  try { text = await fs.readFile(input, 'utf8'); }
  catch (e) { console.error(`Cannot read ${input}: ${e.message}`); process.exitCode = 1; return; }

  if (values.upper) text = text.toUpperCase();

  // interactive confirmation
  const rl = readline.createInterface({ input: process.stdin, output: process.stdout });
  const answer = await rl.question(`Write ${text.length} chars to ${values.output}? (y/N) `);
  rl.close();
  if (answer.trim().toLowerCase() !== 'y') return console.log('Aborted.');

  await fs.writeFile(values.output, text);
  console.log('Done.');
}
main();
```

**Publish as an installable command** (`package.json`)

```json
{ "name": "mytool", "version": "1.0.0", "bin": { "mytool": "./cli.js" } }
```
Test locally with `npm link`. Users then run `npx mytool` or install globally.

**Reading piped stdin:** `echo hi | mytool` → `for await (const chunk of process.stdin) ...`.

**Quality touches:** exit codes (`0` success, non-zero failure), write errors to **stderr**, colour output only when `process.stdout.isTTY`, handle `SIGINT`, and use libraries such as **commander**, **yargs**, **inquirer / prompts**, **chalk** for bigger tools.

**TL;DR:**
Use a shebang plus a `bin` entry in `package.json`, parse args with `util.parseArgs` or commander, read input with `readline`, and use proper exit codes and stderr.

**Key mappings:**
- `#!/usr/bin/env node` → shebang
- `bin` field → command name mapping
- `process.argv` → raw arguments
- `readline` → interactive input
- `npm link` → local testing of a CLI

---

## 🔵 **Q69: Buffer deep dive: `alloc` vs `allocUnsafe`, encodings, `subarray` memory sharing, reading binary data.**

**Polished answer:**

```js
const a = Buffer.alloc(10);              // zero-filled (safe)
const b = Buffer.allocUnsafe(10);        // NOT zeroed, may contain OLD MEMORY (fast, but can leak data!)
const c = Buffer.from('héllo', 'utf8');
const d = Buffer.from([0x68, 0x69]);
const e = Buffer.concat([c, d]);
```

**Why `allocUnsafe` is dangerous:** it can expose leftover memory (possible secrets) if you do not fully overwrite it before sending. Use `alloc` unless you will immediately fill the whole buffer. `Buffer.allocUnsafe` (small sizes) uses a shared **8 KB pool**.

**Encodings:** `utf8` (default), `hex`, `base64`, `base64url`, `latin1`/`binary`, `ascii`, `utf16le`.

```js
Buffer.from('Hello').toString('base64');        // 'SGVsbG8='
Buffer.from('SGVsbG8=', 'base64').toString();   // 'Hello'
Buffer.byteLength('héllo');                     // 6 (bytes), not 5 (characters)
```

**Sharing memory:** `buf.subarray()` (and the deprecated `slice`) returns a **view on the same memory**, so mutating the slice mutates the original. Use `Buffer.from(buf)` to copy.

```js
const orig = Buffer.from('abcdef');
const view = orig.subarray(0, 3);
view[0] = 0x5a;                          // 'Z'
console.log(orig.toString());            // 'Zbcdef'
```

**Binary protocols (endianness)**

```js
const buf = Buffer.alloc(8);
buf.writeUInt32BE(0xdeadbeef, 0);        // big-endian (network order)
buf.writeUInt16LE(500, 4);
buf.readUInt32BE(0).toString(16);        // 'deadbeef'
```

**Other useful bits:** `buf.equals(other)`, `Buffer.compare`, `buf.indexOf`, `buf.fill`, `Buffer.isBuffer`, `buf.toJSON()`, `buf` is a **`Uint8Array`** subclass, `TextDecoder` for streaming UTF-8 decoding (handles multi-byte characters split across chunks, which `chunk.toString()` per chunk does **not**).

```js
// ⚠️ a multi-byte character split across two chunks gets corrupted if you decode each chunk separately
const { StringDecoder } = require('node:string_decoder');
const dec = new StringDecoder('utf8');
stream.on('data', chunk => process.stdout.write(dec.write(chunk)));
```

**TL;DR:**
Prefer `Buffer.alloc`. Know that `subarray` shares memory, that byte length differs from character length, and use `StringDecoder` for chunked UTF-8.

**Key mappings:**
- `alloc` → zero-filled safe buffer
- `allocUnsafe` → fast, may leak old memory
- `subarray` → shared memory view
- `readUInt32BE` → big-endian read
- `StringDecoder` → safe chunked text decoding

---

## 🔵 **Q70: What are the most useful utility modules (`path`, `os`, `url`, `util`, `readline`, `zlib`) and what are the common gotchas?**

**Polished answer:**

**`path`**

```js
const path = require('node:path');
path.join('/a', 'b', '../c');          // '/a/c'          (just joins and normalises)
path.resolve('src', 'app.js');         // '/cwd/src/app.js' (absolute; processes right to left)
path.basename('/x/y/file.txt', '.txt');// 'file'
path.extname('a.tar.gz');              // '.gz'
path.parse('/home/u/f.txt');           // { root, dir, base, ext, name }
path.sep;                              // '/' or '\\' (OS-specific). Use path.posix / path.win32 explicitly when needed
```
⚠️ `path.join('/a', '/b')` is `/a/b`, but `path.resolve('/a', '/b')` is `/b` (an absolute segment resets).

**`os`:** `os.cpus().length`, `os.availableParallelism()`, `os.totalmem()`, `os.freemem()`, `os.platform()`, `os.hostname()`, `os.EOL`, `os.tmpdir()`, `os.homedir()`.

**`url`**

```js
const u = new URL('https://user@example.com:8080/p/a/t/h?query=1&x=2#hash');
u.searchParams.get('query');           // '1'
u.searchParams.append('y', '3');
new URLSearchParams({ a: '1', b: '2' }).toString();   // 'a=1&b=2'
const { fileURLToPath, pathToFileURL } = require('node:url');
```
(Prefer the WHATWG `URL` over the legacy `url.parse`.)

**`util`:** `promisify`, `callbackify`, `inspect` (`util.inspect(obj, { depth: null, colors: true })`), `format`, `deprecate`, `types.isPromise`, `isDeepStrictEqual`, `TextEncoder / TextDecoder`, `parseArgs`, `styleText`.

**`readline`:** line-by-line input, prompts (Q52, Q68).

**`zlib`:** gzip, deflate, brotli (streaming; Q81).

**`assert`:** `node:assert/strict` for tests and invariants.

**`perf_hooks`:** `performance.now()`, marks, event loop delay histogram (Q38).

**`string_decoder`, `querystring` (legacy), `dns`, `net`, `tls`, `dgram` (UDP), `vm`** (not a security sandbox!).

**TL;DR:**
Know `path.join` vs `path.resolve`, WHATWG `URL`, `util.promisify` and `inspect`, `os` for system info, and that `vm` is not secure isolation.

**Key mappings:**
- `join vs resolve` → concatenate vs absolute resolution
- `URLSearchParams` → query string handling
- `util.inspect` → pretty-print objects
- `os.availableParallelism()` → usable CPU count
- `vm` → context isolation, not a security boundary

---

## 🔵 **Q71: `spawn` vs `exec` vs `execFile` vs `fork`: differences, streaming output, IPC, and command-injection safety.**

**Polished answer:**

| Method | Shell? | Output | Use for |
|---|---|---|---|
| `spawn(cmd, args)` | No (default) | **Streams** (stdout/stderr) | Long-running or large output (ffmpeg, tail -f) |
| `exec(cmdString)` | **Yes** | **Buffered** (`maxBuffer` about 1 MB; errors if exceeded) | Short shell one-liners (pipes, globs) |
| `execFile(file, args)` | No | Buffered | Run a binary safely with arguments |
| `fork(modulePath)` | No | IPC channel | Spawn another **Node** script, with `send` / `on('message')` |

**🧪 spawn with streaming and a promise wrapper**

```js
const { spawn } = require('node:child_process');

function run(cmd, args, opts = {}) {
  return new Promise((resolve, reject) => {
    const child = spawn(cmd, args, { ...opts });           // no shell
    let out = '', err = '';
    child.stdout.on('data', d => (out += d));
    child.stderr.on('data', d => (err += d));
    child.on('error', reject);                              // e.g. ENOENT (command not found)
    child.on('close', code => code === 0 ? resolve(out) : reject(Object.assign(new Error(err || `exit ${code}`), { code })));
  });
}
console.log(await run('git', ['--version']));
```

**🧪 Piping between processes (stream style)**

```js
const ls = spawn('ls', ['-l']);
const grep = spawn('grep', ['.js']);
ls.stdout.pipe(grep.stdin);
grep.stdout.pipe(process.stdout);
```

**🧪 fork with IPC**

```js
// parent.js
const { fork } = require('node:child_process');
const child = fork('./worker.js');
child.send({ n: 40 });
child.on('message', (m) => { console.log('result', m); child.kill(); });
// worker.js
process.on('message', ({ n }) => process.send(fib(n)));
```

**🔐 Command injection**

```js
exec(`ls ${req.query.dir}`);              // ❌ ?dir=.;rm -rf /
execFile('ls', [req.query.dir]);          // ✅ argument is passed as data, not parsed by a shell
```
Also validate and allow-list inputs. Windows `.cmd` files need extra care (`shell: true` can reintroduce injection).

**Lifecycle:** handle `'error'`, `'exit'` vs `'close'` (close fires after stdio streams are closed), `child.kill()`, timeouts (`{ timeout: 5000 }`), and avoid zombie processes by cleaning up on parent exit.

**TL;DR:**
`spawn` streams output without a shell, `exec` buffers through a shell (injection risk), `execFile` is safe for binaries, `fork` gives an IPC channel for Node scripts.

**Key mappings:**
- `spawn` → streaming, no shell
- `exec` → buffered, shell, riskier
- `fork + send/message` → Node IPC
- `maxBuffer` → exec output limit
- `close vs exit` → streams finished vs process ended

---

## 🔵 **Q72: Worker threads in depth: a worker pool, `SharedArrayBuffer`, and `Atomics`.**

**Polished answer:**

**Creating a worker per task is expensive** (new V8 isolate). Use a **pool** of long-lived workers and a task queue.

**🧪 Simple worker pool**

```js
// pool.js
const { Worker } = require('node:worker_threads');
const os = require('node:os');

class WorkerPool {
  constructor(file, size = os.availableParallelism()) {
    this.file = file;
    this.idle = [];
    this.queue = [];
    for (let i = 0; i < size; i++) this.idle.push(this.#spawn());
  }

  #spawn() {
    const w = new Worker(this.file);
    w.on('message', (result) => {
      const { resolve } = w.current; w.current = null;
      resolve(result);
      this.#release(w);
    });
    w.on('error', (err) => {
      if (w.current) { w.current.reject(err); w.current = null; }
      this.idle = this.idle.filter(x => x !== w);
      this.idle.push(this.#spawn());                      // replace the crashed worker
      this.#drain();
    });
    return w;
  }

  run(data) {
    return new Promise((resolve, reject) => { this.queue.push({ data, resolve, reject }); this.#drain(); });
  }

  #release(w) { this.idle.push(w); this.#drain(); }

  #drain() {
    while (this.idle.length && this.queue.length) {
      const w = this.idle.pop();
      const task = this.queue.shift();
      w.current = task;
      w.postMessage(task.data);
    }
  }

  destroy() { return Promise.all([...this.idle].map(w => w.terminate())); }
}

// worker.js
const { parentPort } = require('node:worker_threads');
parentPort.on('message', (n) => parentPort.postMessage(heavy(n)));
```

**Data transfer**
- `postMessage` uses the **structured clone** algorithm (copies data).
- **Transferables** (`ArrayBuffer`) are **moved**, with zero copy: `postMessage(buf, [buf])`.
- **`SharedArrayBuffer`** is true shared memory, so you need **`Atomics`** to avoid races.

**🧪 Shared counter with Atomics**

```js
// main
const { Worker } = require('node:worker_threads');
const shared = new SharedArrayBuffer(4);
const counter = new Int32Array(shared);
const workers = Array.from({ length: 4 }, () => new Worker('./inc.js', { workerData: shared }));
await Promise.all(workers.map(w => new Promise(r => w.on('exit', r))));
console.log(Atomics.load(counter, 0));      // 400000 (exactly)

// inc.js
const { workerData } = require('node:worker_threads');
const c = new Int32Array(workerData);
for (let i = 0; i < 100_000; i++) Atomics.add(c, 0, 1);   // atomic; plain c[0]++ would lose updates
```
`Atomics.wait / notify` provide blocking synchronisation primitives (workers only, never on the main thread).

**Production option:** use **Piscina**, which is a battle-tested worker pool.

**TL;DR:**
Pool workers, queue tasks, transfer buffers instead of copying, and use `SharedArrayBuffer` with `Atomics` for safe shared memory.

**Key mappings:**
- `Worker pool` → reuse threads
- `Structured clone` → default copy
- `Transfer list` → zero-copy ownership move
- `SharedArrayBuffer + Atomics` → shared memory without races
- `Piscina` → ready-made pool

---

## 🔵 **Q73: What causes event loop blocking, and how do you measure and fix event loop lag?**

**Polished answer:**

**Symptoms:** latency spikes for **all** requests, timeouts, health checks failing, low CPU on the DB but a slow API, one pegged CPU core.

**Common causes**
1. Synchronous APIs (`readFileSync`, `execSync`, `pbkdf2Sync`) in request paths.
2. Large `JSON.parse` / `JSON.stringify` (tens of MB).
3. CPU-heavy loops, sorting huge arrays, image or PDF processing.
4. **Catastrophic regex** (ReDoS, Q39).
5. Giant synchronous array operations (`map` over millions of items), deep cloning of big objects.
6. Recursive `process.nextTick` or microtask storms.

**🔍 Measure**

```js
const { monitorEventLoopDelay } = require('node:perf_hooks');
const h = monitorEventLoopDelay({ resolution: 10 });
h.enable();
setInterval(() => {
  console.log({ p50: h.percentile(50) / 1e6, p99: h.percentile(99) / 1e6, max: h.max / 1e6 }); // ms
  h.reset();
}, 5000).unref();
```
Simple version: schedule `setInterval(…, 100)` and log how late it fires. Also use `clinic doctor`, APM and `--cpu-prof`.

**🛠️ Fix**

```js
// Chunk a large synchronous loop, yielding to the event loop between chunks
async function processLarge(items, fn, chunk = 1000) {
  for (let i = 0; i < items.length; i += chunk) {
    for (const item of items.slice(i, i + chunk)) fn(item);
    await new Promise(setImmediate);                 // let I/O callbacks run
  }
}
```
Other fixes: worker threads (Q72), streaming JSON parsers (`stream-json`, NDJSON, Q94), async versions of APIs, offloading to queues, safe-regex or RE2, pagination and limits on payload sizes.

**Alert on:** event loop delay p99 above 100 ms (tune by SLO).

**TL;DR:**
Blocking = long synchronous work on the main thread. Measure with `monitorEventLoopDelay`, fix via async APIs, chunking, workers, streaming and safer regexes.

**Key mappings:**
- `monitorEventLoopDelay` → lag histogram
- `await new Promise(setImmediate)` → yield point
- `Sync API in handler` → classic blocker
- `ReDoS` → regex blocker
- `p99 loop delay` → health signal

---

## 🔵 **Q74: Explain V8 internals relevant to Node.js developers (JIT, hidden classes, inline caching, deoptimisation, useful flags).**

**Polished answer:**

**Execution pipeline**
1. **Parser** → AST → **Ignition** (bytecode interpreter) starts running code immediately.
2. V8 profiles hot functions and compiles them with optimising JIT compilers (**Sparkplug / Maglev / TurboFan**, depending on version) into fast machine code using **type feedback**.
3. If assumptions break (a variable that was always an int becomes a string), V8 **deoptimises** back to slower code.

**Hidden classes (shapes / maps):** objects with the **same property names added in the same order** share a hidden class, which allows fast property access through **inline caches**.

```js
// ✅ consistent shape
function Point(x, y) { this.x = x; this.y = y; }

// ❌ different shapes: slower, megamorphic call sites
const a = { x: 1 }; a.y = 2;
const b = { y: 2 }; b.x = 1;
```

**Performance habits that follow from this**
- Initialise **all properties in the constructor**, in a consistent order.
- Keep **types stable** (do not switch a variable between number and string).
- Avoid `delete obj.prop` on hot objects (use `undefined` or a `Map`).
- Avoid holey and mixed-type arrays in hot paths, and prefer typed arrays for numeric data.
- Keep hot functions **small and monomorphic**.
- Avoid `arguments` leaks and excessive try/catch in extremely hot loops (less of an issue in modern V8).

**Garbage collector** (see Q16): generational, Scavenge for young, Mark-Compact for old, concurrent and incremental marking.

**Useful flags**

```bash
node --max-old-space-size=2048 app.js      # heap limit (MB)
node --max-semi-space-size=64 app.js       # larger young generation can reduce GC for allocation-heavy apps
node --expose-gc -e "global.gc()"          # manual GC (testing only)
node --trace-gc app.js                     # GC logs
node --trace-deopt --trace-opt app.js      # see (de)optimisations
node --cpu-prof app.js                     # write .cpuprofile
node --v8-options                          # list all
```

**Startup:** V8 **code cache** (`v8-compile-cache`) and snapshots reduce startup time.

**TL;DR:**
V8 interprets first, then JIT-compiles hot code using type feedback. Keep object shapes and types consistent to stay on the fast path, and know GC and heap flags.

**Key mappings:**
- `Ignition / TurboFan` → interpreter / optimising compiler
- `Hidden class` → shape shared by similar objects
- `Inline cache` → cached property lookup
- `Deopt` → fallback when assumptions fail
- `--max-old-space-size` → heap limit

---

## 🔵 **Q75: What are native addons (N-API) and WebAssembly in Node.js, and when would you use them?**

**Polished answer:**

**Native addons:** C, C++ or Rust code compiled to a `.node` binary and loaded with `require`. Use for: CPU-heavy algorithms, system or hardware APIs, existing C libraries (image processing with `sharp`/libvips, `bcrypt`, `sqlite3`).

**Node-API (N-API):** a **stable ABI**, so addons built once work across Node versions without recompiling. Use **`node-addon-api`** (C++ wrappers), **`napi-rs`** (Rust), or **`node-gyp`** to build. Ship **prebuilt binaries** (`prebuildify`, `node-pre-gyp`) so users do not need compilers.

**Costs:** build complexity, platform-specific binaries, crossing the JS and native boundary has overhead (batch work into fewer calls), and memory bugs can crash the whole process.

**WebAssembly (WASM):** portable, sandboxed binary format. Compile from Rust, C, C++ or AssemblyScript. Runs in V8 with near-native speed, **no native build per platform**.

**🧪 Loading a WASM module** (a tiny module exporting `add(a, b)`)

```js
const bytes = new Uint8Array([
  0x00,0x61,0x73,0x6d,0x01,0x00,0x00,0x00,0x01,0x07,0x01,0x60,0x02,0x7f,0x7f,0x01,0x7f,
  0x03,0x02,0x01,0x00,0x07,0x07,0x01,0x03,0x61,0x64,0x64,0x00,0x00,0x0a,0x09,0x01,0x07,
  0x00,0x20,0x00,0x20,0x01,0x6a,0x0b,
]);
const { instance } = await WebAssembly.instantiate(bytes);
console.log(instance.exports.add(2, 3));     // 5

// typical real-world loading from a file
const fs = require('node:fs/promises');
const { instance: inst } = await WebAssembly.instantiate(await fs.readFile('./module.wasm'), { env: {} });
```

| | **Native addon** | **WASM** |
|---|---|---|
| Speed | Fastest, full system access | Near-native, sandboxed |
| Portability | Per-platform binaries | One binary everywhere |
| System APIs | ✅ | Limited (WASI) |
| Safety | Can crash the process | Memory-safe sandbox |

**Alternatives first:** can worker threads, a better algorithm, caching, or a separate service solve it? Reach for native code only after profiling proves it is needed.

**TL;DR:**
Use N-API addons for system access or max speed, WASM for portable near-native compute. Always profile first, since the boundary has costs.

**Key mappings:**
- `N-API` → stable native ABI
- `node-gyp / prebuildify` → build and ship binaries
- `napi-rs` → Rust addons
- `WebAssembly.instantiate` → load a WASM module
- `WASI` → system interface for WASM

---

## 🔵 **Q76: How do you document APIs with OpenAPI/Swagger in Node.js (code-first vs contract-first)?**

**Polished answer:**

**OpenAPI** is a language-agnostic spec (YAML/JSON) describing endpoints, parameters, schemas and auth. It powers **Swagger UI** docs, client and server code generation, mocking and contract testing.

**Approaches**
- **Contract-first:** write the OpenAPI file first, then generate stubs and validate requests against it (`express-openapi-validator`, `openapi-generator`). Best for cross-team APIs.
- **Code-first:** generate the spec from code. NestJS (`@nestjs/swagger` decorators), Fastify (`@fastify/swagger` from route schemas), or Zod to OpenAPI (`zod-to-openapi`, `@asteasolutions/zod-to-openapi`).

**🧪 Express with `swagger-jsdoc` and `swagger-ui-express`**

```js
const swaggerJsdoc = require('swagger-jsdoc');
const swaggerUi = require('swagger-ui-express');

const spec = swaggerJsdoc({
  definition: {
    openapi: '3.0.3',
    info: { title: 'Todo API', version: '1.0.0' },
    components: { securitySchemes: { bearerAuth: { type: 'http', scheme: 'bearer', bearerFormat: 'JWT' } } },
  },
  apis: ['./src/routes/*.js'],            // files containing @openapi comments
});
app.use('/docs', swaggerUi.serve, swaggerUi.setup(spec));

/**
 * @openapi
 * /todos:
 *   post:
 *     summary: Create a todo
 *     security: [{ bearerAuth: [] }]
 *     requestBody:
 *       required: true
 *       content:
 *         application/json:
 *           schema:
 *             type: object
 *             required: [title]
 *             properties: { title: { type: string } }
 *     responses:
 *       201: { description: Created }
 *       400: { description: Validation error }
 */
router.post('/todos', createTodo);
```

**Fastify gets it almost free:** route schemas feed validation, serialization **and** docs.

**Best practices:** keep the spec in CI (lint with Spectral), fail the build on breaking changes (`oasdiff`), document errors and examples, version the spec, and do not expose internal docs publicly without auth.

**TL;DR:**
OpenAPI describes the contract. Generate it from code (decorators or schemas) or write it first and validate against it. Serve with Swagger UI and enforce it in CI.

**Key mappings:**
- `OpenAPI 3` → API description standard
- `Swagger UI` → interactive docs
- `Contract-first / code-first` → spec-led vs code-led
- `Spectral / oasdiff` → lint and breaking-change checks
- `securitySchemes` → documented auth

---

## 🔵 **Q77: How does CORS work (simple vs preflight requests), and how do cookies and `SameSite` interact with it?**

**Polished answer:**

**Same-Origin Policy:** browsers block JS on `https://a.com` from reading responses of `https://b.com`. **CORS** is how the **server** opts in to sharing. Note that CORS is enforced **by browsers only**. It does not protect your API from curl, Postman or other servers.

**Origin** = scheme + host + port (`http://localhost:3000` and `http://localhost:4000` are different origins).

**Simple requests** (GET/HEAD/POST with basic headers and content types): the browser sends the request with an `Origin` header and checks `Access-Control-Allow-Origin` in the response.

**Preflight:** for other cases (methods like PUT/DELETE, `Authorization` or custom headers, `Content-Type: application/json`), the browser first sends **`OPTIONS`**:

```
OPTIONS /api/items
Origin: https://app.com
Access-Control-Request-Method: PUT
Access-Control-Request-Headers: authorization, content-type
```
The server must answer:

```
Access-Control-Allow-Origin: https://app.com
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: authorization, content-type
Access-Control-Allow-Credentials: true
Access-Control-Max-Age: 600
Vary: Origin
```

**🧪 Express**

```js
const allowed = new Set(['https://app.com', 'https://admin.app.com']);
app.use(cors({
  origin: (origin, cb) => (!origin || allowed.has(origin)) ? cb(null, true) : cb(new Error('Not allowed by CORS')),
  credentials: true,                        // allow cookies or Authorization with credentials
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  maxAge: 600,
}));
```

**Rules**
- With `credentials: true` you **cannot** use `Access-Control-Allow-Origin: *`. Reflect an allow-listed origin and add `Vary: Origin`.
- The client must opt in too: `fetch(url, { credentials: 'include' })`.
- Preflight responses must not require auth.

**Cookies and SameSite**
- `SameSite=Strict` (never sent cross-site), `Lax` (default in modern browsers; sent on top-level GET navigations), `None; Secure` (needed for cross-site cookies, e.g. frontend and API on different sites).
- Also use `HttpOnly` (no JS access) and `Secure` (HTTPS only).
- **Same-site vs same-origin:** `app.example.com` and `api.example.com` are *same-site* but *cross-origin*.
- CSRF still matters for cookie auth. Use SameSite plus CSRF tokens.

**TL;DR:**
CORS is a browser-enforced opt-in using `Access-Control-*` headers, with an `OPTIONS` preflight for non-simple requests. Use an origin allow-list, never `*` with credentials, and set cookie flags carefully.

**Key mappings:**
- `Preflight (OPTIONS)` → permission check before the real request
- `Allow-Origin` → which origins may read the response
- `credentials: true` → cookies allowed, no wildcard
- `SameSite Lax/Strict/None` → cross-site cookie policy
- `Vary: Origin` → cache correctness

---

## 🔵 **Q78: How do you implement server-side sessions in Express with Redis, and what cookie settings are required for security?**

**Polished answer:**

**Session flow:** after login the server creates a session, stores data on the server (Redis), and sends only a random **session ID in a cookie**. Each request carries the cookie, and the server loads the session.

**🧪 express-session plus Redis**

```js
const session = require('express-session');
const { RedisStore } = require('connect-redis');   // v8+: named export (older versions export it differently)
const Redis = require('ioredis');
const redis = new Redis(process.env.REDIS_URL);

app.set('trust proxy', 1);                          // required behind a proxy for secure cookies

app.use(session({
  store: new RedisStore({ client: redis, prefix: 'sess:' }),
  name: 'sid',                                      // custom name (avoid default connect.sid fingerprint)
  secret: process.env.SESSION_SECRET,               // long random; supports array for rotation
  resave: false,                                    // do not write unchanged sessions
  saveUninitialized: false,                         // do not create sessions for anonymous visitors
  rolling: true,                                    // refresh expiry on activity
  cookie: {
    httpOnly: true,                                 // JS cannot read it (XSS mitigation)
    secure: process.env.NODE_ENV === 'production',  // HTTPS only
    sameSite: 'lax',                                // CSRF mitigation
    maxAge: 1000 * 60 * 60 * 2,                     // 2 hours
  },
}));

app.post('/login', async (req, res) => {
  const user = await verifyCredentials(req.body);
  if (!user) return res.status(401).json({ error: 'Invalid credentials' });
  req.session.regenerate((err) => {                 // new ID after login: prevents session fixation
    if (err) throw err;
    req.session.userId = user.id;
    res.json({ ok: true });
  });
});

app.post('/logout', (req, res) => {
  req.session.destroy(() => { res.clearCookie('sid'); res.sendStatus(204); });   // server-side invalidation
});

const requireAuth = (req, res, next) => req.session.userId ? next() : res.sendStatus(401);
```

**Why Redis?** The default **MemoryStore** leaks memory and does not work across multiple instances. Redis gives shared, fast, TTL-based session storage.

**Security checklist:** `regenerate` on login, `destroy` on logout, CSRF protection for state-changing requests (SameSite plus token), idle and absolute timeouts, bind sensitive actions to re-authentication, and store minimal data in the session (user ID only).

**TL;DR:**
Store session data server-side in Redis and send only an opaque ID in an `httpOnly`, `secure`, `sameSite` cookie. Regenerate the ID on login and destroy it on logout.

**Key mappings:**
- `Session ID cookie` → pointer to server state
- `regenerate()` → stops session fixation
- `connect-redis` → shared session store
- `trust proxy` → makes `secure` cookies work behind a proxy
- `rolling` → sliding expiration

---

## 🔵 **Q79: 🧪 Design JWT refresh-token rotation with reuse detection and logout/revocation.**

**Polished answer:**

**Goal:** short-lived **access tokens** (stateless), long-lived **refresh tokens** that are **single use**, stored **hashed** server-side so they can be revoked and stolen-token reuse is detected.

**Concepts**
- Each login creates a **token family** (`familyId`).
- Each refresh **rotates**: the old refresh token is marked used, and a new one is issued in the same family.
- If an **already-used** token appears again, assume theft, so **revoke the entire family** (the attacker and the real user must log in again).

```js
const crypto = require('node:crypto');
const jwt = require('jsonwebtoken');

const sha256 = (s) => crypto.createHash('sha256').update(s).digest('hex');
const newRefresh = () => crypto.randomBytes(48).toString('base64url');   // opaque random token

async function issueTokens(user, familyId = crypto.randomUUID()) {
  const accessToken = jwt.sign({ sub: user.id, role: user.role }, process.env.JWT_SECRET, { expiresIn: '10m', algorithm: 'HS256' });
  const refreshToken = newRefresh();
  await db.refreshTokens.insert({
    tokenHash: sha256(refreshToken),            // never store the raw token
    userId: user.id, familyId, used: false,
    expiresAt: new Date(Date.now() + 30 * 864e5),
  });
  return { accessToken, refreshToken };
}

app.post('/auth/refresh', async (req, res) => {
  const incoming = req.cookies.refresh_token;   // httpOnly, secure, sameSite cookie, path=/auth
  if (!incoming) return res.sendStatus(401);

  const rec = await db.refreshTokens.findByHash(sha256(incoming));
  if (!rec || rec.expiresAt < new Date()) return res.sendStatus(401);

  if (rec.used) {                               // 🚨 REUSE DETECTED
    await db.refreshTokens.revokeFamily(rec.familyId);
    return res.status(401).json({ error: 'Session revoked, please log in again' });
  }

  // atomically mark as used (guards against two parallel refresh calls using the same token)
  const ok = await db.refreshTokens.markUsedIfUnused(rec.id);
  if (!ok) return res.sendStatus(401);

  const user = await db.users.byId(rec.userId);
  const { accessToken, refreshToken } = await issueTokens(user, rec.familyId);
  res.cookie('refresh_token', refreshToken, { httpOnly: true, secure: true, sameSite: 'strict', path: '/auth', maxAge: 30 * 864e5 });
  res.json({ accessToken });
});

app.post('/auth/logout', async (req, res) => {
  const rec = await db.refreshTokens.findByHash(sha256(req.cookies.refresh_token || ''));
  if (rec) await db.refreshTokens.revokeFamily(rec.familyId);
  res.clearCookie('refresh_token', { path: '/auth' }).sendStatus(204);
});
```

**Access-token revocation:** keep access tokens very short. For immediate cutoff use a Redis **denylist of `jti`** or a per-user `tokenVersion` checked in middleware.

**Client storage:** access token in memory, refresh token in an `httpOnly` cookie (not localStorage, because of XSS).

**TL;DR:**
Rotate single-use refresh tokens per family, store only their hashes, detect reuse and revoke the whole family, and keep access tokens short-lived.

**Key mappings:**
- `Token family` → chain of rotated refresh tokens
- `Reuse detection` → theft signal, so revoke all
- `Hash at rest` → DB leak does not expose tokens
- `jti denylist / tokenVersion` → immediate access-token revocation
- `httpOnly cookie` → XSS-resistant storage

---

## 🔵 **Q80: How do you send emails and schedule recurring jobs in Node.js (Nodemailer, node-cron, BullMQ repeatable jobs) safely across multiple instances?**

**Polished answer:**

**🧪 Sending email (Nodemailer)**

```js
const nodemailer = require('nodemailer');
const transporter = nodemailer.createTransport({
  host: process.env.SMTP_HOST, port: 587, secure: false,
  auth: { user: process.env.SMTP_USER, pass: process.env.SMTP_PASS },
  pool: true, maxConnections: 5,                       // reuse connections
});

await transporter.sendMail({
  from: '"MyApp" <no-reply@myapp.com>',
  to: user.email,
  subject: 'Reset your password',
  text: `Open ${link}`,
  html: `<p>Open <a href="${link}">this link</a></p>`,
});
```
Production tips: use a transactional provider (SES, SendGrid, Postmark), **send via a queue** (Q32) so requests do not wait, retry with backoff, use SPF, DKIM and DMARC, include plain-text alternatives, and escape user data in templates.

**🧪 Scheduling with `node-cron`**

```js
const cron = require('node-cron');
cron.schedule('0 2 * * *', () => cleanupOldData(), { timezone: 'Asia/Kolkata' });   // every day at 02:00
// cron format: minute hour day-of-month month day-of-week
```

**⚠️ The multi-instance problem:** with 3 replicas, `node-cron` fires the job **3 times**.

**Solutions**
1. **BullMQ repeatable jobs:** one scheduler, a single worker picks each run.

```js
await queue.add('daily-report', {}, { repeat: { pattern: '0 2 * * *', tz: 'Asia/Kolkata' }, jobId: 'daily-report' });
```
2. **Distributed lock** (Redis `SET key value NX PX ttl`) so only the instance that gets the lock runs it.
3. **Dedicated scheduler or cron service** (Kubernetes `CronJob`, cloud scheduler, EventBridge) that triggers an endpoint or a job.
4. Make jobs **idempotent** regardless, because crashes can cause re-runs.

**Gotcha:** `setInterval` drifts and overlaps if the task takes longer than the interval. Use a recursive `setTimeout` after completion (Q82).

**TL;DR:**
Send mail through a queue with a pooled transporter. For schedules, avoid per-instance cron duplication by using BullMQ repeatables, distributed locks or Kubernetes CronJobs.

**Key mappings:**
- `nodemailer transport pool` → connection reuse
- `cron expression` → `min hour dom month dow`
- `Repeatable job` → single logical schedule
- `Redis NX lock` → one runner
- `K8s CronJob` → platform-level scheduling

---

## 🔵 **Q81: How do you handle compression and streaming responses (gzip/brotli, chunked transfer, video Range requests)?**

**Polished answer:**

**Compression**

```js
const compression = require('compression');
app.use(compression({ threshold: 1024 }));        // skips tiny payloads
```
Better in production: compress at **Nginx or the CDN** so Node's CPU (and the libuv pool) is not consumed. Do **not** compress already-compressed formats (JPEG, MP4, ZIP). Use **brotli** for static assets (pre-compressed) and gzip for dynamic responses.

**🧪 Stream a compressed file response**

```js
const { pipeline } = require('node:stream');
const zlib = require('node:zlib');
const fs = require('node:fs');

app.get('/export', (req, res, next) => {
  res.setHeader('Content-Type', 'text/csv');
  res.setHeader('Content-Encoding', 'gzip');
  pipeline(fs.createReadStream('export.csv'), zlib.createGzip(), res, (err) => { if (err) next(err); });
});
```

**Chunked transfer / streaming:** when you call `res.write()` repeatedly without a `Content-Length`, Node uses `Transfer-Encoding: chunked`.

```js
app.get('/report', async (req, res) => {
  res.setHeader('Content-Type', 'application/x-ndjson');
  for await (const row of db.cursor('SELECT * FROM big_table')) {      // DB cursor: constant memory
    if (!res.write(JSON.stringify(row) + '\n')) await new Promise(r => res.once('drain', r));   // backpressure
  }
  res.end();
});
```

**🧪 Video streaming with HTTP Range requests (seek support)**

```js
app.get('/video', (req, res) => {
  const file = 'movie.mp4';
  const { size } = fs.statSync(file);
  const range = req.headers.range;                       // e.g. "bytes=1000-"
  if (!range) {
    res.writeHead(200, { 'Content-Length': size, 'Content-Type': 'video/mp4' });
    return fs.createReadStream(file).pipe(res);
  }
  const [s, e] = range.replace('bytes=', '').split('-');
  const start = parseInt(s, 10);
  const end = e ? parseInt(e, 10) : Math.min(start + 1e6 - 1, size - 1);   // about 1 MB window
  if (start >= size) return res.status(416).set('Content-Range', `bytes */${size}`).end();
  res.writeHead(206, {
    'Content-Range': `bytes ${start}-${end}/${size}`,
    'Accept-Ranges': 'bytes',
    'Content-Length': end - start + 1,
    'Content-Type': 'video/mp4',
  });
  fs.createReadStream(file, { start, end }).pipe(res);
});
```
`express.static` and `res.sendFile` already support ranges and `ETag`.

**TL;DR:**
Compress text responses (preferably at the proxy), stream large payloads with `pipeline` and backpressure, and implement `206 Partial Content` for media seeking.

**Key mappings:**
- `Content-Encoding: gzip/br` → compressed body
- `Transfer-Encoding: chunked` → streaming without length
- `206 + Content-Range` → partial content
- `res.write + drain` → backpressure for responses
- `Compress at proxy` → saves Node CPU

---

## 🔵 **Q82: How do timers work in Node.js (`setTimeout`, `setInterval`, `unref`, `timers/promises`) and what are the pitfalls (drift, overlap, max delay)?**

**Polished answer:**

**Timers** are handled in the **timers phase** of the event loop (Q2). Delay is a **minimum**, not a guarantee. If the loop is busy, callbacks fire late.

```js
const t = setTimeout(() => console.log('later'), 1000);
clearTimeout(t);

const i = setInterval(() => console.log('tick'), 1000);
clearInterval(i);
```

**Pitfalls**
1. **Overlap and drift with `setInterval`:** if the work takes longer than the interval, runs pile up. Use a **recursive `setTimeout`**:

```js
async function loop() {
  try { await doWork(); } catch (e) { console.error(e); }
  setTimeout(loop, 5000);          // next run starts 5 s AFTER the previous finished
}
loop();
```
2. **Max delay:** values above 2^31-1 ms (about 24.8 days) overflow and fire **immediately** (with a warning). Chain timers for longer waits.
3. **Timers keep the process alive.** `timer.unref()` lets the process exit if only unref'd timers remain (good for housekeeping intervals), and `timer.ref()` restores the default.
4. `setTimeout(fn, 0)` is actually at least 1 ms.
5. Not precise: use `process.hrtime.bigint()` or `performance.now()` to measure, not timer callbacks.
6. Do not rely on timers for **security** or critical scheduling across restarts (use a persistent scheduler, Q80).

**Promise timers**

```js
const { setTimeout: sleep, setInterval: every } = require('node:timers/promises');
await sleep(500);
await sleep(1000, 'value', { signal: AbortSignal.timeout(2000) });    // cancellable
for await (const _ of every(1000)) { /* runs each second until break */ break; }
```

**Cleanup:** always clear timers in shutdown paths and tests (leaked timers keep Jest open: "did not exit one second after the test run").

**TL;DR:**
Timers fire *at least* after the delay, prefer recursive `setTimeout` over `setInterval` for async jobs, `unref()` background timers, and avoid delays beyond 2^31-1 ms.

**Key mappings:**
- `setTimeout(fn, ms)` → minimum delay
- `Recursive setTimeout` → no overlap
- `timer.unref()` → do not keep the process alive
- `timers/promises` → awaitable, cancellable timers
- `2^31-1 ms` → maximum delay (about 24.8 days)

---

## 🔵 **Q83: How do `AbortController` and `AbortSignal` provide cancellation in Node.js (fetch, timers, streams, events, custom async code)?**

**Polished answer:**

**`AbortController`** creates a `signal` you pass to cancellable operations. Calling `controller.abort(reason)` triggers them to stop and reject with an `AbortError` (or the given reason).

```js
const ac = new AbortController();
const { signal } = ac;
signal.addEventListener('abort', () => console.log('aborted:', signal.reason));
ac.abort(new Error('user cancelled'));
```

**Where signals are accepted**

```js
// fetch
await fetch(url, { signal: AbortSignal.timeout(3000) });           // auto-abort after 3 s

// timers
await require('node:timers/promises').setTimeout(5000, null, { signal });

// fs promises & streams
await fs.promises.readFile('big', { signal });
await pipeline(src, dest, { signal });

// events
await once(emitter, 'ready', { signal });

// child processes
spawn('sleep', ['100'], { signal });

// HTTP client/server
http.get(url, { signal }, cb);
```

**Combine signals**

```js
const signal = AbortSignal.any([userSignal, AbortSignal.timeout(5000)]);   // abort on whichever comes first
```

**🧪 Make your own function cancellable**

```js
async function fetchAllPages(url, { signal } = {}) {
  const results = [];
  for (let page = 1; ; page++) {
    signal?.throwIfAborted();                                       // check before each unit of work
    const res = await fetch(`${url}?page=${page}`, { signal });     // and propagate it
    const data = await res.json();
    if (data.length === 0) return results;
    results.push(...data);
  }
}
```

**Server use case:** cancel DB or upstream work when the client disconnects.

```js
app.get('/slow', async (req, res) => {
  const ac = new AbortController();
  req.on('close', () => { if (!res.writableEnded) ac.abort(); });
  try { res.json(await slowQuery({ signal: ac.signal })); }
  catch (e) { if (e.name !== 'AbortError') throw e; }
});
```

**Pitfalls:** always remove event listeners you add to signals, treat `AbortError` as a normal outcome (do not log as an error), and make sure resources are cleaned in `finally`.

**TL;DR:**
`AbortController` is the standard cancellation primitive. Pass `signal` into fetch, timers, streams and your own functions, and use `AbortSignal.timeout` and `AbortSignal.any` for deadlines.

**Key mappings:**
- `controller.abort(reason)` → trigger cancellation
- `signal.throwIfAborted()` → cooperative check
- `AbortSignal.timeout(ms)` → auto deadline
- `AbortSignal.any([...])` → first-of combination
- `AbortError` → expected cancel outcome

---

## 🔵 **Q84: How do monorepos (npm workspaces, pnpm, Turborepo/Nx) work, and how do you publish an npm package?**

**Polished answer:**

**Monorepo:** multiple packages or apps in one repository (shared code, atomic changes, consistent tooling).

**🧪 npm workspaces**

```
repo/
├── package.json         { "private": true, "workspaces": ["packages/*", "apps/*"] }
├── packages/
│   ├── utils/package.json    { "name": "@acme/utils", "version": "1.0.0", "main": "dist/index.js" }
│   └── config/
└── apps/
    └── api/package.json      { "dependencies": { "@acme/utils": "*" } }   // symlinked locally
```

```bash
npm install                          # installs and links all workspaces
npm run build -w @acme/utils         # run a script in one workspace
npm run test --workspaces            # in all
```
**pnpm** (`pnpm-workspace.yaml`) is faster and stricter, with the `workspace:*` protocol. **Turborepo / Nx** add task graphs, **caching** and affected-only builds. **Changesets** manages versioning and changelogs.

**Publishing a package**

```json
{
  "name": "@acme/utils",
  "version": "1.2.0",
  "type": "module",
  "exports": { ".": { "import": "./dist/index.js", "require": "./dist/index.cjs", "types": "./dist/index.d.ts" } },
  "files": ["dist"],                               // allow-list: only ship what is needed
  "engines": { "node": ">=18" },
  "publishConfig": { "access": "public", "provenance": true },
  "scripts": { "prepublishOnly": "npm run build && npm test" }
}
```

```bash
npm pack --dry-run          # inspect exactly what will be published
npm version minor           # bump version, commit, tag (semver)
npm publish
```

**Best practices:** follow **semver** strictly, write a README and CHANGELOG, ship types (`.d.ts`), 2FA on the npm account, publish with **provenance** from CI, use `files` or `.npmignore` (never publish `.env`!), use `peerDependencies` for plugin-style packages, and test with `npm pack` plus a fresh install.

**TL;DR:**
Workspaces link local packages, tools like Turborepo cache builds, and publishing needs correct `exports`, `files`, semver and a safe CI release flow.

**Key mappings:**
- `workspaces` → multi-package repo support
- `workspace:*` → pnpm local linking
- `exports / files` → public API and shipped files
- `npm pack --dry-run` → preview the tarball
- `Changesets` → versioning automation

---

## 🔵 **Q85: How do you do advanced testing in Node.js (fake timers, testing streams/events, Testcontainers, contract tests, flaky tests)?**

**Polished answer:**

**1️⃣ Fake timers** (no real waiting)

```js
jest.useFakeTimers();
test('retries after 1s', async () => {
  const fn = jest.fn().mockRejectedValueOnce(new Error('x')).mockResolvedValue('ok');
  const p = retryWithDelay(fn, 1000);
  await jest.advanceTimersByTimeAsync(1000);          // advances timers and flushes promises
  await expect(p).resolves.toBe('ok');
});
afterEach(() => jest.useRealTimers());
```

**2️⃣ Testing event emitters and streams**

```js
const { once } = require('node:events');
test('emits ready', async () => {
  const svc = new Service();
  const p = once(svc, 'ready');
  svc.start();
  const [payload] = await p;
  expect(payload.ok).toBe(true);
});

test('transform uppercases', async () => {
  const { Readable } = require('node:stream');
  const out = [];
  for await (const chunk of Readable.from(['a', 'b']).pipe(new Upper())) out.push(chunk.toString());
  expect(out.join('')).toBe('AB');
});
```

**3️⃣ Integration tests with real dependencies (Testcontainers)**

```js
const { PostgreSqlContainer } = require('@testcontainers/postgresql');
let container, pool;
beforeAll(async () => {
  container = await new PostgreSqlContainer('postgres:16').start();
  pool = new Pool({ connectionString: container.getConnectionUri() });
  await runMigrations(pool);
}, 60_000);
afterAll(async () => { await pool.end(); await container.stop(); });
beforeEach(() => pool.query('TRUNCATE users RESTART IDENTITY CASCADE'));   // isolated tests
```
This gives real SQL behaviour, and is better than mocking the DB for repository tests.

**4️⃣ Contract testing:** Pact (consumer-driven) or OpenAPI-validated responses ensure services stay compatible without full end-to-end environments.

**5️⃣ HTTP mocking:** `nock` or `msw` to simulate third-party APIs (timeouts, 500s, malformed data).

**6️⃣ Flaky tests:** causes are shared state, real time, network, random data, ordering, and unawaited promises. Fixes are isolating data per test, fake clocks, deterministic seeds, `--runInBand` for DB tests, retries only as a last resort, and quarantine plus fix.

**7️⃣ Coverage and quality:** coverage is a signal, not a goal. Prefer meaningful assertions, mutation testing (Stryker) for critical logic, and TDD for tricky business rules.

**TL;DR:**
Use fake timers for time logic, `events.once` and async iteration for events and streams, Testcontainers for real integration tests, contract tests between services, and eliminate flakiness at the source.

**Key mappings:**
- `advanceTimersByTimeAsync` → advance fake time and flush promises
- `events.once` → await an event in tests
- `Testcontainers` → disposable real dependencies
- `Pact` → consumer-driven contracts
- `nock / msw` → HTTP mocking

---

## 🔵 **Q86: How do you defend against npm supply-chain attacks and manage dependency risk?**

**Polished answer:**

**Threats:** **typosquatting** (`expresss`), **dependency confusion** (a public package overrides your private name), **compromised maintainer accounts**, **malicious install scripts** (`postinstall`), **abandoned packages**, and **transitive** vulnerabilities.

**Defences**

1. **Lockfile and `npm ci`:** reproducible, integrity-hashed installs. Review lockfile diffs in PRs.
2. **Audit continuously:** `npm audit`, Dependabot / Renovate, Snyk, GitHub Advanced Security, OSV-Scanner. Decide a policy (block on high or critical).
3. **Restrict install scripts:** `npm ci --ignore-scripts` (then selectively rebuild what needs scripts), or `ignore-scripts=true` in `.npmrc` for CI.
4. **Pin and limit:** prefer exact versions for critical deps, avoid unnecessary packages ("left-pad" thinking), and prefer well-maintained packages (downloads, maintainers, recent releases, issues).
5. **Scoped private packages** and registry config (`@acme:registry=...`) to prevent dependency confusion. Claim your scope.
6. **Waiting period on new versions:** do not auto-adopt versions published minutes ago (Renovate `minimumReleaseAge`).
7. **Provenance and signatures:** `npm audit signatures`, verify provenance attestations.
8. **2FA / publish tokens:** enforce on maintainers and use granular, short-lived automation tokens.
9. **Least privilege in CI:** no long-lived cloud credentials in build steps that run third-party code.
10. **SBOM:** generate with `cyclonedx-npm` or `syft` for visibility.
11. **Run apps with least privilege** (containers as non-root, restricted network egress, the Node permission model where applicable).

```bash
npm ci --ignore-scripts
npm audit --audit-level=high
npm ls --all | grep -i suspicious-pkg      # inspect the tree
npm view some-pkg maintainers time         # check ownership and publish history
```

**TL;DR:**
Lock, audit, minimise and verify dependencies, restrict install scripts, protect private scopes, delay adopting brand-new versions, and run with least privilege.

**Key mappings:**
- `Typosquatting` → near-identical malicious names
- `Dependency confusion` → public package shadows private
- `--ignore-scripts` → blocks install-time code
- `npm audit signatures` → verify registry signatures
- `SBOM` → inventory of dependencies

---

## 🔵 **Q87: What are the core concepts of NestJS (modules, controllers, providers, DI, guards, pipes, interceptors, filters)?**

**Polished answer:**

**NestJS** is an opinionated TypeScript framework (on Express or Fastify) inspired by Angular, built around **modules** and **dependency injection**.

| Building block | Role |
|---|---|
| **Module** (`@Module`) | Groups related controllers and providers; declares imports and exports |
| **Controller** (`@Controller`) | Handles routes and HTTP concerns |
| **Provider / Service** (`@Injectable`) | Business logic, injected via constructor DI |
| **Pipe** | **Validate / transform** input (`ValidationPipe`, `ParseIntPipe`) |
| **Guard** | **Authorisation / auth** decisions (`canActivate`), runs before handlers |
| **Interceptor** | Wrap handler execution: logging, caching, response mapping, timeouts (uses RxJS) |
| **Exception filter** | Convert exceptions to HTTP responses |
| **Middleware** | Express-style, runs before routing |

**Request lifecycle order:** Middleware → Guards → Interceptors (before) → Pipes → Controller handler → Interceptors (after) → Exception filters (on error).

**🧪 Example**

```ts
// dto
export class CreateUserDto {
  @IsEmail() email: string;
  @MinLength(8) password: string;
}

@Injectable()
export class UsersService {
  constructor(private readonly repo: UsersRepository) {}       // constructor injection
  create(dto: CreateUserDto) { return this.repo.save(dto); }
}

@Controller('users')
@UseGuards(JwtAuthGuard)
export class UsersController {
  constructor(private readonly users: UsersService) {}

  @Post()
  @Roles('admin')
  create(@Body() dto: CreateUserDto) { return this.users.create(dto); }   // validated by the global ValidationPipe

  @Get(':id')
  findOne(@Param('id', ParseIntPipe) id: number) { return this.users.findOne(id); }
}

@Module({ controllers: [UsersController], providers: [UsersService, UsersRepository], exports: [UsersService] })
export class UsersModule {}

// main.ts
const app = await NestFactory.create(AppModule);
app.useGlobalPipes(new ValidationPipe({ whitelist: true, forbidNonWhitelisted: true, transform: true }));
await app.listen(3000);
```

**Why it helps:** testability (override providers in `Test.createTestingModule`), consistent structure, built-in support for GraphQL, WebSockets, microservices transports (Redis, Kafka, gRPC) and OpenAPI.

**Provider scopes:** `DEFAULT` (singleton), `REQUEST`, `TRANSIENT` (request scope reduces performance).

**TL;DR:**
Nest = modules + DI + decorators. Controllers route, providers hold logic, and pipes, guards, interceptors and filters handle cross-cutting concerns in a defined lifecycle order.

**Key mappings:**
- `@Injectable()` → DI-managed class
- `Guard` → can this request proceed?
- `Pipe` → validate or transform input
- `Interceptor` → wrap and map execution
- `Exception filter` → error to response

---

## 🔵 **Q88: Single-threaded does not mean race-free. How do you handle race conditions (check-then-act, optimistic/pessimistic locking, mutex, distributed locks)?**

**Polished answer:**

Node runs one JS callback at a time, but any `await` lets **other requests interleave**. Also multiple instances and the database itself add real concurrency.

**❌ Check-then-act race**

```js
async function withdraw(id, amount) {
  const acc = await db.getAccount(id);               // two requests both read balance = 100
  if (acc.balance < amount) throw new Error('insufficient');
  await db.setBalance(id, acc.balance - amount);     // both write 100 - 80 = 20 (should have failed)
}
```

**✅ Fix 1: make it one atomic DB statement**

```sql
UPDATE accounts SET balance = balance - $1 WHERE id = $2 AND balance >= $1 RETURNING balance;
-- rowCount 0 → insufficient funds
```

**✅ Fix 2: optimistic locking (version column).** Good when conflicts are rare.

```js
const { rowCount } = await pool.query(
  'UPDATE docs SET body=$1, version=version+1 WHERE id=$2 AND version=$3', [body, id, expectedVersion]);
if (rowCount === 0) throw new ConflictError('Modified by someone else, reload');   // HTTP 409; client or server retries
```

**✅ Fix 3: pessimistic locking.** Good when conflicts are frequent.

```js
await client.query('BEGIN');
const { rows } = await client.query('SELECT balance FROM accounts WHERE id=$1 FOR UPDATE', [id]);   // row locked
// ... check and update
await client.query('COMMIT');
```

**✅ Fix 4: in-process mutex** (serialises async sections within one process only)

```js
class Mutex {
  #tail = Promise.resolve();
  lock() {
    let release;
    const next = new Promise(r => (release = r));
    const acquired = this.#tail.then(() => release);
    this.#tail = this.#tail.then(() => next);
    return acquired;                                  // resolves to the release function
  }
}
const m = new Mutex();
const release = await m.lock();
try { /* critical section */ } finally { release(); }
```

**✅ Fix 5: distributed lock** (Redis) across instances

```js
const token = crypto.randomUUID();
const got = await redis.set(`lock:order:${id}`, token, 'PX', 10_000, 'NX');
if (!got) throw new Error('busy');
try { /* work */ }
finally {  // release only if we still own it (Lua script for atomic compare-and-delete)
  await redis.eval(`if redis.call("get",KEYS[1])==ARGV[1] then return redis.call("del",KEYS[1]) else return 0 end`, 1, `lock:order:${id}`, token);
}
```
Locks with TTLs can expire mid-work, so prefer atomic DB operations or fencing tokens for critical correctness.

**Other tools:** unique constraints, idempotency keys (Q61), serialisable transactions, queues that serialise per key (partitioned consumers).

**TL;DR:**
Interleaving at `await` and multiple instances cause races. Prefer atomic DB updates, then optimistic or pessimistic locking, with mutexes or Redis locks as supplementary tools.

**Key mappings:**
- `Check-then-act` → classic race
- `Atomic UPDATE ... WHERE` → simplest fix
- `version column` → optimistic locking
- `SELECT ... FOR UPDATE` → pessimistic row lock
- `SET NX PX` → Redis lock primitive

---

## 🔵 **Q89: 🏗️ System design: Design a URL shortener with Node.js (APIs, ID generation, caching, scale, analytics).**

**Polished answer:**

**1️⃣ Requirements**
- Functional: create short URL (optional custom alias and expiry), redirect, basic analytics.
- Non-functional: very **read-heavy** (about 100:1 reads to writes), low-latency redirects, high availability, unpredictable (non-guessable) codes if needed.
- Estimate: 100M new URLs per month means about 40 writes per second, and about 4,000 redirects per second. A 7-character base62 code gives 62^7 (about 3.5 trillion) combinations.

**2️⃣ API**

```
POST /api/urls   { longUrl, alias?, expiresAt? } → 201 { shortUrl }
GET  /:code      → 301/302 redirect to the long URL (404 if not found or expired)
```
Use **302** if you need every click tracked (browsers cache 301), and **301** to offload traffic.

**3️⃣ ID generation (the key design choice)**

| Approach | Pros | Cons |
|---|---|---|
| **Counter + base62** (DB sequence, or range allocation per app instance) | No collisions, short | Predictable (can scramble the ID or use a permutation) |
| **Random 7 chars** | Unguessable | Collision check and retry needed |
| **Hash of URL** (MD5/SHA, first 7 chars) | Same URL gives same code | Collisions, needs handling |
| **Snowflake-style 64-bit ID** → base62 | Distributed and sortable | Longer code |

```js
const ALPHABET = '0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ';
function toBase62(num) {
  let n = BigInt(num), s = '';
  if (n === 0n) return '0';
  while (n > 0n) { s = ALPHABET[Number(n % 62n)] + s; n /= 62n; }
  return s;
}
```

**4️⃣ Core service**

```js
app.post('/api/urls', authenticate, rateLimiter, validate(schema), async (req, res) => {
  const { longUrl, alias, expiresAt } = req.body;
  assertSafeUrl(longUrl);                                    // allow-list schemes (http/https), block malware lists, no SSRF-style abuse
  let code = alias;
  if (!code) {
    const id = await pool.query("SELECT nextval('url_id_seq') AS id").then(r => r.rows[0].id);
    code = toBase62(id + 1_000_000_000n);                    // offset gives longer, less obvious codes
  }
  try {
    await pool.query('INSERT INTO urls(code, long_url, user_id, expires_at) VALUES($1,$2,$3,$4)', [code, longUrl, req.user.sub, expiresAt]);
  } catch (e) { if (e.code === '23505') return res.status(409).json({ error: 'alias taken' }); throw e; }   // unique violation
  res.status(201).json({ shortUrl: `${process.env.BASE_URL}/${code}` });
});

app.get('/:code', async (req, res) => {
  const { code } = req.params;
  let url = await redis.get(`u:${code}`);                    // cache-aside
  if (!url) {
    const { rows } = await pool.query('SELECT long_url, expires_at FROM urls WHERE code=$1', [code]);
    if (!rows[0] || (rows[0].expires_at && rows[0].expires_at < new Date())) return res.sendStatus(404);
    url = rows[0].long_url;
    await redis.set(`u:${code}`, url, 'EX', 86400);
  }
  clickQueue.add('click', { code, ts: Date.now(), ua: req.get('user-agent'), ip: req.ip }, { removeOnComplete: true });  // async analytics, never block the redirect
  res.redirect(302, url);
});
```

**5️⃣ Storage:** `urls(code PK, long_url, user_id, created_at, expires_at)`. A key-value store (DynamoDB, Redis plus SQL) fits well. Click analytics go to a separate store (ClickHouse, Cassandra) via a queue.

**6️⃣ Scaling:** stateless Node instances behind a load balancer, Redis cache (hot links follow a power-law distribution, so a small cache absorbs most reads), DB read replicas and sharding by `code`, CDN or edge for redirects, rate limiting and abuse detection, expiry cleanup job, and key-range allocation to avoid a DB sequence bottleneck.

**TL;DR:**
Counter-based base62 IDs, cache-aside Redis for redirects, async click analytics through a queue, and stateless Node servers scaled horizontally.

**Key mappings:**
- `Base62` → short URL-safe encoding
- `301 vs 302` → cacheable vs trackable
- `Cache-aside` → fast redirects
- `Queue for analytics` → keeps redirects fast
- `Unique constraint` → alias collision handling

---

## 🔵 **Q90: 🏗️ System design: Design a real-time chat system with Node.js (WebSockets, scaling, persistence, delivery guarantees).**

**Polished answer:**

**Requirements:** 1:1 and group chat, online presence, delivery and read receipts, message history, offline push notifications, millions of connections.

**Architecture**

```
Clients ⇄ (WSS) Load balancer ⇄ Chat gateway nodes (Node.js + Socket.IO/ws)
                                     │            │
                       Redis Pub/Sub (cross-node routing, presence)
                                     │
                          Message service ─► DB (messages) ─► Queue ─► Push/notification workers
```

**Key decisions**
1. **Connections:** WebSockets via gateway servers (each handles tens of thousands of connections). Authenticate during the handshake with a JWT.
2. **Cross-node delivery:** a user may be connected to any node, so publish messages to **Redis Pub/Sub** (or Kafka, NATS) and each node delivers to its local sockets. Keep a map `userId → nodeId` in Redis for presence and routing.
3. **Persistence first:** **save the message before acknowledging** the send. Use a store suited to append-heavy access by conversation: Cassandra, DynamoDB, MongoDB, or Postgres partitioned by conversation (`conversationId, messageId`).
4. **Ordering and IDs:** per-conversation monotonic IDs (ULID or Snowflake), and clients de-duplicate by `clientMsgId` (**idempotency**).
5. **Delivery semantics:** at-least-once with client acks (`sent → delivered → read`). Offline users get queued messages and a push notification (FCM or APNs) and sync on reconnect (`GET /messages?after=lastId`).
6. **Presence:** heartbeat plus Redis keys with TTL. Avoid broadcasting presence to everyone (fan out only to relevant contacts).
7. **Groups:** fan-out on write for small groups. Hybrid approaches for huge channels.
8. **Scaling and ops:** sticky sessions not needed with WebSocket-only transport, graceful drain on deploy (clients auto-reconnect with backoff and jitter), rate limiting, backpressure checks, message size limits, and E2E encryption if required.

**🧪 Gateway sketch (Socket.IO + Redis adapter)**

```js
const { Server } = require('socket.io');
const { createAdapter } = require('@socket.io/redis-adapter');

const io = new Server(httpServer, { cors: { origin: process.env.WEB_ORIGIN } });
io.adapter(createAdapter(pubClient, subClient));                  // cross-node rooms and broadcasts

io.use(async (socket, next) => {
  try { socket.user = await verifyJwt(socket.handshake.auth.token); next(); }
  catch { next(new Error('unauthorized')); }
});

io.on('connection', (socket) => {
  socket.join(`user:${socket.user.id}`);                          // personal room for DMs, multi-device
  socket.on('message:send', async ({ conversationId, text, clientMsgId }, ack) => {
    if (!(await isMember(socket.user.id, conversationId))) return ack({ ok: false, error: 'forbidden' });
    const msg = await messages.saveIdempotent({ conversationId, senderId: socket.user.id, text, clientMsgId });   // persist first
    io.to(`conv:${conversationId}`).emit('message:new', msg);     // deliver to online members
    await notifyOffline(conversationId, msg);                      // queue push for offline ones
    ack({ ok: true, id: msg.id, ts: msg.createdAt });              // acknowledge only after durable save
  });
  socket.on('disconnect', () => markOfflineSoon(socket.user.id)); // debounce to avoid flapping
});
```

**TL;DR:**
WebSocket gateways plus Redis (or Kafka) for cross-node fan-out, persist before acking, deliver at-least-once with idempotent client IDs, sync missed messages on reconnect, and send push notifications for offline users.

**Key mappings:**
- `Gateway nodes` → hold the WebSockets
- `Redis adapter / pub-sub` → route across nodes
- `clientMsgId` → deduplication
- `Ack after persist` → durability
- `Sync with lastId` → offline catch-up

---

## 🔵 **Q91: 🏗️ System design: Design a file upload and processing pipeline (e.g. video transcoding or image resizing) with Node.js.**

**Polished answer:**

**Flow**

```
1. Client ─► POST /uploads (API validates, creates record, returns presigned S3 URL)
2. Client ─► uploads DIRECTLY to S3 (bypasses your servers, so no bandwidth or CPU cost)
3. S3 event ─► SQS / queue (or client calls /uploads/:id/complete) 
4. Worker(s) pull the job ─► download or stream ─► process (ffmpeg / sharp) ─► upload outputs to S3
5. Update DB status (queued → processing → done / failed) ─► notify client (WebSocket, SSE, webhook or polling)
```

**Design points**
- **Presigned URLs** (multipart for large files, resumable with `tus` or S3 multipart).
- **Validate** type and size in the presign request (conditions), and re-verify magic bytes in the worker.
- **Queue** gives retries, backoff, DLQ, and independent worker scaling (autoscale on queue depth).
- **Idempotent workers:** reprocessing must overwrite the same output keys.
- **Resource isolation:** run CPU-heavy tools in separate worker containers, not in the API process.
- **Progress reporting** and **timeouts**. Poison-message handling with a DLQ.
- **Storage lifecycle:** delete originals or move to cold storage, serve outputs through a **CDN** with signed URLs.
- **Security:** virus scan, content moderation if user-generated, per-user quotas, tenant-isolated paths.

**🧪 Worker (BullMQ + ffmpeg through `spawn`)**

```js
const { Worker } = require('bullmq');
const { spawn } = require('node:child_process');

new Worker('transcode', async (job) => {
  const { inputUrl, outputPath } = job.data;
  await new Promise((resolve, reject) => {
    const ff = spawn('ffmpeg', ['-y', '-i', inputUrl, '-vf', 'scale=-2:720', '-c:v', 'libx264', '-progress', 'pipe:1', outputPath]);
    ff.stdout.on('data', (d) => {
      const m = /out_time_ms=(\d+)/.exec(d.toString());
      if (m) job.updateProgress({ timeMs: Number(m[1]) / 1000 });       // progress to the UI
    });
    ff.on('error', reject);
    ff.on('close', (code) => (code === 0 ? resolve() : reject(new Error(`ffmpeg exited ${code}`))));
    job.signal?.addEventListener?.('abort', () => ff.kill('SIGKILL'));
  });
  await uploadToS3(outputPath);
  await db.uploads.update(job.data.id, { status: 'done' });
}, { connection, concurrency: 2, lockDuration: 5 * 60_000 });
```
(Pass arguments as an **array** and validate or allow-list every option, never concatenating user input into a shell command, per Q71.)

**TL;DR:**
Upload straight to object storage via presigned URLs, trigger a queue job, process in scalable idempotent workers, track status in the DB, and notify the client. The API server never touches the large bytes.

**Key mappings:**
- `Presigned URL` → direct-to-S3 upload
- `Queue + DLQ` → reliable processing
- `Idempotent worker` → safe retries
- `Autoscale on queue depth` → elastic capacity
- `CDN signed URL` → secure delivery

---

## 🔵 **Q92: 🏗️ System design: Design a multi-channel notification service (email, SMS, push) in Node.js.**

**Polished answer:**

**Requirements:** send transactional and marketing notifications reliably, respect **user preferences** and rate limits, support templates and scheduling, avoid duplicates, provide delivery tracking.

**Architecture**

```
Producers (services) ─► POST /notifications (or event bus)
                         │ validate, check preferences, dedupe (idempotency key)
                         ▼
                   Orchestrator ─► per-channel queues: email | sms | push
                                       │       │        │
                                  workers (provider adapters: SES, Twilio, FCM)
                                       │
                           status updates ─► DB + webhooks from providers ─► analytics
```

**Key design points**
1. **Decouple through queues**, with one queue per channel so a slow SMS provider does not delay email. Priority queues (OTP above newsletters).
2. **Idempotency:** `dedupeKey` (e.g. `order-123-shipped-user-9`) stored with TTL, so retries never double-send.
3. **Preferences and compliance:** per-channel opt-in or opt-out, quiet hours, unsubscribe links, locale and timezone.
4. **Templates:** versioned templates with variables (Handlebars) and i18n. Escape variables.
5. **Retries with exponential backoff**, **DLQ**, and **provider failover** (SES down, so fall back to SendGrid).
6. **Rate limiting:** per user (anti-spam) and per provider (respect API limits), and use the token bucket (Q49).
7. **Scheduling:** delayed jobs (BullMQ `delay`) and recurring digests.
8. **Tracking:** store status (`queued, sent, delivered, bounced, opened`) via provider webhooks (verify signatures with HMAC, Q41). Handle bounces and complaints by suppressing addresses.

**🧪 Provider adapters (Strategy pattern, Q33)**

```js
const channels = {
  email: { send: ({ to, subject, html }) => ses.sendEmail(/* ... */) },
  sms:   { send: ({ to, text }) => twilio.messages.create({ to, body: text, from: process.env.SMS_FROM }) },
  push:  { send: ({ token, title, body }) => fcm.send({ token, notification: { title, body } }) },
};

async function enqueue(userId, type, payload, dedupeKey) {
  if (!(await redis.set(`dedupe:${dedupeKey}`, 1, 'EX', 86400, 'NX'))) return { status: 'duplicate' };
  const prefs = await prefsRepo.get(userId);
  for (const ch of ['email', 'sms', 'push']) {
    if (prefs[type]?.[ch]) await queues[ch].add(type, { userId, payload }, { attempts: 5, backoff: { type: 'exponential', delay: 3000 } });
  }
  return { status: 'queued' };
}

new Worker('sms', async (job) => {
  const rendered = await renderTemplate(job.name, job.data);
  await limiter.waitForSlot('twilio');                 // provider-level rate limit
  const res = await channels.sms.send(rendered);
  await statuses.save(job.id, { providerId: res.sid, status: 'sent' });
}, { connection, concurrency: 20 });
```

**TL;DR:**
Queue per channel, deduplicate with idempotency keys, honour preferences, use retries plus DLQ plus provider failover, and track status through signed provider webhooks.

**Key mappings:**
- `Queue per channel` → isolation
- `dedupeKey` → no double sends
- `Provider adapter` → swap vendors easily
- `Webhook + HMAC` → trusted delivery status
- `Suppression list` → avoid bounces and complaints

---

## 🔵 **Q93: How do you keep data consistent across services (Saga, Outbox pattern, eventual consistency)?**

**Polished answer:**

**Problem:** with a **database per service** you cannot use one ACID transaction across services (`OrderService`, `PaymentService`, `InventoryService`). Also, "save to DB **and** publish an event" is a **dual write**. If the DB commit succeeds and the publish fails (or vice versa), state diverges.

**1️⃣ Transactional Outbox:** write the business change **and** an outbox row in the **same local transaction**. A separate relay publishes outbox rows to the broker, giving **at-least-once** delivery (so consumers must be idempotent).

```js
// 1) Atomic write
const client = await pool.connect();
try {
  await client.query('BEGIN');
  const { rows: [order] } = await client.query('INSERT INTO orders(user_id,total,status) VALUES($1,$2,$3) RETURNING *', [userId, total, 'PENDING']);
  await client.query('INSERT INTO outbox(id, topic, payload) VALUES($1,$2,$3)',
    [crypto.randomUUID(), 'order.created', JSON.stringify({ orderId: order.id, total })]);
  await client.query('COMMIT');
} catch (e) { await client.query('ROLLBACK'); throw e; } finally { client.release(); }

// 2) Relay (separate loop/process). SKIP LOCKED lets several relays run without conflicts
async function relayOnce() {
  const c = await pool.connect();
  try {
    await c.query('BEGIN');
    const { rows } = await c.query('SELECT * FROM outbox WHERE published_at IS NULL ORDER BY created_at LIMIT 100 FOR UPDATE SKIP LOCKED');
    for (const row of rows) {
      await broker.publish(row.topic, row.payload, { messageId: row.id });      // consumers dedupe by messageId
      await c.query('UPDATE outbox SET published_at = now() WHERE id = $1', [row.id]);
    }
    await c.query('COMMIT');
  } catch (e) { await c.query('ROLLBACK'); throw e; } finally { c.release(); }
}
```
Alternative: **CDC** (Debezium) reads the DB log and publishes the outbox.

**2️⃣ Saga:** a sequence of **local transactions** with **compensating actions** if a later step fails.

```
Create Order (PENDING) → Reserve Inventory → Charge Payment → Confirm Order
        ▲ compensate: release inventory ◄── payment failed ──► cancel order
```
- **Choreography:** services react to each other's events (simple, but flow is implicit and hard to follow).
- **Orchestration:** a central coordinator (a state machine, Temporal, AWS Step Functions) commands the steps (explicit, easier to monitor).

**3️⃣ Supporting practices:** idempotent consumers (inbox table with processed message IDs), retries with backoff, timeouts and DLQ, **eventual consistency** communicated in the UX ("Order pending"), semantic locks or states (`PENDING`), and observability with correlation IDs.

**TL;DR:**
Outbox guarantees "state change plus event" atomically. Sagas coordinate multi-service workflows with compensations. Accept eventual consistency and make every consumer idempotent.

**Key mappings:**
- `Dual write` → the inconsistency problem
- `Outbox table + relay` → reliable event publishing
- `FOR UPDATE SKIP LOCKED` → parallel-safe polling
- `Saga compensation` → undo previous steps
- `Choreography vs orchestration` → events vs coordinator

---

## 🔵 **Q94: How do you process very large JSON or CSV data efficiently in Node.js (NDJSON, streaming parsers, memory limits)?**

**Polished answer:**

**Problem:** `JSON.parse(fs.readFileSync(huge))` loads the whole file as a string (V8 has a maximum string length of roughly half a gigabyte to a gigabyte, depending on version), then builds the whole object graph, which uses several times the file size in memory and **blocks the event loop** while parsing.

**Solutions**

**1️⃣ Prefer NDJSON / JSON Lines** (one JSON object per line), which is trivially streamable.

```js
const fs = require('node:fs');
const readline = require('node:readline');

async function processNdjson(file, handler) {
  const rl = readline.createInterface({ input: fs.createReadStream(file), crlfDelay: Infinity });
  let n = 0;
  for await (const line of rl) {
    if (!line.trim()) continue;
    await handler(JSON.parse(line), ++n);        // one record in memory at a time
  }
}
```

**2️⃣ Streaming parser for one huge JSON array (`stream-json`)**

```js
const { parser } = require('stream-json');
const { streamArray } = require('stream-json/streamers/StreamArray');
const { pipeline } = require('node:stream/promises');

await pipeline(
  fs.createReadStream('big.json'),
  parser(),
  streamArray(),                                  // emits { key: index, value: element }
  async function (source) { for await (const { value } of source) await save(value); }
);
```

**3️⃣ CSV:** `csv-parse` / `fast-csv` / `papaparse` in streaming mode.

**4️⃣ Streaming JSON output**

```js
app.get('/export', async (req, res) => {
  res.type('application/json').write('[');
  let first = true;
  for await (const row of db.cursor('SELECT * FROM events')) {
    if (!res.write((first ? '' : ',') + JSON.stringify(row))) await once(res, 'drain');   // respect backpressure
    first = false;
  }
  res.end(']');
});
```

**5️⃣ Batch writes:** insert in batches (e.g. 1,000 rows per statement, `COPY` for Postgres), with bounded concurrency (Q13), and checkpoint progress so jobs are **resumable**.

**6️⃣ Other tips:** run the job in a **worker thread or separate process** so API latency is unaffected, raise `--max-old-space-size` only as a last resort, and reduce payload size at the source (compression, binary formats such as Parquet or Avro).

**TL;DR:**
Never `JSON.parse` giant files. Use NDJSON or streaming parsers, write output as a stream with backpressure, batch the DB writes, and isolate the job from the API process.

**Key mappings:**
- `NDJSON` → line-delimited JSON
- `stream-json` → incremental JSON parser
- `DB cursor` → constant-memory reads
- `Batch inserts / COPY` → fast bulk writes
- `Worker thread` → keep the API responsive

---

## 🔵 **Q95: How do you build an API Gateway / BFF / reverse proxy layer in Node.js (routing, aggregation, auth at the edge)?**

**Polished answer:**

**Roles**
- **API Gateway:** single entry point to many services: routing, authentication, rate limiting, caching, request or response transformation, observability.
- **BFF (Backend For Frontend):** a gateway tailored to **one client type** (web, mobile) that **aggregates** several backend calls into one response shaped for that UI.
- **Reverse proxy:** forwards requests to upstreams (Nginx/Envoy do this better. Node is fine for light logic).

**🧪 Proxy with `http-proxy-middleware`**

```js
const { createProxyMiddleware } = require('http-proxy-middleware');

app.use(authenticate);                                     // verify JWT once at the edge
app.use('/api/users',  createProxyMiddleware({ target: 'http://users:3001',  changeOrigin: true, proxyTimeout: 5000 }));
app.use('/api/orders', createProxyMiddleware({
  target: 'http://orders:3002',
  changeOrigin: true,
  on: { proxyReq: (proxyReq, req) => proxyReq.setHeader('x-user-id', req.user.sub) },   // pass identity downstream
}));
```
Downstream services trust only the gateway (network policy or mTLS) and must **not** be exposed publicly.

**🧪 BFF aggregation endpoint (parallel calls with partial-failure tolerance)**

```js
app.get('/bff/dashboard', authenticate, async (req, res) => {
  const signal = AbortSignal.timeout(3000);
  const call = (url) => fetch(url, { signal, headers: { 'x-user-id': req.user.sub } }).then(r => { if (!r.ok) throw new Error(r.status); return r.json(); });

  const [profile, orders, recs] = await Promise.allSettled([
    call('http://users:3001/me'), call('http://orders:3002/recent'), call('http://recs:3003/for-me'),
  ]);

  res.json({
    profile: profile.status === 'fulfilled' ? profile.value : null,                 // critical → could return 502 instead
    orders:  orders.status === 'fulfilled' ? orders.value : [],
    recommendations: recs.status === 'fulfilled' ? recs.value : [],                 // non-critical → graceful degradation
    degraded: [profile, orders, recs].some(r => r.status === 'rejected'),
  });
});
```

**Gateway concerns checklist:** auth (JWT validation, API keys), rate limiting (Q49), timeouts, retries and circuit breakers (Q31), response caching, request ID and tracing headers (Q60), CORS (Q77), TLS termination, request size limits, versioning and canary routing, and **keeping business logic out of the gateway**.

**Build vs buy:** Kong, AWS API Gateway, Apigee, Envoy, Traefik, Nginx for generic needs. Custom Node BFFs for client-specific aggregation. GraphQL (Q62) is another BFF style.

**TL;DR:**
A gateway centralises cross-cutting concerns, and a BFF aggregates backend calls for a specific client. Use parallel calls with timeouts and `allSettled` for graceful degradation.

**Key mappings:**
- `API Gateway` → single entry, edge concerns
- `BFF` → client-specific aggregation layer
- `http-proxy-middleware` → Node proxying
- `Promise.allSettled` → partial-failure tolerant aggregation
- `x-user-id header` → identity propagation (only inside a trusted network)

---

## 🔵 **Q96: How do you set up HTTPS/TLS in Node.js (the `https` module, certificates, HSTS, mTLS), and when should TLS terminate at a proxy instead?**

**Polished answer:**

**🧪 HTTPS server**

```js
const https = require('node:https');
const fs = require('node:fs');
const express = require('express');
const app = express();

const server = https.createServer({
  key: fs.readFileSync('/etc/ssl/private/example.key'),
  cert: fs.readFileSync('/etc/ssl/certs/example.fullchain.pem'),   // include the intermediate chain
  minVersion: 'TLSv1.2',                                           // disable old protocols (TLSv1.3 preferred)
}, app);
server.listen(443);

// HTTP → HTTPS redirect
require('node:http').createServer((req, res) => {
  res.writeHead(301, { Location: `https://${req.headers.host}${req.url}` });
  res.end();
}).listen(80);

// HSTS (tell browsers to always use HTTPS); helmet does this too
app.use((req, res, next) => { res.set('Strict-Transport-Security', 'max-age=31536000; includeSubDomains'); next(); });
```

**Certificates**
- Public sites: **Let's Encrypt** (certbot or ACME clients), auto-renewed. Rotate without downtime (`server.setSecureContext({ key, cert })` can hot-reload).
- Internal and dev: self-signed or a private CA (`mkcert` for local development).
- Never commit private keys. Restrict file permissions.

**Mutual TLS (mTLS)** for service-to-service authentication:

```js
https.createServer({ key, cert, ca: fs.readFileSync('client-ca.pem'), requestCert: true, rejectUnauthorized: true }, (req, res) => {
  const peer = req.socket.getPeerCertificate();      // authenticated client identity
  res.end(`hello ${peer.subject.CN}`);
});
```

**Client side:** never set `rejectUnauthorized: false` or `NODE_TLS_REJECT_UNAUTHORIZED=0` in production (it disables certificate checks and allows man-in-the-middle attacks). Use `ca` for private CAs instead.

**Where to terminate TLS**
- **At a reverse proxy or load balancer** (Nginx, ALB, Cloudflare): the common choice. Central certificate management, offloads CPU, enables HTTP/2 and caching. Node then speaks HTTP on a private network (set `trust proxy`, Q97), and use mTLS or a service mesh inside if required by security policy.
- **In Node:** when there is no proxy, for mTLS needs, or end-to-end encryption requirements.

**TL;DR:**
Use `https.createServer` with modern TLS versions plus HSTS and redirects, automate certificates, never disable verification, and usually terminate TLS at a proxy or load balancer.

**Key mappings:**
- `minVersion: 'TLSv1.2'` → refuse legacy TLS
- `HSTS` → force HTTPS in browsers
- `requestCert + ca` → mTLS client authentication
- `rejectUnauthorized: false` → dangerous, never in production
- `TLS termination` → decrypt at the proxy

---

## 🔵 **Q97: How do you run Node.js behind Nginx (reverse proxy), and what does `trust proxy` do?**

**Polished answer:**

**Why a reverse proxy?** TLS termination, HTTP/2, static files and caching, compression, buffering of slow clients (protects Node's event loop), load balancing, rate limiting, security headers, and zero-downtime reloads.

**🧪 `nginx.conf`**

```nginx
upstream node_app {
    least_conn;
    server 10.0.0.11:3000 max_fails=3 fail_timeout=10s;
    server 10.0.0.12:3000 max_fails=3 fail_timeout=10s;
    keepalive 64;                                    # reuse connections to Node
}

server {
    listen 443 ssl http2;
    server_name api.example.com;

    ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;

    client_max_body_size 10m;
    gzip on;
    gzip_types application/json text/css application/javascript;

    location /static/ { root /var/www; expires 30d; add_header Cache-Control "public, immutable"; }

    location / {
        proxy_pass http://node_app;
        proxy_http_version 1.1;
        proxy_set_header Connection "";                        # needed for upstream keepalive
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 60s;
    }

    location /socket.io/ {                                     # WebSockets need the upgrade headers
        proxy_pass http://node_app;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
    }
}
```

**🧪 `trust proxy` in Express**

```js
app.set('trust proxy', 1);     // trust exactly ONE proxy hop in front of the app
```
Without it, behind a proxy:
- `req.ip` is the **proxy's IP**, so rate limiting and logs are wrong.
- `req.protocol` is `http`, so `secure` cookies are not set and redirects are wrong.

With it, Express reads `X-Forwarded-For` and `X-Forwarded-Proto`.

**⚠️ Security:** do **not** set `trust proxy = true` blindly when the app is directly reachable, because clients can then spoof `X-Forwarded-For` to bypass IP rate limits. Specify the **number of hops** or trusted subnets (`'loopback, 10.0.0.0/8'`).

**Also align timeouts:** Node `keepAliveTimeout` must be greater than the proxy's idle timeout (Q65).

**TL;DR:**
Put Nginx or a load balancer in front for TLS, static files, buffering and load balancing. Set `trust proxy` to the correct hop count so `req.ip`, `req.protocol` and secure cookies work, and forward WebSocket upgrade headers.

**Key mappings:**
- `proxy_pass` → forward to Node
- `X-Forwarded-For / Proto` → original client info
- `app.set('trust proxy', n)` → trust n proxy hops
- `Upgrade / Connection headers` → WebSocket proxying
- `upstream keepalive` → fewer new connections

---

## 🔵 **Q98: 🧪 Common JavaScript/Node coding challenges: `memoize`, `curry`, `flatten`, `deepClone`, `groupBy`, `chunk`, `pipe/compose`, `once`.**

**Polished answer:**

**memoize** (cache results per arguments)

```js
const memoize = (fn, keyFn = (...a) => JSON.stringify(a)) => {
  const cache = new Map();
  return function (...args) {
    const key = keyFn(...args);
    if (cache.has(key)) return cache.get(key);
    const result = fn.apply(this, args);
    cache.set(key, result);                       // for async fns this caches the promise (and any rejection; handle if needed)
    return result;
  };
};
const fib = memoize(n => (n < 2 ? n : fib(n - 1) + fib(n - 2)));
```

**curry**

```js
const curry = (fn) => function curried(...args) {
  return args.length >= fn.length ? fn.apply(this, args) : (...more) => curried.apply(this, [...args, ...more]);
};
const add3 = curry((a, b, c) => a + b + c);
add3(1)(2)(3); add3(1, 2)(3); add3(1)(2, 3);     // all 6
```

**flatten (with depth)**

```js
const flatten = (arr, depth = Infinity) =>
  depth < 1 ? arr.slice() : arr.reduce((acc, x) => Array.isArray(x) ? acc.concat(flatten(x, depth - 1)) : (acc.push(x), acc), []);
flatten([1, [2, [3, [4]]]]);    // [1,2,3,4]    (built-in: arr.flat(Infinity))
```

**deepClone (Date, Map, Set, circular references)**

```js
function deepClone(value, seen = new WeakMap()) {
  if (value === null || typeof value !== 'object') return value;
  if (seen.has(value)) return seen.get(value);                         // circular reference guard
  if (value instanceof Date) return new Date(value);
  if (value instanceof RegExp) return new RegExp(value.source, value.flags);
  if (value instanceof Map) { const m = new Map(); seen.set(value, m); value.forEach((v, k) => m.set(deepClone(k, seen), deepClone(v, seen))); return m; }
  if (value instanceof Set) { const s = new Set(); seen.set(value, s); value.forEach(v => s.add(deepClone(v, seen))); return s; }
  const out = Array.isArray(value) ? [] : Object.create(Object.getPrototypeOf(value));
  seen.set(value, out);
  for (const key of Reflect.ownKeys(value)) out[key] = deepClone(value[key], seen);
  return out;
}
// In real code: structuredClone(obj) (cannot clone functions)
```

**groupBy, chunk, unique**

```js
const groupBy = (arr, fn) => arr.reduce((acc, x) => { (acc[fn(x)] ??= []).push(x); return acc; }, {});
groupBy([1.2, 1.8, 2.1], Math.floor);        // { '1': [1.2, 1.8], '2': [2.1] }

const chunk = (arr, size) => Array.from({ length: Math.ceil(arr.length / size) }, (_, i) => arr.slice(i * size, i * size + size));
chunk([1, 2, 3, 4, 5], 2);                   // [[1,2],[3,4],[5]]

const uniqueBy = (arr, fn) => [...new Map(arr.map(x => [fn(x), x])).values()];
```

**pipe / compose (sync and async)**

```js
const pipe = (...fns) => (x) => fns.reduce((v, f) => f(v), x);                      // left to right
const compose = (...fns) => (x) => fns.reduceRight((v, f) => f(v), x);              // right to left
const pipeAsync = (...fns) => (x) => fns.reduce((p, f) => p.then(f), Promise.resolve(x));
pipe(x => x + 1, x => x * 2)(3);             // 8
```

**once, sleep, timeout wrapper**

```js
const once = (fn) => { let called = false, result; return function (...a) { if (!called) { called = true; result = fn.apply(this, a); } return result; }; };
const sleep = (ms) => new Promise(r => setTimeout(r, ms));
const withTimeout = (p, ms) => Promise.race([p, sleep(ms).then(() => { throw new Error('timeout'); })]);
```

**Interview habit:** state edge cases (empty input, circular refs, `this`, async), complexity, and mention the standard-library alternative (`structuredClone`, `flat`, `Object.groupBy`).

**TL;DR:**
Know these utilities cold: closures plus `Map` for memoize, `fn.length` for curry, recursion or `reduce` for flatten, `WeakMap` for circular deep clone, and `reduce` for pipe or compose.

**Key mappings:**
- `fn.length` → declared parameter count (curry)
- `WeakMap seen` → circular-safe cloning
- `reduce / reduceRight` → pipe / compose
- `??=` → assign if nullish (groupBy)
- `structuredClone` → built-in deep copy

---

## 🔵 **Q99: 🎯 Experience question: "Tell me about a production incident you debugged in a Node.js service." How do you structure the answer and what is the troubleshooting playbook?**

**Polished answer:**

**Use the STAR+ structure:** **S**ituation → **T**ask → **A**ction → **R**esult → **L**earnings (prevention).

**Troubleshooting playbook (say this out loud, it shows maturity)**

1. **Detect and triage:** alert or user report. Define the **impact** (who, what, since when). Check recent changes (deploys, config, traffic, dependency outages).
2. **Mitigate first:** roll back, scale out, disable a feature flag, shed load, or fail over. Restoring service comes before finding the root cause.
3. **Gather signals (golden signals):** latency, traffic, errors, saturation. For Node specifically: **event loop lag, heap usage and GC time, CPU per core, active handles, DB pool wait time, open sockets or file descriptors, restarts (OOM kills)**.
4. **Form hypotheses and narrow down:** logs with request IDs, traces to find the slow span, DB slow-query log, metrics correlation.
5. **Reproduce and prove:** staging, load test, heap snapshot, CPU profile or flamegraph (Q38).
6. **Fix and verify:** a small, safe, reviewed change. Canary rollout and watch the metrics.
7. **Postmortem (blameless):** timeline, root cause, contributing factors, what went well and what did not, **action items** (tests, alerts, runbooks, guardrails).

**🧪 Example story (adapt to your experience)**

> **Situation:** At peak traffic our order API's p99 latency jumped from 200 ms to 12 s and pods were restarting every few hours.
> **Task:** Restore stability and find the root cause.
> **Action:** I rolled back the previous deploy to stop the bleeding, but the restarts continued, so it was not the release. Metrics showed heap climbing steadily until OOM kills (`exit 137`), with GC time rising. I enabled heap snapshots through a signal, compared two snapshots, and found a `Map` used as a "temporary cache" keyed by request ID that was never evicted. I replaced it with a bounded LRU with TTL, added a heap-usage alert, and added a load test with a memory-growth assertion to CI.
> **Result:** Memory flattened, p99 returned to 180 ms, no restarts in 3 months.
> **Learning:** Add resource limits and alerts early, and review any in-process cache for bounds.

**Other classic Node incidents to be ready to discuss:** event loop blocked by a sync call or ReDoS, DB connection pool exhaustion (leaked clients that were never `release()`d), unhandled rejection crashing the process, thundering herd after cache expiry, `ECONNRESET` and 502 from keep-alive timeout mismatch (Q65), file descriptor limits, DNS slowness (thread pool, Q12), a slow third-party API with no timeout, and a bad migration locking a table.

**TL;DR:**
Mitigate first, then measure (golden signals plus Node-specific metrics), narrow down with logs, traces and profiles, fix, verify, and write a blameless postmortem with preventive actions.

**Key mappings:**
- `STAR+L` → answer structure with learnings
- `Mitigate before root cause` → restore service first
- `Golden signals` → latency, traffic, errors, saturation
- `Heap snapshot diff` → find leaks
- `Postmortem actions` → prevention, not blame

---

## 🔵 **Q100: ⚡ Rapid-fire round: 40 short Node.js questions you should answer in one or two sentences.**

**Polished answer:**

| # | Question | Crisp answer |
|---|---|---|
| 1 | Is Node.js single-threaded? | JS runs on one main thread, but libuv's thread pool, the OS, worker threads and child processes provide parallelism. |
| 2 | What is the REPL? | Interactive shell (`node`) to evaluate JS, with `_` as the last result and `.help` commands. |
| 3 | Global vs local npm install? | Global (`-g`) installs CLIs on your PATH. Local goes into the project's `node_modules`. Prefer local plus `npx`. |
| 4 | `dependencies` vs `devDependencies`? | Runtime vs build and test only (Q14). |
| 5 | What does `npm ci` do? | Clean, exact install from the lockfile, failing if it is out of sync. Used in CI. |
| 6 | `require` vs `import`? | CommonJS (sync, dynamic) vs ES modules (static, async, live bindings) (Q5). |
| 7 | What is `package-lock.json`? | Exact resolved dependency tree with integrity hashes for reproducible installs. |
| 8 | `nextTick` vs `setImmediate`? | `nextTick` runs right after the current operation (before promises). `setImmediate` runs in the check phase of the next loop iteration. |
| 9 | What is an error-first callback? | A callback whose first argument is the error (`null` on success). |
| 10 | What is callback hell? | Deeply nested callbacks. Fix with promises or async/await. |
| 11 | What is middleware? | A `(req, res, next)` function in the request pipeline (Q6). |
| 12 | How do you get the request body in Express? | `express.json()` or `express.urlencoded()` populate `req.body`. |
| 13 | `req.params` vs `req.query` vs `req.body`? | Path variables, query string, and payload. |
| 14 | `res.send` vs `res.json` vs `res.end`? | `send` infers type, `json` serialises and sets the JSON header, `end` ends the response without data processing. |
| 15 | What are streams? | Chunked data processing that saves memory (Q7). |
| 16 | What is a Buffer? | Raw binary data allocated outside the V8 heap (Q69). |
| 17 | What is `process.env`? | Object of environment variables (strings). |
| 18 | `process.exit` vs `process.exitCode`? | Immediate termination vs graceful exit after the loop drains (Q27). |
| 19 | What is `__dirname`? | Directory of the current CJS file (use `import.meta.dirname` or `fileURLToPath` in ESM). |
| 20 | What is `module.exports`? | The object returned by `require` for a module (Q42). |
| 21 | What is the event loop? | The mechanism that runs queued callbacks when the stack is empty (Q2). |
| 22 | What is libuv? | The C library providing the event loop, async I/O and the thread pool. |
| 23 | What is a zombie or orphan process, and how to avoid it? | A child left running after its parent dies. Handle signals and kill children on exit. |
| 24 | What is clustering? | Running multiple Node processes sharing a port to use all cores (Q11). |
| 25 | How do you handle uncaught exceptions? | Log, close gracefully, exit, and let the supervisor restart (Q8). |
| 26 | What is `EventEmitter`? | Built-in pub/sub base class (Q9). |
| 27 | What is JWT? | A signed, self-contained token (header.payload.signature). Signed, not encrypted (Q10). |
| 28 | What is CORS? | Browser mechanism to allow cross-origin requests via response headers (Q77). |
| 29 | What is CSRF? | Forged cross-site requests using the victim's cookies. Mitigate with SameSite and tokens. |
| 30 | What is XSS? | Injecting scripts into pages. Mitigate with output escaping, CSP and httpOnly cookies. |
| 31 | What is rate limiting? | Capping requests per client per time window (Q49). |
| 32 | What is a promise? | An object representing the future result of an async operation (pending, fulfilled, rejected). |
| 33 | `Promise.all` vs `allSettled`? | Fail-fast vs wait for all outcomes (Q13). |
| 34 | What is the thread pool size by default? | 4 (`UV_THREADPOOL_SIZE`) (Q12). |
| 35 | What is `nodemon`? | Dev tool that restarts the app on file changes (`node --watch` is a built-in alternative). |
| 36 | What is PM2? | Process manager with clustering, restarts and log management (Q23). |
| 37 | What is a memory leak in Node? | Objects that stay reachable but unused, growing the heap (Q16). |
| 38 | What is `async_hooks / AsyncLocalStorage`? | Tracks async context, e.g. per-request data (Q40). |
| 39 | What is the difference between `fork` and `spawn`? | `fork` starts a Node process with an IPC channel. `spawn` starts any command with streams (Q71). |
| 40 | How do you make Node secure by default? | Validate input, use Helmet, parameterised queries, rate limits, updated dependencies, least privilege and no secrets in code (Q22). |

**TL;DR:**
Short, accurate answers with a pointer to depth (for example "...and here is the nuance") show strong fundamentals. Practise saying each in about 20 seconds.

**Key mappings:**
- `Single-threaded JS` → one main thread, many helpers
- `nextTick > promises > timers > immediate` → ordering memory aid
- `401/403, 429, 502` → common status codes to know
- `Streams + backpressure` → memory-safe I/O
- `Idempotency, timeouts, graceful shutdown` → production-readiness trio

---

# ✅ **Study Plan Suggestion**

| Week | Focus | Questions |
|---|---|---|
| 1 | Core runtime and async | Q1 - Q10, Q51, Q100 |
| 2 | Practical backend skills | Q11 - Q25 |
| 3 | Depth, patterns, coding | Q26 - Q50 (write the coding answers from memory) |
| 4 | Advanced and design | Q51 - Q100 (pick 3 system designs and practise aloud) |

> 💡 **Final interview tips**
> 1. Start with a **one-line definition**, then **go deeper** only as the interviewer wants.
> 2. For coding: clarify requirements, state edge cases, talk through complexity, then code.
> 3. Always mention **trade-offs** (e.g. cache vs consistency, JWT vs session).
> 4. Connect answers to **real experience** (Q99 style).
> 5. Verify version-specific features (LTS) before claiming them.

**🏁 End of file: 100 questions complete. Good luck!**
