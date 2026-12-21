# Spring Boot Configuration

## 1. What is Spring Boot Configuration?

- Spring Boot Configuration means defining settings that control how an application behaves.
- It includes application name, server port, database connection, logging and security settings.
- Configuration helps manage application settings without changing Java code.

## 2. What is application.properties?

- `application.properties` is a configuration file used to store Spring Boot application settings in key-value pairs.
- It is located inside `src/main/resources`.
- Spring Boot automatically reads this file during application startup.
- It uses `=` to assign values.

### Example

```properties
spring.application.name=student-management
server.port=8081
spring.datasource.username=root
spring.datasource.password=${DB_PASSWORD}
```

## 3. What is application.yml?

- `application.yml` is another configuration file used to store Spring Boot application settings.
- It uses YAML syntax with indentation and key-value pairs.
- It helps organize related configurations in a structured format.
- It performs the same purpose as `application.properties`.

### Example

```yaml
spring:
  application:
    name: student-management

server:
  port: 8081
```

### Difference between application.properties and application.yml

| application.properties | application.yml |
|---|---|
| Uses key-value pairs | Uses indentation and hierarchy |
| Uses `=` to assign values | Uses `:` to assign values |
| Simple for small configurations | Easy to organize complex configurations |
| File extension `.properties` | File extension `.yml` |

## 4. How to Change Server Port?

- A server port is a communication endpoint through which clients access an application.
- The default embedded web server port in Spring Boot is `8080`.
- Use `server.port` to change the server port.

### Example

```properties
server.port=9090
```

The application will run at:

```text
http://localhost:9090
```

- `server.port=0` assigns a random available port.

## 5. How to Configure Application Settings?

- Application settings define how an application should behave.
- Common settings include application name, server port, database connection, logging and security.
- Settings can be defined in `application.properties` or `application.yml`.
- Custom properties can also be created and accessed using `@Value` or `@ConfigurationProperties`.

### Example

```properties
# Application information
spring.application.name=expense-tracker

# Server configuration
server.port=8081

# Database configuration
spring.datasource.url=jdbc:postgresql://localhost:5432/expense_db
spring.datasource.username=postgres
spring.datasource.password=${DB_PASSWORD}

# Logging configuration
logging.level.root=INFO
```

### Accessing Custom Properties Using @Value

```properties
app.name=ExpenseTracker
```

```java
@Component
public class AppService {

    @Value("${app.name}")
    private String appName;

    public void displayName() {
        System.out.println(appName);
    }
}
```

- `@Value` injects an individual configuration value into a Java field or parameter.

## 6. What are Environment Variables?

- Environment variables are values stored outside the application and provided by the operating system or deployment environment.
- They are used to manage configuration values such as database passwords and API keys.
- They help avoid hardcoding sensitive information in source code.

### Example

Set an environment variable in Windows PowerShell:

```powershell
$env:DB_PASSWORD="mySecretPassword"
```

Use it inside `application.properties`:

```properties
spring.datasource.password=${DB_PASSWORD}
```

- Spring Boot reads the value of `DB_PASSWORD` and uses it as the database password.
- A default value can also be provided.

```properties
server.port=${SERVER_PORT:8080}
```

- If `SERVER_PORT` is available, Spring Boot uses its value.
- Otherwise, it uses `8080`.

## 7. What are Spring Profiles?

- Spring Profiles allow different configurations for different environments.
- They are commonly used for Development, Testing and Production.
- Each environment can have its own configuration file.
- Profiles help switch between environments without changing application code.

### Common Spring Profiles

1. Development – Used while developing the application.
2. Testing – Used for testing the application.
3. Production – Used when the application is deployed for real users.

### Example Project Structure

```text
src/
 └── main/
      └── resources/
           ├── application.properties
           ├── application-dev.properties
           ├── application-test.properties
           └── application-prod.properties
```

### Development Configuration

Inside `application-dev.properties`:

```properties
server.port=8081
spring.datasource.url=jdbc:postgresql://localhost:5432/student_dev
logging.level.root=DEBUG
```

### Production Configuration

Inside `application-prod.properties`:

```properties
server.port=9090
spring.datasource.url=${DB_URL}
logging.level.root=INFO
```

### Activating a Profile

```properties
spring.profiles.active=dev
```

Alternatively, activate a profile using a command-line argument:

```bash
java -jar app.jar --spring.profiles.active=prod
```

- Spring Boot loads the common configuration and the active profile's configuration.
- Profile-specific settings can override common settings.

## 8. What is Auto Configuration?

- Auto Configuration is a feature of Spring Boot that automatically configures application components based on available dependencies and conditions.
- It reduces the need for manual configuration.
- Spring Boot checks the dependencies available in the project and configures suitable components.

### Example

When we add the Spring Web dependency:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

Spring Boot automatically configures many web application components, including:

- Embedded Tomcat server (with the default starter setup).
- Spring MVC infrastructure.
- DispatcherServlet.

When the required database dependencies and configuration are available, Spring Boot can also automatically configure database-related components.

### Annotation Used for Auto Configuration

`@EnableAutoConfiguration`

This annotation enables Spring Boot Auto Configuration.

### Annotations Inside @SpringBootApplication

`@SpringBootApplication` combines three important annotations:

1. `@SpringBootConfiguration` – Indicates that the class provides Spring configuration.
2. `@EnableAutoConfiguration` – Enables automatic configuration.
3. `@ComponentScan` – Scans for Spring components in the package and its subpackages.

## 9. What is @ConfigurationProperties?

- `@ConfigurationProperties` is an annotation used to bind a group of external configuration properties to a Java class.
- It uses a common prefix to identify related properties.
- It makes configuration management easier and cleaner.
- It reduces the need to use `@Value` repeatedly.

### Example

**Step 1: Define properties in application.properties**

```properties
app.name=ExpenseTracker
app.currency=INR
app.max-amount=50000
app.notifications-enabled=true
```

**Step 2: Create a Java class**

```java
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.stereotype.Component;

@Component
@ConfigurationProperties(prefix = "app")
public class AppProperties {

    private String name;
    private String currency;
    private int maxAmount;
    private boolean notificationsEnabled;

    // Getters and setters
}
```

**Step 3: Use the configuration class**

```java
@Service
public class ExpenseService {

    private final AppProperties properties;

    public ExpenseService(AppProperties properties) {
        this.properties = properties;
    }

    public void displaySettings() {

        System.out.println(properties.getName());
        System.out.println(properties.getCurrency());
        System.out.println(properties.getMaxAmount());
    }
}
```

**Output:**

```text
ExpenseTracker
INR
50000
```

### Important Points

- `@Component` registers the class as a Spring Bean.
- `@ConfigurationProperties` binds configuration values to the Java class.
- `prefix = "app"` identifies properties starting with `app`.
- Spring Boot automatically maps matching property names to Java fields.

### Difference between @Value and @ConfigurationProperties

| @Value | @ConfigurationProperties |
|---|---|
| Reads individual property values | Binds a group of properties |
| Useful for a few settings | Useful for multiple related settings |
| Injects values into fields or parameters | Maps values to a Java class |
| Uses `${...}` expressions | Uses a common property prefix |

---

## 10. Important Interview Questions

1. What is Spring Boot Configuration?
2. What is application.properties?
3. Where is application.properties located?
4. What is application.yml?
5. What is the difference between application.properties and application.yml?
6. What is the default server port in Spring Boot?
7. How do you change the server port?
8. What are application settings?
9. What are environment variables?
10. Why should we use environment variables?
11. What are Spring Profiles?
12. Why do we need different profiles?
13. How do you activate a Spring Profile?
14. What is Auto Configuration?
15. Which annotation enables Auto Configuration?
16. What are the three annotations inside @SpringBootApplication?
17. What is @ConfigurationProperties?
18. What is the purpose of the prefix in @ConfigurationProperties?
19. What is the difference between @Value and @ConfigurationProperties?

---
