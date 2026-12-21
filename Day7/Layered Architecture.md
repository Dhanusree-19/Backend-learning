# 6. Basic Application Architecture

## 1. What is Layered Architecture?

Layered Architecture is a software design pattern where an application is divided into separate layers, and each layer performs a specific responsibility.

Instead of writing all the code in one place, we organize the application into different layers.

### Three Main Layers

1. **Controller Layer** – Handles HTTP requests and responses.
2. **Service Layer** – Contains business logic.
3. **Repository Layer** – Handles database operations.

### Example

Consider an Expense Tracker application.

When a user adds an expense:

- Controller receives the expense details.
- Service checks the expense details and applies business rules.
- Repository saves the expense in the database.
- Database stores the expense information.

### Advantages of Layered Architecture

- Makes code easier to understand.
- Makes applications easier to maintain.
- Avoids putting everything in one class.
- Makes testing easier.
- Improves code reusability.
- Helps developers organize code properly.

---

## 2. What is Controller Layer?

The Controller Layer is the entry point of a Spring Boot application for HTTP requests.

It receives requests from the client and sends responses back to the client.

A client can be:
- Web browser
- Mobile application
- Postman
- Another application

### Responsibilities

- Receives HTTP requests.
- Reads data sent by the client.
- Calls the Service Layer.
- Receives results from the Service Layer.
- Returns HTTP responses to the client.

### Important Annotation

| Annotation | Purpose |
|---|---|
| `@RestController` | Marks a class as a REST controller. |
| `@RequestMapping` | Defines the base URL. |
| `@PostMapping` | Handles HTTP POST requests. |
| `@GetMapping` | Handles HTTP GET requests. |
| `@PutMapping` | Handles HTTP PUT requests. |
| `@DeleteMapping` | Handles HTTP DELETE requests. |
| `@RequestBody` | Converts incoming JSON into a Java object. |
| `@PathVariable` | Extracts values from the URL path. |
| `@RequestParam` | Reads query parameters from the URL. |

### Example

```java
@RestController
@RequestMapping("/expenses")
public class ExpenseController {

    private final ExpenseService expenseService;

    public ExpenseController(ExpenseService expenseService) {
        this.expenseService = expenseService;
    }

    @PostMapping
    public Expense addExpense(@RequestBody Expense expense) {

        return expenseService.addExpense(expense);
    }
}
```

### Important Points

- Controller handles HTTP requests and responses.
- Controller calls the Service Layer.
- Controller should not contain complicated business logic.
- Controller should not directly handle database operations.

**Remember:** Controller = Request and Response Handling.

---

## 3. What is Service Layer?

The Service Layer contains the business logic of an application.

Business logic means the rules and operations that decide how an application should work.

### Example

In an Expense Tracker application:

- Expense amount must be greater than zero.
- Expense title should not be empty.
- Users should only access their own expenses.
- Monthly spending should be calculated correctly.

These are examples of business rules.

The Service Layer handles these operations.

### Important Annotation

`@Service`

- Marks a class as a Service component.
- Indicates that the class contains business logic.
- Spring manages its object as a Bean.

### Example

```java
@Service
public class ExpenseService {

    private final ExpenseRepository expenseRepository;

    public ExpenseService(ExpenseRepository expenseRepository) {
        this.expenseRepository = expenseRepository;
    }

    public Expense addExpense(Expense expense) {

        if (expense.getAmount() <= 0) {
            throw new IllegalArgumentException(
                "Amount must be greater than zero"
            );
        }

        return expenseRepository.save(expense);
    }
}
```

### Responsibilities

- Handles business logic.
- Performs calculations and business operations.
- Validates business rules.
- Calls the Repository Layer.
- Returns results to the Controller Layer.

### Advantages

- Keeps Controllers simple.
- Makes business logic reusable.
- Makes unit testing easier.
- Improves code readability.
- Makes maintenance easier.

**Remember:** Service = Business Logic.

---

## 4. What is Repository Layer?

The Repository Layer is responsible for communicating with the database.

It handles database operations such as:

- Saving data.
- Retrieving data.
- Updating data.
- Deleting data.

These operations are commonly called CRUD operations.

### CRUD Operations

| Operation | Meaning | Example |
|---|---|---|
| Create | Add new data | Save an expense |
| Read | Retrieve data | Get all expenses |
| Update | Modify existing data | Change expense amount |
| Delete | Remove data | Delete an expense |

### Important Annotation

`@Repository`

- Marks a class or interface as a Repository component.
- Indicates that it handles data access operations.
- Spring Data JPA can automatically create repository implementations.

### What is JpaRepository?

`JpaRepository` is an interface provided by Spring Data JPA.

It provides ready-made methods to perform database operations without writing SQL queries for basic CRUD operations.

### Example

```java
@Repository
public interface ExpenseRepository
        extends JpaRepository<Expense, Long> {

}
```

### Understanding the Code

- `Expense` represents the entity class.
- `Long` represents the data type of the primary key.
- `JpaRepository` provides built-in database methods.

### Important JpaRepository Methods

| Method | Purpose |
|---|---|
| `save()` | Saves or updates data |
| `findAll()` | Retrieves all records |
| `findById()` | Retrieves a record using ID |
| `deleteById()` | Deletes a record using ID |
| `existsById()` | Checks whether an ID exists |
| `count()` | Counts the number of records |

**Remember:** Repository = Database Operations.

---

## 5. Separation of Responsibilities

Separation of responsibilities means dividing an application into different parts, where each part handles a specific task.

In Spring Boot, we separate responsibilities using Controller, Service and Repository layers.

### Responsibilities of Each Layer

| Layer | Responsibility | Example |
|---|---|---|
| Controller | Handles HTTP requests and responses | Receives expense details |
| Service | Handles business logic | Checks whether amount is valid |
| Repository | Handles database operations | Saves expense |
| Database | Stores application data | Stores expense records |

### What Happens Without Separation?

If we write everything inside a Controller:

- Controller becomes very large.
- Code becomes difficult to understand.
- Business logic gets mixed with request handling.
- Testing becomes difficult.
- Maintenance becomes harder.

### Why Separate Responsibilities?

- Each class has a clear purpose.
- Code becomes easier to understand.
- Changes can be made independently.
- Testing becomes easier.
- Code duplication can be reduced.

**Remember:** One class should not try to do everything.

---

## 6. How Data Flows Between Layers

Data flows between different layers when a user performs an operation in an application.

### Example: Adding an Expense

Suppose a user wants to add a ₹500 food expense.

Request:

```http
POST /expenses
```

Request Body:

```json
{
    "title": "Food",
    "amount": 500
}
```

### Step-by-Step Execution

1. Client sends an HTTP request.
2. Controller receives the request.
3. Controller converts the JSON data into a Java object.
4. Controller calls the Service Layer.
5. Service checks the business rules.
6. Service calls the Repository Layer.
7. Repository saves the expense in the database.
8. Database stores the expense.
9. The result returns to the Controller.
10. Controller sends the response to the client.

### Request Flow

```text
Client
   |
   v
Controller
   |
   v
Service
   |
   v
Repository
   |
   v
Database
```

### Response Flow

```text
Database
   |
   v
Repository
   |
   v
Service
   |
   v
Controller
   |
   v
Client
```

**Remember:**

Request: Client → Controller → Service → Repository → Database.

Response: Database → Repository → Service → Controller → Client.

---

## 7. Why Separate Business Logic from Other Code?

Business logic refers to the rules and operations that decide how an application should work.

### Examples

In an Expense Tracker:

- Expense amount must be greater than zero.
- Users can only access their own expenses.
- Monthly spending should be calculated correctly.
- Expenses must belong to valid categories.

These rules should generally be placed in the Service Layer.

### Reasons for Separating Business Logic

**1. Easy Maintenance**

If a business rule changes, we can update the Service Layer without unnecessarily changing the Controller.

**2. Code Reusability**

The same business logic can be used by different Controllers or other services.

**3. Easy Testing**

Business logic can be tested independently without sending actual HTTP requests.

**4. Better Readability**

Developers can easily understand where request handling, business logic and database operations happen.

**5. Loose Coupling**

Different layers communicate through defined dependencies instead of mixing all responsibilities together.

---

## 8. Understanding the Project Structure

A typical Spring Boot project follows this structure:

```text
src
 └── main
      └── java
           └── com.example.expensetracker
                |
                ├── controller
                |    └── ExpenseController.java
                |
                ├── service
                |    └── ExpenseService.java
                |
                ├── repository
                |    └── ExpenseRepository.java
                |
                ├── entity
                |    └── Expense.java
                |
                └── ExpenseTrackerApplication.java
```

### Folder Responsibilities

| Folder | Purpose |
|---|---|
| controller | Contains Controller classes |
| service | Contains business logic |
| repository | Contains database access interfaces |
| entity | Contains classes representing database tables |

---

## 9. Complete Example – Expense Tracker

### Step 1: Entity Class

```java
@Entity
public class Expense {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String title;
    private double amount;

    // Getters and setters
}
```

This class represents an expense in the database.

### Step 2: Repository Layer

```java
@Repository
public interface ExpenseRepository
        extends JpaRepository<Expense, Long> {

}
```

This layer communicates with the database.

### Step 3: Service Layer

```java
@Service
public class ExpenseService {

    private final ExpenseRepository repository;

    public ExpenseService(ExpenseRepository repository) {
        this.repository = repository;
    }

    public Expense addExpense(Expense expense) {

        if (expense.getAmount() <= 0) {
            throw new IllegalArgumentException(
                "Amount must be greater than zero"
            );
        }

        return repository.save(expense);
    }
}
```

This layer checks the business rules and saves the expense using the Repository.

### Step 4: Controller Layer

```java
@RestController
@RequestMapping("/expenses")
public class ExpenseController {

    private final ExpenseService service;

    public ExpenseController(ExpenseService service) {
        this.service = service;
    }

    @PostMapping
    public Expense addExpense(
            @RequestBody Expense expense) {

        return service.addExpense(expense);
    }
}
```

This layer receives the HTTP request and returns the saved expense.

### Execution Flow

1. User sends expense details using Postman.
2. Controller receives the request.
3. Controller calls the Service.
4. Service checks whether the amount is greater than zero.
5. Service calls the Repository.
6. Repository saves the expense.
7. The saved expense is returned to the client.

**Note:** This is a beginner-friendly example. Real applications commonly use DTOs, validation annotations and proper exception handling instead of exposing entity classes directly through Controllers.

---
