# JavaScript Scope Variables

A **scope variable** refers to a variable that is accessible only within a certain part of a program, depending on where it is declared.  
In JavaScript, the **scope** determines the lifetime and visibility of a variable.

---

## Types of Scope in JavaScript

### 1. Global Scope
- Variables declared outside all functions.  
- Accessible everywhere.

```js
var globalVar = "I am global";

function show() {
  console.log(globalVar); // accessible
}
```

---

### 2. Function Scope 
- Variables declared with `var` inside a function are accessible only inside that function.

```js
function demo() {
  var x = 10;
  console.log(x); // 10
}
// console.log(x); // ReferenceError
```

---

### 3. Block Scope
- Variables declared with `let` and `const` inside `{ }` are only accessible inside that block.

```js
{
  let a = 5;
  const b = 10;
  console.log(a, b); // works
}
// console.log(a, b); // ReferenceError
```

---

### 4. Module Scope (ES Modules)
- In ES6 modules, variables are scoped to the module file by default.

```js
// file1.js
const secret = "hidden";
export const name = "Alice";

// file2.js
import { name } from "./file1.js";
console.log(name);     // Alice
// console.log(secret); // Error
```

---

## ✅ Summary
- **Global scope** → accessible everywhere.  
- **Function scope** → only inside the function.  
- **Block scope** → `{}` with `let`/`const`.  
- **Module scope** → isolated per file in ES modules.

