# JavaScript Functions – Cheatsheet

## 1. Function Hoisting

Function declarations are hoisted, meaning they can be called before their definition.

```javascript
greet();

function greet() {
    console.log("Hello!");
}
```

**Function expressions and arrow functions are not hoisted in the same way.**

```javascript
// Error: Cannot access before initialization
greet();

const greet = function () {
    console.log("Hello!");
};
```

## 2. Function Without a Return Statement

If a function does not have a `return` statement, it returns `undefined` by default.

```javascript
function add(a, b) {
    let sum = a + b;
}

console.log(add(10, 20)); // undefined
```

With `return`:

```javascript
function add(a, b) {
    return a + b;
}

console.log(add(10, 20)); // 30
```

**Difference:**

- `console.log()` displays a value.
- `return` sends a value back to the caller.

## 3. Different Ways of Declaring Functions

### Function Declaration

```javascript
function greet() {
    console.log("Hello");
}

greet();
```

### Function Expression

```javascript
const greet = function () {
    console.log("Hello");
};

greet();
```

### Arrow Function

```javascript
const greet = () => {
    console.log("Hello");
};

greet();
```

### IIFE (Immediately Invoked Function Expression)

Executes immediately after it is created.

```javascript
(function () {
    console.log("Hello");
})();
```

## 4. Pass by Value vs Pass by Reference

### Primitive Values

JavaScript passes primitive values by value. The function receives a copy.

```javascript
let number = 10;

function changeValue(value) {
    value = 20;
}

changeValue(number);

console.log(number); // 10
```

Changing the copied value does not affect the original variable.

### Objects

When an object is passed to a function, the function receives a copy of the object's reference.

```javascript
let person = {
    name: "Pavan"
};

function changeName(user) {
    user.name = "Sai";
}

changeName(person);

console.log(person.name); // Sai
```

Both references point to the same object, so modifying its properties affects the original object.

### Reassigning the Object Parameter

```javascript
let person = {
    name: "Pavan"
};

function changePerson(user) {
    user = {
        name: "Sai"
    };
}

changePerson(person);

console.log(person.name); // Pavan
```

Reassigning the parameter does not change the original variable.

**Important:** JavaScript always uses pass by value. For objects, the copied value is a reference to the same object.
