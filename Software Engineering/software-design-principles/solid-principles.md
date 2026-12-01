# SOLID Principles in Software Engineering
## Complete Notes with Node.js, Express.js & JavaScript Examples

---

## 1. Introduction to SOLID Principles

SOLID is a set of five object-oriented design principles that help developers write maintainable, scalable, reusable, and testable software.

These principles were introduced to improve software architecture and reduce the problems that arise when applications become large and complex.

SOLID is particularly useful when building:
- REST APIs
- Enterprise applications (ERP, CRM, LMS)
- E-commerce platforms
- Multi-tenant SaaS applications
- Microservices
- Large backend systems

### What problem does SOLID solve?

Imagine you are developing an e-commerce backend.

Initially, you have:
- User authentication
- Product management
- Order management
- Payment processing
- Email notifications
- Inventory management

As the application grows, you might put everything inside a few large classes or controllers.

Eventually:
- Changing payment logic affects order logic.
- Adding a new payment provider requires modifying existing code.
- Testing becomes difficult because everything is connected.
- One class has too many responsibilities.
- Developers struggle to understand the codebase.

SOLID helps prevent these problems by encouraging better software design.

### What does SOLID stand for?

| Letter | Principle | Main idea |
|---|---|---|
| S | Single Responsibility Principle | One responsibility per class |
| O | Open/Closed Principle | Extend behavior without modifying existing code |
| L | Liskov Substitution Principle | Subtypes should be replaceable by their parent types |
| I | Interface Segregation Principle | Keep interfaces small and specific |
| D | Dependency Inversion Principle | Depend on abstractions, not concrete implementations |

---

# 2. Single Responsibility Principle (SRP)

### Definition

A class should have only one reason to change.

In simple terms, a class should have one primary responsibility.

This does not mean a class should contain only one method. It means all its methods should belong to the same responsibility.

### Why is SRP important?

Imagine a class responsible for:
- Creating users
- Validating user information
- Saving users to the database
- Sending welcome emails
- Generating user reports

This class has multiple responsibilities.

If the email system changes, you must modify this class.

If the database changes, you must modify this class.

If reporting requirements change, you must modify this class.

This makes the class difficult to maintain.

### Bad example: Violating SRP

```javascript
class UserService {
    constructor(database) {
        this.database = database;
    }

    async createUser(userData) {
        // Validate user
        if (!userData.email) {
            throw new Error("Email is required");
        }

        // Save user
        const user = await this.database.users.create(userData);

        // Send welcome email
        console.log(`Welcome email sent to ${user.email}`);

        // Generate user report
        console.log("User report generated");

        return user;
    }
}
```

**What's wrong here?**

The `UserService` is handling multiple responsibilities:

1. User validation
2. Database operations
3. Email notifications
4. Report generation

Any change in these responsibilities can affect the same class.

### Good example: Following SRP

Separate responsibilities into different classes.

**1. UserValidator.js**

```javascript
class UserValidator {
    validate(userData) {
        if (!userData.email) {
            throw new Error("Email is required");
        }

        if (!userData.name) {
            throw new Error("Name is required");
        }

        return true;
    }
}

module.exports = UserValidator;
```

**2. UserRepository.js**

```javascript
class UserRepository {
    constructor(database) {
        this.database = database;
    }

    async create(userData) {
        return await this.database.users.create(userData);
    }

    async findById(id) {
        return await this.database.users.findByPk(id);
    }
}

module.exports = UserRepository;
```

**3. EmailService.js**

```javascript
class EmailService {
    async sendWelcomeEmail(email) {
        console.log(`Welcome email sent to ${email}`);
    }
}

module.exports = EmailService;
```

**4. UserService.js**

```javascript
class UserService {
    constructor(userRepository, userValidator, emailService) {
        this.userRepository = userRepository;
        this.userValidator = userValidator;
        this.emailService = emailService;
    }

    async createUser(userData) {
        this.userValidator.validate(userData);

        const user = await this.userRepository.create(userData);

        await this.emailService.sendWelcomeEmail(user.email);

        return user;
    }
}

module.exports = UserService;
```

Now each class has a clear responsibility.

### Express.js application structure

A practical backend structure could look like this:

```text
src/
│
├── controllers/
│   └── user.controller.js
│
├── services/
│   ├── user.service.js
│   └── email.service.js
│
├── repositories/
│   └── user.repository.js
│
├── validators/
│   └── user.validator.js
│
├── routes/
│   └── user.routes.js
│
└── app.js
```

### When should you apply SRP?

Apply SRP when:
- A class is handling unrelated operations.
- A controller contains business logic and database queries.
- A service is responsible for multiple unrelated features.
- Changing one feature frequently breaks another feature.
- A class becomes difficult to test.

**Important:** SRP does not mean creating a separate class for every single method. Avoid unnecessary abstraction and excessive file splitting.

### Interview question

**Q: What is the Single Responsibility Principle?**

SRP states that a class should have only one reason to change. It should have one well-defined responsibility. This improves maintainability, readability, and testability by separating unrelated functionality.

---

# 3. Open/Closed Principle (OCP)

### Definition

Software entities should be open for extension but closed for modification.

In simple terms:

You should be able to add new functionality without repeatedly modifying existing, working code.

### Why is OCP important?

Imagine you have an e-commerce application supporting different payment methods:

- Credit card
- PayPal
- UPI
- Stripe

Initially, your application supports credit card payments.

Later, you want to introduce UPI payments.

If you have to keep modifying the same payment-processing function every time you add a new payment method, the code becomes difficult to maintain.

### Bad example: Violating OCP

```javascript
class PaymentService {
    processPayment(paymentType, amount) {
        if (paymentType === "credit_card") {
            console.log(`Processing credit card: ${amount}`);
        } 
        else if (paymentType === "paypal") {
            console.log(`Processing PayPal: ${amount}`);
        } 
        else if (paymentType === "upi") {
            console.log(`Processing UPI: ${amount}`);
        }
    }
}
```

**What's wrong here?**

Every time you introduce a new payment method, you must modify `processPayment()`.

For example, adding Stripe requires another condition.

This violates OCP because existing code must continuously change to support new behavior.

### Good example: Following OCP

Use polymorphism and separate payment strategies.

**1. CreditCardPayment.js**

```javascript
class CreditCardPayment {
    pay(amount) {
        console.log(`Credit card payment: ${amount}`);
    }
}

module.exports = CreditCardPayment;
```

**2. PayPalPayment.js**

```javascript
class PayPalPayment {
    pay(amount) {
        console.log(`PayPal payment: ${amount}`);
    }
}

module.exports = PayPalPayment;
```

**3. UPIPayment.js**

```javascript
class UPIPayment {
    pay(amount) {
        console.log(`UPI payment: ${amount}`);
    }
}

module.exports = UPIPayment;
```

**4. PaymentService.js**

```javascript
class PaymentService {
    constructor(paymentMethod) {
        this.paymentMethod = paymentMethod;
    }

    processPayment(amount) {
        return this.paymentMethod.pay(amount);
    }
}

module.exports = PaymentService;
```

**5. Usage**

```javascript
const PaymentService = require("./PaymentService");
const UPIPayment = require("./UPIPayment");

const paymentService = new PaymentService(
    new UPIPayment()
);

paymentService.processPayment(500);
```

Output:

```text
UPI payment: 500
```

Now suppose you want to introduce Stripe.

Simply create another class:

```javascript
class StripePayment {
    pay(amount) {
        console.log(`Stripe payment: ${amount}`);
    }
}

module.exports = StripePayment;
```

You don't need to modify `PaymentService`.

You can use it directly:

```javascript
const stripePayment = new StripePayment();

const paymentService = new PaymentService(stripePayment);

paymentService.processPayment(1000);
```

### How does this work?

The `PaymentService` doesn't need to know how individual payment methods work.

It only expects an object that provides a `pay()` method.

Each payment provider implements its own payment logic.

This allows new payment methods to be introduced without changing the existing payment service.

### Real-world applications of OCP

OCP is useful when:
- Adding new payment gateways.
- Supporting multiple notification providers.
- Adding new authentication strategies.
- Introducing different tax calculation methods.
- Supporting different file storage providers.

For example, an application could support:

```text
NotificationService
    |
    |---- EmailNotification
    |
    |---- SMSNotification
    |
    |---- WhatsAppNotification
    |
    |---- PushNotification
```

Each notification type can have its own implementation.

### Interview question

**Q: What is the Open/Closed Principle?**

OCP states that software entities should be open for extension but closed for modification. It allows developers to introduce new functionality through new implementations rather than repeatedly changing existing code.

---

# 4. Liskov Substitution Principle (LSP)

### Definition

Objects of a child class should be replaceable with objects of their parent class without breaking the expected behavior of the application.

In simple terms:

If a class inherits from another class, its objects should behave in a way that is consistent with the parent class's expected contract.

### Why is LSP important?

Inheritance allows us to reuse code.

However, not every child class can safely replace its parent class.

A child class should not introduce stronger input requirements or weaker guarantees.

### Bad example: Violating LSP

Consider a basic payment system.

```javascript
class Payment {
    pay(amount) {
        console.log(`Processing payment: ${amount}`);
    }

    refund(amount) {
        console.log(`Refunding payment: ${amount}`);
    }
}
```

Now create two payment types:

```javascript
class CreditCardPayment extends Payment {
    pay(amount) {
        console.log(`Credit card payment: ${amount}`);
    }
}

class CashOnDelivery extends Payment {
    pay(amount) {
        console.log(`Cash on delivery: ${amount}`);
    }

    refund(amount) {
        throw new Error("Refund not supported");
    }
}
```

**What's wrong here?**

The parent class promises that every payment type supports refunds.

However, `CashOnDelivery` cannot fulfill that behavior.

Consider:

```javascript
function processRefund(payment, amount) {
    payment.refund(amount);
}

const payment = new CashOnDelivery();

processRefund(payment, 500);
```

This code throws an error.

The child class cannot safely replace the parent class in every situation.

This violates LSP.

### Good example: Following LSP

Instead of forcing every payment type to support refunds, separate the capabilities.

**1. Payment.js**

```javascript
class Payment {
    pay(amount) {
        throw new Error("pay() must be implemented");
    }
}

module.exports = Payment;
```

**2. RefundablePayment.js**

```javascript
class RefundablePayment extends Payment {
    refund(amount) {
        throw new Error("refund() must be implemented");
    }
}

module.exports = RefundablePayment;
```

**3. CreditCardPayment.js**

```javascript
const RefundablePayment = require("./RefundablePayment");

class CreditCardPayment extends RefundablePayment {
    pay(amount) {
        console.log(`Credit card payment: ${amount}`);
    }

    refund(amount) {
        console.log(`Credit card refund: ${amount}`);
    }
}

module.exports = CreditCardPayment;
```

**4. CashOnDelivery.js**

```javascript
const Payment = require("./Payment");

class CashOnDelivery extends Payment {
    pay(amount) {
        console.log(`Cash payment: ${amount}`);
    }
}

module.exports = CashOnDelivery;
```

Now the application can distinguish between payment methods that support refunds and those that don't.

```javascript
function processPayment(payment, amount) {
    payment.pay(amount);
}

function processRefund(payment, amount) {
    if (typeof payment.refund !== "function") {
        throw new Error("This payment method does not support refunds");
    }

    payment.refund(amount);
}
```

In production code, you would preferably model these capabilities explicitly rather than relying on runtime checks.

### Important rules for LSP

A child class should:

1. Preserve the expected behavior of the parent class.
2. Not introduce stronger input requirements.
3. Not produce weaker guarantees than the parent promises.
4. Preserve the expected output and behavior.
5. Not unexpectedly throw errors for operations that the parent contract guarantees.

### Real-world applications of LSP

Consider a storage system:

```text
Storage
   |
   |---- LocalStorage
   |
   |---- AWSStorage
   |
   |---- CloudinaryStorage
```

If the application expects every storage provider to support uploading files, each implementation should fulfill that contract.

A provider should not silently behave differently or unexpectedly reject valid operations.

### Interview question

**Q: What is the Liskov Substitution Principle?**

LSP states that objects of a child class should be replaceable with objects of their parent class without changing the correctness of the application. Child classes must preserve the expected behavior and contract of their parent classes.

---

# 5. Interface Segregation Principle (ISP)

### Definition

Clients should not be forced to depend on interfaces they do not use.

In simple terms:

Instead of creating one large interface containing many unrelated methods, create smaller and more specific interfaces.

### Why is ISP important?

Imagine you are developing a SaaS platform with different types of users:

- Students
- Teachers
- Administrators

Each role has different capabilities.

For example:

A student can:
- View courses
- Submit assignments

A teacher can:
- Create courses
- Upload lessons
- Evaluate assignments

An administrator can:
- Manage users
- Manage organizations
- View reports

If you create one large interface containing all these methods, every user type will be forced to implement methods it doesn't need.

### Bad example: Violating ISP

JavaScript doesn't have native class-based interfaces like TypeScript, but the same design problem exists.

```javascript
class User {
    viewCourses() {}

    submitAssignment() {}

    createCourse() {}

    uploadLesson() {}

    manageUsers() {}

    generateReports() {}
}
```

Now imagine implementing a student:

```javascript
class Student extends User {
    viewCourses() {
        console.log("Viewing courses");
    }

    submitAssignment() {
        console.log("Submitting assignment");
    }

    createCourse() {
        throw new Error("Students cannot create courses");
    }

    uploadLesson() {
        throw new Error("Students cannot upload lessons");
    }

    manageUsers() {
        throw new Error("Students cannot manage users");
    }

    generateReports() {
        throw new Error("Students cannot generate reports");
    }
}
```

**What's wrong here?**

A student is forced to implement methods that are not part of their responsibility.

This creates unnecessary dependencies and makes the design difficult to maintain.

### Good example: Following ISP

Separate capabilities into smaller contracts.

In JavaScript, we can represent these contracts using separate classes or simply compose objects that expose only the required methods.

**1. CourseViewer.js**

```javascript
class CourseViewer {
    viewCourses() {
        throw new Error("Method must be implemented");
    }
}

module.exports = CourseViewer;
```

**2. AssignmentSubmitter.js**

```javascript
class AssignmentSubmitter {
    submitAssignment() {
        throw new Error("Method must be implemented");
    }
}

module.exports = AssignmentSubmitter;
```

**3. CourseCreator.js**

```javascript
class CourseCreator {
    createCourse() {
        throw new Error("Method must be implemented");
    }
}

module.exports = CourseCreator;
```

**4. Student.js**

```javascript
class Student {
    viewCourses() {
        console.log("Viewing courses");
    }

    submitAssignment() {
        console.log("Submitting assignment");
    }
}

module.exports = Student;
```

**5. Teacher.js**

```javascript
class Teacher {
    createCourse() {
        console.log("Creating course");
    }

    uploadLesson() {
        console.log("Uploading lesson");
    }
}

module.exports = Teacher;
```

Each role exposes only the capabilities it needs.

### TypeScript example

Since TypeScript supports interfaces directly, ISP becomes easier to express.

```typescript
interface CourseViewer {
    viewCourses(): void;
}

interface AssignmentSubmitter {
    submitAssignment(): void;
}

interface CourseCreator {
    createCourse(): void;
}

class Student implements CourseViewer, AssignmentSubmitter {
    viewCourses() {
        console.log("Viewing courses");
    }

    submitAssignment() {
        console.log("Submitting assignment");
    }
}

class Teacher implements CourseViewer, CourseCreator {
    viewCourses() {
        console.log("Viewing courses");
    }

    createCourse() {
        console.log("Creating course");
    }
}
```

Notice that:

- Student implements only student-related capabilities.
- Teacher implements only teacher-related capabilities.
- Neither class is forced to implement unrelated methods.

### Real-world applications of ISP

ISP is useful when:
- Different user roles have different permissions.
- Different payment providers support different operations.
- Different storage providers expose different capabilities.
- You are designing service contracts.
- Large interfaces are becoming difficult to implement.

### Interview question

**Q: What is the Interface Segregation Principle?**

ISP states that clients should not be forced to depend on methods they do not use. Instead of creating large interfaces, developers should create smaller, specific interfaces based on the requirements of different clients.

---

# 6. Dependency Inversion Principle (DIP)

### Definition

High-level modules should not depend directly on low-level modules. Both should depend on abstractions.

Abstractions should not depend on details. Details should depend on abstractions.

In simple terms:

Your business logic should not be tightly coupled to a specific implementation or technology.

### First understand high-level and low-level modules

**High-level module:**

Contains important business logic.

Example:
- OrderService
- UserService
- PaymentService

**Low-level module:**

Handles implementation details.

Example:
- MongoDB database connection
- PostgreSQL database connection
- Nodemailer email provider
- Stripe payment gateway
- AWS S3 storage

### Why is DIP important?

Imagine your application uses Gmail SMTP through Nodemailer to send emails.

Your business service directly creates a Nodemailer instance.

Later, you want to switch to SendGrid.

If your business logic directly depends on Nodemailer, you must modify that business logic.

This creates tight coupling.

### Bad example: Violating DIP

```javascript
const nodemailer = require("nodemailer");

class EmailService {
    constructor() {
        this.transporter = nodemailer.createTransport({
            service: "gmail",
            auth: {
                user: "example@gmail.com",
                pass: "password"
            }
        });
    }

    async sendEmail(to, subject, message) {
        return this.transporter.sendMail({
            to,
            subject,
            text: message
        });
    }
}

class UserService {
    constructor() {
        this.emailService = new EmailService();
    }

    async registerUser(user) {
        console.log("User registered");

        await this.emailService.sendEmail(
            user.email,
            "Welcome",
            "Welcome to our platform"
        );
    }
}
```

**What's wrong here?**

`UserService` directly creates `EmailService`.

It is tightly coupled to that specific implementation.

If you want to replace Nodemailer with another provider, you have to modify the implementation and potentially the business service.

Testing also becomes harder because the service creates its own dependency.

### Good example: Following DIP

The high-level service should receive its dependencies from outside rather than creating them internally.

**1. EmailProvider.js**

This represents the expected email-provider contract.

```javascript
class EmailProvider {
    async sendEmail(to, subject, message) {
        throw new Error("sendEmail() must be implemented");
    }
}

module.exports = EmailProvider;
```

**2. NodemailerProvider.js**

```javascript
const nodemailer = require("nodemailer");

class NodemailerProvider {
    constructor(transporter) {
        this.transporter = transporter;
    }

    async sendEmail(to, subject, message) {
        return this.transporter.sendMail({
            to,
            subject,
            text: message
        });
    }
}

module.exports = NodemailerProvider;
```

**3. SendGridProvider.js**

```javascript
class SendGridProvider {
    constructor(sendgridClient) {
        this.sendgridClient = sendgridClient;
    }

    async sendEmail(to, subject, message) {
        return this.sendgridClient.send({
            to,
            subject,
            text: message
        });
    }
}

module.exports = SendGridProvider;
```

**4. UserService.js**

```javascript
class UserService {
    constructor(emailProvider) {
        this.emailProvider = emailProvider;
    }

    async registerUser(user) {
        console.log("User registered");

        await this.emailProvider.sendEmail(
            user.email,
            "Welcome",
            "Welcome to our platform"
        );
    }
}

module.exports = UserService;
```

Notice something important:

`UserService` does not know whether the application uses Nodemailer or SendGrid.

It only expects an object with a `sendEmail()` method.

**5. Dependency injection**

Now inject the required implementation from outside.

```javascript
const UserService = require("./UserService");
const NodemailerProvider = require("./NodemailerProvider");

const emailProvider = new NodemailerProvider(transporter);

const userService = new UserService(emailProvider);

userService.registerUser({
    email: "user@example.com"
});
```

If you want to switch to SendGrid, provide a different implementation.

```javascript
const emailProvider = new SendGridProvider(sendgridClient);

const userService = new UserService(emailProvider);
```

The `UserService` remains unchanged.

### What is Dependency Injection (DI)?

Dependency Injection is a technique in which a class receives the objects or services it depends on from outside instead of creating them internally.

For example:

Without dependency injection:

```javascript
class OrderService {
    constructor() {
        this.emailService = new EmailService();
    }
}
```

With dependency injection:

```javascript
class OrderService {
    constructor(emailService) {
        this.emailService = emailService;
    }
}
```

The second approach makes the class more flexible and easier to test.

### Dependency Injection in Express.js

Consider an Express application.

**order.service.js**

```javascript
class OrderService {
    constructor(orderRepository, paymentService) {
        this.orderRepository = orderRepository;
        this.paymentService = paymentService;
    }

    async createOrder(orderData) {
        const payment = await this.paymentService.pay(
            orderData.amount
        );

        return this.orderRepository.create({
            ...orderData,
            paymentId: payment.id
        });
    }
}

module.exports = OrderService;
```

**order.controller.js**

```javascript
class OrderController {
    constructor(orderService) {
        this.orderService = orderService;
    }

    createOrder = async (req, res, next) => {
        try {
            const order = await this.orderService.createOrder(req.body);

            res.status(201).json({
                success: true,
                data: order
            });
        } catch (error) {
            next(error);
        }
    };
}

module.exports = OrderController;
```

**app.js or container.js**

```javascript
const OrderService = require("./services/order.service");
const OrderController = require("./controllers/order.controller");

const orderRepository = new OrderRepository();
const paymentService = new PaymentService();

const orderService = new OrderService(
    orderRepository,
    paymentService
);

const orderController = new OrderController(orderService);

app.post(
    "/orders",
    orderController.createOrder
);
```

The application composition layer creates the dependencies and injects them into the required classes.

This is a common approach in production backend applications.

### Real-world applications of DIP

DIP is useful when:
- Switching between database providers.
- Switching payment gateways.
- Replacing email providers.
- Writing unit tests with mock dependencies.
- Separating business logic from infrastructure.
- Building modular applications.

### Interview question

**Q: What is the Dependency Inversion Principle?**

DIP states that high-level modules should not depend directly on low-level modules. Both should depend on abstractions. This reduces tight coupling and makes the application easier to extend, test, and maintain.

---

# 7. Difference Between All Five SOLID Principles

| Principle | Main problem it solves | Main focus |
|---|---|---|
| SRP | One class handles too many responsibilities | Separation of responsibilities |
| OCP | Existing code needs modification for every new feature | Extensibility |
| LSP | Child classes break expected parent behavior | Correct inheritance |
| ISP | Classes depend on methods they don't need | Smaller contracts |
| DIP | Business logic is tightly coupled to implementations | Dependency management |

### Easy way to remember

- **SRP:** One class, one responsibility.
- **OCP:** Add new functionality without repeatedly modifying existing code.
- **LSP:** Child classes should work wherever their parent is expected.
- **ISP:** Don't force classes to implement unnecessary methods.
- **DIP:** Depend on abstractions, not concrete implementations.

---

# 8. How SOLID Principles Work Together

SOLID principles are not independent rules that must always be applied separately.

They complement each other.

Consider an e-commerce application.

You have an `OrderService` responsible for creating orders.

A well-designed implementation might use:

```text
                 OrderController
                       |
                       v
                  OrderService
                       |
             ---------------------
             |                   |
             v                   v
       OrderRepository     PaymentProvider
             |                   |
             v                   v
          Database          Stripe / UPI
```

How SOLID applies:

**SRP:**
- OrderController handles HTTP requests.
- OrderService handles order business logic.
- OrderRepository handles database operations.

**OCP:**
- New payment providers can be added without rewriting OrderService.

**LSP:**
- Every payment implementation must fulfill the payment contract.

**ISP:**
- Payment and refund capabilities can be separated when not every provider supports both.

**DIP:**
- OrderService depends on an expected payment contract rather than a specific Stripe implementation.

The result is a modular backend application.

---

# 9. SOLID Principles in a Real Node.js Project

Consider this practical folder structure:

```text
src/
│
├── controllers/
│   ├── auth.controller.js
│   ├── user.controller.js
│   └── order.controller.js
│
├── services/
│   ├── auth.service.js
│   ├── user.service.js
│   ├── order.service.js
│   └── payment.service.js
│
├── repositories/
│   ├── user.repository.js
│   └── order.repository.js
│
├── providers/
│   ├── payment/
│   │   ├── stripe.provider.js
│   │   └── razorpay.provider.js
│   │
│   └── email/
│       ├── nodemailer.provider.js
│       └── sendgrid.provider.js
│
├── validators/
│   ├── user.validator.js
│   └── order.validator.js
│
├── interfaces/
│   ├── payment.interface.js
│   └── email.interface.js
│
├── routes/
│   ├── auth.routes.js
│   ├── user.routes.js
│   └── order.routes.js
│
├── middlewares/
│   ├── auth.middleware.js
│   └── error.middleware.js
│
├── config/
│   └── database.js
│
├── container/
│   └── dependencies.js
│
└── app.js
```

This is one possible structure, not a mandatory SOLID folder structure.

SOLID is about how responsibilities and dependencies are designed, not about creating a specific number of folders.

---

# 10. Common Mistakes When Applying SOLID

### 1. Creating too many classes

SOLID does not mean every function needs its own class  .

Avoid unnecessary abstraction.

### 2. Overengineering simple applications

A small CRUD application does not necessarily need multiple layers, repositories, interfaces, and factories.

Introduce abstractions when they solve an actual problem.

### 3. Confusing SRP with one method per class

A class can have multiple methods as long as they belong to one cohesive responsibility.

### 4. Thinking OCP means never modifying existing code

OCP is a design goal, not an absolute restriction.

Sometimes changing existing code is the correct solution.

### 5. Using inheritance everywhere

LSP does not mean every relationship should use inheritance.

Composition is often a better choice.

### 6. Confusing Dependency Injection with Dependency Inversion

They are related but different.

- DIP is a software design principle.
- DI is a technique for supplying dependencies from outside.

Dependency Injection is one way to implement Dependency Inversion.

### 7. Thinking JavaScript must have interfaces for SOLID

JavaScript does not have native TypeScript-style interfaces.

You can still apply SOLID using:
- Classes
- Composition
- Polymorphism
- Dependency injection
- Object contracts
- Functions and higher-order functions

---

# 11. SOLID Interview Questions

### Beginner-level questions

**Q1. What are SOLID principles?**

SOLID is a collection of five object-oriented design principles that help developers create maintainable, scalable, reusable, and testable software.

**Q2. Who introduced SOLID principles?**

The acronym SOLID was popularized by Michael Feathers based on principles developed and promoted by Robert C. Martin (Uncle Bob).

**Q3. Why do we use SOLID?**

To reduce tight coupling, improve code organization, make testing easier, and make applications easier to extend and maintain.

**Q4. Does SOLID apply only to Java?**

No. SOLID originated in object-oriented design, but its principles can be applied in JavaScript, TypeScript, Python, C#, Java, and other languages.

**Q5. Is SOLID mandatory?**

No. It is a set of design guidelines. Developers should apply them based on application complexity and actual requirements.

### Intermediate-level questions

**Q6. What is the difference between SRP and OCP?**

SRP focuses on separating responsibilities so a class has one reason to change. OCP focuses on allowing new functionality without unnecessarily modifying existing code.

**Q7. What is the difference between DIP and DI?**

DIP is a design principle that encourages depending on abstractions. DI is a technique where dependencies are supplied from outside rather than created internally.

**Q8. What is tight coupling?**

Tight coupling occurs when one module directly depends on the internal implementation of another module. Changes in one module can require changes in other modules.

**Q9. What is loose coupling?**

Loose coupling means modules have fewer direct dependencies on each other's implementations. This makes them easier to modify, replace, and test.

**Q10. Can SOLID be applied in Express.js?**

Yes. Express applications can use separate controllers, services, repositories, providers, and dependency injection to implement SOLID principles.

**Q11. What is the difference between inheritance and composition?**

- Inheritance represents an IS-A relationship and allows a child class to inherit behavior from a parent.
- Composition represents a HAS-A relationship and allows an object to use other objects to perform its responsibilities.

**Q12. How does SOLID improve unit testing?**

It separates responsibilities and reduces dependencies. Developers can inject mock repositories, payment providers, or email services and test individual modules independently.

---

# 12. Practice Exercises

Try solving these problems yourself before checking the principles.

### Exercise 1: User management

You have a `UserService` class that:
- Creates users.
- Validates user information.
- Saves users to MongoDB.
- Sends welcome emails.
- Generates PDF reports.

**Question:** Which SOLID principle is being violated?

### Exercise 2: Payment system

You have a payment function:

```javascript
function processPayment(type, amount) {
    if (type === "stripe") {
        // Stripe logic
    } else if (type === "razorpay") {
        // Razorpay logic
    } else if (type === "paypal") {
        // PayPal logic
    }
}
```

Every time you introduce a new payment provider, you modify the function.

**Question:** Which SOLID principle should you apply?

### Exercise 3: Notification system

You have a parent `Notification` class that promises a `send()` method.

A child class inherits from it but throws an error whenever `send()` is called because it does not support sending notifications.

**Question:** Which SOLID principle is being violated?

### Exercise 4: User roles

You have one interface containing:

```text
createCourse()
viewCourse()
submitAssignment()
manageUsers()
generateReports()
```

Every user role must implement all these methods.

**Question:** Which SOLID principle should you apply?

### Exercise 5: Database dependency

Your `OrderService` directly creates a MongoDB connection inside its constructor.

Now you want to switch to PostgreSQL, and you have to modify your business logic.

**Question:** Which SOLID principle should you apply?

---

# 13. Quick Revision Sheet

| Principle | Remember this | Example |
|---|---|---|
| SRP | One responsibility | Separate UserService and EmailService |
| OCP | Extend without unnecessary modification | Add Stripe without modifying PaymentService |
| LSP | Preserve parent behavior | Every payment implementation fulfills its contract |
| ISP | Small, specific interfaces | Separate Student and Teacher capabilities |
| DIP | Depend on abstractions | Inject payment and email providers |

## Final takeaway

SOLID is not about writing more code or creating more classes.

It is about organizing code so that:
1. A change in one responsibility doesn't unnecessarily affect unrelated functionality.
2. New features can be introduced without breaking existing functionality.
3. Different implementations can be substituted safely.
4. Modules only depend on the capabilities they actually need.
5. Business logic remains independent of infrastructure details.

**The ultimate goal is to make software easier to understand, change, test, and maintain as the application grows.**