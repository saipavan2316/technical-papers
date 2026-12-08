# JavaScript – Asynchronous JavaScript and Promises

Quick technical revision notes with short explanations and practical code examples.

## 1. How does JavaScript execute code?

JavaScript is commonly described as a **single-threaded** language: one main call stack executes JavaScript code one operation at a time.

The JavaScript engine:
1. Parses and prepares the code.
2. Executes functions using the **call stack**.
3. Uses the host environment (browser or Node.js) for supported asynchronous operations.
4. Processes queued callbacks through the event loop when the call stack is clear.

```js
console.log("First");

function greet() {
    console.log("Second");
}

greet();
console.log("Third");

// First
// Second
// Third
```

## 2. Difference between synchronous and asynchronous code

| Synchronous | Asynchronous |
|---|---|
| Runs one operation at a time in sequence | Allows an operation to finish later |
| A long operation blocks later code on that thread | Other work can continue while waiting |
| Result is available before moving on | Result is handled later, often with a callback or Promise |

```js
// Synchronous
console.log("A");
console.log("B");
console.log("C");

// Asynchronous
console.log("A");

setTimeout(() => {
    console.log("B");
}, 1000);

console.log("C");

// A, C, then B
```

Asynchronous does not automatically mean JavaScript runs the callback on another JavaScript thread.

## 3. What are the ways to make code asynchronous?

Common approaches:

1. **Callbacks:** pass a function to run later.
2. **Promises:** represent a future success or failure.
3. **`async` / `await`:** write Promise-based code in a sequential style.
4. **Host APIs:** browser or Node.js APIs perform or coordinate operations such as timers, network requests, and file I/O.

```js
// Callback
setTimeout(() => console.log("Timer finished"), 1000);

// Promise
fetch("/api/users")
    .then(response => response.json())
    .then(users => console.log(users))
    .catch(error => console.error(error));

// async/await
async function loadUsers() {
    const response = await fetch("/api/users");
    const users = await response.json();
    console.log(users);
}
```

## 4. What are Web Browser APIs?

Web Browser APIs are features provided by the browser environment, not by the JavaScript language itself. They let JavaScript interact with the browser and the outside world.

Examples:
- DOM API: read and update HTML elements.
- Timer APIs: `setTimeout()` and `setInterval()`.
- Fetch API: make HTTP requests.
- Events API: respond to clicks, keyboard input, and other events.
- Storage APIs: `localStorage` and `sessionStorage`.

```js
document.querySelector("button").addEventListener("click", () => {
    console.log("Button clicked");
});

setTimeout(() => {
    console.log("Timer completed");
}, 1000);
```

Node.js has its own host APIs, such as file-system and networking APIs. Browser APIs and Node.js APIs are not identical.

## 5. What is the event loop?

The **event loop** coordinates when queued asynchronous callbacks can run.

A simplified model:
1. Synchronous code runs on the call stack.
2. Completed asynchronous work schedules callbacks or Promise reactions.
3. Once the current stack is clear, the event loop allows queued work to run.
4. Promise reactions (microtasks) are processed before the next timer/task callback in the usual browser event-loop model.

```js
console.log("Start");

setTimeout(() => console.log("Timer"), 0);

Promise.resolve().then(() => console.log("Promise"));

console.log("End");

// Start
// End
// Promise
// Timer
```

`setTimeout(..., 0)` does not mean “run immediately”; it schedules a timer callback for a later task.

## 6. What is callback hell?

Callback hell happens when callbacks are nested deeply, making code difficult to read, maintain, and handle errors in.

```js
getUser(userId, user => {
    getOrders(user.id, orders => {
        getPayment(orders[0].id, payment => {
            console.log(payment);
        });
    });
});
```

Promises and `async` / `await` help make asynchronous flows easier to read.

## 7. What is inversion of control in callbacks?

Inversion of control means giving another function or library control over when your callback is executed.

```js
registerHandler(data => {
    console.log("Received:", data);
});
```

You provide the callback, but `registerHandler` decides when and how often to call it. If that external code behaves incorrectly, your code may run unexpectedly. Promises provide a more controlled contract for representing one eventual result.

---

# Promises

## 8. What is a Promise?

A Promise is an object representing the eventual success or failure of an asynchronous operation.

Example: a network request may not have its result immediately, but a Promise represents the result that will become available later.

## 9. How to create a new Promise?

Use the `Promise` constructor. Its executor function runs immediately and receives `resolve` and `reject`.

```js
const task = new Promise((resolve, reject) => {
    const isSuccessful = true;

    if (isSuccessful) {
        resolve("Task completed");
    } else {
        reject(new Error("Task failed"));
    }
});
```

## 10. States of a Promise

A Promise has three states:

| State | Meaning |
|---|---|
| Pending | Operation has not settled yet |
| Fulfilled | Operation completed successfully |
| Rejected | Operation failed |

A Promise starts as pending and settles once. It cannot change from fulfilled to rejected or vice versa.

<pre>
Pending
  ├── resolve(value) ──> Fulfilled
  └── reject(error)  ──> Rejected
</pre>

## 11. How to consume an existing Promise?

Use `.then()` for success and `.catch()` for failure.

```js
task
    .then(result => {
        console.log(result);
    })
    .catch(error => {
        console.error(error.message);
    });
```

Consuming a Promise means attaching handlers to the result it represents.

---

# Promise Chaining

## 12. How to chain Promises using `.then()`?

`.then()` returns a new Promise. Return a value or another Promise from the handler to pass its result to the next step.

```js
Promise.resolve(5)
    .then(number => number * 2)
    .then(number => number + 10)
    .then(result => console.log(result)); // 20
```

Each step receives the previous step's returned value.

## 13. How to handle errors using `.catch()`?

`.catch()` handles a rejection from the Promise chain before it.

```js
Promise.reject(new Error("Request failed"))
    .catch(error => {
        console.error(error.message);
        return "Fallback result";
    })
    .then(result => console.log(result));
```

Returning a normal value from `.catch()` recovers the chain, so the next `.then()` runs with that value.

## 14. `finally()` in a Promise chain

`.finally()` runs when a Promise settles, whether fulfilled or rejected. It is useful for cleanup, such as hiding a loading indicator.

```js
fetch("/api/users")
    .then(response => response.json())
    .catch(error => console.error(error))
    .finally(() => {
        console.log("Request finished");
    });
```

`finally()` normally preserves the original result or rejection unless it throws an error or returns a rejected Promise.

## 15. What happens when an Error is thrown inside `.then()` and there is a `.catch()`?

The Promise returned by `.then()` becomes rejected. A later `.catch()` handles that error.

```js
Promise.resolve("Start")
    .then(() => {
        throw new Error("Something went wrong");
    })
    .catch(error => {
        console.log(error.message); // Something went wrong
    });
```

## 16. What happens when an Error is thrown inside `.then()` and there is no `.catch()`?

The Promise returned by `.then()` becomes rejected, but no handler in that chain handles it. The environment may report an unhandled Promise rejection.

```js
Promise.resolve()
    .then(() => {
        throw new Error("Unhandled failure");
    });
```

Always handle failures at an appropriate point. A rejection may also be handled by a caller that receives the returned Promise.

## 17. Why should `.catch()` be placed towards the end of a Promise chain?

A catch near the end can handle failures from multiple earlier steps in that chain.

```js
getUser()
    .then(user => getOrders(user.id))
    .then(orders => getPayment(orders[0].id))
    .then(payment => console.log(payment))
    .catch(error => console.error("Workflow failed:", error));
```

A `.catch()` can also be placed earlier when a particular error needs special recovery. It is not mandatory that every catch be at the absolute end.

## 18. How to consume multiple Promises by chaining?

Return the next Promise from `.then()` when the next operation depends on the previous result.

```js
getUser()
    .then(user => {
        return getOrders(user.id);
    })
    .then(orders => {
        return getPayment(orders[0].id);
    })
    .then(payment => console.log(payment))
    .catch(error => console.error(error));
```

This runs the operations sequentially because each step needs the previous result.

## 19. How to consume multiple Promises using `Promise.all()`?

Use `Promise.all()` when several independent operations can run together and you need all of them to succeed.

```js
const userPromise = getUser();
const productsPromise = getProducts();
const ordersPromise = getOrders();

Promise.all([userPromise, productsPromise, ordersPromise])
    .then(([user, products, orders]) => {
        console.log(user, products, orders);
    })
    .catch(error => {
        console.error("At least one operation failed:", error);
    });
```

- Runs the supplied Promises concurrently.
- Fulfills when all fulfill.
- Rejects as soon as one input rejects.
- Results keep the same order as the input array, not completion order.

`Promise.all()` does not automatically cancel the other operations when one rejects.

## 20. How to do error handling when using Promises?

Use `.catch()` for Promise chains, or `try...catch` with `async` / `await`.

```js
async function loadData() {
    try {
        const response = await fetch("/api/users");

        if (!response.ok) {
            throw new Error(`HTTP error: ${response.status}`);
        }

        return await response.json();
    } catch (error) {
        console.error("Could not load data:", error.message);
        throw error; // Re-throw if the caller must know about failure
    }
}
```

Note: `fetch()` usually fulfills even for HTTP error status codes such as 404. Check `response.ok` yourself.

## 21. Why is error handling important when using Promises?

Asynchronous failures happen after the original function has returned, so they cannot always be handled by a surrounding synchronous `try...catch`.

Good error handling:
- Prevents unhandled rejections.
- Makes failures visible.
- Allows fallback behavior when appropriate.
- Helps keep application state consistent.
- Makes debugging easier.

```js
doTask()
    .then(result => saveResult(result))
    .catch(error => {
        console.error("Task or save failed:", error);
    });
```

---

# Promisifying callback-based functions

## 22. What does promisify mean?

Promisifying means converting a callback-based asynchronous function into one that returns a Promise.

### Example: `setTimeout`

```js
function wait(milliseconds) {
    return new Promise(resolve => {
        setTimeout(resolve, milliseconds);
    });
}

wait(1000).then(() => {
    console.log("One second passed");
});
```

### Example: Node.js `fs.readFile`

Node.js provides `node:util` with `promisify`, and the `node:fs/promises` API is another convenient option.

Using `node:fs/promises`:

```js
const fs = require("node:fs/promises");

async function readFile() {
    try {
        const content = await fs.readFile("notes.txt", "utf8");
        console.log(content);
    } catch (error) {
        console.error("File reading failed:", error.message);
    }
}

readFile();
```

Using `promisify` with callback-based `fs.readFile`:

```js
const fs = require("node:fs");
const { promisify } = require("node:util");

const readFile = promisify(fs.readFile);

readFile("notes.txt", "utf8")
    .then(content => console.log(content))
    .catch(error => console.error(error));
```

---

# Static Promise methods

## 23. `Promise.resolve()`

Creates a fulfilled Promise with the supplied value. If the value is already a Promise/thenable, it adopts that result.

```js
Promise.resolve("Success")
    .then(value => console.log(value));
```

Useful for converting a normal value into a Promise.

## 24. `Promise.reject()`

Creates a rejected Promise with the supplied reason.

```js
Promise.reject(new Error("Failed"))
    .catch(error => console.log(error.message));
```

Prefer rejecting with an `Error` object.

## 25. `Promise.all()`

Fulfills when every input fulfills. Rejects when any input rejects.

```js
Promise.all([
    Promise.resolve("User"),
    Promise.resolve("Orders"),
    Promise.resolve("Products")
]).then(results => console.log(results));
```

Output: `["User", "Orders", "Products"]`

Use when all results are required.

## 26. `Promise.allSettled()`

Waits for every input Promise to settle, regardless of success or failure. It fulfills with an array describing each outcome.

```js
Promise.allSettled([
    Promise.resolve("Success"),
    Promise.reject(new Error("Failed"))
]).then(results => console.log(results));
```

Each result has a `status` of `"fulfilled"` or `"rejected"`. Fulfilled results have `value`; rejected results have `reason`.

Use when you need to know the outcome of every operation.

## 27. `Promise.any()`

Fulfills as soon as the first input Promise fulfills. It rejects with an `AggregateError` only if all inputs reject.

```js
Promise.any([
    Promise.reject("Server 1 failed"),
    Promise.resolve("Server 2 responded"),
    Promise.resolve("Server 3 responded")
]).then(result => console.log(result)); // Server 2 responded
```

Useful when any one successful result is enough.

## 28. `Promise.race()`

Settles as soon as the first input Promise settles. The first result may be fulfillment or rejection.

```js
Promise.race([
    new Promise(resolve => setTimeout(() => resolve("Fast"), 500)),
    new Promise(resolve => setTimeout(() => resolve("Slow"), 1000))
]).then(result => console.log(result)); // Fast
```

Useful for timeout patterns, but racing does not automatically cancel the losing operation.

---

## 29. Comparison of Promise methods

| Method | Fulfills when | Rejects when |
|---|---|---|
| `Promise.resolve()` | Immediately with/adopting the value | Adopted Promise rejects |
| `Promise.reject()` | Never | Immediately |
| `Promise.all()` | All inputs fulfill | First input rejection |
| `Promise.allSettled()` | All inputs settle | Normally does not reject due to input rejection |
| `Promise.any()` | First input fulfills | All inputs reject |
| `Promise.race()` | First input settles fulfilled | First input settles rejected |

### Quick example to remember

```js
const tasks = [
    Promise.resolve("A"),
    Promise.reject(new Error("B failed")),
    Promise.resolve("C")
];

Promise.allSettled(tasks).then(console.log);
```

This returns the status of all three tasks rather than stopping at the first rejection.

## References

- [MDN – Asynchronous JavaScript](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Async_JS)
- [MDN – Event loop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Event_loop)
- [MDN – Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
- [MDN – Using promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises)
- [Node.js – File system](https://nodejs.org/api/fs.html)
- [Node.js – util.promisify](https://nodejs.org/api/util.html#utilpromisifyoriginal)
