# Routing in Backend: How Requests Find Their Way Home

## 1. Introduction to Routing

**Routing** is the process of mapping incoming HTTP requests to specific backend handlers (functions, methods, or controllers).

A route generally consists of:
- HTTP Method (GET, POST, PUT, DELETE)
- URL Path (`/users`, `/products`)
- Handler (function or controller method)

**Example:**

| HTTP Method | Route | Purpose |
|---|---|---|
| GET | `/users` | Fetch all users |
| GET | `/users/10` | Fetch user with ID 10 |
| POST | `/users` | Create a new user |
| PUT | `/users/10` | Update user 10 |
| DELETE | `/users/10` | Delete user 10 |

**How routing works:**

1. Client sends an HTTP request.
2. Backend receives the request.
3. Router matches the HTTP method and URL.
4. The corresponding handler is executed.
5. Backend sends an HTTP response.

**Interview Definition:** Routing is the mechanism that directs incoming HTTP requests to the appropriate backend handler based on their HTTP method and URL.

---

## 2. Demonstrating Static Routes

A **static route** is a route whose URL path remains fixed.

It does not contain dynamic values.

**Examples:**
- `/users`
- `/products`
- `/about`
- `/health`

### Spring Boot Example

```java
@RestController
@RequestMapping("/api")
public class UserController {

    @GetMapping("/users")
    public String getUsers() {
        return "Fetching all users";
    }

    @PostMapping("/users")
    public String createUser() {
        return "Creating a new user";
    }

    @GetMapping("/about")
    public String about() {
        return "About our application";
    }
}
```

**Key Points:**
- Static routes have predefined paths.
- Different HTTP methods can use the same URL.
- Commonly used for fixed resources and operations.

---

## 3. Understanding Dynamic Routes

A **dynamic route** contains variable values in its URL.

These values allow the backend to handle requests for different resources using a single route definition.

**Example:**

```text
GET /users/1
GET /users/2
GET /users/100
```

Instead of creating separate routes for every user, we create one dynamic route.

### Spring Boot Example

```java
@GetMapping("/users/{id}")
public String getUser(@PathVariable int id) {
    return "Fetching user with ID: " + id;
}
```

**Request:**

```http
GET /users/25
```

**Response:**

```text
Fetching user with ID: 25
```

**Important Annotation:**

`@PathVariable` extracts a value from the URL path.

**Key Points:**
- Dynamic routes use placeholders.
- Commonly used for IDs and resource identifiers.
- Avoids creating multiple routes for similar operations.

**Interview Definition:** A dynamic route is a route that accepts variable values within its URL path to identify specific resources.

---

## 4. Query Parameters

Query parameters are key-value pairs passed in the URL after a question mark (`?`).

They are commonly used for filtering, sorting, searching and pagination.

**Example:**

```http
GET /products?category=electronics&sort=price&page=2
```

Here:

| Parameter | Value |
|---|---|
| category | electronics |
| sort | price |
| page | 2 |

Multiple parameters are separated using `&`.

### Spring Boot Example

```java
@GetMapping("/products")
public String getProducts(
    @RequestParam String category,
    @RequestParam(defaultValue = "1") int page
) {
    return "Category: " + category + ", Page: " + page;
}
```

**Request:**

```http
GET /products?category=electronics&page=2
```

**Response:**

```text
Category: electronics, Page: 2
```

### Path Parameters vs Query Parameters

| Path Parameters | Query Parameters |
|---|---|
| Identify a resource | Filter or modify results |
| Part of URL path | Added after `?` |
| `/users/10` | `/users?page=2` |
| Spring: `@PathVariable` | Spring: `@RequestParam` |

**Interview Tip:** Use path parameters to identify a resource and query parameters to filter, sort or customize the result.

---

## 5. Nested Routing

Nested routing means organizing routes hierarchically to represent relationships between resources.

**Example:**

```text
/users
/users/10
/users/10/orders
/users/10/orders/501
```

Here:
- `/users` represents users.
- `/users/10` represents a specific user.
- `/users/10/orders` represents orders belonging to that user.
- `/users/10/orders/501` represents a specific order belonging to that user.

### Spring Boot Example

```java
@RestController
@RequestMapping("/users")
public class UserController {

    @GetMapping("/{userId}/orders")
    public String getUserOrders(
        @PathVariable int userId
    ) {
        return "Orders for user: " + userId;
    }

    @GetMapping("/{userId}/orders/{orderId}")
    public String getOrder(
        @PathVariable int userId,
        @PathVariable int orderId
    ) {
        return "Order " + orderId + " for user " + userId;
    }
}
```

**Key Points:**
- Represents parent-child relationships.
- Improves API organization.
- Makes resource relationships clear.
- Avoid unnecessarily deep URL nesting.

---

## 6. API Versioning and Deprecation

API versioning allows developers to introduce changes without breaking existing clients.

Imagine an application has thousands of users consuming API version 1.

You introduce a new response format. Changing the existing API directly could break older applications.

Instead, introduce a new version.

### Example

```text
/api/v1/users
/api/v2/users
```

### Spring Boot Example

```java
@RestController
public class UserController {

    @GetMapping("/api/v1/users")
    public String getUsersV1() {
        return "Users API Version 1";
    }

    @GetMapping("/api/v2/users")
    public String getUsersV2() {
        return "Users API Version 2";
    }
}
```

### Common API Versioning Strategies

| Strategy | Example |
|---|---|
| URI Versioning | `/api/v1/users` |
| Query Parameter | `/api/users?version=1` |
| Header Versioning | `API-Version: 1` |
| Media Type Versioning | `Accept: application/vnd.app.v1+json` |

### What is API Deprecation?

Deprecation means announcing that an API or feature will be discontinued in the future.

It gives developers time to migrate to a newer version.

**Example lifecycle:**

1. API v1 is introduced.
2. API v2 is released.
3. API v1 is marked deprecated.
4. Clients migrate to v2.
5. API v1 is eventually removed.

**Important:** Deprecated does not mean immediately removed. It means the API is still available but should no longer be used for new integrations.

---

## 7. Catch-All Routes

A catch-all route handles requests that do not match any previously defined route.

It is commonly used for:
- Handling unknown endpoints.
- Returning 404 Not Found.
- Fallback routing.
- Frontend single-page application routing.

### Spring Boot Example

```java
@RestController
public class FallbackController {

    @RequestMapping("/**")
    public ResponseEntity<String> handleUnknownRoute() {
        return ResponseEntity
            .status(HttpStatus.NOT_FOUND)
            .body("404 - Route Not Found");
    }
}
```

**Important:** In a real application, a global exception handler or proper fallback configuration is generally preferable to a broad catch-all controller. Avoid allowing fallback routes to swallow legitimate requests.

### 404 vs 405

| Status Code | Meaning |
|---|---|
| 404 Not Found | Requested route/resource does not exist |
| 405 Method Not Allowed | Route exists, but HTTP method is unsupported |

Example:

```http
POST /users/10
```

If `/users/10` supports only GET, the server may return:

```http
405 Method Not Allowed
```

---

## 8. Conclusion

Routing connects incoming HTTP requests to the appropriate backend logic.

### Quick Revision

| Concept | Meaning |
|---|---|
| Routing | Directing requests to handlers |
| Static Routes | Fixed URL paths |
| Dynamic Routes | URL paths containing variables |
| Query Parameters | URL parameters for filtering and customization |
| Nested Routing | Hierarchical resource URLs |
| API Versioning | Maintaining multiple API versions |
| Deprecation | Announcing an API's planned retirement |
| Catch-All Route | Handles unmatched routes |

### Important Interview Questions

1. What is routing in backend development?
2. What is the difference between static and dynamic routes?
3. What is the difference between `@PathVariable` and `@RequestParam`?
4. Can two routes have the same URL but different HTTP methods?
5. What is nested routing?
6. Why is API versioning important?
7. What is API deprecation?
8. What is a catch-all route?
9. What is the difference between 404 and 405?
10. How does Spring Boot map HTTP requests to controller methods?

**Remember:** Routing decides WHERE a request goes. The controller or handler decides WHAT happens when it gets there.
