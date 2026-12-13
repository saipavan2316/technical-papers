
## 1. How do you handle errors in async/await in JavaScript?

Use `try...catch` around the `await` expression. A rejected promise
throws an error that can be caught in the `catch` block.

``` javascript
async function fetchData() {
    try {
        const response = await fetch("/api/data");

        if (!response.ok) {
            throw new Error(`HTTP error: ${response.status}`);
        }

        const data = await response.json();
        console.log(data);
    } catch (error) {
        console.error("Failed to fetch data:", error.message);
    }
}
```

Use `finally` when cleanup code must run whether the operation succeeds
or fails.

## 2. What can JavaScript do with the DOM?

JavaScript can access and modify a webpage through the Document Object
Model (DOM). It can: - Select HTML elements. - Change text, HTML,
attributes, and CSS classes. - Create, insert, and remove elements. -
Handle events such as clicks, input, and form submission.

``` javascript
const heading = document.querySelector("h1");
heading.textContent = "Welcome!";
heading.classList.add("active");
```

## 3. Can we rename a Git commit made by another user?

Yes, if you have permission to modify the branch history. A commit is
not owned by its author in a way that prevents editing.

-   Rename the latest commit: `git commit --amend`
-   Change an older commit: use interactive rebase, for example
    `git rebase -i HEAD~3`, then mark the target commit as `reword`.

Changing a commit creates a new commit hash. If the commit is already
shared, coordinate with the team before rewriting history; updating the
remote may require `git push --force-with-lease`.

## 4. When you pass an object to a function in JavaScript, when will it affect the original object?

JavaScript passes arguments by value. For objects, the value passed is a
reference to the same object. Therefore, mutating the object inside the
function affects the original object. Reassigning the parameter does not
change the caller's variable.

``` javascript
function update(user) {
    user.name = "Pavan";       // Mutates the original object
    user = { name: "Ravi" };   // Only reassigns the local parameter
}

const person = { name: "Sai" };
update(person);

console.log(person); // { name: "Pavan" }
```

## 5. What is the difference between `Promise.any()` and `Promise.race()`?

-   `Promise.any()` fulfills as soon as the first promise fulfills. It
    rejects with an `AggregateError` only if all promises reject.
-   `Promise.race()` settles as soon as the first promise settles,
    whether that result is fulfillment or rejection.

``` javascript
Promise.any([p1, p2, p3]);
Promise.race([p1, p2, p3]);
```

## 6. What is the difference between Local Storage and Session Storage?

Both are browser Web Storage APIs that store key-value pairs as strings.

  -----------------------------------------------------------------------
  Feature                 Local Storage           Session Storage
  ----------------------- ----------------------- -----------------------
  Lifetime                Persists until cleared  Usually lasts for the
                                                  page session

  Scope                   Same origin across      Same origin and tab
                          browser tabs            

  Capacity                Browser-dependent,      Browser-dependent,
                          commonly around 5 MB    commonly around 5 MB

  API                     `localStorage`          `sessionStorage`
  -----------------------------------------------------------------------

``` javascript
localStorage.setItem("theme", "dark");
sessionStorage.setItem("token", "abc");

localStorage.getItem("theme");
sessionStorage.removeItem("token");
```

Do not store sensitive authentication data in Web Storage unless the
security implications have been carefully considered; JavaScript running
on the page can access it.

## 7. What is DOM manipulation and how can we perform it using JavaScript?

DOM manipulation means changing a webpage's structure, content, or
styles using JavaScript.

Common methods: - `document.getElementById()` and
`document.querySelector()` -- select elements. - `textContent` and
`innerHTML` -- update content. - `setAttribute()` -- change
attributes. - `classList.add()` / `classList.remove()` -- change
classes. - `document.createElement()` and `appendChild()` -- create and
insert elements. - `element.remove()` -- remove an element.

``` javascript
const item = document.createElement("li");
item.textContent = "Learn JavaScript";
document.querySelector("ul").appendChild(item);
```

Prefer `textContent` for plain text. Avoid putting untrusted input into
`innerHTML` because it can introduce cross-site scripting (XSS).

## 8. What is the use of `setTimeout()` in JavaScript?

`setTimeout()` schedules a callback to run once after at least the
specified delay, in milliseconds. It does not pause or block the main
thread.

``` javascript
console.log("Start");

setTimeout(() => {
    console.log("Runs later");
}, 1000);

console.log("End");
```

Output starts with `Start`, then `End`, and later `Runs later`. The
actual delay can be longer than requested.

## 9. What is the rest parameter (`...`) in JavaScript?

The rest parameter collects multiple remaining arguments into a single
array. It must be the last parameter in a function definition.

``` javascript
function sum(...numbers) {
    return numbers.reduce((total, number) => total + number, 0);
}

console.log(sum(10, 20, 30)); // 60
```

Do not confuse it with the spread syntax, which expands an iterable or
object.

## 10. Can we use a `for...of` loop on an object in JavaScript?

Not directly on a normal plain object, because plain objects are not
iterable by default. Use `Object.keys()`, `Object.values()`, or
`Object.entries()`.

``` javascript
const user = { name: "Pavan", age: 23 };

for (const [key, value] of Object.entries(user)) {
    console.log(key, value);
}
```

`for...of` works directly with iterables such as arrays, strings, Maps,
and Sets. `for...in` can enumerate an object's enumerable property keys.

## 11. What is the Boolean output of `[] === []` in JavaScript?

The result is `false`.

Arrays are objects, and strict equality (`===`) compares object
references, not their contents. Each `[]` creates a different array
object.

``` javascript
[] === []; // false

const a = [];
const b = a;
a === b; // true
```

## 12. What does single-threaded mean in JavaScript?

In the usual JavaScript execution model, one main thread executes
JavaScript code one task at a time. It does not execute two pieces of
JavaScript on that thread simultaneously.

Asynchronous operations are coordinated through the runtime, task
queues, and event loop. Their callbacks run when the call stack is
available. Web Workers and Node.js worker threads can run JavaScript on
separate threads.

## 13. Can you list some higher-order functions?

A higher-order function is a function that takes another function as an
argument, returns a function, or both.

Examples: - Array methods: `map()`, `filter()`, `reduce()`, `forEach()`,
`find()`, `sort()`. - Other examples: `setTimeout()`, `setInterval()`,
and functions that return other functions.

``` javascript
const numbers = [1, 2, 3, 4];

const doubled = numbers.map(number => number * 2);
const evens = numbers.filter(number => number % 2 === 0);
```

## 14. How can we check the second-last commit in Git?

Use:

``` bash
git log -2
```

This displays the latest two commits; the second entry is the
second-last commit.

For a compact one-line view:

``` bash
git log -2 --oneline
```

To inspect the second-last commit's changes:

``` bash
git show HEAD~1
```

