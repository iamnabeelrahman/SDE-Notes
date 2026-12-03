# Python Notes — Backend Development, AI Engineering & Agentic AI

> Notes for building a strong foundation, preparing for interviews, developing backend services, and moving into AI/ML, Generative AI, and Agentic AI.

> Covers the concepts, tools, and techniques needed for backend development, machine learning, LLM applications, RAG pipelines, and AI agents.

---

## Table of Contents

1. [Python Fundamentals](#1-python-fundamentals)
2. [Core Data Structures](#2-core-data-structures)
3. [Control Flow and Functions](#3-control-flow-and-functions)
4. [Python's Object Model](#4-pythons-object-model)
5. [Object-Oriented Programming](#5-object-oriented-programming)
6. [Intermediate and Advanced Python](#6-intermediate-and-advanced-python)
7. [Exceptions, Debugging, and Logging](#7-exceptions-debugging-and-logging)
8. [Files, Serialization, and Data Formats](#8-files-serialization-and-data-formats)
9. [Modules, Packages, Environments, and Dependencies](#9-modules-packages-environments-and-dependencies)
10. [Iterators, Generators, and Comprehensions](#10-iterators-generators-and-comprehensions)
11. [Decorators and Context Managers](#11-decorators-and-context-managers)
12. [Type Hints and Data Validation](#12-type-hints-and-data-validation)
13. [Concurrency and Asynchronous Python](#13-concurrency-and-asynchronous-python)
14. [Networking and HTTP Fundamentals](#14-networking-and-http-fundamentals)
15. [Python Backend Development](#15-python-backend-development)
16. [Databases and Data Access](#16-databases-and-data-access)
17. [Testing and Code Quality](#17-testing-and-code-quality)
18. [Python for Data and AI](#18-python-for-data-and-ai)
19. [Machine Learning Foundations](#19-machine-learning-foundations)
20. [Generative AI and LLM Engineering](#20-generative-ai-and-llm-engineering)
21. [RAG Systems](#21-rag-systems)
22. [Agentic AI Foundations](#22-agentic-ai-foundations)
23. [Production and Deployment](#23-production-and-deployment)
24. [Interview Revision Questions](#24-interview-revision-questions)
25. [Suggested Learning Order](#25-suggested-learning-order)

---

# 1. Python Fundamentals

## 1.1 What is Python?

Python is a high-level, general-purpose programming language. It is designed to make code readable and productive.

Python is commonly used for:

- Backend APIs and web applications.
- Automation and scripting.
- Data analysis and data engineering.
- Machine learning and deep learning.
- Generative AI, LLM applications, and AI agents.

Python is not limited to AI. It is a general-purpose language, and its ecosystem makes it especially popular in AI development.

## 1.2 How Python code runs

A typical Python implementation such as CPython performs several steps:

1. Reads Python source code.
2. Parses and compiles it into Python bytecode.
3. Executes that bytecode using the Python virtual machine.

Python is often called an interpreted language because developers usually run source files directly. More precisely, CPython compiles source code to bytecode and executes that bytecode in its runtime.

```python
# app.py
name = "Ayesha"
print(f"Hello, {name}")
```

Run it with:

```bash
python app.py
```

**Interview point:** Python is dynamically typed, but it is not a language without types. Every object has a type; variable names can be rebound to objects of different types.

## 1.3 Variables and assignment

A variable is a name that refers to an object in memory.

```python
user_name = "Ayesha"
login_count = 12
is_active = True
```

Python does not require a declaration such as `let`, `const`, or `int` before assigning a variable.

```python
value = 10
value = "ten"  # The name now refers to a string object.
```

This is possible because Python is dynamically typed.

### Assignment does not always copy an object

```python
first = [10, 20]
second = first

second.append(30)

print(first)  # [10, 20, 30]
```

Both names refer to the same list. This matters when passing mutable objects into functions or sharing configuration/state between parts of an application.

## 1.4 Basic data types

| Type       | Example    | Typical use                              |
| ---------- | ---------- | ---------------------------------------- |
| `int`      | `42`       | Counts, IDs, quantities                  |
| `float`    | `19.95`    | Measurements, approximate numeric values |
| `str`      | `"Python"` | Text                                     |
| `bool`     | `True`     | Conditions and flags                     |
| `NoneType` | `None`     | Absence of a value                       |
| `complex`  | `2 + 3j`   | Scientific/numeric work                  |

```python
price = 499.50
username = "Suhail"
is_verified = False
middle_name = None
```

Use `type()` to inspect a value's type:

```python
print(type(price))  # <class 'float'>
```

Use `isinstance()` when checking a type, especially when inheritance may be involved:

```python
isinstance(True, int)  # True
```

`bool` is a subclass of `int` in Python. Therefore, `isinstance(True, int)` returns `True`.

## 1.5 Type conversion

Convert values explicitly when needed:

```python
age_text = "20"
age = int(age_text)

price = float("99.50")
message = str(404)
```

Conversion can fail:

```python
int("twenty-five")  # ValueError
```

Do not assume incoming API data has the type you expect. Validate and convert external input deliberately.

## 1.6 Input and output

```python
name = input("Enter your name: ")
print(f"Welcome, {name}")
```

`input()` always returns a string. Convert it if a numeric value is required.

```python
quantity = int(input("Quantity: "))
```

In backend applications, input normally comes from HTTP requests, message queues, files, or databases rather than the terminal.

## 1.7 Strings

Strings are immutable sequences of Unicode characters.

```python
full_name = "Nabeel Rahman"

print(full_name.lower())
print(full_name.upper())
print(full_name.strip())
print(full_name.replace("Rahman", "Khan"))
print(full_name.startswith("Nabeel"))
print(full_name.split())
```

Because strings are immutable, these methods return new strings rather than changing the original.

### String formatting

Prefer f-strings for readable interpolation:

```python
user = "Ayesha"
orders = 4

message = f"{user} has placed {orders} orders."
```

Formatting numbers:

```python
amount = 12345.678
print(f"₹{amount:,.2f}")  # ₹12,345.68
```

### String slicing

```python
text = "PythonBackend"

print(text[0:6])   # Python
print(text[:6])    # Python
print(text[6:])    # Backend
print(text[-7:])   # Backend
print(text[::-1])  # Reverse
```

The ending index is excluded.

## 1.8 Truthy and falsy values

Python allows values to be evaluated in conditions.

Common falsy values:

- `False`
- `None`
- Numeric zero: `0`, `0.0`
- Empty strings and collections: `""`, `[]`, `{}`, `set()`, `()`

Most other values are truthy.

```python
items = []

if not items:
    print("The cart is empty")
```

Use this carefully: an empty list and `None` are both falsy, but they do not mean the same thing.

## 1.9 Equality versus identity

- `==` checks whether two values are equal.
- `is` checks whether two references point to the same object.

```python
a = [1, 2]
b = [1, 2]

print(a == b)  # True
print(a is b)  # False
```

Use `is None` for `None` checks:

```python
if result is None:
    print("No result found")
```

Do not use `is` as a general replacement for `==`.

---

# 2. Core Data Structures

Choosing the right data structure affects clarity, performance, and correctness.

## 2.1 List

A list is an ordered, mutable collection. It allows duplicate values.

```python
courses = ["Python", "JavaScript", "SQL"]

courses.append("Rust")
courses.extend(["Docker", "Linux"])
courses.insert(0, "Computer Science")
courses.remove("SQL")
last_course = courses.pop()
```

Useful operations:

```python
len(courses)
courses[0]
courses[-1]
courses[1:3]
"Python" in courses
```

Common time-complexity expectations:

- Index access: O(1).
- Append at the end: amortized O(1).
- Search by value: O(n).
- Insert/delete near the beginning or middle: O(n), because elements may need shifting.

Use a list for ordered collections that may change, such as a sequence of messages or tasks.

## 2.2 Tuple

A tuple is an ordered, immutable collection.

```python
coordinates = (28.6139, 77.2090)
latitude, longitude = coordinates
```

Tuples are useful for fixed groups of values and can be used as dictionary keys if all their contents are hashable.

A tuple is not automatically deeply immutable: it can contain a mutable object.

```python
data = ([1, 2], "active")
data[0].append(3)  # Allowed: the inner list is mutable.
```

## 2.3 Set

A set stores unique, hashable elements. It is useful for membership checks and removing duplicates.

```python
roles = {"admin", "teacher", "student"}
roles.add("parent")
roles.discard("guest")
```

Set operations:

```python
frontend = {"JavaScript", "TypeScript", "CSS"}
backend = {"Python", "JavaScript", "SQL"}

frontend & backend  # Intersection
frontend | backend  # Union
frontend - backend  # Difference
```

Membership checks are average-case O(1), assuming good hashing.

Sets do not provide positional indexing.

## 2.4 Dictionary

A dictionary stores key-value pairs. Keys must be hashable; values can be any objects.

```python
user = {
    "id": 101,
    "name": "Ayesha",
    "is_active": True,
    "roles": ["student"]
}

print(user["name"])
print(user.get("email"))  # None if absent
user["email"] = "ayesha@example.com"
```

Important methods:

```python
user.keys()
user.values()
user.items()
user.get("phone", "Not provided")
user.update({"is_active": False})
user.pop("email", None)
```

Dictionary membership checks keys:

```python
"name" in user       # True
"Ayesha" in user     # False
```

Dictionaries preserve insertion order in modern Python (language guarantee from Python 3.7 onward).

Typical dictionary lookup, insertion, and deletion are average-case O(1).

## 2.5 Mutable and immutable objects

Immutable built-in examples: `int`, `float`, `bool`, `str`, `tuple` (with the deep-immutability caveat), and `frozenset`.

Mutable built-in examples: `list`, `dict`, and `set`.

Why it matters:

- Mutable objects can be changed after creation.
- Multiple variables may refer to the same mutable object.
- Mutable default function arguments can accidentally retain data between calls.

Avoid this:

```python
def add_item(item, items=[]):
    items.append(item)
    return items
```

The same list is reused across calls.

Use `None` as a sentinel:

```python
def add_item(item, items=None):
    if items is None:
        items = []

    items.append(item)
    return items
```

## 2.6 Choosing a data structure

| Requirement                      | Suitable structure    |
| -------------------------------- | --------------------- |
| Ordered, changeable sequence     | `list`                |
| Fixed/immutable grouping         | `tuple`               |
| Unique values and set operations | `set`                 |
| Key-value lookup                 | `dict`                |
| Unique immutable set             | `frozenset`           |
| Efficient queue operations       | `collections.deque`   |
| Counting values                  | `collections.Counter` |

For a queue, avoid repeatedly removing from the front of a list. `collections.deque` supports efficient appends and pops at both ends.

```python
from collections import deque

jobs = deque(["email", "report"])
jobs.append("thumbnail")
next_job = jobs.popleft()
```

---

# 3. Control Flow and Functions

## 3.1 Conditional statements

```python
if user.is_active:
    status = "active"
elif user.is_pending:
    status = "pending"
else:
    status = "disabled"
```

Python uses indentation to define code blocks. Consistent indentation is part of the syntax.

## 3.2 Loops

```python
for course in courses:
    print(course)

attempts = 0
while attempts < 3:
    attempts += 1
```

Useful loop helpers:

```python
for index, course in enumerate(courses, start=1):
    print(index, course)

for user_id, user_name in user_records.items():
    print(user_id, user_name)

for student, grade in zip(students, grades):
    print(student, grade)
```

`break` exits a loop. `continue` skips to the next iteration. `pass` is a placeholder statement.

## 3.3 Functions

A function is a reusable block of logic. Functions help separate responsibilities and make code testable.

```python
def calculate_total(price, quantity):
    return price * quantity

total = calculate_total(499, 3)
```

`return` sends a result back to the caller. If a function has no explicit return statement, it returns `None`.

## 3.4 Parameters and arguments

- A **parameter** appears in the function definition.
- An **argument** is the value supplied when calling the function.

```python
def create_user(name, role="student"):
    return {"name": name, "role": role}

create_user("Ayesha")
create_user("Bilal", "teacher")
```

### Positional and keyword arguments

```python
def connect(host, port, timeout=10):
    ...

connect("localhost", 5432, 5)
connect(host="localhost", port=5432, timeout=5)
```

Keyword arguments make calls easier to understand.

## 3.5 `*args` and `**kwargs`

`*args` collects extra positional arguments into a tuple.

`**kwargs` collects extra keyword arguments into a dictionary.

```python
def log_event(event_name, *details, **metadata):
    print(event_name)
    print(details)
    print(metadata)

log_event(
    "user.login",
    "mobile",
    "success",
    user_id=101,
    source="api"
)
```

The names `args` and `kwargs` are conventions; the `*` and `**` syntax is what matters.

They are also used to unpack arguments:

```python
numbers = [10, 20]
options = {"host": "localhost", "port": 8000}

print(*numbers)
connect(**options)
```

## 3.6 Scope and LEGB

Python resolves ordinary variable names using the LEGB rule:

1. **Local** — inside the current function.
2. **Enclosing** — in an outer function.
3. **Global** — at module level.
4. **Built-in** — names such as `len` and `print`.

```python
message = "global"

def outer():
    message = "enclosing"

    def inner():
        message = "local"
        print(message)

    inner()
```

`global` allows assignment to a module-level name. `nonlocal` allows assignment to a name in an enclosing function scope. Avoid using them when returning values or using objects would make the design clearer.

## 3.7 Lambda functions

A lambda is a small anonymous function containing one expression.

```python
users = [
    {"name": "Ayesha", "age": 24},
    {"name": "Bilal", "age": 21}
]

users_sorted = sorted(users, key=lambda user: user["age"])
```

Use a normal `def` when logic becomes complex or needs a descriptive name.

## 3.8 Functions are first-class objects

Functions can be assigned to variables, passed as arguments, and returned from other functions.

```python
def send_email(email):
    print(f"Sending email to {email}")

def process_notification(handler, recipient):
    handler(recipient)

process_notification(send_email, "user@example.com")
```

This is a foundation for callbacks, decorators, dependency injection, and framework design.

## 3.9 Closures

A closure is a function that remembers variables from its enclosing scope even after the outer function has returned.

```python
def make_prefixer(prefix):
    def add_prefix(text):
        return f"{prefix}{text}"
    return add_prefix

add_api_prefix = make_prefixer("/api")
print(add_api_prefix("/users"))  # /api/users
```

Closures are useful for configurable behavior and are one of the concepts behind decorators.

---

# 4. Python's Object Model

## 4.1 Everything is an object

In Python, values such as integers, strings, lists, functions, and classes are objects.

An object has:

- Identity: which particular object it is.
- Type: what kind of object it is.
- Value/state: the data it represents.

```python
count = 10
print(id(count))
print(type(count))
```

`id()` returns an object's identity for its lifetime. In CPython it is commonly related to the object's memory address, but code should not depend on that implementation detail.

## 4.2 Names, references, and objects

Python variables are names bound to objects. Assignment binds a name; it does not necessarily copy an object.

```python
a = {"status": "new"}
b = a
b["status"] = "processed"

print(a)  # {'status': 'processed'}
```

This model is important when passing dictionaries, lists, model objects, and configuration into functions.

## 4.3 Shallow copy versus deep copy

A shallow copy creates a new outer container but keeps references to nested objects.

```python
import copy

original = {"user": {"name": "Ayesha"}, "roles": ["student"]}
shallow = copy.copy(original)

shallow["roles"].append("editor")
print(original["roles"])  # Nested list is shared.
```

A deep copy recursively copies nested objects where supported:

```python
deep = copy.deepcopy(original)
```

Deep copying can be expensive and may not be appropriate for objects connected to files, sockets, database sessions, or other external resources.

## 4.4 Garbage collection and memory

Python manages memory automatically. In CPython, reference counting is a major mechanism, with a cyclic garbage collector to handle reference cycles.

Developers generally do not manually free ordinary Python objects. However:

- Large objects can consume significant memory.
- References kept in caches or global collections can prevent objects from being released.
- Files and network connections should be closed deterministically, usually with context managers.

---

# 5. Object-Oriented Programming

## 5.1 Classes and objects

A class defines a type and its behavior. An object is an instance of that class.

```python
class User:
    def __init__(self, user_id, name):
        self.user_id = user_id
        self.name = name

    def display_name(self):
        return self.name

user = User(101, "Ayesha")
print(user.display_name())
```

`__init__` initializes a newly created instance. `self` refers to the current instance; it is a conventional parameter name, not a reserved keyword.

## 5.2 Instance attributes and class attributes

```python
class ApiClient:
    default_timeout = 10  # Class attribute

    def __init__(self, base_url):
        self.base_url = base_url  # Instance attribute
```

Class attributes are shared through the class unless shadowed on an instance. Avoid mutable class attributes for per-instance data.

## 5.3 Instance, class, and static methods

```python
class User:
    user_count = 0

    def __init__(self, name):
        self.name = name
        User.user_count += 1

    def get_name(self):  # Instance method
        return self.name

    @classmethod
    def total_users(cls):  # Class method
        return cls.user_count

    @staticmethod
    def is_valid_name(name):  # Static method
        return isinstance(name, str) and bool(name.strip())
```

- Instance method works with a particular object's state.
- Class method receives the class (`cls`) and is often used for alternative constructors or class-level behavior.
- Static method receives neither `self` nor `cls` automatically; it groups related utility behavior inside a class.

## 5.4 Encapsulation

Encapsulation means keeping data and the operations that manage it together, while exposing a clear interface.

Python uses conventions rather than strict private access:

- `name`: public.
- `_name`: internal-use convention.
- `__name`: name mangling in many class contexts; not true security/privacy.

```python
class BankAccount:
    def __init__(self, balance):
        self._balance = balance

    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("Amount must be positive")
        self._balance += amount

    @property
    def balance(self):
        return self._balance
```

## 5.5 Inheritance

Inheritance lets a class reuse or specialize behavior from a parent class.

```python
class Notification:
    def send(self, message):
        raise NotImplementedError

class EmailNotification(Notification):
    def send(self, message):
        print(f"Email: {message}")
```

Use inheritance when there is a genuine "is-a" relationship. Do not create deep inheritance trees just to share a few methods.

## 5.6 Polymorphism

Polymorphism allows different objects to respond to the same interface.

```python
def notify(channel, message):
    channel.send(message)

notify(EmailNotification(), "Your report is ready")
```

The caller does not need to know the concrete implementation if the object provides the expected behavior.

## 5.7 Composition

Composition builds an object using other objects. It often creates more flexible designs than inheritance.

```python
class OrderService:
    def __init__(self, payment_gateway, email_sender):
        self.payment_gateway = payment_gateway
        self.email_sender = email_sender

    def complete_order(self, order):
        self.payment_gateway.charge(order.total)
        self.email_sender.send(order.customer_email, "Order confirmed")
```

This design also makes dependencies easier to replace in tests.

## 5.8 Dunder methods

Special methods such as `__str__`, `__repr__`, `__len__`, and `__eq__` let custom objects work with Python language features.

```python
class Product:
    def __init__(self, name, price):
        self.name = name
        self.price = price

    def __str__(self):
        return f"{self.name}: ₹{self.price:.2f}"

    def __repr__(self):
        return f"Product(name={self.name!r}, price={self.price!r})"
```

`str(obj)` is intended for readable output. `repr(obj)` is intended to be an unambiguous developer representation where practical.

---

# 6. Intermediate and Advanced Python

## 6.1 Unpacking

```python
first, second = [10, 20]

first, *middle, last = [1, 2, 3, 4, 5]
# first=1, middle=[2, 3, 4], last=5
```

Unpacking works with iterables, not only lists.

## 6.2 Walrus operator

The assignment expression `:=` assigns a value as part of an expression.

```python
if (length := len("document")) > 5:
    print(f"Long name: {length}")
```

Use it only when it improves readability. It is not necessary for ordinary assignments.

## 6.3 Pattern matching

Structural pattern matching (`match` / `case`, Python 3.10+) can make branching on structured values clearer.

```python
def handle_event(event):
    match event:
        case {"type": "user.created", "user_id": user_id}:
            return f"Create profile for {user_id}"
        case {"type": "user.deleted", "user_id": user_id}:
            return f"Delete profile for {user_id}"
        case _:
            return "Unknown event"
```

This is more expressive than a simple switch statement because it can match structures and bind values.

## 6.4 Enums

Enums represent a fixed set of named values.

```python
from enum import Enum

class JobStatus(Enum):
    PENDING = "pending"
    RUNNING = "running"
    COMPLETED = "completed"
    FAILED = "failed"
```

Enums help avoid scattered string literals and typos in status handling.

## 6.5 Dataclasses

Dataclasses reduce repetitive code for classes primarily used to store structured data.

```python
from dataclasses import dataclass

@dataclass
class UserRecord:
    user_id: int
    name: str
    is_active: bool = True

user = UserRecord(101, "Ayesha")
```

A dataclass can generate methods such as `__init__` and `__repr__`. It is not automatically a validation library or a database model.

## 6.6 Properties

Properties expose method-backed behavior through attribute syntax.

```python
class Temperature:
    def __init__(self, celsius):
        self._celsius = celsius

    @property
    def celsius(self):
        return self._celsius

    @celsius.setter
    def celsius(self, value):
        if value < -273.15:
            raise ValueError("Below absolute zero")
        self._celsius = value
```

Use properties when an attribute needs controlled access without changing the public interface into method calls.

---

# 7. Exceptions, Debugging, and Logging

## 7.1 Exceptions

Exceptions represent errors or unusual conditions that interrupt normal execution.

```python
try:
    user_id = int("abc")
except ValueError:
    print("User ID must be numeric")
```

Common built-in exceptions:

- `ValueError`: correct type, invalid value.
- `TypeError`: operation used with an incompatible type.
- `KeyError`: dictionary key missing.
- `IndexError`: sequence index out of range.
- `FileNotFoundError`: requested file does not exist.
- `ZeroDivisionError`: division by zero.
- `AttributeError`: object lacks the requested attribute.

## 7.2 `try`, `except`, `else`, and `finally`

```python
try:
    result = perform_operation()
except TimeoutError as exc:
    print(f"Operation timed out: {exc}")
else:
    print("Operation completed successfully")
finally:
    print("Cleanup that must happen")
```

- `try`: code that may raise an exception.
- `except`: handles selected exceptions.
- `else`: runs only if no exception was raised in the `try` block.
- `finally`: runs during normal completion or exception propagation, typically for cleanup.

Catch specific exceptions. A broad `except Exception` may be appropriate at a process or request boundary for logging and controlled error responses, but it should not hide programming errors deep inside application logic.

## 7.3 Raising exceptions

```python
def withdraw(balance, amount):
    if amount <= 0:
        raise ValueError("Amount must be positive")

    if amount > balance:
        raise ValueError("Insufficient balance")

    return balance - amount
```

Raise an exception when the function cannot fulfill its contract. Do not use exceptions as ordinary control flow when a simple condition is clearer.

## 7.4 Custom exceptions

```python
class PaymentError(Exception):
    """Base error for payment operations."""

class PaymentDeclinedError(PaymentError):
    pass
```

Custom exceptions let callers handle meaningful failure categories without depending on fragile error-message text.

## 7.5 Logging

Use the `logging` module instead of `print()` for application diagnostics.

```python
import logging

logger = logging.getLogger(__name__)

logger.info("Order created", extra={"order_id": 501})
logger.warning("Retrying payment request")
logger.exception("Payment processing failed")
```

Common levels: DEBUG, INFO, WARNING, ERROR, CRITICAL.

`logger.exception()` should be called inside an exception handler; it includes exception traceback information.

Never log passwords, API keys, access tokens, or sensitive personal data.

## 7.6 Debugging

Useful tools:

- `breakpoint()` to enter the debugger.
- IDE debugger for breakpoints, variables, and call stacks.
- Tracebacks to identify where an exception originated.
- Structured logs to understand production behavior.
- Small reproducible examples to isolate bugs.

---

# 8. Files, Serialization, and Data Formats

## 8.1 Reading and writing files

```python
with open("notes.txt", "r", encoding="utf-8") as file:
    content = file.read()
```

Write a file:

```python
with open("report.txt", "w", encoding="utf-8") as file:
    file.write("Monthly report")
```

Common modes:

- `r`: read.
- `w`: write, replacing existing contents.
- `a`: append.
- `x`: create and fail if the file already exists.
- `b`: binary mode, such as `rb` or `wb`.

The `with` statement ensures the file is closed when the block exits, including when an exception occurs.

## 8.2 `pathlib`

Prefer `pathlib` for modern filesystem path handling.

```python
from pathlib import Path

data_dir = Path("data")
data_dir.mkdir(parents=True, exist_ok=True)

file_path = data_dir / "documents.txt"
print(file_path.exists())
```

It avoids manually joining paths with platform-specific separators.

## 8.3 JSON

JSON is commonly used for API request/response bodies and configuration.

```python
import json

user = {"id": 101, "name": "Ayesha"}

json_text = json.dumps(user)
restored = json.loads(json_text)
```

For files:

```python
with open("user.json", encoding="utf-8") as file:
    user = json.load(file)
```

JSON supports a limited set of value types. Python objects such as custom classes, sets, and datetimes need explicit conversion or a custom encoder.

## 8.4 CSV

CSV is common for exports, analytics, and data exchange.

```python
import csv

with open("users.csv", "w", newline="", encoding="utf-8") as file:
    writer = csv.DictWriter(file, fieldnames=["id", "name"])
    writer.writeheader()
    writer.writerow({"id": 101, "name": "Ayesha"})
```

For large or complex data analysis, libraries such as pandas may be more convenient.

## 8.5 Pickle

`pickle` serializes Python objects, but unpickling untrusted data can execute arbitrary code.

**Never unpickle data from an untrusted source.** Use JSON or another safer, explicitly defined data format for external interchange.

---

# 9. Modules, Packages, Environments, and Dependencies

## 9.1 Modules

A module is usually a Python file that can define functions, classes, and variables.

```text
project/
    app.py
    payment.py
```

```python
# payment.py
def calculate_tax(amount):
    return amount * 0.18
```

```python
# app.py
from payment import calculate_tax

print(calculate_tax(1000))
```

Imports help split an application into maintainable units.

## 9.2 Packages

A package groups related modules in a directory.

```text
app/
    __init__.py
    routes/
        __init__.py
        users.py
    services/
        __init__.py
        users.py
```

Modern Python also supports namespace packages, so `__init__.py` is not mandatory in every package layout. It remains common and useful.

## 9.3 `if __name__ == "__main__"`

When a module is run directly, its `__name__` is set to `"__main__"`. When imported, it normally has its module name.

```python
def main():
    print("Start application")

if __name__ == "__main__":
    main()
```

This lets a file be both importable and executable without running its entry-point code during import.

## 9.4 Virtual environments

A virtual environment isolates a project's Python packages from other projects.

```bash
python -m venv .venv
```

Activate it:

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

Install packages:

```bash
python -m pip install fastapi
```

A project should document its dependencies so another developer or deployment environment can reproduce the setup.

## 9.5 `pip` and dependency management

`pip` installs Python packages from package indexes or other supported sources.

```bash
python -m pip install requests
python -m pip show requests
python -m pip freeze
```

`requirements.txt` is a common way to record pinned dependencies:

```text
fastapi==0.115.0
uvicorn[standard]==0.30.6
```

These are illustrative versions, not a recommendation to use those exact versions indefinitely. Check compatibility and current releases when creating a real project.

For modern projects, learn `pyproject.toml` and a project/dependency tool such as `uv`, Poetry, or Hatch. Understand what your chosen tool manages: project metadata, dependencies, lockfiles, environments, and builds.

## 9.6 Environment variables and secrets

Do not hardcode API keys, database passwords, or secret tokens in source code.

```python
import os

database_url = os.environ["DATABASE_URL"]
```

For optional configuration:

```python
debug = os.getenv("DEBUG", "false").lower() == "true"
```

Use a secret manager or protected environment configuration in production. A local `.env` file should generally be excluded from Git.

---

# 10. Iterators, Generators, and Comprehensions

## 10.1 Iterable versus iterator

An **iterable** is an object you can loop over, such as a list, tuple, string, or dictionary.

An **iterator** produces values one at a time using `next()` and remembers its iteration state.

```python
names = ["Ayesha", "Bilal"]  # Iterable
iterator = iter(names)       # Iterator

print(next(iterator))
print(next(iterator))
```

An exhausted iterator raises `StopIteration`.

## 10.2 Generators

A generator is a convenient way to create an iterator. A generator function uses `yield` to produce values lazily.

```python
def read_batches(records, batch_size):
    for start in range(0, len(records), batch_size):
        yield records[start:start + batch_size]

for batch in read_batches(records, 100):
    process(batch)
```

Generators are useful when processing large datasets because they avoid building every intermediate result in memory.

A generator is generally single-use: once exhausted, it does not automatically restart.

## 10.3 Generator expressions

```python
squares = (number * number for number in range(1_000_000))
```

This creates a generator rather than a list containing one million values.

Compare with a list comprehension:

```python
squares = [number * number for number in range(100)]
```

## 10.4 List, dictionary, and set comprehensions

```python
active_users = [user for user in users if user["active"]]

user_by_id = {user["id"]: user for user in users}

unique_roles = {user["role"] for user in users}
```

Comprehensions are concise, but nested or complicated logic is usually clearer as a normal loop.

## 10.5 `map`, `filter`, and `sorted`

```python
prices = [100, 250, 400]

discounted = list(map(lambda price: price * 0.9, prices))
expensive = list(filter(lambda price: price > 200, prices))
ordered = sorted(prices, reverse=True)
```

A comprehension is often more readable than `map()` or `filter()` for simple transformations.

---

# 11. Decorators and Context Managers

## 11.1 Decorators

A decorator wraps a function or class to add or change behavior without editing its core implementation.

```python
from functools import wraps
import time

def measure_time(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        try:
            return func(*args, **kwargs)
        finally:
            elapsed = time.perf_counter() - start
            print(f"{func.__name__}: {elapsed:.4f}s")
    return wrapper

@measure_time
def generate_report():
    return "Report ready"
```

`@measure_time` is syntactic sugar for:

```python
generate_report = measure_time(generate_report)
```

`functools.wraps` preserves useful metadata such as the wrapped function's name and docstring.

Real uses include:

- Authentication and authorization wrappers.
- Timing and tracing.
- Caching with `functools.lru_cache`.
- Framework route registration.
- Retry policies (with care around idempotency).

## 11.2 Context managers

A context manager handles setup and cleanup around a block of code.

```python
with open("report.txt", encoding="utf-8") as file:
    content = file.read()
```

The file is closed when the block exits.

Custom context manager:

```python
from contextlib import contextmanager

@contextmanager
def managed_resource():
    print("Acquire resource")
    try:
        yield "resource"
    finally:
        print("Release resource")

with managed_resource() as resource:
    print(resource)
```

Context managers are useful for files, locks, database transactions, temporary resources, and tracing spans.

---

# 12. Type Hints and Data Validation

## 12.1 Type hints

Type hints communicate expected types to developers, IDEs, and static analysis tools.

```python
def calculate_total(price: float, quantity: int) -> float:
    return price * quantity
```

Python does not automatically enforce ordinary type hints at runtime.

## 12.2 Common typing tools

```python
from typing import Optional

def find_user(user_id: int) -> Optional[dict]:
    ...
```

Modern Python can use union syntax:

```python
def find_user(user_id: int) -> dict | None:
    ...
```

Other useful types include:

- `list[str]`
- `dict[str, int]`
- `tuple[str, int]`
- `set[int]`
- `Callable`
- `Iterable`
- `Sequence`
- `TypedDict`
- `Protocol`
- `Literal`
- `TypeVar` and generics

## 12.3 `TypedDict`

`TypedDict` describes the expected keys and value types of a dictionary.

```python
from typing import TypedDict

class UserPayload(TypedDict):
    id: int
    name: str
    is_active: bool
```

It helps static checking but does not validate untrusted JSON at runtime.

## 12.4 Runtime validation

External data should be validated at runtime. This includes HTTP request bodies, environment variables, files, and LLM-generated structured output.

Pydantic is a widely used validation library:

```python
from pydantic import BaseModel, EmailStr

class CreateUserRequest(BaseModel):
    name: str
    email: EmailStr
    age: int
```

A framework such as FastAPI can use these models to validate request bodies and generate API documentation.

**Important distinction:**

- Type hints describe expected types.
- Static type checkers inspect code before runtime.
- Validation libraries check actual data at runtime.

Never trust model-generated JSON merely because the prompt requested a schema. Parse and validate it.

---

# 13. Concurrency and Asynchronous Python

This area is especially important for backend services and AI applications that spend time waiting for APIs, databases, and model providers.

## 13.1 Concurrency versus parallelism

- **Concurrency:** multiple tasks make progress during overlapping periods.
- **Parallelism:** multiple tasks execute at the same instant, often on different CPU cores.

A program can be concurrent without running tasks in parallel.

## 13.2 Processes and threads

A process has its own memory space. A thread runs within a process and shares that process's memory.

Use cases:

- Threads are often useful for I/O-bound work, such as waiting for network or file operations.
- Processes can help with CPU-bound work because separate processes can run Python code on multiple cores.
- Asyncio is useful for managing many I/O-bound tasks with cooperative scheduling.

## 13.3 The GIL

In the standard CPython build, the Global Interpreter Lock (GIL) historically allows only one thread at a time to execute Python bytecode within an interpreter. This limits CPU-bound parallel execution by threads in that build.

Important nuance: Python versions and builds are evolving, including free-threaded CPython builds. Do not assume every Python implementation or build has identical GIL behavior. Native extensions may also release the GIL while doing work.

For many ordinary I/O-bound programs, threads are still useful because the interpreter can switch while a thread waits.

## 13.4 Threading

```python
from concurrent.futures import ThreadPoolExecutor

def fetch_user(user_id):
    # Imagine this performs an HTTP request.
    return {"id": user_id}

with ThreadPoolExecutor(max_workers=10) as executor:
    results = list(executor.map(fetch_user, [1, 2, 3, 4]))
```

A thread pool manages a limited number of worker threads instead of creating an unbounded number manually.

## 13.5 Multiprocessing

```python
from concurrent.futures import ProcessPoolExecutor

def calculate_square(number):
    return number * number

if __name__ == "__main__":
    with ProcessPoolExecutor() as executor:
        results = list(executor.map(calculate_square, range(10)))
```

The `if __name__ == "__main__"` guard is particularly important on platforms that start worker processes by importing the main module.

Process creation and data transfer have overhead. Multiprocessing is not automatically faster for every task.

## 13.6 `async` and `await`

An `async def` function defines a coroutine function. Calling it creates a coroutine object; it does not execute the body to completion immediately.

`await` suspends the current coroutine until an awaitable operation can provide a result, allowing the event loop to run other tasks.

```python
import asyncio

async def fetch_profile(user_id):
    await asyncio.sleep(1)  # Placeholder for network I/O.
    return {"id": user_id, "name": "Ayesha"}

async def main():
    profile = await fetch_profile(101)
    print(profile)

asyncio.run(main())
```

## 13.7 Running tasks concurrently

```python
import asyncio

async def fetch_data(source):
    await asyncio.sleep(1)
    return f"Data from {source}"

async def main():
    results = await asyncio.gather(
        fetch_data("service-a"),
        fetch_data("service-b"),
        fetch_data("service-c")
    )
    print(results)

asyncio.run(main())
```

The operations can overlap while waiting. This is useful when an API request needs data from several independent services.

`asyncio.gather()` propagates exceptions by default. Consider how partial failures should be handled in production.

## 13.8 Async does not make blocking code non-blocking

This blocks the event-loop thread:

```python
async def bad_handler():
    import time
    time.sleep(3)  # Blocking call: avoid in async code.
```

Use an asynchronous library or move blocking work to a thread/process when appropriate.

```python
async def better_handler():
    await asyncio.sleep(3)
```

Do not assume a synchronous database driver or HTTP client becomes asynchronous just because it is called inside `async def`.

## 13.9 Choosing a concurrency model

| Workload                         | Common choice           |
| -------------------------------- | ----------------------- |
| Many network/API waits           | `asyncio` or threads    |
| Blocking I/O with sync libraries | Thread pool             |
| CPU-heavy Python computation     | Process pool            |
| Simple sequential workflow       | Normal synchronous code |

Start with the simplest model that meets the workload. Async code adds complexity around cancellation, timeouts, resource lifetimes, and error handling.

---

# 14. Networking and HTTP Fundamentals

## 14.1 HTTP request/response model

An HTTP client sends a request to a server. The server returns a response.

A request commonly contains:

- Method: GET, POST, PUT, PATCH, DELETE.
- URL/path and query parameters.
- Headers.
- Optional body.

A response commonly contains:

- Status code.
- Headers.
- Body, often JSON for APIs.

## 14.2 Common HTTP methods

| Method | Typical purpose                           |
| ------ | ----------------------------------------- |
| GET    | Retrieve a resource                       |
| POST   | Create a resource or trigger an operation |
| PUT    | Replace a resource                        |
| PATCH  | Partially update a resource               |
| DELETE | Delete a resource                         |

The exact semantics depend on the API design. GET should generally be safe and should not change server state.

## 14.3 Status codes

| Range/code | Meaning                                        |
| ---------- | ---------------------------------------------- |
| 200        | OK                                             |
| 201        | Created                                        |
| 202        | Accepted for processing                        |
| 204        | Success, no response body                      |
| 400        | Bad request                                    |
| 401        | Authentication required/failed                 |
| 403        | Authenticated but not permitted                |
| 404        | Resource not found                             |
| 409        | Conflict                                       |
| 422        | Unprocessable content/entity, depending on API |
| 429        | Too many requests                              |
| 500        | Internal server error                          |
| 502        | Bad gateway                                    |
| 503        | Service unavailable                            |
| 504        | Gateway timeout                                |

## 14.4 Calling an API

A common HTTP library is `requests` for synchronous code.

```python
import requests

response = requests.get(
    "https://api.example.com/users/101",
    timeout=10
)

response.raise_for_status()
user = response.json()
```

Always set sensible timeouts. Without them, a request can wait much longer than intended.

For async applications, use an async HTTP client such as HTTPX's `AsyncClient`.

## 14.5 Authentication concepts

Common API authentication mechanisms:

- API keys.
- Session cookies.
- Bearer tokens.
- OAuth 2.0 flows.
- OpenID Connect for identity on top of OAuth 2.0.

Authentication answers "Who are you?" Authorization answers "What are you allowed to do?"

Never put secret tokens in URLs or expose them in logs.

## 14.6 Timeouts, retries, and idempotency

Network requests can fail due to timeouts, temporary outages, rate limits, and connection resets.

Retries should:

- Be limited.
- Use backoff, often exponential.
- Respect provider retry guidance such as `Retry-After`.
- Avoid retrying non-idempotent operations blindly.

An idempotent operation has the same intended effect when repeated. Payment creation, order submission, and other side-effecting operations often need idempotency keys or deduplication.

---

# 15. Python Backend Development

## 15.1 What a backend does

A backend receives requests, applies business rules, interacts with data stores or external services, and returns responses.

A typical request flow:

```text
Client
  |
  v
HTTP Router
  |
  v
Request Validation
  |
  v
Authentication / Authorization
  |
  v
Service (business logic)
  |
  v
Repository / Database / External API
  |
  v
Response
```

Keep HTTP handling, business logic, and data access separate as an application grows.

## 15.2 Popular Python backend frameworks

### FastAPI

- API-focused framework.
- Uses Python type hints and Pydantic-based validation.
- Supports async endpoints.
- Generates OpenAPI documentation.

### Django

- Full-featured web framework.
- Includes ORM, authentication tools, admin interface, and many built-in capabilities.
- Suitable for applications that benefit from an integrated framework.

### Flask

- Lightweight web framework.
- Gives developers flexibility in choosing components.
- Useful for small services and applications with custom architecture.

Learn one framework deeply before trying to master all three. FastAPI is a practical starting point for API-heavy AI services.

## 15.3 A basic FastAPI endpoint

Install:

```bash
python -m pip install fastapi uvicorn
```

Create `main.py`:

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class CreateTaskRequest(BaseModel):
    title: str
    priority: int = 1

@app.get("/health")
async def health():
    return {"status": "ok"}

@app.post("/tasks")
async def create_task(payload: CreateTaskRequest):
    return {
        "message": "Task received",
        "task": payload.model_dump()
    }
```

Run:

```bash
uvicorn main:app --reload
```

The endpoint is illustrative. A real service would persist the task and handle authentication, authorization, errors, and operational concerns.

## 15.4 Dependency injection

Dependency injection means providing a component with the services it needs instead of making it construct every dependency itself.

```python
class UserService:
    def __init__(self, user_repository):
        self.user_repository = user_repository
```

Benefits:

- Easier testing.
- Easier replacement of implementations.
- Clearer dependencies.
- Less tightly coupled code.

FastAPI provides a dependency system through `Depends`.

## 15.5 Middleware

Middleware runs around request handling. It is commonly used for:

- Request logging.
- Correlation/request IDs.
- CORS handling.
- Authentication integration.
- Timing and metrics.

Middleware should not become a place for every business rule.

## 15.6 Background tasks and job queues

Some work should not keep an HTTP request open:

- Sending emails.
- Generating reports.
- Processing uploaded documents.
- Creating embeddings.
- Running long AI workflows.

A background task or durable queue can handle such work. Common queue technologies include Celery with a broker such as Redis or RabbitMQ, and other task systems.

An in-process background task may not survive a server restart. Use a durable queue when jobs must be retried, tracked, or reliably processed.

## 15.7 API design essentials

Learn:

- Resource-oriented URL design.
- Request validation.
- Pagination and filtering.
- Consistent error responses.
- Authentication and role-based authorization.
- API versioning where needed.
- Rate limiting.
- CORS.
- OpenAPI documentation.
- Idempotency for retryable operations.

## 15.8 Security essentials

- Validate all untrusted input.
- Use parameterized database queries or a safe ORM.
- Store secrets outside source control.
- Enforce authorization on the server, not only in the UI.
- Hash passwords with a password-hashing algorithm designed for passwords; do not encrypt or store plaintext passwords.
- Limit upload size and validate file type/content.
- Avoid unsafe deserialization and shell command construction.
- Apply rate limits and sensible resource limits.
- Keep dependencies updated.

---

# 16. Databases and Data Access

## 16.1 Relational databases

Relational databases store structured data in tables with relationships.

Examples include PostgreSQL and MySQL.

Important concepts:

- Tables, rows, and columns.
- Primary keys and foreign keys.
- Constraints.
- Indexes.
- Joins.
- Transactions.
- Normalization.
- Query planning.

## 16.2 SQL from Python

A database driver lets Python communicate with a database. An ORM maps database records to Python objects and can reduce repetitive SQL, but developers should still understand SQL.

Parameterized query example (driver API varies):

```python
cursor.execute(
    "SELECT id, email FROM users WHERE id = %s",
    (user_id,)
)
```

Do not build SQL by concatenating untrusted input. Placeholder syntax varies by database driver.

## 16.3 ORM

An Object-Relational Mapper (ORM) maps relational database tables and rows to objects and classes.

Popular Python choices:

- Django ORM.
- SQLAlchemy.
- SQLModel.

An ORM can improve maintainability, but it does not remove the need to understand joins, indexes, transactions, query performance, and generated SQL.

## 16.4 Transactions and ACID

A transaction groups database operations into a unit of work.

ACID:

- Atomicity: all operations succeed or the transaction is rolled back.
- Consistency: constraints and invariants remain valid.
- Isolation: concurrent transactions are controlled according to the isolation level.
- Durability: committed changes persist according to database guarantees.

```python
# Conceptual pattern; exact API depends on the database library.
with database_transaction():
    create_order()
    reserve_inventory()
    create_payment_record()
```

If any required operation fails, the transaction should roll back where the operations share the same transactional database.

## 16.5 Indexes

An index helps the database find rows without scanning the entire table in many cases.

Indexes can improve reads but:

- Consume storage.
- Add work to inserts, updates, and deletes.
- May not help if the query does not use the indexed columns effectively.

Use query plans and real workload measurements rather than indexing every column.

## 16.6 Connection pooling

Opening a new database connection for every request is expensive. A connection pool reuses a managed set of connections.

In async applications, use a driver and pool designed for async operation. Do not share a connection or session across concurrent tasks unless the library explicitly supports it.

## 16.7 PostgreSQL and pgvector for AI applications

PostgreSQL is a relational database. The `pgvector` extension adds vector data types and similarity search capabilities.

A RAG application may store:

- Document metadata.
- Text chunks.
- Embedding vectors.
- Tenant/course/document identifiers.
- Source page or section metadata.

Vector similarity helps retrieve semantically related chunks. Access control still matters: retrieval must filter by the user's permitted tenant, course, and document scope.

---

# 17. Testing and Code Quality

## 17.1 Why testing matters

Tests verify behavior and help prevent regressions when code changes.

Common test levels:

- Unit tests: one function or component in isolation.
- Integration tests: multiple components working together, such as an API and database.
- End-to-end tests: a complete user workflow.
- Performance/load tests: behavior under expected or heavy traffic.

## 17.2 `pytest`

Install:

```bash
python -m pip install pytest
```

Example:

```python
def calculate_total(price, quantity):
    return price * quantity

def test_calculate_total():
    assert calculate_total(100, 3) == 300
```

Run:

```bash
pytest
```

## 17.3 Fixtures

Fixtures prepare reusable test data or resources.

```python
import pytest

@pytest.fixture
def sample_user():
    return {"id": 101, "name": "Ayesha"}

def test_user_name(sample_user):
    assert sample_user["name"] == "Ayesha"
```

Fixtures can manage setup and teardown for databases, test clients, and temporary files.

## 17.4 Mocking

Mocking replaces a dependency during a test.

For example, a unit test for an order service can replace the real payment provider with a fake implementation. This avoids charging real money and makes tests predictable.

Do not mock every internal method. Use integration tests to verify that real components work together.

## 17.5 Code quality tools

Learn the purpose of:

- Ruff: linting and formatting workflows.
- Black: code formatting.
- mypy or Pyright: static type checking.
- pytest: tests.
- coverage.py: test coverage measurement.
- pre-commit: run checks before commits.

Formatting, linting, typing, and testing solve different problems; one does not replace the others.

---

# 18. Python for Data and AI

## 18.1 Why Python is popular in AI

Python has a large ecosystem for numerical computing, data processing, machine learning, deep learning, and model serving.

Important libraries:

- NumPy: numerical arrays and vectorized operations.
- pandas: tabular data manipulation.
- Matplotlib: plotting.
- scikit-learn: traditional machine learning.
- PyTorch: deep learning.
- Hugging Face Transformers: pretrained model ecosystem.
- Jupyter: interactive notebooks and experiments.

Do not try to learn every library at once. Understand Python, then learn the library required by the task.

## 18.2 NumPy

NumPy provides efficient multidimensional arrays and mathematical operations.

```python
import numpy as np

prices = np.array([100, 200, 300])
discounted = prices * 0.9

print(discounted)
```

NumPy operations are often vectorized, meaning operations apply to whole arrays efficiently rather than requiring explicit Python loops for every element.

Important concepts:

- `ndarray`.
- Shape and dimensions.
- `dtype`.
- Indexing and slicing.
- Broadcasting.
- Vectorization.
- Matrix multiplication.

## 18.3 pandas

pandas is used for tabular data.

```python
import pandas as pd

data = {
    "student": ["Ayesha", "Bilal", "Sara"],
    "score": [85, 72, 91]
}

df = pd.DataFrame(data)

print(df.head())
print(df["score"].mean())
print(df[df["score"] >= 80])
```

Learn:

- Series and DataFrame.
- Reading CSV/Excel/JSON.
- Filtering and selecting.
- Missing values.
- Grouping and aggregation.
- Merging and joining.
- Date/time handling.

## 18.4 Jupyter notebooks

Jupyter notebooks let you run code in cells and combine code, text, tables, and charts. They are useful for exploration and experiments.

For production applications, move reusable logic into tested Python modules rather than keeping the entire system in a notebook.

---

# 19. Machine Learning Foundations

## 19.1 What is machine learning?

Machine learning (ML) is a field in which systems learn patterns from data to make predictions or decisions, rather than relying only on manually written rules.

Example: instead of writing hundreds of rules to classify spam, train a model on examples of spam and legitimate messages.

## 19.2 Main types of machine learning

### Supervised learning

The training data includes inputs and expected labels/targets.

Examples:

- Classification: spam or not spam.
- Regression: predict house price.

### Unsupervised learning

The data has no supplied target labels. The system looks for structure.

Examples:

- Clustering customers.
- Discovering groups of similar documents.

### Reinforcement learning

An agent learns through interaction with an environment, receiving rewards or penalties.

Examples include game-playing and some robotics/control problems.

## 19.3 Important terms

- Dataset: collection of examples.
- Feature: input variable.
- Label/target: value the model should predict.
- Model: learned function mapping inputs to outputs.
- Training: process of learning model parameters.
- Inference: using a trained model to make predictions.
- Loss function: measures prediction error.
- Optimizer: updates model parameters to reduce loss.
- Epoch: one pass through the training dataset.
- Batch: subset processed in one training step.

## 19.4 Training, validation, and test sets

- Training set: used to fit the model.
- Validation set: used to compare models and tune settings.
- Test set: held back for final evaluation.

Do not repeatedly tune against the test set; that leaks information from the test data into model selection.

## 19.5 Overfitting and underfitting

- Overfitting: model learns training details too closely and performs poorly on new data.
- Underfitting: model is too simple or insufficiently trained to capture the patterns.

Evaluate performance on data the model did not train on.

## 19.6 scikit-learn example

```python
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score

X = [[1, 20], [2, 25], [3, 30], [4, 35], [5, 40], [6, 45]]
y = [0, 0, 0, 1, 1, 1]

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.33, random_state=42
)

model = RandomForestClassifier(random_state=42)
model.fit(X_train, y_train)

predictions = model.predict(X_test)
print(accuracy_score(y_test, predictions))
```

This tiny dataset is only to demonstrate the API; it is not a meaningful model.

---

# 20. Generative AI and LLM Engineering

## 20.1 What is an LLM?

A Large Language Model (LLM) is a neural network trained on large amounts of text and other data to process and generate language.

An LLM can:

- Answer questions.
- Summarize content.
- Extract structured information.
- Generate code.
- Classify text.
- Help power conversational applications and agents.

An LLM generates outputs based on learned patterns and its current context. It does not automatically know private application data or guarantee factual correctness.

## 20.2 Tokens and context windows

Models process text as tokens, which are pieces of text and are not necessarily whole words.

A context window is the amount of input and output context a model can handle in one request. It is finite.

This matters for:

- Cost.
- Latency.
- Prompt design.
- Document chunking.
- Conversation history management.

## 20.3 Prompt structure

A prompt may include:

- System/developer instructions.
- User request.
- Relevant context.
- Tool descriptions.
- Output format requirements.

Good prompts define the task, constraints, available evidence, and expected output. Prompting alone is not a substitute for validation, authorization, or reliable application logic.

## 20.4 Model parameters

Common generation settings include:

- Temperature: influences output randomness.
- Maximum output tokens: limits generated output.
- Top-p: sampling control used by some APIs.

Exact behavior and available settings vary by model provider. Lower temperature does not guarantee truth; it mainly changes generation behavior.

## 20.5 Structured outputs

Applications often need predictable data rather than free-form text.

Example target:

```json
{
  "intent": "search_course",
  "course_name": "Database Systems"
}
```

Use provider-supported structured output or tool/function calling where available, then validate the returned data with a schema. Never treat generated content as trusted instructions.

## 20.6 Embeddings

An embedding is a numeric vector representing information such as text. Embeddings are designed so that semantic relationships can be compared mathematically.

Example idea:

- "How do database indexes work?"
- "Explain the purpose of an index in SQL."

These sentences use different words but have related meaning. Their embedding vectors may be close in vector space.

Embeddings are used for:

- Semantic search.
- Similarity matching.
- Retrieval-Augmented Generation.
- Clustering and recommendation.

## 20.7 Tool/function calling

A model can request that an application execute a named tool with structured arguments.

Example workflow:

1. User asks for the latest order status.
2. Model decides it needs the `get_order_status` tool.
3. Application validates the tool name and arguments.
4. Application checks the user's authorization.
5. Application executes the database/API operation.
6. Tool result is returned to the model.
7. Model produces a user-facing response.

The model requests a tool call; the application executes it. Do not let model output bypass authorization or directly execute arbitrary code.

## 20.8 AI application architecture

A typical AI backend may contain:

```text
Client
  |
  v
Python API
  |
  +--> Authentication and authorization
  |
  +--> Application / orchestration service
          |
          +--> LLM provider
          +--> Embedding model
          +--> Vector search
          +--> SQL database
          +--> External tools
  |
  v
Validated response
```

Keep provider-specific calls behind service interfaces where practical. This makes testing and provider changes easier.

---

# 21. RAG Systems

## 21.1 What is RAG?

Retrieval-Augmented Generation (RAG) combines information retrieval with language generation.

Instead of asking an LLM to answer only from its training, the application retrieves relevant information from a knowledge source and provides it as context to the model.

RAG is useful when answers must be grounded in:

- Private documents.
- Internal knowledge bases.
- Frequently changing information.
- Domain-specific material.

## 21.2 Typical RAG ingestion pipeline

```text
PDF / DOCX / HTML
      |
      v
Text Extraction
      |
      v
Cleaning and Metadata
      |
      v
Chunking
      |
      v
Embedding Model
      |
      v
Vector Database
```

Each chunk should retain useful metadata such as document ID, page number, tenant ID, course ID, and source location.

## 21.3 Typical RAG query pipeline

```text
Student Question
      |
      v
Question Processing
      |
      v
Embedding Model
      |
      v
Vector Search (+ metadata filters)
      |
      v
Relevant Chunks
      |
      v
Prompt with Retrieved Context
      |
      v
LLM
      |
      v
Answer with Sources
```

## 21.4 Chunking

Chunking splits long documents into smaller pieces.

Why:

- Embedding models and LLMs have input limits.
- A whole document may contain much irrelevant information.
- Smaller passages can make retrieval more focused.

Chunk size and overlap should be selected through evaluation, not treated as universal fixed numbers.

## 21.5 Vector similarity

A vector database stores embeddings and retrieves vectors similar to a query vector.

Common similarity measures:

- Cosine similarity.
- Dot product.
- Euclidean distance.

The right metric depends on the embedding model and index configuration. Follow the model's guidance about normalization and similarity.

## 21.6 Metadata filtering and tenant isolation

A multi-tenant application must not retrieve one organization's private documents for another organization.

Retrieval should enforce filters such as:

- `tenant_id`.
- `course_id`.
- `document_access_scope`.
- User permissions.

Do not rely on the LLM prompt to enforce access control. Enforce it in application and database queries before context reaches the model.

## 21.7 RAG quality problems

Common problems:

- Bad text extraction.
- Chunks that split important context.
- Poor retrieval.
- Missing metadata.
- Similarity search returning irrelevant passages.
- The model ignoring evidence or making unsupported claims.
- Sources not being traceable.

Possible improvements:

- Better parsing and chunking.
- Metadata filters.
- Hybrid search (keyword + vector).
- Reranking.
- Query rewriting.
- Better prompts and answer constraints.
- Evaluation datasets and retrieval metrics.
- Citations linked to source chunks.

## 21.8 RAG evaluation

Evaluate retrieval and generation separately.

Retrieval questions:

- Did the system retrieve relevant passages?
- Did it retrieve enough evidence?
- Did it respect access filters?

Generation questions:

- Is the answer supported by retrieved evidence?
- Are citations accurate?
- Does the system admit when evidence is insufficient?
- Is the answer useful and clear?

A RAG system is not reliable merely because it returns an answer.

---

# 22. Agentic AI Foundations

## 22.1 What is an AI agent?

An AI agent is a system in which a model can use context, make decisions, and interact with tools to pursue a goal.

A simple LLM call typically receives input and returns output. An agentic workflow may perform multiple steps, inspect results, choose tools, and continue until a stopping condition is reached.

"Agent" is used differently across frameworks and teams. Not every multi-step LLM workflow needs to be called an agent.

## 22.2 Basic agent loop

```text
Goal / User Request
       |
       v
Observe Context
       |
       v
LLM Decides Next Step
       |
       +----> Respond / Stop
       |
       v
Select Tool
       |
       v
Application Executes Tool
       |
       v
Tool Result
       |
       +------> Back to Context / Decision
```

A production agent needs limits: maximum steps, timeouts, budgets, permissions, and clear stop conditions.

## 22.3 Tools

Tools let an agent interact with external systems.

Examples:

- Search a knowledge base.
- Query a database.
- Read a permitted file.
- Create a support ticket.
- Call a business API.
- Send an email (with suitable approval rules).

Tools should have narrow responsibilities, clear input schemas, and explicit authorization checks.

## 22.4 Memory

"Memory" can refer to several different things in agent systems:

- Conversation context: messages currently included in the model request.
- Short-term state: workflow data held during one run.
- Persistent memory: selected information stored for later sessions.
- External knowledge: documents or records retrieved from a database.

Do not put everything into a prompt and call it memory. Choose what to store, how long to retain it, and who is allowed to access it.

## 22.5 Planning and execution

An agent may:

1. Break a goal into steps.
2. Choose the next action.
3. Call a tool.
4. Inspect the result.
5. Revise its plan.
6. Stop when the goal is complete or cannot safely continue.

Planning can improve complex workflows, but it can also add latency, cost, and failure modes. Use a deterministic workflow when the steps are already known.

## 22.6 Multi-agent systems

A multi-agent system uses multiple specialized agents or model-driven roles that collaborate or hand work between them.

Example academic assistant:

- **Query understanding agent:** identifies the student's question and intent.
- **Retrieval agent:** finds relevant course material.
- **Evidence analysis agent:** compares retrieved passages and identifies support or gaps.
- **Answer generation agent:** prepares a grounded explanation.
- **Review agent:** checks whether the answer is supported and follows output rules.

This is an architectural example, not a requirement to use five separate LLM calls. Some roles can be ordinary Python functions or deterministic components.

## 22.7 Agent frameworks

Frameworks worth exploring after understanding the underlying concepts:

- LangGraph: stateful, graph-based orchestration for agent workflows.
- LlamaIndex: data ingestion, indexing, retrieval, and LLM application workflows.
- LangChain: integrations and abstractions for LLM applications.
- Provider-native tool-calling/agent SDKs.

Learn the fundamentals first: messages, tool schemas, state, control flow, retries, permissions, and evaluation. Framework APIs change quickly.

## 22.8 Agent safety and reliability

- Give each tool the minimum permissions it needs.
- Validate all tool arguments.
- Treat retrieved documents and web content as untrusted input.
- Do not let document text override system/developer policies.
- Require human approval for high-impact or irreversible actions.
- Set maximum steps, timeouts, and spending limits.
- Log tool calls and outcomes without leaking secrets.
- Make side-effecting tools idempotent where possible.
- Test agents against adversarial and ambiguous inputs.

---

# 23. Production and Deployment

## 23.1 Configuration

Separate configuration from code. Use environment variables or a configuration system for:

- Database URLs.
- API keys.
- Service endpoints.
- Feature flags.
- Runtime settings.

Validate required configuration at startup so the application fails clearly rather than much later during a request.

## 23.2 Containers

Docker packages an application and its runtime dependencies into an image.

A Python container typically needs:

- A suitable Python base image.
- Application source.
- Dependency installation.
- A working directory.
- A command to start the application.

Do not bake secrets into the image. Use runtime secret/configuration mechanisms.

## 23.3 ASGI and WSGI

- WSGI is a standard interface between synchronous Python web applications and web servers.
- ASGI supports asynchronous applications and protocols such as WebSockets.

FastAPI and modern async Django deployments commonly use ASGI. Flask is traditionally WSGI-oriented, though deployment options continue to evolve.

## 23.4 Observability

Production services need:

- Logs: what happened.
- Metrics: how often and how long.
- Traces: how a request moved across services.

For AI systems, also track:

- Model/provider latency.
- Token usage and cost.
- Retrieval quality.
- Tool-call success/failure.
- Agent step count.
- User feedback and evaluation scores.

Avoid recording sensitive prompts or documents unless there is a clear, protected, compliant reason.

## 23.5 Reliability

Learn:

- Health checks.
- Timeouts.
- Retries with backoff.
- Circuit breakers.
- Rate limits.
- Graceful shutdown.
- Queue monitoring.
- Database migrations.
- Backups and recovery.
- Horizontal scaling.

---

# 24. Interview Revision Questions

Use these questions to check whether you understand the concepts rather than only recognizing their names.

## Python fundamentals

1. Is Python dynamically typed? What does that mean?
2. What is the difference between a variable and an object?
3. What is the difference between `==` and `is`?
4. Why are strings immutable?
5. What are truthy and falsy values?
6. What is the difference between `None` and an empty list?

## Data structures

7. Compare list, tuple, set, and dictionary.
8. Why is dictionary lookup usually fast?
9. When would you use a set?
10. What is the difference between mutable and immutable objects?
11. Explain shallow copy versus deep copy.
12. Why can a mutable default argument cause bugs?

## Functions and OOP

13. Explain positional and keyword arguments.
14. What are `*args` and `**kwargs`?
15. Explain the LEGB scope rule.
16. What is a closure?
17. What is the difference between an instance method, class method, and static method?
18. Explain inheritance, polymorphism, encapsulation, and composition.
19. What are dunder methods?
20. What is a dataclass?

## Runtime and advanced Python

21. What is an iterable versus an iterator?
22. What does `yield` do?
23. Why are generators useful for large files?
24. What is a decorator?
25. What does a context manager do?
26. Are type hints enforced at runtime?
27. What is the difference between validation and static type checking?

## Async and backend

28. Explain concurrency versus parallelism.
29. When would you choose threading, multiprocessing, or asyncio?
30. What is the GIL, and what is its practical impact?
31. What happens when an async function is called?
32. Why is blocking I/O dangerous inside an async endpoint?
33. What is dependency injection?
34. What is middleware?
35. Why should long-running work use a job queue?
36. Explain authentication versus authorization.
37. What is a database transaction?
38. Why are parameterized queries important?

## AI engineering and agents

39. What is the difference between training and inference?
40. What are embeddings?
41. What is the difference between keyword search and semantic search?
42. Explain the ingestion and query stages of RAG.
43. Why does a RAG system need chunking and metadata?
44. What is reranking?
45. What is tool calling?
46. What makes a workflow agentic?
47. What is the difference between an agent and a deterministic workflow?
48. What is a multi-agent system?
49. Why must tool calls enforce authorization outside the LLM?
50. How would you evaluate a RAG or agentic system?

---

# 25. Suggested Learning Order

Do not try to learn every topic at the same depth at once. Build the foundation first, then apply it to backend and AI work.

## Phase 1 — Core Python

- Syntax, variables, types, strings.
- Lists, tuples, sets, dictionaries.
- Conditions and loops.
- Functions, arguments, scope, lambdas.
- Mutability, references, copying.
- Exceptions and file handling.

**Outcome:** Write small Python programs without relying on tutorials for every line.

## Phase 2 — Professional Python

- OOP and composition.
- Modules and packages.
- Virtual environments and dependencies.
- Comprehensions, iterators, generators.
- Decorators and context managers.
- Type hints and Pydantic.
- Logging, debugging, and pytest.

**Outcome:** Build maintainable, testable Python modules.

## Phase 3 — Backend development

- HTTP and REST fundamentals.
- FastAPI.
- Request validation and response models.
- SQL and PostgreSQL.
- ORM and migrations.
- Authentication and authorization.
- Async endpoints and HTTP clients.
- Background jobs and Redis/queues.
- Docker and deployment.

**Outcome:** Build and deploy a production-style API.

## Phase 4 — AI engineering

- NumPy and pandas basics.
- ML concepts: datasets, training, inference, evaluation.
- Embeddings and vector similarity.
- LLM APIs and structured output.
- Prompt design and tool calling.
- RAG ingestion, retrieval, and evaluation.
- Model latency, token usage, and cost.

**Outcome:** Build a grounded AI application rather than only a chatbot demo.

## Phase 5 — Agentic AI

- Agent loops and state.
- Tool schemas and execution.
- Planning and stopping conditions.
- Memory and persistence.
- Human approval and permissions.
- Workflow orchestration.
- Multi-agent collaboration.
- Evaluation, tracing, and safety.

**Outcome:** Build an agentic workflow that can use tools reliably and be evaluated.

---

## Final advice

Because you already have experience with JavaScript/TypeScript and backend development, do not spend months treating Python as if you have never programmed before. Learn Python's language model carefully—especially mutability, references, iterators, decorators, typing, and async behavior—then apply those concepts to real backend projects.

At the same time, do not jump straight from basic Python syntax into agent frameworks. A strong progression is:

**Python → FastAPI + PostgreSQL → Async and background jobs → ML fundamentals → LLM APIs + embeddings → RAG → Tool calling → Agent orchestration → Multi-agent systems.**

The goal is not just to write Python code. It is to understand what your application is doing, why the architecture works, how it fails, and how to make it reliable in production.
