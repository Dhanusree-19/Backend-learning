# 5. Request and Response Handling

## 1. Handling Request Data

### What it is
Handling request data means receiving information sent by a client (frontend or mobile application) to the Spring Boot backend through an HTTP request.

### Why it is used
- To receive user information.
- To create new records.
- To update existing records.
- To search and filter data.

### How it is used
Spring Boot provides different annotations to receive request data:

- `@RequestBody` – Receives data from the HTTP request body, usually JSON.
- `@PathVariable` – Extracts values from the URL path.
- `@RequestParam` – Extracts values from URL query parameters.

Example:

```java
@PostMapping("/students")
public String addStudent(@RequestBody Student student) {
    return "Student added: " + student.getName();
}
```

JSON request:

```json
{
  "name": "Dhanu",
  "department": "AI&DS"
}
```

### Real-world use case
In a student registration application, the frontend sends student details to the backend. Spring Boot receives the details using `@RequestBody`.

---

## 2. Custom Response Objects

### What it is
A custom response object is a Java class created to define the structure of the response sent by an API to the client.

### Why it is used
- To send meaningful responses.
- To maintain a consistent response format.
- To include messages, status information and data.
- To make frontend integration easier.

### How it is used
Create a Java class with the required response fields and return its object from the controller.

Example:

```java
public class ApiResponse {

    private String message;
    private boolean success;
    private Object data;

    public ApiResponse(String message,
                       boolean success,
                       Object data) {
        this.message = message;
        this.success = success;
        this.data = data;
    }

    // Getters and Setters
}
```

Controller:

```java
@PostMapping("/students")
public ApiResponse addStudent(
        @RequestBody Student student) {

    return new ApiResponse(
        "Student added successfully",
        true,
        student
    );
}
```

### Real-world use case
In a banking application, after a successful money transfer, the API can return a message, transaction status and transaction details in one response.

---

## 3. Returning JSON

### What it is
JSON (JavaScript Object Notation) is a lightweight data format used to exchange information between applications. It stores data using key-value pairs.

### Why it is used
- Easy to read and understand.
- Lightweight and widely supported.
- Allows frontend and backend applications to exchange data.
- Supported by many programming languages.

### How it is used
In Spring Boot, returning a Java object from a `@RestController` automatically produces JSON in a typical REST API.

Example:

```java
@GetMapping("/student")
public Student getStudent() {

    Student student = new Student();

    student.setName("Dhanu");
    student.setDepartment("AI&DS");

    return student;
}
```

JSON response:

```json
{
  "name": "Dhanu",
  "department": "AI&DS"
}
```

### Real-world use case
In an e-commerce application, the backend returns product details in JSON so the frontend can display the product name, price and description.

---

## 4. Returning Lists and Objects

### What it is
Spring Boot allows us to return a single Java object or a collection of Java objects as an API response.

- Object – Returns one record.
- List – Returns multiple records.

### Why it is used
- To retrieve a particular record.
- To display multiple records.
- To send structured data to the frontend.

### How it is used

**A. Returning a single object**

```java
@GetMapping("/students/{id}")
public Student getStudent() {

    Student student = new Student();
    student.setName("Dhanu");

    return student;
}
```

**B. Returning a list of objects**

```java
@GetMapping("/students")
public List<Student> getStudents() {

    List<Student> students = new ArrayList<>();

    students.add(new Student("Dhanu", "AI&DS"));
    students.add(new Student("Arun", "CSE"));

    return students;
}
```

The list is returned as a JSON array.

### Real-world use case
In a student management system:
- `GET /students/101` returns one student's details.
- `GET /students` returns the list of all students.

---

## 5. Optional Parameters

### What it is
Optional parameters are request parameters that a client can send when needed but are not compulsory.

### Why it is used
- To make APIs flexible.
- To support optional search and filtering.
- To avoid forcing clients to send unnecessary information.
- To provide default values when parameters are missing.

### How it is used

**A. Using `required = false`**

```java
@GetMapping("/students")
public String getStudents(
        @RequestParam(required = false)
        String department) {

    if (department == null) {
        return "Showing all students";
    }

    return "Department: " + department;
}
```

**B. Using `defaultValue`**

```java
@GetMapping("/students")
public String getStudents(
        @RequestParam(defaultValue = "10")
        int limit) {

    return "Limit: " + limit;
}
```

If the client does not provide a limit, the default value `10` is used.

### Real-world use case
In an online shopping application, users can filter products by category. If no category is provided, the API can return all products.

---

## 6. Content Types

### What it is
Content Type specifies the format of data being sent in an HTTP request or response. It is communicated through the HTTP `Content-Type` header.

### Why it is used
- To identify the format of incoming data.
- To tell the client the format of outgoing data.
- To help applications process data correctly.

### How it is used

Common content types:

| Content Type | Purpose |
|---|---|
| `application/json` | JSON data |
| `text/plain` | Plain text |
| `text/html` | HTML content |
| `application/xml` | XML data |
| `multipart/form-data` | File uploads and form data |

**A. `consumes`**

Specifies the type of data an API accepts.

```java
@PostMapping(
    value = "/students",
    consumes = "application/json"
)
public String addStudent(
        @RequestBody Student student) {

    return "Student added";
}
```

**B. `produces`**

Specifies the type of data an API returns.

```java
@GetMapping(
    value = "/students",
    produces = "application/json"
)
public Student getStudent() {
    return new Student("Dhanu", "AI&DS");
}
```

### Real-world use case
In a profile management application, the backend receives JSON when updating user details and may receive `multipart/form-data` when uploading a profile picture.

---

## 7. Jackson Serialization and Deserialization

### What it is
Jackson is a Java library used to convert Java objects into JSON and JSON into Java objects.

- Serialization – Java object to JSON.
- Deserialization – JSON to Java object.

### Why it is used
- To convert Java objects into JSON responses.
- To convert incoming JSON into Java objects.
- To simplify frontend-backend communication.
- To avoid manual data conversion.

### How it is used

**A. Serialization**

Serialization converts a Java object into JSON.

Example:

```java
Student student = new Student();

student.setName("Dhanu");
student.setDepartment("AI&DS");
```

When returned from a REST controller, Jackson converts the object into:

```json
{
  "name": "Dhanu",
  "department": "AI&DS"
}
```

**B. Deserialization**

Deserialization converts JSON into a Java object.

Example:

```java
@PostMapping("/students")
public String addStudent(
        @RequestBody Student student) {

    return student.getName();
}
```

When the client sends JSON, Jackson converts it into a Student object.

**Useful Jackson annotations:**

- `@JsonProperty` – Customizes a JSON property name.
- `@JsonIgnore` – Excludes a property from JSON processing.

### Real-world use case
In a student registration application, Jackson converts the registration form's JSON data into a Java object. After processing, it converts the Java object into JSON for the response.

---

## Quick Revision

| Topic | Main concept |
|---|---|
| Handling Request Data | Receiving data from the client |
| Custom Response Objects | Defining a structured API response |
| Returning JSON | Sending data in JSON format |
| Returning Lists and Objects | Returning one or multiple records |
| Optional Parameters | Allowing parameters to be optional |
| Content Types | Specifying the format of data |
| Jackson | Converting Java objects and JSON |

## Important Differences to Remember

1. **Request vs Response:** Request is sent by the client; response is sent by the server.
2. **Serialization vs Deserialization:** Java object to JSON; JSON to Java object.
3. **Consumes vs Produces:** Consumes accepts data; produces returns data.
4. **Object vs List:** Object represents one record; List represents multiple records.
5. **Required false vs Default Value:** The first allows a missing value; the second supplies a fallback value.