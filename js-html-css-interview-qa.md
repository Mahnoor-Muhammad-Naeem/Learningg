# JavaScript • HTML • CSS — Interview Q&A (with Examples)
# JavaScript • HTML • CSS — Interview Q&A (with Examples)

> A compact, print-ready markdown file covering your listed JavaScript questions **plus** extra JS/HTML/CSS items. Each answer includes clear examples.

---

## JavaScript — Core Questions & Answers

### 1) Difference between `var`, `let`, and `const`
- **`var`**: function-scoped, **hoisted** with value `undefined`, can be **redeclared**, ignores block scope.
- **`let`**: block-scoped, hoisted but in **Temporal Dead Zone (TDZ)** until initialized, cannot be redeclared in same scope.
- **`const`**: like `let` but **must** be initialized and **binding** can’t be reassigned (object contents can still mutate).

```js
function demo() {
  console.log(a); // undefined (var hoists)
  // console.log(b); // ReferenceError (TDZ)
  var a = 1;
  let b = 2;
  const c = 3;
}
```

---

### 2) What is a closure and how do you use it?
A **closure** is when a function “remembers” the lexical scope in which it was created, even if called later elsewhere.

```js
function counter(start = 0) {
  let n = start;
  return function next() {
    return ++n;
  };
}
const c = counter(5);
c(); // 6
c(); // 7  <-- `next` closes over `n`
```

Use cases: encapsulation, memoization, event handlers, function factories.

---

### 3) How does the event loop work in JavaScript?
JS runs on a **single thread**. The **call stack** executes synchronous code. Asynchronous tasks (timers, fetch, I/O) run in environment APIs and queue callbacks. The **event loop** pulls tasks into the stack when it’s empty. **Microtasks** (e.g., `Promise` callbacks) run **before** macrotasks (`setTimeout`).

Order:
1. Run current stack.
2. Drain **microtask** queue (`then`/`catch`/`finally`, `queueMicrotask`).
3. Run one **macrotask** (`setTimeout`, UI events), then repeat.

```js
console.log(1);
setTimeout(() => console.log(2));
Promise.resolve().then(() => console.log(3));
console.log(4);
// 1,4,3,2
```

---

### 4) How many types of scopes are in JS?
- **Global scope**
- **Function scope**
- **Block scope** (`let`/`const`)
- **Module scope** (ES modules)
All form the **lexical scope chain**.

---

### 5) Higher-Order Function (HOF) in JS
A function that **takes** one or more functions as arguments and/or **returns** a function.

```js
const twice = f => x => f(f(x));
const inc = x => x + 1;
twice(inc)(3); // 5
```

Built-ins: `map`, `filter`, `reduce`, `forEach`.

---

### 6) Why are functions “first-class citizens” in JS?
Because functions can be **stored**, **passed**, **returned**, and **assigned** like any other value.

```js
const ops = [Math.max, Math.min];
ops[0](3, 7); // 7
```

---

### 7) What are Callbacks?
Functions passed into other functions to be invoked later (often after async work). Risk: **callback hell**.

```js
fs.readFile("a.txt", "utf8", (err, data) => {
  if (err) return console.error(err);
  console.log(data);
});
```

---

### 8) What are Promises?
An object representing a future value: **pending → fulfilled/rejected**. Flatten async flow and support chaining.

```js
fetch("/api")
  .then(res => res.json())
  .then(data => console.log(data))
  .catch(console.error)
  .finally(() => console.log("done"));
```

With `async/await`:

```js
try {
  const res = await fetch("/api");
  const data = await res.json();
} catch (e) { /* ... */ }
```

---

### 9) Is JavaScript synchronous or asynchronous? How?
JS is **synchronously** single-threaded by default but **handles async** via environment APIs, **Promises/async-await**, and the **event loop** (microtasks/macrotasks).

---

### 10) Explain destructuring
Shorthand to unpack arrays/objects.

```js
// array
const [first, , third = 0, ...rest] = [10, 20, 30, 40, 50];
// object + defaults + rename
const user = { id: 1, name: "Ada", role: "admin" };
const { id, name: fullName, active = true } = user;
```

---

### 11) `map` vs `forEach`
- **`map`**: transforms and **returns a new array** (pure).
- **`forEach`**: iterates and returns **undefined** (side-effects).

```js
[1,2,3].map(x => x * 2);       // [2,4,6]
[1,2,3].forEach(x => console.log(x)); // logs, returns undefined
```

---

### 12) Shallow vs Deep copy — and how to create them
- **Shallow copy**: copies top-level; nested objects share references.
  - `Object.assign({}, obj)`
  - `{ ...obj }`
  - `[...arr]`, `arr.slice()`
- **Deep copy**: recursively copies.
  - `structuredClone(obj)` (modern, keeps types like Map/Set/Date)
  - `JSON.parse(JSON.stringify(obj))` (loses functions/undefined/Date)
  - Libraries like `lodash.cloneDeep`

```js
const deep = structuredClone(nested);
```

---

### 13) `while` vs `do...while`
- **`while`**: checks condition **before** body; may run **0** times.
- **`do...while`**: runs body **once** then checks; runs **at least once**.

```js
let i = 0;
while (i > 0) i++; // never runs
do { i++; } while (i < 1); // runs once
```

---

### 14) `for` loop vs `map`
- **`for`**: generic iteration, can `break`/`continue`, side-effects common.
- **`map`**: functional transform, returns new array, no `break` (but you can `return` inside callback).

Use `for` for control-flow; `map` for building new arrays.

---

### 15) What is the Temporal Dead Zone (TDZ)?
The period between a block’s start and the variable’s initialization where `let`/`const` variables exist but are **uninitialized**. Accessing them throws `ReferenceError`.

```js
{
  // console.log(x); // ReferenceError
  let x = 1;
}
```

---

### 16) Hoisting
Declarations are moved to the top of their scope:
- `var` and **function declarations** hoist; `var` initializes to `undefined`.
- `let`/`const` hoist **without** initialization → TDZ applies.

```js
foo(); // works
function foo(){}

console.log(a); // undefined
var a = 1;
```

---

### 17) `null` vs `undefined`
- **`undefined`**: variable declared but not assigned; missing property; default param.
- **`null`**: explicit “no value” you assign intentionally.

```js
let x;        // undefined
let y = null; // explicitly empty
```

---

### 18) Traditional functions vs Arrow functions
- **`function`**: has its own `this`, `arguments`, can be used as constructor.
- **Arrow**: **lexically** binds `this`, no `arguments`, not constructible, concise.

```js
const obj = {
  id: 1,
  regular() { return this.id; },      // 1
  arrow: () => this?.id               // undefined (outer `this`)
};
```

---

### 19) Debouncing vs Throttling
- **Debounce**: wait for silence; run after user stops triggering.
- **Throttle**: limit calls to at most once per interval.

```js
// Debounce
const debounce = (fn, delay=200) => {
  let t;
  return (...args) => {
    clearTimeout(t);
    t = setTimeout(() => fn(...args), delay);
  };
};

// Throttle
const throttle = (fn, interval=200) => {
  let last = 0, timer;
  return (...args) => {
    const now = Date.now();
    const remaining = interval - (now - last);
    if (remaining <= 0) { last = now; fn(...args); }
    else if (!timer) {
      timer = setTimeout(() => { last = Date.now(); timer = null; fn(...args); }, remaining);
    }
  };
};
```

---

### 20) Ways to create objects in JavaScript
- **Object literal**: `const o = {a:1};`
- **`new Object()`**: `const o = new Object();`
- **Factory function**: `const make = (x)=>({x});`
- **Constructor function + `new`**:
  ```js
  function Person(n){ this.name = n; }
  const p = new Person('Ada');
  ```
- **ES6 Class**:
  ```js
  class Person { constructor(n){ this.name = n; } }
  ```
- **`Object.create(proto)`**:
  ```js
  const o = Object.create(null); // no prototype
  ```
- **Cloning**: `{...src}`, `Object.assign({}, src)`, `structuredClone(src)`.

---

### 21) Explain `this` keyword
`this` is **dynamic** (except in arrow functions which capture lexical `this`).
- **Function call**: `this` = `undefined` (strict) / global (sloppy).
- **Method call**: `this` = object before dot.
- **Constructor (`new`)**: `this` = new instance.
- **`call`/`apply`/`bind`**: explicitly set.

```js
const o = { x: 42, getX(){ return this.x; } };
o.getX();                // 42
const g = o.getX;
g();                     // undefined (strict)
g.call({x: 1});          // 1
```

---

### 22) Difference between `axios` and `fetch`
- **Fetch**: built-in; only rejects on **network errors**; must check `res.ok`; requires manual JSON & timeout logic.
- **Axios**: third-party; rejects on **HTTP errors** by default; auto JSON transform; interceptors; **cancellation** and **timeouts** built-in; better older browser support.

```js
// fetch
const res = await fetch("/api");
if (!res.ok) throw new Error(res.status);
const data = await res.json();

// axios
import axios from "axios";
const { data } = await axios.get("/api", { timeout: 3000 });
```

---

## Extra JavaScript Questions (with Answers)

### 23) What is optional chaining and nullish coalescing?
- **Optional chaining** `?.` safely accesses nested properties.
- **Nullish coalescing** `??` uses right side only if left is `null` or `undefined`.

```js
const city = user?.address?.city ?? "Unknown";
```

---

### 24) What is the module system (ESM vs CJS)?
- **ESM** (`import/export`) is **static** and tree-shakable.
- **CJS** (`require/module.exports`) is **dynamic**.
Use ESM in modern browsers and Node (with `"type":"module"`).

---

### 25) What are generators and iterators?
**Generators** (`function*`) produce iterators and can pause execution with `yield`.

```js
function* range(a, b) { for (let i=a; i<=b; i++) yield i; }
[...range(3,5)]; // [3,4,5]
```

---

### 26) What is `WeakMap`/`WeakSet` good for?
They hold **weak references** to keys (objects), allowing garbage collection; great for caching metadata without memory leaks.

```js
const cache = new WeakMap();
```

---

### 27) What is event delegation?
Attach a single listener to a parent and handle child events via **bubbling**, improving performance.

```js
document.body.addEventListener("click", e => {
  if (e.target.matches(".btn")) { /* ... */ }
});
```

---

## HTML — Questions & Answers

### 28) What are semantic HTML elements and why use them?
Tags like `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<footer>`, `<figure>` convey **meaning**, improve **accessibility/SEO**, and help screen readers.

```html
<main>
  <article>
    <h1>Post</h1>
    <section>...</section>
  </article>
</main>
```

---

### 29) Difference between `<section>` and `<div>`?
- **`<section>`**: semantic grouping with a heading (thematically related content).
- **`<div>`**: generic container with no semantic meaning.

---

### 30) How do forms handle accessibility?
Use **label/input** associations, proper types, ARIA only when necessary.

```html
<label for="email">Email</label>
<input id="email" type="email" required aria-describedby="help">
<small id="help">We’ll never share your email.</small>
```

---

### 31) What is the purpose of `meta viewport`?
Controls layout on mobile devices.

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

---

### 32) How to load scripts efficiently?
- Place `<script type="module">` or use `defer` to avoid blocking.
- `async` for independent scripts (analytics).

```html
<script src="app.js" defer></script>
```

---

## CSS — Questions & Answers

### 33) Specificity & cascade order?
Inline styles > IDs > classes/attributes/pseudo-classes > elements/pseudo-elements. Later rules of equal specificity override earlier ones.

---

### 34) Flexbox vs Grid?
- **Flexbox**: 1-dimension (row **or** column), content-driven.
- **Grid**: 2-dimension (rows **and** columns), layout-driven.

```css
/* Flex row */
.container { display:flex; gap:1rem; }

/* Grid */
.grid { display:grid; grid-template-columns: repeat(3, 1fr); gap:1rem; }
```

---

### 35) Box model and `box-sizing`
Content + padding + border (+ margin). `box-sizing: border-box;` makes width include padding & border (easier layouts).

```css
* { box-sizing: border-box; }
```

---

### 36) Responsive design techniques
Fluid grids (`%, fr`), media queries, `min()`/`max()`/`clamp()`, responsive images (`<picture>`, `srcset`), and modern units (`vw`, `vh`, `rem`, `svh`, `lvh`).

```css
h1 { font-size: clamp(1.5rem, 2.5vw, 3rem); }
@media (max-width: 600px) { .sidebar { display:none; } }
```

---

### 37) CSS position values
`static`, `relative`, `absolute`, `fixed`, `sticky`. Use `sticky` for headers that stick while scrolling.

```css
header { position: sticky; top: 0; }
```

---

## Practical Snippets (Grab-and-Go)

### Promise utilities

```js
// All settled with type guard
const results = await Promise.allSettled(urls.map(u => fetch(u)));
const ok = results
  .filter(r => r.status === "fulfilled" && r.value.ok)
  .map(r => r.value);
```

### Safe deep clone

```js
const deepClone = obj => structuredClone(obj);
```

### Retry with backoff

```js
const retry = async (fn, times=3, base=200) => {
  let last;
  for (let i=0;i<times;i++){
    try { return await fn(); }
    catch (e) { last = e; await new Promise(r => setTimeout(r, base * 2**i)); }
  }
  throw last;
};
```

### Event delegation (buttons)

```js
document.addEventListener("click", e => {
  const btn = e.target.closest("[data-action]");
  if (!btn) return;
  const action = btn.dataset.action;
  // handle actions...
});
```

---

## Quick Comparison Tables

### Copying Methods

| Method                                | Type      | Preserves special types |
|---------------------------------------|-----------|--------------------------|
| `{...obj}`, `Object.assign`           | Shallow   | N/A                      |
| `structuredClone(obj)`                | Deep      | Yes (Map/Set/Date/Blob)  |
| `JSON.parse(JSON.stringify(obj))`     | Deep-ish  | No (drops functions/Date)|

### Async Building Blocks

| Concept      | What it is                      | Error handling                   |
|--------------|----------------------------------|----------------------------------|
| Callback     | Function passed to be called     | Convention `(err, data)`         |
| Promise      | Value over time                  | `.catch()` / rejection           |
| async/await  | Promise syntax sugar             | `try/catch`                      |
| Observable*  | Stream over time (RxJS, etc.)    | Operators, subscriptions         |

\* Not native, but common in front-end stacks.

---

## Bonus HTML/CSS/JS Mini-Tasks (with answers)

1. **Center a div horizontally & vertically with CSS Grid**
   ```css
   .center { display:grid; place-items:center; min-height:100vh; }
   ```

2. **Accessible skip link**
   ```html
   <a class="skip" href="#main">Skip to content</a>
   <main id="main">...</main>
   ```

3. **Lazy-load images**
   ```html
   <img src="photo.jpg" loading="lazy" alt="...">
   ```

4. **Prevent layout shift for images**
   ```html
   <img src="..." width="640" height="360" alt="">
   ```

5. **Form validation (constraint API)**
   ```html
   <input type="email" required>
   <button onclick="this.previousElementSibling.reportValidity()">Check</button>
   ```

---

## Final Tips for Interviews

- Prefer **pure functions** and **immutability** where possible.
- Know **microtask vs macrotask** ordering.
- Use **`async/await`** with **`try/catch`** and meaningful errors.
- Reach for **`structuredClone`** for deep copies in modern environments.
- Use **semantic HTML** and **accessible** form patterns.
- Choose **Grid** for page layout, **Flex** for alignment along one axis.

---

*End of markdown file.*
