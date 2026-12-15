# Promise Error Handling and Promisification

## 1. Why Is Error Handling Important in Promises?

A Promise represents the result of an asynchronous operation. It has
three states:

-   **Pending:** Operation is still running.
-   **Fulfilled:** Operation completed successfully.
-   **Rejected:** Operation failed.

Errors can occur during API requests, file operations, or other
asynchronous tasks. Error handling prevents failures from going
unnoticed and allows applications to respond properly.

### Handling errors with `.catch()`

``` javascript
const task = new Promise((resolve, reject) => {
    reject(new Error("Task failed"));
});

task
    .then((result) => console.log(result))
    .catch((error) => console.error(error.message));
```

When a Promise is rejected, `.catch()` handles the error.

### Handling errors with `async`/`await`

``` javascript
async function getData() {
    try {
        const result = await Promise.reject(new Error("Request failed"));
        console.log(result);
    } catch (error) {
        console.error(error.message);
    }
}

getData();
```

A rejected Promise awaited inside `try` transfers control to the `catch`
block.

### Error propagation

``` javascript
Promise.resolve()
    .then(() => {
        throw new Error("Something went wrong");
    })
    .then(() => console.log("Skipped"))
    .catch((error) => console.error(error.message));
```

An error thrown inside `.then()` rejects the Promise returned by that
`.then()`. The next `.catch()` handles it.

### Why error handling matters

-   Prevents unhandled Promise rejections.
-   Helps identify and debug failures.
-   Allows recovery using retries or fallback values.
-   Keeps applications reliable.
-   Makes it possible to show meaningful error messages.

A `.catch()` can return a fallback value to recover, or throw the error
again if it should continue propagating.

------------------------------------------------------------------------

## 2. How to Promisify a Callback-Based Function

**Promisification** means converting a callback-based asynchronous
function into a function that returns a Promise.

### Example 1: Promisifying `setTimeout()`

`setTimeout()` accepts a callback that runs after a delay.

``` javascript
function delay(milliseconds) {
    return new Promise((resolve) => {
        setTimeout(resolve, milliseconds);
    });
}

async function runTask() {
    console.log("Starting");
    await delay(1000);
    console.log("One second later");
}

runTask();
```

**How it works:** 1. `delay()` returns a Promise. 2. `setTimeout()`
schedules the callback. 3. When the timer finishes, `resolve()` fulfills
the Promise. 4. Execution continues after `await`.

### Example 2: Promisifying `fs.readFile()`

Node.js `fs.readFile()` uses an error-first callback: the first argument
is the error and the second is the file data.

``` javascript
const fs = require("fs");

function readFilePromise(filePath) {
    return new Promise((resolve, reject) => {
        fs.readFile(filePath, "utf8", (error, data) => {
            if (error) {
                reject(error);
            } else {
                resolve(data);
            }
        });
    });
}

readFilePromise("notes.txt")
    .then((data) => console.log(data))
    .catch((error) => console.error(error.message));
```

-   `reject(error)` is called when reading fails.
-   `resolve(data)` is called when reading succeeds.

### Using `util.promisify()`

Node.js provides `util.promisify()` to convert compatible error-first
callback functions automatically.

``` javascript
const fs = require("fs");
const { promisify } = require("util");

const readFileAsync = promisify(fs.readFile);

readFileAsync("notes.txt", "utf8")
    .then((data) => console.log(data))
    .catch((error) => console.error(error.message));
```

### Using the built-in Promise API

Node.js also provides `fs/promises`, so a manual wrapper is not needed.

``` javascript
const fs = require("fs/promises");

async function readFile() {
    try {
        const data = await fs.readFile("notes.txt", "utf8");
        console.log(data);
    } catch (error) {
        console.error(error.message);
    }
}

readFile();
```

------------------------------------------------------------------------

## 3. Quick Comparison

  -----------------------------------------------------------------------
  Approach                            Purpose
  ----------------------------------- -----------------------------------
  Callback                            Receives the result through a
                                      function.

  Manual Promise wrapper              Uses `resolve()` and `reject()`
                                      around a callback API.

  `util.promisify()`                  Automatically converts compatible
                                      callback APIs.

  Promise-based API                   Already returns a Promise.
  -----------------------------------------------------------------------

## 4. Key Takeaways

-   `.catch()` handles rejected Promises.
-   `try...catch` handles errors from `await`.
-   `resolve()` represents success; `reject()` represents failure.
-   Promisification converts callback-based APIs into Promise-based
    APIs.
-   `util.promisify()` works with error-first callback functions.
-   Prefer built-in Promise APIs, such as `fs/promises`, when available.

## 5. Running the Examples

1.  Save the code in `promises.js`.

2.  For file-reading examples, create `notes.txt` in the same directory.

3.  Run:

    ``` bash
    node promises.js
    ```

4.  Try a nonexistent filename to test error handling.
