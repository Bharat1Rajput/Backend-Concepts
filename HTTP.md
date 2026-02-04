
## What HTTP Actually Is (First Principle)

**HTTP = a protocol for transferring meaning between machines**

Not “API calls”.
Not “GET/POST”.

HTTP answers one question:

> **How does one machine ask another machine for something, and how does the other reply in a predictable way?**

It sits **on top of TCP** and gives *structure* to raw bytes.

---

## The Big Picture (Mental Model)

![Image](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Connection_management_in_HTTP_1.x/http1_x_connections.png)

```
Client
  ↓
[TCP connection]
  ↓
HTTP Request
  ↓
Server processes
  ↓
HTTP Response
  ↓
Connection closed OR reused
```

HTTP itself is:

* **Stateless**
* **Text-based (mostly)**
* **Request–response**

Everything else builds on this.

---

# HTTP REQUEST — Anatomy

An HTTP request has **3 parts**:

```
<Request Line>
<Headers>
<Body>
```

Example:

```
POST /users HTTP/1.1
Host: api.example.com
Content-Type: application/json
Authorization: Bearer xyz
Content-Length: 123

{ "name": "Bharat" }
```

Let’s break it down properly.

---

## 1️⃣ HTTP Methods (What is the intent?)

**Methods describe intent, not implementation.**

### Core Methods

| Method  | Meaning                 |
| ------- | ----------------------- |
| GET     | Read data               |
| POST    | Create / trigger        |
| PUT     | Replace entire resource |
| PATCH   | Partial update          |
| DELETE  | Remove resource         |
| HEAD    | Same as GET, no body    |
| OPTIONS | What is allowed?        |

### Important Concepts (Interview Gold)

#### Idempotency

* **GET, PUT, DELETE** → idempotent
* **POST** → not idempotent

Meaning:

> Repeating the same request produces the same result

Why it matters:

* Retries
* Network failures
* Load balancers

📌 *Idempotency is a reliability feature, not semantics.*

---

## 2️⃣ HTTP Headers (Metadata, not data)

Headers are **key–value pairs** that describe the request or response.

> Headers tell the server **how to interpret** the body.

### Categories of Headers

---

### 🔹 Request Headers

Examples:

* `Host`
* `User-Agent`
* `Authorization`
* `Accept`
* `Accept-Encoding`

Purpose:

> Describe **who is calling** and **what they want**

---

### 🔹 Response Headers

Examples:

* `Content-Type`
* `Content-Length`
* `Set-Cookie`
* `Cache-Control`

Purpose:

> Describe **what is being returned** and **how to treat it**

---

### 🔹 Entity Headers (About the body)

* `Content-Type`
* `Content-Length`
* `Content-Encoding`

📌 Headers are **contract**, not decoration.

---

## 3️⃣ HTTP Status Codes (Server’s Opinion)

Status codes are **machine-readable meaning**.

### Categories

| Range | Meaning       |
| ----- | ------------- |
| 1xx   | Informational |
| 2xx   | Success       |
| 3xx   | Redirection   |
| 4xx   | Client error  |
| 5xx   | Server error  |

---

### Important Ones (Must Know)

#### 2xx

* `200 OK` – normal success
* `201 Created` – resource created
* `204 No Content` – success, no body

#### 3xx

* `301 Moved Permanently`
* `302 Found`
* `304 Not Modified` (cache)

#### 4xx

* `400 Bad Request` – malformed input
* `401 Unauthorized` – not authenticated
* `403 Forbidden` – authenticated, not allowed
* `404 Not Found`
* `409 Conflict`
* `429 Too Many Requests`

#### 5xx

* `500 Internal Server Error`
* `502 Bad Gateway`
* `503 Service Unavailable`
* `504 Gateway Timeout`

📌 **Interview trap**:
401 ≠ 403
401 → who are you?
403 → I know who you are, no access.

---

# Content Negotiation (Very Important)

**Problem:**
Different clients want data in different formats.

**Solution:**
Client and server *negotiate*.

### How?

Using headers.

---

### Client says:

```
Accept: application/json
Accept-Encoding: gzip
Accept-Language: en
```

### Server replies:

```
Content-Type: application/json
Content-Encoding: gzip
```

This allows:

* JSON vs XML
* Compressed vs uncompressed
* Language selection

📌 *APIs are contracts, not hardcoded outputs.*

---

# Compression (Why gzip exists)

**Problem:**
Network is slow. Payloads are big.

**Solution:**
Compress response body.

### Flow:

1. Client sends:
   `Accept-Encoding: gzip`
2. Server compresses body
3. Server sends:
   `Content-Encoding: gzip`

Benefits:

* Lower latency
* Less bandwidth
* Faster perceived response

Tradeoff:

* CPU cost

📌 Compression is **network optimization**, not magic.

---

# Persistent Connections (Keep-Alive)

### HTTP/1.0

* One request → one TCP connection
* Very expensive

### HTTP/1.1 (default)

* **Persistent connections**
* Multiple requests over same TCP connection

Header:

```
Connection: keep-alive
```

Why it matters:

* TCP handshake is expensive
* TLS handshake is VERY expensive

📌 Reusing connections = massive performance gain.

---

# Handling Large Requests & Responses

### Problems

* Memory pressure
* Timeouts
* Slow clients
* DOS risk

---

### Solutions

#### Streaming

* Read body in chunks
* Write response incrementally

In Go:

* `io.Reader`
* `io.Writer`

#### Limits

* Max body size
* Timeout enforcement

#### Chunked Transfer Encoding

* Response sent in chunks
* No `Content-Length` required

📌 Large payloads must **never** be fully loaded blindly.

---

# HTTPS (SSL / TLS) — Critical

### Problem

HTTP is **plaintext**.
Anyone can:

* Read data
* Modify data
* Impersonate server

---

### Solution: TLS

TLS provides:

1. **Encryption**
2. **Authentication**
3. **Integrity**

---

## TLS Handshake (Simplified)

1. Client says: “Who are you?”
2. Server sends certificate
3. Client verifies certificate via CA
4. Key exchange
5. Secure channel established

After this:

* HTTP runs **inside encrypted tunnel**

📌 HTTPS ≠ new protocol
It’s **HTTP over TLS**

---

### Certificates

* Issued by trusted CA
* Bind domain → public key
* Prevent MITM attacks

---

## Common HTTPS Interview Points

* TLS handshake is expensive
* Use connection reuse
* TLS termination at load balancer
* Certificates must be rotated

---

# Common Interview Questions You MUST Know

### Fundamentals

1. Explain HTTP request–response lifecycle
2. Difference between HTTP and HTTPS
3. Why HTTP is stateless
4. What is idempotency and why it matters

---

### Methods & Status Codes

5. PUT vs PATCH
6. 401 vs 403
7. 200 vs 201 vs 204
8. When to return 429

---

### Headers

9. Difference between `Content-Type` and `Accept`
10. What headers are used for authentication?
11. What is `Cache-Control`?

---

### Performance

12. What is keep-alive?
13. Why compression helps?
14. When compression is bad?

---

### Large Payloads

15. How do you handle large file uploads?
16. What is chunked transfer encoding?

---

### HTTPS / Security

17. What problem does TLS solve?
18. How does certificate verification work?
19. What happens if certificate expires?
20. Why HTTPS is slower than HTTP initially?

---

### Real-World

21. How do retries break systems?
22. Why timeouts are mandatory?
23. How do APIs fail under load?



---

