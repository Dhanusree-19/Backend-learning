# Spring Core Concepts

# 1. Introduction to Spring Core

Spring Core is the foundation of the Spring Framework. It provides features such as Inversion of Control (IoC) and Dependency Injection (DI).

The main purpose of Spring Core is to manage objects and their dependencies automatically instead of making developers create and connect objects manually.

**Main concepts:**
- Inversion of Control (IoC)
- Dependency Injection (DI)
- Spring Beans
- Spring Container
- Bean Lifecycle
- Bean Scopes
- Spring Annotations

# 2. Inversion of Control (IoC)

## What is IoC?

IoC stands for Inversion of Control.

It is a design principle in which the responsibility of creating and managing objects is transferred from the developer to the Spring Framework.

Normally, developers create objects using the `new` keyword. With IoC, Spring takes responsibility for creating and managing those objects.

### Example without IoC

```java
ExpenseRepository repository = new ExpenseRepository();
```

Here, the developer manually creates the object.

### Example with IoC

```java
@Component
public class ExpenseRepository {
}
```

Spring detects the class and creates an object that it manages as a Spring Bean.

### Advantages of IoC

- Reduces tight coupling.
- Makes code easier to maintain.
- Centralizes object management.
- Improves testability.
- Reduces manual object creation.

# 3. Dependency Injection (DI)

## What is Dependency Injection?

Dependency Injection is a technique used to implement Inversion of Control.

It means providing the required objects (dependencies) to a class from outside instead of creating them inside the class.

### Example

```java
@Repository
public class ExpenseRepository {

    public void save() {
        System.out.println("Expense saved");
    }
}
```

```java
@Service
public class ExpenseService {

    private final ExpenseRepository repository;

    public ExpenseService(ExpenseRepository repository) {
        this.repository = repository;
    }

    public void addExpense() {
        repository.save();
    }
}
```

Here:
- ExpenseService depends on ExpenseRepository.
- ExpenseRepository is the dependency.
- Spring automatically injects the repository into the service.

### Advantages of DI

- Reduces tight coupling.
- Improves code reusability.
- Makes testing easier.
- Improves maintainability.
- Avoids manual object creation.

### IoC vs DI

| IoC | DI |
|---|---|
| Design principle | Technique |
| Transfers control to Spring | Provides dependencies to classes |
| Broad concept | One way to implement IoC |

# 4. Types of Dependency Injection

Spring supports three commonly discussed types of Dependency Injection.

## 4.1 Constructor Injection

In constructor injection, dependencies are provided through a class constructor.

### Example

```java
@Service
public class ExpenseService {

    private final ExpenseRepository repository;

    public ExpenseService(ExpenseRepository repository) {
        this.repository = repository;
    }
}
```

### Advantages

- Makes dependencies mandatory.
- Supports `final` variables.
- Improves testability.
- Makes dependencies clearly visible.
- Prevents creating an object without its required dependencies.

**Constructor Injection is the recommended approach in Spring applications.**

## 4.2 Setter Injection

In setter injection, dependencies are provided through setter methods.

### Example

```java
@Service
public class ExpenseService {

    private ExpenseRepository repository;

    @Autowired
    public void setRepository(ExpenseRepository repository) {
        this.repository = repository;
    }
}
```

### Advantages

- Useful for optional dependencies.
- Allows dependencies to be changed after object creation.

## 4.3 Field Injection

In field injection, dependencies are injected directly into class variables using `@Autowired`.

### Example

```java
@Service
public class ExpenseService {

    @Autowired
    private ExpenseRepository repository;
}
```

### Disadvantages

- Difficult to unit test without Spring.
- Cannot easily use `final` fields.
- Dependencies are hidden inside the class.
- Makes testing and maintenance harder.

### Comparison

| Type | Injection Method | Recommendation |
|---|---|---|
| Constructor | Through constructor | Preferred |
| Setter | Through setter method | Optional dependencies |
| Field | Directly into field | Generally avoid |

## Why is Constructor Injection Preferred?

- Dependencies are mandatory.
- Supports immutability using `final`.
- Makes unit testing easier.
- Clearly shows class dependencies.
- Improves maintainability.

# 5. Spring Bean

## What is a Spring Bean?

A Spring Bean is an object that is created, configured and managed by the Spring IoC Container.

Spring manages the creation, dependency injection and lifecycle of these objects.

### Example

```java
@Component
public class EmailService {

    public void sendEmail() {
        System.out.println("Email sent");
    }
}
```

Spring detects this class and registers it as a Spring Bean through component scanning.

### Java Object vs Spring Bean

- Java Object: Any object created in Java.
- Spring Bean: An object registered and managed by the Spring Container.

# 6. Spring Container

## What is the Spring Container?

The Spring Container is the core part of Spring responsible for creating and managing Spring Beans.

### Responsibilities

1. Creates objects.
2. Configures objects.
3. Injects dependencies.
4. Manages bean lifecycle.
5. Manages bean scopes.

### Main IoC Container Interfaces

- BeanFactory
- ApplicationContext

# 7. ApplicationContext

## What is ApplicationContext?

ApplicationContext is an advanced IoC Container interface in Spring.

It is responsible for creating, configuring and managing Spring Beans.

### Features

- Dependency Injection.
- Bean lifecycle management.
- Event handling.
- Internationalization.
- Resource loading.

### Example

```java
ApplicationContext context =
    new AnnotationConfigApplicationContext(AppConfig.class);

ExpenseService service =
    context.getBean(ExpenseService.class);
```

`getBean()` retrieves a Spring-managed object from the container.

In Spring Boot, the ApplicationContext is normally created automatically when the application starts.

### BeanFactory vs ApplicationContext

| BeanFactory | ApplicationContext |
|---|---|
| Basic IoC Container | Advanced IoC Container |
| Provides basic bean management | Provides additional application features |
| More minimal | Commonly used in applications |


# 8. How Spring Manages Objects

When a Spring Boot application starts, Spring manages objects through the following process:

1. Spring Boot starts the application context.
2. Component scanning searches for eligible components.
3. Spring identifies annotated classes.
4. Bean definitions are registered.
5. Spring creates bean objects.
6. Spring injects required dependencies.
7. Beans are initialized and become ready to use.

### Example

```java
@Repository
public class ExpenseRepository {
}
```

```java
@Service
public class ExpenseService {

    private final ExpenseRepository repository;

    public ExpenseService(ExpenseRepository repository) {
        this.repository = repository;
    }
}
```

Spring creates the ExpenseRepository bean and injects it into ExpenseService.

# 9. Bean Lifecycle

## What is Bean Lifecycle?

Bean lifecycle refers to the different stages a Spring Bean goes through from creation to destruction.

### Lifecycle Stages

1. Instantiation – Spring creates the bean object.
2. Dependency Injection – Spring injects required dependencies.
3. Initialization – Spring performs initialization tasks.
4. Ready to Use – The bean is available to the application.
5. Destruction – Spring performs cleanup when the bean is destroyed.

### Important Lifecycle Annotations

**@PostConstruct**

Executes an initialization method after dependency injection.

**@PreDestroy**

Executes a cleanup method before a managed bean is destroyed.

### Example

```java
@Component
public class MyService {

    @PostConstruct
    public void init() {
        System.out.println("Bean initialized");
    }

    @PreDestroy
    public void destroy() {
        System.out.println("Bean destroyed");
    }
}
```

Note: In modern Spring Boot applications, these annotations are available through `jakarta.annotation`.

Prototype-scoped beans do not have their destruction callbacks managed automatically by Spring.

# 10. Bean Scopes

## What are Bean Scopes?

Bean scope defines how many instances of a bean Spring creates and how those instances are managed.

Two important scopes are Singleton and Prototype.

## 10.1 Singleton Scope

Singleton is the default Spring Bean scope.

It means Spring creates only one instance per IoC Container and bean definition.

### Example

```java
@Component
@Scope("singleton")
public class ExpenseService {
}
```

```java
ExpenseService obj1 =
    context.getBean(ExpenseService.class);

ExpenseService obj2 =
    context.getBean(ExpenseService.class);

System.out.println(obj1 == obj2);
```

**Output:**

```text
true
```

Both variables refer to the same object.

## 10.2 Prototype Scope

Prototype scope creates a new bean instance every time the bean is requested from the Spring Container.

### Example

```java
@Component
@Scope("prototype")
public class ExpenseService {
}
```

```java
ExpenseService obj1 =
    context.getBean(ExpenseService.class);

ExpenseService obj2 =
    context.getBean(ExpenseService.class);

System.out.println(obj1 == obj2);
```

**Output:**

```text
false
```

Both variables refer to different objects.

### Singleton vs Prototype

| Singleton | Prototype |
|---|---|
| One instance per container and bean definition | New instance for each request |
| Default scope | Must be specified |
| Same object is reused | Different objects are created |
| Commonly used for stateless services | Used when separate instances are required |

# 11. @Component

## What is @Component?

`@Component` is a class-level annotation used to mark a class as a Spring-managed component.

Spring detects the class during component scanning and registers it as a Spring Bean.

### Example

```java
@Component
public class EmailService {

    public void sendEmail() {
        System.out.println("Email sent");
    }
}
```

### Uses

- General-purpose components.
- Helper classes.
- Utility classes.
- Application components.

# 12. @Service

## What is @Service?

`@Service` is a specialization of `@Component`.

It is mainly used to identify service-layer classes that contain business logic.

### Example

```java
@Service
public class ExpenseService {

    public void calculateTotal() {
        System.out.println("Calculating expenses");
    }
}
```

### Uses

- Business logic.
- User services.
- Payment services.
- Expense services.

# 13. @Repository

## What is @Repository?

`@Repository` is a specialization of `@Component`.

It is used to identify classes responsible for database-related operations.

### Example

```java
@Repository
public class ExpenseRepository {

    public void saveExpense() {
        System.out.println("Saving expense");
    }
}
```

### Uses

- Database operations.
- Saving records.
- Retrieving records.
- Updating and deleting records.

### Special Feature

@Repository supports Spring's persistence exception translation mechanism, which translates certain database-related exceptions into Spring's DataAccessException hierarchy.

# 14. @Configuration

## What is @Configuration?

`@Configuration` is an annotation used to mark a class as a configuration class.

It is commonly used to define bean configurations using the @Bean annotation.

### Example

```java
@Configuration
public class AppConfig {

    @Bean
    public ExpenseService expenseService() {
        return new ExpenseService();
    }
}
```

### Uses

- Defining bean configurations.
- Configuring third-party classes.
- Application-level configuration.

# 15. @Bean

## What is @Bean?

`@Bean` is a method-level annotation used to register an object returned by a method as a Spring Bean.

It is generally used inside a `@Configuration` class.

### Example

```java
@Configuration
public class AppConfig {

    @Bean
    public ExpenseService expenseService() {
        return new ExpenseService();
    }
}
```

Here:
- @Configuration marks the configuration class.
- @Bean marks the method.
- The returned object is registered as a Spring Bean.
- The default bean name is the method name.

### Why do we use @Bean?

When using third-party classes, we may not be able to add @Component directly to their source code.

In such cases, we can create and register their objects using @Bean.

### @Component vs @Bean

| @Component | @Bean |
|---|---|
| Class-level annotation | Method-level annotation |
| Added to the class | Added to a method |
| Detected by component scanning | Explicitly declared |
| Used for application classes | Useful for third-party classes and manual configuration |

# 16. Component Scanning

## What is Component Scanning?

Component scanning is the process through which Spring automatically searches for eligible classes annotated with component-related annotations and registers them as Spring Beans.

### Common Annotations Detected

- @Component
- @Service
- @Repository
- @Controller
- @RestController

### How does Spring Boot perform Component Scanning?

`@SpringBootApplication` includes `@ComponentScan`.

By default, Spring scans the package containing the main application class and its subpackages.

### Example Project Structure

```text
com.example.expensetracker
│
├── ExpenseTrackerApplication.java
│
├── controller
│   └── ExpenseController.java
│
├── service
│   └── ExpenseService.java
│
├── repository
│   └── ExpenseRepository.java
│
└── config
    └── AppConfig.java
```

Spring can automatically detect annotated classes within these subpackages.

# 17. @Autowired

## What is @Autowired?

`@Autowired` is an annotation used for automatic Dependency Injection.

Spring searches for a matching bean and injects it into the required class.

### Example

```java
@Service
public class ExpenseService {

    private final ExpenseRepository repository;

    @Autowired
    public ExpenseService(ExpenseRepository repository) {
        this.repository = repository;
    }
}
```

### Is @Autowired Mandatory?

No.

If a class contains only one constructor, Spring automatically uses that constructor for dependency injection.

### Example without @Autowired

```java
@Service
public class ExpenseService {

    private final ExpenseRepository repository;

    public ExpenseService(ExpenseRepository repository) {
        this.repository = repository;
    }
}
```

### What if Multiple Beans of the Same Type Exist?

Spring may not know which bean to inject.

We can use:

- `@Primary` – marks the preferred bean.
- `@Qualifier` – specifies the bean to inject.

### Example

```java
@Service("upiPayment")
public class UpiPaymentService implements PaymentService {
}
```

```java
@Service("cardPayment")
public class CardPaymentService implements PaymentService {
}
```

```java
@Service
public class OrderService {

    private final PaymentService paymentService;

    public OrderService(
        @Qualifier("upiPayment") PaymentService paymentService
    ) {
        this.paymentService = paymentService;
    }
}
```


# 19. Important Spring Core Interview Questions

1. What is IoC in Spring?
2. What is Dependency Injection?
3. What is the difference between IoC and DI?
4. What is a Spring Bean?
5. What is the Spring Container?
6. What is ApplicationContext?
7. What is the difference between BeanFactory and ApplicationContext?
8. What are the types of Dependency Injection?
9. Which Dependency Injection is preferred and why?
10. What is the Bean Lifecycle?
11. What are @PostConstruct and @PreDestroy?
12. What are Bean Scopes?
13. What is the difference between Singleton and Prototype?
14. What is @Component?
15. What is the difference between @Component and @Service?
16. What is @Repository?
17. What is @Configuration?
18. What is @Bean?
19. What is the difference between @Component and @Bean?
20. What is Component Scanning?
21. What is @Autowired?
22. Is @Autowired mandatory for constructor injection?
23. What is the difference between @Primary and @Qualifier?
24. How does Spring manage objects internally?

---
