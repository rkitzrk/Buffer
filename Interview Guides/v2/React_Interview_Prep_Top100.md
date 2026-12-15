# **⚛️ React.js — SDE Interview Prep (Top 100 Questions)**

**Target:** SDE / Frontend / Full-stack interviews  |  **Stack assumed:** Modern React (18 / 19), function components + Hooks, JavaScript (with a few TypeScript notes)

---

## **📖 How to read this file**

| Marker | Meaning |
|---|---|
| 🔵 **Polished answer** | Interview-ready explanation, with code where it helps |
| 🟢 **TL;DR** | 1-3 line version you can say out loud in the first 30 seconds |
| 🟠 **Key mappings** | Quick "concept → meaning / equivalent" cheat sheet |
| 🔴 **Pitfall** | Common mistake interviewers love to probe |
| 💡 **Pro tip** | Extra points answer |

## **🗂️ Structure (no question repeats across sections)**

| Section | Questions | Focus |
|---|---|---|
| **Part 1 — Top 10** | Q1 – Q10 | Must-know fundamentals (asked in almost every interview) |
| **Part 2 — Next 15** | Q11 – Q25 | Core hooks, patterns, routing, performance basics |
| **Part 3 — Next 25** | Q26 – Q50 | Modern React, rendering model, state mgmt, testing, security |
| **Part 4 — Next 50** | Q51 – Q100 | Machine-coding rounds, utility hooks, advanced concepts, system design |

---
---

# **🏆 PART 1 — TOP 10 MOST IMPORTANT QUESTIONS**

---

### **Q1: What is the Virtual DOM, how does React's reconciliation (diffing) work, and what is Fiber?**

**🔵 Polished answer:**

The **Virtual DOM (VDOM)** is a lightweight JavaScript object tree that *describes* what the UI should look like. JSX such as `<h1>Hi</h1>` compiles to a call that creates a plain object (a **React element**), not a real DOM node.

When state or props change, React:

1. **Renders** the component again, producing a *new* element tree.
2. **Diffs** the new tree against the previous one. This is **reconciliation**.
3. **Commits** only the minimal set of changes to the real DOM, in one batch.

A generic tree diff is O(n³). React makes it **O(n)** using two heuristics:

- **Elements of different types produce different trees.** If `<div>` becomes `<span>`, or `<A/>` becomes `<B/>`, React destroys the old subtree (state lost) and builds a new one.
- **Keys** tell React which children in a list are "the same" across renders.

**Fiber** (React 16+) is the reimplementation of the reconciler. Each element gets a **fiber node**, a JS object with `child`, `sibling`, `return` pointers, plus `memoizedState`, `pendingProps`, `lanes` (priority). Because work is split into small units on a linked structure instead of a recursive call stack, React can **pause, resume, prioritize and abandon** rendering. That is what makes concurrent features (`useTransition`, Suspense) possible.

Two phases:

| Phase | What happens | Can be interrupted? |
|---|---|---|
| **Render phase** | Call components, build the work-in-progress fiber tree, diff | ✅ Yes (must be pure) |
| **Commit phase** | Mutate DOM, run layout effects, then passive effects | ❌ No (synchronous) |

React keeps two trees (**current** and **workInProgress**, "double buffering") and swaps the pointer at commit.

```jsx
// What JSX really becomes (simplified output of createElement / jsx())
const element = {
  type: "button",
  props: { className: "btn", children: "Click" },
  key: null,
  ref: null,
};
```

🔴 **Pitfall:** Saying "the Virtual DOM makes React fast" is incomplete. Hand-tuned direct DOM updates can be faster. The VDOM's value is a **declarative model with good-enough performance by default**.

**🟢 TL;DR:** VDOM = JS description of the UI. React re-renders, diffs old vs new tree with O(n) heuristics (type + key), and commits minimal DOM changes. Fiber is the interruptible linked-node architecture that powers it.

**🟠 Key mappings:**
- **React element** → plain object `{type, props, key, ref}`
- **Reconciliation** → diffing algorithm (compare by type, then key)
- **Render phase** → pure, interruptible, no side effects
- **Commit phase** → synchronous DOM mutation + effects
- **Fiber** → unit of work + data structure for scheduling/priorities
- **Different type** → unmount + remount (state lost)

---

### **Q2: What is the difference between props and state? Explain one-way data flow and "lifting state up".**

**🔵 Polished answer:**

| | **Props** | **State** |
|---|---|---|
| Owned by | Parent (passed in) | The component itself |
| Mutable by the component? | ❌ Read-only | ✅ Via setter (`setState`) |
| Triggers re-render when changed? | ✅ (when parent re-renders with new values) | ✅ |
| Purpose | Configure a component / pass data and callbacks down | Remember data that changes over time |

**One-way (unidirectional) data flow:** data flows **down** the tree through props; **events flow up** through callbacks. This makes data changes traceable: you can always find the single owner of a piece of state.

**Lifting state up:** when two sibling components need the same data, move the state to their **closest common ancestor** and pass it down as props (plus a setter callback).

```jsx
function Parent() {
  const [celsius, setCelsius] = React.useState(0);       // single source of truth
  return (
    <>
      <CelsiusInput value={celsius} onChange={setCelsius} />
      <FahrenheitInput value={celsius * 9 / 5 + 32}
                       onChange={(f) => setCelsius((f - 32) * 5 / 9)} />
    </>
  );
}

function CelsiusInput({ value, onChange }) {
  return <input type="number" value={value}
                onChange={(e) => onChange(Number(e.target.value))} />;
}
```

🔴 **Pitfall:** Never mutate props (`props.user.name = "x"`). Also avoid copying props into state (`useState(props.value)`) unless you intentionally want an *initial* value only. The copy will not update when the prop changes.

💡 **Pro tip:** If lifting causes deep prop drilling, reach for composition (`children`), then Context, then a state library.

**🟢 TL;DR:** Props = inputs from the parent (read-only). State = the component's own memory. Data flows down, events flow up. Share state by lifting it to the nearest common parent.

**🟠 Key mappings:**
- **Props** → function arguments
- **State** → local variables that survive renders and trigger re-renders
- **Callback prop** → how a child talks to a parent
- **Lifting state up** → single source of truth in common ancestor

---

### **Q3: How does `useState` work? Explain batching, functional updates, and why state must be treated as immutable.**

**🔵 Polished answer:**

`useState(initial)` returns `[value, setValue]`. React stores the value **outside your function** (in the component's fiber, in a per-hook linked list), so it survives re-renders. Calling `setValue` **schedules** a re-render; it does *not* change the variable in the current render.

**State is a snapshot.** Inside one render, `count` is a constant:

```jsx
function Counter() {
  const [count, setCount] = React.useState(0);

  function handleClick() {
    setCount(count + 1);
    setCount(count + 1);
    setCount(count + 1);
    console.log(count);        // still 0 (snapshot)
  }                            // final count = 1, not 3
  return <button onClick={handleClick}>{count}</button>;
}
```

**Functional updates** read the *latest queued* value, which fixes this:

```jsx
setCount(c => c + 1);
setCount(c => c + 1);
setCount(c => c + 1);   // final count = 3
```

**Batching:** React groups multiple state updates in the same tick into **one re-render**. Since **React 18** this is *automatic* everywhere (event handlers, `setTimeout`, promises, native events). In React 17 it only applied inside React event handlers.

**Immutability:** React decides whether to re-render using `Object.is(oldState, newState)`. If you mutate and set the same reference, React bails out and the UI does not update.

```jsx
// ❌ Mutation: same reference, no re-render
user.name = "Asha";
setUser(user);

// ✅ New object / array
setUser({ ...user, name: "Asha" });
setItems(prev => [...prev, newItem]);                 // add
setItems(prev => prev.filter(i => i.id !== id));      // remove
setItems(prev => prev.map(i => i.id === id ? { ...i, done: true } : i)); // update
```

**Lazy initialization:** pass a function for expensive initial values so it runs only once: `useState(() => JSON.parse(localStorage.getItem("x")))`.

🔴 **Pitfall:** `useState` setters **replace**, they do not merge (unlike `this.setState` in classes). When state is an object you must spread the old fields.

**🟢 TL;DR:** `useState` stores a snapshot in the fiber; setters schedule a re-render. Use functional updates when the next value depends on the previous. Never mutate, always create new references. React 18 batches all updates automatically.

**🟠 Key mappings:**
- **`setX(v)`** → "schedule re-render with v"
- **`setX(prev => ...)`** → safe when the new value depends on the old
- **`useState(() => ...)`** → lazy initializer (runs once)
- **`Object.is`** → equality check deciding whether to re-render
- **Batching** → many `setState` calls = one render

---

### **Q4: Explain `useEffect`: dependency array, cleanup function, and how it maps to class lifecycle methods.**

**🔵 Polished answer:**

`useEffect(setup, deps)` runs **after the browser has painted**, to synchronize a component with something *outside* React (network, subscriptions, timers, DOM APIs, third-party widgets).

| Dependency array | When it runs |
|---|---|
| *omitted* | After **every** render |
| `[]` | Once after mount (and cleanup on unmount) |
| `[a, b]` | After mount and whenever `a` or `b` changed (compared with `Object.is`) |

**Cleanup:** the function you return runs **before the next effect run** and **on unmount**. Use it to unsubscribe, clear timers, abort requests.

```jsx
function ChatRoom({ roomId }) {
  React.useEffect(() => {
    const conn = createConnection(roomId);
    conn.connect();                       // setup
    return () => conn.disconnect();       // cleanup (runs when roomId changes or on unmount)
  }, [roomId]);                           // re-sync when roomId changes
}
```

**Lifecycle mapping (but think "synchronization", not "lifecycle"):**

| Class method | Hook equivalent |
|---|---|
| `componentDidMount` | `useEffect(fn, [])` |
| `componentDidUpdate` | `useEffect(fn, [dep])` |
| `componentWillUnmount` | cleanup returned from `useEffect` |
| `getDerivedStateFromProps` | compute during render (or `key`) |
| `shouldComponentUpdate` | `React.memo` |

**Strict Mode (dev only):** React mounts, unmounts, and re-mounts each component once to expose missing cleanups. If your effect breaks on this double run, your cleanup is wrong.

🔴 **Pitfalls:**
- Lying about dependencies (omitting values used inside) causes **stale closures**.
- Putting objects/functions created in render into deps makes the effect run every time.
- Making the effect callback `async` directly (it must return a cleanup function or nothing, not a Promise). Define an inner `async` function instead.

**🟢 TL;DR:** `useEffect` syncs with external systems after paint. Deps decide when it re-runs; the returned cleanup runs before re-run and on unmount. List every reactive value you use in the deps.

**🟠 Key mappings:**
- **`[]`** → mount only
- **no array** → every render
- **return fn** → cleanup
- **Strict Mode double-invoke** → cleanup correctness test
- **`useEffect`** → after paint (async) vs **`useLayoutEffect`** → before paint (sync)

---

### **Q5: Why are `key`s needed in lists, and why is using the array index as a key a bad idea?**

**🔵 Polished answer:**

`key` is a stable identity for an element **among its siblings**. During reconciliation React matches old and new children by key, so it can **reuse, reorder, insert, or delete** the right DOM nodes and keep each item's **state** attached to the right item.

```jsx
{todos.map(todo => <TodoItem key={todo.id} todo={todo} />)}
```

**Why index keys are dangerous:** if the list is reordered, filtered, or has items inserted/removed at the top, the index → item mapping shifts. React then thinks item at index 0 is "the same" component and reuses its state and DOM for different data.

```jsx
// ❌ Bug demo: uncontrolled inputs inside items
{items.map((item, i) => (
  <li key={i}><input defaultValue={item.text} /></li>
))}
// Delete the first item: the remaining inputs keep the *wrong* typed text
// because React reuses DOM nodes by index.
```

**Rules for good keys:**
- **Unique among siblings** (not globally unique).
- **Stable** across renders: do not use `Math.random()` (forces remount every render).
- Use database IDs or a generated id stored with the data.
- Index is acceptable only if the list is **static**, never reordered/filtered, and items have no state.

**Bonus trick:** changing a component's `key` **forces a full remount**, a clean way to reset state (e.g. `<Profile key={userId} />`).

Keys are **not passed as props**; `props.key` is `undefined`.

**🟢 TL;DR:** Keys give list items a stable identity so React can correctly reuse/move/remove DOM and state. Use unique stable IDs, not indexes (unless the list is static) and never random values.

**🟠 Key mappings:**
- **key** → identity among siblings
- **Index key + reorder** → state/DOM mismatch bugs
- **`Math.random()` key** → remount every render (slow, loses focus)
- **Changing key** → reset component state

---

### **Q6: What are the Rules of Hooks and why do they exist?**

**🔵 Polished answer:**

**Two rules:**

1. **Call hooks only at the top level**: not inside loops, conditions, nested functions, or after an early `return`.
2. **Call hooks only from React function components or custom hooks** (names starting with `use`), never from regular JS functions or class components.

**Why:** React doesn't identify hooks by name; it identifies them by **call order**. Internally each component's fiber has a **linked list of hook slots**. On every render React walks that list in order: 1st `useState` call ↔ 1st slot, 2nd call ↔ 2nd slot, and so on. If a hook is skipped conditionally, all later hooks shift and read the wrong state.

```jsx
// ❌ Breaks order when `isLoggedIn` changes
function Bad({ isLoggedIn }) {
  if (isLoggedIn) {
    const [name, setName] = useState("");   // slot 0 only sometimes
  }
  const [count, setCount] = useState(0);    // slot 0 or 1: mismatch!
}

// ✅ Put the condition INSIDE the hook or the JSX
function Good({ isLoggedIn }) {
  const [name, setName] = useState("");
  const [count, setCount] = useState(0);
  useEffect(() => {
    if (isLoggedIn) { /* ... */ }
  }, [isLoggedIn]);
  return isLoggedIn ? <p>{name}</p> : null;
}
```

Enforce with `eslint-plugin-react-hooks` (`rules-of-hooks` and `exhaustive-deps`).

💡 **Exception in React 19:** the `use()` API *can* be called conditionally, since it does not rely on a slot in the same way.

**🟢 TL;DR:** Hooks must run in the same order every render, so call them only at the top level of components/custom hooks. React tracks hooks by call order in a per-fiber linked list.

**🟠 Key mappings:**
- **Hook identity** → position in call order
- **Conditional hook** → shifted slots → wrong state
- **`use` prefix** → lets linter enforce the rules
- **`exhaustive-deps`** → catches missing effect dependencies

---

### **Q7: When does a component re-render, and how do you prevent unnecessary re-renders (`React.memo`, `useMemo`, `useCallback`)?**

**🔵 Polished answer:**

**A component re-renders when:**
1. Its **own state** changes (`setState` / `dispatch`).
2. Its **parent re-renders** (even if props are identical; children re-render by default).
3. A **Context** it consumes changes value.
4. (A hook it uses, like `useSyncExternalStore`, notifies a change.)

Props changing is *not* itself a trigger; the parent re-rendering is.

**Tools:**

| Tool | What it does |
|---|---|
| `React.memo(Comp)` | Skips re-render if props are **shallow-equal** to last time |
| `useMemo(fn, deps)` | Caches an **expensive computed value** (or a stable object/array reference) |
| `useCallback(fn, deps)` | Caches a **function reference** (`useMemo(() => fn, deps)`) |

`useCallback`/`useMemo` matter **only when the reference is consumed by something that compares by reference**: a `React.memo` child, another hook's dependency array, or a Context value.

```jsx
const Child = React.memo(function Child({ onSelect, items }) {
  console.log("Child render");
  return items.map(i => <button key={i} onClick={() => onSelect(i)}>{i}</button>);
});

function Parent() {
  const [count, setCount] = React.useState(0);
  const items = React.useMemo(() => ["a", "b", "c"], []);              // stable array
  const onSelect = React.useCallback((id) => console.log(id), []);     // stable fn

  return (
    <>
      <button onClick={() => setCount(c => c + 1)}>Parent clicks: {count}</button>
      <Child items={items} onSelect={onSelect} />   {/* does NOT re-render on count change */}
    </>
  );
}
```

**Cheaper fixes to try first (before memoizing):**
- **Move state down** into the smaller component that needs it.
- **Lift content up** / pass `children`: `children` elements created by a parent are not re-created when the wrapper's state changes.
- Split Context, virtualize long lists.

🔴 **Pitfalls:**
- Memoizing everything adds overhead and complexity; **measure first** with React DevTools Profiler.
- `React.memo` is useless if you pass a fresh inline object/function each time.
- Memoization is a *performance hint*, not a semantic guarantee.

💡 **React Compiler** (React 19 era) can auto-memoize, reducing manual `useMemo`/`useCallback`.

**🟢 TL;DR:** Re-render happens on own state change, parent re-render, or context change. Use `React.memo` + stable props (`useCallback`/`useMemo`) to skip work, but first try restructuring state and always profile.

**🟠 Key mappings:**
- **`React.memo`** → memoize a *component* (shallow props compare)
- **`useMemo`** → memoize a *value*
- **`useCallback`** → memoize a *function*
- **Parent re-render** → children re-render by default
- **Inline `{}` / `() => {}`** → new reference each render

---

### **Q8: What is the difference between controlled and uncontrolled components?**

**🔵 Polished answer:**

| | **Controlled** | **Uncontrolled** |
|---|---|---|
| Source of truth | **React state** | **The DOM** itself |
| Read value | From state | Via `ref` (`ref.current.value`) or `FormData` on submit |
| Set value | `value` + `onChange` | `defaultValue` |
| Validate on each keystroke | ✅ Easy | ❌ Harder |
| Re-renders per keystroke | Yes | No |
| Good for | Live validation, dependent fields, formatting | Simple forms, file inputs, integrating non-React code, performance-sensitive big forms |

```jsx
// Controlled
function Controlled() {
  const [email, setEmail] = React.useState("");
  return (
    <input value={email} onChange={(e) => setEmail(e.target.value.toLowerCase())} />
  );
}

// Uncontrolled
function Uncontrolled() {
  const inputRef = React.useRef(null);
  const onSubmit = (e) => {
    e.preventDefault();
    alert(inputRef.current.value);
  };
  return (
    <form onSubmit={onSubmit}>
      <input ref={inputRef} defaultValue="hello" />
      <button>Submit</button>
    </form>
  );
}
```

`<input type="file" />` is **always uncontrolled** (value is read-only in JS).

🔴 **Pitfalls:**
- Setting `value` without `onChange` makes the input read-only (React warns).
- Switching an input from uncontrolled to controlled (`value` going from `undefined` to a string) triggers a warning. Initialize state with `""`, not `undefined`.

💡 Libraries like **React Hook Form** use uncontrolled inputs + refs to avoid re-rendering the whole form on each keystroke.

**🟢 TL;DR:** Controlled = React state drives the input (`value` + `onChange`). Uncontrolled = DOM holds the value, read it with a ref. Controlled for live logic, uncontrolled for simplicity/performance.

**🟠 Key mappings:**
- **`value`/`onChange`** → controlled
- **`defaultValue`/`ref`** → uncontrolled
- **`type="file"`** → always uncontrolled
- **React Hook Form** → uncontrolled by default

---

### **Q9: What is the Context API, what problem does it solve, and what are its performance pitfalls?**

**🔵 Polished answer:**

**Problem:** *prop drilling*: passing props through many intermediate components that do not use them.

**Context** lets a provider expose a value to **any descendant**, which reads it with `useContext`, without threading props.

```jsx
const ThemeContext = React.createContext("light");     // default used when no Provider

function App() {
  const [theme, setTheme] = React.useState("dark");
  const value = React.useMemo(() => ({ theme, setTheme }), [theme]);  // stable reference
  return (
    <ThemeContext.Provider value={value}>
      <Page />
    </ThemeContext.Provider>
  );
}

function Toggle() {
  const { theme, setTheme } = React.useContext(ThemeContext);
  return <button onClick={() => setTheme(t => t === "dark" ? "light" : "dark")}>{theme}</button>;
}
```

**Performance pitfalls:**
1. **Every consumer re-renders when the context value changes** (compared by `Object.is`), and `React.memo` on a consumer *cannot* block it.
2. **Creating a new object in `value={{...}}` every render** makes all consumers re-render whenever the provider re-renders. Memoize it.
3. **One giant context** with unrelated data (user + theme + cart) means any change re-renders everyone. **Split contexts** by concern, or split *state* and *dispatch* into separate contexts.

**When to use:** low-frequency global data: theme, locale, auth user, feature flags. **Not ideal** for high-frequency updates (mouse position, form typing, big lists). Use a store with selectors (Zustand, Redux, `useSyncExternalStore`) instead.

💡 Context is **not** a state management library by itself. It is a *transport* for values; the state still lives in `useState`/`useReducer`.

**🟢 TL;DR:** Context removes prop drilling by broadcasting a value to all descendants. Memoize the provider value, split contexts, and avoid it for fast-changing state, since every consumer re-renders on any change.

**🟠 Key mappings:**
- **`createContext`** → create channel
- **`Provider value`** → broadcast
- **`useContext`** → subscribe
- **New object each render** → all consumers re-render
- **Split state/dispatch contexts** → fewer re-renders

---

### **Q10: What is a stale closure in React hooks, and how do you fix it?**

**🔵 Polished answer:**

Every render creates **new** functions that close over **that render's** props and state (the "snapshot"). A **stale closure** occurs when an old function (inside `setInterval`, an event listener, a `useEffect` with missing deps, or a memoized callback) keeps using values from an **earlier render**.

```jsx
// ❌ Bug: count is always 0 inside the interval
function Counter() {
  const [count, setCount] = React.useState(0);

  React.useEffect(() => {
    const id = setInterval(() => {
      setCount(count + 1);           // captured count = 0 forever
    }, 1000);
    return () => clearInterval(id);
  }, []);                            // empty deps: effect closed over first render

  return <h1>{count}</h1>;           // sticks at 1
}
```

**Fixes (choose by situation):**

```jsx
// 1) Functional update: does not need the current value in the closure
setCount(c => c + 1);

// 2) Add the dependency (effect re-subscribes when it changes)
useEffect(() => {
  const id = setInterval(() => setCount(count + 1), 1000);
  return () => clearInterval(id);
}, [count]);

// 3) Ref holding the latest value (when you must not re-subscribe)
const countRef = useRef(count);
useEffect(() => { countRef.current = count; });
useEffect(() => {
  const id = setInterval(() => console.log(countRef.current), 1000);
  return () => clearInterval(id);
}, []);

// 4) useEffectEvent (React 19.2+): reads latest props/state without becoming a dependency
```

**Rule of thumb:** follow `exhaustive-deps`. If adding a dependency causes unwanted re-runs, restructure (functional update, `useReducer`, ref, `useEffectEvent`) rather than silencing the linter.

**🟢 TL;DR:** A stale closure is a function that remembers old render values. Fix with functional state updates, correct dependency arrays, or a ref that always holds the latest value.

**🟠 Key mappings:**
- **Render = snapshot** → each render has its own `props`/`state`
- **Empty deps + using state** → stale closure
- **`setX(prev => ...)`** → fix for state updates
- **`useRef` latest-value pattern** → fix for long-lived callbacks
- **`useEffectEvent`** → non-reactive "event" logic inside effects

---
---

# **🥈 PART 2 — QUESTIONS 11 to 25 (Continuation after Top 10)**

---

### **Q11: What are custom hooks? Write `useDebounce` and `useFetch`.**

**🔵 Polished answer:**

A **custom hook** is a JavaScript function whose name starts with `use` and that calls other hooks. It lets you **reuse stateful logic** (not state itself: each call gets its own independent state) across components.

```jsx
// useDebounce: returns a value that only updates after `delay` ms of no change
function useDebounce(value, delay = 300) {
  const [debounced, setDebounced] = React.useState(value);

  React.useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(id);        // cancel on every change
  }, [value, delay]);

  return debounced;
}

// useFetch: loading / error / data with abort handling
function useFetch(url) {
  const [state, setState] = React.useState({ data: null, loading: true, error: null });

  React.useEffect(() => {
    const controller = new AbortController();
    setState({ data: null, loading: true, error: null });

    fetch(url, { signal: controller.signal })
      .then(res => {
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        return res.json();
      })
      .then(data => setState({ data, loading: false, error: null }))
      .catch(err => {
        if (err.name !== "AbortError")
          setState({ data: null, loading: false, error: err });
      });

    return () => controller.abort();       // prevents race conditions + leaks
  }, [url]);

  return state;
}

// Usage
function Search() {
  const [q, setQ] = React.useState("");
  const debouncedQ = useDebounce(q, 400);
  const { data, loading } = useFetch(`/api/search?q=${encodeURIComponent(debouncedQ)}`);
  return (
    <>
      <input value={q} onChange={e => setQ(e.target.value)} />
      {loading ? "Loading..." : <pre>{JSON.stringify(data)}</pre>}
    </>
  );
}
```

**Good custom hook design:** single responsibility, return a stable API, accept config as args, clean up side effects, document dependencies.

**🟢 TL;DR:** Custom hooks = `use*` functions composing built-in hooks to share logic. State is per-call, not shared.

**🟠 Key mappings:**
- **Custom hook** → reusable logic, not reusable state
- **`useDebounce`** → `setTimeout` + cleanup in `useEffect`
- **`useFetch`** → `AbortController` + loading/error/data
- **Replaces** → HOCs and render props for logic reuse

---

### **Q12: What is `useRef`? When do you use it, and what is `forwardRef`?**

**🔵 Polished answer:**

`useRef(initial)` returns a **mutable object** `{ current: initial }` that persists for the component's lifetime. **Changing `ref.current` does NOT trigger a re-render.**

**Two main uses:**
1. **Access a DOM node** (focus, scroll, measure, play video).
2. **Store a mutable value** that should persist across renders without re-rendering: timer IDs, previous values, latest-callback, "is mounted" flags.

```jsx
function SearchBox() {
  const inputRef = React.useRef(null);
  const renders = React.useRef(0);
  renders.current += 1;                 // doesn't cause a re-render

  return (
    <>
      <input ref={inputRef} />
      <button onClick={() => inputRef.current.focus()}>Focus</button>
    </>
  );
}
```

**Refs on your own components:**
- **React ≤ 18:** function components cannot receive `ref` as a prop; wrap with **`forwardRef`**.
- **React 19:** `ref` is just a **normal prop**, and `forwardRef` is no longer required.

```jsx
// React 18
const FancyInput = React.forwardRef(function FancyInput(props, ref) {
  return <input ref={ref} className="fancy" {...props} />;
});

// React 19
function FancyInput({ ref, ...props }) {
  return <input ref={ref} className="fancy" {...props} />;
}
```

**Ref vs State:**

| | `useRef` | `useState` |
|---|---|---|
| Re-render on change | ❌ | ✅ |
| Value read during render | Avoid (not reactive) | ✅ |
| Typical use | DOM, timers, previous value | UI-visible data |

🔴 **Pitfall:** Do not read or write `ref.current` during rendering (except lazy init); do it in effects/event handlers.

**🟢 TL;DR:** `useRef` gives a stable mutable box that doesn't cause re-renders: use it for DOM access and non-UI values. `forwardRef` (pre-19) passes a ref through a component to an inner element.

**🟠 Key mappings:**
- **`ref.current`** → DOM node or any mutable value
- **Ref change** → no re-render
- **`forwardRef`** → expose inner DOM node (React 18)
- **React 19** → `ref` is a regular prop

---

### **Q13: `useState` vs `useReducer`: when to use which? (Include a coding example.)**

**🔵 Polished answer:**

`useReducer(reducer, initialState)` returns `[state, dispatch]`. State changes happen by dispatching **actions** to a **pure reducer** `(state, action) => newState`.

| Use `useState` when | Use `useReducer` when |
|---|---|
| Independent, simple values | Multiple sub-values that change together |
| Simple transitions | Next state depends on complex logic / previous state |
| Few update sites | Many places update the same state (centralized logic) |
| | You want easy unit-testing of transitions, or to pass a stable `dispatch` down (it never changes identity) |

```jsx
const initial = { items: [], filter: "all" };

function reducer(state, action) {
  switch (action.type) {
    case "add":
      return { ...state, items: [...state.items, { id: Date.now(), text: action.text, done: false }] };
    case "toggle":
      return { ...state, items: state.items.map(i => i.id === action.id ? { ...i, done: !i.done } : i) };
    case "remove":
      return { ...state, items: state.items.filter(i => i.id !== action.id) };
    case "filter":
      return { ...state, filter: action.filter };
    default:
      throw new Error("Unknown action: " + action.type);
  }
}

function Todos() {
  const [state, dispatch] = React.useReducer(reducer, initial);
  const [text, setText] = React.useState("");

  const visible = state.items.filter(i =>
    state.filter === "all" ? true : state.filter === "done" ? i.done : !i.done);

  return (
    <>
      <input value={text} onChange={e => setText(e.target.value)} />
      <button onClick={() => { dispatch({ type: "add", text }); setText(""); }}>Add</button>
      <ul>
        {visible.map(i => (
          <li key={i.id}>
            <span style={{ textDecoration: i.done ? "line-through" : "none" }}
                  onClick={() => dispatch({ type: "toggle", id: i.id })}>{i.text}</span>
            <button onClick={() => dispatch({ type: "remove", id: i.id })}>x</button>
          </li>
        ))}
      </ul>
    </>
  );
}
```

🔴 **Pitfall:** Reducers must be **pure**: no API calls, no `Date.now()`/random inside (in strict mode reducers run twice). Generate IDs in the event handler and put them in the action.

**🟢 TL;DR:** `useState` for simple state, `useReducer` for complex/related state with many transitions. Reducers are pure functions; `dispatch` is stable.

**🟠 Key mappings:**
- **`dispatch(action)`** → "describe what happened"
- **Reducer** → pure `(state, action) → newState`
- **`useReducer` + Context** → mini Redux
- **Stable `dispatch`** → safe to pass without `useCallback`

---

### **Q14: Class components vs function components: differences and lifecycle mapping.**

**🔵 Polished answer:**

| | **Class** | **Function + Hooks** |
|---|---|---|
| State | `this.state`, `this.setState` (merges) | `useState` / `useReducer` (replaces) |
| Side effects | Lifecycle methods | `useEffect` |
| `this` binding | Needed for handlers | None |
| Logic reuse | HOCs / render props | Custom hooks |
| Code organization | Split by lifecycle | Split by concern |
| Error boundaries | ✅ (`componentDidCatch`) | ❌ (still requires a class) |
| Captures props at render | ❌ Reads `this.props` (latest) | ✅ Closure over render snapshot |

**Lifecycle phases of a class:**
- **Mounting:** `constructor` → `render` → `componentDidMount`
- **Updating:** `shouldComponentUpdate` → `render` → `getSnapshotBeforeUpdate` → `componentDidUpdate`
- **Unmounting:** `componentWillUnmount`
- **Errors:** `getDerivedStateFromError`, `componentDidCatch`

```jsx
// Class
class Timer extends React.Component {
  state = { seconds: 0 };
  componentDidMount() { this.id = setInterval(() => this.setState(s => ({ seconds: s.seconds + 1 })), 1000); }
  componentWillUnmount() { clearInterval(this.id); }
  render() { return <p>{this.state.seconds}</p>; }
}

// Function equivalent
function Timer() {
  const [seconds, setSeconds] = React.useState(0);
  React.useEffect(() => {
    const id = setInterval(() => setSeconds(s => s + 1), 1000);
    return () => clearInterval(id);
  }, []);
  return <p>{seconds}</p>;
}
```

Classes are not deprecated, but all new code is written with function components. Legacy code and Error Boundaries still use classes.

**🟢 TL;DR:** Function components + hooks are the standard: less boilerplate, better logic reuse. Classes remain only for legacy code and error boundaries.

**🟠 Key mappings:**
- **`componentDidMount`** → `useEffect(..., [])`
- **`componentWillUnmount`** → effect cleanup
- **`this.setState` (merge)** → `setState` (replace)
- **`shouldComponentUpdate` / `PureComponent`** → `React.memo`

---

### **Q15: What is JSX? How is it compiled, and what are Fragments?**

**🔵 Polished answer:**

**JSX** is a syntax extension that looks like HTML but is JavaScript. A compiler (Babel/SWC/esbuild) converts it into function calls that return **React elements**.

```jsx
// You write
const el = <Button color="blue" disabled>Save {count}</Button>;

// Classic transform (React < 17)
const el = React.createElement(Button, { color: "blue", disabled: true }, "Save ", count);

// Automatic runtime (React 17+): no need to import React
import { jsx as _jsx } from "react/jsx-runtime";
const el = _jsx(Button, { color: "blue", disabled: true, children: ["Save ", count] });
```

**JSX rules:**
- Return **one root element**: use a **Fragment** `<>...</>` to avoid an extra DOM node.
- Embed JS **expressions** (not statements) in `{}`.
- `className` instead of `class`, `htmlFor` instead of `for`, **camelCase** attributes (`onClick`, `tabIndex`).
- All tags must be **closed** (`<img />`).
- Component names are **Capitalized** (lowercase = DOM tag).
- Style takes an **object**: `style={{ fontSize: 14 }}`.
- JSX **escapes** embedded values by default, which prevents XSS.

**Fragments:**
```jsx
<>                              {/* short syntax: cannot take a key */}
  <td>A</td><td>B</td>
</>
<React.Fragment key={id}>…</React.Fragment>   {/* use when you need a key in a list */}
```

**🟢 TL;DR:** JSX is sugar for `createElement`/`jsx()` calls that produce element objects. Fragments let you group children without adding DOM nodes.

**🟠 Key mappings:**
- **JSX** → `jsx(type, props)` → element object
- **`<>…</>`** → Fragment (no extra DOM node)
- **`class` → `className`**, **`for` → `htmlFor`**
- **`{ }`** → embed JS expression

---

### **Q16: How do you do conditional rendering and list rendering in React?**

**🔵 Polished answer:**

**Conditional rendering** uses plain JavaScript:

```jsx
function Status({ user, items, loading, error }) {
  if (loading) return <Spinner />;                 // 1) early return
  if (error) return <ErrorMsg error={error} />;

  return (
    <div>
      {user ? <Welcome user={user} /> : <Login />}  {/* 2) ternary */}
      {items.length > 0 && <List items={items} />}  {/* 3) && (careful!) */}
      {user?.isAdmin && <AdminPanel />}
    </div>
  );
}
```

🔴 **Pitfall:** `{count && <X />}` renders **`0`** when `count` is `0`. Use `count > 0 && ...` or `!!count && ...`.

Values `null`, `undefined`, `true`, `false` render nothing. Numbers and strings render as text.

**List rendering** uses `map` with stable `key`s:

```jsx
function UserList({ users }) {
  if (!users.length) return <p>No users yet.</p>;
  return (
    <ul>
      {users
        .filter(u => u.active)
        .map(u => <li key={u.id}>{u.name}</li>)}
    </ul>
  );
}
```

**Tips:**
- Prefer **early returns** for loading/error/empty states.
- Extract an **item component** (`<UserRow />`) so you can `memo` it.
- Keep heavy `filter/sort` in `useMemo` if the list is big.
- For hundreds+ of rows, **virtualize** (react-window / react-virtuoso).

**🟢 TL;DR:** Use `if`/ternary/`&&` for conditions (beware `0 &&`), and `map` with stable keys for lists. Handle loading/error/empty with early returns.

**🟠 Key mappings:**
- **Ternary** → either/or UI
- **`&&`** → show-or-nothing (watch out for `0`)
- **`.map` + `key`** → list rendering
- **Long lists** → virtualization

---

### **Q17: How does event handling work in React (synthetic events, delegation, passing arguments)?**

**🔵 Polished answer:**

React wraps native events in a **SyntheticEvent**, a cross-browser wrapper with the same interface (`target`, `preventDefault()`, `stopPropagation()`). Since React 17, React attaches **one listener per event type at the root container** (event delegation) instead of on each element. The event bubbles up to the root, and React dispatches it to the right handlers.

```jsx
function Form() {
  const [name, setName] = React.useState("");

  const handleChange = (e) => setName(e.target.value);

  const handleSubmit = (e) => {
    e.preventDefault();                  // stop the browser's form submit
    console.log("Submitted", name);
  };

  const handleDelete = (id) => (e) => {  // curried handler passing an argument
    console.log("delete", id);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input value={name} onChange={handleChange} />
      <button type="button" onClick={() => handleDelete(5)()}>Delete</button>
      <button onClick={(e) => console.log(e.nativeEvent)}>Native</button>
    </form>
  );
}
```

**Key points:**
- Pass a **function reference** (`onClick={handle}`), **not a call** (`onClick={handle()}` runs on render).
- To pass arguments: `onClick={() => handle(id)}`.
- `onChange` in React fires on **every keystroke** (it maps to the native `input` event).
- Event pooling was **removed in React 17**; you can use `e` asynchronously.
- Capture phase variants: `onClickCapture`.
- `e.stopPropagation()` stops React propagation; use `e.nativeEvent` for the raw event.

**🟢 TL;DR:** React uses synthetic, delegated events attached at the root. Pass function references, call `e.preventDefault()` for forms, and use arrow functions to pass arguments.

**🟠 Key mappings:**
- **SyntheticEvent** → cross-browser wrapper
- **Delegation** → one listener at the root container
- **`onClick={fn}`** ✅ vs **`onClick={fn()}`** ❌
- **`e.nativeEvent`** → underlying DOM event

---

### **Q18: What is code splitting? Explain `React.lazy`, `Suspense`, and dynamic imports.**

**🔵 Polished answer:**

**Code splitting** breaks your bundle into smaller chunks that load **on demand**, reducing the initial download and improving load time (LCP/TTI).

- **`import()`** (dynamic import) returns a Promise and tells the bundler (Webpack/Vite/Rollup) to create a separate chunk.
- **`React.lazy(() => import("./Page"))`** turns it into a component (must be a **default export**).
- **`<Suspense fallback={...}>`** shows a fallback while the chunk loads.

```jsx
import { lazy, Suspense } from "react";
import { BrowserRouter, Routes, Route } from "react-router-dom";

const Dashboard = lazy(() => import("./pages/Dashboard"));
const Settings  = lazy(() => import("./pages/Settings"));

export default function App() {
  return (
    <BrowserRouter>
      <Suspense fallback={<div>Loading page…</div>}>
        <Routes>
          <Route path="/" element={<Dashboard />} />
          <Route path="/settings" element={<Settings />} />
        </Routes>
      </Suspense>
    </BrowserRouter>
  );
}
```

**Where to split:**
1. **Routes** (best ROI)
2. **Heavy, rarely-used components** (rich-text editor, charts, modals)
3. **Heavy libraries** imported on demand (`const { default: html2canvas } = await import("html2canvas")`)

**Best practices:**
- Wrap lazy components in an **Error Boundary** (chunk loading can fail).
- **Prefetch** on hover/idle: `import("./Page")` on `onMouseEnter`.
- Analyze with `webpack-bundle-analyzer` / `vite-bundle-visualizer`.
- Named exports: `lazy(() => import("./X").then(m => ({ default: m.X })))`.

**🟢 TL;DR:** Use `React.lazy` + `import()` + `Suspense` to load code only when needed, especially per route. Add error boundaries and prefetching.

**🟠 Key mappings:**
- **`import()`** → creates a chunk
- **`lazy`** → component from a dynamic import (default export)
- **`Suspense fallback`** → UI while loading
- **Error Boundary** → handles chunk load failure

---

### **Q19: How do you choose a state management approach: local state, Context, Redux (Toolkit), or Zustand?**

**🔵 Polished answer:**

First classify the state:

| State type | Examples | Best tool |
|---|---|---|
| **Local UI state** | Input text, modal open | `useState` / `useReducer` |
| **Shared UI state (small app)** | Theme, auth user | Context |
| **Complex client state** | Cart, multi-step flows, large app | Redux Toolkit / Zustand / Jotai |
| **Server state** | API data, caching, pagination | **React Query / SWR / RTK Query** |
| **URL state** | Filters, page, tab | Router search params |
| **Form state** | Fields, errors | React Hook Form / Formik |

**Redux (Toolkit):** single global store, actions → reducers (pure) → new state; predictable, great DevTools (time-travel), middleware (thunks/sagas). RTK removes boilerplate (`createSlice` + Immer).

**Zustand:** tiny store with hooks, no providers, selector-based subscriptions (fine-grained re-renders).

```jsx
// Zustand
import { create } from "zustand";
const useCart = create((set) => ({
  items: [],
  add: (item) => set((s) => ({ items: [...s.items, item] })),
  clear: () => set({ items: [] }),
}));

function CartCount() {
  const count = useCart((s) => s.items.length);    // re-renders only when count changes
  return <span>{count}</span>;
}
```

**Decision rule:** Start with local state → lift up → Context for low-frequency globals → add a store only when state is shared widely/updated often → use a **server-state library** for API data (don't put it in Redux manually).

**🟢 TL;DR:** Match the tool to the state type: local state by default, Context for rare-changing globals, Redux Toolkit/Zustand for complex client state, React Query for server state.

**🟠 Key mappings:**
- **Server state** → React Query/SWR/RTK Query
- **Global client state** → Redux Toolkit / Zustand
- **Low-frequency global** → Context
- **Selector** → subscribe to a slice → fewer re-renders

---

### **Q20: How does React Router work? Show routes, params, navigation, and a protected route.**

**🔵 Polished answer:**

React Router (v6/v7) maps URLs to components using the History API without full page reloads.

**Core API:** `BrowserRouter`, `Routes`/`Route`, `Link`/`NavLink`, `useNavigate`, `useParams`, `useSearchParams`, `useLocation`, `Outlet` (nested routes), `Navigate` (redirect).

```jsx
import { BrowserRouter, Routes, Route, Link, Navigate, Outlet, useParams, useNavigate } from "react-router-dom";

function RequireAuth({ user }) {
  return user ? <Outlet /> : <Navigate to="/login" replace />;   // protected route wrapper
}

function UserPage() {
  const { id } = useParams();                  // /users/42 → "42"
  const navigate = useNavigate();
  return (
    <>
      <h1>User {id}</h1>
      <button onClick={() => navigate(-1)}>Back</button>
    </>
  );
}

export default function App() {
  const user = useAuth();                      // your auth hook
  return (
    <BrowserRouter>
      <nav><Link to="/">Home</Link> <Link to="/users/42">User 42</Link></nav>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/login" element={<Login />} />
        <Route element={<RequireAuth user={user} />}>
          <Route path="/users/:id" element={<UserPage />} />
          <Route path="/dashboard" element={<Dashboard />} />
        </Route>
        <Route path="*" element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  );
}
```

**Concepts to mention:**
- **Client-side routing**: SPA needs the server to fall back to `index.html` for deep links.
- **Nested routes + `Outlet`** for layouts.
- **Data routers** (`createBrowserRouter`, loaders, actions) fetch data before rendering.
- **`HashRouter`** works without server config; **`BrowserRouter`** gives clean URLs.
- Use `<Link>` not `<a>` (avoids full reload).
- Keep filters/pagination in **search params** for shareable URLs.

**🟢 TL;DR:** React Router renders components based on URL via `Routes/Route`, navigates with `Link`/`useNavigate`, reads params with `useParams`, and protects routes using a wrapper that `Navigate`s when unauthenticated.

**🟠 Key mappings:**
- **`Outlet`** → where nested child route renders
- **`useParams`** → `/:id` values
- **`Navigate`** → declarative redirect
- **`useSearchParams`** → query string state
- **`path="*"`** → 404 route

---

### **Q21: What are Error Boundaries and what do they NOT catch?**

**🔵 Polished answer:**

An **Error Boundary** is a **class component** that catches JavaScript errors thrown **during rendering, in lifecycle methods, and in constructors of its child tree**, logs them, and shows a fallback UI instead of unmounting the whole app (white screen).

```jsx
class ErrorBoundary extends React.Component {
  state = { hasError: false, error: null };

  static getDerivedStateFromError(error) {     // render fallback on next render
    return { hasError: true, error };
  }
  componentDidCatch(error, info) {             // side-effects: logging
    logToService(error, info.componentStack);
  }
  reset = () => this.setState({ hasError: false, error: null });

  render() {
    if (this.state.hasError) {
      return <div><h2>Something went wrong.</h2><button onClick={this.reset}>Retry</button></div>;
    }
    return this.props.children;
  }
}

<ErrorBoundary><Dashboard /></ErrorBoundary>
```

**Does NOT catch:**
- **Event handlers** (use `try/catch`)
- **Asynchronous code** (`setTimeout`, promises, `fetch`)
- **Server-side rendering errors**
- Errors thrown **in the boundary itself**

(In React 18/19 you can rethrow async errors during render, e.g. via `setState(() => { throw err; })`, so a boundary catches them.)

**Practice:** place boundaries at multiple granularities (app-level, route-level, widget-level). Use the **`react-error-boundary`** library for a hook-friendly API (`useErrorBoundary`, `resetKeys`). React 19 adds `onCaughtError` / `onUncaughtError` root options.

**🟢 TL;DR:** Error boundaries are class components with `getDerivedStateFromError` + `componentDidCatch` that catch render-time errors in children and show a fallback. They don't catch event-handler, async, or SSR errors.

**🟠 Key mappings:**
- **`getDerivedStateFromError`** → switch to fallback UI
- **`componentDidCatch`** → log error
- **Event handler error** → needs `try/catch`
- **`react-error-boundary`** → hooks-friendly wrapper

---

### **Q22: Compare Higher-Order Components (HOCs), render props, and custom hooks.**

**🔵 Polished answer:**

All three are **logic-reuse patterns**.

| | **HOC** | **Render prop** | **Custom hook** |
|---|---|---|---|
| Shape | `withX(Component) → NewComponent` | Component takes a function child/prop that returns JSX | `useX()` returns data/handlers |
| Wrapper nesting ("wrapper hell") | ✅ Yes | ✅ Yes | ❌ None |
| Prop name collisions | Possible | Avoided (explicit params) | None |
| TypeScript friendliness | Harder | Medium | Easy |
| Readability | Low–medium | Medium | High |
| Today | Legacy / libs (`connect`, `withRouter`) | Rare | **Preferred** |

```jsx
// HOC
function withLoading(Wrapped) {
  return function WithLoading({ isLoading, ...props }) {
    return isLoading ? <Spinner /> : <Wrapped {...props} />;
  };
}
const UserListWithLoading = withLoading(UserList);

// Render prop
function MouseTracker({ children }) {
  const [pos, setPos] = React.useState({ x: 0, y: 0 });
  return <div onMouseMove={e => setPos({ x: e.clientX, y: e.clientY })}>{children(pos)}</div>;
}
<MouseTracker>{({ x, y }) => <p>{x}, {y}</p>}</MouseTracker>

// Custom hook
function useMouse() {
  const [pos, setPos] = React.useState({ x: 0, y: 0 });
  React.useEffect(() => {
    const h = (e) => setPos({ x: e.clientX, y: e.clientY });
    window.addEventListener("mousemove", h);
    return () => window.removeEventListener("mousemove", h);
  }, []);
  return pos;
}
```

**HOC gotchas:** don't create HOCs inside render (new component type each time → remount); copy statics; forward refs; set `displayName`.

**🟢 TL;DR:** HOCs wrap components, render props inject via function children, hooks share logic directly. Hooks are cleanest and the modern default.

**🟠 Key mappings:**
- **HOC** → `withSomething(Component)`
- **Render prop** → `children(data)`
- **Hook** → `useSomething()`
- **Wrapper hell** → why hooks won

---

### **Q23: `useEffect` vs `useLayoutEffect` vs `useInsertionEffect`: what is the difference?**

**🔵 Polished answer:**

| Hook | Runs | Blocks paint? | Use for |
|---|---|---|---|
| `useEffect` | **After** paint (async) | ❌ | Data fetching, subscriptions, logging |
| `useLayoutEffect` | After DOM mutation, **before** paint (sync) | ✅ | Measuring layout, preventing flicker, positioning tooltips |
| `useInsertionEffect` | Before any DOM mutations / layout effects | ✅ | CSS-in-JS libraries injecting `<style>` |

**Order in a commit:** render → DOM mutation → `useInsertionEffect` → `useLayoutEffect` → **paint** → `useEffect`.

```jsx
function Tooltip({ children, targetRef }) {
  const ref = React.useRef(null);
  const [pos, setPos] = React.useState({ top: 0, left: 0 });

  React.useLayoutEffect(() => {
    const r = targetRef.current.getBoundingClientRect();
    const h = ref.current.offsetHeight;
    setPos({ top: r.top - h - 8, left: r.left });  // runs before paint: no flicker
  }, [targetRef]);

  return <div ref={ref} style={{ position: "fixed", ...pos }}>{children}</div>;
}
```

🔴 **Pitfalls:**
- `useLayoutEffect` **blocks painting**: keep it cheap.
- It **does not run on the server**, so you get an SSR warning. Use `useEffect`, or a guarded `useIsomorphicLayoutEffect`.

**🟢 TL;DR:** `useEffect` is after paint (default). `useLayoutEffect` runs synchronously before paint, for measuring/positioning to avoid flicker. `useInsertionEffect` is for style injection by libraries.

**🟠 Key mappings:**
- **Default** → `useEffect`
- **DOM measure then re-render before paint** → `useLayoutEffect`
- **Inject CSS rules** → `useInsertionEffect`
- **SSR** → layout effects don't run on the server

---

### **Q24: What is your checklist for optimizing React performance?**

**🔵 Polished answer:**

**Rule #1: Measure first** (React DevTools Profiler, Chrome Performance tab, Lighthouse, Web Vitals). Optimize what is *slow*, not what is *suspect*.

**Checklist by category:**

**1. Reduce re-renders**
- Keep state **local / colocated**; avoid putting everything in global state.
- Pass `children` to avoid re-creating static subtrees.
- `React.memo` + stable props (`useCallback`, `useMemo`) for expensive children.
- Split Context; use selectors (Zustand/Redux `useSelector`).

**2. Reduce work per render**
- `useMemo` for expensive calculations.
- **Virtualize** long lists (react-window, TanStack Virtual).
- **Debounce / throttle** rapid input events.
- Use `useTransition` / `useDeferredValue` for heavy updates.

**3. Reduce bundle size / load time**
- **Code split** (routes, heavy components), tree-shaking, avoid large libs (`moment` → `date-fns`/`dayjs`).
- Lazy-load images (`loading="lazy"`), responsive/modern image formats, fonts `display: swap`.
- SSR/SSG/streaming for faster first paint.

**4. Correctness aids**
- Stable, unique `key`s.
- Avoid inline object/array creation for memoized children.
- Avoid unnecessary effects ("derive during render" instead).

**5. Network**
- Cache and dedupe requests (React Query/SWR), prefetch, pagination/infinite queries.

```jsx
// Heavy filter memoized + deferred input
function Products({ items }) {
  const [q, setQ] = React.useState("");
  const deferredQ = React.useDeferredValue(q);
  const filtered = React.useMemo(
    () => items.filter(i => i.name.toLowerCase().includes(deferredQ.toLowerCase())),
    [items, deferredQ]
  );
  return (<><input value={q} onChange={e => setQ(e.target.value)} /><List items={filtered} /></>);
}
```

**🟢 TL;DR:** Profile first, then: colocate state, memoize wisely, virtualize big lists, code-split, defer heavy updates, cache network data.

**🟠 Key mappings:**
- **Too many renders** → colocate / memo / split context
- **Heavy render** → useMemo / virtualization / transitions
- **Big bundle** → lazy + tree-shake
- **Slow network** → caching library + prefetch

---

### **Q25: How do you fetch data correctly in React? Cover race conditions, loading/error states, and React Query.**

**🔵 Polished answer:**

**Naive pattern problems:** no cancellation, **race conditions** (slow earlier response overwrites newer one), no caching, double fetch in Strict Mode, missing loading/error states.

**Correct manual pattern:**

```jsx
function User({ id }) {
  const [state, setState] = React.useState({ status: "loading", data: null, error: null });

  React.useEffect(() => {
    let ignore = false;                          // or AbortController
    const controller = new AbortController();
    setState({ status: "loading", data: null, error: null });

    (async () => {
      try {
        const res = await fetch(`/api/users/${id}`, { signal: controller.signal });
        if (!res.ok) throw new Error("Request failed: " + res.status);
        const data = await res.json();
        if (!ignore) setState({ status: "success", data, error: null });
      } catch (error) {
        if (!ignore && error.name !== "AbortError")
          setState({ status: "error", data: null, error });
      }
    })();

    return () => { ignore = true; controller.abort(); };   // ignore stale responses
  }, [id]);

  if (state.status === "loading") return <Spinner />;
  if (state.status === "error") return <p>{state.error.message}</p>;
  return <h1>{state.data.name}</h1>;
}
```

**Better: use a server-state library (TanStack Query):**

```jsx
import { useQuery, useMutation, useQueryClient } from "@tanstack/react-query";

function User({ id }) {
  const { data, isLoading, error } = useQuery({
    queryKey: ["user", id],
    queryFn: () => fetch(`/api/users/${id}`).then(r => { if (!r.ok) throw new Error("fail"); return r.json(); }),
    staleTime: 60_000,
  });
  const qc = useQueryClient();
  const rename = useMutation({
    mutationFn: (name) => fetch(`/api/users/${id}`, { method: "PATCH", body: JSON.stringify({ name }) }),
    onSuccess: () => qc.invalidateQueries({ queryKey: ["user", id] }),
  });
  if (isLoading) return <Spinner />;
  if (error) return <p>Error</p>;
  return <h1 onClick={() => rename.mutate("New")}>{data.name}</h1>;
}
```

**What libraries give you:** caching, request de-duplication, background refetch, retries, pagination/infinite queries, optimistic updates, devtools.

**Modern alternatives:** **Suspense + `use()`** (React 19), **Server Components** and framework loaders (Next.js, Remix/React Router data APIs).

**🟢 TL;DR:** Handle loading/error, cancel or ignore stale responses (AbortController/ignore flag), and prefer React Query/SWR for caching and dedupe instead of hand-rolled `useEffect` fetching.

**🟠 Key mappings:**
- **Race condition** → `ignore` flag / `AbortController`
- **`queryKey`** → cache identity
- **`staleTime`** → how long data is "fresh"
- **`invalidateQueries`** → refetch after mutation
- **Strict Mode double fetch** → expected in dev; caching lib hides it

---
---

# **🥉 PART 3 — QUESTIONS 26 to 50 (Continuation after Q25)**

---

### **Q26: What are React 18 concurrent features: `useTransition`, `useDeferredValue`, and automatic batching?**

**🔵 Polished answer:**

**Concurrent rendering** means React can prepare a new UI in the background, **interrupt** it if something more urgent arrives (typing, clicking), and only commit when ready. It's opt-in per update, using the APIs below (via `createRoot`).

**1. Automatic batching:** state updates in timeouts, promises and native handlers are grouped into one render.

**2. `useTransition`:** mark a state update as **non-urgent**.

```jsx
function TabContainer() {
  const [tab, setTab] = React.useState("home");
  const [isPending, startTransition] = React.useTransition();

  function select(next) {
    startTransition(() => setTab(next));     // low priority; UI stays responsive
  }
  return (
    <>
      <button onClick={() => select("posts")}>Posts</button>
      {isPending && <Spinner />}
      {tab === "posts" ? <SlowPosts /> : <Home />}
    </>
  );
}
```

**3. `useDeferredValue`:** gives you a **lagging copy** of a value; React renders the urgent update first, then re-renders with the deferred value in the background (like built-in debouncing without a timer).

```jsx
const [query, setQuery] = React.useState("");
const deferred = React.useDeferredValue(query);
// input uses `query` (instant); <Results q={deferred} /> updates when React has time
```

| | `useTransition` | `useDeferredValue` |
|---|---|---|
| You control | The **setter call** | A **value** you receive (e.g. from props) |
| Gives | `isPending` flag | Stale value until ready |

🔴 **Pitfalls:** Transitions can't wrap controlled-input updates (the input must be urgent). Only updates **wrapped** in a transition are low priority. Transitions do not make slow code faster; they keep the UI responsive.

**🟢 TL;DR:** Concurrent rendering = interruptible renders. Use `useTransition`/`useDeferredValue` to keep input snappy while heavy UI updates happen at lower priority; React 18 also batches all updates automatically.

**🟠 Key mappings:**
- **Urgent update** → typing, clicking
- **Transition update** → results list, tab content
- **`isPending`** → show subtle loading state
- **`createRoot`** → required for concurrent features

---

### **Q27: What's new in React 19 (Actions, `useActionState`, `useOptimistic`, `use`, `useFormStatus`, ref as a prop)?**

**🔵 Polished answer:**

| Feature | What it does |
|---|---|
| **Actions** | Async functions used in transitions / `<form action={fn}>`; React manages pending, errors, and optimistic state |
| **`useActionState(fn, initial)`** | State + `formAction` + `isPending` for form submissions |
| **`useFormStatus()`** | Child of a `<form>` reads its pending state without prop drilling |
| **`useOptimistic(state, reducer)`** | Show an optimistic value while an async action is in flight, auto-reverts on failure |
| **`use(promiseOrContext)`** | Read a Promise (suspends) or Context **conditionally** inside render |
| **`ref` as prop** | No more `forwardRef` for function components |
| **Document metadata** | `<title>`, `<meta>`, `<link>` rendered anywhere get hoisted to `<head>` |
| **Server Components / Server Actions** | Stable (with a framework) |
| **Better errors / hydration diffs, ref cleanup functions, `<Context>` as provider** | Quality-of-life |

```jsx
function AddComment({ addComment }) {
  const [messages, setMessages] = React.useState([]);
  const [optimistic, addOptimistic] = React.useOptimistic(
    messages, (state, text) => [...state, { text, sending: true }]
  );

  async function action(formData) {
    const text = formData.get("text");
    addOptimistic(text);                       // appears instantly
    const saved = await addComment(text);      // real network call
    setMessages(m => [...m, saved]);
  }

  return (
    <form action={action}>
      <input name="text" />
      <SubmitButton />
      <ul>{optimistic.map((m, i) => <li key={i} style={{ opacity: m.sending ? .5 : 1 }}>{m.text}</li>)}</ul>
    </form>
  );
}

function SubmitButton() {
  const { pending } = ReactDOM.useFormStatus();  // react-dom
  return <button disabled={pending}>{pending ? "Sending…" : "Send"}</button>;
}
```

```jsx
// use(): read a promise created OUTSIDE render (e.g. passed from a server component)
function Comments({ commentsPromise }) {
  const comments = React.use(commentsPromise);   // suspends until resolved
  return comments.map(c => <p key={c.id}>{c.text}</p>);
}
```

**🟢 TL;DR:** React 19 standardizes async work with Actions (`<form action>`, `useActionState`, `useOptimistic`, `useFormStatus`), adds `use()` for promises/context, and simplifies refs and head metadata.

**🟠 Key mappings:**
- **`<form action={fn}>`** → form Action
- **`useActionState`** → result state + pending
- **`useOptimistic`** → instant UI, auto-rollback
- **`use()`** → await-like in render (can be conditional)
- **`ref` prop** → replaces `forwardRef`

---

### **Q28: Compare CSR, SSR, SSG, and ISR. What is hydration and what causes hydration mismatches?**

**🔵 Polished answer:**

| Strategy | HTML generated | Pros | Cons |
|---|---|---|---|
| **CSR** | In the browser (JS builds DOM) | Simple hosting, rich interactivity | Slow first paint, weaker SEO, blank page until JS |
| **SSR** | On the server **per request** | Fast first paint, good SEO, fresh data | Server cost, TTFB, complexity |
| **SSG** | At **build time** | Fastest (CDN), cheap | Stale until rebuild, not for personalized pages |
| **ISR** | SSG + **revalidate in background** after N seconds | Static speed + freshness | Framework-specific |

**Hydration:** the server sends **HTML**; the browser shows it immediately; then React downloads JS and **attaches event handlers** and state to the existing DOM (`hydrateRoot`) instead of rebuilding it. React 18 adds **selective hydration** and **streaming SSR** (`renderToPipeableStream`) with Suspense boundaries: hydrate important parts first.

**Hydration mismatch:** the server HTML ≠ what the client renders on first render. Causes:
- `Date.now()`, `Math.random()`, `new Date().toLocaleString()` (timezone/locale differences)
- Reading `window`, `localStorage`, `navigator` during render
- Invalid HTML nesting (`<div>` inside `<p>`)
- Browser extensions modifying DOM
- Different data on server and client

```jsx
// ✅ Render the same on first pass, then update after mount
function Clock() {
  const [now, setNow] = React.useState(null);
  React.useEffect(() => setNow(new Date().toLocaleTimeString()), []);
  return <span>{now ?? "—"}</span>;
}
// For intentional differences: suppressHydrationWarning on that element (one level only)
```

**🟢 TL;DR:** CSR renders in the browser, SSR per request on the server, SSG at build, ISR = SSG with background refresh. Hydration attaches React to server HTML; mismatches come from non-deterministic or browser-only values during first render.

**🟠 Key mappings:**
- **SEO + dynamic** → SSR
- **Static content** → SSG
- **Static + periodically fresh** → ISR
- **`hydrateRoot`** → attach to existing HTML
- **Mismatch fix** → move browser-only code into `useEffect`

---

### **Q29: What are React Server Components (RSC)? How are they different from Client Components and SSR?**

**🔵 Polished answer:**

**Server Components** run **only on the server** (at build or request time). They can `await` data directly, access DBs/filesystem/secrets, and send **no component JavaScript** to the browser, only a serialized render result (the RSC payload). **Client Components** (`"use client"`) are the usual interactive components (state, effects, event handlers, browser APIs).

```jsx
// app/page.jsx: Server Component by default (Next.js App Router)
import { db } from "@/lib/db";
import LikeButton from "./LikeButton";

export default async function Page() {
  const posts = await db.post.findMany();          // direct data access, zero client JS
  return posts.map(p => (
    <article key={p.id}>
      <h2>{p.title}</h2>
      <LikeButton postId={p.id} />                 {/* client island */}
    </article>
  ));
}

// LikeButton.jsx
"use client";
import { useState } from "react";
export default function LikeButton({ postId }) {
  const [liked, setLiked] = useState(false);
  return <button onClick={() => setLiked(!liked)}>{liked ? "♥" : "♡"}</button>;
}
```

| | Server Component | Client Component |
|---|---|---|
| `useState`/`useEffect`/events | ❌ | ✅ |
| Browser APIs | ❌ | ✅ |
| `async/await` in component | ✅ | ❌ (use `use()` / query libs) |
| Adds to JS bundle | ❌ | ✅ |
| Can import the other | Imports client ✅ | Cannot import server components directly (but can receive them as `children`/props) |

**RSC vs SSR:** SSR renders **all components to HTML** on the server, and then **all** are hydrated on the client (JS shipped for everything). RSC means server-only components **never hydrate and never ship JS**. They are complementary: RSC + SSR is the Next.js default.

**Server Actions:** `"use server"` functions callable from client forms/handlers.

**🟢 TL;DR:** Server Components run only on the server, fetch data directly, and add zero client JS. Add `"use client"` only for interactive parts. RSC ≠ SSR: RSC avoids hydration cost for non-interactive parts.

**🟠 Key mappings:**
- **Default (App Router)** → Server Component
- **`"use client"`** → boundary to client code
- **`"use server"`** → Server Action
- **RSC payload** → serialized tree streamed to the client

---

### **Q30: Explain Suspense in depth: what can suspend, fallback behavior, and streaming.**

**🔵 Polished answer:**

`<Suspense fallback={...}>` lets a component **declare "I'm not ready yet"** by throwing/awaiting a Promise (internally). React shows the nearest Suspense boundary's `fallback` until the content is ready.

**What can trigger Suspense:**
- `React.lazy` components
- `use(promise)` (React 19)
- Suspense-enabled data libraries (React Query with `useSuspenseQuery`, Relay, SWR suspense mode)
- Server Components data fetching in frameworks (Next.js)
- **Not** `useEffect` + `fetch` (that's invisible to Suspense)

```jsx
<Suspense fallback={<PageSkeleton />}>
  <Header />
  <Suspense fallback={<FeedSkeleton />}>      {/* nested = granular loading */}
    <Feed />
  </Suspense>
  <Sidebar />
</Suspense>
```

**Key behaviors:**
- **Nested boundaries** give progressive reveal; each suspends independently.
- On **updates**, wrapping the update in `startTransition` keeps the old UI instead of showing the fallback again.
- **Streaming SSR:** the server flushes the shell + fallbacks immediately, then streams in resolved boundaries as `<script>`-patched HTML; **selective hydration** hydrates boundaries as they arrive or when the user interacts.
- **Error handling** pairs with Error Boundaries (Suspense = loading, ErrorBoundary = failure).

**Avoid waterfalls:** start fetching early (in parent or route loader), not inside deeply nested children after parents render.

**🟢 TL;DR:** Suspense declaratively handles "not ready" states with fallbacks, and in SSR enables streaming and selective hydration. Pair it with Error Boundaries and transitions.

**🟠 Key mappings:**
- **Suspense** → loading state
- **ErrorBoundary** → error state
- **`startTransition`** → avoid re-showing fallback
- **Waterfall** → sequential fetches; hoist fetching

---

### **Q31: What are Portals and when do you use them?**

**🔵 Polished answer:**

`ReactDOM.createPortal(children, domNode)` renders children into a **different DOM node** (often `document.body`) while keeping them in the **same React tree**: context, state and **event bubbling** still follow the React hierarchy.

**Use cases:** modals, tooltips, dropdowns/popovers, toasts. These need to escape parent CSS (`overflow: hidden`, `z-index` stacking contexts, `transform`).

```jsx
import { createPortal } from "react-dom";

function Modal({ open, onClose, children }) {
  React.useEffect(() => {
    if (!open) return;
    const onKey = (e) => e.key === "Escape" && onClose();
    document.addEventListener("keydown", onKey);
    return () => document.removeEventListener("keydown", onKey);
  }, [open, onClose]);

  if (!open) return null;
  return createPortal(
    <div className="backdrop" onClick={onClose}>
      <div className="dialog" role="dialog" aria-modal="true" onClick={e => e.stopPropagation()}>
        {children}
      </div>
    </div>,
    document.body
  );
}
```

**Key facts:**
- Events from a portal **bubble to React ancestors**, not DOM ancestors.
- Context works through portals.
- Add accessibility: focus trap, `aria-modal`, restore focus on close.

**🟢 TL;DR:** Portals render children elsewhere in the DOM but keep them in the React tree (context + event bubbling intact). Ideal for modals and tooltips.

**🟠 Key mappings:**
- **`createPortal(jsx, node)`** → render into another DOM node
- **React tree vs DOM tree** → events follow React tree
- **Use for** → modal, tooltip, dropdown, toast

---

### **Q32: Composition vs inheritance: explain `children`, slots, and the compound component pattern.**

**🔵 Polished answer:**

React recommends **composition over inheritance**: build UIs by combining components through props and `children`.

**1. `children` (containment):**
```jsx
function Card({ title, children, footer }) {
  return (
    <section className="card">
      <h3>{title}</h3>
      <div>{children}</div>
      {footer && <footer>{footer}</footer>}       {/* "slot" via prop */}
    </section>
  );
}
<Card title="Hi" footer={<button>OK</button>}><p>Body</p></Card>
```

**2. Specialization:** `<ConfirmDialog />` = `<Dialog />` with preset props (not a subclass).

**3. Compound components:** a set of components that share implicit state via Context (like `<select>/<option>`).

```jsx
const TabsCtx = React.createContext(null);

function Tabs({ defaultValue, children }) {
  const [value, setValue] = React.useState(defaultValue);
  return <TabsCtx.Provider value={{ value, setValue }}><div>{children}</div></TabsCtx.Provider>;
}
Tabs.List  = ({ children }) => <div role="tablist">{children}</div>;
Tabs.Tab   = ({ value, children }) => {
  const ctx = React.useContext(TabsCtx);
  return <button role="tab" aria-selected={ctx.value === value} onClick={() => ctx.setValue(value)}>{children}</button>;
};
Tabs.Panel = ({ value, children }) => React.useContext(TabsCtx).value === value ? <div role="tabpanel">{children}</div> : null;

<Tabs defaultValue="a">
  <Tabs.List><Tabs.Tab value="a">A</Tabs.Tab><Tabs.Tab value="b">B</Tabs.Tab></Tabs.List>
  <Tabs.Panel value="a">Panel A</Tabs.Panel>
  <Tabs.Panel value="b">Panel B</Tabs.Panel>
</Tabs>
```

**Other patterns:** render props, controlled/uncontrolled hybrid ("state reducer", `value` + `defaultValue` + `onChange`), polymorphic `as` prop, headless components/hooks (Radix, Headless UI, Downshift).

**🟢 TL;DR:** Compose with `children`, props-as-slots, and compound components sharing context. React never needs class inheritance.

**🟠 Key mappings:**
- **`children`** → default slot
- **Props accepting JSX** → named slots
- **Compound components** → Context-shared implicit state
- **Headless UI** → logic without styling

---

### **Q33: What is `useImperativeHandle`, and when is exposing an imperative API acceptable?**

**🔵 Polished answer:**

React is declarative, but sometimes a parent needs to **trigger an action** (focus, scroll, play, open). `useImperativeHandle(ref, createHandle, deps)` customizes what a **ref exposes** to the parent, so the parent gets a **limited API** instead of the raw DOM node.

```jsx
// React 19 style (ref is a prop). In 18 wrap with forwardRef.
function FancyInput({ ref }) {
  const inputRef = React.useRef(null);

  React.useImperativeHandle(ref, () => ({
    focus: () => inputRef.current.focus(),
    clear: () => { inputRef.current.value = ""; },
  }), []);

  return <input ref={inputRef} />;
}

function Form() {
  const ref = React.useRef(null);
  return (
    <>
      <FancyInput ref={ref} />
      <button onClick={() => ref.current.focus()}>Focus</button>
      <button onClick={() => ref.current.clear()}>Clear</button>
    </>
  );
}
```

**When OK:** focus management, scrolling, media playback, imperative animations, integrating with non-React libraries.

**When NOT:** anything expressible with **props/state** (e.g. `isOpen` should be a prop, not `ref.open()`). Prefer declarative APIs.

**🟢 TL;DR:** `useImperativeHandle` exposes a restricted set of imperative methods through a ref. Use it sparingly for focus/scroll/media; prefer props for everything else.

**🟠 Key mappings:**
- **`useImperativeHandle`** → customize `ref.current`
- **Pairs with** → `forwardRef` (React ≤ 18) or ref prop (19)
- **Prefer** → declarative props

---

### **Q34: Why does React require immutability, and how does Immer help?**

**🔵 Polished answer:**

React uses **reference (`Object.is`) comparison** to detect changes in state, props, memo dependencies, context, and effect dependencies. Mutation keeps the **same reference**, so:

- `useState` setter bails out → no re-render.
- `React.memo` / `useMemo` / `useEffect` deps don't see a change.
- Time-travel/undo, concurrent rendering (multiple snapshots), and debugging need **old snapshots to stay intact**.

```jsx
// ❌ Mutating
state.todos[0].done = true; setState(state);

// ✅ Immutable update of nested data
setState(s => ({
  ...s,
  todos: s.todos.map((t, i) => i === 0 ? { ...t, done: true } : t),
}));
```

Deep nesting gets verbose. **Immer** lets you write "mutating" code on a **draft** that it converts into an immutable update with **structural sharing** (unchanged parts keep the same reference).

```jsx
import { useImmer } from "use-immer";
const [state, update] = useImmer({ user: { address: { city: "A" } }, todos: [] });
update(draft => {
  draft.user.address.city = "B";       // looks like mutation; produces new immutable state
  draft.todos.push({ id: 1, done: false });
});
```

Redux Toolkit's `createSlice` uses Immer internally, which is why you can write `state.value += 1` in reducers.

**Shallow vs deep copy:** spread (`...`) copies one level; nested objects still share references, so copy each level you change.

**🟢 TL;DR:** React detects change via reference equality, so never mutate state; create new objects/arrays. Immer makes deep immutable updates easy by letting you edit a draft.

**🟠 Key mappings:**
- **Same reference** → React thinks "no change"
- **Spread / map / filter** → immutable updates
- **Immer** → draft → immutable result
- **Structural sharing** → unchanged branches keep identity

---

### **Q35: What is derived state? Explain "You might not need an effect" and common anti-patterns.**

**🔵 Polished answer:**

**Derived state** = data you can compute from existing props/state. **Don't store it in its own state and sync with an effect**; compute it **during render**.

```jsx
// ❌ Redundant state + effect = extra render + out-of-sync bugs
const [fullName, setFullName] = useState("");
useEffect(() => setFullName(first + " " + last), [first, last]);

// ✅ Derive during render
const fullName = first + " " + last;

// ✅ Expensive? memoize
const visible = useMemo(() => todos.filter(t => !t.done), [todos]);
```

**Effects are for synchronizing with external systems.** You usually do NOT need one for:

| Situation | Better approach |
|---|---|
| Transform data for render | Compute in render / `useMemo` |
| Handle a user event (submit, click) | Do it **in the event handler** |
| Reset state when a prop changes | Give the component a **`key`**, or compute during render |
| Adjust part of state on prop change | Store an id instead of the object; derive the selected item |
| Notify parent of a change | Call the parent callback in the same event handler |
| Fetch data | Use a data library / framework loaders |
| Initialize app once | Module-level code or guard outside effect |

**Other anti-patterns:**
- **Copying props to state** (`useState(props.x)`) when it should stay in sync.
- **Duplicating state** in two places instead of lifting up.
- **Deeply nested state** (normalize it instead).
- **Contradictory booleans** (`isLoading` + `isError` + `isSuccess` can all be true) → use a `status` enum / state machine.

**🟢 TL;DR:** Compute derived values during render, handle user events in handlers, and use effects only to sync with outside systems. Avoid duplicated or contradictory state.

**🟠 Key mappings:**
- **Derived from props/state** → plain variable / `useMemo`
- **User-caused change** → event handler
- **Reset on prop change** → `key`
- **Outside-world sync** → `useEffect`

---

### **Q36: How does React preserve or reset component state? (Position in the tree and the `key` trick.)**

**🔵 Polished answer:**

React ties state to a component's **position in the render tree** (plus its `type` and `key`). As long as the **same component type** renders at the **same position**, its state is preserved across re-renders, even if props change.

```jsx
// Same type at the same position → state is PRESERVED when `isFancy` toggles
{isFancy ? <Counter isFancy /> : <Counter />}     // ✅ state preserved (same type/position)

// Different type at the same position → state RESET
{isFancy ? <div><Counter /></div> : <section><Counter /></section>}  // ❌ remount

// Nested component definitions → remount on every parent render (BUG)
function Parent() {
  function Child() { /* ... */ }                    // new function identity each render
  return <Child />;                                 // always remounts, loses state
}
```

**Resetting on purpose with `key`:**
```jsx
<Profile key={userId} userId={userId} />   // switching users → fresh state, no effect needed
```

**Preserving state while hiding:** conditional rendering **unmounts** (state lost). To keep state: render but hide with CSS (`display: none`), lift state up, or use `<Activity mode="hidden">` (React 19.2) which hides a subtree while preserving its state.

**Rules summary:**
| Change | State |
|---|---|
| Same type + same position | Preserved |
| Different type | Reset |
| Same type but different `key` | Reset |
| Moved to a different position (no keys) | Reset (keys can preserve across moves) |

🔴 **Pitfall:** Never declare components **inside** other components.

**🟢 TL;DR:** State lives at a tree position. Same type + position = preserved; different type or key = reset. Use `key` to deliberately reset; never define components inside components.

**🟠 Key mappings:**
- **Type + position + key** → identity of state
- **Change `key`** → remount
- **Component defined inside component** → remount every render
- **Hide w/o losing state** → CSS / lift state / `Activity`

---

### **Q37: What causes memory leaks in React and how do you prevent them?**

**🔵 Polished answer:**

A leak happens when something keeps referencing unmounted components or data.

**Common causes & fixes:**

| Cause | Fix |
|---|---|
| Event listeners (`window`, `document`) not removed | Remove in effect cleanup |
| `setInterval` / `setTimeout` not cleared | `clearInterval`/`clearTimeout` in cleanup |
| Subscriptions (WebSocket, observable, Redux store) not closed | Unsubscribe in cleanup |
| In-flight `fetch` finishing after unmount | `AbortController` / ignore flag |
| Large closures captured by long-lived callbacks | Avoid holding big data; use refs sparingly |
| Third-party widgets (charts, maps) not destroyed | `chart.destroy()` in cleanup |
| Growing caches / global arrays | Bound size (LRU), clear on logout |
| `IntersectionObserver` / `ResizeObserver` | `.disconnect()` in cleanup |

```jsx
useEffect(() => {
  const ws = new WebSocket(url);
  ws.onmessage = e => setMsg(JSON.parse(e.data));
  const onResize = () => setW(window.innerWidth);
  window.addEventListener("resize", onResize);
  return () => {                          // always mirror setup
    ws.close();
    window.removeEventListener("resize", onResize);
  };
}, [url]);
```

**Note:** The old warning *"Can't perform a React state update on an unmounted component"* was **removed in React 18** because it was often a false alarm; the real fix is still cancelling the underlying work.

**Detect:** Chrome DevTools → Memory (heap snapshots, "Detached DOM nodes"), Performance monitor, React Profiler; test navigation back-and-forth and watch heap growth.

**🟢 TL;DR:** Every effect that starts something (listener, timer, subscription, request) must clean it up. Use AbortController, remove listeners, disconnect observers, destroy third-party instances.

**🟠 Key mappings:**
- **Setup in effect** → teardown in cleanup
- **Fetch** → `AbortController`
- **Observers/WebSocket** → `disconnect()` / `close()`
- **Detached DOM nodes** → signal of a leak

---

### **Q38: How do you test React components (Jest/Vitest + React Testing Library)? What should you test?**

**🔵 Polished answer:**

**Philosophy (RTL):** *test behavior the way users experience it*, not implementation details (no testing internal state or method names).

**Stack:** Jest or **Vitest** (runner) + **React Testing Library** (render + queries) + `@testing-library/user-event` (realistic interactions) + **MSW** (mock network at the HTTP level) + **Playwright/Cypress** for E2E.

**Query priority:** `getByRole` → `getByLabelText` → `getByPlaceholderText` → `getByText` → `getByTestId` (last resort). Variants: `getBy` (throws), `queryBy` (null; for asserting absence), `findBy` (async, waits).

```jsx
// Counter.test.jsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import Counter from "./Counter";

test("increments when clicked", async () => {
  const user = userEvent.setup();
  render(<Counter />);

  expect(screen.getByText(/count: 0/i)).toBeInTheDocument();
  await user.click(screen.getByRole("button", { name: /increment/i }));
  expect(screen.getByText(/count: 1/i)).toBeInTheDocument();
});

// Async + mocked API (MSW)
test("shows users from API", async () => {
  render(<UserList />);
  expect(screen.getByText(/loading/i)).toBeInTheDocument();
  expect(await screen.findByText("Asha")).toBeInTheDocument();   // waits
});

// Testing a custom hook
import { renderHook, act } from "@testing-library/react";
test("useCounter", () => {
  const { result } = renderHook(() => useCounter());
  act(() => result.current.inc());
  expect(result.current.count).toBe(1);
});
```

**What to test:** user flows, conditional rendering (loading/error/empty), form validation, accessibility roles, edge cases. **What not to:** library internals, implementation details, snapshots of big trees (brittle).

**Tips:** wrap providers in a `renderWithProviders` helper; use `jest.fn()` for callbacks; avoid `act` warnings by awaiting `findBy`/`waitFor`.

**🟢 TL;DR:** Test like a user with RTL: render, query by role/label, interact with `user-event`, assert on the DOM. Mock network with MSW; use E2E for critical flows.

**🟠 Key mappings:**
- **`getBy`** → must exist now
- **`queryBy`** → assert absence
- **`findBy`** → await appearance
- **`userEvent`** → realistic interactions
- **MSW** → network-level mocks

---

### **Q39: How do you use TypeScript with React (props, hooks, events, generics)?**

**🔵 Polished answer:**

```tsx
// 1) Props with interface/type; children typed with ReactNode
interface ButtonProps {
  label: string;
  variant?: "primary" | "ghost";               // union literal
  onClick?: (e: React.MouseEvent<HTMLButtonElement>) => void;
  children?: React.ReactNode;
}
function Button({ label, variant = "primary", onClick }: ButtonProps) {
  return <button className={variant} onClick={onClick}>{label}</button>;
}

// 2) useState: infer or annotate for unions/null
const [user, setUser] = useState<User | null>(null);
const [items, setItems] = useState<string[]>([]);

// 3) useRef: DOM ref starts as null
const inputRef = useRef<HTMLInputElement>(null);

// 4) Events
const onChange = (e: React.ChangeEvent<HTMLInputElement>) => setText(e.target.value);
const onSubmit = (e: React.FormEvent<HTMLFormElement>) => e.preventDefault();

// 5) useReducer with discriminated union actions
type Action = { type: "inc" } | { type: "add"; by: number };
function reducer(s: number, a: Action) {
  switch (a.type) { case "inc": return s + 1; case "add": return s + a.by; }
}

// 6) Generic component
interface ListProps<T> { items: T[]; render: (item: T) => React.ReactNode; }
function List<T>({ items, render }: ListProps<T>) { return <ul>{items.map(render)}</ul>; }

// 7) Context with non-null guard
const Ctx = createContext<{ theme: string } | null>(null);
function useTheme() {
  const v = useContext(Ctx);
  if (!v) throw new Error("useTheme must be used inside <ThemeProvider>");
  return v;
}

// 8) Extending native element props
type InputProps = React.ComponentPropsWithoutRef<"input"> & { label: string };
```

**Tips:** prefer **`type`/`interface` + function declarations** over `React.FC`; use `ComponentProps<typeof X>`; use **discriminated unions** for variant props; avoid `any`; enable `strict`.

**🟢 TL;DR:** Type props with interfaces, annotate `useState` for `null`/unions, use React event types, generics for reusable components, and discriminated unions for reducers/variants.

**🟠 Key mappings:**
- **`React.ReactNode`** → anything renderable (children)
- **`React.ChangeEvent<HTMLInputElement>`** → input change event
- **`useRef<HTMLDivElement>(null)`** → DOM ref
- **`ComponentProps<"button">`** → native props

---

### **Q40: How do you build and validate forms in React (including React Hook Form)?**

**🔵 Polished answer:**

**Options:**
1. **Plain controlled inputs:** simple, but a re-render per keystroke and boilerplate.
2. **React Hook Form (RHF):** uncontrolled inputs registered via refs, so **minimal re-renders**, built-in validation, and schema integration (Zod/Yup).
3. **Formik:** controlled, more re-renders (less popular now).
4. **React 19 form Actions** for submission state.

```jsx
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";

const schema = z.object({
  email: z.string().email("Invalid email"),
  password: z.string().min(8, "At least 8 characters"),
});

function SignUp() {
  const { register, handleSubmit, formState: { errors, isSubmitting } } =
    useForm({ resolver: zodResolver(schema), mode: "onBlur" });

  const onSubmit = async (data) => { await api.signUp(data); };

  return (
    <form onSubmit={handleSubmit(onSubmit)} noValidate>
      <label>Email <input type="email" {...register("email")} /></label>
      {errors.email && <p role="alert">{errors.email.message}</p>}

      <label>Password <input type="password" {...register("password")} /></label>
      {errors.password && <p role="alert">{errors.password.message}</p>}

      <button disabled={isSubmitting}>Create account</button>
    </form>
  );
}
```

**Vanilla controlled example with manual validation:**
```jsx
const [values, setValues] = useState({ email: "" });
const [errors, setErrors] = useState({});
const validate = v => ({ ...(/\S+@\S+\.\S+/.test(v.email) ? {} : { email: "Invalid email" }) });
const submit = e => { e.preventDefault(); const errs = validate(values); setErrors(errs); if (!Object.keys(errs).length) save(values); };
```

**Best practices:** validate on client **and** server; accessible errors (`aria-invalid`, `aria-describedby`, `role="alert"`); disable submit while submitting; use `Controller` for controlled UI libs (MUI, react-select); `noValidate` + custom messages.

**🟢 TL;DR:** For non-trivial forms use React Hook Form + a schema validator (Zod): uncontrolled for performance, declarative validation, easy error handling. Always re-validate on the server.

**🟠 Key mappings:**
- **`register`** → connect input
- **`handleSubmit`** → validate then call handler
- **`Controller`** → wrap controlled components
- **`zodResolver`** → schema-based validation

---

### **Q41: Explain the Redux Toolkit flow: store, slice, thunk, and `useSelector`/`useDispatch`. (Coding)**

**🔵 Polished answer:**

**Redux principles:** single store, state is **read-only** (change via actions), changes made by **pure reducers**. **Flow:** UI dispatches an **action** → **middleware** (thunk) → **reducer** computes new state → store notifies subscribers → `useSelector` re-renders components whose selected value changed.

```jsx
// store/todosSlice.js
import { createSlice, createAsyncThunk } from "@reduxjs/toolkit";

export const fetchTodos = createAsyncThunk("todos/fetch", async (_, { rejectWithValue }) => {
  const res = await fetch("/api/todos");
  if (!res.ok) return rejectWithValue("Failed");
  return res.json();
});

const todosSlice = createSlice({
  name: "todos",
  initialState: { items: [], status: "idle", error: null },
  reducers: {
    added: (state, action) => { state.items.push(action.payload); },       // Immer allows "mutation"
    toggled: (state, { payload: id }) => {
      const t = state.items.find(t => t.id === id); if (t) t.done = !t.done;
    },
  },
  extraReducers: (b) => b
    .addCase(fetchTodos.pending,   (s) => { s.status = "loading"; })
    .addCase(fetchTodos.fulfilled, (s, a) => { s.status = "succeeded"; s.items = a.payload; })
    .addCase(fetchTodos.rejected,  (s, a) => { s.status = "failed"; s.error = a.payload; }),
});
export const { added, toggled } = todosSlice.actions;
export default todosSlice.reducer;

// store/index.js
import { configureStore } from "@reduxjs/toolkit";
export const store = configureStore({ reducer: { todos: todosReducer } });

// index.jsx
<Provider store={store}><App /></Provider>

// Component
function Todos() {
  const dispatch = useDispatch();
  const items = useSelector(s => s.todos.items);
  const status = useSelector(s => s.todos.status);
  useEffect(() => { if (status === "idle") dispatch(fetchTodos()); }, [status, dispatch]);
  return items.map(t => <li key={t.id} onClick={() => dispatch(toggled(t.id))}>{t.text}</li>);
}
```

**Extras:** **RTK Query** (`createApi`) handles fetching/caching with generated hooks; `createSelector` (reselect) for memoized selectors; middleware for logging/analytics; Redux DevTools for time travel.

🔴 **Pitfalls:** returning a *new selector object each time* (`useSelector(s => ({...}))`) forces re-renders; don't store non-serializable values (functions, class instances) in state.

**🟢 TL;DR:** RTK: `configureStore` + `createSlice` (Immer-powered reducers) + `createAsyncThunk` for async; components use `useSelector`/`useDispatch`. RTK Query for data fetching.

**🟠 Key mappings:**
- **Action** → `{ type, payload }`
- **Reducer** → pure `(state, action) → state`
- **Thunk** → async logic with `dispatch`
- **Selector** → read slice; re-render only if result changes

---

### **Q42: Server state vs client state. How do caching, stale-while-revalidate, and optimistic updates work?**

**🔵 Polished answer:**

| | **Client state** | **Server state** |
|---|---|---|
| Owner | The browser | Remote DB/API |
| Examples | Modal open, form draft, theme | Users, products, orders |
| Characteristics | Synchronous, always up to date | Async, **can become stale**, shared, needs caching/dedupe/retry |
| Tools | useState/Zustand/Redux | **React Query / SWR / RTK Query** |

**Stale-while-revalidate (SWR):** show **cached** data immediately, then **refetch in the background** and update when fresh data arrives. React Query concepts: `staleTime` (how long data is considered fresh), `gcTime` (how long unused cache is kept), automatic refetch on window focus / reconnect / mount.

**Optimistic update** (e.g. "like" button): update the UI **before** the server confirms, roll back on error.

```jsx
const qc = useQueryClient();
const toggle = useMutation({
  mutationFn: (id) => api.toggleTodo(id),
  onMutate: async (id) => {
    await qc.cancelQueries({ queryKey: ["todos"] });          // avoid overwriting by in-flight fetch
    const prev = qc.getQueryData(["todos"]);                  // snapshot
    qc.setQueryData(["todos"], (old) => old.map(t => t.id === id ? { ...t, done: !t.done } : t));
    return { prev };
  },
  onError: (_e, _id, ctx) => qc.setQueryData(["todos"], ctx.prev),   // rollback
  onSettled: () => qc.invalidateQueries({ queryKey: ["todos"] }),    // re-sync with server
});
```

**Other features:** pagination (`keepPreviousData`/`placeholderData`), infinite queries, prefetching (`prefetchQuery`), dependent queries (`enabled`), retries with backoff, request deduping by `queryKey`.

**🟢 TL;DR:** Server state is remote, async, and stale-prone, so use React Query/SWR for caching, background revalidation, retries, and optimistic updates instead of hand-written effects or Redux boilerplate.

**🟠 Key mappings:**
- **`staleTime`** → freshness window
- **`gcTime`** → cache retention
- **`invalidateQueries`** → mark stale and refetch
- **Optimistic** → `onMutate` update, `onError` rollback

---

### **Q43: How do you avoid Context performance problems? (Splitting contexts, selectors, `useSyncExternalStore`.)**

**🔵 Polished answer:**

Problem recap: **all consumers re-render whenever the context value changes**, with no selector.

**Techniques:**

**1. Split state and dispatch** (dispatch is stable → components that only dispatch never re-render on state changes):
```jsx
const StateCtx = createContext(null);
const DispatchCtx = createContext(null);
function Provider({ children }) {
  const [state, dispatch] = useReducer(reducer, init);
  return (
    <DispatchCtx.Provider value={dispatch}>
      <StateCtx.Provider value={state}>{children}</StateCtx.Provider>
    </DispatchCtx.Provider>
  );
}
```

**2. Split by domain / update frequency:** `AuthContext`, `ThemeContext`, `CartContext`.

**3. Memoize the provider value** and move providers as low as possible.

**4. Memoize consumers' children:** extract expensive children with `React.memo` that take only the data they need as props (the context-reading parent re-renders, but memoized children skip).

**5. External store + selectors:** libraries (Zustand, Redux, Jotai) subscribe components to **slices**. Under the hood they use **`useSyncExternalStore`**:

```jsx
function useStoreSelector(store, selector) {
  return React.useSyncExternalStore(
    store.subscribe,
    () => selector(store.getState()),       // must return a stable value if unchanged
    () => selector(store.getInitialState()) // server snapshot for SSR
  );
}
```
It also prevents **tearing** (inconsistent UI in concurrent rendering) when reading external mutable data.

**6.** `use-context-selector` library or `useContextSelector` proposal for selector-style contexts.

**🟢 TL;DR:** Split contexts (state vs dispatch, by domain), memoize values, and for frequently-changing shared state use a selector-based store (built on `useSyncExternalStore`).

**🟠 Key mappings:**
- **Stable `dispatch` context** → no re-render on state change
- **Selectors** → subscribe to slices
- **`useSyncExternalStore`** → safe subscription to external stores (no tearing)

---

### **Q44: What are the different ways to style React apps, and what are their trade-offs?**

**🔵 Polished answer:**

| Approach | Example | Pros | Cons |
|---|---|---|---|
| **Plain CSS / global** | `import "./app.css"` | Simple, fast | Global scope collisions |
| **CSS Modules** | `styles.btn` | Scoped class names, zero runtime | Verbose conditional classes |
| **Utility-first (Tailwind)** | `className="px-4 py-2 bg-blue-600"` | Fast, consistent, tiny CSS output | Long class strings, learning curve |
| **CSS-in-JS runtime** (styled-components, Emotion) | `` styled.button`color: ${p => p.c}` `` | Dynamic props, co-location | Runtime cost, SSR setup, **issues with RSC / concurrent** |
| **Zero-runtime CSS-in-JS** (vanilla-extract, Panda, Linaria) | Build-time CSS | Type-safe, no runtime | Tooling setup |
| **Inline styles** | `style={{ color: "red" }}` | Dynamic values | No pseudo-classes/media queries, no caching |
| **Component libraries** | MUI, Chakra, shadcn/ui, Radix | Speed, a11y built in | Bundle size / customization limits |

```jsx
// CSS Modules + classnames
import styles from "./Button.module.css";
import clsx from "clsx";
<button className={clsx(styles.btn, primary && styles.primary)}>Save</button>

// Tailwind
<button className={`rounded px-4 py-2 ${primary ? "bg-blue-600 text-white" : "bg-gray-100"}`}>Save</button>
```

**How to choose:** Next.js App Router + RSC → CSS Modules / Tailwind / zero-runtime. Design-system-heavy → tokens (CSS variables) + headless components. Always prefer **CSS variables** for theming (dark mode) and **media queries / container queries** for responsiveness.

**🟢 TL;DR:** CSS Modules and Tailwind are the safe, performant defaults; runtime CSS-in-JS offers dynamism at a performance/SSR cost; use CSS variables for theming.

**🟠 Key mappings:**
- **Scoped, no runtime** → CSS Modules
- **Utility classes** → Tailwind
- **Dynamic props in styles** → CSS variables or styled-components
- **Theming** → CSS custom properties

---

### **Q45: How do you make React apps accessible (a11y)?**

**🔵 Polished answer:**

**Principles (WCAG): Perceivable, Operable, Understandable, Robust.**

**Practical checklist:**
1. **Semantic HTML first**: `<button>`, `<nav>`, `<main>`, `<label>`, headings in order. A `<div onClick>` is not keyboard- or screen-reader-accessible.
2. **Labels:** `<label htmlFor>` / `aria-label` for icon-only buttons; `alt` on images.
3. **Keyboard support:** everything reachable with Tab, activated with Enter/Space, visible **focus outline**, logical tab order, no keyboard traps.
4. **Focus management:** move focus to the modal/dialog on open, trap it inside, **restore** on close; move focus to `<h1>` after SPA route change.
5. **ARIA only when needed:** roles/states (`role="dialog"`, `aria-expanded`, `aria-live="polite"` for async messages, `aria-invalid`, `aria-describedby`).
6. **Color contrast** (≥ 4.5:1 for text), don't rely on color alone, respect `prefers-reduced-motion`.
7. **Forms:** associate errors with fields; announce errors with `role="alert"`.
8. **Tools:** `eslint-plugin-jsx-a11y`, **axe** (`@axe-core/react`, `jest-axe`), Lighthouse, screen readers (NVDA, VoiceOver), keyboard-only testing.

```jsx
function Accordion({ title, children }) {
  const [open, setOpen] = React.useState(false);
  const id = React.useId();                                   // stable unique ids (SSR-safe)
  return (
    <div>
      <button aria-expanded={open} aria-controls={id} onClick={() => setOpen(o => !o)}>{title}</button>
      <div id={id} hidden={!open} role="region">{children}</div>
    </div>
  );
}
```

**🟢 TL;DR:** Use semantic HTML, labels, keyboard operability, focus management, sparing ARIA, good contrast, and test with axe + screen readers. Use `useId` for linked ids.

**🟠 Key mappings:**
- **Semantic element** → free a11y
- **`aria-*`** → only when native semantics are missing
- **`useId`** → SSR-safe unique ids
- **`jsx-a11y` lint + axe** → automated checks

---

### **Q46: What does `<React.StrictMode>` do?**

**🔵 Polished answer:**

`StrictMode` is a **development-only** wrapper that helps find bugs. It renders no UI and has **no effect in production**.

**In development it:**
1. **Double-invokes** component function bodies, `useState`/`useMemo`/`useReducer` initializers and reducers → exposes impure render logic.
2. **Double-runs effects** once on mount (mount → unmount → mount) → exposes missing cleanups (React 18+).
3. **Re-runs ref callbacks** (React 19) to check cleanup.
4. Warns about **deprecated APIs** (legacy context, string refs, `findDOMNode`).

```jsx
createRoot(document.getElementById("root")).render(
  <React.StrictMode><App /></React.StrictMode>
);
```

**Why double effects?** React wants components to be resilient to being **unmounted and remounted** (needed for features like Offscreen/Activity, fast refresh, and state preservation). A correct effect works the same after setup → cleanup → setup.

```jsx
useEffect(() => {
  const c = createConnection(); c.connect();
  return () => c.disconnect();       // if missing, StrictMode shows 2 connections → you see the bug
}, []);
```

🔴 **Common confusion:** *"My `useEffect` runs twice / API called twice!"* That's StrictMode in dev, **not** a bug in production. Fix cleanup/abort, don't remove StrictMode or use a "ran once" ref hack.

**🟢 TL;DR:** StrictMode (dev only) double-renders and double-runs effects to reveal impure renders and missing cleanups. Double network calls in dev are expected.

**🟠 Key mappings:**
- **Dev only** → no prod impact
- **Double render** → purity check
- **Mount-unmount-mount** → cleanup check
- **Fix** → proper cleanup, not removing StrictMode

---

### **Q47: How does `React.memo` compare props? When does memoization hurt?**

**🔵 Polished answer:**

`React.memo(Component, arePropsEqual?)` wraps a component and skips re-rendering if the **new props are shallowly equal** to the previous props (`Object.is` for each prop).

```jsx
const Row = React.memo(function Row({ item, onSelect }) { /* ... */ });

// Custom comparison (use rarely)
const Chart = React.memo(ChartImpl, (prev, next) => prev.data.id === next.data.id && prev.range === next.range);
```

**Shallow compare gotchas:**
- `{}`/`[]`/`() => {}` created inline are **new references** each render → memo is defeated.
- Nested object mutation isn't detected.
- Props `children` (JSX) are new elements every render → memo defeated for components receiving JSX children from a re-rendering parent.

**When memoization hurts / is wasteful:**
- Cheap components: comparison cost ≥ render cost.
- Props change on almost every render anyway.
- Extra `useMemo`/`useCallback` everywhere reduces readability and adds memory overhead.
- Incorrect/missing dependencies create **stale** values (bugs).
- A custom comparator that ignores function props → stale handlers.

**When it helps:** expensive subtrees, large lists of items with stable props, components below a frequently-updating parent (e.g., a ticking clock or controlled input).

**Context bypasses memo:** a memoized component still re-renders when a context it consumes changes.

**🟢 TL;DR:** `React.memo` skips renders when props are shallow-equal. It only pays off with stable props and costly renders. Measure; otherwise skip it (or rely on the React Compiler).

**🟠 Key mappings:**
- **Shallow equal** → compare each prop via `Object.is`
- **Inline object/fn** → breaks memo
- **Context change** → bypasses memo
- **Custom comparator** → rarely needed, risk of stale props

---

### **Q48: Which Web Vitals matter for React apps (LCP, INP, CLS) and how do you improve them?**

**🔵 Polished answer:**

| Metric | Measures | Good | Typical React fixes |
|---|---|---|---|
| **LCP** (Largest Contentful Paint) | Loading speed of main content | ≤ 2.5 s | SSR/SSG/streaming, preload hero image/font, code-split, optimize images (WebP/AVIF, `srcset`), CDN, reduce render-blocking JS/CSS |
| **INP** (Interaction to Next Paint) | Responsiveness to interactions (replaced FID) | ≤ 200 ms | Break up long tasks, `useTransition`/`useDeferredValue`, avoid heavy renders on input, virtualization, move work to Web Workers, reduce JS |
| **CLS** (Cumulative Layout Shift) | Visual stability | ≤ 0.1 | Reserve space (`width`/`height`, `aspect-ratio`), skeletons the same size as content, avoid inserting content above existing content, font `size-adjust`/`display: swap` |

Also: **TTFB**, **TBT**, **FCP**.

**React-specific levers:**
- **Hydration cost** → fewer/lighter client components (RSC), selective hydration, islands.
- **Bundle size** → code splitting, tree shaking, analyze, replace heavy libs.
- **Rendering cost** → profile with DevTools; memoize; avoid wasted renders.
- **Third-party scripts** → defer/async, load after interaction.

```jsx
// Measure in-app
import { onLCP, onINP, onCLS } from "web-vitals";
onLCP(console.log); onINP(console.log); onCLS(console.log);
```

**Tools:** Lighthouse, PageSpeed Insights, Chrome DevTools Performance panel, `web-vitals`, RUM (Real User Monitoring) via Sentry/Datadog/Vercel Analytics.

**🟢 TL;DR:** Optimize LCP (load fast: SSR, images, splitting), INP (stay responsive: transitions, less JS), and CLS (reserve space). Measure with Lighthouse and `web-vitals`.

**🟠 Key mappings:**
- **LCP** → loading
- **INP** → interactivity
- **CLS** → stability
- **Hydration/bundle** → main React-specific bottlenecks

---

### **Q49: What are the security concerns in React apps (XSS, `dangerouslySetInnerHTML`, token storage, CSRF)?**

**🔵 Polished answer:**

**1. XSS (Cross-Site Scripting):**
- JSX **escapes** interpolated strings by default (`{userInput}` is safe).
- **Dangerous:** `dangerouslySetInnerHTML`, injecting into `href="javascript:..."`, `eval`, `new Function`, unsanitized third-party HTML, direct `innerHTML` via refs.
- **Mitigation:** sanitize with **DOMPurify**, validate URLs (allow `http/https` only), avoid `eval`, set a strict **Content-Security-Policy**.

```jsx
import DOMPurify from "dompurify";
<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(html) }} />

const safeHref = /^https?:\/\//i.test(url) ? url : "#";
<a href={safeHref} rel="noopener noreferrer" target="_blank">Link</a>
```

**2. Token storage:**
| Where | Risk |
|---|---|
| `localStorage` / `sessionStorage` | Readable by any XSS script |
| **`HttpOnly`, `Secure`, `SameSite` cookie** | JS cannot read it → safer vs XSS; needs CSRF protection |
| In memory (variable) + refresh token in HttpOnly cookie | Good compromise |

**3. CSRF:** with cookie auth use `SameSite=Lax/Strict`, CSRF tokens, and check `Origin`. Bearer tokens in headers aren't auto-sent, so they aren't CSRF-prone (but are XSS-exposed if in localStorage).

**4. Other:** dependency vulnerabilities (`npm audit`, Dependabot, lockfiles); never put **secrets in client bundles** (`REACT_APP_*` / `VITE_*` / `NEXT_PUBLIC_*` are public!); validate on the server; CORS configured correctly; avoid sensitive data in URLs; `rel="noopener"` on `target="_blank"`; sanitize Markdown output; protect against **prototype pollution** and untrusted `JSON.parse` shapes; **client-side route guards are UX, not security**, so enforce authorization on the server.

**🟢 TL;DR:** React escapes by default; avoid `dangerouslySetInnerHTML` (or sanitize), prefer HttpOnly cookies for tokens, add CSRF/CSP protections, keep secrets off the client, and always authorize on the server.

**🟠 Key mappings:**
- **XSS** → escape / sanitize / CSP
- **Token** → HttpOnly cookie > localStorage
- **Client route guard** → UX only
- **`NEXT_PUBLIC_`/`VITE_` env** → exposed to the browser

---

### **Q50: How do you structure and scale a large React codebase (folders, architecture, design system)?**

**🔵 Polished answer:**

**Folder strategy: feature-based (colocation) beats type-based at scale.**

```
src/
├─ app/                # app shell: providers, router, global styles
├─ features/           # business domains (self-contained)
│  ├─ auth/
│  │  ├─ components/   ├─ hooks/   ├─ api/   ├─ store/   ├─ types.ts   └─ index.ts  (public API)
│  ├─ cart/
│  └─ checkout/
├─ components/         # shared dumb UI (Button, Modal) = design system
├─ hooks/              # shared hooks (useDebounce)
├─ lib/                # api client, utils, constants
├─ pages/ or routes/
└─ tests/
```

**Principles:**
- **Colocation:** keep component, styles, tests, and hooks together.
- **Public API per feature** (`index.ts`); forbid deep imports (enforce via ESLint `import/no-restricted-paths`).
- **Separation of concerns:** UI components (presentational) vs containers/hooks (logic) vs services (API). Keep business logic out of JSX in hooks/services.
- **One-way dependency graph:** `app → features → shared`; features don't import each other directly.
- **State placement:** local first; server state in React Query; global client state minimal.
- **Design system:** tokens (colors/spacing/typography as CSS variables), primitives (Button, Input), documented in **Storybook**, versioned package in a **monorepo** (Turborepo/Nx/pnpm workspaces).
- **Quality gates:** TypeScript strict, ESLint + Prettier, Husky + lint-staged, unit tests (Vitest/RTL), E2E (Playwright), CI (type-check, lint, test, build), bundle-size budgets.
- **Performance & observability:** code splitting by route, error boundaries, Sentry, analytics, feature flags.
- **Scaling the org:** micro-frontends (module federation) only when teams/deploys must be independent.

**🟢 TL;DR:** Organize by feature, expose a public API per module, separate UI from logic, keep a shared design system, enforce standards with TypeScript, lint, tests, and CI.

**🟠 Key mappings:**
- **Feature folders** → scalability
- **`index.ts` barrel (public API)** → encapsulation
- **Storybook + tokens** → design system
- **Monorepo** → share packages across apps

---
---

# **🏅 PART 4 — QUESTIONS 51 to 100 (Continuation after Q50)**

> **Q51 – Q80:** Machine-coding / "build it" questions and utility hooks (very common in SDE rounds)
> **Q81 – Q100:** Advanced concepts, ecosystem, architecture, and system design

---

## **💻 SECTION A — Machine Coding & Hooks (Q51 – Q80)**

---

### **Q51: How do Hooks work internally? Implement a mini `useState` and `useEffect`.**

**🔵 Polished answer:**

React stores hook data **per component (fiber)** in an ordered list. Each hook call reads/writes "the next slot". That is why call order must never change (Rules of Hooks, Q6). Re-render = run the component function again, with the hook cursor reset to 0.

```js
// ---- Tiny React-like engine (educational) ----
let hooks = [];        // storage for this one component
let cursor = 0;        // which hook slot are we on?
let Component;         // the component function
let rootEl;

function useState(initial) {
  const i = cursor;                                   // capture slot index
  if (hooks.length <= i) hooks[i] = initial;          // first render only
  const setState = (next) => {
    hooks[i] = typeof next === "function" ? next(hooks[i]) : next;
    rerender();                                       // schedule re-render
  };
  cursor++;
  return [hooks[i], setState];
}

function useEffect(callback, deps) {
  const i = cursor;
  const prev = hooks[i];                              // { deps, cleanup }
  const changed = !prev || !deps || deps.some((d, k) => !Object.is(d, prev.deps[k]));
  if (changed) {
    prev?.cleanup?.();                                // run old cleanup
    queueMicrotask(() => {                            // "after paint" stand-in
      const cleanup = callback();
      hooks[i] = { deps, cleanup };
    });
    hooks[i] = { deps, cleanup: prev?.cleanup };
  }
  cursor++;
}

function rerender() {
  cursor = 0;                                         // reset cursor each render
  rootEl.innerHTML = Component();                     // "commit" (string UI for demo)
}

function mount(comp, el) { Component = comp; rootEl = el; rerender(); }
```

**Key insights to state in an interview:**
- Hooks = **array/linked-list indexed by call order** (React actually uses a linked list on `fiber.memoizedState`).
- **Closures** capture the slot index `i`, so the setter always writes to the right slot.
- `setState` **schedules** a render; React batches and uses a priority lane.
- Effects store **previous deps** and compare with `Object.is`; cleanup of the previous run is executed before the next one.

**🟢 TL;DR:** Hooks are slots in a per-component list accessed in call order; setters close over their slot index and trigger a re-render; effects keep previous deps and cleanup in their slot.

**🟠 Key mappings:**
- **Hook slot** → `fiber.memoizedState` linked list
- **Cursor reset** → start of every render
- **Closure over `i`** → stable setter target
- **Deps array** → previous deps stored and compared

---

### **Q52: Build an Autocomplete / Typeahead search component (debounce, cancellation, keyboard navigation).**

**🔵 Polished answer:**

**Requirements to clarify:** min chars, debounce delay, max results, keyboard (↑ ↓ Enter Esc), loading/empty/error states, race-condition handling, accessibility (combobox roles).

```jsx
import { useState, useEffect, useRef } from "react";

function useDebounce(value, delay) {
  const [v, setV] = useState(value);
  useEffect(() => { const t = setTimeout(() => setV(value), delay); return () => clearTimeout(t); }, [value, delay]);
  return v;
}

export default function Autocomplete() {
  const [query, setQuery] = useState("");
  const [results, setResults] = useState([]);
  const [status, setStatus] = useState("idle");        // idle | loading | error
  const [active, setActive] = useState(-1);
  const [open, setOpen] = useState(false);
  const debounced = useDebounce(query.trim(), 300);

  useEffect(() => {
    if (debounced.length < 2) { setResults([]); setStatus("idle"); return; }
    const controller = new AbortController();           // cancel stale requests
    setStatus("loading");
    fetch(`https://dummyjson.com/products/search?q=${encodeURIComponent(debounced)}&limit=8`,
          { signal: controller.signal })
      .then(r => r.json())
      .then(d => { setResults(d.products); setStatus("idle"); setActive(-1); })
      .catch(e => { if (e.name !== "AbortError") setStatus("error"); });
    return () => controller.abort();
  }, [debounced]);

  const select = (item) => { setQuery(item.title); setOpen(false); };

  const onKeyDown = (e) => {
    if (e.key === "ArrowDown") { e.preventDefault(); setActive(i => Math.min(i + 1, results.length - 1)); }
    else if (e.key === "ArrowUp") { e.preventDefault(); setActive(i => Math.max(i - 1, 0)); }
    else if (e.key === "Enter" && active >= 0) select(results[active]);
    else if (e.key === "Escape") setOpen(false);
  };

  return (
    <div style={{ position: "relative", width: 320 }}>
      <input
        role="combobox" aria-expanded={open} aria-autocomplete="list" aria-controls="ac-list"
        value={query}
        onChange={(e) => { setQuery(e.target.value); setOpen(true); }}
        onKeyDown={onKeyDown}
        onBlur={() => setTimeout(() => setOpen(false), 100)}   // allow click on option
        placeholder="Search products…"
      />
      {open && debounced.length >= 2 && (
        <ul id="ac-list" role="listbox" style={{ position: "absolute", margin: 0, padding: 0, listStyle: "none" }}>
          {status === "loading" && <li>Loading…</li>}
          {status === "error" && <li>Something went wrong</li>}
          {status === "idle" && results.length === 0 && <li>No results</li>}
          {results.map((r, i) => (
            <li key={r.id} role="option" aria-selected={i === active}
                style={{ background: i === active ? "#e6f0ff" : "transparent", cursor: "pointer" }}
                onMouseDown={() => select(r)} onMouseEnter={() => setActive(i)}>
              {r.title}
            </li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

**Enhancements to mention:** client-side cache (`Map`), highlight matched text, `useDeferredValue`, virtualization for big result sets, recent searches, scroll active item into view.

**🟢 TL;DR:** Debounce input → fetch with `AbortController` → render results with loading/empty/error → keyboard navigation with an `active` index → ARIA combobox roles.

**🟠 Key mappings:**
- **Debounce** → fewer API calls
- **AbortController** → no race conditions
- **`active` index** → keyboard highlight
- **`onMouseDown` (not `onClick`)** → fires before input blur

---

### **Q53: Build a Todo app (add, toggle, delete, edit, filter, persist to localStorage).**

**🔵 Polished answer:**

```jsx
import { useState, useEffect, useMemo } from "react";

const FILTERS = { all: () => true, active: t => !t.done, done: t => t.done };

export default function TodoApp() {
  const [todos, setTodos] = useState(() => {
    try { return JSON.parse(localStorage.getItem("todos")) ?? []; } catch { return []; }
  });                                                        // lazy init from storage
  const [text, setText] = useState("");
  const [filter, setFilter] = useState("all");
  const [editingId, setEditingId] = useState(null);

  useEffect(() => { localStorage.setItem("todos", JSON.stringify(todos)); }, [todos]);   // persist

  const add = (e) => {
    e.preventDefault();
    const value = text.trim();
    if (!value) return;
    setTodos(t => [...t, { id: crypto.randomUUID(), text: value, done: false }]);
    setText("");
  };
  const toggle = (id) => setTodos(t => t.map(x => x.id === id ? { ...x, done: !x.done } : x));
  const remove = (id) => setTodos(t => t.filter(x => x.id !== id));
  const save = (id, newText) => {
    setTodos(t => t.map(x => x.id === id ? { ...x, text: newText.trim() || x.text } : x));
    setEditingId(null);
  };

  const visible = useMemo(() => todos.filter(FILTERS[filter]), [todos, filter]);
  const remaining = todos.filter(FILTERS.active).length;

  return (
    <main>
      <form onSubmit={add}>
        <input value={text} onChange={e => setText(e.target.value)} placeholder="What needs to be done?" />
        <button>Add</button>
      </form>

      <ul>
        {visible.map(t => (
          <li key={t.id}>
            <input type="checkbox" checked={t.done} onChange={() => toggle(t.id)} />
            {editingId === t.id ? (
              <input autoFocus defaultValue={t.text}
                     onBlur={e => save(t.id, e.target.value)}
                     onKeyDown={e => e.key === "Enter" && save(t.id, e.currentTarget.value)} />
            ) : (
              <span onDoubleClick={() => setEditingId(t.id)}
                    style={{ textDecoration: t.done ? "line-through" : "none" }}>{t.text}</span>
            )}
            <button onClick={() => remove(t.id)} aria-label={`Delete ${t.text}`}>✕</button>
          </li>
        ))}
      </ul>

      <footer>
        <span>{remaining} item{remaining !== 1 && "s"} left</span>
        {Object.keys(FILTERS).map(f => (
          <button key={f} onClick={() => setFilter(f)} aria-pressed={filter === f}>{f}</button>
        ))}
        <button onClick={() => setTodos(t => t.filter(x => !x.done))}>Clear completed</button>
      </footer>
    </main>
  );
}
```

**Points that earn credit:** lazy `useState` initializer, immutable updates, stable `id` keys, derived data (`visible`, `remaining`) not stored in state, persistence via effect, accessible labels, trimming input.

**🟢 TL;DR:** One `todos` array state, immutable CRUD with `map/filter`, derived `visible` list, persist with an effect, lazy-init from `localStorage`.

**🟠 Key mappings:**
- **Add** → spread new item
- **Toggle/Edit** → `map` with spread
- **Delete** → `filter`
- **Filter / counts** → derived values, not state

---

### **Q54: Implement infinite scroll with `IntersectionObserver`.**

**🔵 Polished answer:**

**Idea:** place an invisible **sentinel** element at the bottom of the list. When it enters the viewport, load the next page.

```jsx
import { useState, useEffect, useRef, useCallback } from "react";

function useInfiniteScroll(loadMore, { hasMore, loading }) {
  const observerRef = useRef(null);
  const sentinelRef = useCallback((node) => {                // callback ref
    if (loading) return;
    observerRef.current?.disconnect();
    if (!node || !hasMore) return;
    observerRef.current = new IntersectionObserver(
      (entries) => { if (entries[0].isIntersecting) loadMore(); },
      { rootMargin: "200px" }                                // prefetch before reaching bottom
    );
    observerRef.current.observe(node);
  }, [loading, hasMore, loadMore]);
  useEffect(() => () => observerRef.current?.disconnect(), []);
  return sentinelRef;
}

export default function Feed() {
  const [items, setItems] = useState([]);
  const [page, setPage] = useState(0);
  const [loading, setLoading] = useState(false);
  const [hasMore, setHasMore] = useState(true);
  const [error, setError] = useState(null);

  const loadMore = useCallback(async () => {
    setLoading(true); setError(null);
    try {
      const res = await fetch(`https://dummyjson.com/posts?limit=10&skip=${page * 10}`);
      const data = await res.json();
      setItems(prev => [...prev, ...data.posts]);
      setHasMore((page + 1) * 10 < data.total);
      setPage(p => p + 1);
    } catch (e) { setError(e); }
    finally { setLoading(false); }
  }, [page]);

  const sentinelRef = useInfiniteScroll(loadMore, { hasMore, loading });

  return (
    <ul>
      {items.map(p => <li key={p.id}><h4>{p.title}</h4><p>{p.body}</p></li>)}
      {loading && <li>Loading…</li>}
      {error && <li>Failed. <button onClick={loadMore}>Retry</button></li>}
      {hasMore && <li ref={sentinelRef} style={{ height: 1 }} />}
    </ul>
  );
}
```

**Why `IntersectionObserver` over `scroll` listeners:** async, off the main thread, no manual throttling or layout thrash (`getBoundingClientRect`).

**Edge cases:** guard against duplicate loads (`loading`), end-of-list, errors/retry, dedupe items by id, preserve scroll on back navigation, **virtualize** if DOM grows too large, or use React Query's `useInfiniteQuery`.

**🟢 TL;DR:** Observe a sentinel at the bottom with `IntersectionObserver`; when visible and not loading, fetch the next page and append. Guard `loading`/`hasMore`; handle errors.

**🟠 Key mappings:**
- **Sentinel** → trigger element
- **`rootMargin`** → prefetch distance
- **Callback ref** → (re)attach observer
- **Cleanup** → `disconnect()`

---

### **Q55: Build a data table with sorting, filtering, and pagination.**

**🔵 Polished answer:**

**Key idea:** keep **raw data** and **UI controls** (query, sort, page) as state; compute the visible rows as a **derived pipeline**: `filter → sort → paginate`.

```jsx
import { useState, useMemo } from "react";

export default function DataTable({ rows, columns, pageSize = 10 }) {
  const [query, setQuery] = useState("");
  const [sort, setSort] = useState({ key: null, dir: "asc" });
  const [page, setPage] = useState(1);

  const processed = useMemo(() => {
    const q = query.toLowerCase();
    let out = q ? rows.filter(r => columns.some(c => String(r[c.key]).toLowerCase().includes(q))) : rows;
    if (sort.key) {
      out = [...out].sort((a, b) => {                          // copy! never sort state in place
        const x = a[sort.key], y = b[sort.key];
        const cmp = typeof x === "number" ? x - y : String(x).localeCompare(String(y));
        return sort.dir === "asc" ? cmp : -cmp;
      });
    }
    return out;
  }, [rows, columns, query, sort]);

  const totalPages = Math.max(1, Math.ceil(processed.length / pageSize));
  const current = Math.min(page, totalPages);
  const pageRows = processed.slice((current - 1) * pageSize, current * pageSize);

  const toggleSort = (key) =>
    setSort(s => s.key === key ? { key, dir: s.dir === "asc" ? "desc" : "asc" } : { key, dir: "asc" });

  return (
    <>
      <input placeholder="Filter…" value={query}
             onChange={e => { setQuery(e.target.value); setPage(1); }} />   {/* reset to page 1 */}
      <table>
        <thead>
          <tr>
            {columns.map(c => (
              <th key={c.key} onClick={() => toggleSort(c.key)} style={{ cursor: "pointer" }}
                  aria-sort={sort.key === c.key ? (sort.dir === "asc" ? "ascending" : "descending") : "none"}>
                {c.label} {sort.key === c.key ? (sort.dir === "asc" ? "▲" : "▼") : ""}
              </th>
            ))}
          </tr>
        </thead>
        <tbody>
          {pageRows.map(r => <tr key={r.id}>{columns.map(c => <td key={c.key}>{r[c.key]}</td>)}</tr>)}
          {pageRows.length === 0 && <tr><td colSpan={columns.length}>No results</td></tr>}
        </tbody>
      </table>
      <button disabled={current === 1} onClick={() => setPage(current - 1)}>Prev</button>
      <span> Page {current} / {totalPages} </span>
      <button disabled={current === totalPages} onClick={() => setPage(current + 1)}>Next</button>
    </>
  );
}
```

**Scale-up discussion:** for large data use **server-side** pagination/sorting/filtering (send `page`, `sort`, `q` to API, keep in URL params), debounce the filter, virtualize rows, or adopt **TanStack Table**.

🔴 **Pitfalls:** `.sort()` mutates (copy first); reset `page` when filter changes; stable `key`.

**🟢 TL;DR:** State = `query`, `sort`, `page`. Rows = `useMemo(filter → sort → slice)`. Reset page on filter change. Go server-side for large datasets.

**🟠 Key mappings:**
- **Pipeline** → filter → sort → paginate
- **`[...arr].sort()`** → avoid mutating
- **Derived rows** → never stored in state
- **Server-side mode** → API params in URL

---

### **Q56: Build an accessible Accordion (single-open and multi-open).**

**🔵 Polished answer:**

```jsx
import { useState, useId } from "react";

export default function Accordion({ items, allowMultiple = false }) {
  const [openIds, setOpenIds] = useState(new Set());
  const base = useId();

  const toggle = (id) => setOpenIds(prev => {
    const next = new Set(allowMultiple ? prev : []);      // single mode: start empty
    prev.has(id) ? next.delete(id) : next.add(id);        // toggle this one
    return next;
  });

  return (
    <div>
      {items.map(item => {
        const isOpen = openIds.has(item.id);
        const btnId = `${base}-btn-${item.id}`, panelId = `${base}-panel-${item.id}`;
        return (
          <section key={item.id}>
            <h3>
              <button id={btnId} aria-expanded={isOpen} aria-controls={panelId}
                      onClick={() => toggle(item.id)}>
                {item.title} <span aria-hidden>{isOpen ? "−" : "+"}</span>
              </button>
            </h3>
            <div id={panelId} role="region" aria-labelledby={btnId} hidden={!isOpen}>
              {item.content}
            </div>
          </section>
        );
      })}
    </div>
  );
}
```

**Design notes:**
- State is a **`Set` of open ids** (works for both modes). Always create a **new Set**; never mutate the old one.
- Use `<button>` for keyboard/Space/Enter for free; add `aria-expanded`, `aria-controls`.
- For animation, use CSS `grid-template-rows: 0fr → 1fr` transitions rather than animating `height: auto`.
- Make it **controlled/uncontrolled** by accepting `value` / `defaultValue` / `onChange`.

**🟢 TL;DR:** Keep a `Set` of open ids, produce a new Set on toggle, use real buttons with ARIA attributes, and support single/multi mode through one flag.

**🟠 Key mappings:**
- **Single mode** → new Set with 1 item
- **Multi mode** → clone the Set, toggle the id
- **`aria-expanded` / `aria-controls`** → a11y wiring
- **`useId`** → unique element ids

---

### **Q57: Build a Toast / notification system (provider, `useToast` hook, auto-dismiss).**

**🔵 Polished answer:**

```jsx
import { createContext, useContext, useState, useCallback, useRef, useEffect } from "react";
import { createPortal } from "react-dom";

const ToastCtx = createContext(null);

export function ToastProvider({ children }) {
  const [toasts, setToasts] = useState([]);
  const timers = useRef(new Map());                      // id → timeout

  const dismiss = useCallback((id) => {
    clearTimeout(timers.current.get(id));
    timers.current.delete(id);
    setToasts(t => t.filter(x => x.id !== id));
  }, []);

  const show = useCallback((message, { type = "info", duration = 3000 } = {}) => {
    const id = crypto.randomUUID();
    setToasts(t => [...t, { id, message, type }]);
    if (duration) timers.current.set(id, setTimeout(() => dismiss(id), duration));
    return id;
  }, [dismiss]);

  useEffect(() => () => timers.current.forEach(clearTimeout), []);     // cleanup on unmount

  const api = useRef({ show, dismiss }).current;          // stable API → consumers don't re-render
  return (
    <ToastCtx.Provider value={api}>
      {children}
      {createPortal(
        <div aria-live="polite" style={{ position: "fixed", top: 16, right: 16, display: "grid", gap: 8 }}>
          {toasts.map(t => (
            <div key={t.id} role="status" className={`toast ${t.type}`}>
              {t.message} <button onClick={() => dismiss(t.id)} aria-label="Dismiss">×</button>
            </div>
          ))}
        </div>, document.body)}
    </ToastCtx.Provider>
  );
}

export const useToast = () => {
  const ctx = useContext(ToastCtx);
  if (!ctx) throw new Error("useToast must be used within ToastProvider");
  return ctx;
};

// Usage
function SaveButton() {
  const { show } = useToast();
  return <button onClick={() => show("Saved!", { type: "success" })}>Save</button>;
}
```

**Discussion points:** Context value stays **stable** (`show`/`dismiss`), so components that only trigger toasts don't re-render when the toast list changes. Portal avoids stacking-context problems. `aria-live` announces to screen readers. Pause timer on hover; max stack size; animations with CSS transitions.

**🟢 TL;DR:** Provider holds a toasts array and a timers map; exposes stable `show/dismiss` through context; render toasts in a portal with `aria-live`; clear timers on dismiss and unmount.

**🟠 Key mappings:**
- **Provider + hook** → global imperative API (`useToast().show`)
- **Stable context value** → no unnecessary re-renders
- **Portal** → render above everything
- **`aria-live`** → screen-reader announcement

---

### **Q58: Build a Star Rating component (hover preview, click, keyboard accessible).**

**🔵 Polished answer:**

```jsx
import { useState } from "react";

export default function StarRating({ max = 5, value, defaultValue = 0, onChange, readOnly = false }) {
  const [internal, setInternal] = useState(defaultValue);
  const [hover, setHover] = useState(0);
  const isControlled = value !== undefined;
  const current = isControlled ? value : internal;           // supports controlled & uncontrolled
  const shown = hover || current;

  const select = (n) => {
    if (readOnly) return;
    if (!isControlled) setInternal(n);
    onChange?.(n);
  };

  return (
    <div role="radiogroup" aria-label="Rating" onMouseLeave={() => setHover(0)}>
      {Array.from({ length: max }, (_, i) => i + 1).map(n => (
        <button
          key={n} type="button" role="radio"
          aria-checked={current === n} aria-label={`${n} star${n > 1 ? "s" : ""}`}
          disabled={readOnly}
          onMouseEnter={() => !readOnly && setHover(n)}
          onClick={() => select(n)}
          onKeyDown={(e) => {
            if (e.key === "ArrowRight" || e.key === "ArrowUp") select(Math.min(max, current + 1));
            if (e.key === "ArrowLeft" || e.key === "ArrowDown") select(Math.max(1, current - 1));
          }}
          style={{ background: "none", border: 0, fontSize: 28, cursor: readOnly ? "default" : "pointer",
                   color: n <= shown ? "#f5a623" : "#ccc" }}>
          ★
        </button>
      ))}
    </div>
  );
}
```

**Extensions:** half-stars (compute from mouse `offsetX`), clear rating, `onHover` callback, custom icons, SVG fill by percentage for fractional display.

**🟢 TL;DR:** Track `hover` and `value`; display `hover || value`; support controlled/uncontrolled; make it a radiogroup with keyboard arrows.

**🟠 Key mappings:**
- **`hover || value`** → preview logic
- **Controlled/uncontrolled hybrid** → `value` vs `defaultValue`
- **`role="radiogroup"`** → accessibility

---

### **Q59: Build a Stopwatch and a Countdown timer (accuracy, cleanup, formatting).**

**🔵 Polished answer:**

**Pitfall:** `setInterval` drifts and is throttled in background tabs, so don't count by `+1` each tick. Store timestamps and compute elapsed time from `Date.now()`/`performance.now()`.

```jsx
import { useState, useRef, useEffect } from "react";

const fmt = (ms) => {
  const t = Math.floor(ms / 10);
  const cs = String(t % 100).padStart(2, "0");
  const s = String(Math.floor(t / 100) % 60).padStart(2, "0");
  const m = String(Math.floor(t / 6000)).padStart(2, "0");
  return `${m}:${s}.${cs}`;
};

export default function Stopwatch() {
  const [elapsed, setElapsed] = useState(0);
  const [running, setRunning] = useState(false);
  const [laps, setLaps] = useState([]);
  const startRef = useRef(0);                                // start timestamp (adjusted for pauses)

  useEffect(() => {
    if (!running) return;
    startRef.current = Date.now() - elapsed;                 // resume from the previous elapsed
    const id = setInterval(() => setElapsed(Date.now() - startRef.current), 10);
    return () => clearInterval(id);                          // cleanup on pause/unmount
  }, [running]);                                             // elapsed intentionally read once at start

  const reset = () => { setRunning(false); setElapsed(0); setLaps([]); };

  return (
    <div>
      <h2 aria-live="off">{fmt(elapsed)}</h2>
      <button onClick={() => setRunning(r => !r)}>{running ? "Pause" : elapsed ? "Resume" : "Start"}</button>
      <button onClick={() => setLaps(l => [...l, elapsed])} disabled={!running}>Lap</button>
      <button onClick={reset}>Reset</button>
      <ol>{laps.map((l, i) => <li key={i}>{fmt(l)}</li>)}</ol>
    </div>
  );
}
```

**Countdown variant:**
```jsx
function useCountdown(seconds) {
  const [left, setLeft] = useState(seconds);
  const [running, setRunning] = useState(false);
  useEffect(() => {
    if (!running) return;
    const end = Date.now() + left * 1000;                    // target timestamp
    const id = setInterval(() => {
      const remaining = Math.max(0, Math.round((end - Date.now()) / 1000));
      setLeft(remaining);
      if (remaining === 0) { setRunning(false); clearInterval(id); }
    }, 250);
    return () => clearInterval(id);
  }, [running]);
  return { left, running, start: () => setRunning(true), pause: () => setRunning(false), reset: () => { setRunning(false); setLeft(seconds); } };
}
```

**🟢 TL;DR:** Use timestamps (not tick counting) for accuracy, run the interval in an effect keyed on `running`, always clear it in cleanup, and format with `padStart`.

**🟠 Key mappings:**
- **Drift-proof** → compute `Date.now() - start`
- **`useEffect([running])`** → start/stop interval
- **Cleanup** → `clearInterval`
- **`startRef`** → mutable value without re-render

---

### **Q60: Implement an undo/redo hook (`useHistory`).**

**🔵 Polished answer:**

**Model:** three parts: `past[]`, `present`, `future[]`. Set → push `present` to `past`, clear `future`. Undo → move the last `past` into `present`, push old `present` to `future`. Redo is the inverse.

```jsx
import { useReducer, useCallback } from "react";

function reducer(state, action) {
  const { past, present, future } = state;
  switch (action.type) {
    case "SET":
      if (Object.is(action.value, present)) return state;
      return { past: [...past, present], present: action.value, future: [] };
    case "UNDO":
      if (!past.length) return state;
      return { past: past.slice(0, -1), present: past[past.length - 1], future: [present, ...future] };
    case "REDO":
      if (!future.length) return state;
      return { past: [...past, present], present: future[0], future: future.slice(1) };
    case "RESET":
      return { past: [], present: action.value, future: [] };
    default: return state;
  }
}

export function useHistory(initial) {
  const [state, dispatch] = useReducer(reducer, { past: [], present: initial, future: [] });
  return {
    value: state.present,
    set: useCallback((v) => dispatch({ type: "SET", value: v }), []),
    undo: useCallback(() => dispatch({ type: "UNDO" }), []),
    redo: useCallback(() => dispatch({ type: "REDO" }), []),
    reset: useCallback((v) => dispatch({ type: "RESET", value: v }), []),
    canUndo: state.past.length > 0,
    canRedo: state.future.length > 0,
  };
}

// Usage
function Editor() {
  const { value, set, undo, redo, canUndo, canRedo } = useHistory("");
  return (
    <>
      <textarea value={value} onChange={e => set(e.target.value)} />
      <button onClick={undo} disabled={!canUndo}>Undo</button>
      <button onClick={redo} disabled={!canRedo}>Redo</button>
    </>
  );
}
```

**Improvements:** cap history length, debounce text edits to group keystrokes, store diffs/patches (Immer `produceWithPatches`) for big states, keyboard shortcuts (Ctrl+Z / Ctrl+Shift+Z).

**🟢 TL;DR:** `useReducer` with `{ past, present, future }`; new value pushes to past and clears future; undo/redo shuffle between stacks.

**🟠 Key mappings:**
- **SET** → push present to past, clear future
- **UNDO** → pop past → present, present → future
- **REDO** → shift future → present
- **Reducer** → easy to test and keep pure

---

### **Q61: Build Tic-Tac-Toe with winner detection (and time travel).**

**🔵 Polished answer:**

**Design:** the history of boards is the **single source of truth**; the current board, next player, and winner are **derived**.

```jsx
import { useState } from "react";

const LINES = [[0,1,2],[3,4,5],[6,7,8],[0,3,6],[1,4,7],[2,5,8],[0,4,8],[2,4,6]];

function calculateWinner(sq) {
  for (const [a, b, c] of LINES)
    if (sq[a] && sq[a] === sq[b] && sq[a] === sq[c]) return { winner: sq[a], line: [a, b, c] };
  return null;
}

export default function Game() {
  const [history, setHistory] = useState([Array(9).fill(null)]);
  const [step, setStep] = useState(0);

  const squares = history[step];                            // derived
  const xIsNext = step % 2 === 0;                           // derived
  const result = calculateWinner(squares);
  const isDraw = !result && squares.every(Boolean);

  const play = (i) => {
    if (squares[i] || result) return;
    const next = squares.slice();                           // copy (immutable)
    next[i] = xIsNext ? "X" : "O";
    setHistory([...history.slice(0, step + 1), next]);      // drop "future" when branching
    setStep(step + 1);
  };

  const status = result ? `Winner: ${result.winner}` : isDraw ? "Draw!" : `Next: ${xIsNext ? "X" : "O"}`;

  return (
    <div>
      <h3>{status}</h3>
      <div style={{ display: "grid", gridTemplateColumns: "repeat(3, 60px)", gap: 4 }}>
        {squares.map((v, i) => (
          <button key={i} onClick={() => play(i)} aria-label={`Square ${i + 1}: ${v ?? "empty"}`}
                  style={{ height: 60, fontSize: 24, background: result?.line.includes(i) ? "#c8f7c5" : "" }}>
            {v}
          </button>
        ))}
      </div>
      <ol>
        {history.map((_, move) => (
          <li key={move}><button onClick={() => setStep(move)}>{move ? `Go to move #${move}` : "Go to start"}</button></li>
        ))}
      </ol>
      <button onClick={() => { setHistory([Array(9).fill(null)]); setStep(0); }}>Restart</button>
    </div>
  );
}
```

**Interview insights:** don't store `winner`/`xIsNext` in state (derive them); copy arrays before mutation; array index keys are OK here because the board never reorders; generalize to N×N by generating winning lines.

**🟢 TL;DR:** Store only the board history and current step; derive next player, winner and draw; copy arrays on each move; use a lines-array to detect wins.

**🟠 Key mappings:**
- **History + step** → time travel
- **`step % 2`** → whose turn
- **`LINES`** → 8 winning combos
- **`slice()`** → immutable update

---

### **Q62: Build an OTP input (auto-focus next, backspace, paste).**

**🔵 Polished answer:**

```jsx
import { useRef, useState } from "react";

export default function OtpInput({ length = 6, onComplete }) {
  const [digits, setDigits] = useState(Array(length).fill(""));
  const refs = useRef([]);                                   // array of input DOM nodes

  const focus = (i) => refs.current[Math.max(0, Math.min(length - 1, i))]?.focus();

  const update = (next) => {
    setDigits(next);
    if (next.every(Boolean)) onComplete?.(next.join(""));
  };

  const onChange = (e, i) => {
    const v = e.target.value.replace(/\D/g, "").slice(-1);   // keep last numeric char
    const next = [...digits]; next[i] = v;
    update(next);
    if (v) focus(i + 1);
  };

  const onKeyDown = (e, i) => {
    if (e.key === "Backspace" && !digits[i]) focus(i - 1);   // empty → move back
    if (e.key === "ArrowLeft") focus(i - 1);
    if (e.key === "ArrowRight") focus(i + 1);
  };

  const onPaste = (e) => {
    e.preventDefault();
    const text = e.clipboardData.getData("text").replace(/\D/g, "").slice(0, length);
    if (!text) return;
    const next = Array.from({ length }, (_, i) => text[i] ?? "");
    update(next);
    focus(text.length);                                      // next empty (or last)
  };

  return (
    <div onPaste={onPaste} style={{ display: "flex", gap: 8 }}>
      {digits.map((d, i) => (
        <input key={i} ref={el => (refs.current[i] = el)}
               value={d} inputMode="numeric" autoComplete={i === 0 ? "one-time-code" : "off"}
               maxLength={1} aria-label={`Digit ${i + 1}`}
               onChange={e => onChange(e, i)} onKeyDown={e => onKeyDown(e, i)}
               onFocus={e => e.target.select()}
               style={{ width: 40, height: 48, textAlign: "center", fontSize: 20 }} />
      ))}
    </div>
  );
}
```

**Notes:** `autoComplete="one-time-code"` enables SMS autofill on mobile; `inputMode="numeric"` shows the numeric keypad; use an **array of refs**; index keys are fine because the list is fixed.

**🟢 TL;DR:** Array state of digits + array of refs; on input keep one numeric char and focus next; Backspace on empty goes back; handle paste by distributing characters.

**🟠 Key mappings:**
- **`refs.current[i]`** → focus control
- **`.slice(-1)`** → last typed char
- **`onPaste`** → distribute digits
- **`autoComplete="one-time-code"`** → SMS autofill

---

### **Q63: Build a recursive component: File Explorer / Nested Comments.**

**🔵 Polished answer:**

**Technique:** a component that renders **itself** for each child. The data shape is a tree; each node holds its own UI state (e.g., expanded).

```jsx
import { useState } from "react";

const tree = {
  id: 1, name: "src", type: "folder", children: [
    { id: 2, name: "components", type: "folder", children: [
      { id: 3, name: "Button.jsx", type: "file" },
      { id: 4, name: "Modal.jsx", type: "file" },
    ]},
    { id: 5, name: "index.js", type: "file" },
  ],
};

function Node({ node, depth = 0 }) {
  const [open, setOpen] = useState(false);                   // each node owns its state
  const isFolder = node.type === "folder";

  return (
    <li style={{ listStyle: "none", paddingLeft: depth ? 16 : 0 }}>
      <div onClick={() => isFolder && setOpen(o => !o)} style={{ cursor: isFolder ? "pointer" : "default" }}
           role={isFolder ? "button" : undefined} aria-expanded={isFolder ? open : undefined}>
        {isFolder ? (open ? "📂" : "📁") : "📄"} {node.name}
      </div>
      {isFolder && open && (
        <ul style={{ margin: 0, padding: 0 }}>
          {node.children.map(child => <Node key={child.id} node={child} depth={depth + 1} />)}
        </ul>
      )}
    </li>
  );
}

export default function FileExplorer() { return <ul><Node node={tree} /></ul>; }
```

**Nested comments variant:** `Comment` renders its `replies` using `<Comment />` recursively, with reply/delete actions.

**Immutable tree update (add child at id):**
```js
const addNode = (node, parentId, newNode) =>
  node.id === parentId
    ? { ...node, children: [...(node.children ?? []), newNode] }
    : node.children
      ? { ...node, children: node.children.map(c => addNode(c, parentId, newNode)) }
      : node;
```

**Discuss:** base case (leaf), depth/indentation, lazy-loading children on expand, normalizing the tree (`byId` map + `childIds`) for efficient updates, recursion depth limits, virtualization for huge trees.

**🟢 TL;DR:** Recursive component renders itself for `children`; each node keeps its own `open` state; update trees immutably by rebuilding only the path to the changed node.

**🟠 Key mappings:**
- **Base case** → leaf/file renders no children
- **Per-node state** → expanded/collapsed
- **Immutable path copy** → update nested trees
- **Normalization** → `byId` + `childIds`

---

### **Q64: Build a multi-step form wizard with per-step validation and a progress bar.**

**🔵 Polished answer:**

```jsx
import { useState } from "react";

const steps = [
  { id: "account", title: "Account", fields: ["email", "password"] },
  { id: "profile", title: "Profile", fields: ["name", "age"] },
  { id: "review",  title: "Review",  fields: [] },
];

const validators = {
  email: v => /\S+@\S+\.\S+/.test(v) || "Enter a valid email",
  password: v => v.length >= 8 || "Min 8 characters",
  name: v => v.trim() !== "" || "Name is required",
  age: v => (Number(v) >= 18) || "Must be 18+",
};

export default function Wizard() {
  const [step, setStep] = useState(0);
  const [data, setData] = useState({ email: "", password: "", name: "", age: "" });   // ONE state for all steps
  const [errors, setErrors] = useState({});

  const change = (e) => setData(d => ({ ...d, [e.target.name]: e.target.value }));

  const validateStep = () => {
    const errs = {};
    steps[step].fields.forEach(f => { const r = validators[f](data[f]); if (r !== true) errs[f] = r; });
    setErrors(errs);
    return Object.keys(errs).length === 0;
  };

  const next = () => validateStep() && setStep(s => Math.min(s + 1, steps.length - 1));
  const back = () => setStep(s => Math.max(s - 1, 0));
  const submit = () => console.log("submit", data);

  const progress = ((step + 1) / steps.length) * 100;

  return (
    <div>
      <div role="progressbar" aria-valuenow={Math.round(progress)} aria-valuemin={0} aria-valuemax={100}
           style={{ height: 8, background: "#eee" }}>
        <div style={{ width: `${progress}%`, height: "100%", background: "#4f46e5", transition: "width .3s" }} />
      </div>
      <h3>Step {step + 1} of {steps.length}: {steps[step].title}</h3>

      {steps[step].fields.map(f => (
        <label key={f} style={{ display: "block" }}>
          {f}
          <input name={f} value={data[f]} onChange={change} type={f === "password" ? "password" : "text"}
                 aria-invalid={!!errors[f]} />
          {errors[f] && <span role="alert">{errors[f]}</span>}
        </label>
      ))}
      {steps[step].id === "review" && <pre>{JSON.stringify(data, null, 2)}</pre>}

      <button onClick={back} disabled={step === 0}>Back</button>
      {step < steps.length - 1 ? <button onClick={next}>Next</button> : <button onClick={submit}>Submit</button>}
    </div>
  );
}
```

**Design points:** keep **all step data in the parent** (so Back doesn't lose input), validate only the **current step's fields** before advancing, steps config-driven, persist draft in `localStorage`/URL (`?step=2`), `useReducer` for complex flows, or React Hook Form with `trigger(fields)`.

**🟢 TL;DR:** One shared `data` state, step index state, validate the current step's fields before moving forward, compute progress from `step/total`.

**🟠 Key mappings:**
- **Shared data in parent** → preserve across steps
- **`validateStep`** → gate "Next"
- **Config-driven steps** → easy to extend
- **`role="progressbar"`** → accessible progress

---

### **Q65: Implement Dark Mode with Context, `localStorage`, and system preference.**

**🔵 Polished answer:**

```jsx
import { createContext, useContext, useEffect, useMemo, useState, useCallback } from "react";

const ThemeContext = createContext(null);
const KEY = "theme";                                          // "light" | "dark" | "system"

const getSystem = () => window.matchMedia("(prefers-color-scheme: dark)").matches ? "dark" : "light";

export function ThemeProvider({ children }) {
  const [preference, setPreference] = useState(() => localStorage.getItem(KEY) ?? "system");
  const [system, setSystem] = useState(getSystem);

  useEffect(() => {                                           // follow OS changes
    const mq = window.matchMedia("(prefers-color-scheme: dark)");
    const handler = (e) => setSystem(e.matches ? "dark" : "light");
    mq.addEventListener("change", handler);
    return () => mq.removeEventListener("change", handler);
  }, []);

  const theme = preference === "system" ? system : preference;   // derived

  useEffect(() => {
    document.documentElement.dataset.theme = theme;           // CSS hook
    localStorage.setItem(KEY, preference);
  }, [theme, preference]);

  const toggle = useCallback(() => setPreference(theme === "dark" ? "light" : "dark"), [theme]);
  const value = useMemo(() => ({ theme, preference, setPreference, toggle }), [theme, preference, toggle]);
  return <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>;
}

export const useTheme = () => useContext(ThemeContext);

export function ThemeToggle() {
  const { theme, toggle } = useTheme();
  return <button onClick={toggle} aria-pressed={theme === "dark"}>{theme === "dark" ? "☀️ Light" : "🌙 Dark"}</button>;
}
```

```css
:root { --bg: #fff; --fg: #111; }
[data-theme="dark"] { --bg: #0f1115; --fg: #eaeaea; color-scheme: dark; }
body { background: var(--bg); color: var(--fg); }
```

**Avoiding the flash of wrong theme (FOUC) in SSR/SPA:** run a tiny inline script in `<head>` *before* React loads that sets `data-theme` from `localStorage`/`matchMedia`. Use `suppressHydrationWarning` on `<html>` in SSR frameworks.

**🟢 TL;DR:** Context holds `preference` (light/dark/system); derive the effective theme; write `data-theme` on `<html>`, drive styles with CSS variables, persist to `localStorage`, and pre-apply with an inline script to avoid flicker.

**🟠 Key mappings:**
- **`prefers-color-scheme`** → system default
- **`data-theme` + CSS variables** → theming engine
- **Inline head script** → prevents flash
- **Derived `theme`** → not stored separately

---

### **Q66: Write utility hooks: `useLocalStorage`, `usePrevious`, `useToggle`, `useOnClickOutside`.**

**🔵 Polished answer:**

```jsx
import { useState, useEffect, useRef, useCallback } from "react";

// 1) useLocalStorage: state synced with localStorage (+ cross-tab sync)
export function useLocalStorage(key, initial) {
  const [value, setValue] = useState(() => {
    try { const raw = localStorage.getItem(key); return raw !== null ? JSON.parse(raw) : initial; }
    catch { return initial; }
  });
  useEffect(() => {
    try { localStorage.setItem(key, JSON.stringify(value)); } catch { /* quota/private mode */ }
  }, [key, value]);
  useEffect(() => {                                           // sync across tabs
    const onStorage = (e) => { if (e.key === key && e.newValue) setValue(JSON.parse(e.newValue)); };
    window.addEventListener("storage", onStorage);
    return () => window.removeEventListener("storage", onStorage);
  }, [key]);
  return [value, setValue];
}

// 2) usePrevious: value from the previous render
export function usePrevious(value) {
  const ref = useRef();
  useEffect(() => { ref.current = value; });                  // runs AFTER render
  return ref.current;                                         // so this returns the old value
}

// 3) useToggle
export function useToggle(initial = false) {
  const [on, setOn] = useState(initial);
  const toggle = useCallback(() => setOn(o => !o), []);
  return [on, toggle, setOn];
}

// 4) useOnClickOutside
export function useOnClickOutside(ref, handler) {
  const saved = useRef(handler);
  useEffect(() => { saved.current = handler; });              // always latest, no re-subscribe
  useEffect(() => {
    const listener = (e) => { if (ref.current && !ref.current.contains(e.target)) saved.current(e); };
    document.addEventListener("mousedown", listener);
    document.addEventListener("touchstart", listener);
    return () => {
      document.removeEventListener("mousedown", listener);
      document.removeEventListener("touchstart", listener);
    };
  }, [ref]);
}

// Usage
function Dropdown() {
  const [open, toggle, setOpen] = useToggle();
  const ref = useRef(null);
  useOnClickOutside(ref, () => setOpen(false));
  return <div ref={ref}><button onClick={toggle}>Menu</button>{open && <ul><li>Item</li></ul>}</div>;
}
```

**Why `usePrevious` works:** effects run after render, so during the render `ref.current` still holds the value from the previous render.

**🟢 TL;DR:** Each hook wraps state + effect + cleanup: storage sync, a ref updated post-render for "previous", a toggle with stable setter, and an outside-click listener using the "latest handler" ref pattern.

**🟠 Key mappings:**
- **`usePrevious`** → ref updated in effect
- **`useLocalStorage`** → lazy init + effect persist + `storage` event
- **Latest-ref pattern** → avoid re-subscribing
- **`mousedown`** → better than `click` for outside detection

---

### **Q67: Write `useWindowSize`, `useMediaQuery`, and `useEventListener`.**

**🔵 Polished answer:**

```jsx
import { useState, useEffect, useRef, useSyncExternalStore } from "react";

// Generic, reusable event hook (handler kept in a ref → listener attached once)
export function useEventListener(type, handler, target = window, options) {
  const saved = useRef(handler);
  useEffect(() => { saved.current = handler; });
  useEffect(() => {
    const el = target?.current ?? target;                     // supports ref or element
    if (!el?.addEventListener) return;
    const listener = (e) => saved.current(e);
    el.addEventListener(type, listener, options);
    return () => el.removeEventListener(type, listener, options);
  }, [type, target, options]);
}

// useWindowSize (SSR-safe initial values)
export function useWindowSize() {
  const get = () => ({ width: window.innerWidth, height: window.innerHeight });
  const [size, setSize] = useState({ width: 0, height: 0 });
  useEffect(() => { setSize(get()); }, []);                   // set after mount (avoid hydration mismatch)
  useEventListener("resize", () => setSize(get()));
  return size;
}

// useMediaQuery with useSyncExternalStore (tear-free, SSR-aware)
export function useMediaQuery(query) {
  return useSyncExternalStore(
    (notify) => {
      const mq = window.matchMedia(query);
      mq.addEventListener("change", notify);
      return () => mq.removeEventListener("change", notify);
    },
    () => window.matchMedia(query).matches,                   // client snapshot
    () => false                                               // server snapshot
  );
}

// Usage
const isMobile = useMediaQuery("(max-width: 640px)");
```

**Performance tip:** `resize`/`scroll` fire rapidly, so **throttle/debounce** or use `ResizeObserver` for element-level sizes. Prefer CSS media queries for layout; JS only when behavior (not style) differs.

**🟢 TL;DR:** A generic `useEventListener` (latest-handler ref + cleanup) is the base; `useWindowSize` builds on it; `useMediaQuery` is best with `useSyncExternalStore`.

**🟠 Key mappings:**
- **Handler in ref** → listener attached once
- **Set size in effect** → SSR-safe
- **`useSyncExternalStore`** → subscribe to browser state
- **`ResizeObserver`** → element size changes

---

### **Q68: Build an Image Carousel (prev/next, dots, autoplay, pause on hover).**

**🔵 Polished answer:**

```jsx
import { useState, useEffect, useCallback } from "react";

export default function Carousel({ slides, autoPlay = true, interval = 3000 }) {
  const [index, setIndex] = useState(0);
  const [paused, setPaused] = useState(false);
  const n = slides.length;

  const go = useCallback((i) => setIndex(((i % n) + n) % n), [n]);   // wrap-around incl. negatives
  const next = useCallback(() => setIndex(i => (i + 1) % n), [n]);
  const prev = useCallback(() => setIndex(i => (i - 1 + n) % n), [n]);

  useEffect(() => {
    if (!autoPlay || paused || n < 2) return;
    const id = setInterval(next, interval);
    return () => clearInterval(id);                            // `next` is stable, so the timer isn't reset on every slide change
  }, [autoPlay, paused, interval, next, n]);

  return (
    <div role="region" aria-roledescription="carousel" aria-label="Featured"
         onMouseEnter={() => setPaused(true)} onMouseLeave={() => setPaused(false)}
         onFocus={() => setPaused(true)} onBlur={() => setPaused(false)}
         onKeyDown={(e) => { if (e.key === "ArrowRight") next(); if (e.key === "ArrowLeft") prev(); }}>
      <div style={{ overflow: "hidden" }}>
        <div style={{ display: "flex", transform: `translateX(-${index * 100}%)`, transition: "transform .4s" }}>
          {slides.map((s, i) => (
            <img key={s.src} src={s.src} alt={s.alt} aria-hidden={i !== index}
                 style={{ width: "100%", flexShrink: 0 }} loading={i === 0 ? "eager" : "lazy"} />
          ))}
        </div>
      </div>
      <button onClick={prev} aria-label="Previous slide">‹</button>
      <button onClick={next} aria-label="Next slide">›</button>
      <div role="tablist">
        {slides.map((_, i) => (
          <button key={i} role="tab" aria-selected={i === index} aria-label={`Go to slide ${i + 1}`}
                  onClick={() => go(i)} style={{ opacity: i === index ? 1 : .4 }}>●</button>
        ))}
      </div>
    </div>
  );
}
```

**Key ideas:** translate a flex track by `index × 100%` (GPU-friendly); modulo for wrap-around (`((i % n) + n) % n` handles negatives); pause autoplay on hover/focus (a11y requirement); respect `prefers-reduced-motion`; swipe via pointer events; infinite loop via cloned slides.

**🟢 TL;DR:** `index` state + modulo wrap; CSS `translateX` slide track; autoplay interval in an effect that pauses on hover/focus; ARIA roles and keyboard arrows.

**🟠 Key mappings:**
- **`((i % n) + n) % n`** → safe wrap-around
- **`translateX(-index*100%)`** → slide movement
- **Interval + cleanup** → autoplay
- **Pause on hover/focus** → accessibility

---

### **Q69: Build a drag-and-drop reorderable list.**

**🔵 Polished answer:**

**Using the native HTML5 Drag and Drop API (no library):**

```jsx
import { useState, useRef } from "react";

export default function SortableList({ initial }) {
  const [items, setItems] = useState(initial);               // [{id, label}]
  const dragId = useRef(null);
  const [overId, setOverId] = useState(null);

  const onDragStart = (e, id) => { dragId.current = id; e.dataTransfer.effectAllowed = "move"; };
  const onDragOver = (e, id) => { e.preventDefault(); if (overId !== id) setOverId(id); };  // preventDefault = allow drop

  const onDrop = (e, targetId) => {
    e.preventDefault();
    const from = items.findIndex(i => i.id === dragId.current);
    const to = items.findIndex(i => i.id === targetId);
    if (from === -1 || from === to) return reset();
    setItems(prev => {
      const next = [...prev];
      const [moved] = next.splice(from, 1);                  // remove
      next.splice(to, 0, moved);                             // insert
      return next;
    });
    reset();
  };
  const reset = () => { dragId.current = null; setOverId(null); };

  return (
    <ul>
      {items.map(item => (
        <li key={item.id} draggable
            onDragStart={(e) => onDragStart(e, item.id)}
            onDragOver={(e) => onDragOver(e, item.id)}
            onDrop={(e) => onDrop(e, item.id)}
            onDragEnd={reset}
            style={{ padding: 8, margin: 4, border: "1px solid #ccc", cursor: "grab",
                     background: overId === item.id ? "#eef" : "#fff", opacity: dragId.current === item.id ? .5 : 1 }}>
          ☰ {item.label}
        </li>
      ))}
    </ul>
  );
}
```

**Discussion:**
- `dragId` is in a **ref** (no re-render needed), `overId` is **state** (visual feedback).
- Must call `e.preventDefault()` in `dragover` to allow dropping.
- **Native DnD drawbacks:** no touch support, no keyboard accessibility, limited styling.
- **Production:** use **dnd-kit** (accessible, touch, keyboard, sortable presets) or `react-beautiful-dnd`'s successor (`@hello-pangea/dnd`).
- Persist order by sending new order (`ids[]`) to the server; optimistic update.

**🟢 TL;DR:** Mark items `draggable`, remember the dragged id in a ref, `preventDefault` on dragover, and on drop splice the array immutably. Use dnd-kit for real products (touch + a11y).

**🟠 Key mappings:**
- **`dragstart` / `dragover` / `drop`** → the 3 key events
- **`preventDefault` on dragover** → required to allow drop
- **splice remove + insert** → reorder
- **dnd-kit** → accessible, production-ready

---

### **Q70: Implement a virtualized (windowed) list from scratch.**

**🔵 Polished answer:**

**Problem:** rendering 100,000 DOM nodes is slow. **Virtualization** renders only the rows **visible in the viewport** (+ small overscan), and uses spacer space to keep the scrollbar correct.

```jsx
import { useState, useRef } from "react";

export default function VirtualList({ items, itemHeight = 40, height = 400, overscan = 5 }) {
  const [scrollTop, setScrollTop] = useState(0);
  const total = items.length;

  const start = Math.max(0, Math.floor(scrollTop / itemHeight) - overscan);
  const end = Math.min(total, Math.ceil((scrollTop + height) / itemHeight) + overscan);
  const visible = items.slice(start, end);

  return (
    <div style={{ height, overflowY: "auto", position: "relative" }}
         onScroll={(e) => setScrollTop(e.currentTarget.scrollTop)}>
      <div style={{ height: total * itemHeight, position: "relative" }}>   {/* full scroll height */}
        <div style={{ position: "absolute", top: 0, left: 0, right: 0,
                      transform: `translateY(${start * itemHeight}px)` }}>   {/* offset window */}
          {visible.map((item, i) => (
            <div key={item.id ?? start + i} style={{ height: itemHeight }}>{item.label}</div>
          ))}
        </div>
      </div>
    </div>
  );
}
```

**How it works:**
1. Outer container has fixed `height` and scrolls.
2. Inner "phantom" element has `total × itemHeight` to give the correct scrollbar.
3. From `scrollTop` compute `startIndex`/`endIndex`; render that slice and **translate** it to the right offset.
4. **Overscan** avoids white flashes during fast scrolling.

**Advanced:** variable heights (measure + cache offsets, binary search), horizontal/grid virtualization, sticky headers, scroll-to-index, `requestAnimationFrame` throttling. **Production libraries:** TanStack Virtual, react-window, react-virtuoso.

**🟢 TL;DR:** Track `scrollTop`; render only `[start, end)` rows with overscan; a phantom element provides total scroll height; translate the rendered window into place.

**🟠 Key mappings:**
- **`start = floor(scrollTop / h)`** → first visible row
- **Phantom height** → `total × itemHeight`
- **Overscan** → smooth fast scroll
- **Libraries** → TanStack Virtual / react-window

---

### **Q71: Implement `useInterval` (and a polling hook). Why doesn't plain `setInterval` work well in hooks?**

**🔵 Polished answer:**

**Problem:** `setInterval(() => setCount(count + 1), 1000)` in an effect with `[]` deps captures a **stale** `count` (Q10). Adding `count` to deps **resets the timer each tick**. Dan Abramov's **`useInterval`** solves both: keep the latest callback in a ref, and set the interval **once**.

```jsx
import { useEffect, useRef } from "react";

export function useInterval(callback, delay) {
  const saved = useRef(callback);

  useEffect(() => { saved.current = callback; }, [callback]);    // always the latest closure

  useEffect(() => {
    if (delay === null) return;                                  // null = paused
    const id = setInterval(() => saved.current(), delay);
    return () => clearInterval(id);
  }, [delay]);                                                   // only restarts if delay changes
}

// Usage: counter with pause + adjustable speed
function Counter() {
  const [count, setCount] = useState(0);
  const [running, setRunning] = useState(true);
  useInterval(() => setCount(c => c + 1), running ? 1000 : null);
  return <button onClick={() => setRunning(r => !r)}>{count} {running ? "⏸" : "▶"}</button>;
}

// Polling hook: self-scheduling setTimeout avoids overlapping requests
export function usePolling(fetcher, ms, { enabled = true } = {}) {
  const [data, setData] = useState(null);
  const savedFetcher = useRef(fetcher);
  useEffect(() => { savedFetcher.current = fetcher; });

  useEffect(() => {
    if (!enabled) return;
    let cancelled = false, timer;
    const tick = async () => {
      try { const d = await savedFetcher.current(); if (!cancelled) setData(d); }
      catch { /* handle/log */ }
      finally { if (!cancelled && !document.hidden) timer = setTimeout(tick, ms); }   // wait for completion
    };
    tick();
    return () => { cancelled = true; clearTimeout(timer); };
  }, [ms, enabled]);
  return data;
}
```

**Why `setTimeout` chain for polling:** a slow response won't overlap with the next request; add **exponential backoff** on errors and pause when the tab is hidden (`visibilitychange`). For real-time needs, consider WebSockets/SSE.

**🟢 TL;DR:** Store the callback in a ref updated every render and create the interval once (re-create only if `delay` changes); `delay = null` pauses. For polling prefer a `setTimeout` chain after each response.

**🟠 Key mappings:**
- **Latest-callback ref** → no stale closure
- **`delay = null`** → pause
- **`setTimeout` chain** → no overlapping requests
- **`document.hidden`** → pause when tab inactive

---

### **Q72: Build a mini React Query: a data hook with cache, request de-duplication, and refetch.**

**🔵 Polished answer:**

**Goal:** many components calling `useQuery("user:1", fetcher)` should trigger **one** request, share cached data, and update together.

```jsx
import { useEffect, useSyncExternalStore, useCallback } from "react";

const cache = new Map();        // key → { data, error, status, updatedAt }
const inflight = new Map();     // key → Promise (de-duplication)
const listeners = new Map();    // key → Set<fn>

const notify = (key) => listeners.get(key)?.forEach(fn => fn());
const subscribe = (key) => (fn) => {
  if (!listeners.has(key)) listeners.set(key, new Set());
  listeners.get(key).add(fn);
  return () => listeners.get(key).delete(fn);
};

function fetchQuery(key, fetcher) {
  if (inflight.has(key)) return inflight.get(key);                  // dedupe
  cache.set(key, { ...cache.get(key), status: cache.get(key)?.data ? "refetching" : "loading" });
  notify(key);
  const p = fetcher()
    .then(data => cache.set(key, { data, status: "success", updatedAt: Date.now() }))
    .catch(error => cache.set(key, { ...cache.get(key), error, status: "error" }))
    .finally(() => { inflight.delete(key); notify(key); });
  inflight.set(key, p);
  return p;
}

export function useQuery(key, fetcher, { staleTime = 30_000 } = {}) {
  const entry = useSyncExternalStore(subscribe(key), () => cache.get(key));   // snapshot must be referentially stable
  const refetch = useCallback(() => fetchQuery(key, fetcher), [key, fetcher]);

  useEffect(() => {
    const e = cache.get(key);
    const stale = !e || Date.now() - (e.updatedAt ?? 0) > staleTime;
    if (stale) refetch();                                           // stale-while-revalidate
  }, [key, staleTime, refetch]);

  return { data: entry?.data, error: entry?.error, isLoading: !entry || entry.status === "loading", refetch };
}
```

**Concepts shown:** a global cache keyed by `queryKey`, **in-flight de-duplication**, **stale-while-revalidate**, subscription via `useSyncExternalStore`, manual `refetch`. Missing (and what real libraries add): garbage collection, retries/backoff, window-focus refetch, mutations/invalidation, structural sharing, Suspense mode, devtools.

**🟢 TL;DR:** Module-level cache + in-flight promise map + subscribers; hook subscribes with `useSyncExternalStore` and triggers a fetch when the entry is missing or stale.

**🟠 Key mappings:**
- **`cache` Map** → shared data by key
- **`inflight` Map** → one request per key
- **`staleTime`** → freshness check
- **`useSyncExternalStore`** → component subscription

---

### **Q73: Implement `debounce` and `throttle`, and the hooks `useDebouncedCallback` and `useThrottle`.**

**🔵 Polished answer:**

**Definitions:**
- **Debounce:** run **after** the events stop for `delay` ms (search-as-you-type, resize end, autosave).
- **Throttle:** run **at most once per** `interval` ms (scroll, mousemove, window resize).

```js
// Plain JS
export function debounce(fn, delay) {
  let t;
  const debounced = (...args) => { clearTimeout(t); t = setTimeout(() => fn(...args), delay); };
  debounced.cancel = () => clearTimeout(t);
  return debounced;
}

export function throttle(fn, interval) {
  let last = 0, timer;
  return (...args) => {
    const now = Date.now(), remaining = interval - (now - last);
    if (remaining <= 0) { last = now; fn(...args); }                       // leading edge
    else { clearTimeout(timer); timer = setTimeout(() => { last = Date.now(); fn(...args); }, remaining); } // trailing
  };
}
```

**React hooks:** the naive `debounce(fn)` **inside a component** creates a **new debounced function each render** (timer lost). Keep the debounced function **stable**, and call the **latest** callback.

```jsx
import { useRef, useEffect, useMemo } from "react";

export function useDebouncedCallback(callback, delay) {
  const cbRef = useRef(callback);
  useEffect(() => { cbRef.current = callback; });                          // latest callback

  const debounced = useMemo(() => debounce((...a) => cbRef.current(...a), delay), [delay]);
  useEffect(() => () => debounced.cancel(), [debounced]);                  // cleanup on unmount
  return debounced;
}

export function useThrottle(callback, interval) {
  const cbRef = useRef(callback);
  useEffect(() => { cbRef.current = callback; });
  return useMemo(() => throttle((...a) => cbRef.current(...a), interval), [interval]);
}

// Usage
const onSearch = useDebouncedCallback((q) => api.search(q), 400);
<input onChange={(e) => onSearch(e.target.value)} />
```

| | Debounce | Throttle |
|---|---|---|
| Fires | After quiet period | At regular intervals |
| Best for | Typing, autosave | Scroll, resize, mousemove |

**🟢 TL;DR:** Debounce waits for silence; throttle limits rate. In React keep the wrapped function stable (`useMemo`/`useRef`) and call the latest callback through a ref; cancel on unmount.

**🟠 Key mappings:**
- **Debounce** → `clearTimeout` + `setTimeout`
- **Throttle** → time-gate (+ trailing call)
- **Stable function** → `useMemo` / `useRef`
- **Latest callback ref** → no stale closure

---

### **Q74: Implement a mini Redux (`createStore`, `Provider`, `useSelector`, `useDispatch`).**

**🔵 Polished answer:**

```jsx
import { createContext, useContext, useSyncExternalStore } from "react";

// 1) The store: state + dispatch + subscribe
export function createStore(reducer, preloaded) {
  let state = preloaded ?? reducer(undefined, { type: "@@INIT" });
  const listeners = new Set();

  return {
    getState: () => state,
    dispatch(action) {
      const next = reducer(state, action);
      if (next !== state) {                      // only notify if state actually changed
        state = next;
        listeners.forEach(l => l());
      }
      return action;
    },
    subscribe(listener) {
      listeners.add(listener);
      return () => listeners.delete(listener);   // unsubscribe
    },
  };
}

// 2) React bindings
const StoreCtx = createContext(null);
export const Provider = ({ store, children }) => <StoreCtx.Provider value={store}>{children}</StoreCtx.Provider>;

export function useSelector(selector, isEqual = Object.is) {
  const store = useContext(StoreCtx);
  return useSyncExternalStore(
    store.subscribe,
    () => selector(store.getState()),            // returns same ref if the slice is unchanged → no re-render
    () => selector(store.getState())
  );
}
export const useDispatch = () => useContext(StoreCtx).dispatch;

// 3) Usage
function counter(state = { count: 0 }, action) {
  switch (action.type) {
    case "inc": return { ...state, count: state.count + 1 };
    case "dec": return { ...state, count: state.count - 1 };
    default: return state;
  }
}
const store = createStore(counter);

function Counter() {
  const count = useSelector(s => s.count);       // subscribes to just this slice
  const dispatch = useDispatch();
  return <button onClick={() => dispatch({ type: "inc" })}>{count}</button>;
}
// <Provider store={store}><Counter /></Provider>
```

**Add middleware (thunk) in ~6 lines:**
```js
const applyThunk = (store) => {
  const raw = store.dispatch;
  store.dispatch = (a) => typeof a === "function" ? a(store.dispatch, store.getState) : raw(a);
  return store;
};
```

**Takeaways:** Redux = **state + reducer + subscribers**; React-Redux just **subscribes components to selected slices** via `useSyncExternalStore`; selectors returning **new objects every call** break the equality check and cause infinite/extra renders.

**🟢 TL;DR:** `createStore` holds state, runs the reducer on `dispatch`, notifies subscribers; `useSelector` plugs the store into React with `useSyncExternalStore`; context just delivers the store instance.

**🟠 Key mappings:**
- **`dispatch → reducer → notify`** → core loop
- **`useSyncExternalStore`** → how React subscribes
- **Selector** → pick the slice; same ref = no re-render
- **Thunk** → wrap `dispatch` to accept functions

---

### **Q75: How do `useMemo`, `useCallback`, `useReducer`, and `React.memo` work under the hood?**

**🔵 Polished answer:**

All of them are variations on "**store something in the hook slot, and compare it on later renders**" (see Q51).

```js
// Using the mini engine from Q51 (slots by call order)

function useMemo(factory, deps) {
  const i = cursor++;
  const slot = hooks[i];                                   // { value, deps }
  if (slot && deps && deps.every((d, k) => Object.is(d, slot.deps[k]))) {
    return slot.value;                                     // deps same → reuse cached value
  }
  const value = factory();                                 // recompute
  hooks[i] = { value, deps };
  return value;
}

function useCallback(fn, deps) {
  return useMemo(() => fn, deps);                          // literally this
}

function useRef(initial) {
  return useMemo(() => ({ current: initial }), []);        // a memoized mutable box
}

function useReducer(reducer, initial) {
  const [state, setState] = useState(initial);
  const dispatch = useMemo(() => (action) => setState(s => reducer(s, action)), []);  // stable
  return [state, dispatch];
}

// React.memo (concept)
function memo(Component, areEqual = shallowEqual) {
  let prevProps, prevResult;
  return function Memoized(props) {
    if (prevProps && areEqual(prevProps, props)) return prevResult;   // bail out
    prevProps = props;
    return (prevResult = Component(props));
  };
}
const shallowEqual = (a, b) =>
  Object.keys(a).length === Object.keys(b).length && Object.keys(a).every(k => Object.is(a[k], b[k]));
```

**Facts worth stating:**
- `useCallback(fn, deps)` ≡ `useMemo(() => fn, deps)`.
- `useRef` ≡ `useMemo(() => ({ current: init }), [])`.
- `useReducer` is the more fundamental primitive; **`useState` is `useReducer` with a built-in reducer** (`(s, a) => typeof a === "function" ? a(s) : a`).
- `dispatch`/`setState` identity is **stable**, so they can be omitted from dependency arrays.
- React may **discard** `useMemo` caches (e.g. offscreen) → it's a performance hint, not a semantic guarantee.
- Real `React.memo` is implemented at the fiber level (`bailout` when props are shallow-equal and no pending state/context).

**🟢 TL;DR:** `useMemo` stores `{value, deps}` in the slot and reuses it if deps are `Object.is`-equal; `useCallback`, `useRef`, and `useReducer` are thin layers on these primitives; `React.memo` compares props shallowly to skip a render.

**🟠 Key mappings:**
- **`useCallback(fn)`** → `useMemo(() => fn)`
- **`useState`** → `useReducer` with a basic reducer
- **`useRef`** → memoized `{ current }`
- **`React.memo`** → shallow props bailout

---

### **Q76: How can components communicate? Implement a pub-sub / event bus and compare the patterns.**

**🔵 Polished answer:**

| Relationship | Best technique |
|---|---|
| Parent → child | Props |
| Child → parent | Callback props |
| Siblings | Lift state to the common parent |
| Distant components | Context, global store (Zustand/Redux), URL/search params |
| Imperative commands (focus, play) | Refs + `useImperativeHandle` |
| Decoupled, fire-and-forget events (analytics, toasts, cross-micro-frontend) | **Event bus / pub-sub**, `CustomEvent`, `BroadcastChannel` (cross-tab) |

```jsx
import { useEffect, useRef } from "react";

// Tiny typed-ish event bus (framework agnostic)
export function createEventBus() {
  const handlers = new Map();                                  // event → Set<fn>
  return {
    on(event, fn) {
      if (!handlers.has(event)) handlers.set(event, new Set());
      handlers.get(event).add(fn);
      return () => handlers.get(event)?.delete(fn);            // unsubscribe
    },
    emit(event, payload) { handlers.get(event)?.forEach(fn => fn(payload)); },
  };
}
export const bus = createEventBus();

// React hook
export function useEventBus(event, handler) {
  const saved = useRef(handler);
  useEffect(() => { saved.current = handler; });
  useEffect(() => bus.on(event, (p) => saved.current(p)), [event]);   // returns the unsubscribe function
}

// Usage
function Publisher() { return <button onClick={() => bus.emit("cart:add", { id: 7 })}>Add</button>; }
function Badge() {
  const [n, setN] = useState(0);
  useEventBus("cart:add", () => setN(c => c + 1));
  return <span>{n}</span>;
}
```

**Trade-offs of an event bus:** decoupled, but **hard to trace**, no state persistence, easy to leak if not unsubscribed. Prefer explicit state (props/context/store) for UI data; use buses for cross-cutting notifications.

**🟢 TL;DR:** Use props/callbacks for direct relations, lifting or context/store for shared state, refs for imperative calls, and a pub-sub bus only for decoupled events (with proper unsubscribe).

**🟠 Key mappings:**
- **Down** → props
- **Up** → callbacks
- **Across** → lift state / context / store
- **Decoupled events** → event bus (`on` returns unsubscribe)

---

### **Q77: Build a file upload component with preview, validation, drag-and-drop, and progress.**

**🔵 Polished answer:**

```jsx
import { useState, useEffect, useRef } from "react";

const MAX = 2 * 1024 * 1024, TYPES = ["image/png", "image/jpeg", "image/webp"];

export default function Uploader({ uploadUrl }) {
  const [file, setFile] = useState(null);
  const [preview, setPreview] = useState(null);
  const [error, setError] = useState("");
  const [progress, setProgress] = useState(0);
  const [dragging, setDragging] = useState(false);
  const xhrRef = useRef(null);

  useEffect(() => {                                           // object URL lifecycle
    if (!file) return setPreview(null);
    const url = URL.createObjectURL(file);
    setPreview(url);
    return () => URL.revokeObjectURL(url);                    // avoid memory leak
  }, [file]);

  const pick = (f) => {
    setError(""); setProgress(0);
    if (!f) return;
    if (!TYPES.includes(f.type)) return setError("Only PNG, JPG or WebP allowed");
    if (f.size > MAX) return setError("File must be under 2 MB");
    setFile(f);
  };

  const upload = () => {
    const form = new FormData(); form.append("file", file);
    const xhr = new XMLHttpRequest();                         // fetch has no upload-progress events
    xhrRef.current = xhr;
    xhr.upload.onprogress = (e) => e.lengthComputable && setProgress(Math.round((e.loaded / e.total) * 100));
    xhr.onload = () => (xhr.status < 300 ? setProgress(100) : setError("Upload failed"));
    xhr.onerror = () => setError("Network error");
    xhr.open("POST", uploadUrl);
    xhr.send(form);                                           // don't set Content-Type manually (boundary)
  };

  useEffect(() => () => xhrRef.current?.abort(), []);         // cancel on unmount

  return (
    <div
      onDragOver={(e) => { e.preventDefault(); setDragging(true); }}
      onDragLeave={() => setDragging(false)}
      onDrop={(e) => { e.preventDefault(); setDragging(false); pick(e.dataTransfer.files[0]); }}
      style={{ border: `2px dashed ${dragging ? "#4f46e5" : "#aaa"}`, padding: 24 }}>
      <input type="file" accept={TYPES.join(",")} onChange={(e) => pick(e.target.files[0])} />
      {error && <p role="alert" style={{ color: "crimson" }}>{error}</p>}
      {preview && <img src={preview} alt="Preview" style={{ maxWidth: 200, display: "block" }} />}
      {file && <button onClick={upload}>Upload</button>}
      {progress > 0 && <progress value={progress} max="100">{progress}%</progress>}
    </div>
  );
}
```

**Production extras:** validate again on the **server** (MIME sniffing, size), **presigned URLs** (S3) to upload directly, chunked/resumable uploads, multiple files with a queue + concurrency limit, image compression/crop client-side.

**🟢 TL;DR:** Uncontrolled file input + drag-drop → validate type/size → preview via `URL.createObjectURL` (revoke in cleanup) → upload with `XMLHttpRequest` for progress events.

**🟠 Key mappings:**
- **`createObjectURL` / `revokeObjectURL`** → preview + cleanup
- **`FormData`** → multipart body
- **`xhr.upload.onprogress`** → progress bar
- **Server validation** → never trust client checks

---

### **Q78: Build a search filter that highlights matching text (safely).**

**🔵 Polished answer:**

**Safe approach:** never inject HTML. Split the text into **segments** and wrap matches in `<mark>` elements, so React escapes everything.

```jsx
import { useState, useMemo } from "react";

const escapeRegExp = (s) => s.replace(/[.*+?^${}()|[\]\\]/g, "\\$&");   // user input may contain regex chars

function Highlight({ text, query }) {
  if (!query.trim()) return <>{text}</>;
  const parts = text.split(new RegExp(`(${escapeRegExp(query)})`, "gi"));   // capture group keeps the matches
  return (
    <>
      {parts.map((part, i) =>
        part.toLowerCase() === query.toLowerCase()
          ? <mark key={i}>{part}</mark>
          : <span key={i}>{part}</span>
      )}
    </>
  );
}

export default function FilterList({ items }) {
  const [q, setQ] = useState("");
  const filtered = useMemo(
    () => items.filter(i => i.toLowerCase().includes(q.trim().toLowerCase())),
    [items, q]
  );
  return (
    <>
      <input value={q} onChange={e => setQ(e.target.value)} placeholder="Filter…" aria-label="Filter items" />
      <p aria-live="polite">{filtered.length} result{filtered.length !== 1 && "s"}</p>
      <ul>{filtered.map(i => <li key={i}><Highlight text={i} query={q} /></li>)}</ul>
    </>
  );
}
```

**Why `split` with a capturing group?** `"React hooks".split(/(ho)/gi)` → `["React ", "ho", "oks"]`. Matches land at **odd indexes**, which gives an alternative check `i % 2 === 1` instead of comparing strings (also fixes accent/case edge cases).

🔴 **Pitfalls:** forgetting to escape regex characters (`(`, `*`, `?` throw/behave wrongly); using `dangerouslySetInnerHTML` with user text (XSS); using a global (`g`) regex object with `.test()` repeatedly (stateful `lastIndex`).

**🟢 TL;DR:** Escape the query for RegExp, `split` with a capture group, map segments to `<mark>` vs plain text, and filter with `useMemo`. No HTML injection needed.

**🟠 Key mappings:**
- **`escapeRegExp`** → safe user input in regex
- **`split(/(q)/gi)`** → segments with matches preserved
- **`<mark>`** → semantic highlight
- **No `dangerouslySetInnerHTML`** → XSS-safe

---

### **Q79: Build a Tag / Chips input (add with Enter or comma, remove with Backspace, no duplicates).**

**🔵 Polished answer:**

```jsx
import { useState, useRef } from "react";

export default function TagInput({ value, defaultValue = [], onChange, max = 10 }) {
  const [internal, setInternal] = useState(defaultValue);
  const tags = value ?? internal;                              // controlled or uncontrolled
  const [draft, setDraft] = useState("");
  const inputRef = useRef(null);

  const commit = (next) => { if (value === undefined) setInternal(next); onChange?.(next); };

  const addTag = (raw) => {
    const tag = raw.trim();
    if (!tag || tags.length >= max) return;
    if (tags.some(t => t.toLowerCase() === tag.toLowerCase())) return setDraft("");   // dedupe
    commit([...tags, tag]);
    setDraft("");
  };

  const removeTag = (index) => commit(tags.filter((_, i) => i !== index));

  const onKeyDown = (e) => {
    if (e.key === "Enter" || e.key === ",") { e.preventDefault(); addTag(draft); }
    else if (e.key === "Backspace" && !draft && tags.length) removeTag(tags.length - 1);
  };

  const onPaste = (e) => {
    const text = e.clipboardData.getData("text");
    if (text.includes(",")) {                                   // paste "a,b,c" → three tags
      e.preventDefault();
      const unique = [...new Set(text.split(",").map(s => s.trim()).filter(Boolean))];
      commit([...new Set([...tags, ...unique])].slice(0, max));
    }
  };

  return (
    <div onClick={() => inputRef.current.focus()}
         style={{ display: "flex", flexWrap: "wrap", gap: 6, border: "1px solid #ccc", padding: 6 }}>
      {tags.map((t, i) => (
        <span key={t} style={{ background: "#eef", borderRadius: 12, padding: "2px 8px" }}>
          {t}
          <button type="button" onClick={() => removeTag(i)} aria-label={`Remove ${t}`}>×</button>
        </span>
      ))}
      <input ref={inputRef} value={draft} onChange={e => setDraft(e.target.value)}
             onKeyDown={onKeyDown} onPaste={onPaste} onBlur={() => addTag(draft)}
             placeholder={tags.length ? "" : "Add a tag…"} aria-label="Add tag" style={{ border: 0, outline: 0, flex: 1 }} />
    </div>
  );
}
```

**Notes:** `key={t}` is valid because tags are unique (deduped); supports controlled & uncontrolled usage; suggestions can reuse the Autocomplete from Q52; announce additions/removals with an `aria-live` region.

**🟢 TL;DR:** `tags[]` + `draft` string; Enter/comma adds (dedupe + trim), Backspace on empty removes the last, paste splits by commas; focus the input when the container is clicked.

**🟠 Key mappings:**
- **Enter / comma** → commit tag
- **Backspace on empty draft** → remove last
- **Dedupe by lowercase** → no duplicates
- **Controlled / uncontrolled** → `value` vs `defaultValue`

---

### **Q80: Build a Shopping Cart with `useReducer` + Context (quantities, totals, persistence).**

**🔵 Polished answer:**

```jsx
import { createContext, useContext, useReducer, useEffect, useMemo } from "react";

const CartCtx = createContext(null);

function reducer(state, action) {
  switch (action.type) {
    case "ADD": {
      const existing = state.items[action.item.id];
      const qty = (existing?.qty ?? 0) + 1;
      return { items: { ...state.items, [action.item.id]: { ...action.item, qty } } };
    }
    case "SET_QTY": {
      const { id, qty } = action;
      if (qty <= 0) { const { [id]: _drop, ...rest } = state.items; return { items: rest }; }   // remove at 0
      return { items: { ...state.items, [id]: { ...state.items[id], qty } } };
    }
    case "REMOVE": { const { [action.id]: _drop, ...rest } = state.items; return { items: rest }; }
    case "CLEAR": return { items: {} };
    default: throw new Error("Unknown action " + action.type);
  }
}

const load = () => { try { return JSON.parse(localStorage.getItem("cart")) ?? { items: {} }; } catch { return { items: {} }; } };

export function CartProvider({ children }) {
  const [state, dispatch] = useReducer(reducer, undefined, load);        // lazy init
  useEffect(() => { localStorage.setItem("cart", JSON.stringify(state)); }, [state]);

  const summary = useMemo(() => {                                        // derived, not stored
    const list = Object.values(state.items);
    return {
      list,
      count: list.reduce((n, i) => n + i.qty, 0),
      total: list.reduce((sum, i) => sum + i.price * i.qty, 0),
    };
  }, [state.items]);

  const value = useMemo(() => ({ ...summary, dispatch }), [summary]);
  return <CartCtx.Provider value={value}>{children}</CartCtx.Provider>;
}
export const useCart = () => useContext(CartCtx);

// Usage
function CartBadge() { const { count } = useCart(); return <span>🛒 {count}</span>; }
function CartPage() {
  const { list, total, dispatch } = useCart();
  return (
    <>
      {list.map(i => (
        <div key={i.id}>
          {i.name} ${i.price}
          <button onClick={() => dispatch({ type: "SET_QTY", id: i.id, qty: i.qty - 1 })}>−</button>
          {i.qty}
          <button onClick={() => dispatch({ type: "SET_QTY", id: i.id, qty: i.qty + 1 })}>+</button>
        </div>
      ))}
      <strong>Total: ${total.toFixed(2)}</strong>
    </>
  );
}
```

**Interview talking points:** items keyed by id (O(1) updates) vs array; **derived totals** with `useMemo`; money in **cents (integers)** to avoid floating-point errors; server is the source of truth for prices at checkout; sync cart across tabs with the `storage` event; for bigger apps use Zustand/Redux Toolkit.

**🟢 TL;DR:** Reducer manages `items` keyed by id (add/set-qty/remove/clear), Context exposes derived `count/total` + `dispatch`, persist with an effect, lazy-load initial state.

**🟠 Key mappings:**
- **`items` by id** → quick updates
- **Derived totals** → `useMemo`, not state
- **Cents as integers** → avoid float errors
- **Lazy `useReducer` init** → load from storage

---

## **🧠 SECTION B — Advanced Concepts, Ecosystem & System Design (Q81 – Q100)**

---

### **Q81: React vs Angular vs Vue: how do they differ, and why choose React?**

**🔵 Polished answer:**

| | **React** | **Angular** | **Vue** |
|---|---|---|---|
| Type | **Library** (UI layer) | **Full framework** | Progressive framework |
| Language | JS/TS + JSX | TypeScript (required) | JS/TS + SFC templates |
| Templating | JSX (JS-centric) | HTML templates + directives | HTML templates + directives |
| Data binding | One-way (+ controlled inputs) | Two-way (`ngModel`) + signals | Two-way (`v-model`) |
| Reactivity | Re-render + diff, explicit state setters | Zone.js / **signals** | Proxy-based fine-grained reactivity |
| State mgmt | Choose your own (Redux, Zustand…) | Services + RxJS / NgRx | Pinia |
| Learning curve | Moderate (hooks mental model) | Steep | Gentle |
| Ecosystem | Largest; flexible | Opinionated, batteries-included | Cohesive official ecosystem |
| Meta-framework | Next.js, Remix/React Router | Angular Universal/SSR built in | Nuxt |
| Mobile | React Native | Ionic / NativeScript | Ionic / Quasar |

**Why teams pick React:** huge ecosystem and hiring pool, flexibility, component composition, React Native for mobile, strong tooling, concurrent rendering and Server Components, backing by Meta and a very active community.

**Honest trade-offs:** too many choices (decision fatigue), hooks pitfalls (stale closures, dependency arrays), manual performance tuning (improving via the Compiler), and conventions you must establish yourself.

**Other modern alternatives worth knowing:** Svelte, SolidJS (fine-grained signals, no VDOM), Qwik (resumability).

**🟢 TL;DR:** React is a flexible UI library with the largest ecosystem; Angular is an opinionated full framework; Vue is approachable with fine-grained reactivity. React trades batteries-included for flexibility.

**🟠 Key mappings:**
- **React** → library + ecosystem choices
- **Angular** → framework + TypeScript + DI
- **Vue** → templates + proxy reactivity
- **Solid/Svelte** → compile-time / signals, no VDOM

---

### **Q82: Create React App vs Vite vs Next.js vs Remix / React Router: what should you use today?**

**🔵 Polished answer:**

| Tool | What it is | Notes |
|---|---|---|
| **Create React App (CRA)** | Webpack-based SPA starter | **Deprecated** (officially sunset in early 2025); avoid for new projects |
| **Vite** | Fast dev server (native ESM) + Rollup/Rolldown build | Default for **SPAs/libraries**; instant HMR; React template |
| **Next.js** | Full-stack React framework (App Router, RSC, SSR/SSG/ISR, Server Actions, API routes, image/font optimization) | Most popular choice for production apps with SEO |
| **Remix → React Router v7 (framework mode)** | Web-standards-based full-stack framework with loaders/actions & nested routing | Great data-loading model and progressive enhancement |
| **Parcel / Rsbuild / Turbopack / Webpack** | Bundlers | Usually chosen indirectly via frameworks |
| **Expo** | React Native framework | Mobile |

**Decision guide:**
- Internal dashboard / client-only app / widget → **Vite + React Router**.
- Public site needing SEO, performance, server rendering → **Next.js** (or React Router framework mode).
- Component library → Vite library mode / tsup.
- Mobile → React Native + Expo.

The React team now recommends starting new apps with a **framework** (Next.js, React Router, Expo) for routing, data fetching and code splitting out of the box.

**🟢 TL;DR:** CRA is deprecated. Use Vite for SPAs and a framework (Next.js or React Router v7) when you need SSR/SEO/full-stack features.

**🟠 Key mappings:**
- **SPA** → Vite
- **SSR/SEO/full-stack** → Next.js / React Router (framework mode)
- **Mobile** → Expo
- **CRA** → legacy

---

### **Q83: What is the difference between a React Element, a Component, and an Instance? What must render be (pure)? Explain render vs commit phases.**

**🔵 Polished answer:**

| Term | What it is |
|---|---|
| **Component** | A **function** (or class) that takes props and returns a description of UI: `function Button(props) {...}` |
| **Element** | An **immutable plain object** describing what to render: `{ type: Button, props: {...} }`. Cheap to create |
| **Instance** | The internal **fiber/state** React keeps for a mounted component (you never touch it directly in function components) |

`<Button />` creates an **element**; React uses it to create/update the **instance**.

**Render must be pure:** given the same props, state and context, a component must return the **same JSX**, and must not:
- mutate props/state/variables created outside render,
- make network calls, set timers, read/write the DOM, or log to external systems,
- rely on `Math.random()` / `Date.now()` for output.

Side effects belong in **event handlers** or **effects**. Purity is what lets React **re-run, pause, or discard** renders (Strict Mode, concurrent rendering).

```jsx
// ❌ Impure: mutates something outside the component
let guest = 0;
function Cup() { guest = guest + 1; return <h2>Guest #{guest}</h2>; }   // output depends on how often React renders

// ✅ Pure
function Cup({ guest }) { return <h2>Guest #{guest}</h2>; }
```

**Three steps React follows to show UI:**
1. **Trigger**: initial render or a state update.
2. **Render**: React calls components to compute the next tree (pure, may be interrupted/repeated).
3. **Commit**: React applies the minimum DOM changes, runs `useLayoutEffect`, paints, then `useEffect`.

**Local mutation is fine:** creating and mutating a local array *during* the same render is OK (e.g. building `items` before returning), since nobody else sees it.

**🟢 TL;DR:** Component = function; element = immutable description object; instance = React's internal state record. Render must be pure (no side effects); effects/handlers do side effects after commit.

**🟠 Key mappings:**
- **Element** → `{ type, props }`
- **Pure render** → same input → same output
- **Render phase** → compute; **Commit phase** → apply to DOM
- **Local mutation** → allowed, external mutation → not

---

### **Q84: How does React schedule updates? Explain lanes/priorities, `flushSync`, and when state updates become visible.**

**🔵 Polished answer:**

**Scheduling model (simplified):**
1. A state update gets a **lane** (priority) based on its origin:
   - **Discrete events** (click, keypress) → **SyncLane** (highest; processed at the end of the event).
   - **Continuous events** (scroll, mousemove) → high priority.
   - **Default** (timeouts, network callbacks) → default lane.
   - **Transitions** (`startTransition`) → low priority, interruptible.
   - **Idle/offscreen** → lowest.
2. React's **Scheduler** uses `MessageChannel` to slice work into ~5 ms chunks and yields to the browser, so it stays responsive (concurrent mode).
3. Updates in the same lane/tick are **batched**; one render + commit follows.

**When can I see the new state?** Not immediately: `setState` doesn't change the variable in the *current* closure. You see it **in the next render**.

```jsx
function handle() {
  setCount(c => c + 1);
  console.log(count);        // old value (snapshot)
}
```

**`flushSync`**: force React to apply the update **synchronously** (flush the DOM) so that you can read the DOM right after. Use sparingly (hurts batching/perf).

```jsx
import { flushSync } from "react-dom";

function addTodo(text) {
  flushSync(() => setTodos(t => [...t, { id: Date.now(), text }]));   // DOM updated here
  listRef.current.lastElementChild.scrollIntoView({ behavior: "smooth" });   // can safely read new DOM
}
```

**Better alternatives to reading DOM after update:** `useLayoutEffect` / `useEffect` keyed on the state, or a ref callback.

**Related facts:**
- **Same-value updates** (`Object.is`) may bail out (React sometimes renders the component once more before bailing).
- **`act()`** in tests flushes effects and updates.
- Updates inside `useEffect` run after paint and can cause a second render (visible flicker): use `useLayoutEffect` for layout-affecting changes.

**🟢 TL;DR:** Updates are prioritized into lanes (clicks urgent, transitions low), batched, and rendered in time-sliced chunks. State is visible next render; `flushSync` forces a synchronous flush when you must read the DOM right away.

**🟠 Key mappings:**
- **Discrete event** → sync lane
- **Transition** → low priority, interruptible
- **`flushSync`** → synchronous DOM flush (rare)
- **Batching** → many updates, one render

---

### **Q85: What is the React Compiler and how does it change `useMemo`/`useCallback`/`React.memo` usage?**

**🔵 Polished answer:**

The **React Compiler** (stable v1.0) is a **build-time** Babel/SWC plugin that analyzes your components and hooks and **automatically memoizes** values, functions, and JSX, with fine-grained granularity (even after early returns/conditions, which manual hooks cannot do).

```jsx
// You write plain code:
function TodoList({ todos, filter }) {
  const visible = todos.filter(t => t.status === filter);      // compiler caches this
  const onToggle = (id) => toggle(id);                         // stable when its inputs don't change
  return visible.map(t => <Todo key={t.id} todo={t} onToggle={onToggle} />);
}
// No useMemo / useCallback / React.memo needed
```

**What it requires:** your code must follow the **Rules of React**: pure render, no mutation of props/state, hooks rules. If it can't prove safety, it **skips** that component (it doesn't break it). `eslint-plugin-react-hooks` (compiler rules) and `react-compiler-healthcheck` help find violations.

**Impact on how you write code:**
- Stop sprinkling `useMemo`/`useCallback` by default; write straightforward code first.
- Manual memoization is still valid and sometimes needed (e.g. a stable value as an effect dependency where you want precise control).
- Opt out per function with the `"use no memo"` directive.
- Keep code **idiomatic and immutable**; the compiler rewards purity.

**Important limits:** it optimizes **re-rendering cost**, not algorithmic complexity or bundle size; doesn't fix slow lists (still virtualize), expensive effects, or network waterfalls.

**🟢 TL;DR:** The React Compiler auto-memoizes at build time if your code follows the Rules of React, so manual `useMemo`/`useCallback`/`memo` become mostly unnecessary. Profile before adding them manually.

**🟠 Key mappings:**
- **Build-time auto-memoization** → fewer manual hooks
- **Rules of React** → prerequisite
- **`"use no memo"`** → opt-out directive
- **Not a fix for** → huge lists, slow effects, waterfalls

---

### **Q86: Design the authentication flow in a React app (tokens, refresh, protected routes, logout).**

**🔵 Polished answer:**

**Recommended pattern (SPA + API):**
- **Short-lived access token** (5–15 min) kept **in memory** (JS variable/state).
- **Refresh token** in an **HttpOnly, Secure, SameSite cookie** (not readable by JS). A `/auth/refresh` endpoint issues new access tokens (with **rotation** and revocation).
- On page reload, call `/auth/refresh` (or `/me`) to **bootstrap** the session.
- For third-party login use **OAuth 2.0 / OIDC with Authorization Code + PKCE** (never the implicit flow).

```jsx
// AuthContext.jsx
const AuthCtx = createContext(null);

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const [status, setStatus] = useState("loading");              // loading | authed | anon
  const tokenRef = useRef(null);                                // in-memory access token

  const login = async (creds) => {
    const res = await fetch("/api/auth/login", { method: "POST", credentials: "include",
      headers: { "Content-Type": "application/json" }, body: JSON.stringify(creds) });
    if (!res.ok) throw new Error("Invalid credentials");
    const { accessToken, user } = await res.json();
    tokenRef.current = accessToken; setUser(user); setStatus("authed");
  };

  const refresh = useCallback(async () => {                      // used on boot + on 401
    const res = await fetch("/api/auth/refresh", { method: "POST", credentials: "include" });
    if (!res.ok) { tokenRef.current = null; setUser(null); setStatus("anon"); return null; }
    const { accessToken, user } = await res.json();
    tokenRef.current = accessToken; setUser(user); setStatus("authed");
    return accessToken;
  }, []);

  useEffect(() => { refresh(); }, [refresh]);                    // bootstrap session

  const logout = async () => {
    await fetch("/api/auth/logout", { method: "POST", credentials: "include" });
    tokenRef.current = null; setUser(null); setStatus("anon");
    new BroadcastChannel("auth").postMessage("logout");          // sync other tabs
  };

  // API wrapper with automatic refresh + retry once (single-flight to avoid refresh storms)
  const refreshing = useRef(null);
  const api = useCallback(async (url, opts = {}) => {
    const call = (t) => fetch(url, { ...opts, headers: { ...opts.headers, Authorization: `Bearer ${t}` } });
    let res = await call(tokenRef.current);
    if (res.status === 401) {
      refreshing.current ??= refresh().finally(() => (refreshing.current = null));
      const t = await refreshing.current;
      if (t) res = await call(t);
    }
    return res;
  }, [refresh]);

  const value = useMemo(() => ({ user, status, login, logout, api }), [user, status, api]);
  return <AuthCtx.Provider value={value}>{children}</AuthCtx.Provider>;
}
export const useAuth = () => useContext(AuthCtx);

// ProtectedRoute.jsx
export function ProtectedRoute({ roles }) {
  const { user, status } = useAuth();
  const location = useLocation();
  if (status === "loading") return <FullPageSpinner />;               // avoid redirect flash
  if (!user) return <Navigate to="/login" state={{ from: location }} replace />;
  if (roles && !roles.includes(user.role)) return <Navigate to="/403" replace />;
  return <Outlet />;
}
```

**Key points to state:** client-side guards are **UX only** (the API must enforce authorization); handle **401 vs 403**; deep-link redirect back after login; **single-flight refresh**; clear caches (React Query) on logout; CSRF protection when using cookies; consider **BFF (Backend-for-Frontend)** pattern where tokens never reach the browser.

**🟢 TL;DR:** Access token in memory + refresh token in HttpOnly cookie; bootstrap via refresh; wrap fetch to refresh once on 401; route guard shows a loading state, then redirects; enforce permissions on the server.

**🟠 Key mappings:**
- **Access token** → memory, short-lived
- **Refresh token** → HttpOnly cookie, rotated
- **`status: "loading"`** → prevents redirect flicker
- **Single-flight refresh** → one refresh call for many 401s

---

### **Q87: How do you build real-time features in React (WebSockets, SSE, polling)?**

**🔵 Polished answer:**

| Technique | Direction | Use when |
|---|---|---|
| **Polling** | Client → server repeatedly | Simple, low frequency |
| **Long polling** | Client → server (held open) | Legacy fallback |
| **SSE (EventSource)** | Server → client (one-way) | Live feeds, notifications, progress; auto-reconnect, works over HTTP |
| **WebSocket** | Bidirectional | Chat, collaboration, games, trading |
| **WebRTC** | Peer-to-peer | Video/audio, low-latency data |

```jsx
// useWebSocket with reconnect + exponential backoff
export function useWebSocket(url, onMessage) {
  const [status, setStatus] = useState("connecting");
  const wsRef = useRef(null);
  const handlerRef = useRef(onMessage);
  useEffect(() => { handlerRef.current = onMessage; });

  useEffect(() => {
    let attempts = 0, closedByUs = false, timer;

    const connect = () => {
      const ws = new WebSocket(url);
      wsRef.current = ws;
      ws.onopen = () => { attempts = 0; setStatus("open"); };
      ws.onmessage = (e) => handlerRef.current(JSON.parse(e.data));
      ws.onclose = () => {
        setStatus("closed");
        if (closedByUs) return;
        const delay = Math.min(30_000, 500 * 2 ** attempts++) + Math.random() * 300;   // backoff + jitter
        timer = setTimeout(connect, delay);
      };
    };
    connect();

    return () => { closedByUs = true; clearTimeout(timer); wsRef.current?.close(); };   // cleanup
  }, [url]);

  const send = useCallback((msg) => {
    if (wsRef.current?.readyState === WebSocket.OPEN) wsRef.current.send(JSON.stringify(msg));
  }, []);

  return { status, send };
}

// SSE
useEffect(() => {
  const es = new EventSource("/api/stream");
  es.onmessage = (e) => setEvents(prev => [JSON.parse(e.data), ...prev].slice(0, 100));   // bound memory
  es.onerror = () => { /* browser auto-reconnects */ };
  return () => es.close();
}, []);
```

**Design considerations:** one shared connection (context/singleton), **message batching** to avoid a re-render per message (buffer + `requestAnimationFrame`), heartbeat/ping, auth on connect (token in first message or cookie, not in URL), merge real-time events into the **React Query cache** (`setQueryData`), handle out-of-order/duplicates (sequence IDs), offline queue, scale with Socket.IO / Pusher / Ably / Supabase Realtime.

**🟢 TL;DR:** Choose SSE for one-way feeds, WebSocket for two-way. Wrap in a hook with latest-handler ref, reconnect with backoff, cleanup on unmount, and batch updates to avoid render storms.

**🟠 Key mappings:**
- **SSE** → server push, auto-reconnect
- **WebSocket** → bidirectional
- **Backoff + jitter** → reliable reconnection
- **Update cache** → merge events into Query cache

---

### **Q88: What are micro-frontends and Module Federation? When should you use them?**

**🔵 Polished answer:**

**Micro-frontends** split a large frontend into **independently developed, built, and deployed** pieces owned by different teams (like microservices for the UI).

**Integration approaches:**
| Approach | Notes |
|---|---|
| **Module Federation** (Webpack 5 / Rspack / Vite plugin) | Apps expose and consume modules **at runtime**; share dependencies (React) as singletons |
| **single-spa / Qiankun** | Orchestrate multiple framework apps by route |
| **iframes** | Strong isolation; poor UX/SEO/shared state |
| **Web Components** | Framework-agnostic custom elements |
| **Build-time (npm packages)** | Simple but coupled deploys (a "monorepo with libraries", not true MFE) |
| **Server-side composition / edge includes** | Compose HTML on the server/CDN |

```js
// webpack.config.js: remote (cart team)
new ModuleFederationPlugin({
  name: "cart",
  filename: "remoteEntry.js",
  exposes: { "./CartWidget": "./src/CartWidget" },
  shared: { react: { singleton: true, requiredVersion: "^18.0.0" }, "react-dom": { singleton: true } },
});

// host app
new ModuleFederationPlugin({ name: "shell", remotes: { cart: "cart@https://cdn.example.com/cart/remoteEntry.js" }, shared: { /* same */ } });

// Consume
const CartWidget = React.lazy(() => import("cart/CartWidget"));
<Suspense fallback="Loading…"><ErrorBoundary><CartWidget /></ErrorBoundary></Suspense>
```

**Use when:** many teams, independent release cycles, huge codebase, gradual migration (legacy → modern).
**Avoid when:** small team/app: it adds complexity (versioning of shared deps, duplicate bundles, inconsistent UX, performance cost, harder testing/observability).

**Practices:** shared **design system** and tokens, contract-based communication (custom events/props, not shared global state), isolated CSS (CSS Modules/shadow DOM), versioned remotes with fallbacks, error boundaries around every remote.

**🟢 TL;DR:** Micro-frontends let teams deploy UI slices independently; Module Federation shares code at runtime with singleton React. Use only when org scale justifies the complexity.

**🟠 Key mappings:**
- **`exposes` / `remotes`** → publish / consume modules
- **`shared` singleton** → one React instance
- **Error boundary + Suspense** → resilience around remotes
- **Design system** → consistency

---

### **Q89: How do you implement internationalization (i18n) and localization in React?**

**🔵 Polished answer:**

**Concerns:** translated strings, **pluralization**, interpolation, **date/number/currency formats**, **RTL** layouts, locale detection/persistence, lazy-loading translations, SEO (`hreflang`, locale routes).

**Libraries:** **react-i18next** (most popular), **FormatJS / react-intl** (ICU message format), **LinguiJS**, Next.js built-in i18n routing / `next-intl`.

```jsx
// i18n.js
import i18n from "i18next";
import { initReactI18next } from "react-i18next";
import LanguageDetector from "i18next-browser-languagedetector";

i18n.use(LanguageDetector).use(initReactI18next).init({
  fallbackLng: "en",
  interpolation: { escapeValue: false },                       // React already escapes
  resources: {
    en: { translation: { greeting: "Hello, {{name}}!", items_one: "{{count}} item", items_other: "{{count}} items" } },
    hi: { translation: { greeting: "नमस्ते, {{name}}!", items_one: "{{count}} वस्तु", items_other: "{{count}} वस्तुएँ" } },
  },
});

// Component
import { useTranslation } from "react-i18next";
function Cart({ count }) {
  const { t, i18n } = useTranslation();
  return (
    <>
      <h1>{t("greeting", { name: "Asha" })}</h1>
      <p>{t("items", { count })}</p>                             {/* plural rules per language */}
      <select value={i18n.language} onChange={e => i18n.changeLanguage(e.target.value)}>
        <option value="en">English</option><option value="hi">हिन्दी</option>
      </select>
      <p>{new Intl.NumberFormat(i18n.language, { style: "currency", currency: "INR" }).format(1234.5)}</p>
      <p>{new Intl.DateTimeFormat(i18n.language, { dateStyle: "long" }).format(new Date())}</p>
    </>
  );
}
```

**Best practices:**
- Never concatenate translated fragments; use **whole sentences with placeholders** (word order differs).
- Use the built-in **`Intl`** APIs (`NumberFormat`, `DateTimeFormat`, `PluralRules`, `RelativeTimeFormat`, `ListFormat`).
- **RTL:** set `<html dir="rtl" lang="ar">`, use **CSS logical properties** (`margin-inline-start`).
- Allow **text expansion** (German/Finnish can be ~30% longer); avoid fixed-width containers.
- **Lazy-load** locale bundles; extract keys with tooling; translation management (Crowdin/Lokalise).
- Test with pseudo-locales.

**🟢 TL;DR:** Use react-i18next or react-intl for messages/plurals/interpolation, `Intl` for dates/numbers, logical CSS + `dir` for RTL, lazy-load locales, and never hard-code or concatenate strings.

**🟠 Key mappings:**
- **`t("key", { count })`** → plural-aware translation
- **`Intl.*`** → locale-aware formatting
- **`dir="rtl"` + logical properties** → RTL support
- **Whole sentences** → correct grammar order

---

### **Q90: Compare modern client-state libraries: Zustand, Jotai, Recoil, MobX, and Redux Toolkit.**

**🔵 Polished answer:**

| Library | Model | Strengths | Weaknesses |
|---|---|---|---|
| **Redux Toolkit** | Single store, actions + reducers | Predictable, DevTools/time-travel, huge ecosystem, middleware, RTK Query | More ceremony |
| **Zustand** | Small global store(s) with hooks | Tiny API, no provider, selector-based re-renders, easy to learn | Less structure by default |
| **Jotai** | **Atoms** (bottom-up, atomic state) | Fine-grained re-renders, derived atoms, great for state that is "many small pieces" | Atom graph can sprawl |
| **Recoil** | Atoms + selectors | Similar to Jotai (but no longer actively maintained; avoid for new projects) | Maintenance status |
| **MobX** | Observable objects + auto-tracking | Minimal boilerplate, OO style, fine-grained updates | "Magic," mutable style, learning curve |
| **Context + useReducer** | Built-in | No dependency | Re-render fan-out, no selectors |

```jsx
// Zustand: store + selectors
const useStore = create((set, get) => ({
  count: 0, inc: () => set(s => ({ count: s.count + 1 })),
}));
const count = useStore(s => s.count);

// Jotai: atoms + derived atom
const countAtom = atom(0);
const doubleAtom = atom(get => get(countAtom) * 2);
const [count, setCount] = useAtom(countAtom);
const double = useAtomValue(doubleAtom);
```

**Choosing:** big team/enterprise & strict patterns → **Redux Toolkit**; small/medium app, minimal boilerplate → **Zustand**; many independent pieces of derived state (editors, dashboards, forms) → **Jotai**; OO/domain models → **MobX**. Always keep **server state** in React Query/SWR/RTK Query, not in these stores.

**🟢 TL;DR:** RTK = structured and predictable; Zustand = simple and fast; Jotai = atomic and fine-grained; MobX = observable and implicit. Pair any of them with a server-state library.

**🟠 Key mappings:**
- **Store + reducers** → Redux Toolkit
- **Hook store + selectors** → Zustand
- **Atoms + derived atoms** → Jotai
- **Observables** → MobX

---

### **Q91: How do you debug a React app? (DevTools, Profiler, and common bug patterns)**

**🔵 Polished answer:**

**Tooling:**
- **React DevTools: Components tab** to inspect props/state/hooks/context, edit values live, "Highlight updates when components render".
- **React DevTools: Profiler** to record interactions, see a flamegraph, *why* a component rendered ("Hook X changed", "Props changed", "Parent rendered"), and render duration.
- **Chrome DevTools:** Sources (breakpoints, logpoints, source maps), Network (waterfalls, payload), Performance (long tasks), Memory (leaks), Lighthouse.
- **`StrictMode`** to reveal impure renders; **ESLint** (`react-hooks`) to catch dependency bugs; **TypeScript** for contract bugs.
- **Libraries:** `why-did-you-render`, Redux DevTools, React Query Devtools.

**Systematic approach:** reproduce → minimize → inspect data (props/state) → check network → read the console/stack → bisect code (git bisect) → write a failing test → fix → add regression test.

**Common bug patterns & clues:**

| Symptom | Likely cause |
|---|---|
| UI doesn't update after `setState` | Mutated state (same reference) |
| Value is "one behind" / `console.log(state)` shows old value after setter | Snapshot semantics → use functional update / effect |
| Infinite render loop | `setState` in render, or effect with changing deps (new object/array each render) |
| Effect runs twice in dev | StrictMode (expected) |
| Stale value inside timeout/listener | Stale closure / missing deps |
| Input loses focus on each keystroke | Component defined inside another component, or unstable `key` |
| List item state mixes up | Index as key |
| `Warning: Each child should have a unique key` | Missing/duplicate keys |
| Hydration mismatch | Non-deterministic/browser-only render |
| Whole tree re-renders | Context value recreated every render / state too high |

```jsx
// Quick debugging helper: log why a component re-rendered
function useWhyDidYouRender(name, props) {
  const prev = useRef(props);
  useEffect(() => {
    const changes = Object.entries(props).filter(([k, v]) => !Object.is(prev.current[k], v));
    if (changes.length) console.log(`[${name}] changed:`, Object.fromEntries(changes));
    prev.current = props;
  });
}
```

**🟢 TL;DR:** Use DevTools Components + Profiler ("why did this render?"), Chrome Performance/Network/Memory, linting + StrictMode; learn the classic symptoms (mutation, stale closure, bad keys, effect loops).

**🟠 Key mappings:**
- **Profiler "Why did this render"** → cause of re-render
- **Highlight updates** → visualize wasted renders
- **ESLint `exhaustive-deps`** → catch stale closures
- **Source maps** → debug original code

---

### **Q92: How do you handle errors in async code and log them in production?**

**🔵 Polished answer:**

**Layers of defense:**

| Layer | Handles |
|---|---|
| `try/catch` in handlers / async functions | Event handler + fetch errors (**Error Boundaries do NOT catch these**) |
| **Error Boundaries** | Render/lifecycle errors in the tree (Q21) |
| Data library (`error`, `onError`, `retry`) | Query/mutation failures |
| **Global handlers** | `window.onerror`, `unhandledrejection` as a safety net |
| **Monitoring** (Sentry, Datadog, LogRocket) | Capture + context + source maps + release tracking |
| **UX** | Inline error, retry button, toast, fallback UI |

```jsx
// 1) Typed fetch wrapper: normalize errors
class HttpError extends Error {
  constructor(status, body) { super(body?.message ?? `HTTP ${status}`); this.status = status; this.body = body; }
}
async function http(url, opts) {
  const res = await fetch(url, opts);
  if (!res.ok) throw new HttpError(res.status, await res.json().catch(() => null));
  return res.json();
}

// 2) Handler-level handling
async function onSave() {
  try { await http("/api/save", { method: "POST", body: JSON.stringify(data) }); toast.success("Saved"); }
  catch (e) {
    if (e.status === 401) navigate("/login");
    else if (e.status >= 500) toast.error("Server issue. Try again.");
    else setFieldErrors(e.body?.errors ?? {});
    reportError(e);                                            // log with context
  }
}

// 3) Global safety nets
window.addEventListener("unhandledrejection", (e) => reportError(e.reason));
window.addEventListener("error", (e) => reportError(e.error));

// 4) Sentry + Error Boundary
Sentry.init({ dsn: "...", release: "app@1.4.2", tracesSampleRate: 0.1 });
<Sentry.ErrorBoundary fallback={<ErrorPage />} onError={(e) => /* extra */ null}><App /></Sentry.ErrorBoundary>
```

**Best practices:**
- **Don't swallow errors**; either handle meaningfully or rethrow.
- Show **actionable messages** (not stack traces); keep technical details in logs.
- **Retry with backoff** only for idempotent/transient failures.
- Upload **source maps** privately to the monitoring tool; tag releases and user/session IDs (scrub PII).
- Throw to an Error Boundary from async code when appropriate: `setState(() => { throw err; })`.

**🟢 TL;DR:** `try/catch` for async/handlers, Error Boundaries for render errors, normalized HTTP errors, global `unhandledrejection` net, and a monitoring tool (Sentry) with source maps and release tags.

**🟠 Key mappings:**
- **Async/handler errors** → `try/catch`
- **Render errors** → Error Boundary
- **Uncaught** → `window.onerror` / `unhandledrejection`
- **Production visibility** → Sentry + source maps

---

### **Q93: How do you reduce bundle size? (Tree-shaking, route splitting, prefetching, analysis)**

**🔵 Polished answer:**

**Step 1: measure.** Use `vite-bundle-visualizer`, `webpack-bundle-analyzer`, `source-map-explorer`, or Next.js `@next/bundle-analyzer`. Track **budgets** in CI (e.g. `size-limit`).

**Step 2: apply fixes by impact:**

1. **Route-level code splitting** (`React.lazy`, Next.js automatic splitting).
2. **Lazy-load heavy components/libs** on demand (charts, editors, PDF, maps, emoji pickers) or on interaction.
3. **Tree-shaking:** use **ES modules**; import named exports; prefer libs with `"sideEffects": false`:
   ```js
   import debounce from "lodash/debounce";        // ✅ (or lodash-es)
   import _ from "lodash";                         // ❌ pulls whole library
   ```
4. **Replace heavy dependencies** (`moment` → `date-fns`/`dayjs`; huge icon sets → per-icon imports; `lodash` → native/`es-toolkit`).
5. **De-duplicate** dependencies (npm/pnpm dedupe, single React copy).
6. **Server Components** keep libraries on the server (zero client JS).
7. **Compression & transport:** Brotli/gzip, HTTP/2-3, long-term caching with content-hashed filenames, CDN.
8. **Images/fonts/CSS:** modern formats (AVIF/WebP), subset fonts, purge unused CSS (Tailwind JIT).
9. **Differential/modern builds:** target modern browsers (`browserslist`), avoid unnecessary polyfills.
10. **Remove dead code and feature flags** that are off.

```jsx
// Load a heavy library only when the user clicks
async function exportPdf() {
  const { default: jsPDF } = await import("jspdf");           // separate chunk
  new jsPDF().text("Hello", 10, 10).save("file.pdf");
}

// Prefetch likely next route on hover/idle
const Settings = lazy(() => import(/* webpackPrefetch: true */ "./Settings"));
<Link to="/settings" onMouseEnter={() => import("./Settings")}>Settings</Link>
```

**🟢 TL;DR:** Measure with a bundle analyzer, split by route and by interaction, import only what you use (tree-shaking), swap heavy libs, compress/cache, and prefetch likely next chunks.

**🟠 Key mappings:**
- **`import()`** → split a chunk
- **ES modules + `sideEffects:false`** → tree-shaking works
- **Analyzer + budgets** → find and prevent bloat
- **Prefetch on hover/idle** → fast next navigation

---

### **Q94: How do you add animations in React? (CSS, Framer Motion, performance, enter/exit)**

**🔵 Polished answer:**

**Options:**
| Approach | Use for |
|---|---|
| **CSS transitions/animations/keyframes** | Hover, simple state-driven effects (fast, no JS) |
| **Web Animations API** | Imperative, performant JS animations |
| **Framer Motion (`motion`)** | Declarative animations, gestures, layout animations, enter/exit (`AnimatePresence`) |
| **React Spring** | Physics-based springs |
| **GSAP** | Timelines, complex sequences, scroll triggers |
| **View Transitions API** | Page/route and element transitions |

**The hard part in React is *exit* animations:** when an element is removed from the tree, it disappears immediately. `AnimatePresence` keeps it mounted until its exit animation finishes.

```jsx
import { motion, AnimatePresence } from "framer-motion";      // package now also published as "motion" (motion/react)

function Notifications({ items, onClose }) {
  return (
    <ul>
      <AnimatePresence initial={false}>
        {items.map(n => (
          <motion.li
            key={n.id}                                         // stable key required
            layout                                             // animate position changes
            initial={{ opacity: 0, y: -12, scale: 0.95 }}
            animate={{ opacity: 1, y: 0, scale: 1 }}
            exit={{ opacity: 0, x: 40 }}
            transition={{ type: "spring", stiffness: 400, damping: 30 }}
            onClick={() => onClose(n.id)}>
            {n.text}
          </motion.li>
        ))}
      </AnimatePresence>
    </ul>
  );
}
```

**Performance rules:**
- Animate **`transform` and `opacity`** only (GPU-compositable); avoid animating `width/height/top/left` (layout thrash).
- Don't drive per-frame animation with React state (60 re-renders/s): use CSS variables, refs, or an animation library that updates the DOM directly.
- Use `will-change` sparingly.
- Respect **`prefers-reduced-motion`**:
  ```css
  @media (prefers-reduced-motion: reduce) { * { animation: none !important; transition: none !important; } }
  ```
- **List reorder/FLIP** technique: measure first/last positions, invert with transform, play.

**🟢 TL;DR:** Use CSS for simple transitions, Framer Motion for enter/exit and layout animations (`AnimatePresence`). Animate transform/opacity, avoid per-frame React state, and honor reduced-motion.

**🟠 Key mappings:**
- **`AnimatePresence`** → exit animations
- **`layout` prop** → animated reordering
- **`transform`/`opacity`** → cheap animations
- **`prefers-reduced-motion`** → accessibility

---

### **Q95: How do you integrate non-React libraries (D3, charts, maps, jQuery plugins) into React?**

**🔵 Polished answer:**

**Principle:** let **React own the component boundary**, and let the library own **only its own DOM node**. Use a **ref** to hand the library a container, **initialize in an effect**, **sync props → library** in a separate effect, and **destroy in cleanup**.

```jsx
import L from "leaflet";
import { useRef, useEffect } from "react";

function Map({ center, zoom, markers }) {
  const containerRef = useRef(null);
  const mapRef = useRef(null);                                 // library instance lives in a ref

  // 1) Init once + destroy
  useEffect(() => {
    const map = L.map(containerRef.current).setView(center, zoom);
    L.tileLayer("https://tile.openstreetmap.org/{z}/{x}/{y}.png").addTo(map);
    mapRef.current = map;
    return () => { map.remove(); mapRef.current = null; };     // cleanup (also Strict Mode safe)
  }, []);                                                      // eslint-disable-line (intentional: init once)

  // 2) Sync props → library
  useEffect(() => { mapRef.current?.setView(center, zoom); }, [center, zoom]);

  useEffect(() => {
    const layer = L.layerGroup(markers.map(m => L.marker(m.pos))).addTo(mapRef.current);
    return () => layer.remove();
  }, [markers]);

  return <div ref={containerRef} style={{ height: 400 }} />;    // React never renders children here
}
```

**D3 specifically:** use **D3 for math** (scales, layouts, path generators) and **React for rendering SVG elements** (declarative), unless you need D3 transitions/brush/zoom, which require imperative DOM control in a ref.

```jsx
const x = d3.scaleLinear().domain([0, 100]).range([0, 300]);
return <svg width={300} height={200}>{data.map(d => <circle key={d.id} cx={x(d.v)} cy={50} r={4} />)}</svg>;
```

**Rules:** never let both React and the library mutate the same DOM nodes; keep library state out of React state (or sync it deliberately); make effects Strict-Mode-safe; wrap in a component with a **clean props API**; check for an existing wrapper (`react-leaflet`, `recharts`, `react-chartjs-2`, `visx`).

**🟢 TL;DR:** Give the library a `ref` container, init in `useEffect`, sync props in separate effects, destroy in cleanup; for D3 use it for math and let React render the SVG.

**🟠 Key mappings:**
- **`ref` container** → library's private DOM
- **Init effect + cleanup** → create/destroy instance
- **Prop-sync effects** → keep library updated
- **D3 math + React render** → clean split

---

### **Q96: How do you design a reusable component API? (Variants, polymorphism, composition, defaults)**

**🔵 Polished answer:**

**Guidelines:**
1. **Prefer composition over configuration:** avoid components with 25 boolean props; expose slots/children/compound parts.
2. **Use a `variant`/`size` enum, not many booleans** (`<Button variant="danger" size="sm" />`, not `isDanger isSmall`).
3. **Forward native props & refs:** `{...rest}` onto the root element so consumers can pass `aria-*`, `data-*`, `onClick`, `className`.
4. **Support controlled and uncontrolled** (`value`/`defaultValue`/`onChange`).
5. **Accessible by default:** semantic element, keyboard support, labels, focus styles.
6. **Sensible defaults, minimal required props**, and strongly typed props.
7. **Polymorphic `as` prop** for rendering as a different element/component.
8. **Stable, predictable styling hooks:** `className` merge, CSS variables/tokens, `data-state` attributes.

```tsx
import { cva, type VariantProps } from "class-variance-authority";   // popular variant helper
import clsx from "clsx";

const button = cva("btn", {
  variants: {
    variant: { primary: "btn-primary", ghost: "btn-ghost", danger: "btn-danger" },
    size: { sm: "btn-sm", md: "btn-md", lg: "btn-lg" },
  },
  defaultVariants: { variant: "primary", size: "md" },
});

type ButtonProps<T extends React.ElementType> = {
  as?: T;
  loading?: boolean;
  leftIcon?: React.ReactNode;
} & VariantProps<typeof button> & Omit<React.ComponentPropsWithoutRef<T>, "as">;

export function Button<T extends React.ElementType = "button">(
  { as, variant, size, loading, leftIcon, className, children, ...rest }: ButtonProps<T>
) {
  const Comp = as ?? "button";
  return (
    <Comp className={clsx(button({ variant, size }), className)}
          aria-busy={loading || undefined} disabled={loading || (rest as any).disabled} {...rest}>
      {leftIcon}{children}
    </Comp>
  );
}

// <Button as="a" href="/docs" variant="ghost">Docs</Button>
```

**Anti-patterns:** boolean-prop explosion, requiring consumers to know internals, swallowing `className`/`ref`, tightly coupling to global state, no a11y, breaking changes without deprecation, prop names that mirror implementation instead of intent.

**Ecosystem examples to cite:** Radix UI (headless + compound), shadcn/ui (copy-paste components), Headless UI, Ariakit, React Aria.

**🟢 TL;DR:** Design small, composable, accessible components with variant enums, `...rest` + `ref` forwarding, controlled/uncontrolled support, and an optional polymorphic `as` prop.

**🟠 Key mappings:**
- **Variants enum** → not boolean explosion
- **`...rest`** → pass-through native props
- **`as` prop** → polymorphic rendering
- **Headless + compound** → flexible, accessible

---

### **Q97: Explain the Next.js App Router: layouts, data fetching, caching, Server Actions, and rendering modes.**

**🔵 Polished answer:**

**File-based routing** in `app/`:

```
app/
├─ layout.tsx          # root layout (persists across navigations, doesn't re-render)
├─ page.tsx            # "/"
├─ loading.tsx         # Suspense fallback for the segment
├─ error.tsx           # error boundary ("use client")
├─ not-found.tsx
├─ blog/
│  ├─ page.tsx         # "/blog"
│  └─ [slug]/page.tsx  # "/blog/:slug" (dynamic segment)
└─ api/posts/route.ts  # Route Handler (GET/POST)
```

**Data fetching (Server Components):** `async` components fetch directly; run in parallel with `Promise.all` to avoid waterfalls; stream slower parts with `<Suspense>`.

```tsx
// app/blog/[slug]/page.tsx  (Server Component)
export async function generateStaticParams() {                  // pre-render known slugs (SSG)
  return (await getAllPosts()).map(p => ({ slug: p.slug }));
}

export default async function Post({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;                                 // params is async in recent versions
  const [post, related] = await Promise.all([getPost(slug), getRelated(slug)]);
  return (
    <article>
      <h1>{post.title}</h1>
      <Suspense fallback={<p>Loading comments…</p>}><Comments postId={post.id} /></Suspense>
    </article>
  );
}

// Server Action: mutation without writing an API route
"use server";
import { revalidatePath } from "next/cache";
export async function addComment(formData: FormData) {
  await db.comment.create({ data: { text: String(formData.get("text")) } });
  revalidatePath("/blog");                                       // refresh cached data
}
```

**Rendering modes:** static (build time), dynamic (per request: using cookies/headers/searchParams or uncached fetch), ISR (`revalidate`), streaming with Suspense, Partial Prerendering (static shell + dynamic holes).

**Caching layers (important, and it has changed between versions):** request memoization, data cache, full-route cache, router (client) cache. Default behaviors changed across Next.js 14 → 15 → newer releases (e.g. `fetch` no longer cached by default in 15; newer versions introduce explicit opt-in caching directives). **Always verify caching defaults in the docs for the exact version you use**, and control freshness with `revalidate`, tags (`revalidateTag`) and `revalidatePath`.

**Other features:** `next/image`, `next/font`, `next/link` prefetching, middleware (request-level redirects/auth/i18n), metadata API (`generateMetadata`), parallel/intercepting routes, `"use client"` boundaries.

**🟢 TL;DR:** App Router = nested layouts + Server Components by default + streaming with Suspense + Server Actions for mutations; choose static/dynamic/ISR per route and manage cache freshness with `revalidate*`. Check caching defaults for your version.

**🟠 Key mappings:**
- **`layout.tsx`** → persistent shell
- **`loading.tsx` / `error.tsx`** → Suspense / Error Boundary per segment
- **`generateStaticParams`** → SSG for dynamic routes
- **Server Action** → `"use server"` mutation
- **`revalidatePath/Tag`** → invalidate caches

---

### **Q98: Predict the output: classic React interview puzzles.**

**🔵 Polished answer:**

**Puzzle 1: batching and snapshot**
```jsx
function App() {
  const [count, setCount] = useState(0);
  function handle() {
    setCount(count + 1);
    setCount(count + 1);
    console.log(count);
  }
  return <button onClick={handle}>{count}</button>;
}
```
**Output:** logs `0`; after the click the UI shows **`1`** (both calls use the same snapshot `count = 0`). With `setCount(c => c + 1)` twice it would show `2`.

---

**Puzzle 2: timeout sees old state**
```jsx
function handle() {
  setCount(count + 1);
  setTimeout(() => alert(count), 3000);
}
```
**Output:** alerts the **old** `count` (the value from the render in which the click happened), not the updated one.

---

**Puzzle 3: render and effect order**
```jsx
function Parent() {
  console.log("Parent render");
  useEffect(() => console.log("Parent effect"), []);
  return <Child />;
}
function Child() {
  console.log("Child render");
  useEffect(() => console.log("Child effect"), []);
  return null;
}
```
**Output (production / no StrictMode):**
```
Parent render
Child render
Child effect
Parent effect
```
Render goes top-down; effects run **children first, then parents** (bottom-up). In dev StrictMode you'll see renders (and effects) doubled.

---

**Puzzle 4: `&&` with zero**
```jsx
const items = [];
return <div>{items.length && <List items={items} />}</div>;
```
**Output:** renders the text **`0`**. Fix: `items.length > 0 && ...`.

---

**Puzzle 5: infinite loop**
```jsx
function App() {
  const [data, setData] = useState([]);
  useEffect(() => { setData([1, 2, 3]); });          // no deps
  return <p>{data.length}</p>;
}
```
**Output:** **infinite re-render loop** (new array each time, effect has no deps → runs after every render → sets state → re-render). Fix: add `[]` deps.

---

**Puzzle 6: same value**
```jsx
const [n, setN] = useState(5);
<button onClick={() => setN(5)}>Same</button>
```
**Output:** no visible change; React bails out (`Object.is(5, 5)`); children don't re-render.

---

**Puzzle 7: object state**
```jsx
const [user, setUser] = useState({ name: "A", age: 20 });
setUser({ age: 21 });
```
**Output:** `user.name` becomes **`undefined`**: `setState` **replaces**, it doesn't merge. Use `setUser(u => ({ ...u, age: 21 }))`.

---

**Puzzle 8: function call vs reference**
```jsx
<button onClick={handleClick()}>Click</button>
```
**Output:** `handleClick` runs **during render** (and if it sets state → infinite loop). Use `onClick={handleClick}` or `onClick={() => handleClick()}`.

**🟢 TL;DR:** Remember: state is a snapshot; updates batch; setters replace; effects run child-first; `0 &&` renders `0`; effects without deps loop if they set state.

**🟠 Key mappings:**
- **Snapshot** → handlers/timeouts see old values
- **Effect order** → child → parent
- **`setState` object** → replaces, no merge
- **Missing deps** → run every render

---

### **Q99: How would you migrate a legacy class-based React app to hooks, or upgrade to React 18/19?**

**🔵 Polished answer:**

**Principle:** migrate **incrementally**; classes and function components interoperate fine, so there's no need for a big-bang rewrite.

**Upgrade path (e.g. 16/17 → 18 → 19):**
1. **Get tests and CI green first**; add tests around critical flows (RTL/Playwright).
2. **Update dependencies** (React Router, Redux, testing libraries, UI kits) to versions that support the target React. Check peer dependency ranges.
3. **React 17 → 18:** replace `ReactDOM.render` with **`createRoot`** (`hydrateRoot` for SSR); expect **automatic batching** (rarely causes issues: use `flushSync` if needed); in tests set `IS_REACT_ACT_ENVIRONMENT`; Strict Mode double-effects may expose bugs in dev.
4. **React 18 → 19:** remove deprecated APIs (`ReactDOM.render`, `unmountComponentAtNode`, string refs, legacy context, `propTypes`/`defaultProps` on function components, `forwardRef` no longer required), use the official **codemods** (`npx codemod react/19/migration-recipe`), adopt new features where valuable (Actions, `use`, ref as prop).
5. Run in **StrictMode** and fix warnings; enable `eslint-plugin-react-hooks`.

**Class → hooks conversion (strangler approach):**
- Convert **leaf components first**, then work up. Prioritize files you're already editing.
- Map lifecycle: `componentDidMount/Update/WillUnmount` → `useEffect`; `this.state` → `useState`/`useReducer`; instance fields → `useRef`; `shouldComponentUpdate` → `React.memo`; **context** → `useContext`.
- Extract duplicated logic from HOCs/render props into **custom hooks**.
- Keep **error boundaries as classes** (or `react-error-boundary`).
- Wrap legacy classes with hooks-based wrappers when needed:
  ```jsx
  function withRouterHooks(Wrapped) {
    return (props) => <Wrapped {...props} navigate={useNavigate()} params={useParams()} />;
  }
  ```

**Risk management:** feature flags, canary/gradual rollout, visual regression tests, monitoring error rates after release, keep PRs small and reversible.

**🟢 TL;DR:** Upgrade dependencies and tests first, switch to `createRoot`, use official codemods for 19, convert classes to hooks incrementally (leaf-first), keep error boundaries as classes, and roll out gradually with monitoring.

**🟠 Key mappings:**
- **`ReactDOM.render` → `createRoot`** → React 18 gate
- **Codemods** → automate React 19 changes
- **Strangler pattern** → convert gradually
- **Feature flags + monitoring** → safe rollout

---

### **Q100: System design: design the frontend of a real-time chat application (or news feed) using React.**

**🔵 Polished answer:**

**Step 1: Clarify requirements.**
- *Functional:* 1:1 + group chats, message history with pagination, real-time delivery, typing indicators, read receipts, attachments, search, notifications.
- *Non-functional:* low latency, works on flaky networks, smooth scroll with 10k+ messages, accessibility, i18n, security, mobile-friendly.

**Step 2: High-level architecture.**

```
┌──────────────────────────────── React App ────────────────────────────────┐
│ Router ── Layout ── Sidebar(ConversationList) ── ChatWindow                │
│                                         ├─ MessageList (virtualized)       │
│                                         ├─ TypingIndicator                 │
│                                         └─ Composer (input, attachments)   │
│                                                                            │
│ State:  React Query (server state: conversations, messages pages)          │
│         Zustand (UI state: active chat, drafts, presence)                  │
│ Realtime: WebSocket client (singleton) → updates Query cache               │
│ Services: API client (auth, retry), upload (presigned URL), notifications  │
└────────────────────────────────────────────────────────────────────────────┘
          ↕ REST/GraphQL (history, search)        ↕ WebSocket (events)
```

**Step 3: Data model (client).**
```ts
type Message = { id: string; clientId: string; chatId: string; senderId: string; text: string;
                 createdAt: number; status: "sending" | "sent" | "delivered" | "read" | "failed" };
```
`clientId` (UUID) is generated on the client so the **optimistic message** can be matched with the server's echo.

**Step 4: Key flows.**

*Send message (optimistic UI):*
```tsx
function useSendMessage(chatId: string) {
  const qc = useQueryClient();
  return useMutation({
    mutationFn: (m: NewMessage) => api.post(`/chats/${chatId}/messages`, m),
    onMutate: async (m) => {
      await qc.cancelQueries({ queryKey: ["messages", chatId] });
      qc.setQueryData(["messages", chatId], (old: Message[] = []) =>
        [...old, { ...m, id: m.clientId, status: "sending", createdAt: Date.now() }]);
    },
    onError: (_e, m) => markFailed(qc, chatId, m.clientId),          // show "Retry"
    onSuccess: (saved, m) => replaceByClientId(qc, chatId, m.clientId, saved),
  });
}
```

*Receive message (WebSocket):* the socket handler merges into the cache and **dedupes by `id`/`clientId`**; updates unread counts; shows a notification if the chat isn't active.

*History / infinite scroll upward:* cursor pagination (`before=<messageId>`) with `useInfiniteQuery`; **preserve scroll position** when prepending; auto-scroll to bottom only if the user is already near the bottom.

*Rendering performance:* **virtualized list** with dynamic row heights (TanStack Virtual/react-virtuoso); `React.memo` message rows; batch incoming socket events (buffer ~50-100 ms); avoid re-rendering the whole list on every keystroke (composer state is local to `Composer`).

*Typing indicators / presence:* throttle outgoing `typing` events (e.g. once per 2 s); expire remote typing after 3-5 s timeout.

*Reconnection & offline:* exponential backoff with jitter; on reconnect fetch **missed messages since `lastEventId`**; queue unsent messages (IndexedDB) and flush when online; handle ordering using server timestamps/sequence numbers.

**Step 5: Cross-cutting concerns.**
- **Security:** sanitize rendered content (links/markdown), strict CSP, auth via HttpOnly cookies/short-lived tokens, validate file type/size, E2E encryption discussion if needed.
- **Accessibility:** `aria-live="polite"` for new messages, keyboard navigation, focus management, reduced motion.
- **Performance:** code-split the app shell vs. chat view, lazy-load emoji picker/attachments preview, image thumbnails, CDN.
- **Observability:** Sentry, WebSocket health metrics, delivery latency, message failure rate; feature flags.
- **Testing:** unit (reducers/hooks), component (RTL + MSW + mock WebSocket), E2E (Playwright with two browser contexts).
- **Scalability of the UI team:** feature-based folders, design system, TypeScript.

**Trade-off talk to include:** WebSocket vs SSE (bi-directional need), React Query cache as the source of truth vs a normalized Redux store, virtualization complexity vs DOM size, optimistic UI vs consistency, pagination strategy (cursor vs offset).

**🟢 TL;DR:** Server state in React Query + WebSocket events merged into the cache, UI state in a small store, optimistic sends with `clientId`, cursor-paginated virtualized message list, resilient reconnection with replay, plus a11y/security/perf/observability.

**🟠 Key mappings:**
- **`clientId`** → match optimistic message to server echo
- **Cursor pagination** → stable history loading
- **Virtualization** → smooth long lists
- **Backoff + replay since `lastEventId`** → reliable real-time
- **Query cache as source of truth** → consistent updates

---
---

# **🎯 FINAL REVISION CHEAT SHEET**

| Topic | One-liner to remember |
|---|---|
| **Virtual DOM** | Describe UI as objects → diff → minimal DOM commits |
| **State** | Snapshot per render; use functional updates; never mutate |
| **Effects** | Sync with the outside world; deps = reactive values; always clean up |
| **Keys** | Stable identity among siblings; not index/random |
| **Memoization** | Profile first; `memo` + stable props; Compiler may do it for you |
| **Context** | Transport for low-frequency globals; split and memoize value |
| **Hooks rules** | Same order every render; top level only |
| **Custom hooks** | Share logic, not state |
| **Forms** | Controlled for live logic, uncontrolled/RHF for performance |
| **Server state** | React Query/SWR; don't hand-roll caching |
| **React 18/19** | Concurrent rendering, Transitions, Actions, `use`, Server Components |
| **Security** | Don't trust the client; avoid `dangerouslySetInnerHTML`; HttpOnly cookies |
| **Performance** | Colocate state, split bundles, virtualize lists, measure with Profiler |

## **💡 Interview Strategy Tips**

1. **Start with a one-line definition (TL;DR), then go deeper.**
2. **Always mention trade-offs**: "It depends on…", then pick one and justify.
3. **Write clean code in machine-coding rounds:** clarify requirements, plan the state, build the happy path, then handle edge cases (empty, loading, error, a11y).
4. **Name the pitfalls** (stale closures, mutation, missing keys); it signals real experience.
5. **Talk about testing, accessibility and performance** even if not asked.
6. **Think aloud**; interviewers grade your reasoning as much as the final code.

---

**✅ End of file. Good luck with your interviews! 🚀**
