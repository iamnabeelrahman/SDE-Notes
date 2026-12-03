# **TypeScript Notes**

> A practical reference for understanding TypeScript, writing safer JavaScript applications, building scalable backend services, and working with modern frameworks like React, Next.js, and Node.js.
>
> The focus is on understanding how TypeScript works, why particular features exist, and how to apply them in real projects. Examples use practical scenarios involving APIs, databases, application logic, reusable components, and backend architecture.

# **1. TypeScript Fundamentals**

## **1.1 What is TypeScript?**

TypeScript is a programming language built on top of JavaScript that adds a static type system.

JavaScript allows variables to hold values of different types during execution. TypeScript allows developers to define and check the expected types before the code runs.

**Example:**

```
let age: number = 25;

age = 30; // Valid
age = "twenty"; // TypeScript error
```

JavaScript does not normally prevent this assignment through its language type system.

**Why TypeScript exists:**

- Catch type-related mistakes during development.
- Make code easier to understand and maintain.
- Improve autocomplete and editor support.
- Make large applications easier to manage.
- Define clear contracts between different parts of an application.

**Important points:**

- TypeScript is a superset of JavaScript.
- TypeScript code is compiled (transpiled) into JavaScript.
- Browsers and Node.js generally execute the generated JavaScript, not TypeScript directly.
- TypeScript's type checking happens during development and compilation, not automatically at runtime.

## **1.2 TypeScript vs JavaScript**

| JavaScript                              | TypeScript                                      |
| --------------------------------------- | ----------------------------------------------- |
| Dynamically typed                       | Statically type-checked                         |
| Types are determined at runtime         | Types are checked during development            |
| No built-in static type annotations     | Supports type annotations                       |
| Easier to start                         | Better for larger applications                  |
| Type errors may appear during execution | Many type errors can be caught before execution |

**Example:**

JavaScript:

```
function add(a, b) {
    return a + b;
}

add(10, "20"); // Returns "1020"
```

TypeScript:

```
function add(a: number, b: number): number {
    return a + b;
}

add(10, "20"); // TypeScript error
```

## **1.3 Installing and Running TypeScript**

Install TypeScript:

```
npm install -D typescript
```

Initialize TypeScript configuration:

```
npx tsc --init
```

Compile a TypeScript file:

```
npx tsc index.ts
```

Run the generated JavaScript:

```
node index.js
```

Install TypeScript execution support for development:

```
npm install -D tsx
```

Run a TypeScript file:

```
npx tsx index.ts
```

**Important commands:**

| Command            | Purpose                                   |
| ------------------ | ----------------------------------------- |
| `npx tsc --init`   | Create TypeScript configuration           |
| `npx tsc`          | Compile TypeScript files                  |
| `npx tsc --noEmit` | Check types without generating JavaScript |
| `npx tsc --watch`  | Recompile when files change               |
| `npx tsx index.ts` | Execute TypeScript during development     |

# **2. Basic Types**

## **2.1 Type Annotations**

Type annotations explicitly define the type of a variable, function parameter, or return value.

```
let username: string = "Nabeel";
let age: number = 25;
let isActive: boolean = true;
```

Function example:

```
function calculateTotal(price: number, quantity: number): number {
    return price * quantity;
}
```

Here:

- `price: number` defines the parameter type.
- `quantity: number` defines the parameter type.
- `: number` after the parentheses defines the return type.

## **2.2 Primitive Types**

TypeScript supports the following commonly used primitive types:

```
let name: string = "Nabeel";
let age: number = 25;
let isLoggedIn: boolean = true;
let uniqueId: bigint = 123456789n;
let emptyValue: null = null;
let undefinedValue: undefined = undefined;
```

Common types:

| Type        | Description                  |
| ----------- | ---------------------------- |
| `string`    | Text values                  |
| `number`    | Integers and decimal numbers |
| `boolean`   | true or false                |
| `bigint`    | Very large integers          |
| `null`      | Intentionally empty value    |
| `undefined` | Value not assigned           |

## **2.3 Type Inference**

TypeScript can automatically determine a variable's type based on its initial value.

```
let username = "Nabeel";
let age = 25;
let isActive = true;
```

TypeScript understands:

```
username // string
age      // number
isActive // boolean
```

You do not need to explicitly annotate every variable.

**When to use it:**

Use type inference when the type is obvious. Add explicit annotations when they improve readability or define an important contract.

## **2.4 Arrays**

Arrays store multiple values of the same or compatible types.

```
let names: string[] = ["Ali", "Ahmed", "Omar"];

let numbers: number[] = [10, 20, 30];
```

Alternative syntax:

```
let names: Array<string> = ["Ali", "Ahmed"];
```

Array of objects:

```
type Student = {
    id: number;
    name: string;
};

const students: Student[] = [
    { id: 1, name: "Ali" },
    { id: 2, name: "Ahmed" }
];
```

## **2.5 Tuples**

A tuple is an array with a fixed structure and specific types at particular positions.

```
let user: [number, string, boolean] = [
    1,
    "Nabeel",
    true
];
```

Here:

- First position must be a number.
- Second position must be a string.
- Third position must be a boolean.

**Real-world example:**

Representing coordinates:

```
type Coordinates = [number, number];

const location: Coordinates = [28.6139, 77.2090];
```

## **2.6 Enums**

Enums define a collection of named constant values.

```
enum OrderStatus {
    Pending,
    Processing,
    Shipped,
    Delivered
}

const status: OrderStatus = OrderStatus.Shipped;
```

String enums:

```
enum UserRole {
    Admin = "ADMIN",
    Teacher = "TEACHER",
    Student = "STUDENT"
}

const role: UserRole = UserRole.Admin;
```

**Real-world use cases:**

- Order status.
- User roles.
- Payment status.
- Application states.

For many modern applications, string literal unions are also a good alternative to enums.

```
type OrderStatus =
    | "PENDING"
    | "PROCESSING"
    | "SHIPPED"
    | "DELIVERED";
```

## **2.7 Any Type**

`any` disables most TypeScript type checking for a particular value.

```
let data: any = "Hello";

data = 100;
data = true;
data = { name: "Ali" };
```

It allows almost any operation without meaningful type checking.

**Why to avoid it:**

```
let user: any = "Nabeel";

user.toUpperCase();
user.calculateSalary(); // No TypeScript error
```

The second operation can fail at runtime.

Use `any` only when there is a specific reason to bypass type checking.

## **2.8 Unknown Type**

`unknown` can hold any value, but TypeScript requires you to check its type before performing operations.

```
let data: unknown = "Hello";

if (typeof data === "string") {
    console.log(data.toUpperCase());
}
```

**Difference between any and unknown:**

| any                      | unknown                      |
| ------------------------ | ---------------------------- |
| Disables type checking   | Requires type checking       |
| Allows direct operations | Operations require narrowing |
| Less safe                | Safer alternative            |

**Real-world use case:**

Handling data received from an external API or an untrusted source before validating its structure.

## **2.9 Void Type**

`void` represents the absence of a meaningful return value from a function.

```
function logMessage(message: string): void {
    console.log(message);
}
```

The function performs an operation but does not return a useful value.

## **2.10 Never Type**

`never` represents a value that never occurs.

It is commonly used for functions that never finish normally or for exhaustive type checking.

```
function throwError(message: string): never {
    throw new Error(message);
}
```

Another example:

```
function processValue(value: string | number) {
    if (typeof value === "string") {
        console.log(value);
    } else if (typeof value === "number") {
        console.log(value);
    } else {
        const impossible: never = value;
    }
}
```

The final branch should be unreachable because all possible types have already been handled.

# **3. Type Aliases and Interfaces**

## **3.1 Type Aliases**

A type alias creates a reusable name for a type.

```
type User = {
    id: number;
    name: string;
    email: string;
};

const user: User = {
    id: 1,
    name: "Nabeel",
    email: "nabeel@example.com"
};
```

**Why use type aliases?**

Instead of repeating the same object structure across different functions and files, define it once and reuse it.

Type aliases can also represent unions, primitives, tuples, and more complex types.

```
type ID = string | number;

type Status = "active" | "inactive";
```

## **3.2 Interfaces**

An interface defines the expected structure of an object.

```
interface User {
    id: number;
    name: string;
    email: string;
}
```

Using an interface:

```
const user: User = {
    id: 1,
    name: "Nabeel",
    email: "nabeel@example.com"
};
```

Interfaces are especially useful for describing object structures and contracts.

## **3.3 Type vs Interface**

Both can describe object structures, but they have some differences.

| Type                                           | Interface                         |
| ---------------------------------------------- | --------------------------------- |
| Uses `type` keyword                            | Uses `interface` keyword          |
| Supports unions and intersections              | Does not directly define unions   |
| Supports primitive aliases                     | Primarily describes object shapes |
| Can use intersection types                     | Supports extension                |
| Cannot be reopened through declaration merging | Supports declaration merging      |

Example:

```
type ID = string | number;

interface User {
    id: ID;
    name: string;
}
```

Interface extension:

```
interface Person {
    name: string;
}

interface Employee extends Person {
    employeeId: number;
}
```

Type intersection:

```
type Person = {
    name: string;
};

type Employee = Person & {
    employeeId: number;
};
```

**Which one should you use?**

Both are valid. A practical convention is:

- Use `interface` for object contracts and structures that may be extended.
- Use `type` for unions, intersections, utility types, and more complex type expressions.

Consistency within a project matters more than choosing one everywhere.

# **4. Union and Intersection Types**

## **4.1 Union Types**

A union allows a variable to hold one of several specified types.

```
let id: string | number;

id = 101;
id = "USER-101";
```

Real-world example:

An API may return an identifier as either a number or a string.

```
function getUser(id: string | number) {
    console.log(id);
}
```

## **4.2 Literal Types**

Literal types restrict a variable to specific values.

```
type Role = "admin" | "teacher" | "student";

let userRole: Role = "admin";
```

This prevents invalid values:

```
userRole = "manager"; // Error
```

Real-world example:

```
type PaymentStatus =
    | "pending"
    | "successful"
    | "failed";
```

## **4.3 Intersection Types**

Intersection types combine multiple types into one.

```
type Person = {
    name: string;
};

type Employee = {
    employeeId: number;
};

type EmployeeDetails = Person & Employee;
```

Usage:

```
const employee: EmployeeDetails = {
    name: "Ali",
    employeeId: 101
};
```

The resulting type must satisfy both structures.

## **4.4 Discriminated Unions**

A discriminated union uses a common property to identify which type of object is being handled.

This is useful when different objects have different structures.

```
type Payment =
    | {
        type: "card";
        cardNumber: string;
    }
    | {
        type: "upi";
        upiId: string;
    };
```

Processing:

```
function processPayment(payment: Payment) {
    if (payment.type === "card") {
        console.log(payment.cardNumber);
    } else {
        console.log(payment.upiId);
    }
}
```

TypeScript understands which properties are available based on the `type` property.

**Real-world use cases:**

- Payment methods.
- API response states.
- Authentication providers.
- Different notification types.
- Application state management.

# **5. Functions in TypeScript**

## **5.1 Function Parameter Types**

Define the expected type of every function parameter.

```
function calculateSalary(
    basicSalary: number,
    bonus: number
) {
    return basicSalary + bonus;
}
```

## **5.2 Return Types**

You can explicitly define what a function should return.

```
function calculateTotal(
    price: number,
    quantity: number
): number {
    return price * quantity;
}
```

If the function returns a string but its declared return type is number, TypeScript reports an error.

## **5.3 Optional Parameters**

Use `?` to make a parameter optional.

```
function createUser(
    name: string,
    email?: string
) {
    console.log(name, email);
}

createUser("Ali");
createUser("Ahmed", "ahmed@example.com");
```

Optional parameters must come after required parameters.

## **5.4 Default Parameters**

A default parameter provides a value when the caller does not supply one.

```
function getUsers(limit: number = 10) {
    console.log(limit);
}

getUsers();
getUsers(20);
```

## **5.5 Rest Parameters**

Rest parameters allow a function to accept multiple arguments.

```
function calculateTotal(...prices: number[]): number {
    return prices.reduce((total, price) => total + price, 0);
}

calculateTotal(100, 200, 300);
```

## **5.6 Function Types**

You can define the complete type of a function.

```
type Calculator = (
    a: number,
    b: number
) => number;

const add: Calculator = (a, b) => {
    return a + b;
};
```

Useful when passing functions as arguments or defining callback contracts.

## **5.7 Function Overloading**

Function overloading allows you to define multiple function signatures for different input combinations.

```
function getData(id: number): string;
function getData(name: string): string;

function getData(value: number | string): string {
    return `Data: ${value}`;
}
```

The implementation handles all supported input types.

**Real-world use case:** Designing reusable functions or APIs that accept different types of input while maintaining clear type contracts.

# **6. Type Narrowing and Type Guards**

## **6.1 What is Type Narrowing?**

Type narrowing means reducing a broad type into a more specific type after checking its value.

```
function printValue(value: string | number) {
    if (typeof value === "string") {
        console.log(value.toUpperCase());
    } else {
        console.log(value.toFixed(2));
    }
}
```

Inside the first condition, TypeScript knows that `value` is a string.

Inside the second condition, it knows that `value` is a number.

## **6.2 typeof Type Guard**

Used to check primitive types.

```
function process(value: string | number) {
    if (typeof value === "string") {
        return value.toUpperCase();
    }

    return value.toFixed(2);
}
```

## **6.3 instanceof Type Guard**

Used to check whether an object belongs to a particular class.

```
class Admin {}

class Student {}

function checkUser(user: Admin | Student) {
    if (user instanceof Admin) {
        console.log("Admin user");
    }
}
```

## **6.4 in Operator**

Checks whether an object contains a particular property.

```
type Admin = {
    name: string;
    permissions: string[];
};

type Student = {
    name: string;
    course: string;
};

function getDetails(user: Admin | Student) {
    if ("permissions" in user) {
        console.log(user.permissions);
    } else {
        console.log(user.course);
    }
}
```

## **6.5 Custom Type Guards**

You can create your own type guard using a function that returns a type predicate.

```
type User = {
    id: number;
    name: string;
};

function isUser(value: unknown): value is User {
    return (
        typeof value === "object" &&
        value !== null &&
        "id" in value &&
        typeof value.id === "number" &&
        "name" in value &&
        typeof value.name === "string"
    );
}
```

Usage:

```
const data: unknown = {
    id: 1,
    name: "Ali"
};

if (isUser(data)) {
    console.log(data.name);
}
```

**Why this matters:**

External data should not automatically be trusted. Type guards help validate values before using them.

# **7. Type Assertions and Non-null Assertion**

## **7.1 Type Assertions**

Type assertions tell TypeScript to treat a value as a particular type.

```
const input = document.getElementById("email") as HTMLInputElement;

console.log(input.value);
```

TypeScript may otherwise only know that the returned value is an `HTMLElement` or `null`.

**Important:** Type assertions do not convert values or validate data at runtime.

## **7.2 Non-null Assertion Operator**

The `!` operator tells TypeScript that a value is not `null` or `undefined`.

```
const element = document.getElementById("username")!;

console.log(element.textContent);
```

Use it only when you are certain the value exists.

Otherwise, use a proper null check:

```
const element = document.getElementById("username");

if (element) {
    console.log(element.textContent);
}
```

## **7.3 as const**

`as const` tells TypeScript to preserve literal values and make object properties and array elements readonly.

```
const roles = ["admin", "teacher", "student"] as const;
```

Instead of treating the array as a general string array, TypeScript preserves the exact literal values.

Example:

```
const config = {
    apiUrl: "https://api.example.com",
    environment: "production"
} as const;
```

# **8. Generics**

## **8.1 What are Generics?**

Generics allow you to create reusable functions, classes, and interfaces that work with different data types while maintaining type safety.

Without generics:

```
function getValue(value: any): any {
    return value;
}
```

This loses type information.

With generics:

```
function getValue<T>(value: T): T {
    return value;
}
```

Usage:

```
const name = getValue<string>("Nabeel");
const age = getValue<number>(25);
```

TypeScript can also infer the generic type:

```
const name = getValue("Nabeel");
```

## **8.2 Generic Functions**

```
function getFirstItem<T>(items: T[]): T {
    return items[0];
}

const firstNumber = getFirstItem([10, 20, 30]);

const firstName = getFirstItem(["Ali", "Ahmed"]);
```

The function works with different types without losing type safety.

## **8.3 Generic Interfaces**

```
interface ApiResponse<T> {
    success: boolean;
    data: T;
    message: string;
}
```

Usage:

```
type User = {
    id: number;
    name: string;
};

const response: ApiResponse<User> = {
    success: true,
    data: {
        id: 1,
        name: "Ali"
    },
    message: "User fetched successfully"
};
```

The same interface can represent different API response data.

## **8.4 Generic Constraints**

Constraints restrict the types that can be passed to a generic.

```
function getLength<T extends { length: number }>(value: T): number {
    return value.length;
}
```

Usage:

```
getLength("Hello");
getLength([1, 2, 3]);

getLength(100); // Error
```

A number does not have a `length` property.

## **8.5 Multiple Generic Parameters**

A generic function can accept multiple type parameters.

```
function pair<T, U>(first: T, second: U) {
    return {
        first,
        second
    };
}

const result = pair<string, number>("Age", 25);
```

## **8.6 Generics in Real Applications**

A common example is a reusable API response structure.

```
interface ApiResponse<T> {
    success: boolean;
    data: T;
    error?: string;
}

interface Student {
    id: number;
    name: string;
}

interface Course {
    id: number;
    title: string;
}

const studentResponse: ApiResponse<Student> = {
    success: true,
    data: {
        id: 1,
        name: "Ali"
    }
};

const courseResponse: ApiResponse<Course[]> = {
    success: true,
    data: [
        { id: 1, title: "Database Systems" }
    ]
};
```

The same response structure works for different data models.

# **9. Utility Types**

Utility types are built-in TypeScript types that help transform existing types without rewriting their structures.

## **9.1 Partial**

Makes all properties optional.

```
interface User {
    id: number;
    name: string;
    email: string;
}

type UpdateUser = Partial<User>;
```

Usage:

```
const update: UpdateUser = {
    name: "Ahmed"
};
```

**Real-world use:** Updating only selected fields of an existing database record.

## **9.2 Required**

Makes all properties required.

```
type User = {
    name?: string;
    email?: string;
};

type RequiredUser = Required<User>;
```

## **9.3 Readonly**

Makes all properties readonly.

```
interface User {
    id: number;
    name: string;
}

type ReadonlyUser = Readonly<User>;
```

You cannot reassign its properties through this type.

## **9.4 Pick**

Selects specific properties from an existing type.

```
interface User {
    id: number;
    name: string;
    email: string;
    password: string;
}

type PublicUser = Pick<User, "id" | "name" | "email">;
```

Useful for defining safe response structures that exclude sensitive fields.

## **9.5 Omit**

Removes specific properties from an existing type.

```
type CreateUser = Omit<User, "id">;
```

Useful when the database generates the ID automatically.

## **9.6 Record**

Creates an object type with specified keys and value types.

```
type UserRoles = "admin" | "teacher" | "student";

const permissions: Record<UserRoles, string[]> = {
    admin: ["create", "update", "delete"],
    teacher: ["create", "update"],
    student: ["read"]
};
```

## **9.7 Exclude**

Removes specified members from a union.

```
type Status = "pending" | "success" | "failed";

type ActiveStatus = Exclude<Status, "failed">;
```

## **9.8 Extract**

Extracts matching members from a union.

```
type Status = "pending" | "success" | "failed";

type SuccessfulStatus = Extract<Status, "success" | "failed">;
```

## **9.9 NonNullable**

Removes `null` and `undefined` from a type.

```
type User = string | null | undefined;

type ValidUser = NonNullable<User>;
```

The resulting type is `string`.

## **9.10 ReturnType**

Extracts the return type of a function.

```
function getUser() {
    return {
        id: 1,
        name: "Ali"
    };
}

type User = ReturnType<typeof getUser>;
```

Useful when you want to reuse a function's return type instead of defining the same structure separately.

# **10. Object-Oriented Programming in TypeScript**

TypeScript supports object-oriented programming concepts such as classes, inheritance, abstraction, and encapsulation.

## **10.1 Classes**

A class is a blueprint for creating objects.

```
class User {
    name: string;
    email: string;

    constructor(name: string, email: string) {
        this.name = name;
        this.email = email;
    }

    getDetails() {
        return `${this.name} - ${this.email}`;
    }
}

const user = new User("Ali", "ali@example.com");
```

## **10.2 Access Modifiers**

Access modifiers control where class properties and methods can be accessed.

| Modifier    | Accessibility                                            |
| ----------- | -------------------------------------------------------- |
| `public`    | Accessible from anywhere                                 |
| `private`   | Accessible only inside the declaring class               |
| `protected` | Accessible inside the declaring class and its subclasses |

Example:

```
class User {
    public name: string;
    private password: string;
    protected role: string;

    constructor(name: string, password: string) {
        this.name = name;
        this.password = password;
        this.role = "student";
    }
}
```

## **10.3 Readonly Properties**

A readonly property can be assigned during initialization or in the constructor but cannot be reassigned afterward.

```
class User {
    readonly id: number;

    constructor(id: number) {
        this.id = id;
    }
}
```

## **10.4 Inheritance**

Inheritance allows one class to reuse and extend another class.

```
class User {
    constructor(public name: string) {}

    login() {
        console.log(`${this.name} logged in`);
    }
}

class Admin extends User {
    deleteUser() {
        console.log("User deleted");
    }
}
```

Usage:

```
const admin = new Admin("Nabeel");

admin.login();
admin.deleteUser();
```

## **10.5 Method Overriding**

A child class can provide its own implementation of a parent class method.

```
class User {
    getRole() {
        return "User";
    }
}

class Admin extends User {
    override getRole() {
        return "Admin";
    }
}
```

## **10.6 Abstract Classes**

An abstract class cannot be instantiated directly. It provides a common structure that child classes must implement.

```
abstract class Payment {
    abstract processPayment(amount: number): void;

    generateReceipt() {
        console.log("Receipt generated");
    }
}

class CardPayment extends Payment {
    processPayment(amount: number): void {
        console.log(`Paid ${amount} using card`);
    }
}
```

## **10.7 Interfaces with Classes**

Interfaces define contracts that classes must follow.

```
interface AuthService {
    login(email: string, password: string): boolean;
    logout(): void;
}

class UserAuthService implements AuthService {
    login(email: string, password: string): boolean {
        return true;
    }

    logout(): void {
        console.log("Logged out");
    }
}
```

**Real-world use:** Defining contracts for authentication services, payment providers, database repositories, and notification systems.

# **11. Modules and Imports/Exports**

Modules allow code to be separated into reusable files.

## **11.1 Named Exports**

```
// user.ts

export interface User {
    id: number;
    name: string;
}

export function getUser() {
    return "User fetched";
}
```

Import:

```
import { User, getUser } from "./user";
```

## **11.2 Default Exports**

```
// database.ts

export default function connectDatabase() {
    console.log("Database connected");
}
```

Import:

```
import connectDatabase from "./database";
```

## **11.3 Import Type**

When importing something only for type checking, use `import type`.

```
import type { User } from "./user";
```

This makes the type-only intention explicit and helps avoid unnecessary runtime imports.

## **11.4 Type-Only Exports**

```
export type { User };
```

Useful when creating shared type definitions across a project.

# **12. Asynchronous TypeScript**

TypeScript supports JavaScript's asynchronous programming features.

## **12.1 Promise Types**

A Promise represents a value that may become available in the future.

```
function getUser(): Promise<string> {
    return Promise.resolve("Nabeel");
}
```

Here, the function returns a Promise that resolves to a string.

## **12.2 Async/Await**

```
async function fetchUser(): Promise<User> {
    const response = await fetch("/api/users/1");

    return response.json();
}
```

A more complete example:

```
interface User {
    id: number;
    name: string;
}

async function fetchUser(): Promise<User> {
    const response = await fetch("/api/users/1");

    if (!response.ok) {
        throw new Error("Failed to fetch user");
    }

    return response.json() as Promise<User>;
}
```

**Important:** The assertion does not validate the server's response. For untrusted API data, validate the returned value at runtime.

## **12.3 Promise.all**

Executes multiple asynchronous operations concurrently and waits for all of them to complete.

```
const [users, courses] = await Promise.all([
    fetchUsers(),
    fetchCourses()
]);
```

Useful when multiple independent API requests are required.

## **12.4 Promise.allSettled**

Waits for all promises to settle, whether they succeed or fail.

```
const results = await Promise.allSettled([
    fetchUsers(),
    fetchCourses()
]);
```

Useful when one failed request should not prevent you from receiving the results of other requests.

## **12.5 Error Handling**

```
async function getUser() {
    try {
        const response = await fetch("/api/users");

        if (!response.ok) {
            throw new Error("Request failed");
        }

        return await response.json();
    } catch (error) {
        if (error instanceof Error) {
            console.error(error.message);
        }

        throw error;
    }
}
```

In TypeScript, catch variables are treated as `unknown` under strict settings, so checking the error type is important.

# **13. TypeScript with Node.js and Express**

TypeScript is commonly used in backend applications to define request structures, response structures, services, and database models.

## **13.1 Setting Up Express with TypeScript**

Install dependencies:

```
npm install express
npm install -D typescript @types/node @types/express tsx
```

Basic server:

```
import express from "express";

const app = express();

app.use(express.json());

app.get("/", (req, res) => {
    res.json({
        message: "API is running"
    });
});

app.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

## **13.2 Typing Express Request Parameters**

```
app.get("/users/:id", (req, res) => {
    const userId: string = req.params.id;

    res.json({
        userId
    });
});
```

Route parameters are generally strings, even when they represent numeric IDs.

## **13.3 Typing Request Body**

```
interface CreateUserDTO {
    name: string;
    email: string;
    password: string;
}

app.post("/users", (req, res) => {
    const userData = req.body as CreateUserDTO;

    res.status(201).json({
        message: "User created",
        data: userData
    });
});
```

**Important:** `as CreateUserDTO` only tells TypeScript what type to expect. It does not validate incoming HTTP data. Use runtime validation before trusting the request body.

## **13.4 DTO (Data Transfer Object)**

A DTO defines the structure of data transferred between different parts of an application.

Example:

```
interface CreateStudentDTO {
    name: string;
    email: string;
    courseId: number;
}
```

You can use separate DTOs for:

- Creating records.
- Updating records.
- Returning records.
- Filtering and searching.

**Why DTOs matter:**

Database models and API request structures do not always need to be identical. DTOs help control which data enters and leaves your application.

## **13.5 Typing API Responses**

```
interface ApiResponse<T> {
    success: boolean;
    message: string;
    data: T;
}

interface Student {
    id: number;
    name: string;
}

const response: ApiResponse<Student> = {
    success: true,
    message: "Student fetched",
    data: {
        id: 1,
        name: "Ali"
    }
};
```

# **14. TypeScript with React**

TypeScript improves type safety when working with React components, props, state, events, and hooks.

## **14.1 Typing Component Props**

```
interface UserProps {
    name: string;
    age: number;
}

function UserCard({ name, age }: UserProps) {
    return (
        <div>
            <h2>{name}</h2>
            <p>{age}</p>
        </div>
    );
}
```

## **14.2 Optional Props**

```
interface UserProps {
    name: string;
    email?: string;
}
```

The email property is optional.

## **14.3 useState with TypeScript**

```
import { useState } from "react";

function Counter() {
    const [count, setCount] = useState<number>(0);

    return (
        <button onClick={() => setCount(count + 1)}>
            {count}
        </button>
    );
}
```

For union types:

```
const [status, setStatus] = useState<
    "loading" | "success" | "error"
>("loading");
```

## **14.4 Typing Event Handlers**

Input event:

```
function handleChange(
    event: React.ChangeEvent<HTMLInputElement>
) {
    console.log(event.target.value);
}
```

Button click:

```
function handleClick(
    event: React.MouseEvent<HTMLButtonElement>
) {
    console.log("Button clicked");
}
```

Form submission:

```
function handleSubmit(
    event: React.FormEvent<HTMLFormElement>
) {
    event.preventDefault();
}
```

## **14.5 Typing useRef**

```
const inputRef = useRef<HTMLInputElement>(null);
```

This allows you to access the input element safely.

## **14.6 Typing Children**

```
interface CardProps {
    children: React.ReactNode;
}

function Card({ children }: CardProps) {
    return <div className="card">{children}</div>;
}
```

`React.ReactNode` represents content that React can render, including elements, strings, numbers, and fragments.

## **14.7 Typing API Data in React**

```
interface User {
    id: number;
    name: string;
    email: string;
}

const [users, setUsers] = useState<User[]>([]);
```

When data comes from an API, remember that the state type does not automatically validate the received response.

# **15. Advanced TypeScript Concepts**

## **15.1 keyof Operator**

`keyof` creates a union of the keys of an object type.

```
interface User {
    id: number;
    name: string;
    email: string;
}

type UserKeys = keyof User;
```

Equivalent to:

```
type UserKeys = "id" | "name" | "email";
```

Useful for creating reusable functions that safely access object properties.

```
function getProperty<T, K extends keyof T>(
    object: T,
    key: K
): T[K] {
    return object[key];
}
```

Usage:

```
const user = {
    id: 1,
    name: "Ali"
};

const name = getProperty(user, "name");
```

## **15.2 typeof Operator in Types**

The `typeof` operator can also be used in type positions to derive a type from an existing variable.

```
const user = {
    id: 1,
    name: "Ali"
};

type User = typeof user;
```

Useful when you want to reuse the structure of an existing object.

## **15.3 Indexed Access Types**

Access a particular property's type using its key.

```
interface User {
    id: number;
    name: string;
}

type UserName = User["name"];
```

The resulting type is `string`.

## **15.4 Conditional Types**

Conditional types select a type based on a condition.

```
type IsString<T> = T extends string ? true : false;

type A = IsString<string>; // true
type B = IsString<number>; // false
```

Syntax:

```
T extends U ? X : Y
```

Meaning:

- If `T` satisfies `U`, use `X`.
- Otherwise, use `Y`.

## **15.5 Mapped Types**

Mapped types create new types by iterating over the properties of an existing type.

```
type User = {
    id: number;
    name: string;
    email: string;
};

type OptionalUser = {
    [K in keyof User]?: User[K];
};
```

This creates a type where all properties are optional.

Mapped types are the foundation of many built-in utility types.

## **15.6 Template Literal Types**

Template literal types allow you to construct types using string patterns.

```
type EventName = "click" | "submit";

type HandlerName = `on${Capitalize<EventName>}`;
```

Result:

```
type HandlerName = "onClick" | "onSubmit";
```

Useful for strongly typed event names, keys, and naming conventions.

## **15.7 Declaration Merging**

TypeScript allows multiple declarations with the same interface name to be combined.

```
interface User {
    name: string;
}

interface User {
    email: string;
}
```

The resulting interface contains both properties.

```
const user: User = {
    name: "Ali",
    email: "ali@example.com"
};
```

This is particularly useful when extending third-party library types.

# **16. TypeScript Configuration (tsconfig.json)**

The `tsconfig.json` file controls how TypeScript checks and compiles your project.

Example:

```
{
    "compilerOptions": {
        "target": "ES2022",
        "module": "NodeNext",
        "moduleResolution": "NodeNext",
        "strict": true,
        "esModuleInterop": true,
        "skipLibCheck": true,
        "outDir": "./dist",
        "rootDir": "./src",
        "sourceMap": true
    },
    "include": ["src"],
    "exclude": ["node_modules", "dist"]
}
```

Important options:

| Option             | Purpose                                      |
| ------------------ | -------------------------------------------- |
| `target`           | JavaScript version generated                 |
| `module`           | Module system used                           |
| `moduleResolution` | How modules are resolved                     |
| `strict`           | Enables strict type checking                 |
| `noImplicitAny`    | Reports implicit any types                   |
| `strictNullChecks` | Checks null and undefined                    |
| `esModuleInterop`  | Improves compatibility with CommonJS imports |
| `skipLibCheck`     | Skips checking declaration files             |
| `outDir`           | Output directory for compiled files          |
| `rootDir`          | Root directory of source files               |
| `sourceMap`        | Generates source maps for debugging          |
| `noEmit`           | Prevents JavaScript output                   |

**Important:** `strict: true` enables several strict checking options and is generally recommended for new projects.

# **17. TypeScript Best Practices**

1. Enable strict mode in `tsconfig.json`.
2. Avoid using `any` unless necessary.
3. Prefer `unknown` for untrusted values.
4. Use interfaces and types to define clear data structures.
5. Use generics when building reusable functions and components.
6. Keep API request and response types separate from database models.
7. Avoid unnecessary type assertions.
8. Use type guards to narrow complex types.
9. Use utility types instead of repeatedly writing similar structures.
10. Keep shared types in organized modules.
11. Use descriptive names for types and interfaces.
12. Validate external data at runtime.
13. Use discriminated unions for complex application states.
14. Avoid unnecessary type annotations when inference is sufficient.
15. Keep types aligned with actual application behavior.

# **18. TypeScript Interview Questions**

## **Beginner Level**

1. What is TypeScript?
2. How is TypeScript different from JavaScript?
3. What is static type checking?
4. What is type inference?
5. What are primitive types in TypeScript?
6. What is the difference between `any` and `unknown`?
7. What is the difference between `void` and `never`?
8. What are tuples?
9. What are enums?
10. What is the difference between optional and default parameters?

## **Intermediate Level**

11. What is the difference between type and interface?
12. What are union and intersection types?
13. What are literal types?
14. What are discriminated unions?
15. What is type narrowing?
16. What are type guards?
17. What is the difference between type assertion and type conversion?
18. What are generics?
19. What are generic constraints?
20. What are utility types?
21. What is the difference between `Partial` and `Required`?
22. What is the difference between `Pick` and `Omit`?
23. What is the `keyof` operator?
24. What is the `typeof` operator in type positions?
25. What are mapped types?

## **Advanced Level**

26. What are conditional types?
27. What are template literal types?
28. What is declaration merging?
29. What are indexed access types?
30. What is function overloading?
31. What are abstract classes?
32. What is the difference between an abstract class and an interface?
33. What is the purpose of `as const`?
34. What is the purpose of `import type`?
35. How does TypeScript handle asynchronous functions?
36. How do you type API responses?
37. How do you handle unknown errors?
38. How do you extend third-party library types?
39. What is the purpose of `tsconfig.json`?
40. Why is runtime validation necessary even when using TypeScript?

# **19. Practical TypeScript Exercises**

These exercises will help you apply the concepts rather than just memorize definitions.

### **Beginner**

- Create variables using all primitive types.
- Create arrays of strings, numbers, and objects.
- Create a tuple representing a user's ID, name, and role.
- Create an enum for order statuses.
- Write functions with parameter and return types.
- Practice optional and default parameters.
- Create union and intersection types.
- Create interfaces for Student, Teacher, and Course.

### **Intermediate**

- Create a generic function for fetching data.
- Build a reusable generic API response interface.
- Practice `Partial`, `Pick`, `Omit`, and `Record`.
- Create custom type guards.
- Implement discriminated unions for payment methods.
- Create classes using inheritance and access modifiers.
- Implement interfaces in classes.
- Write asynchronous functions with proper Promise types.
- Type Express request bodies and route parameters.
- Create DTOs for user registration and updates.

### **Advanced**

- Build a generic repository interface.
- Implement a reusable API response system.
- Create a strongly typed event system.
- Practice conditional and mapped types.
- Build a type-safe configuration system.
- Create a reusable typed middleware.
- Implement a role-based permission structure.
- Build a small Express application using strict TypeScript.
- Build a React application with typed props, hooks, and API responses.

# **20. Recommended Learning Order**

For someone already familiar with JavaScript, the most effective approach is to understand TypeScript's type system and gradually apply it to real applications.

| Priority | Topics                                    |
| -------- | ----------------------------------------- |
| 1        | TypeScript fundamentals and configuration |
| 2        | Basic types and type inference            |
| 3        | Arrays, tuples, objects                   |
| 4        | Type aliases and interfaces               |
| 5        | Union and intersection types              |
| 6        | Functions and function types              |
| 7        | Type narrowing and type guards            |
| 8        | Generics                                  |
| 9        | Utility types                             |
| 10       | Classes and OOP                           |
| 11       | Modules and imports                       |
| 12       | Asynchronous TypeScript                   |
| 13       | Advanced types                            |
| 14       | TypeScript with Node.js and Express       |
| 15       | TypeScript with React and Next.js         |
