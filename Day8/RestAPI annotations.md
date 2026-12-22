# Spring Boot REST Annotations

## 1. @RestController

### What it is
- `@RestController` is an annotation used to create REST API controller classes.
- It handles HTTP requests and returns data directly to the client.

### Why it is used
- To create REST APIs.
- To send JSON or other response data to the frontend.
- To handle client requests in the backend.

### How it is used
```java
@RestController
@RequestMapping("/students")
public class StudentController {

    @GetMapping
    public String getStudents() {
        return "All Students";
    }
}
```

### Real-world use case
When a student opens a student management application, the frontend sends a request to `/students`. The controller handles the request and returns student information.

---

## 2. @Controller vs @RestController

### What it is
- `@Controller` is used to create Spring MVC controllers, generally for handling web pages.
- `@RestController` is used to create REST API controllers that return data directly.

### Why it is used
- `@Controller`: Used when the application needs to display HTML pages.
- `@RestController`: Used when the backend needs to return JSON or other data to a frontend.

### How it is used

**@Controller**
```java
@Controller
public class HomeController {

    @GetMapping("/home")
    public String home() {
        return "home";
    }
}
```

Here, Spring interprets `home` as a view name.

**@RestController**
```java
@RestController
public class HomeController {

    @GetMapping("/home")
    public String home() {
        return "Welcome to Home";
    }
}
```

Here, the returned string is sent directly in the response body.

### Real-world use case
- Use `@Controller` for a traditional website that renders HTML using Thymeleaf.
- Use `@RestController` for a React or mobile application that communicates with a Spring Boot backend.

**Remember:** `@RestController` combines `@Controller` and `@ResponseBody` behaviour.

---

## 3. @RequestMapping

### What it is
- `@RequestMapping` is an annotation used to map HTTP requests to controller classes or methods.
- It connects a URL to a particular controller or method.

### Why it is used
- To define a common base URL for a controller.
- To map incoming requests to the correct methods.
- To organise API endpoints.

### How it is used

```java
@RestController
@RequestMapping("/students")
public class StudentController {

    @GetMapping
    public String getStudents() {
        return "All Students";
    }

    @PostMapping
    public String createStudent() {
        return "Student Created";
    }
}
```

Here, `/students` is the common base URL.

### Real-world use case
In a student management system, all student-related APIs can be grouped under `/students` instead of repeating the URL in every method.

---

## 4. @GetMapping and @PostMapping

### A. @GetMapping

#### What it is
- `@GetMapping` is used to handle HTTP GET requests.
- It is used to retrieve data from the server.

#### Why it is used
- To fetch information without modifying resource state.
- To display existing records.
- To retrieve a particular resource.

#### How it is used

```java
@GetMapping("/{id}")
public String getStudent(@PathVariable Long id) {
    return "Student ID: " + id;
}
```

#### Real-world use case
When a user opens a student's profile, the frontend sends a GET request to retrieve that student's information.

### B. @PostMapping

#### What it is
- `@PostMapping` is used to handle HTTP POST requests.
- It is commonly used to create new resources.

#### Why it is used
- To submit data to the backend.
- To register new users.
- To create new records.

#### How it is used

```java
@PostMapping
public String createStudent(@RequestBody Student student) {
    return "Student Created: " + student.getName();
}
```

#### Real-world use case
When a new student fills out a registration form, the frontend sends the student's information to the backend using POST.

---

## 5. @PutMapping and @PatchMapping

### A. @PutMapping

#### What it is
- `@PutMapping` is used to handle HTTP PUT requests.
- It is generally used to completely replace an existing resource.

#### Why it is used
- To update the complete information of a resource.
- To replace existing resource data with new data.

#### How it is used

```java
@PutMapping("/{id}")
public String updateStudent(
        @PathVariable Long id,
        @RequestBody Student student) {

    return "Student " + id + " updated";
}
```

#### Real-world use case
When a student updates their complete profile, including name, email and department, the frontend can send a PUT request.

### B. @PatchMapping

#### What it is
- `@PatchMapping` is used to handle HTTP PATCH requests.
- It is used to partially update an existing resource.

#### Why it is used
- To update only selected fields.
- To avoid sending the complete resource when only a few fields need modification.

#### How it is used

```java
@PatchMapping("/{id}")
public String updateStudent(
        @PathVariable Long id,
        @RequestBody Map<String, String> updates) {

    return "Student " + id + " partially updated";
}
```

#### Real-world use case
When a student wants to change only their email address, PATCH can update the email without changing the name or department.

### PUT vs PATCH

| PUT | PATCH |
|---|---|
| Complete replacement | Partial update |
| Usually sends all fields | Sends selected changes |
| Idempotent | Not necessarily idempotent |

---

## 6. @DeleteMapping

### What it is
- `@DeleteMapping` is used to handle HTTP DELETE requests.
- It is used to delete a resource from the server.

### Why it is used
- To remove unwanted records.
- To delete user accounts or products.
- To remove data from the database.

### How it is used

```java
@DeleteMapping("/{id}")
public String deleteStudent(@PathVariable Long id) {
    return "Student " + id + " deleted";
}
```

### Real-world use case
When an administrator wants to remove a student from the student management system, the frontend sends a DELETE request with the student's ID.

---

## 7. @PathVariable

### What it is
- `@PathVariable` is used to extract values from the URL path.
- It allows a controller method to access values passed through the URL.

### Why it is used
- To identify a particular resource.
- To retrieve, update or delete a resource using its ID.
- To access values included in the URL path.

### How it is used

```java
@GetMapping("/students/{id}")
public String getStudent(@PathVariable Long id) {
    return "Student ID: " + id;
}
```

**Request:**
```http
GET /students/101
```

Here, `101` is extracted and stored in the `id` variable.

### Real-world use case
When a user clicks on a particular student's profile, the student's ID is passed through the URL to retrieve their information.

---

## 8. @RequestParam

### What it is
- `@RequestParam` is used to extract query parameters from a URL.
- Query parameters are generally passed after the `?` symbol.

### Why it is used
- To search for records.
- To filter and sort data.
- To implement pagination.
- To pass optional information through the URL.

### How it is used

```java
@GetMapping("/students")
public String getStudents(
        @RequestParam String department) {

    return "Department: " + department;
}
```

**Request:**
```http
GET /students?department=CSE
```

The value `CSE` is extracted and stored in the department variable.

Optional parameter:

```java
@RequestParam(required = false) String department
```

Default value:

```java
@RequestParam(defaultValue = "CSE") String department
```

### Real-world use case
When an administrator wants to see only CSE students, they can filter the student list using a department query parameter.

---

## 9. @RequestBody

### What it is
- `@RequestBody` is used to receive data from the HTTP request body.
- It converts incoming JSON data into a Java object using an HTTP message converter, commonly Jackson.

### Why it is used
- To receive structured data from the frontend.
- To handle registration and update requests.
- To convert JSON data into Java objects.

### How it is used

```java
@PostMapping("/students")
public String createStudent(@RequestBody Student student) {
    return "Student Name: " + student.getName();
}
```

**Request body:**
```json
{
    "name": "Dhanu",
    "email": "dhanu@example.com",
    "department": "AI & DS"
}
```

Spring Boot converts this JSON into a Student object.

### Real-world use case
When a student submits a registration form, the frontend sends their details as JSON. `@RequestBody` receives the data in the backend.

---

## 10. @ResponseBody

### What it is
- `@ResponseBody` is used to return a method's result directly in the HTTP response body.
- It prevents Spring from treating the returned value as a view name.

### Why it is used
- To return data directly to the client.
- To return JSON or plain text instead of rendering an HTML page.
- To send Java objects as JSON responses.

### How it is used

```java
@Controller
public class StudentController {

    @GetMapping("/students")
    @ResponseBody
    public String getStudents() {
        return "All Students";
    }
}
```

### Real-world use case
When a traditional Spring MVC controller needs to return student information directly instead of displaying an HTML page, `@ResponseBody` can be used.

**Remember:** `@RestController` already provides `@ResponseBody` behaviour, so you don't need to add it separately to every method.

---

## 11. ResponseEntity

### What it is
- `ResponseEntity` is a Spring class used to represent and control an HTTP response.
- It allows the developer to specify the response body, HTTP status code and headers.

### Why it is used
- To return appropriate HTTP status codes.
- To control the response body.
- To add custom HTTP headers.
- To handle successful and unsuccessful API responses.

### How it is used

**Example 1: Successful response**

```java
@GetMapping("/students")
public ResponseEntity<String> getStudents() {

    return ResponseEntity.ok("All Students");
}
```

Returns `200 OK`.

**Example 2: Created response**

```java
@PostMapping("/students")
public ResponseEntity<String> createStudent() {

    return ResponseEntity
            .status(HttpStatus.CREATED)
            .body("Student created successfully");
}
```

Returns `201 Created`.

**Example 3: Not found response**

```java
@GetMapping("/students/{id}")
public ResponseEntity<String> getStudent(
        @PathVariable Long id) {

    if (id == 101) {
        return ResponseEntity.ok("Student found");
    }

    return ResponseEntity.notFound().build();
}
```

Returns `404 Not Found` when the student does not exist.

### Real-world use case
When a user requests a student profile, the backend checks whether the student exists. If found, it returns 200 OK with the student information. Otherwise, it returns 404 Not Found.

---

# Quick Revision

| Annotation | Main Purpose |
|---|---|
| `@RestController` | Creates REST API controller |
| `@Controller` | Creates MVC controller |
| `@RequestMapping` | Maps request URLs |
| `@GetMapping` | Retrieves data |
| `@PostMapping` | Creates resources |
| `@PutMapping` | Replaces resources |
| `@PatchMapping` | Partially updates resources |
| `@DeleteMapping` | Deletes resources |
| `@PathVariable` | Extracts URL path values |
| `@RequestParam` | Extracts query parameters |
| `@RequestBody` | Receives request data |
| `@ResponseBody` | Returns data directly |
| `ResponseEntity` | Controls HTTP responses |

# Important Differences

### @PathVariable vs @RequestParam

- `@PathVariable`: Gets values from the URL path.
- `@RequestParam`: Gets values from query parameters.

### @RequestBody vs @ResponseBody

- `@RequestBody`: Receives data from the client.
- `@ResponseBody`: Returns data directly to the client.

### @Controller vs @RestController

- `@Controller`: Generally returns web page views.
- `@RestController`: Returns response data directly.

### @RestController vs ResponseEntity

- `@RestController`: Defines a REST controller class.
- `ResponseEntity`: Controls the HTTP response.

---

## Key Takeaway

Spring Boot REST annotations make it easier to handle HTTP requests, extract incoming data, execute backend operations and return appropriate responses to clients.