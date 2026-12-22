# REST API Basics

## 1. What is an API?

- API stands for **Application Programming Interface**.
- It allows two different software applications to communicate with each other.
- It acts as a bridge between applications to exchange data and services.

**Example:** A frontend application sends a request to a backend API to retrieve student information.

## 2. What is a REST API?

- REST stands for **Representational State Transfer**.
- REST is an architectural style used to design APIs.
- REST APIs allow clients and servers to communicate using HTTP.
- They commonly use JSON to exchange data.
- They use HTTP methods such as GET, POST, PUT, PATCH and DELETE to perform operations on resources.

**Example:**

```http
GET /students
```

This request asks the backend to return all students.

## 3. REST Architectural Principles

1. **Client-Server:** Separates frontend and backend responsibilities.
2. **Statelessness:** Every request contains the information needed to process it. The server does not depend on previous requests.
3. **Cacheability:** Responses can be stored and reused when caching is allowed.
4. **Uniform Interface:** Uses consistent URLs and standard HTTP methods to interact with resources.
5. **Layered System:** Allows multiple layers between the client and server.
6. **Code on Demand:** Server can optionally send executable code to the client.

## 4. HTTP and HTTPS

### HTTP
- HTTP stands for **Hypertext Transfer Protocol**.
- It defines how clients and servers exchange information over a network.
- It does not provide encryption by itself.

### HTTPS
- HTTPS stands for **Hypertext Transfer Protocol Secure**.
- It uses TLS to encrypt communication between the client and server.
- It provides secure communication.

| HTTP | HTTPS |
|---|---|
| Not encrypted | Encrypted using TLS |
| Default port: 80 | Default port: 443 |
| Less secure | More secure |

## 5. HTTP Request and Response

### HTTP Request
- A request sent by the client to the server.
- It contains a request line, headers and an optional request body.

**Example:**

```http
GET /students HTTP/1.1
Host: localhost:8080
```

### HTTP Response
- A response sent by the server to the client.
- It contains a status line, headers and an optional response body.

**Example:**

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

### Common HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |

## 6. Headers, Request Body and Response Body

### Headers
- Headers contain additional information about an HTTP request or response.
- They help the client and server understand how to handle the message.

**Common Headers:**
- `Content-Type`: Specifies the format of the message body.
- `Accept`: Specifies the response format preferred by the client.
- `Authorization`: Contains authentication credentials.
- `Host`: Identifies the target host.
- `Cache-Control`: Defines caching instructions.

### Request Body
- Contains data sent from the client to the server.
- Commonly used with POST, PUT and PATCH requests.

**Example:**

```json
{
  "name": "Dhanu",
  "department": "AI & DS"
}
```

### Response Body
- Contains data returned from the server to the client.

**Example:**

```json
{
  "id": 101,
  "name": "Dhanu",
  "department": "AI & DS"
}
```

## 7. JSON

- JSON stands for **JavaScript Object Notation**.
- It is a lightweight data-interchange format.
- It is commonly used to exchange data between frontend and backend applications.

**Example:**

```json
{
  "id": 101,
  "name": "Dhanu",
  "age": 21,
  "active": true
}
```

### JSON Data Types

1. String - `"Dhanu"`
2. Number - `21`
3. Boolean - `true`
4. Null - `null`
5. Object - `{"name": "Dhanu"}`
6. Array - `["Java", "SQL", "Spring Boot"]`

### JSON Conversion

- **Serialization:** Java object to JSON.
- **Deserialization:** JSON to Java object.

Spring Boot commonly uses Jackson to perform these conversions.

## 8. URL, URI and Endpoint

### URI
- URI stands for **Uniform Resource Identifier**.
- It is used to identify a resource.
- A URL is a type of URI.

**Examples:**

```text
https://example.com/students/101
mailto:dhanu@example.com
urn:isbn:9780134685991
```

### URL
- URL stands for **Uniform Resource Locator**.
- It identifies a resource and tells how to locate it.

**Example:**

```text
https://example.com/students/101
```

- `https` - Protocol
- `example.com` - Domain
- `/students/101` - Resource path

### Endpoint
- An endpoint is a specific API access point used to interact with a resource.
- It is commonly identified by an HTTP method and URL path.

**Examples:**

```http
GET /students
GET /students/101
POST /students
DELETE /students/101
```

### URI vs URL

| URI | URL |
|---|---|
| Identifies a resource | Identifies a resource and tells how to locate it |
| Can identify by name or location | Identifies through a location |
| URL is a type of URI | Every URL is a URI |

---

## 9. HTTP Methods

HTTP methods define what action the client wants to perform on a resource.

### GET
- Used to retrieve data from the server.
- Does not modify resource state.
- Safe and idempotent.

```http
GET /students
GET /students/101
```

### POST
- Used to submit data to the server.
- Commonly used to create a new resource.
- Not generally idempotent.

```http
POST /students
```

### PUT
- Used to create or completely replace a resource at a specific URL.
- Usually sends the complete resource representation.
- Idempotent.

```http
PUT /students/101
```

### PATCH
- Used to partially update an existing resource.
- Sends only the fields that need modification.
- Not necessarily idempotent.

```http
PATCH /students/101
```

### DELETE
- Used to delete a resource from the server.
- Idempotent.

```http
DELETE /students/101
```

## 10. PUT vs PATCH

| PUT | PATCH |
|---|---|
| Complete replacement | Partial update |
| Sends complete representation | Sends selected changes |
| Idempotent | Not necessarily idempotent |

**Example:**

Existing student:

```json
{
  "name": "Dhanu",
  "email": "dhanu@example.com",
  "department": "AI & DS"
}
```

PUT request:

```json
{
  "name": "Dhanu Sree",
  "email": "new@example.com",
  "department": "CSE"
}
```

PATCH request:

```json
{
  "email": "new@example.com"
}
```

PUT replaces the resource representation, whereas PATCH changes selected fields.

## 11. Safe and Idempotent Methods

### Safe Method
- A method that does not intend to modify server-side resource state.
- Examples: GET, HEAD and OPTIONS.

### Idempotent Method
- Repeating the same request produces the same intended effect on server-side state as performing it once.
- Examples: GET, PUT and DELETE.

| HTTP Method | Safe | Idempotent |
|---|---|---|
| GET | Yes | Yes |
| POST | No | No (generally) |
| PUT | No | Yes |
| PATCH | No | Depends |
| DELETE | No | Yes |

## 12. CRUD and HTTP Methods

CRUD represents four basic operations performed on data.

| CRUD | Meaning | HTTP Method |
|---|---|---|
| C | Create | POST |
| R | Read | GET |
| U | Update | PUT / PATCH |
| D | Delete | DELETE |

### Student Management API Example

| Operation | Endpoint | Purpose |
|---|---|---|
| Create student | POST /students | Register a student |
| Get students | GET /students | Retrieve all students |
| Get student | GET /students/1 | Retrieve one student |
| Update student | PUT /students/1 | Replace student details |
| Partial update | PATCH /students/1 | Update selected fields |
| Delete student | DELETE /students/1 | Delete a student |

---

## Key Takeaways

- API allows applications to communicate.
- REST is an architectural style for designing APIs.
- HTTP defines client-server communication.
- HTTPS secures communication using TLS.
- HTTP requests and responses are the foundation of REST APIs.
- JSON is commonly used for exchanging data.
- URI identifies a resource; URL tells how to locate it.
- Endpoints provide access to API resources.
- HTTP methods define the operation to perform.
- CRUD represents Create, Read, Update and Delete.