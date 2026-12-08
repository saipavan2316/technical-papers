# JavaScript – Quick Technical Revision Notes

Short explanations and small examples for quick revision. Examples use modern JavaScript unless stated otherwise.

## 1. Different data types in JavaScript

JavaScript has **7 primitive types** and objects.

| Type | Example |
|---|---|
| String | `"Pavan"` |
| Number | `25`, `3.14` |
| BigInt | `123n` |
| Boolean | `true`, `false` |
| Undefined | `undefined` |
| Null | `null` |
| Symbol | `Symbol("id")` |
| Object | `{ name: "Pavan" }` |

Arrays and functions are also objects.

```js
const name = "Pavan";
const age = 23;
const skills = ["JS", "Python"];
const user = { name: "Pavan" };

console.log(typeof name);   // string
console.log(typeof age);    // number
console.log(typeof skills); // object
```

Primitive values are immutable. Objects can be modified.

## 2. Scopes in JavaScript

Scope decides where a variable can be accessed.

- **Global scope:** accessible throughout its applicable script/module.
- **Function scope:** accessible only inside the function.
- **Block scope:** accessible only inside `{}` when declared with `let` or `const`.
- **Lexical scope:** inner functions can access variables from their outer scope.

```js
const appName = "Tracker";

function show() {
    const message = "Hello";

    if (true) {
        let city = "Bengaluru";
        console.log(appName, message, city);
    }
}
```

## 3. `let`, `var`, and `const`

| Feature | `var` | `let` | `const` |
|---|---|---|---|
| Scope | Function | Block | Block |
| Reassign | Yes | Yes | No |
| Redeclare in same scope | Yes | No | No |
| Must initialize | No | No | Yes |

```js
let age = 22;
age = 23;

const name = "Pavan";
// name = "Sai"; // Error

const user = { city: "Warangal" };
user.city = "Bengaluru"; // Allowed
```

Use `const` by default, `let` when reassignment is needed, and avoid `var`.

## 4. Why must we not use `var`?

`var` is function-scoped, allows redeclaration, and can cause unexpected behavior in loops.

```js
if (true) {
    var message = "Hello";
}
console.log(message); // Hello: escaped the block
```

With `let`, the variable stays inside the block. Prefer `let` and `const` to avoid these problems.

## 5. Why using global variables is bad

Global variables can be changed from many places, creating hidden dependencies and making bugs harder to find.

Avoid:

```js
let tax = 10;

function calculate(price) {
    return price + tax;
}
```

Prefer passing required values explicitly:

```js
function calculate(price, tax) {
    return price + tax;
}
```

## 6. Truthy and falsy values

Falsy values are: `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, and `NaN`. Almost everything else is truthy, including `[]` and `{}`.

```js
console.log(Boolean(0));   // false
console.log(Boolean(""));  // false
console.log(Boolean([]));  // true
console.log(Boolean({}));  // true
```

Use `array.length > 0` to check whether an array has elements.

## 7. Function hoisting

Function declarations can be called before their declaration because JavaScript hoists them.

```js
greet();

function greet() {
    console.log("Hello");
}
```

Function expressions assigned to `let` or `const` cannot be used before initialization.

## 8. What happens when a function has no return statement?

A function automatically returns `undefined` if it does not explicitly return a value.

```js
function display() {
    console.log("Hello");
}

const result = display(); // Prints Hello
console.log(result);      // undefined
```

`console.log()` displays a value; it does not return that value from the function.

## 9. Different ways of declaring a function

```js
// Function declaration
function add(a, b) {
    return a + b;
}

// Function expression
const subtract = function (a, b) {
    return a - b;
};

// Arrow function
const multiply = (a, b) => a * b;

// Method shorthand
const calculator = {
    divide(a, b) {
        return a / b;
    }
};

// IIFE: Immediately Invoked Function Expression
(function () {
    console.log("Runs immediately");
})();
```

## 10. Pass by value and object references

JavaScript always passes arguments by value. For objects, the copied value is a reference to the same object.

Primitive example:

```js
function update(number) {
    number = 100;
}

let score = 50;
update(score);
console.log(score); // 50
```

Object example:

```js
function update(user) {
    user.name = "Sai";
}

const person = { name: "Pavan" };
update(person);
console.log(person.name); // Sai
```

Changing an object property affects the shared object. Reassigning the function parameter does not replace the caller's variable.

## 11. Different types of loops

### Traditional `for`

Use when you need an index or precise loop control.

```js
for (let index = 0; index < 3; index++) {
    console.log(index);
}
```

### `for...of`

Iterates over values of an iterable.

```js
for (const language of ["JS", "Python"]) {
    console.log(language);
}
```

### `for...in`

Iterates over enumerable property keys; commonly used with objects.

```js
const user = { name: "Pavan", age: 23 };

for (const key in user) {
    console.log(key, user[key]);
}
```

### `forEach`

Runs a callback for every array element. It cannot be stopped with `break` and returns `undefined`.

```js
[10, 20].forEach((value, index) => {
    console.log(index, value);
});
```

### `while`

Runs while its condition is true. Update the condition variable to avoid an infinite loop.

```js
let count = 0;

while (count < 3) {
    console.log(count);
    count++;
}
```

## 12. Searching MDN

MDN (Mozilla Developer Network / MDN Web Docs) is a reference for JavaScript, HTML, CSS, and Web APIs.

Website: https://developer.mozilla.org/

Search for the exact feature, read its syntax, parameters, return value, examples, and browser support. For example, search `MDN Array.prototype.map`.

## 13. Popular array utility methods

Assume `const numbers = [10, 20, 30, 40]`.

| Method | Purpose | Mutability |
|---|---|---|
| `pop()` | Removes and returns last element | Mutable |
| `push()` | Adds elements to end; returns new length | Mutable |
| `concat()` | Combines arrays into a new array | Immutable |
| `slice(start, end)` | Copies a selected range; end excluded | Immutable |
| `splice()` | Inserts/removes/replaces elements | Mutable |
| `join()` | Joins elements into a string | Immutable |
| `flat()` | Flattens nested arrays into a new array | Immutable |
| `find()` | Returns first matching element or `undefined` | No mutation |
| `indexOf()` | Returns matching index or `-1` | No mutation |
| `includes()` | Checks whether a value exists | No mutation |
| `findIndex()` | Returns first matching index or `-1` | No mutation |
| `forEach()` | Runs a callback for each element | No mutation by itself |
| `filter()` | Returns elements matching a condition | Immutable |
| `map()` | Transforms each element into a new array | Immutable |
| `reduce()` | Combines elements into one result | No mutation by itself |
| `sort()` | Sorts and returns the same array | Mutable |

Examples:

```js
const values = [1, 2, 3];

values.push(4);              // [1, 2, 3, 4]
values.pop();                // Removes 4

const combined = values.concat([4, 5]);
const part = values.slice(0, 2);
const text = values.join("-");
const flat = [1, [2, 3]].flat();

const found = values.find(value => value > 1);
const index = values.indexOf(2);
const exists = values.includes(3);
const foundIndex = values.findIndex(value => value === 3);

const doubled = values.map(value => value * 2);
const even = values.filter(value => value % 2 === 0);
const total = values.reduce((sum, value) => sum + value, 0);

values.splice(1, 1); // Removes one item at index 1
values.sort((a, b) => a - b); // Numeric ascending; changes values
```

`map`, `filter`, and `reduce` do not mutate the array themselves, but callbacks can still mutate objects inside it.

## 14. Popular string utility methods

Strings are immutable. String methods return new values rather than changing the original string.

| Method | Purpose |
|---|---|
| `toUpperCase()` | Converts to uppercase |
| `toLowerCase()` | Converts to lowercase |
| `trim()` | Removes whitespace from both ends |
| `trimStart()` / `trimEnd()` | Removes whitespace from one end |
| `includes()` | Checks for a substring |
| `indexOf()` | Finds substring position or `-1` |
| `slice()` | Extracts part of a string |
| `replace()` / `replaceAll()` | Replaces matching text |
| `split()` | Converts string into an array |
| `startsWith()` / `endsWith()` | Checks beginning/end |
| `at()` | Reads character by index; supports negative indexes |
| `repeat()` | Repeats a string |

```js
const text = "  JavaScript  ";

console.log(text.trim());            // "JavaScript"
console.log(text.toUpperCase());     // "  JAVASCRIPT  "
console.log(text.includes("Script"));// true
console.log("hello".at(-1));         // "o"
console.log("a,b,c".split(","));     // ["a", "b", "c"]
console.log("ha".repeat(3));         // "hahaha"
```

## 15. Popular object utility methods

Objects are generally mutable. These methods help inspect, create, copy, and protect objects.

| Method | Purpose | Effect |
|---|---|---|
| `Object.keys(obj)` | Returns property names | New array |
| `Object.values(obj)` | Returns property values | New array |
| `Object.entries(obj)` | Returns key-value pairs | New array |
| `Object.fromEntries(pairs)` | Creates object from pairs | New object |
| `Object.assign(target, source)` | Copies properties into target | Mutates target |
| `Object.freeze(obj)` | Prevents shallow changes | Affects object |
| `Object.hasOwn(obj, key)` | Checks an object's own property | No mutation |

```js
const user = { name: "Pavan", age: 23 };

console.log(Object.keys(user));   // ["name", "age"]
console.log(Object.values(user)); // ["Pavan", 23]
console.log(Object.entries(user));// [["name", "Pavan"], ["age", 23]]

const copy = Object.assign({}, user);
console.log(Object.hasOwn(user, "name")); // true
```

`Object.freeze()` is shallow; nested objects can still be changed unless frozen separately.

## 16. When to use `forEach`, `map`, `filter`, and `reduce`

| Method | Use when | Returns |
|---|---|---|
| `forEach` | Performing an action for each item | `undefined` |
| `map` | Transforming every item | New array |
| `filter` | Selecting matching items | New array |
| `reduce` | Calculating one accumulated result | Any value |

```js
const prices = [100, 200, 300];

prices.forEach(price => console.log(price));

const doubled = prices.map(price => price * 2);
const expensive = prices.filter(price => price > 150);
const total = prices.reduce((sum, price) => sum + price, 0);
```

Do not use `map` only for side effects. Use `forEach` for actions and `map` when you need a transformed array.

## 17. Immutable and mutable methods

- **Mutable:** changes the original value/container.
- **Immutable/non-mutating:** returns a result without changing the original container.

Common mutable array methods: `push`, `pop`, `shift`, `unshift`, `splice`, `sort`, `reverse`, `fill`.

Common non-mutating methods: `concat`, `slice`, `map`, `filter`, `reduce`, `find`, `includes`, `flat`.

```js
const original = [3, 1, 2];
const sortedCopy = [...original].sort((a, b) => a - b);

console.log(original);   // [3, 1, 2]
console.log(sortedCopy); // [1, 2, 3]
```

A shallow copy does not clone nested objects.

## 18. Error handling (`try...catch`)

Use `try...catch` to handle errors that may occur while code runs.

```js
try {
    const data = JSON.parse("{bad json}");
} catch (error) {
    console.error(error.message);
} finally {
    console.log("Finished");
}
```

`try` contains risky code, `catch` handles a thrown error, and `finally` runs after the operation for cleanup.

## 19. Throwing errors

Use `throw` when a function detects an invalid condition and cannot continue correctly.

```js
function withdraw(balance, amount) {
    if (amount <= 0) {
        throw new Error("Amount must be positive");
    }

    if (amount > balance) {
        throw new Error("Insufficient balance");
    }

    return balance - amount;
}
```

## 20. `throw new Error()` versus `throw "Error message"`

Prefer `throw new Error("Something failed")`.

An `Error` object has a standard `name`, `message`, and usually a `stack` trace. Throwing a string does not provide those standard error details.

```js
try {
    throw new Error("User not found");
} catch (error) {
    console.log(error.name);    // Error
    console.log(error.message); // User not found
    console.log(error.stack);   // Stack trace
}
```

## 21. Reading error messages and stack traces

An error message describes the failure. A stack trace shows the function calls and locations that led to it.

```js
function getName(user) {
    return user.profile.name;
}

getName(undefined); // TypeError
```

Debugging steps:
1. Read the error type and message.
2. Find the first stack-trace line in your own code.
3. Inspect values on that line.
4. Trace where the unexpected value came from.
5. Reproduce with a small input.
6. Fix the root cause and test again.

### Practice daily for two weeks

| Day | Practice |
|---|---|
| 1 | ReferenceError |
| 2 | TypeError |
| 3 | Calling a non-function |
| 4 | Invalid JSON SyntaxError |
| 5 | Invalid array index |
| 6 | Wrong function argument |
| 7 | Infinite loop |
| 8 | Wrong object property |
| 9 | Async rejection |
| 10 | Missing return |
| 11 | Type conversion bug |
| 12 | Unexpected mutation |
| 13 | Error in nested functions |
| 14 | Debug a program with multiple issues |

For each one, record the message, stack-trace line, root cause, and fix.

## 22. Importance of the catch block

A `catch` block prevents an error from going unhandled at that point and lets your code respond appropriately.

```js
try {
    saveUser();
} catch (error) {
    console.error("Could not save user:", error.message);
}
```

Do not use an empty `catch` block. Log, handle, recover, or rethrow the error. Do not hide important failures.

## 23. Spread operator (`...`)

Spread expands elements from an iterable or properties from an object. It is commonly used for copying and combining arrays or objects.

```js
const first = [1, 2];
const combined = [...first, 3, 4];

const user = { name: "Pavan", city: "Warangal" };
const updatedUser = { ...user, city: "Bengaluru" };

console.log(Math.max(...[10, 20, 30])); // 30
```

Spread makes shallow copies, not deep copies.

## 24. Template literals

Template literals use backticks and `${}` to insert expressions. They also support multiline strings.

```js
const name = "Pavan";
const score = 90;

const message = `Hello ${name}, your score is ${score}.`;
console.log(message);
```

## 25. Default parameters

Default parameters provide a value when an argument is omitted or is `undefined`.

```js
function greet(name = "Guest") {
    return `Hello ${name}`;
}

greet();          // Hello Guest
greet("Pavan");   // Hello Pavan
greet(undefined); // Hello Guest
greet(null);      // Hello null
```

## 26. Destructuring

Destructuring extracts values from arrays or properties from objects into variables.

```js
const colors = ["red", "green"];
const [first, second] = colors;

const user = { name: "Pavan", age: 23 };
const { name, age } = user;

console.log(first, name, age);
```

It is also useful in function parameters:

```js
function displayUser({ name }) {
    console.log(name);
}
```

## 27. Closures

A closure is when an inner function remembers variables from its outer scope, even after the outer function has finished.

```js
function createCounter() {
    let count = 0;

    return function () {
        count++;
        return count;
    };
}

const counter = createCounter();
console.log(counter()); // 1
console.log(counter()); // 2
```

Closures are useful for private state, callbacks, and function factories.

## 28. Arrow functions versus regular functions

| Feature | Regular function | Arrow function |
|---|---|---|
| Own `this` | Yes | No; inherits outer `this` |
| Own `arguments` | Yes | No |
| Can use `new` | Yes, if constructible | No |
| Syntax | `function () {}` | `() => {}` |

```js
const person = {
    name: "Pavan",
    greet() {
        console.log(this.name);
    }
};

person.greet(); // Pavan
```

Arrow functions are convenient for callbacks. Regular functions/methods are better when you need their own `this` or constructor behavior.

## 29. Difference between `===` and `==`

`===` compares without type conversion. `==` may convert types before comparing.

```js
console.log(5 == "5");  // true
console.log(5 === "5"); // false
```

Prefer `===` and `!==` for predictable comparisons.

## 30. Why `value === undefined` is better than `!value`

`value === undefined` checks specifically for `undefined`. `!value` checks whether a value is falsy, which also includes `0`, `false`, `""`, `null`, and `NaN`.

```js
const quantity = 0;

console.log(quantity === undefined); // false
console.log(!quantity);              // true
```

Use the condition that matches your requirement. Do not treat valid values such as zero as missing.

## 31. Array utility methods chaining

Chaining calls multiple methods in sequence. Each method's result is passed to the next method.

```js
const numbers = [1, 2, 3, 4, 5, 6];

const total = numbers
    .filter(number => number % 2 === 0) // [2, 4, 6]
    .map(number => number * 2)          // [4, 8, 12]
    .reduce((sum, number) => sum + number, 0); // 24
```

Use descriptive names and break long chains into intermediate variables when needed.

## 32. Difference between `null` and `undefined`

- `undefined`: a variable has not been assigned, or a property/value is missing.
- `null`: an intentional empty value.

```js
let selected;
const activeUser = null;

console.log(selected);    // undefined
console.log(activeUser);  // null

console.log(null === undefined); // false
console.log(typeof null);        // object (historical quirk)
```

## 33. Importing and exporting modules using `require` and `module.exports`

CommonJS is a Node.js module system.

`math.js`:

```js
function add(a, b) {
    return a + b;
}

module.exports = { add };
```

`app.js`:

```js
const { add } = require("./math");

console.log(add(2, 3)); // 5
```

`module.exports` exposes values from a file. `require()` imports those values into another file. CommonJS differs from ES modules, which use `import` and `export`.

## 34. Console methods

Console methods help inspect output and debug programs.

```js
console.log("General output");
console.info("Information");
console.warn("Warning");
console.error("Error");
console.table([{ name: "Pavan", score: 90 }]);

console.time("task");
// code to measure
console.timeEnd("task");

console.trace("Show call stack");
console.count("request");
console.assert(2 + 2 === 4, "Check failed");
```

Never log passwords, tokens, or other secrets.

## 35. Coding best practices

The exact LMS checklist was not provided; these are common practices:

- Use consistent indentation and spacing.
- Use descriptive `camelCase` names for variables and functions.
- Use `PascalCase` for classes.
- Use meaningful loop names such as `student` or `index`.
- Prefer `const`; use `let` when reassignment is needed; avoid `var`.
- Prefer `===` over `==`.
- Keep functions small and focused.
- Avoid unnecessary global variables.
- Handle errors meaningfully.
- Avoid unexpected mutation.
- Add comments to explain why, not obvious code.
- Maintain a useful `README.md` and `.gitignore`.
- Never commit secrets.

```js
function calculateAverage(scores) {
    if (scores.length === 0) {
        return 0;
    }

    const total = scores.reduce((sum, score) => sum + score, 0);
    return total / scores.length;
}
```

## 36. Passing functions to other functions and invoking on demand

JavaScript functions can be passed as arguments. The receiving function can invoke them when needed. Such a passed function is often called a callback.

```js
function greet(name) {
    return `Hello ${name}`;
}

function execute(callback) {
    console.log(callback("Pavan"));
}

execute(greet); // Pass the function, do not call it here
```

`greet` passes the function. `greet()` invokes it immediately.

## 37. Named functions versus anonymous functions

A named function has an explicit name; an anonymous function does not.

```js
function greet() { // Named declaration
    console.log("Hello");
}

const sayHello = function () { // Anonymous function expression
    console.log("Hi");
};

const welcome = function welcomeUser() { // Named function expression
    console.log("Welcome");
};
```

Names can make stack traces and debugging clearer. Anonymous functions are common for short callbacks.

## 38. Variable number of arguments passed to functions

Use a rest parameter (`...`) to collect any number of arguments into an array.

```js
function sum(...numbers) {
    return numbers.reduce((total, number) => total + number, 0);
}

console.log(sum(1, 2, 3));    // 6
console.log(sum(1, 2, 3, 4)); // 10
```

Rest parameters must be last. Regular functions also have `arguments`, but arrow functions do not have their own `arguments`. Prefer rest parameters.

## 39. Debugging strategies

1. Reproduce the bug with a small example.
2. Read the complete error and stack trace.
3. Inspect variables using logs or breakpoints.
4. Check types, `undefined`, `null`, array lengths, and indexes.
5. Trace the unexpected value back to its source.
6. Isolate the failing function.
7. Fix the root cause, not just the visible symptom.
8. Test the failing case and related edge cases.
9. Add a test so the bug does not return.
10. Record what caused the issue and how you fixed it.

```js
function double(number) {
    return number * 2;
}

console.assert(double(4) === 8, "Expected 8");
console.assert(double(0) === 0, "Should handle zero");
```

## Quick revision checklist

- [ ] Explain primitive and object data types.
- [ ] Identify global, function, block, and lexical scope.
- [ ] Explain `var`, `let`, `const`, and hoisting.
- [ ] Identify truthy and falsy values.
- [ ] Explain function declarations, expressions, and arrows.
- [ ] Understand pass by value and object references.
- [ ] Choose the right loop and array method.
- [ ] Identify mutable and non-mutating methods.
- [ ] Use string and object utility methods.
- [ ] Use `try...catch` and throw `Error` objects.
- [ ] Read error messages and stack traces.
- [ ] Explain spread, template literals, defaults, destructuring, and closures.
- [ ] Compare `===` with `==`, and `null` with `undefined`.
- [ ] Use CommonJS modules.
- [ ] Debug systematically.

## References

- [MDN JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)
- [MDN JavaScript Reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference)
- [MDN Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
- [MDN String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
- [MDN Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
- [Node.js CommonJS modules](https://nodejs.org/api/modules.html)
