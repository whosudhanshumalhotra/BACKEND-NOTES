# Understanding HTTP for Backend Engineers

> A complete guide to understanding HTTP, its architecture, communication mechanisms, security, and practical implementation.

---

## Table of Contents

- [1. Introduction to HTTP](#1-introduction-to-http)
- [2. Evolution of HTTP](#2-evolution-of-http)
- [3. HTTP Messages](#3-http-messages)
- [4. Why Do We Need HTTP Headers?](#4-why-do-we-need-http-headers)
- [5. Types of HTTP Headers](#5-types-of-http-headers)
- [6. HTTP Methods](#6-http-methods)
- [7. Idempotent vs Non-Idempotent](#7-idempotent-vs-non-idempotent)
- [8. OPTIONS Method and CORS Workflow](#8-options-method-and-cors-workflow)
- [9. CORS Demo with Burp Suite](#9-cors-demo-with-burp-suite)
- [10. HTTP Response Status Codes](#10-http-response-status-codes)
- [11. Response Status Codes Demo](#11-response-status-codes-demo)
- [12. HTTP Caching](#12-http-caching)
- [13. HTTP Content Negotiation](#13-http-content-negotiation)
- [14. HTTP Compression](#14-http-compression)
- [15. Persistent Connections and Keep-Alive](#15-persistent-connections-and-keep-alive)
- [16. Multiple Data and Chunked Transfer](#16-multiple-data-and-chunked-transfer)
- [17. SSL, TLS and HTTPS](#17-ssl-tls-and-https)
- [18. Interview Questions](#18-interview-questions)
- [19. Quick Revision](#19-quick-revision)

---

# 1. Introduction to HTTP

## What is HTTP?

HTTP stands for **Hypertext Transfer Protocol**.

HTTP is an application-layer protocol used for communication between clients and servers over a network.

It defines how clients send requests and how servers return responses.

### Simple Example

When you open a website:

1. You enter a URL in your browser.
2. The browser sends an HTTP request to the server.
3. The server processes the request.
4. The server sends an HTTP response.
5. The browser displays the result.

### How HTTP Works

```text
       CLIENT                         SERVER
         |                              |
         |-------- HTTP Request ------->|
         |                              |
         |                        Process Request
         |                              |
         |<------- HTTP Response -------|
         |                              |
      Display Result                 Send Data
```

### Why Do We Need HTTP?

- Enables communication between clients and servers.
- Provides a standard format for exchanging data.
- Supports web pages, APIs, images, videos and files.
- Defines methods for performing operations.
- Provides status codes to communicate results.
- Supports authentication, caching and content negotiation.
- Works across different programming languages and platforms.

### Why Is HTTP Important for Backend Developers?

Backend developers build services that receive requests, execute business logic, interact with databases and return responses.

Understanding HTTP helps developers:

- Design REST APIs.
- Handle client requests.
- Debug API errors.
- Implement authentication and authorization.
- Improve application performance.
- Understand browser-server communication.
- Secure backend applications.

### How Does the Frontend Communicate with the Backend?

The frontend usually communicates with the backend through HTTP-based APIs.

Example:

```javascript
fetch("https://api.example.com/users")
  .then(response => response.json())
  .then(data => console.log(data));
```

The backend receives the request, fetches the required data and returns a response.

**Interview Answer:**

HTTP is an application-layer protocol that enables communication between clients and servers through a request-response model. It defines how data is requested, transferred and interpreted over a network.

---

# 2. Evolution of HTTP

HTTP has evolved to improve performance, security and communication efficiency.

| Version | Key Features |
|---|---|
| HTTP/0.9 | Basic GET requests, HTML-only responses |
| HTTP/1.0 | Headers, status codes, multiple methods |
| HTTP/1.1 | Persistent connections, chunked transfer, Host header |
| HTTP/2 | Binary framing, multiplexing, header compression |
| HTTP/3 | QUIC transport over UDP, improved connection establishment |

## HTTP/0.9

- First version of HTTP.
- Supported only GET requests.
- No headers or status codes.
- Returned basic HTML documents.
- One request generally required one connection.

## HTTP/1.0

Introduced several important features:

- HTTP headers.
- Status codes.
- POST and HEAD methods.
- Different content types.
- Basic metadata about requests and responses.

A connection was generally closed after each response.

## HTTP/1.1

Introduced major improvements:

- Persistent connections by default.
- Host header for virtual hosting.
- Chunked transfer encoding.
- Improved caching.
- Additional HTTP methods.
- Better connection reuse.

## HTTP/2

Introduced performance improvements:

- Binary framing.
- Multiplexing.
- Header compression using HPACK.
- Stream prioritization.
- Multiple requests over a single TCP connection.

**Multiplexing:** Multiple HTTP streams can share a single connection without waiting for each request to finish sequentially.

## HTTP/3

HTTP/3 uses QUIC instead of TCP.

Important features:

- Uses UDP as its underlying transport.
- Faster connection establishment in many situations.
- Built-in TLS 1.3 integration.
- Independent streams reduce transport-level head-of-line blocking.
- Better connection migration when network conditions change.

### HTTP/2 vs HTTP/3

| Feature | HTTP/2 | HTTP/3 |
|---|---|---|
| Transport | TCP | QUIC over UDP |
| Security | Usually TLS | TLS 1.3 integrated into QUIC |
| Multiplexing | Yes | Yes |
| Head-of-line blocking | TCP-level blocking possible | Avoids cross-stream TCP blocking |
| Header compression | HPACK | QPACK |

**Interview Answer:**

HTTP evolved from a simple document-transfer protocol into a high-performance communication protocol. HTTP/1.1 introduced persistent connections, HTTP/2 introduced multiplexing and HTTP/3 introduced QUIC-based transport.

---

# 3. HTTP Messages

HTTP communication consists of two main message types:

1. HTTP Request
2. HTTP Response

## A. HTTP Request

An HTTP request is sent by the client to the server to request a resource or perform an operation.

### Structure

```http
GET /users/101 HTTP/1.1
Host: api.example.com
Accept: application/json
Authorization: Bearer token123

```

Components:

| Component | Meaning |
|---|---|
| Method | GET |
| Request Target | /users/101 |
| HTTP Version | HTTP/1.1 |
| Headers | Additional request information |
| Body | Optional data sent to server |

### Example POST Request

```http
POST /users HTTP/1.1
Host: api.example.com
Content-Type: application/json
Accept: application/json

{
  "name": "Sudhanshu",
  "email": "sudhanshu@example.com"
}
```

## B. HTTP Response

An HTTP response is sent by the server after processing a request.

### Structure

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-cache

{
  "id": 101,
  "name": "Sudhanshu"
}
```

Components:

| Component | Meaning |
|---|---|
| HTTP Version | HTTP/1.1 |
| Status Code | 200 |
| Reason Phrase | OK |
| Headers | Response metadata |
| Body | Actual response data |

### Request-Response Flow

```text
Client
  |
  | HTTP Request
  v
Web Server
  |
  v
Backend Application
  |
  v
Business Logic
  |
  v
Database
  |
  v
Backend Application
  |
  | HTTP Response
  v
Client
```

**Important:** HTTP messages have different wire formats across versions. The textual examples above represent HTTP/1.1.

---

# 4. Why Do We Need HTTP Headers?

HTTP headers provide additional information about HTTP requests and responses.

They communicate metadata that helps clients and servers understand how to process, transfer and interpret data.

### Example Without Headers

```http
GET /users HTTP/1.1
```

The server knows which resource is requested, but has little information about the client's preferences or authentication.

### Example With Headers

```http
GET /users HTTP/1.1
Host: api.example.com
Accept: application/json
Authorization: Bearer token123
User-Agent: Chrome
```

Now the server receives additional information.

### Why Headers Are Important

- Identify the requested host.
- Specify accepted data formats.
- Provide authentication credentials.
- Control caching.
- Define content type.
- Support compression.
- Provide security-related policies.
- Manage connection behavior.

**Interview Answer:**

HTTP headers carry metadata about requests and responses. They help clients and servers negotiate content formats, handle authentication, manage caching, control connections and process data correctly.

---

# 5. Types of HTTP Headers

HTTP headers can be understood through four traditional categories.

## 1. General Headers

Provide information applicable to the overall HTTP message.

Examples:

- Cache-Control
- Connection
- Date
- Via

## 2. Request Headers

Provide additional information about the client request.

Examples:

| Header | Purpose |
|---|---|
| Host | Identifies the target host |
| User-Agent | Identifies the client software |
| Accept | Specifies acceptable response formats |
| Authorization | Provides authentication credentials |
| Cookie | Sends cookies to the server |
| Origin | Identifies the request's origin |
| Referer | Indicates the referring URL |
| Accept-Encoding | Specifies supported compression formats |

## 3. Response Headers

Provide additional information about the server response.

Examples:

| Header | Purpose |
|---|---|
| Server | Identifies server software |
| Set-Cookie | Sends cookies to the client |
| Location | Specifies redirect destination |
| WWW-Authenticate | Indicates authentication requirements |
| Access-Control-Allow-Origin | Defines permitted CORS origins |
| Retry-After | Indicates when to retry |

## 4. Representation Headers

Describe the representation of the resource being transferred.

Examples:

| Header | Purpose |
|---|---|
| Content-Type | Describes the media type |
| Content-Length | Describes the message body size in bytes |
| Content-Encoding | Describes applied content encoding |
| Content-Language | Describes the language |
| Content-Disposition | Suggests inline display or download |

**Note:** These are useful conceptual categories. Modern HTTP specifications distinguish message context and representation metadata more precisely.

### Example

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Encoding: gzip
Cache-Control: max-age=3600
Content-Length: 120

{"message":"Success"}
```

---

# 6. HTTP Methods

HTTP methods define the intended action to be performed on a resource.

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve data | Get user details |
| POST | Submit data or trigger processing | Create an order |
| PUT | Replace a resource | Update complete user |
| PATCH | Partially update a resource | Update email |
| DELETE | Delete a resource | Delete user |
| HEAD | Retrieve headers without response body | Check resource metadata |
| OPTIONS | Discover communication options | CORS preflight |
| TRACE | Diagnostic loop-back | Test request path |
| CONNECT | Establish a tunnel | HTTPS proxy tunnel |

## GET

Used to retrieve information.

```http
GET /users/101 HTTP/1.1
Host: api.example.com
```

Example response:

```json
{
  "id": 101,
  "name": "Sudhanshu"
}
```

GET should not cause an intentional change to server state.

## POST

Used to submit data for processing.

```http
POST /users HTTP/1.1
Content-Type: application/json

{
  "name": "Sudhanshu"
}
```

Often used to create resources.

## PUT

Used to create or replace the target resource with the supplied representation.

```http
PUT /users/101 HTTP/1.1
Content-Type: application/json

{
  "name": "Sudhanshu",
  "email": "new@example.com"
}
```

## PATCH

Used to partially modify a resource.

```http
PATCH /users/101 HTTP/1.1
Content-Type: application/json

{
  "email": "updated@example.com"
}
```

## DELETE

Used to remove a resource.

```http
DELETE /users/101 HTTP/1.1
```

## HEAD

Similar to GET, but the server does not return response content.

```http
HEAD /users/101 HTTP/1.1
```

Useful for checking resource availability and metadata.

## OPTIONS

Used to discover communication options supported by a server or resource.

```http
OPTIONS /users HTTP/1.1
Host: api.example.com
```

Possible response:

```http
HTTP/1.1 204 No Content
Allow: GET, POST, PUT, DELETE, OPTIONS
```

## CONNECT

Used to establish a tunnel through a proxy, commonly for HTTPS.

## TRACE

Used for diagnostic purposes to reflect the received request. It is commonly disabled for security reasons.

---

# 7. Idempotent vs Non-Idempotent

Idempotency describes whether performing the same operation multiple times has the same intended effect on server state as performing it once.

## Idempotent Methods

Repeated requests produce the same intended server state.

Examples:

- GET
- HEAD
- PUT
- DELETE
- OPTIONS
- TRACE

## Non-Idempotent Methods

Repeated requests may produce additional effects.

Examples:

- POST
- PATCH (not inherently idempotent; depends on the operation)

### Example: PUT

```http
PUT /users/101
Content-Type: application/json

{
  "name": "Rahul"
}
```

Sending this request five times should leave the user with the same final representation.

### Example: POST

```http
POST /orders
Content-Type: application/json

{
  "productId": 10,
  "quantity": 1
}
```

Sending this request five times could create five separate orders.

### Comparison

| Feature | Idempotent | Non-idempotent |
|---|---|---|
| Repeated requests | Same intended state | May create additional effects |
| Example | PUT | POST |
| Retry safety | Generally safer | Requires additional care |
| Duplicate operations | Depends on implementation | More likely |

### Real-World Example

Imagine a payment API.

If a user clicks the payment button twice, two payment requests might be processed.

To prevent duplicate payments, backend developers can implement an **Idempotency Key**.

```http
POST /payments
Idempotency-Key: payment-12345
Content-Type: application/json

{
  "amount": 1000
}
```

The backend stores the key and associates it with the original operation's result.

A repeated request with the same key can return the existing result rather than creating another payment.

**Interview Answer:**

An idempotent operation produces the same intended server state regardless of how many times it is executed. PUT and DELETE are idempotent, whereas POST is generally non-idempotent.

---

# 8. OPTIONS Method and CORS Workflow

## What is CORS?

CORS stands for Cross-Origin Resource Sharing.

It is a browser-enforced security mechanism that controls whether a web page from one origin can access resources from another origin.

### What Is an Origin?

An origin consists of:

1. Scheme
2. Host
3. Port

Example:

```text
https://example.com:443
```

These are different origins:

```text
http://example.com
https://example.com
https://api.example.com
https://example.com:8080
```

### Why Do We Need CORS?

Browsers implement the Same-Origin Policy (SOP).

It restricts JavaScript running on one origin from reading resources from another origin unless permission is granted.

CORS allows servers to explicitly permit cross-origin access.

### Simple CORS Request

Frontend:

```text
http://localhost:3000
```

Backend:

```text
http://localhost:8080
```

Frontend sends:

```http
GET /users HTTP/1.1
Host: localhost:8080
Origin: http://localhost:3000
```

Backend responds:

```http
HTTP/1.1 200 OK
Access-Control-Allow-Origin: http://localhost:3000
Content-Type: application/json
```

The browser checks the CORS response headers before allowing JavaScript to access the response.

## What Is a Preflight Request?

A preflight request is an OPTIONS request automatically sent by the browser before certain cross-origin requests.

It checks whether the server allows the actual request.

### When Is Preflight Required?

Examples include:

- Using methods such as PUT, PATCH or DELETE.
- Sending certain non-safelisted request headers.
- Using Content-Type: application/json.

### CORS Preflight Workflow

```text
Frontend Browser
       |
       | OPTIONS Preflight
       | Origin
       | Access-Control-Request-Method
       | Access-Control-Request-Headers
       v
Backend Server
       |
       | CORS Permission Response
       | Access-Control-Allow-Origin
       | Access-Control-Allow-Methods
       | Access-Control-Allow-Headers
       v
Browser Checks Permission
       |
       | If Allowed
       v
Actual HTTP Request
       |
       v
Backend Response
```

### Preflight Request Example

```http
OPTIONS /users/101 HTTP/1.1
Host: localhost:8080
Origin: http://localhost:3000
Access-Control-Request-Method: PUT
Access-Control-Request-Headers: content-type,authorization
```

### Preflight Response Example

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: http://localhost:3000
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Max-Age: 3600
```

The browser can now send the actual PUT request if the preflight checks pass.

### Important CORS Headers

| Header | Purpose |
|---|---|
| Origin | Identifies requesting origin |
| Access-Control-Allow-Origin | Permitted origin |
| Access-Control-Allow-Methods | Permitted methods |
| Access-Control-Allow-Headers | Permitted request headers |
| Access-Control-Allow-Credentials | Allows credentialed CORS requests |
| Access-Control-Max-Age | Controls preflight cache duration |
| Access-Control-Expose-Headers | Headers JavaScript can access |

### Important Interview Points

- CORS is enforced by browsers, not a general server-to-server restriction.
- OPTIONS is commonly used for preflight requests.
- Not every cross-origin request requires preflight.
- CORS is not an authentication mechanism.
- CORS does not replace CSRF protection.
- Wildcard origin `*` cannot be used with credentialed CORS requests.

---

# 9. CORS Demo with Burp Suite

## Objective

Inspect HTTP requests and responses to understand CORS behavior.

### Step 1: Open Burp Suite

Install Burp Suite Community Edition.

Open the browser configured through Burp Suite.

### Step 2: Start a Local Frontend and Backend

Frontend:

```text
http://localhost:3000
```

Backend:

```text
http://localhost:8080
```

### Step 3: Send a Cross-Origin Request

```javascript
fetch("http://localhost:8080/users/101", {
  method: "PUT",
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    name: "Sudhanshu"
  })
});
```

### Step 4: Intercept the Request

In Burp Suite:

1. Open Proxy.
2. Enable interception.
3. Send the request from the frontend.
4. Inspect the OPTIONS request.
5. Observe Origin and Access-Control-Request-Method.
6. Forward the request.
7. Inspect the preflight response.
8. Inspect the actual PUT request.

### Step 5: Experiment

Change the backend CORS configuration.

Test:

- Allowed origin.
- Disallowed origin.
- Allowed HTTP method.
- Disallowed HTTP method.
- Allowed headers.
- Disallowed headers.

Observe the browser's CORS error and the HTTP responses.

**Important:** Burp can inspect the traffic, but the browser performs the CORS enforcement. Sending an OPTIONS request manually does not reproduce all browser CORS behavior.

---

# 10. HTTP Response Status Codes

HTTP status codes communicate the result of a client's request.

There are five major categories.

| Category | Meaning |
|---|---|
| 1xx | Informational |
| 2xx | Successful |
| 3xx | Redirection |
| 4xx | Client Error |
| 5xx | Server Error |

## 1xx: Informational

The request has been received and the process is continuing.

| Code | Meaning |
|---|---|
| 100 | Continue |
| 101 | Switching Protocols |
| 102 | Processing |
| 103 | Early Hints |

## 2xx: Success

The request was successfully received, understood and accepted.

| Code | Meaning | Common Usage |
|---|---|---|
| 200 | OK | Successful GET |
| 201 | Created | Resource created |
| 202 | Accepted | Processing accepted |
| 204 | No Content | Successful operation without response body |
| 206 | Partial Content | Partial resource delivery |

## 3xx: Redirection

Additional action is required to complete the request.

| Code | Meaning |
|---|---|
| 301 | Moved Permanently |
| 302 | Found |
| 303 | See Other |
| 304 | Not Modified |
| 307 | Temporary Redirect |
| 308 | Permanent Redirect |

## 4xx: Client Error

The request contains an issue or cannot be fulfilled due to a client-side condition.

| Code | Meaning | Example |
|---|---|---|
| 400 | Bad Request | Invalid request data |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | Insufficient permission |
| 404 | Not Found | Resource does not exist |
| 405 | Method Not Allowed | Unsupported HTTP method |
| 408 | Request Timeout | Request took too long |
| 409 | Conflict | Resource state conflict |
| 410 | Gone | Resource permanently unavailable |
| 413 | Content Too Large | Request body too large |
| 415 | Unsupported Media Type | Unsupported content type |
| 422 | Unprocessable Content | Semantically invalid content |
| 429 | Too Many Requests | Rate limit exceeded |

## 5xx: Server Error

The server failed to fulfill a valid request.

| Code | Meaning |
|---|---|
| 500 | Internal Server Error |
| 501 | Not Implemented |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

### Important Interview Differences

**401 vs 403**

- 401: Authentication is missing or invalid.
- 403: The server refuses the request, commonly because the user lacks permission.

**400 vs 422**

- 400: The server cannot process the request because it is malformed or invalid.
- 422: The content is syntactically understood but contains semantically invalid instructions or data.

**500 vs 502**

- 500: Error occurred within the responding server.
- 502: A gateway or proxy received an invalid response from an upstream server.

**301 vs 302**

- 301: Permanent redirect.
- 302: Temporary redirect.

**Interview Answer:**

HTTP status codes indicate the outcome of an HTTP request. They are divided into five categories: informational, success, redirection, client errors and server errors.

---

# 11. Response Status Codes Demo

Use Postman or curl to test different HTTP responses.

### Test 200 OK

```bash
curl -i https://httpbin.org/status/200
```

### Test 201 Created

```bash
curl -i https://httpbin.org/status/201
```

### Test 204 No Content

```bash
curl -i https://httpbin.org/status/204
```

### Test 301 Redirect

```bash
curl -i https://httpbin.org/status/301
```

### Test 400 Bad Request

```bash
curl -i https://httpbin.org/status/400
```

### Test 401 Unauthorized

```bash
curl -i https://httpbin.org/status/401
```

### Test 403 Forbidden

```bash
curl -i https://httpbin.org/status/403
```

### Test 404 Not Found

```bash
curl -i https://httpbin.org/status/404
```

### Test 500 Internal Server Error

```bash
curl -i https://httpbin.org/status/500
```

### What Should You Observe?

- Status code.
- Response headers.
- Response body.
- Redirect behavior.
- Differences between client and server errors.

---

# 12. HTTP Caching

## What Is HTTP Caching?

HTTP caching is a mechanism that stores copies of responses so they can be reused instead of repeatedly requesting the same data from the server.

### Why Do We Need Caching?

- Reduces server workload.
- Improves response time.
- Reduces network traffic.
- Saves bandwidth.
- Improves application scalability.

### How HTTP Caching Works

```text
Client
  |
  | Request
  v
Cache
  |
  | Is response fresh?
  |
  | YES                 | NO
  v                     v
Return Cached Data    Contact Server
                        |
                        v
                    Store Response
                        |
                        v
                    Return Response
```

## Important Cache Headers

| Header | Purpose |
|---|---|
| Cache-Control | Defines caching rules |
| Expires | Specifies expiration date |
| ETag | Identifies a resource representation |
| Last-Modified | Indicates last modification time |
| If-None-Match | Sends a previously received ETag |
| If-Modified-Since | Checks modification since a date |
| Vary | Defines request headers that affect cache selection |

### Cache-Control

Example:

```http
Cache-Control: max-age=3600
```

The response can be reused as fresh for 3600 seconds.

### Common Cache-Control Directives

| Directive | Meaning |
|---|---|
| public | May be stored by shared caches |
| private | Intended for private caches |
| no-cache | Requires validation before reuse |
| no-store | Must not be stored |
| max-age | Maximum freshness lifetime |
| must-revalidate | Requires validation when stale |

**Important Difference:**

- `no-cache` does not mean no storage. It means validation is required before reuse.
- `no-store` means caches must not store the response.

### ETag Example

Server response:

```http
HTTP/1.1 200 OK
ETag: "abc123"
Cache-Control: no-cache

{
  "name": "Sudhanshu"
}
```

Client's next request:

```http
GET /users/101 HTTP/1.1
If-None-Match: "abc123"
```

If the representation has not changed:

```http
HTTP/1.1 304 Not Modified
ETag: "abc123"
```

The browser can reuse its cached representation.

### Two Important Types of Caching

1. Browser caching: Stores responses in the browser.
2. Shared caching: Stores responses in intermediaries such as CDNs and proxy caches.

---

# 13. HTTP Content Negotiation

## What Is Content Negotiation?

Content negotiation is the process through which a client and server determine the most suitable representation of a resource.

For example, the same resource may be available in JSON or XML.

### Why Do We Need It?

Different clients may prefer different data formats, languages or encodings.

### Types of Content Negotiation

#### 1. Media Type Negotiation

Uses the Accept header.

Request:

```http
GET /users/101 HTTP/1.1
Accept: application/json
```

Response:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "name": "Sudhanshu"
}
```

#### 2. Language Negotiation

Uses Accept-Language.

```http
Accept-Language: en-US
```

Server may return English content.

#### 3. Encoding Negotiation

Uses Accept-Encoding.

```http
Accept-Encoding: gzip, br
```

Server may select a supported compression format.

### Important Headers

| Header | Purpose |
|---|---|
| Accept | Preferred media types |
| Accept-Language | Preferred languages |
| Accept-Encoding | Supported content encodings |
| Content-Type | Actual response media type |
| Content-Language | Actual content language |
| Content-Encoding | Actual content encoding |

### Accept vs Content-Type

- Accept tells the server what response formats the client can accept.
- Content-Type describes the actual representation being sent.

**Interview Answer:**

Content negotiation allows clients and servers to agree on the most suitable representation of a resource, including media type, language and content encoding.

---

# 14. HTTP Compression

## What Is HTTP Compression?

HTTP compression reduces the size of data transferred between a client and server.

It helps improve performance by reducing network bandwidth consumption.

### Why Do We Need Compression?

- Smaller response payloads.
- Reduced bandwidth usage.
- Faster data transfer on constrained networks.
- Improved performance for large responses.

### How Compression Works

Client request:

```http
GET /users HTTP/1.1
Accept-Encoding: gzip, br
```

Server response:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Encoding: gzip
```

The response body contains compressed data.

The client decompresses the response before using it.

### Common Compression Algorithms

| Algorithm | Description |
|---|---|
| gzip | Widely supported compression |
| Brotli (br) | Often efficient for web content |
| Zstandard (zstd) | General-purpose compression |

### Important Difference

- Accept-Encoding: What the client supports.
- Content-Encoding: What the server actually applied.

**Interview Answer:**

HTTP compression reduces the size of transferred content using algorithms such as gzip and Brotli, improving bandwidth efficiency and often reducing response time.

---

# 15. Persistent Connections and Keep-Alive

## What Are Persistent Connections?

Persistent connections allow multiple HTTP requests and responses to reuse the same underlying connection.

They reduce the overhead of establishing a new connection for every request.

### Without Persistent Connections

```text
Request 1 -> TCP Connection -> Response 1 -> Close
Request 2 -> TCP Connection -> Response 2 -> Close
Request 3 -> TCP Connection -> Response 3 -> Close
```

### With Persistent Connections

```text
TCP Connection
      |
      | Request 1 -> Response 1
      |
      | Request 2 -> Response 2
      |
      | Request 3 -> Response 3
      |
    Close
```

### HTTP/1.0

Connections were generally closed after each response unless persistence was explicitly negotiated.

### HTTP/1.1

Persistent connections are the default.

```http
Connection: keep-alive
```

HTTP/1.1 does not normally require this header to enable persistence.

### HTTP/2 and HTTP/3

- HTTP/2 supports multiple concurrent streams over one connection.
- HTTP/3 supports multiple concurrent streams over QUIC.

### Benefits

- Less connection setup overhead.
- Better network utilization.
- Reduced latency.
- Improved efficiency.

**Interview Answer:**

Persistent connections allow multiple HTTP exchanges to reuse the same connection, reducing connection-establishment overhead and improving performance.

---

# 16. Multiple Data and Chunked Transfer

## What Is Chunked Transfer Encoding?

Chunked Transfer Encoding is an HTTP/1.1 mechanism that allows a message body to be sent in multiple chunks without knowing its total size in advance.

It uses:

```http
Transfer-Encoding: chunked
```

### Why Do We Need It?

Sometimes a server generates data dynamically and cannot calculate the complete content length before transmission.

Chunked transfer allows the server to send data progressively.

### Example

```http
HTTP/1.1 200 OK
Transfer-Encoding: chunked
Content-Type: text/plain

5
Hello
6
 World
0
```

Explanation:

- `5`: Next chunk contains 5 bytes.
- `Hello`: First chunk.
- `6`: Next chunk contains 6 bytes.
- ` World`: Second chunk.
- `0`: Final chunk, indicating completion.

### Chunked Transfer vs Content-Length

| Feature | Chunked Transfer | Content-Length |
|---|---|---|
| Total size known initially | Not required | Required |
| Data delivery | In chunks | Defined body length |
| HTTP version | HTTP/1.1 mechanism | Supported in HTTP/1.1 |
| Useful for | Dynamically generated content | Known-size content |

### Important Interview Point

Chunked transfer encoding is specific to HTTP/1.1 message framing.

HTTP/2 and HTTP/3 use their own framing mechanisms and do not use the HTTP/1.1 `Transfer-Encoding: chunked` mechanism.

---

# 17. SSL, TLS and HTTPS

## What Is SSL?

SSL stands for Secure Sockets Layer.

It was an earlier cryptographic protocol designed to secure communication over networks.

SSL is now obsolete and insecure.

## What Is TLS?

TLS stands for Transport Layer Security.

It is the modern cryptographic protocol used to secure communication between clients and servers.

### What Is HTTPS?

HTTPS stands for Hypertext Transfer Protocol Secure.

HTTPS is HTTP communication protected using TLS.

### Why Do We Need HTTPS?

Without encryption, network traffic may be intercepted or modified.

HTTPS provides:

1. Confidentiality.
2. Integrity.
3. Authentication.

### 1. Confidentiality

Encryption prevents unauthorized parties from reading transmitted data.

### 2. Integrity

Protects data against undetected modification during transmission.

### 3. Authentication

Helps clients verify the server's identity through digital certificates.

## How HTTPS Works

```text
Client Browser
      |
      | 1. Connect to Server
      v
Server
      |
      | 2. TLS Handshake
      |
      | 3. Server Certificate
      v
Client Validates Certificate
      |
      | 4. Establish Secure Keys
      v
Encrypted Communication
      |
      | HTTP Request / Response
      v
Server
```

### TLS Handshake (Simplified TLS 1.3)

1. Client sends ClientHello with supported cryptographic parameters.
2. Server responds with ServerHello and selected parameters.
3. Both sides establish shared traffic secrets using key exchange.
4. Server sends its certificate and proves possession of its private key.
5. Client verifies the certificate and server identity.
6. Both sides complete the handshake.
7. Encrypted HTTP communication begins.

### HTTP vs HTTPS

| Feature | HTTP | HTTPS |
|---|---|---|
| Security | No built-in transport encryption | Protected by TLS |
| Encryption | No | Yes |
| Authentication | No TLS server authentication | TLS certificate authentication |
| Integrity | No TLS integrity protection | Yes |
| Default Port | 80 | 443 |

### What Is an SSL/TLS Certificate?

A digital certificate binds a public key to a domain identity.

It is issued by a trusted Certificate Authority (CA).

Browsers validate certificates to establish trust in the server's identity.

### Symmetric vs Asymmetric Encryption

**Symmetric Encryption**

- Same secret key is used for encryption and decryption.
- Efficient for large amounts of data.
- Example: AES.

**Asymmetric Encryption**

- Uses a public/private key pair.
- Used for authentication and key establishment.
- Examples: RSA and elliptic-curve cryptography.

TLS 1.3 commonly uses ephemeral Diffie-Hellman key exchange to establish shared secrets and symmetric encryption for application data.

**Interview Answer:**

HTTPS is HTTP secured using TLS. TLS provides confidentiality, integrity and authentication, protecting communication between clients and servers against eavesdropping and tampering.

---

# 18. Interview Questions

## Basic HTTP Questions

**Q1. What is HTTP?**

HTTP is an application-layer protocol used for communication between clients and servers through a request-response model.

**Q2. Is HTTP stateful or stateless?**

HTTP is fundamentally stateless. Each request is independent, although applications can maintain state using cookies, sessions and tokens.

**Q3. What is the difference between HTTP and HTTPS?**

HTTPS is HTTP protected using TLS, providing encryption, integrity and server authentication.

**Q4. What are HTTP request and response messages?**

A request is sent by the client to the server, and a response is returned by the server.

**Q5. What are HTTP headers?**

Headers provide metadata about requests and responses.

## HTTP Methods Questions

**Q6. What is the difference between GET and POST?**

GET retrieves data, while POST submits data for processing.

**Q7. PUT vs PATCH?**

PUT generally replaces a resource representation, whereas PATCH partially modifies a resource.

**Q8. What is an idempotent method?**

A method is idempotent if repeated identical requests have the same intended effect on server state as a single request.

**Q9. Is DELETE idempotent?**

Yes, DELETE is defined as idempotent. Repeated deletion requests should leave the resource in the same intended state, even if subsequent responses differ.

**Q10. Is POST idempotent?**

Generally, no. Repeated POST requests can create multiple resources or trigger repeated operations.

## CORS Questions

**Q11. What is CORS?**

CORS is a browser-enforced mechanism that allows servers to specify which cross-origin requests browsers may permit.

**Q12. What is a preflight request?**

It is an OPTIONS request sent by the browser to check whether a cross-origin request is permitted.

**Q13. Does every CORS request trigger preflight?**

No. Certain simple cross-origin requests do not require preflight.

**Q14. Is CORS a security mechanism for backend APIs?**

CORS is a browser security mechanism, not authentication or authorization. Non-browser clients are not restricted by browser CORS enforcement.

## Status Code Questions

**Q15. Difference between 401 and 403?**

401 indicates missing or invalid authentication; 403 indicates the server refuses the request, commonly due to insufficient permissions.

**Q16. Difference between 200 and 201?**

200 indicates success; 201 indicates that a resource has been created.

**Q17. What is 204?**

204 indicates successful processing with no response content.

**Q18. What is 304?**

304 indicates that a cached representation can be reused because it has not changed according to the conditional request.

## Performance Questions

**Q19. What is HTTP caching?**

Caching stores reusable HTTP responses to reduce server requests and improve performance.

**Q20. What is ETag?**

ETag is a validator identifying a specific representation of a resource.

**Q21. What is content negotiation?**

It allows clients and servers to select a suitable representation, such as JSON, XML or a preferred language.

**Q22. What is HTTP compression?**

It reduces the size of transferred content using compression algorithms such as gzip or Brotli.

**Q23. What is a persistent connection?**

It allows multiple HTTP requests and responses to reuse an underlying connection.

**Q24. What is chunked transfer encoding?**

It is an HTTP/1.1 mechanism that sends a message body in chunks without requiring the total size in advance.

## Security Questions

**Q25. What is TLS?**

TLS is a cryptographic protocol that secures network communication.

**Q26. What is HTTPS?**

HTTPS is HTTP communication protected by TLS.

**Q27. What does a TLS certificate do?**

It binds a public key to an identity, helping clients authenticate the server.

**Q28. What is the TLS handshake?**

It is the process through which the client and server negotiate security parameters, authenticate the server and establish shared encryption keys.

---

# 19. Quick Revision

| Concept | Remember |
|---|---|
| HTTP | Application-layer communication protocol |
| HTTPS | HTTP over TLS |
| Request | Client to server |
| Response | Server to client |
| Headers | Message metadata |
| GET | Retrieve resource |
| POST | Submit or process data |
| PUT | Replace resource |
| PATCH | Partially modify resource |
| DELETE | Delete resource |
| OPTIONS | Discover communication options |
| Idempotency | Same intended state after repeated requests |
| CORS | Browser-enforced cross-origin access control |
| Preflight | Browser OPTIONS request |
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 301 | Permanent Redirect |
| 304 | Not Modified |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |
| Cache-Control | Caching rules |
| ETag | Resource validator |
| Accept | Preferred response format |
| Content-Type | Actual media type |
| Accept-Encoding | Supported compression |
| Content-Encoding | Applied compression |
| Keep-Alive | Reuse connection |
| Chunked Transfer | HTTP/1.1 chunk-based message framing |
| TLS | Transport security |
| Certificate | Server identity verification |

---

## Practical Skills Checklist

- [ ] Explain HTTP request-response architecture.
- [ ] Explain HTTP/1.1, HTTP/2 and HTTP/3.
- [ ] Read raw HTTP requests and responses.
- [ ] Understand request and response headers.
- [ ] Use GET, POST, PUT, PATCH and DELETE.
- [ ] Explain idempotency with real-world examples.
- [ ] Understand CORS and preflight requests.
- [ ] Inspect HTTP traffic using Burp Suite.
- [ ] Understand common HTTP status codes.
- [ ] Test HTTP status codes using curl.
- [ ] Explain browser and server caching.
- [ ] Understand ETag and conditional requests.
- [ ] Explain content negotiation.
- [ ] Understand gzip and Brotli compression.
- [ ] Explain persistent connections.
- [ ] Understand chunked transfer encoding.
- [ ] Explain SSL, TLS and HTTPS.
- [ ] Explain the TLS handshake.

---

## Final Learning Objective

After completing this module, you should be able to:

1. Explain how a browser communicates with a backend.
2. Read and understand raw HTTP requests and responses.
3. Design HTTP-based REST APIs.
4. Debug common HTTP errors.
5. Understand browser security and CORS.
6. Explain caching and performance optimization.
7. Understand how HTTPS protects communication.

