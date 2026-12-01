# JavaScript Interview Notes

> Quick revision notes for JavaScript interviews and everyday development.

> **Purpose:** Practical notes I use for learning and interview revision. The examples are based on things you'd actually run into: APIs, dashboards, login/auth flows, shopping carts, and working with data instead of the usual foo/bar toy stuff.

> **How to study:** Read the concept, walk through the code line by line, then shut the file and try explaining it out loud. If you get stuck, that's the part to reread.

> **Study tip:** Don't waste time memorizing definitions. What actually helps is being able to read a snippet and say what it outputs and why, explain why you'd reach for one method over another, point to a real place you've used it and describing how the concept appears in a real application. That's the stuff interviewers dig into.,

## 1. Variables: `let`, `const`, `var`

A **variable** is a named place to store a value.

```js
const username = "Nabeel";
let cartTotal = 1500;
```

### `const`

Use `const` when you do not need to reassign the variable.

```js
const API_URL = "https://api.example.com";

// Error: Assignment to constant variable
API_URL = "https://another-api.com";
```

Important: `const` prevents **reassignment**. It does not make an object or array immutable.

```js
const user = { name: "Nabeel", role: "Developer" };

user.role = "Admin"; // Allowed
// user = {};        // Error: reassignment is not allowed
```

### `let`

Use `let` when the variable needs to be reassigned.

```js
let cartTotal = 1500;
cartTotal = 2500; // Allowed
```

### `var`

`var` is the older variable declaration keyword. It allows reassignment and redeclaration, and it is function-scoped rather than block-scoped.

```js
if (true) {
  let message = "Hello";
  var status = "active";
}

console.log(status); // "active"
console.log(message); // ReferenceError: message is not defined
```

### Comparison

| Feature                     | `var`                       | `let`               | `const`             |
| --------------------------- | --------------------------- | ------------------- | ------------------- |
| Reassignment                | Yes                         | Yes                 | No                  |
| Redeclaration in same scope | Yes                         | No                  | No                  |
| Scope                       | Function/global             | Block               | Block               |
| Must have initial value     | No                          | No                  | Yes                 |
| Hoisted                     | Yes (`undefined` initially) | Yes (uninitialized) | Yes (uninitialized) |

**Interview note — hoisting and the temporal dead zone (TDZ):**

- Declarations are processed before code execution in their scope (commonly described as _hoisting_).
- A `var` declaration is initialized to `undefined`.
- `let` and `const` are not usable before their declaration line. The period before initialization is called the **temporal dead zone** (TDZ).

```js
console.log(a); // undefined
var a = 10;

console.log(b); // ReferenceError
let b = 20;
```

**Practical rule:** Prefer `const` by default. Use `let` when reassignment is needed. Avoid `var` in modern JavaScript.

---

## 2. JavaScript Data Types

JavaScript is **dynamically typed**: a variable can hold values of different types at different times.

```js
let value = 10; // number
value = "ten"; // string
```

JavaScript has **7 primitive types** and **1 non-primitive category: Object**.

### Primitive types

| Type      | Example                 | What it represents             |
| --------- | ----------------------- | ------------------------------ |
| String    | `"Nabeel"`              | Text                           |
| Number    | `42`, `19.99`           | Integers and decimal numbers   |
| Boolean   | `true`, `false`         | Logical true/false             |
| Undefined | `undefined`             | A missing/unassigned value     |
| Null      | `null`                  | Intentional absence of a value |
| BigInt    | `12345678901234567890n` | Very large integers            |
| Symbol    | `Symbol("id")`          | Unique identifiers             |

#### String

```js
const name = "Nabeel";
const message = `Welcome, ${name}`; // Template literal
```

#### Number

```js
const price = 1499.99;
const quantity = 3;
```

JavaScript uses one regular `number` type for integers and decimals. `NaN` (Not-a-Number) is also a value whose type is `number`.

#### Boolean

```js
const isLoggedIn = true;
const isAdmin = false;
```

#### Undefined vs. Null

```js
let selectedPlan;
console.log(selectedPlan); // undefined

const user = {
  profilePicture: null, // Intentionally no picture yet
};
```

- `undefined`: a value has not been assigned, or a property is missing.
- `null`: intentional absence of a value.

#### BigInt

```js
const largeId = 123456789012345678901234567890n;
```

Used for integers beyond the safe integer range of `number`. Do not mix `BigInt` and `number` in arithmetic without explicit conversion.

#### Symbol

```js
const id1 = Symbol("id");
const id2 = Symbol("id");

console.log(id1 === id2); // false
```

Every call to `Symbol()` creates a unique symbol.

### Object (non-primitive)

An object stores related data as key-value pairs.

```js
const user = {
  id: 101,
  name: "Nabeel",
  role: "Admin",
  isActive: true,
};

console.log(user.name); // "Nabeel"
```

### Array

An array is an ordered collection. Arrays are objects in JavaScript.

```js
const users = [
  { id: 1, name: "Nabeel" },
  { id: 2, name: "Ahmed" },
];

console.log(users[0].name); // "Nabeel"
console.log(users.length); // 2
```

### Checking types with `typeof`

```js
typeof "hello"; // "string"
typeof 42; // "number"
typeof true; // "boolean"
typeof undefined; // "undefined"
typeof 10n; // "bigint"
typeof Symbol(); // "symbol"
typeof {}; // "object"
typeof []; // "object"
typeof null; // "object"  <-- historical JavaScript quirk
typeof (() => {}); // "function"
```

Important:

- `typeof null` returns `"object"` for historical reasons. `null` is a primitive.
- Arrays also return `"object"`. Use `Array.isArray(value)` to check for an array.
- Functions are callable objects; `typeof` reports `"function"`.

---

## 3. Primitive vs. Reference Types

The key difference is how values behave when assigned to another variable or passed to a function.

### Primitive values: copied by value

Primitive types are String, Number, Boolean, Undefined, Null, BigInt and Symbol.

```js
let a = 10;
let b = a; // Copies the primitive value

b = 20;

console.log(a); // 10
console.log(b); // 20
```

Changing `b` does not change `a`.

### Objects and arrays: references are copied

Objects and arrays are reference types. Assigning an object to another variable copies the reference, so both variables can refer to the same object.

```js
const user1 = { name: "Nabeel", role: "Developer" };
const user2 = user1;

user2.role = "Admin";

console.log(user1.role); // "Admin"
console.log(user2.role); // "Admin"
```

Both variables refer to the same object. The object itself was not copied.

### `const` and reference types

```js
const settings = { theme: "light" };

settings.theme = "dark"; // Allowed: object is modified
// settings = {};        // Error: variable is reassigned
```

### Copying objects

A spread copy creates a **shallow copy**:

```js
const original = {
  name: "Nabeel",
  address: { city: "Delhi" },
};

const copy = { ...original };

copy.name = "Ahmed";
copy.address.city = "Bengaluru";

console.log(original.name); // "Nabeel"
console.log(original.address.city); // "Bengaluru"
```

The top-level object is new, but the nested `address` object is still shared.

Copy nested objects when you need to change them independently:

```js
const updated = {
  ...original,
  address: {
    ...original.address,
    city: "Bengaluru",
  },
};
```

### Why this matters in React

React state should be updated immutably: create a new object instead of directly changing the existing state object.

```jsx
const [user, setUser] = useState({
  name: "Nabeel",
  role: "Developer",
});

// Correct: create a new object
setUser((currentUser) => ({
  ...currentUser,
  role: "Admin",
}));
```

This gives React a new object reference to work with and helps it detect the state update.

---

## 4. Type Coercion

**Type coercion** means converting a value from one type to another.

JavaScript performs some conversions automatically (implicit coercion). Developers can also convert values explicitly.

### Implicit coercion

#### `+` with a string

If either operand is a string, `+` commonly performs string concatenation.

```js
console.log("5" + 10); // "510"
console.log("Price: " + 5); // "Price: 5"
```

#### Other arithmetic operators

Subtraction, multiplication and division generally convert numeric strings to numbers.

```js
console.log("100" - 50); // 50
console.log("20" * 5); // 100
console.log("100" / 10); // 10
```

#### Boolean to number

```js
console.log(true + 1); // 2 (true becomes 1)
console.log(false + 1); // 1 (false becomes 0)
```

### Explicit conversion

Convert values deliberately when you know the expected type.

```js
const quantity = Number("5");
const price = 100;

const total = quantity * price;
console.log(total); // 500
```

Useful conversions:

```js
Number("42"); // 42
String(42); // "42"
Boolean(1); // true
parseInt("42px", 10); // 42
parseFloat("19.99"); // 19.99
```

Be aware of invalid input:

```js
Number("hello"); // NaN
```

Validate user/API input before using it in calculations.

### Equality: `==` vs. `===`

`==` (loose equality) may convert types before comparing.

```js
5 == "5"; // true
```

`===` (strict equality) compares without type coercion; both type and value must match.

```js
5 === "5"; // false
5 === 5; // true
```

**Practical rule:** Prefer `===` and `!==` to avoid unexpected type conversions.

---

## Truthy and Falsy Values

JavaScript converts values to booleans when they are used in conditions.

### The 8 falsy values

| Value       | Type      |
| ----------- | --------- |
| `false`     | Boolean   |
| `0`         | Number    |
| `-0`        | Number    |
| `0n`        | BigInt    |
| `""`        | String    |
| `null`      | Null      |
| `undefined` | Undefined |
| `NaN`       | Number    |

Everything else is **truthy**, including empty arrays and empty objects.

```js
Boolean(false); // false
Boolean("false"); // true
Boolean(0); // false
Boolean("0"); // true
Boolean(""); // false
Boolean(" "); // true (contains a space)
Boolean([]); // true
Boolean({}); // true
```

**Important:** `"false"` is a non-empty string, not the boolean value `false`. `"0"` is a non-empty string, not the number `0`.

### Real application example

```js
const response = {
  isActive: "false", // String received from an API
};

if (response.isActive) {
  console.log("User is active"); // Runs: non-empty strings are truthy
}
```

Prefer receiving a real boolean from the API:

```js
const response = {
  isActive: false,
};

if (response.isActive) {
  console.log("User is active");
} else {
  console.log("User is inactive");
}
```

### Empty array check

An empty array is truthy, so this does not check whether it contains items:

```js
const users = [];

if (users) {
  // This runs, even when users is empty
}
```

Check its length instead:

```js
if (users.length > 0) {
  console.log("Users available");
}
```

---

## Quick Interview Revision

| Question                   | Short answer                                                         |
| -------------------------- | -------------------------------------------------------------------- |
| `let` vs `const`?          | `let` allows reassignment; `const` does not.                         |
| Why avoid `var`?           | It is function-scoped and can cause unexpected scope-related bugs.   |
| What is dynamic typing?    | A variable can hold values of different types over time.             |
| How many primitive types?  | Seven.                                                               |
| Is an array primitive?     | No. An array is an object.                                           |
| Is `null` a primitive?     | Yes, despite `typeof null` returning `"object"`.                     |
| `undefined` vs `null`?     | Unassigned/missing value vs intentional absence.                     |
| What is a reference type?  | An object-like value accessed through a reference.                   |
| What is shallow copying?   | Copying the top-level object while nested objects may remain shared. |
| What is type coercion?     | Conversion from one type to another, automatic or explicit.          |
| `==` vs `===`?             | Loose equality may coerce types; strict equality does not.           |
| Is `"false"` truthy?       | Yes. It is a non-empty string.                                       |
| Is `[]` truthy?            | Yes, even when empty.                                                |
| How do you check an array? | `Array.isArray(value)`.                                              |

## Common Interview Output Questions

Try predicting the output before checking the answer.

```js
// 1
console.log(typeof null);
// "object"

// 2
console.log(typeof []);
// "object"

// 3
console.log(Array.isArray([]));
// true

// 4
console.log("5" + 2);
// "52"

// 5
console.log("5" - 2);
// 3

// 6
console.log(0 == false);
// true

// 7
console.log(0 === false);
// false

// 8
console.log(Boolean("false"));
// true

// 9
console.log(Boolean([]));
// true

// 10
const a = { count: 1 };
const b = a;
b.count = 2;
console.log(a.count);
// 2
```

## 5. Operators

Operators perform operations on values and variables.

### Arithmetic operators

| Operator | Meaning             |  Example |      Result |
| -------- | ------------------- | -------: | ----------: |
| `+`      | Addition            | `10 + 5` |        `15` |
| `-`      | Subtraction         | `10 - 5` |         `5` |
| `*`      | Multiplication      | `10 * 5` |        `50` |
| `/`      | Division            | `10 / 5` |         `2` |
| `%`      | Remainder (modulus) | `10 % 3` |         `1` |
| `**`     | Exponentiation      | `2 ** 3` |         `8` |
| `++`     | Increment by 1      |    `x++` |      Adds 1 |
| `--`     | Decrement by 1      |    `x--` | Subtracts 1 |

```js
const productPrice = 1500;
const quantity = 3;
const discount = 500;

const subtotal = productPrice * quantity;
const finalPrice = subtotal - discount;

console.log(finalPrice); // 4000
```

**Modulus (`%`)** returns the remainder. It is useful for checking even/odd numbers and working with groups or pagination.

```js
console.log(10 % 2); // 0 (even)
console.log(11 % 2); // 1 (odd)
```

**Prefix vs. postfix increment:**

```js
let a = 5;
console.log(a++); // 5: return first, then increment
console.log(a); // 6

let b = 5;
console.log(++b); // 6: increment first, then return
```

### Assignment operators

| Operator | Meaning              |
| -------- | -------------------- |
| `=`      | Assign               |
| `+=`     | Add and assign       |
| `-=`     | Subtract and assign  |
| `*=`     | Multiply and assign  |
| `/=`     | Divide and assign    |
| `%=`     | Remainder and assign |

```js
let walletBalance = 5000;

walletBalance += 1000; // 6000
walletBalance -= 2000; // 4000
```

### Comparison operators

Comparison operators return a Boolean (`true` or `false`).

| Operator | Meaning                            |
| -------- | ---------------------------------- |
| `==`     | Loose equality (may coerce types)  |
| `===`    | Strict equality (no type coercion) |
| `!=`     | Loose inequality                   |
| `!==`    | Strict inequality                  |
| `>`      | Greater than                       |
| `<`      | Less than                          |
| `>=`     | Greater than or equal              |
| `<=`     | Less than or equal                 |

```js
const orderAmount = 2500;

console.log(orderAmount >= 2000); // true
console.log(5 == "5"); // true
console.log(5 === "5"); // false
```

**Prefer `===` and `!==`** to avoid unexpected type coercion.

### Logical operators

Logical operators combine conditions or reverse a condition.

| Operator | Meaning | Result                         |
| -------- | ------- | ------------------------------ | --- | ------------------------------------- |
| `&&`     | AND     | Both conditions must be truthy |
| `        |         | `                              | OR  | At least one condition must be truthy |
| `!`      | NOT     | Reverses truthiness            |

```js
const isActive = true;
const isAdmin = true;

if (isActive && isAdmin) {
  console.log("Access granted");
}
```

```js
const emailProvided = false;
const phoneProvided = true;

if (emailProvided || phoneProvided) {
  console.log("Login details provided");
}
```

```js
const isBlocked = false;

if (!isBlocked) {
  console.log("User can access the platform");
}
```

### Short-circuit evaluation

`&&` and `||` return one of their operands, not necessarily a Boolean.

- `a && b`: returns `a` if `a` is falsy; otherwise evaluates and returns `b`.
- `a || b`: returns `a` if `a` is truthy; otherwise evaluates and returns `b`.

```js
const user = null;
const name = user && user.name;

console.log(name); // null
```

```js
const username = "";
const displayName = username || "Guest";

console.log(displayName); // "Guest"
```

### Nullish coalescing (`??`)

Returns the right-hand value only when the left-hand value is `null` or `undefined`.

```js
const discount = 0;

console.log(discount || 10); // 10
console.log(discount ?? 10); // 0
```

Difference:

- `||` falls back for any falsy value (`0`, `false`, `""`, `null`, `undefined`, etc.).
- `??` falls back only for `null` or `undefined`.

### Ternary operator (`? :`)

A concise expression for a simple `if...else`.

```js
const isLoggedIn = true;

const buttonText = isLoggedIn ? "Logout" : "Login";
```

Syntax:

```js
condition ? valueIfTrue : valueIfFalse;
```

Use it for simple choices. Prefer `if...else` for complex logic.

---

## 6. Conditional Statements

Conditional statements execute different code depending on whether conditions are true or false.

### `if`

Executes a block only when its condition is truthy.

```js
const orderAmount = 3000;

if (orderAmount >= 2000) {
  console.log("Free delivery available");
}
```

### `if...else`

Chooses between two branches.

```js
const isEmailVerified = false;

if (isEmailVerified) {
  console.log("Account activated");
} else {
  console.log("Please verify your email");
}
```

### `if...else if...else`

Checks multiple conditions from top to bottom. The first matching branch runs.

```js
const marks = 78;

if (marks >= 90) {
  console.log("Grade A");
} else if (marks >= 75) {
  console.log("Grade B");
} else if (marks >= 60) {
  console.log("Grade C");
} else if (marks >= 40) {
  console.log("Grade D");
} else {
  console.log("Failed");
}
```

### Nested `if`

An `if` statement inside another conditional statement.

```js
const isLoggedIn = true;
const userRole = "admin";

if (isLoggedIn) {
  if (userRole === "admin") {
    console.log("Welcome to Admin Dashboard");
  } else {
    console.log("You do not have admin permission");
  }
} else {
  console.log("Please log in first");
}
```

Avoid deeply nested conditions when simpler logic or early returns can make the code clearer.

### `switch`

Useful when comparing one expression against several specific values.

```js
const orderStatus = "shipped";

switch (orderStatus) {
  case "pending":
    console.log("Waiting for confirmation");
    break;

  case "confirmed":
    console.log("Order confirmed");
    break;

  case "shipped":
    console.log("Order is on the way");
    break;

  case "delivered":
    console.log("Order delivered");
    break;

  default:
    console.log("Unknown order status");
}
```

- `case` defines a value to match.
- `break` exits the switch.
- `default` runs when no case matches.
- Without `break`, execution can continue into later cases. This is called **fall-through**.

---

## 7. Loops

Loops repeat a block of code. They are useful for processing API results, database records, products, students and other collections.

### `for` loop

Useful when you need control over the counter or iteration.

```js
for (let i = 0; i < 5; i++) {
  console.log(i);
}
```

Parts:

1. Initialization: `let i = 0`
2. Condition: `i < 5`
3. Update: `i++`

Example: processing records by index.

```js
const students = [
  { name: "Nabeel", marks: 85 },
  { name: "Ahmed", marks: 72 },
  { name: "Muzammil", marks: 35 },
];

for (let i = 0; i < students.length; i++) {
  console.log(students[i].name);
}
```

### `while` loop

Repeats while its condition is truthy. Useful when the number of iterations is not known in advance.

```js
let retryCount = 0;

while (retryCount < 3) {
  console.log("Retrying request");
  retryCount++;
}
```

Make sure the condition eventually becomes false, or the loop may run forever.

### `do...while` loop

Executes the body at least once, then checks the condition.

```js
let attempt = 1;

do {
  console.log("Login attempt:", attempt);
  attempt++;
} while (attempt <= 3);
```

- `while`: checks before running.
- `do...while`: runs once before checking.

### `for...of`

Iterates over values from an iterable, such as an array or string.

```js
const products = ["Laptop", "Keyboard", "Mouse"];

for (const product of products) {
  console.log(product);
}
```

Example: calculate a cart total.

```js
const cart = [
  { name: "Laptop", price: 50000 },
  { name: "Mouse", price: 1000 },
  { name: "Keyboard", price: 2000 },
];

let total = 0;

for (const product of cart) {
  total += product.price;
}

console.log(total); // 53000
```

### `for...in`

Iterates over an object's enumerable property keys.

```js
const user = {
  name: "Nabeel",
  role: "Developer",
  city: "Delhi",
};

for (const key in user) {
  console.log(key, user[key]);
}
```

Use `for...of` for array values. Use `for...in` mainly for object keys. For own properties only, consider `Object.keys()`, `Object.entries()` or `Object.hasOwn()`.

### `break` and `continue`

`break` exits the loop completely.

```js
const users = ["Nabeel", "Ahmed", "Muzammil"];

for (const user of users) {
  if (user === "Ahmed") {
    break;
  }

  console.log(user);
}

// Output: Nabeel
```

`continue` skips the current iteration and moves to the next one.

```js
for (const user of users) {
  if (user === "Ahmed") {
    continue;
  }

  console.log(user);
}

// Output: Nabeel, Muzammil
```

### Loop comparison

| Loop         | Common use                       |
| ------------ | -------------------------------- |
| `for`        | Counter-controlled iteration     |
| `while`      | Repeat while a condition is true |
| `do...while` | Run at least once                |
| `for...of`   | Values from iterables            |
| `for...in`   | Enumerable object keys           |

---

## 8. Functions

A function is a reusable block of code that performs a task. It can receive input and return a result.

```js
function calculateTotal(price, quantity) {
  return price * quantity;
}

const total = calculateTotal(1000, 3);

console.log(total); // 3000
```

### Function declaration

```js
function greetUser() {
  console.log("Welcome to the platform");
}

greetUser(); // Function call
```

- `function` is the keyword.
- `greetUser` is the function name.
- The function body contains the code.
- `greetUser()` calls the function.

### Parameters vs. arguments

- **Parameters** are variable names in the function definition.
- **Arguments** are actual values passed when calling the function.

```js
function calculateTotal(price, quantity) {
  return price * quantity;
}

calculateTotal(1000, 3);
```

Here, `price` and `quantity` are parameters; `1000` and `3` are arguments.

### `return` vs. `console.log()`

`return` sends a value back to the caller. `console.log()` only displays a value.

```js
function add(a, b) {
  console.log(a + b);
}

const result = add(10, 20);

console.log(result); // undefined
```

The function did not return anything, so its result is `undefined`.

```js
function add(a, b) {
  return a + b;
}

const result = add(10, 20);

console.log(result); // 30
```

After a function executes `return`, it exits that function.

### Default parameters

A default value is used when an argument is omitted or is `undefined`.

```js
function createUser(name, role = "student") {
  return { name, role };
}

console.log(createUser("Nabeel"));
// { name: "Nabeel", role: "student" }
```

### Function expression

A function can be assigned to a variable.

```js
const calculateTotal = function (price, quantity) {
  return price * quantity;
};

console.log(calculateTotal(1000, 2)); // 2000
```

A function expression assigned to `const` cannot be called before that variable is initialized.

### Callback function

A callback is a function passed to another function so that the receiving function can call it.

```js
function processPayment(amount, callback) {
  console.log("Processing payment:", amount);
  callback();
}

function paymentSuccess() {
  console.log("Payment successful");
}

processPayment(5000, paymentSuccess);
```

Pass `paymentSuccess`, not `paymentSuccess()`: the first passes the function; the second calls it immediately.

Callbacks are common in event handlers, array methods and asynchronous JavaScript.

```js
const users = ["Nabeel", "Ahmed", "Muzammil"];

users.forEach(function (user) {
  console.log(user);
});
```

---

## 9. Arrow Functions

Arrow functions provide a shorter function syntax. They were introduced in ES6 (2015).

### Basic syntax

```js
const add = (a, b) => {
  return a + b;
};

console.log(add(10, 20)); // 30
```

### Implicit return

When the function body is a single expression, omit braces and `return`.

```js
const add = (a, b) => a + b;
const square = (number) => number * number;
```

### One parameter and no parameters

```js
const greet = (name) => `Welcome ${name}`;

const getMessage = () => "Welcome to the platform";
```

Parentheses around a single parameter are optional. Use `()` when there are no parameters.

### Returning an object

Wrap an object literal in parentheses when returning it implicitly.

```js
const createUser = (name, role) => ({
  name,
  role,
});

console.log(createUser("Nabeel", "Admin"));
```

### Arrow functions in React

```jsx
function UserProfile() {
  const handleLogout = () => {
    console.log("User logged out");
  };

  return <button onClick={handleLogout}>Logout</button>;
}
```

Arrow functions are also common in array methods:

```js
const products = [
  { name: "Laptop", price: 50000 },
  { name: "Mouse", price: 1000 },
  { name: "Keyboard", price: 2000 },
];

const expensiveProducts = products.filter((product) => product.price > 10000);
```

### Normal function vs. arrow function

| Feature                  | Normal function                   | Arrow function                                |
| ------------------------ | --------------------------------- | --------------------------------------------- |
| Syntax                   | `function () {}`                  | `() => {}`                                    |
| Own `this`               | Determined by how it is called    | No own `this`; inherits it lexically          |
| Own `arguments`          | Yes (for ordinary functions)      | No                                            |
| Can be called with `new` | If constructible                  | No                                            |
| Hoisting                 | Function declarations are hoisted | Depends on how the arrow function is declared |

**Understanding `this`:**

A normal function's `this` depends on how it is called. An arrow function does not create its own `this`; it uses `this` from its surrounding lexical scope.

```js
const user = {
  name: "Nabeel",

  normalMethod() {
    console.log(this.name);
  },

  arrowMethod: () => {
    console.log(this.name);
  },
};

user.normalMethod(); // "Nabeel"
user.arrowMethod(); // Not "Nabeel"; uses surrounding this
```

Practical rule:

- Use arrow functions for callbacks and places where lexical `this` is useful.
- Use normal methods when you need `this` to refer to the calling object.

---

## 10. Scope

**Scope** determines where a variable can be accessed in a program.

### Global scope

A variable declared outside functions and blocks is available throughout its accessible script or module scope.

```js
const appName = "Nizam ERP";

function showAppName() {
  console.log(appName);
}

showAppName(); // "Nizam ERP"
```

### Function scope

Variables declared inside a function are accessible within that function, not outside it.

```js
function createUser() {
  const username = "Nabeel";
  console.log(username); // Works
}

createUser();

console.log(username); // ReferenceError
```

### Block scope

A block is code inside `{}`. `let` and `const` are block-scoped.

```js
if (true) {
  let age = 24;
  const role = "Developer";

  console.log(age, role); // Works
}

console.log(age); // ReferenceError
```

`var` is not block-scoped; it is function-scoped (or global-scoped when declared at the top level of a classic script).

```js
if (true) {
  var username = "Nabeel";
}

console.log(username); // "Nabeel"
```

### Module scope

Top-level declarations in an ES module belong to that module. They are not automatically global or directly accessible from other modules. Export values that other modules need.

**user.js**

```js
const username = "Nabeel";

export function getUsername() {
  return username;
}
```

**app.js**

```js
import { getUsername } from "./user.js";

console.log(getUsername());
```

### Lexical scope

A function can access variables from the scope in which it was defined, including outer scopes.

```js
function outerFunction() {
  const username = "Nabeel";

  function innerFunction() {
    console.log(username);
  }

  innerFunction();
}

outerFunction(); // "Nabeel"
```

The inner function can access `username` because of lexical scope.

### Closures

A closure occurs when a function retains access to variables from its lexical (outer) scope, even after that outer function has finished executing.

Example: private counter.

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
console.log(counter()); // 3
```

Why does it work?

1. `createCounter()` creates the local variable `count`.
2. It returns an inner function.
3. The outer function finishes.
4. The returned function still has access to `count`.
5. Each call updates the same retained variable.

Closures are useful for:

- Data privacy and encapsulation.
- Function factories.
- Callbacks and event handlers.
- Maintaining state.
- Memoization.

---

## Quick Interview Revision

| Question                      | Short answer                                                                        |
| ----------------------------- | ----------------------------------------------------------------------------------- | --------- | ------------------------------------------------------------ | --- | ---------------------------------------------------------------- |
| What is an operator?          | A symbol that performs an operation on values.                                      |
| What does `%` do?             | Returns the remainder after division.                                               |
| `++x` vs. `x++`?              | Prefix increments before returning; postfix returns before incrementing.            |
| `&&` vs. `                    |                                                                                     | `?        | AND requires both sides to be truthy; OR needs at least one. |
| `                             |                                                                                     | `vs.`??`? | `                                                            |     | `falls back for any falsy value;`??`only for`null`or`undefined`. |
| What is a ternary operator?   | A short conditional expression: `condition ? a : b`.                                |
| `if...else` vs. `switch`?     | `if...else` handles conditions/ranges; `switch` compares one expression with cases. |
| `break` vs. `continue`?       | `break` exits the loop; `continue` skips the current iteration.                     |
| `for...of` vs. `for...in`?    | `for...of` iterates values; `for...in` iterates enumerable keys.                    |
| What is a function?           | A reusable block of code that can take inputs and return a result.                  |
| Parameter vs. argument?       | Parameter is in the definition; argument is passed at the call.                     |
| `return` vs. `console.log()`? | `return` gives a value to the caller; `console.log()` displays it.                  |
| What is a callback?           | A function passed to another function to be called by it.                           |
| What is an arrow function?    | A shorter function syntax with lexical `this`.                                      |
| What is scope?                | Where a variable can be accessed.                                                   |
| What is lexical scope?        | Access is determined by where code is written/defined.                              |
| What is a closure?            | A function retaining access to its outer lexical variables.                         |

## Common Interview Output Questions

Predict the output before reading the comment.

```js
// 1. Modulus
console.log(10 % 3);
// 1

// 2. Prefix and postfix
let a = 5;
console.log(a++);
// 5
console.log(++a);
// 7

// 3. Logical OR
console.log(0 || "Guest");
// "Guest"

// 4. Nullish coalescing
console.log(0 ?? 10);
// 0

// 5. Ternary
const role = "admin";
console.log(role === "admin" ? "Allowed" : "Denied");
// "Allowed"

// 6. Loop
for (let i = 0; i < 3; i++) {
  console.log(i);
}
// 0, 1, 2

// 7. Continue
for (let i = 1; i <= 3; i++) {
  if (i === 2) continue;
  console.log(i);
}
// 1, 3

// 8. Return
function add(a, b) {
  return a + b;
}
console.log(add(4, 6));
// 10

// 9. Arrow function
const double = (n) => n * 2;
console.log(double(5));
// 10

// 10. Closure
function createCounter() {
  let count = 0;
  return () => ++count;
}
const counter = createCounter();
console.log(counter(), counter());
// 1 2
```

## 11. Lexical Environment

### What it means

A **lexical environment** is the internal structure JavaScript uses to
keep track of variables and functions that are available in a particular
part of the code.

It contains: - **Environment Record:** stores local variable and
function declarations. - **Outer Environment Reference:** points to the
surrounding lexical environment.

JavaScript determines the scope of a variable from **where the code is
written**, not from where a function is called. This is called _lexical
scoping_.

### Example: A function using configuration from its outer scope

```js
const appConfig = {
  currency: "INR",
};

function formatPrice(amount) {
  return `${appConfig.currency} ${amount}`;
}

console.log(formatPrice(499)); // INR 499
```

`formatPrice` can access `appConfig` because the variable is in an outer
lexical environment.

### Scope chain

When JavaScript needs a variable: 1. It checks the current environment. 2. If it is not there, it checks the outer environment. 3. It continues
outward until it finds the variable or reaches the global environment. 4. If it cannot find the variable, it throws a `ReferenceError`.

```js
const company = "Acme";

function createReport() {
  const department = "Engineering";

  function printReport() {
    const reportName = "Monthly Report";

    console.log(reportName); // Current scope
    console.log(department); // Outer function scope
    console.log(company); // Global/module scope
  }

  printReport();
}
```

### Interview points

- Lexical scope is based on the location where a function is defined.
- Inner functions can access variables from their outer functions.
- Outer functions cannot access variables declared inside inner
  functions.
- Closures work because functions retain access to their lexical
  environment.

---

## 12. Execution Context

### What it means

An **execution context** is the environment in which JavaScript executes
code. It tracks the variables, scope, and `this` value relevant to that
execution.

JavaScript creates different execution contexts as code runs.

### Main types

1.  **Global Execution Context (GEC):** Created when a JavaScript script
    or module starts executing.
2.  **Function Execution Context (FEC):** Created whenever a function is
    called.
3.  **Eval Execution Context:** Created when code is executed using
    `eval()`; generally avoid `eval()` in application code.

### What happens inside an execution context?

A simplified way to understand it is in two stages:

**1. Creation phase** - JavaScript sets up the environment for
declarations. - Function declarations are initialized. - `var`
declarations are initialized with `undefined`. - `let` and `const`
bindings are created but remain uninitialized until their declaration is
evaluated. This period is called the **Temporal Dead Zone (TDZ)**. - The
relevant `this` value is determined.

**2. Execution phase** - Code runs line by line. - Assignments happen. -
Function calls create new function execution contexts.

```js
console.log(userName); // undefined (var is initialized)
var userName = "Nabeel";

console.log(accountType); // ReferenceError: TDZ
let accountType = "premium";
```

### Important distinction

An execution context is the environment for running code. A lexical
environment is the scope-related structure used to resolve identifiers.
They are closely related, but they are not interchangeable terms.

### Interview points

- The global execution context is created before normal script
  execution.
- Every function call creates a new function execution context.
- Contexts are pushed to and popped from the call stack.
- `let` and `const` are not usable before initialization.

---

## 13. Call Stack

### What it means

The **call stack** is a Last In, First Out (LIFO) structure that tracks
which function is currently executing.

When a function is called, its execution context is pushed onto the
stack. When it finishes, that context is popped off.

### Example

```js
function getOrder() {
  validateOrder();
}

function validateOrder() {
  calculateTotal();
}

function calculateTotal() {
  console.log("Total calculated");
}

getOrder();
```

The stack changes approximately like this:

```text
Push: getOrder()
Push: validateOrder()
Push: calculateTotal()
Pop:  calculateTotal()
Pop:  validateOrder()
Pop:  getOrder()
```

The most recently called function finishes first.

### Why it matters

JavaScript normally runs synchronous JavaScript on one main thread. A
long-running synchronous function blocks that thread, delaying other
JavaScript work such as handling user interactions.

### Stack overflow

A function that calls itself without a suitable stopping condition can
keep adding stack frames.

```js
function processItems() {
  processItems(); // No stopping condition
}

processItems(); // Eventually causes a stack overflow
```

### Real-world relevance

If a frontend event handler performs a huge synchronous calculation, the
page can become unresponsive. Moving suitable work to a Web Worker or
breaking work into smaller tasks can help.

### Interview points

- The call stack follows LIFO.
- Function calls push frames; function returns pop them.
- Too much recursion can cause a stack overflow.
- A blocked call stack prevents the browser from running other
  main-thread JavaScript tasks.

---

## 14. Event Loop

### What it means

The **event loop** coordinates the call stack with queues of
asynchronous work. It allows JavaScript to handle operations such as
timers, network responses, and user events without waiting synchronously
for each operation to finish.

A useful browser-level mental model:

- **Call stack:** executes currently running JavaScript.
- **Web APIs / browser facilities:** handle operations such as timers
  and network activity.
- **Task queue (often called macrotask queue):** contains tasks such
  as timer callbacks and many user events.
- **Microtask queue:** contains Promise reactions and
  `queueMicrotask()` callbacks.
- **Event loop:** coordinates when queued callbacks can run.

### Example: Microtasks run before the next timer task

```js
console.log("A");

setTimeout(() => {
  console.log("B");
}, 0);

Promise.resolve().then(() => {
  console.log("C");
});

console.log("D");
```

Output:

```text
A
D
C
B
```

Why? 1. `A` runs synchronously. 2. The timer is scheduled. 3. The
Promise callback is queued as a microtask. 4. `D` runs synchronously. 5.
After the current stack finishes, microtasks are processed. 6. The timer
callback runs in a later task.

A zero-millisecond timer does **not** mean the callback executes
immediately.

### Common microtask sources

- `Promise.then()`, `.catch()`, and `.finally()` callbacks.
- `queueMicrotask()`.
- The continuation after an `await` in an async function.

### Important nuance

The event loop differs between environments. Browsers and Node.js share
the broad idea of a call stack and asynchronous scheduling, but their
APIs and task phases are not identical.

### Interview points

- Synchronous code runs before queued callbacks.
- Promise reactions are microtasks.
- Microtasks are processed before the event loop moves to the next
  task.
- `setTimeout(fn, 0)` schedules a later task; it does not interrupt
  current code.
- Excessive microtasks can delay other tasks.

---

## 15. Callback Functions

### What it means

A **callback** is a function passed to another function so it can be
called later, usually after an operation or event.

Callbacks are commonly used for event handling, timers, array
processing, and asynchronous APIs.

### Example: Handling a button click

```js
const saveButton = document.querySelector("#save");

saveButton.addEventListener("click", function handleSave() {
  console.log("Saving the form...");
});
```

`handleSave` is the callback. The browser calls it when the click event
occurs.

### Example: Callback for an API-style operation

```js
function loadUser(userId, callback) {
  // Imagine this is an asynchronous database/API operation.
  setTimeout(() => {
    const user = { id: userId, name: "Ayesha" };
    callback(null, user);
  }, 500);
}

loadUser(42, (error, user) => {
  if (error) {
    console.error(error);
    return;
  }

  console.log(user);
});
```

This uses the traditional Node.js error-first callback convention: the
first argument is the error, and the second is the result.

### Callback hell

Nested callbacks can make control flow difficult to read and maintain.

```js
getUser(userId, (error, user) => {
  if (error) return handleError(error);

  getOrders(user.id, (error, orders) => {
    if (error) return handleError(error);

    getInvoice(orders[0].id, (error, invoice) => {
      if (error) return handleError(error);
      console.log(invoice);
    });
  });
});
```

Promises and `async/await` usually make this kind of flow easier to
manage.

### Interview points

- A callback is a function passed as an argument.
- A callback may be synchronous or asynchronous.
- Event listeners commonly use callbacks.
- Not every callback is asynchronous: `map()` and `forEach()` invoke
  callbacks synchronously.
- Deeply nested asynchronous callbacks can become difficult to
  maintain.

---

## 16. Promises

### What it means

A **Promise** represents the eventual result of an asynchronous
operation. It may be pending now and fulfilled or rejected later.

### Three states

1.  **Pending:** operation has not settled yet.
2.  **Fulfilled:** operation completed successfully.
3.  **Rejected:** operation failed.

A Promise settles only once: it cannot change from fulfilled to rejected
or from rejected to fulfilled.

### Example: Fetching user data

```js
const userPromise = fetch("/api/users/42");

userPromise
  .then((response) => {
    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    return response.json();
  })
  .then((user) => {
    console.log("User:", user);
  })
  .catch((error) => {
    console.error("Could not load user:", error);
  })
  .finally(() => {
    console.log("Request finished");
  });
```

### Creating a Promise

```js
function checkPayment(paymentId) {
  return new Promise((resolve, reject) => {
    const paymentApproved = true;

    if (paymentApproved) {
      resolve({ paymentId, status: "paid" });
    } else {
      reject(new Error("Payment failed"));
    }
  });
}

checkPayment("PAY-101")
  .then((payment) => console.log(payment))
  .catch((error) => console.error(error.message));
```

In application code, you usually consume Promises returned by APIs
rather than manually wrapping every operation in `new Promise()`.

### Promise methods

---

Method Purpose

---

`then()` Handles fulfillment and returns a
new Promise

`catch()` Handles rejection

`finally()` Runs after settlement, regardless
of outcome

`Promise.all()` Fulfills when all fulfill; rejects
when one rejects

`Promise.allSettled()` Waits for all to settle and reports
each result

`Promise.race()` Settles with the first Promise to
settle

`Promise.any()` Fulfills with the first fulfilled
Promise; rejects if all reject

---

### `Promise.all()` example

A dashboard needs data from multiple endpoints:

```js
const [profile, orders, notifications] = await Promise.all([
  fetch("/api/profile").then((response) => response.json()),
  fetch("/api/orders").then((response) => response.json()),
  fetch("/api/notifications").then((response) => response.json()),
]);
```

The requests can be in progress concurrently. `Promise.all()` rejects if
any input Promise rejects. It does not automatically cancel the other
operations.

### Important points

- A Promise represents a future result, not the result itself.
- `.then()` returns a new Promise, which enables chaining.
- Returning a value from `.then()` passes that value to the next
  `.then()`.
- Throwing inside `.then()` rejects the Promise returned by that
  `.then()`.
- `fetch()` rejects for network-level failures, but HTTP error
  responses such as 404 or 500 do not automatically reject. Check
  `response.ok`.

---

## 17. Async/Await

### What it means

`async/await` is syntax built on Promises that makes asynchronous code
easier to read.

- An `async` function always returns a Promise.
- `await` pauses that async function until the awaited Promise
  settles.
- It does **not** block the entire JavaScript thread.

### Example: Loading an order

```js
async function loadOrder(orderId) {
  const response = await fetch(`/api/orders/${orderId}`);

  if (!response.ok) {
    throw new Error(`Failed to load order: ${response.status}`);
  }

  const order = await response.json();
  return order;
}

loadOrder(101)
  .then((order) => console.log(order))
  .catch((error) => console.error(error.message));
```

### Sequential vs concurrent operations

**Sequential:** use this when the second operation depends on the first.

```js
const user = await getUser(userId);
const orders = await getOrders(user.id);
```

**Concurrent:** use this when operations are independent.

```js
const [products, categories] = await Promise.all([
  getProducts(),
  getCategories(),
]);
```

Using `await` one by one for independent requests adds unnecessary
waiting time.

### Interview points

- `async` functions always return Promises.
- `await` can be used inside async functions, and also at the top
  level of supported JavaScript modules.
- `await` does not block the main thread.
- Use `Promise.all()` for independent operations that should run
  concurrently.
- Use `try/catch` to handle rejected awaited Promises.

---

## 18. Error Handling

### What it means

Error handling is the process of detecting failures and responding to
them safely instead of allowing unexpected errors to break application
behavior.

### `try`, `catch`, and `finally`

```js
async function getCustomer(customerId) {
  try {
    const response = await fetch(`/api/customers/${customerId}`);

    if (!response.ok) {
      throw new Error(`Request failed: ${response.status}`);
    }

    return await response.json();
  } catch (error) {
    console.error("Unable to load customer:", error);
    throw error; // Preserve the failure for the caller
  } finally {
    console.log("Customer request completed");
  }
}
```

- `try`: code that may fail.
- `catch`: handles a thrown error or rejected awaited Promise.
- `finally`: runs whether the operation succeeds or fails.

### Throwing custom errors

```js
function createUser(email) {
  if (!email) {
    throw new Error("Email is required");
  }

  return { email };
}
```

### Custom error classes

```js
class ValidationError extends Error {
  constructor(message) {
    super(message);
    this.name = "ValidationError";
  }
}

function validateQuantity(quantity) {
  if (quantity <= 0) {
    throw new ValidationError("Quantity must be greater than zero");
  }
}
```

### Important distinction: synchronous vs asynchronous errors

`try/catch` catches synchronous errors inside its `try` block and
rejections from Promises that are awaited inside it.

```js
try {
  await saveOrder();
} catch (error) {
  console.error(error);
}
```

But it does not catch a later error from an un-awaited Promise:

```js
try {
  saveOrder(); // Promise is not awaited
} catch (error) {
  // Does not catch a later Promise rejection
}
```

Use `await` or attach `.catch()` when you need to handle that rejection.

### Practical error-handling principles

- Validate input before processing it.
- Do not silently swallow errors.
- Show users a safe, useful message; keep technical details in logs.
- Do not expose passwords, tokens, database credentials, or sensitive
  internal details.
- Add context when logging so the failure can be investigated.
- Handle errors at the layer that can make a meaningful decision.

---

## 19. Array Methods

Array methods help transform, search, filter, aggregate, and update
collections of data.

Consider a product list:

```js
const products = [
  { id: 1, name: "Keyboard", price: 2500, inStock: true },
  { id: 2, name: "Mouse", price: 800, inStock: false },
  { id: 3, name: "Monitor", price: 12000, inStock: true },
];
```

### Methods you should know

Method What it does Returns

---

`map()` Transforms every item New array
`filter()` Keeps items matching a condition New array
`find()` Finds the first matching item Item or `undefined`
`findIndex()` Finds the first matching index Index or `-1`
`some()` Checks whether at least one item matches Boolean
`every()` Checks whether all items match Boolean
`reduce()` Combines items into one result Accumulator result
`forEach()` Runs a function for every item `undefined`
`includes()` Checks whether a value exists Boolean
`indexOf()` Finds a value's index Index or `-1`
`sort()` Sorts the array in place Same array
`slice()` Copies a portion New array
`splice()` Adds/removes items in place Removed items
`concat()` Combines arrays New array
`flat()` Flattens nested arrays New array
`flatMap()` Maps and flattens one level New array

### `map()`: create a UI-friendly list

```js
const productNames = products.map((product) => product.name);
// ["Keyboard", "Mouse", "Monitor"]
```

Use it when you need a transformed array, such as preparing records for
a dropdown or React component.

### `filter()`: apply a condition

```js
const availableProducts = products.filter((product) => product.inStock);
```

### `find()`: locate one record

```js
const selectedProduct = products.find((product) => product.id === 2);
```

Use `find()` when you need the first matching record, not all matching
records.

### `some()` and `every()`

```js
const hasOutOfStockProduct = products.some((product) => !product.inStock);
const allProductsHavePrices = products.every((product) => product.price > 0);
```

### `reduce()`: calculate a cart total

```js
const cart = [
  { name: "Keyboard", price: 2500, quantity: 1 },
  { name: "Mouse", price: 800, quantity: 2 },
];

const total = cart.reduce((sum, item) => {
  return sum + item.price * item.quantity;
}, 0);

console.log(total); // 4100
```

`reduce()` can return a number, object, array, or another value. The
initial value (`0` here) makes the intended accumulator type explicit.

### `sort()`: sorting numbers correctly

```js
const prices = [100, 5, 20];

prices.sort((a, b) => a - b); // [5, 20, 100]
```

Without a comparator, `sort()` converts values to strings and sorts
lexicographically. It also mutates the original array.

To sort without mutating the original:

```js
const sortedPrices = [...prices].sort((a, b) => a - b);
```

Modern JavaScript also provides `toSorted()`, which returns a sorted
copy.

### `slice()` vs `splice()`

```js
const items = ["A", "B", "C", "D"];

const selected = items.slice(1, 3); // ["B", "C"]
// items remains unchanged

const removed = items.splice(1, 2); // ["B", "C"]
// items is now ["A", "D"]
```

### Common interview traps

- `map()` returns a new array; `forEach()` does not return a useful
  transformed array.
- `filter()` returns all matching elements; `find()` returns only the
  first.
- `sort()` and `splice()` mutate the original array.
- `slice()` does not mutate the original array.
- `map()` and `filter()` are not automatically asynchronous. An async
  callback gives an array of Promises; use `Promise.all()` when you
  need to await all results.

---

## 20. Object Manipulation

Objects store related data as key-value pairs. They are widely used for
API responses, application state, configuration, and domain entities.

### Creating and accessing properties

```js
const user = {
  id: 42,
  name: "Ayesha",
  role: "admin",
};

console.log(user.name);
console.log(user["role"]);
```

Use dot notation when the property name is known. Use bracket notation
for dynamic keys or keys that are not valid identifier names.

### Adding, updating, and deleting

```js
user.email = "ayesha@example.com";
user.role = "manager";
delete user.email;
```

### Checking properties

```js
Object.hasOwn(user, "name"); // true
```

`Object.hasOwn()` checks whether the object directly owns a property. It
does not count inherited properties.

### Useful object methods

---

Method Purpose

---

`Object.keys(obj)` Returns own enumerable string keys

`Object.values(obj)` Returns own enumerable string
values

`Object.entries(obj)` Returns `[key, value]` pairs

`Object.fromEntries(entries)` Builds an object from key-value
pairs

`Object.assign(target, source)` Copies enumerable own properties
into target

`Object.hasOwn(obj, key)` Checks for an own property

`Object.freeze(obj)` Prevents adding/removing/changing
own properties

`Object.seal(obj)` Prevents adding/removing
properties; existing writable
values can change

---

### Example: Transforming an API object

```js
const settings = {
  theme: "dark",
  notifications: true,
  language: "en",
};

const settingRows = Object.entries(settings).map(([key, value]) => ({
  setting: key,
  value,
}));
```

### Shallow copy vs deep copy

```js
const original = {
  name: "Ayesha",
  address: {
    city: "Noida",
  },
};

const copy = { ...original };
copy.name = "Sara"; // Does not change original.name
copy.address.city = "Delhi"; // Also changes original.address.city
```

Spread creates a **shallow copy**. Nested objects are still shared
references.

For supported structured data, `structuredClone()` can create a deep
copy:

```js
const deepCopy = structuredClone(original);
```

It supports many built-in data types, but not every JavaScript value
(for example, functions cannot be structured-cloned).

### Interview points

- Objects are reference types.
- Assigning an object to another variable copies the reference, not
  the object.
- Spread and `Object.assign()` make shallow copies.
- `Object.freeze()` is shallow; nested objects are not automatically
  frozen.
- `JSON.stringify()` and `JSON.parse()` are not universal deep-cloning
  tools because they lose or alter some types and values.

---

## 21. Destructuring

### What it means

Destructuring extracts values from arrays or properties from objects
into variables.

It is especially useful when working with API responses, function
parameters, and React props.

### Object destructuring

```js
const user = {
  id: 42,
  name: "Ayesha",
  email: "ayesha@example.com",
};

const { name, email } = user;
```

### Renaming variables

```js
const { name: userName } = user;
console.log(userName);
```

### Default values

```js
const { role = "student" } = user;
```

The default is used when the property is `undefined`, not when it is
`null`.

### Nested destructuring

```js
const order = {
  id: 101,
  customer: {
    name: "Ayesha",
    city: "Noida",
  },
};

const {
  customer: { name, city },
} = order;
```

### Array destructuring

```js
const coordinates = [28.6139, 77.209];

const [latitude, longitude] = coordinates;
```

### Skipping values

```js
const [first, , third] = ["name", "email", "role"];
```

### Function parameter destructuring

```js
function createProfile({ name, role = "student" }) {
  return { name, role };
}

createProfile({ name: "Ayesha" });
```

Be aware that this function expects an object argument. Calling it with
no argument causes an error unless you provide a default parameter.

### Interview points

- Object destructuring matches property names.
- Array destructuring matches positions.
- Renaming uses `propertyName: newVariableName`.
- Defaults apply when the extracted value is `undefined`.
- Destructuring does not automatically deep-clone objects.

---

## 22. Spread and Rest Operators

Both use `...`, but their purpose depends on where they appear.

### Spread: expand values

Spread expands an iterable or object properties into another array,
object, or function call.

**Copying and updating an object:**

```js
const user = {
  id: 42,
  name: "Ayesha",
  role: "student",
};

const updatedUser = {
  ...user,
  role: "admin",
};
```

The later `role` property overwrites the earlier one.

**Combining arrays:**

```js
const frontend = ["React", "Next.js"];
const backend = ["Node.js", "Express"];

const stack = [...frontend, ...backend];
```

**Passing array values as function arguments:**

```js
const scores = [78, 92, 85];

console.log(Math.max(...scores)); // 92
```

### Rest: collect remaining values

Rest collects multiple values into an array or object.

**Rest parameters:**

```js
function calculateTotal(...prices) {
  return prices.reduce((total, price) => total + price, 0);
}

calculateTotal(100, 200, 300); // 600
```

**Rest in destructuring:**

```js
const [first, ...remaining] = ["React", "Node.js", "PostgreSQL"];
// first = "React"
// remaining = ["Node.js", "PostgreSQL"]
```

```js
const { password, ...publicUser } = {
  id: 42,
  name: "Ayesha",
  password: "secret",
};
```

This creates a new object without the `password` property. It is not a
security mechanism by itself; sensitive data should never be exposed in
the first place.

### Interview points

- Spread expands; rest collects.
- Rest parameters must be the last parameter in a function definition.
- Spread copies arrays/objects shallowly.
- Object spread copies own enumerable properties.
- Both use the same `...` syntax, but their role depends on context.

---

## 23. Modules

### What they mean

Modules let you split an application into separate files, each
responsible for a particular part of the system.

For example, an application may have separate modules for
authentication, users, products, and payments.

JavaScript's standard module system is **ES Modules (ESM)**.

### Named exports and imports

`userService.js`

```js
export function getUser(userId) {
  return fetch(`/api/users/${userId}`);
}

export const USER_ROLE = "admin";
```

`dashboard.js`

```js
import { getUser, USER_ROLE } from "./userService.js";
```

Named imports must use the exported names, unless you rename them with
`as`.

### Default export

`formatDate.js`

```js
export default function formatDate(date) {
  return new Intl.DateTimeFormat("en-IN").format(date);
}
```

`dashboard.js`

```js
import formatDate from "./formatDate.js";
```

A module can have one default export and multiple named exports.

### Renaming imports

```js
import { getUser as fetchUser } from "./userService.js";
```

### Dynamic imports

Use `import()` to load a module when needed. It returns a Promise.

```js
async function openReports() {
  const reportsModule = await import("./reports.js");
  reportsModule.loadReports();
}
```

This can support lazy loading and code splitting.

### ESM vs CommonJS

---

ES Modules CommonJS

---

`import` / `export` `require()` / `module.exports`

Standard JavaScript module system Traditional Node.js module system

Static imports are analyzed before `require()` is a runtime function
execution call

Supports top-level `await` in Does not use ESM top-level `await`
modules in the same way

---

### Important points

- ESM modules have their own scope.
- Modules are automatically in strict mode.
- Imports are live bindings to exported values, not ordinary copied
  values.
- A module is generally evaluated once and cached by its module
  identity.
- Node.js supports ESM and CommonJS; project configuration and file
  extensions affect how files are interpreted.

---

## 24. ES6+ Features

ES6 (ECMAScript 2015) introduced major improvements to JavaScript.
JavaScript has continued to receive new features in later ECMAScript
versions.

### Important features

---

Feature Purpose

---

`let` and `const` Block-scoped variable declarations

Arrow functions Shorter function syntax and lexical
`this`

Template literals String interpolation and multiline
strings

Destructuring Extract values from arrays and
objects

Spread/rest Expand or collect values

Default parameters Provide defaults for
missing/undefined arguments

Classes Cleaner syntax for
constructor/prototype-based objects

Modules Organize code using imports and
exports

Promises Represent eventual asynchronous
results

`Map` and `Set` Specialized key-value and
unique-value collections

Optional chaining `?.` Safely access a property in a
nullable chain

Nullish coalescing `??` Default only for `null` or
`undefined`

`async/await` Write Promise-based code in a
sequential style

`BigInt` Represent integers larger than
Number's safe integer range

`Symbol` Create unique primitive values

`Object.entries()` Work with an object's key-value
pairs

`Array.includes()` Check whether an array contains a
value

---

### Optional chaining

```js
const city = user?.address?.city;
```

If `user` or `address` is `null` or `undefined`, the expression returns
`undefined` instead of throwing.

### Nullish coalescing vs OR

```js
const pageSize = userInput ?? 20;
```

`??` uses the default only when the left side is `null` or `undefined`.

```js
const pageSize = userInput || 20;
```

`||` uses the default for any falsy value, including `0`, `false`, and
`""`.

Use `??` when `0` or an empty string can be valid values.

### Template literals

```js
const customerName = "Ayesha";
const message = `Welcome back, ${customerName}!`;
```

### Default parameters

```js
function fetchOrders(status = "all") {
  return `/api/orders?status=${status}`;
}
```

### Interview points

Know what each feature solves, not just its syntax. Be especially
comfortable explaining block scope, arrow-function `this`,
destructuring, spread/rest, optional chaining, nullish coalescing,
modules, and Promises.

---

## 25. Prototypes

### What they mean

In JavaScript, objects can inherit properties and methods from other
objects. The object from which another object inherits is its
**prototype**.

When accessing a property, JavaScript first checks the object itself. If
it does not find the property, it looks up the prototype chain.

### Example

```js
const user = {
  name: "Ayesha",
};

console.log(user.toString());
```

`toString()` is not an own property of `user`. It is available through
the prototype chain.

### Inspecting prototypes

```js
const user = { name: "Ayesha" };

Object.getPrototypeOf(user);
Object.hasOwn(user, "name"); // true
Object.hasOwn(user, "toString"); // false
```

Avoid using the legacy `__proto__` accessor in new code. Prefer
`Object.getPrototypeOf()` and `Object.setPrototypeOf()` when prototype
inspection or changes are actually needed.

### Constructor functions and `.prototype`

```js
function User(name) {
  this.name = name;
}

User.prototype.greet = function () {
  return `Hello, ${this.name}`;
};

const user1 = new User("Ayesha");
const user2 = new User("Sara");

user1.greet(); // "Hello, Ayesha"
```

Both instances can use the same `greet` method through their shared
prototype instead of each storing a separate method function.

### Important distinction

- `User.prototype` is the object that instances created with
  `new User()` inherit from.
- `Object.getPrototypeOf(user1)` returns that instance's actual
  prototype.
- The `.prototype` property is generally present on ordinary
  constructor functions, not on every function or arrow function.

### Interview points

- JavaScript uses prototype-based inheritance.
- Property lookup follows the prototype chain.
- Shared methods can live on a prototype.
- An object's own properties can shadow inherited properties.

---

## 26. Prototypal Inheritance

### What it means

**Prototypal inheritance** means one object can inherit properties and
methods from another object through the prototype chain.

### Example: Shared employee behavior

```js
const employeeMethods = {
  introduce() {
    return `${this.name} works in ${this.department}`;
  },
};

const employee = Object.create(employeeMethods);

employee.name = "Ayesha";
employee.department = "Engineering";

console.log(employee.introduce());
```

`employee` does not own `introduce()`. It inherits the method from
`employeeMethods`.

### Prototype chain

```text
employee
   |
   v
employeeMethods
   |
   v
Object.prototype
   |
   v
null
```

The exact chain depends on how an object is created. For example,
`Object.create(null)` creates an object with no prototype.

### Property shadowing

```js
const defaults = {
  theme: "light",
};

const userSettings = Object.create(defaults);
userSettings.theme = "dark";

console.log(userSettings.theme); // "dark"
```

The own `theme` property shadows the inherited property.

### Why it matters

- It is the foundation of JavaScript's object-oriented behavior.
- It allows methods to be shared across instances.
- It explains how built-in methods such as `toString()` are available.
- JavaScript classes use prototypes under the hood.

---

## 27. Classes

### What they mean

Classes provide a clearer syntax for creating objects and implementing
inheritance. JavaScript classes are built on top of the prototype
system.

### Example: Order model

```js
class Order {
  constructor(id, total) {
    this.id = id;
    this.total = total;
  }

  getSummary() {
    return `Order ${this.id}: ₹${this.total}`;
  }
}

const order = new Order(101, 2500);
console.log(order.getSummary());
```

- `class` defines the class.
- `constructor()` initializes each instance.
- `new` creates an instance and calls the constructor.
- `getSummary()` is placed on `Order.prototype`, so instances share
  it.

### Inheritance with `extends`

```js
class User {
  constructor(name) {
    this.name = name;
  }

  getName() {
    return this.name;
  }
}

class Admin extends User {
  constructor(name, permissions) {
    super(name);
    this.permissions = permissions;
  }

  deleteUser(userId) {
    return `Deleting user ${userId}`;
  }
}

const admin = new Admin("Ayesha", ["users:delete"]);
```

`super(name)` calls the parent constructor. In a derived class,
`super()` must be called before using `this` in the constructor.

### Getters and setters

```js
class Product {
  constructor(price) {
    this._price = price;
  }

  get price() {
    return this._price;
  }

  set price(value) {
    if (value < 0) {
      throw new Error("Price cannot be negative");
    }

    this._price = value;
  }
}

const product = new Product(500);
product.price = 700;
console.log(product.price);
```

### Static methods

```js
class Currency {
  static format(amount) {
    return new Intl.NumberFormat("en-IN", {
      style: "currency",
      currency: "INR",
    }).format(amount);
  }
}

Currency.format(2500);
```

A static method belongs to the class itself, not to its instances.

### Interview points

- Classes are syntactic sugar over JavaScript's prototype-based
  inheritance model.
- Class bodies run in strict mode.
- Class declarations are subject to a TDZ.
- Instance methods are generally stored on the class prototype.
- Static methods belong to the class.
- `extends` establishes inheritance; `super()` calls the parent
  constructor.

---

## 28. `this` Keyword

### What it means

`this` refers to a value determined by **how a function is called**. It
is not simply determined by where the function is written.

The most important exception is an arrow function: it does not create
its own `this`; it captures `this` from its surrounding lexical scope.

### 1. Object method call

```js
const user = {
  name: "Ayesha",

  greet() {
    console.log(this.name);
  },
};

user.greet(); // "Ayesha"
```

Here, `this` refers to the object before the dot: `user`.

### 2. Standalone function call

```js
function showThis() {
  console.log(this);
}

showThis();
```

In strict mode, `this` is `undefined` for a plain function call. In
non-strict browser scripts, it can be the global object. Modules are
strict mode, so a plain function call there has `this === undefined`.

### 3. Arrow functions

```js
const user = {
  name: "Ayesha",

  greetLater() {
    setTimeout(() => {
      console.log(this.name);
    }, 500);
  },
};

user.greetLater(); // "Ayesha"
```

The arrow function captures `this` from `greetLater()`.

An arrow function does not get its `this` from the object that calls it:

```js
const user = {
  name: "Ayesha",
  greet: () => console.log(this.name),
};

user.greet(); // Not reliably "Ayesha"
```

Avoid arrow functions for object methods when you need the method's
`this` to refer to the object.

### 4. `call()`, `apply()`, and `bind()`

```js
function introduce(city, role) {
  return `${this.name} is a ${role} in ${city}`;
}

const user = { name: "Ayesha" };

introduce.call(user, "Noida", "developer");
introduce.apply(user, ["Noida", "developer"]);

const introduceAyesha = introduce.bind(user);
introduceAyesha("Noida", "developer");
```

---

Method What it does

---

`call()` Calls immediately with a chosen
`this`; arguments are passed
separately

`apply()` Calls immediately with a chosen
`this`; arguments are passed as an
array-like value

`bind()` Returns a new function with `this`
bound

---

`call()`, `apply()`, and `bind()` cannot change the `this` of an arrow
function.

### 5. `this` in a class

```js
class User {
  constructor(name) {
    this.name = name;
  }

  greet() {
    return this.name;
  }
}

const user = new User("Ayesha");
user.greet();
```

When called as `user.greet()`, `this` refers to `user`.

### Interview points

Always ask: **How was this function called?** - `obj.method()` → `this`
is generally `obj`. - Plain function call → `undefined` in strict
mode. - Arrow function → inherits lexical `this`. - `new Constructor()`
→ `this` refers to the new instance. - `call`, `apply`, `bind` → set
`this` for ordinary functions.

---

## 29. Map, Set, WeakMap, WeakSet

These are built-in collections with different rules for storing data.

### Map

A `Map` stores key-value pairs. Unlike ordinary objects, its keys can be
values of any type, including objects.

```js
const userRoles = new Map();

userRoles.set(101, "admin");
userRoles.set(102, "student");

console.log(userRoles.get(101)); // "admin"
console.log(userRoles.has(102)); // true
console.log(userRoles.size); // 2

userRoles.delete(102);
```

Useful methods: - `set(key, value)` - `get(key)` - `has(key)` -
`delete(key)` - `clear()` - `size`

Use a `Map` when you need a collection of key-value pairs with arbitrary
key types or frequent additions and removals.

### Set

A `Set` stores unique values.

```js
const selectedPermissions = new Set([
  "users:read",
  "users:write",
  "users:read",
]);

console.log(selectedPermissions.size); // 2

selectedPermissions.add("orders:read");
selectedPermissions.has("users:write"); // true
selectedPermissions.delete("users:write");
```

Useful methods: - `add(value)` - `has(value)` - `delete(value)` -
`clear()` - `size`

A common use is removing duplicate primitive values:

```js
const uniqueTags = [...new Set(["react", "node", "react"])];
```

For objects, `Set` checks identity, not whether two objects have the
same contents.

### WeakMap

A `WeakMap` stores key-value pairs where keys must be objects or
non-registered symbols. Object keys are held weakly: the map does not
keep an otherwise unreachable key object alive.

```js
const privateMetadata = new WeakMap();

function attachMetadata(user, metadata) {
  privateMetadata.set(user, metadata);
}

const user = { id: 101 };
attachMetadata(user, { lastViewedPage: "/dashboard" });

console.log(privateMetadata.get(user));
```

Important characteristics: - Keys must be objects or eligible symbols. -
It is not iterable. - It has no `size` property. - It is useful for
metadata associated with object lifetimes.

### WeakSet

A `WeakSet` stores object references weakly.

```js
const processedOrders = new WeakSet();

const order = { id: 101 };

processedOrders.add(order);
console.log(processedOrders.has(order)); // true
```

Important characteristics: - Values must be objects. - It is not
iterable. - It has no `size` property. - It can track whether an object
has been processed without keeping that object alive solely because it
is in the set.

### Comparison

---

Collection Stores Iterable? Common use

---

`Map` Any key → value Yes Dynamic key-value
data

`Set` Unique values Yes Uniqueness and
membership checks

`WeakMap` Object/eligible No Metadata tied to
symbol keys → object lifetime
values

`WeakSet` Objects No Tracking object
membership/lifetime

---

**Important:** Weak collections are not a general-purpose replacement
for `Map` or `Set`. Their weak references and lack of iteration are
deliberate design choices.

---

## 30. Memory Management

### What it means

Memory management is how a program allocates memory for values and
objects, uses that memory, and eventually makes unused memory available
again.

JavaScript automatically manages memory, but developers can still write
code that retains unnecessary references.

### Basic lifecycle

1.  **Allocate:** memory is reserved when values and objects are
    created.
2.  **Use:** the application reads and updates those values.
3.  **Release:** memory can be reclaimed when values are no longer
    reachable.

### Stack and heap: a useful mental model

- The **call stack** tracks function execution and local execution
  state.
- The **heap** is commonly used for objects and other dynamically
  allocated data.

This is a simplified model. The exact storage strategy is an
implementation detail of the JavaScript engine.

### References matter

```js
let user = {
  name: "Ayesha",
};

let anotherReference = user;

user = null;
```

The object is still reachable through `anotherReference`. Setting one
variable to `null` does not guarantee that the object can be collected.

```js
anotherReference = null;
```

Now, assuming no other references exist, the object is eligible for
garbage collection.

### Common sources of memory leaks

**1. Unremoved event listeners**

```js
function handleResize() {
  console.log(window.innerWidth);
}

window.addEventListener("resize", handleResize);

// When the component or feature is removed:
window.removeEventListener("resize", handleResize);
```

**2. Timers that are never cleared**

```js
const timerId = setInterval(() => {
  refreshDashboard();
}, 5000);

// When no longer needed:
clearInterval(timerId);
```

**3. Unnecessary global references**

Keeping large objects in global variables can keep them reachable for
the lifetime of the application.

**4. Closures retaining large data**

A closure can keep outer variables reachable. This is useful when
intentional, but unnecessary references can retain more memory than
expected.

**5. Detached DOM nodes**

A DOM element removed from the document can still occupy memory if
JavaScript retains a reference to it.

### Practical habits

- Remove event listeners when their work is finished.
- Clear timers when components or features are disposed.
- Avoid unnecessary global state.
- Release references to large data when it is no longer needed.
- Be careful with caches: give them sensible size or expiry policies.
- Use browser or Node.js memory profiling tools to investigate real
  memory growth.

---

## 31. Garbage Collection

### What it means

**Garbage collection (GC)** is the automatic process by which a
JavaScript engine identifies memory that is no longer reachable and
reclaims it.

You generally do not manually free JavaScript objects.

### Reachability

An object can be collected when it is no longer reachable from the
engine's roots, such as active execution contexts and relevant global
references.

```js
function createReport() {
  const report = {
    title: "Monthly Sales",
    rows: new Array(1000).fill({ amount: 100 }),
  };

  return report;
}

let currentReport = createReport();

// The report remains reachable through currentReport.
currentReport = null;

// If there are no other references, it becomes eligible for collection.
```

### Mark-and-sweep: the core idea

A common garbage-collection strategy is **mark-and-sweep**:

1.  Start from known roots.
2.  Mark objects reachable from those roots.
3.  Identify objects that were not marked.
4.  Reclaim memory occupied by unreachable objects.

Modern JavaScript engines use more sophisticated and optimized
strategies as well. GC timing is controlled by the engine; you should
not assume that memory is reclaimed immediately after a reference is
removed.

### Circular references

Circular references alone do not necessarily cause memory leaks.

```js
let first = {};
let second = {};

first.other = second;
second.other = first;

first = null;
second = null;
```

If neither object is reachable from the program's roots, a modern
tracing garbage collector can collect both.

### Why memory leaks can still happen

A memory leak occurs when the application keeps references to data it no
longer needs. The garbage collector cannot reclaim reachable objects,
even if the application has no practical use for them.

### WeakMap and garbage collection

WeakMap keys do not keep their key objects alive. This makes WeakMap
useful for attaching metadata to objects without extending those
objects' lifetimes solely because of the metadata association.

### Interview points

- JavaScript uses automatic garbage collection.
- Reachability is more important than whether a variable is still
  conceptually useful.
- Mark-and-sweep is a key GC concept.
- Circular references can be collected if they are unreachable.
- Memory leaks often happen because unnecessary references remain.
- Garbage collection timing is not deterministic from application
  code.

---

# Interview Revision: Important Differences

## 1. Lexical Environment vs Execution Context

---

Lexical Environment Execution Context

---

Tracks identifier bindings and Represents the environment in which
outer scope references code executes

Helps resolve variables Tracks execution-related state,
including relevant `this`

Used to implement lexical scoping Created for global code and
and closures function calls

---

## 2. Call Stack vs Event Loop

---

Call Stack Event Loop

---

Tracks currently executing Coordinates queued asynchronous
functions callbacks with execution

Uses LIFO behavior Coordinates tasks and microtasks

A function call pushes a frame Queued callbacks wait until the
stack can process them

---

## 3. Callback vs Promise vs Async/Await

---

Callback Promise Async/Await

---

Function passed to Object representing a Syntax for working with
another function future result Promises

Can become deeply Supports chaining and Makes asynchronous flow
nested composition easier to read

Common in events and Common in modern APIs Common in application
older APIs code

---

## 4. `map()` vs `forEach()`

---

`map()` `forEach()`

---

Returns a new array Returns `undefined`

Use to transform data Use for side effects

Does not mutate the source by Does not mutate the source by
itself itself, but callback can

---

## 5. `find()` vs `filter()`

`find()` `filter()`

---

Returns first matching element Returns all matching elements
Returns `undefined` if no match Returns an empty array if no match

## 6. `slice()` vs `splice()`

`slice()` `splice()`

---

Returns a shallow copy of a portion Adds/removes/replaces elements
Does not mutate original array Mutates original array

## 7. `null` vs `undefined` in defaults

```js
const value = null;

value || "default"; // "default"
value ?? "default"; // "default"

const zero = 0;

zero || 10; // 10
zero ?? 10; // 0
```

Use `??` when only missing (`null`/`undefined`) values should trigger a
fallback.

## 8. Shallow Copy vs Deep Copy

---

Shallow copy Deep copy

---

Copies only the top-level structure Copies nested structures too

Nested objects may remain shared Nested data is independently copied

`{ ...obj }`, `Object.assign()` `structuredClone()` for supported
values

---

## 9. `==` vs `===`

- `==` allows type coercion before comparison.
- `===` compares without type coercion.
- Prefer `===` in most application code to avoid surprising
  conversions.

```js
5 == "5"; // true
5 === "5"; // false
```

## 10. `Map` vs Object

---

Map Object

---

Keys can be any value Property keys are strings or
symbols

Has `size` No built-in `size` property

Directly iterable Use methods such as
`Object.entries()`

Useful for dynamic key-value Useful for structured
collections records/entities

---

---

# Interview Questions to Practise

1.  What is a lexical environment, and how does the scope chain work?
2.  What is an execution context? When is a function execution context
    created?
3.  What happens when a function is called and returned in the call
    stack?
4.  Explain the event loop and the difference between tasks and
    microtasks.
5.  What is a callback? Can a callback be synchronous?
6.  What are the three states of a Promise?
7.  What is the difference between `Promise.all()` and
    `Promise.allSettled()`?
8.  Does `fetch()` reject when the server returns HTTP 404?
9.  Does `await` block the JavaScript main thread?
10. When should you use `Promise.all()`?
11. How do `try/catch/finally` work with async functions?
12. What is the difference between `map()`, `filter()`, and `reduce()`?
13. Which array methods mutate the original array?
14. What is the difference between `slice()` and `splice()`?
15. What is the difference between `find()` and `filter()`?
16. What is the difference between shallow copy and deep copy?
17. What is destructuring? How do defaults work?
18. What is the difference between spread and rest?
19. What is the difference between ESM and CommonJS?
20. What is a prototype in JavaScript?
21. Explain the prototype chain and prototypal inheritance.
22. Are JavaScript classes different from prototypes?
23. How is `this` determined in a normal function call?
24. Why does an arrow function behave differently with `this`?
25. What is the difference between `call()`, `apply()`, and `bind()`?
26. When would you choose a Map instead of an object?
27. What is the difference between Map and WeakMap?
28. What does it mean for an object to be reachable?
29. How does mark-and-sweep garbage collection work?
30. What causes memory leaks in frontend and Node.js applications?

---

# Updated Final Revision Checklist

Below is the checklist that covers **every topic and interview question** in the notes.

---

## Variables & Data Types

- Explain `let`, `const`, and `var` — differences in reassignment, redeclaration, scope, and initialization.

- Explain why `const` prevents reassignment but not mutation of objects/arrays.

- Explain hoisting and the Temporal Dead Zone (TDZ) for `var`, `let`, and `const`.

- List all 7 primitive types and the Object (non-primitive) category.

- Explain dynamic typing with an example.

- Differentiate `undefined` vs `null`.

- Explain `BigInt` and when to use it; explain why you shouldn't mix `BigInt` and `number`.

- Explain `Symbol()` uniqueness.

- Explain `typeof` results for all types, including the `typeof null === "object"` quirk.

- Explain how to check for arrays (`Array.isArray()`).

- Explain why `typeof function` returns `"function"`.

## Primitive vs Reference Types

- Explain copy-by-value for primitives vs copy-by-reference for objects/arrays.

- Demonstrate how assigning an object to another variable shares the reference.

- Explain shallow copy vs deep copy with spread, `Object.assign()`, and `structuredClone()`.

- Explain why nested objects remain shared in a shallow copy.

- Explain immutable state updates in React and why they matter.

## Type Coercion & Truthiness

- Explain implicit vs explicit type coercion.

- Predict output of `"5" + 10`, `"100" - 50`, `true + 1`.

- Explain `Number()`, `String()`, `Boolean()`, `parseInt()`, `parseFloat()`.

- Explain `NaN` and how it arises.

- List all 8 falsy values.

- Explain why `"false"`, `"0"`, `[]`, and `{}` are truthy.

- Explain the API `"false"` string trap and how to fix it.

- Explain how to check for an empty array correctly.

- Differentiate `==` vs `===` with examples.

## Operators

- List arithmetic operators and explain `%` and `**`.

- Explain prefix vs postfix `++`/`--`.

- List assignment operators (`+=`, `-=`, etc.).

- List comparison operators and explain loose vs strict.

- Explain logical operators `&&`, `||`, `!`.

- Explain short-circuit evaluation and what `&&`/`||` actually return.

- Differentiate `||` vs `??` (nullish coalescing) with falsy-value examples.

-- Explain the ternary operator and when to avoid it.

## Conditionals

- Explain `if`, `if...else`, `if...else if...else`.

- Explain nested `if` and why to avoid deep nesting.

- Explain `switch`, `case`, `break`, `default`, and fall-through.

- Compare `if...else` vs `switch` for appropriate use cases.

## Loops

- Explain `for`, `while`, `do...while` and their differences.

- Explain `for...of` vs `for...in` and when to use each.

- Explain `break` vs `continue`.

- Explain risks of infinite loops and how to avoid them.

- Trace loop output for counter, continue, and break examples.

## Functions

- Explain function declaration vs function expression.

- Differentiate parameters vs arguments.

- Explain `return` vs `console.log()`.

- Explain default parameters and when defaults apply (`undefined` only).

- Explain callback functions and how to pass them (without invoking).

- Explain callback hell and how Promises/async-await improve it.

- Explain synchronous vs asynchronous callbacks (`map`/`forEach` are synchronous).

## Arrow Functions

- Explain arrow function syntax, implicit return, and returning object literals.

- Explain lexical `this` in arrow functions vs dynamic `this` in normal functions.

- Explain why arrow functions can't be constructors (`new`).

- Explain arrow functions lack their own `arguments`.

- Explain when to use arrow vs normal functions (callbacks vs object methods).

## Scope & Closures

- Explain global, function, block, and module scope.

- Explain lexical scope and the scope chain.

- Explain closures with the counter example and why they work.

- List closure use cases: data privacy, factories, callbacks, memoization.

- Explain why outer functions cannot access inner function variables.

## Lexical Environment & Execution Context

- Define lexical environment (Environment Record + Outer Environment Reference).

- Explain the scope chain resolution process and `ReferenceError`.

- Define execution context and its types (Global, Function, Eval).

- Explain creation phase vs execution phase.

- Explain how `var`, `let`, `const`, and function declarations are handled in the creation phase.

- Differentiate lexical environment vs execution context.

## Call Stack & Event Loop

- Explain LIFO behavior of the call stack with push/pop tracing.

- Explain stack overflow from unbounded recursion.

- Explain why a blocked call stack freezes the main thread.

- Explain the event loop components: call stack, Web APIs, task queue, microtask queue.

- Predict output ordering of sync code, `setTimeout`, and Promises.

- Explain why microtasks run before the next macrotask.

- Explain that `setTimeout(fn, 0)` is not immediate.

List microtask sources (Promise reactions, `queueMicrotask`, `await` continuations).

- Explain browser vs Node.js event loop differences.

## Promises & Async/Await

- Explain the three Promise states and that a Promise settles only once.

- Explain `then`, `catch`, `finally` and chaining.

- Explain how returning a value from `then` passes to the next `then`.

- Explain how throwing inside `then` rejects the returned Promise.

- Explain `Promise.all`, `allSettled`, `race`, `any` and their differences.

- Explain `Promise.all` rejection behavior and lack of automatic cancellation.

- Explain that `fetch()` does not reject on HTTP 404/500 — check `response.ok`.

- Explain `async` functions always return a Promise.

- Explain that `await` pauses the async function, not the whole thread.

- Explain top-level `await` in modules.

- Differentiate sequential vs concurrent `await` and when to use `Promise.all`.

- Explain `try/catch` with `await` and why un-awaited Promises escape `try/catch`.

## Error Handling

- Explain `try`, `catch`, `finally`.

- Explain throwing custom errors and custom error classes (`extends Error`).

- Explain synchronous vs asynchronous error handling.

- Explain why not to swallow errors silently.

- Explain safe user-facing messages vs internal logs (no sensitive data).

## Array Methods

- Explain `map`, `filter`, `find`, `findIndex`, `some`, `every`, `reduce`, `forEach`.

- Explain `includes`, `indexOf`, `sort`, `slice`, `splice`, `concat`, `flat`, `flatMap`.

- Explain which methods mutate (`sort`, `splice`) and which don't (`slice`, `map`, `filter`).

- Explain `map` vs `forEach` return values.

- Explain `find` vs `filter` return values.

- Explain `reduce` with an initial value and accumulator.

- Explain `sort` without a comparator (string coercion) and `toSorted()`.

- Explain async callbacks in `map` producing an array of Promises and using `Promise.all`.

## Objects & Destructuring

- Explain dot vs bracket notation.

- Explain adding, updating, and deleting properties.

- Explain `Object.hasOwn()` vs inherited properties.

- Explain `Object.keys`, `values`, `entries`, `fromEntries`, `assign`, `freeze`, `seal`.

- Explain shallow vs deep copy and `structuredClone` limitations.

- Explain why `JSON.parse(JSON.stringify())` is not a universal deep clone.

- Explain object destructuring, renaming, defaults (only for `undefined`), nested destructuring.

- Explain array destructuring, skipping values, and parameter destructuring.

- Explain that destructuring does not deep-clone.

## Spread & Rest

- Explain spread for arrays, objects, and function calls.

- Explain rest parameters (must be last) and rest in destructuring.

- Explain property overwrite order in object spread.

- Explain that spread creates shallow copies.

- Explain the `{ password, ...publicUser }` pattern and its security caveat.

## Modules

- Explain named exports/imports and renaming with `as`.

- Explain default export (one per module) vs named exports.

- Explain dynamic `import()` and lazy loading/code splitting.

- Compare ESM vs CommonJS (`import/export` vs `require/module.exports`).

- Explain that modules have their own scope, strict mode, live bindings, and caching.

## ES6+ Features

- List and explain key ES6+ features (let/const, arrow functions, template literals, destructuring, spread/rest, default params, classes, modules, Promises, Map/Set, optional chaining, nullish coalescing, async/await, BigInt, Symbol, `Object.entries`, `Array.includes`).

- Explain optional chaining `?.` and its short-circuit behavior.

- Explain `??` vs `||` when `0` or `""` are valid values.

- Explain template literals and interpolation.

## Prototypes & Inheritance

- Explain prototype-based inheritance and the prototype chain.

- Explain property lookup (own → prototype → … → `null`).

- Explain `Object.getPrototypeOf`, `Object.setPrototypeOf`, and avoiding `__proto__`.

- Explain constructor functions and `.prototype` sharing methods.

- Differentiate `User.prototype` vs `Object.getPrototypeOf(instance)`.

- Explain `Object.create()` and property shadowing.

- Explain `Object.create(null)` (no prototype).

## Classes

- Explain `class`, `constructor`, `new`, and instance methods on the prototype.

- Explain `extends`, `super()`, and the rule that `super()` must precede `this` in derived constructors.

- Explain getters/setters and validation in setters.

- Explain static methods (belong to class, not instances).

- Explain that classes are syntactic sugar over prototypes, run in strict mode, and are subject to TDZ.

## `this` Keyword

- Explain `this` in object method calls (`obj.method()` → `obj`).

- Explain `this` in standalone function calls (strict → `undefined`, non-strict → global).

- Explain lexical `this` in arrow functions.

- Explain why arrow functions are bad for object methods.

- Explain `this` in constructors (`new` → new instance).

- Explain `call`, `apply`, `bind` and their differences.

- Explain that `call`/`apply`/`bind` cannot change arrow function `this`.

## Map, Set, WeakMap, WeakSet

- Explain `Map` (any key type, `size`, iterable) and its methods.

- Explain `Set` (unique values) and deduplication with `[...new Set()]`.

- Explain `WeakMap` (object/eligible symbol keys, not iterable, no `size`, weak references).

- Explain `WeakSet` (object values, not iterable, no `size`).

- Explain why weak collections are not general-purpose replacements.

- Compare `Map` vs Object for key types, `size`, and iteration.

## Memory Management & Garbage Collection

- Explain the allocation → use → release lifecycle.

- Explain stack vs heap (as a mental model).

- Explain reachability and why `null`-ing one reference may not free an object.

- List common memory leak sources (event listeners, timers, globals, closures, detached DOM).

- Explain mark-and-sweep garbage collection.

- Explain that circular references can be collected if unreachable.

- Explain why GC timing is non-deterministic.

- Explain how `WeakMap` avoids extending object lifetimes.

- List practical habits to avoid leaks.

## Key Differences (Interview Comparisons)

- Lexical Environment vs Execution Context.

- Call Stack vs Event Loop.

- Callback vs Promise vs Async/Await.

- `map()` vs `forEach()`.

- `find()` vs `filter()`.

- `slice()` vs `splice()`.

- `null` vs `undefined` in defaults (`||` vs `??`).

- Shallow Copy vs Deep Copy.

- `==` vs `===`.

- `Map` vs Object.

- `let` vs `const` vs `var`.

- `undefined` vs `null`.

- Primitive vs Reference types.

- Function declaration vs Function expression vs Arrow function.

- `for...of` vs `for...in`.

- `Promise.all` vs `allSettled` vs `race` vs `any`.

- ESM vs CommonJS.

- `call()` vs `apply()` vs `bind()`.

- Normal function `this` vs arrow function `this`.

- Prototype vs Class.

## Output Prediction Practice

- `typeof null`, `typeof []`, `Array.isArray([])`.

- `"5" + 2`, `"5" - 2`, `0 == false`, `0 === false`.

- `Boolean("false")`, `Boolean([])`, `Boolean({})`.

- Object reference mutation (`const a = {count:1}; const b = a; b.count = 2`).

- `a++` / `++a` sequences.

- `0 || "Guest"`, `0 ?? 10`.

- Ternary with `role === "admin"`.

- Loop with `continue`.

- Arrow function implicit return.

- Closure counter double-call.

- Event loop: sync + `setTimeout` + Promise ordering (`A D C B`).

- `Promise.all` with mixed resolve/reject.

- `fetch` 404 not rejecting (conceptual).

- `this` in method vs arrow method.

- Prototype chain lookup (`user.toString()`).

## Practical / Applied Scenarios

- Trace a cart total calculation with `for...of` and `reduce`.

- Filter in-stock products and map to UI-friendly names.

- Find a product by ID vs filter all matching.

- Sort prices numerically without mutating the original.

- Build a settings list with `Object.entries().map()`.

- Create a public user object excluding `password` with rest.

- Load dashboard data concurrently with `Promise.all`.

- Handle API errors with `try/catch/finally` and `response.ok`.

- Update React state immutably with spread.

- Create a private counter with a closure.

- Attach metadata to an object with `WeakMap`.

- Deduplicate tags with `Set`.

- Use `Map` for dynamic key-value data.

- Implement a class hierarchy with `extends`/`super`.

- Explain `this` binding in a `setTimeout` callback with arrow vs normal function.

- Demonstrate shallow copy pitfall with nested `address`.

- Demonstrate deep copy with `structuredClone`.

## Final Conceptual Checks

- Explain why `"false"` is truthy and how it causes bugs with API data.

- Explain why `[]` is truthy and how to check emptiness correctly.

- Explain why `typeof null` is `"object"` (historical quirk).

- Explain why `const` doesn't make objects immutable.

- Explain why `await` doesn't block the main thread.

- Explain why `setTimeout(fn, 0)` isn't immediate.

- Explain why microtasks can starve macrotasks.

- Explain why un-awaited Promises escape `try/catch`.

- Explain why `sort()` mutates and `slice()` doesn't.

- Explain why classes are "syntactic sugar" over prototypes.

- Explain why arrow functions can't be used as constructors.

- Explain why `bind()` returns a new function while `call()`/`apply()` invoke immediately.

- Explain why weak collections are non-iterable and have no `size`.

- Explain why circular references don't inherently leak memory.
