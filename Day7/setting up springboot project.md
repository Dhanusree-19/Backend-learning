# 01. Setting Up Spring Boot

## 1. What is Spring Initializr?

- Spring Initializr is a web-based tool used to create Spring Boot projects.
- It automatically generates the basic project structure and configuration.
- We can select the language, Java version, build tool, and required dependencies.

**Website:** https://start.spring.io/

## 2. Creating Your First Spring Boot Project

Steps to create a Spring Boot project:

1. Open Spring Initializr.
2. Select Maven as the project type.
3. Select Java as the language.
4. Enter Group ID and Artifact ID.
5. Select the Java version.
6. Add the required dependencies.
7. Click Generate and download the ZIP file.
8. Extract and open the project in an IDE.

## 3. Understanding Project Structure

A Spring Boot Maven project follows a standard directory structure.

```text
src/
├── main/
│   ├── java/
│   │   └── Main Java code
│   └── resources/
│       ├── static/
│       ├── templates/
│       └── application.properties
│
└── test/
    └── Test code

pom.xml
```

**Important folders and files:**

- `src/main/java` - Contains Java source code such as controllers, services, and repositories.
- `src/main/resources` - Contains configuration files and other resources.
- `static` - Stores static files like CSS, JavaScript, and images.
- `templates` - Stores HTML templates used by template engines like Thymeleaf.
- `application.properties` - Stores application configuration settings.
- `src/test` - Contains test classes.
- `pom.xml` - Contains Maven configuration and dependencies.

## 4. What is Maven?

- Maven is a build automation and dependency management tool used in Java projects.
- It downloads and manages required libraries.
- It compiles code, runs tests, and packages applications.
- It simplifies the project build process.

**Example:** Maven automatically downloads Spring Web when we add its dependency to `pom.xml`.

## 5. Understanding pom.xml

- `pom.xml` stands for Project Object Model.
- It is the main configuration file of a Maven project.
- It contains project information, dependencies, plugins, and build configurations.

**Important elements:**

| Element | Purpose |
|---|---|
| `groupId` | Identifies the organisation or project group |
| `artifactId` | Identifies the project name |
| `version` | Specifies the project version |
| `dependencies` | Contains required external libraries |
| `plugins` | Provides additional build functionality |

## 6. What are Dependencies?

- Dependencies are external libraries or components required by an application.
- They provide ready-made functionality without writing everything from scratch.
- Maven manages downloading and using these dependencies.

**Examples:**

- Spring Web - Building REST APIs.
- Spring Data JPA - Database operations.
- Spring Security - Application security.
- PostgreSQL Driver - Connecting to PostgreSQL database.

## 7. Spring Boot Starter Dependencies

- Spring Boot Starters are convenient dependency packages that group commonly required libraries for specific functionalities.
- They simplify dependency management.
- Instead of adding multiple libraries manually, we can add a single starter dependency.

**Important Spring Boot Starters:**

| Starter | Purpose |
|---|---|
| `spring-boot-starter-web` | Building REST APIs |
| `spring-boot-starter-data-jpa` | Database operations using JPA |
| `spring-boot-starter-security` | Application security |
| `spring-boot-starter-validation` | Input validation |
| `spring-boot-starter-test` | Application testing |
| `spring-boot-starter-thymeleaf` | HTML templates |

**Difference:**

- Dependency: An individual library.
- Starter dependency: A group of commonly required libraries for a particular functionality.

## 8. Maven Lifecycle

- Maven Lifecycle is a sequence of phases used to build and manage a Java application.
- It takes the application from source code to a packaged application.

**Important Maven phases:**

| Phase | Purpose |
|---|---|
| `validate` | Checks project configuration |
| `compile` | Compiles Java source code |
| `test` | Runs test cases |
| `package` | Creates JAR or WAR file |
| `verify` | Performs additional checks |
| `install` | Installs the package in the local Maven repository |
| `deploy` | Publishes the package to a remote repository |

**Important commands:**

```bash
mvn clean
mvn compile
mvn test
mvn package
mvn install
```

## 9. Running a Spring Boot Application

We can run a Spring Boot application using different methods.

**Method 1: Using IDE**

- Open the main application class.
- Click the Run option.

**Method 2: Using Maven Wrapper (Windows)**

```bash
mvnw.cmd spring-boot:run
```

**Method 3: Using Maven**

```bash
mvn spring-boot:run
```

- When the application starts successfully, it runs on the configured port.
- Default port: `8080`.

Example:

```text
http://localhost:8080
```

## 10. Understanding the Main Application Class

- The main application class is the entry point of a Spring Boot application.
- It contains the Java main method.
- It uses `SpringApplication.run()` to start the application.

**Example:**

```java
@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(
            DemoApplication.class, args);
    }
}
```

**SpringApplication.run():**

- Starts the Spring Boot application.
- Creates the Spring ApplicationContext.
- Performs auto-configuration.
- Starts the embedded server when applicable.

## 11. What is @SpringBootApplication?

- `@SpringBootApplication` is the main annotation used in a Spring Boot application.
- It combines three important annotations.

**1. @SpringBootConfiguration**

- Marks the class as a source of Spring configuration.
- Allows us to define configuration for the application.

**2. @EnableAutoConfiguration**

- Enables automatic configuration based on the dependencies available in the project.
- Reduces the need for manual configuration.

**3. @ComponentScan**

- Scans the current package and its subpackages for Spring components.
- Finds classes annotated with `@Component`, `@Service`, `@Repository`, and `@Controller`.

**Remember:**

```java
@SpringBootApplication =
@SpringBootConfiguration
+ @EnableAutoConfiguration
+ @ComponentScan
```

---

