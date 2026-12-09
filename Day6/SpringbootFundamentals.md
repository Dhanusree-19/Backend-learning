
# 1. Introduction to Spring

## 1. What is Spring Framework?
Spring Framework is an open-source Java framework used to develop applications. It provides features like Dependency Injection, database integration, and web application development.

## 2. What is Spring Boot?
Spring Boot is built on top of the Spring Framework. It simplifies application development by providing auto-configuration, starter dependencies, and embedded servers.

## 3. Why do we need Spring Boot?
Spring Boot reduces manual configuration and makes application development faster and easier. It helps developers build REST APIs, web applications, and microservices.

## 4. Spring Framework vs Spring Boot

| Spring Framework | Spring Boot |
|---|---|
| Foundation for Java application development. | Built on top of Spring Framework. |
| Requires more manual configuration in many setups. | Provides auto-configuration. |
| Server setup may require additional configuration. | Supports embedded servers. |
| Dependencies are managed individually or through other tools. | Provides starter dependencies. |

## 5. Advantages of Spring Boot
- Easy Configuration
- Auto-Configuration
- Embedded Servers
- Starter Dependencies
- Faster Development
- Production-Ready Features
- Microservices Support

## 6. What is a Spring Boot Application?
A Spring Boot application is a Java application developed using Spring Boot to build REST APIs, web applications, and microservices.

### Main Components
- **Controller:** Handles incoming HTTP requests.
- **Service:** Contains business logic.
- **Repository:** Communicates with the database.
- **Entity:** Represents database data.

### Basic Spring Boot Application

```java
@SpringBootApplication
public class MyApplication {

    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}
```

`@SpringBootApplication` is the main annotation used to start a Spring Boot application.

`SpringApplication.run()` starts the application.

---

