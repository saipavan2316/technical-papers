# AMA - Questions 03-Dec

## 1. Can we declare a div inside a p tag

### Answer:

No. A `<p>` tag cannot contain a `<div>` because a paragraph only allows phrasing content.

Example:

```html
<!-- Incorrect -->
<p>
    Hello
    <div>Welcome</div>
</p>

<!-- Correct -->
<div>
    <p>Hello</p>
    <div>Welcome</div>
</div>
```

## 2. What is the difference between == and === in JavaScript

### Answer:

Both operators are used for comparison in JavaScript.

- `==`: Compares values after performing type coercion when necessary.
- `===`: Compares both value and datatype without type coercion.

Example:

```javascript
console.log(5 == "5");  // true
console.log(5 === "5"); // false
```

## 3. What is the difference between filter() and reduce()

### Answer:

- `filter()`: Creates a new array containing elements that satisfy a given condition.
- `reduce()`: Reduces an array into a single accumulated result.

Example:

```javascript
let nums = [1, 2, 3, 4, 5];

let even = nums.filter(n => n % 2 === 0);
console.log(even); // [2, 4]

let sum = nums.reduce((total, n) => total + n, 0);
console.log(sum); // 15
```

## 4. What is the difference between process and thread

### Answer:

- Process: An instance of a running program with its own memory space and resources.
- Thread: A unit of execution within a process. Threads belonging to the same process share memory and resources.

## 5. What is map() in JavaScript

### Answer:

The `map()` method creates a new array by applying a function to every element of the original array.

Example:

```javascript
let nums = [1, 2, 3];

let result = nums.map(n => n * 2);

console.log(result); // [2, 4, 6]
```

It does not modify the original array.

## 6. How can we sort an array of strings in JavaScript

### Answer:

We can use the `sort()` method to sort an array of strings alphabetically.

Example:

```javascript
let names = ["Sai", "Kiran", "Amaresh"];

names.sort();

console.log(names);
// ["Amaresh", "Kiran", "Sai"]
```

For case-insensitive sorting:

```javascript
names.sort((a, b) => a.localeCompare(b));
```

## 7. List some display property values in CSS

### Answer:

The `display` property specifies how an HTML element is displayed on a webpage.

Common values:

- `block`
- `inline`
- `inline-block`
- `flex`
- `grid`
- `none`
- `inline-flex`
- `table`

We can also change the display property using JavaScript.

Example:

```javascript
document.querySelector("div").style.display = "flex";
```

## 8. What is a variable in JavaScript

### Answer:

A variable is a named storage location used to store data.

JavaScript provides three ways to declare variables:

1. `var`
2. `let`
3. `const`

Example:

```javascript
var name = "Sai";
let age = 23;
const country = "India";
```

## 9. What is the difference between let and const

### Answer:

Both `let` and `const` are block-scoped variables.

- `let`: Allows reassignment of values.
- `const`: Does not allow reassignment and must be initialized during declaration.

Example:

```javascript
let age = 23;
age = 24; // Allowed

const name = "Sai";
name = "Kiran"; // TypeError
```

Note: Objects and arrays declared using `const` can still have their contents modified.

## 10. If we call a function before declaring it, will it work in JavaScript

### Answer:

Yes. JavaScript supports hoisting for function declarations.

Example:

```javascript
greet();

function greet() {
    console.log("Hello");
}
```

Output:

```text
Hello
```

However, function expressions and arrow functions assigned to `let` or `const` cannot be accessed before initialization.

## 11. Does sort() mutate the original array in JavaScript

### Answer:

Yes. The `sort()` method modifies the original array.

Example:

```javascript
let nums = [3, 1, 2];

nums.sort((a, b) => a - b);

console.log(nums); // [1, 2, 3]
```

To avoid modifying the original array, we can use the spread operator.

```javascript
let nums = [3, 1, 2];

let sorted = [...nums].sort((a, b) => a - b);

console.log(sorted); // [1, 2, 3]
console.log(nums);   // [3, 1, 2]
```

## 12. What is scope in JavaScript

### Answer:

Scope determines where a variable can be accessed in JavaScript.

Types of scope:

1. Global Scope: Variables declared in the global scope can be accessed throughout their accessible global environment.
2. Function Scope: Variables declared inside a function are accessible within that function.
3. Block Scope: Variables declared using `let` and `const` inside a block `{}` are accessible only within that block.

Example:

```javascript
let global = 10;

function example() {
    let functionVar = 20;

    if (true) {
        let blockVar = 30;
        console.log(blockVar); // 30
    }

    console.log(functionVar); // 20
    // console.log(blockVar); // ReferenceError
}
```

## 13. What is the difference between block-level and global-level variables

### Answer:

- Global-Level Variables: Declared in the global scope and accessible throughout their accessible global environment.
- Block-Level Variables: Declared inside a block using `let` or `const` and accessible only within that block.

Example:

```javascript
let a = 10; // Global scope

if (true) {
    let b = 20; // Block scope

    console.log(a); // 10
    console.log(b); // 20
}

console.log(a); // 10
// console.log(b); // ReferenceError
```

## 14. What is an anonymous function in JavaScript

### Answer:

An anonymous function is a function that does not have a name.

Example:

```javascript
const greet = function() {
    console.log("Hello");
};

greet();
```

Anonymous functions are commonly used as callback functions.

Example:

```javascript
setTimeout(function() {
    console.log("Hello");
}, 1000);
```

## 15. What is an array of objects in JavaScript

### Answer:

An array of objects is an array in which each element is an object containing key-value pairs.

Example:

```javascript
let students = [
    { name: "Sai", age: 23 },
    { name: "Kiran", age: 22 },
    { name: "Amaresh", age: 24 }
];

console.log(students[0].name); // Sai
console.log(students[1].age);  // 22
```

We can also use array methods like `map()` to extract values.

Example:

```javascript
let names = students.map(student => student.name);

console.log(names);
// ["Sai", "Kiran", "Amaresh"]
```

---

**Total Questions: 15**

**Topics Covered:** JavaScript, HTML, CSS, Programming Fundamentals, Processes, Threads, Scope, Hoisting, and Array Methods.
