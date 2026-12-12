# CCNA — Day 61: REST APIs

## REST APIs

**REST** stands for **Representational State Transfer**.

A **REST API** allows applications to communicate with a server, most commonly using HTTP or HTTPS. The client sends requests to resources identified by URIs, and the server returns responses, often with data serialized as JSON or XML.

REST describes a set of architectural rules rather than one specific API. The six REST constraints are:

- **Uniform interface**
- **Client-server**
- **Stateless**
- **Cacheable or non-cacheable**
- **Layered system**
- **Code-on-demand** — optional

The client-server model allows the client and server to evolve independently as long as their interface remains compatible. REST also supports caching to improve client performance and reduce server load; resources that can be cached must be identified as cacheable.

REST APIs are **stateless**. Each request must contain the information necessary for the server to process it; the server does not rely on stored session state from a previous request.

```text
REST Client                     REST Server
     |                              |
     |------ HTTP request --------->|
     |<----- HTTP response ---------|
```

---

## CRUD and HTTP Methods

**CRUD** describes four basic operations performed on resources:

| CRUD operation | HTTP method | Purpose |
| --- | --- | --- |
| **Create** | `POST` | Create a new resource |
| **Read** | `GET` | Retrieve a resource |
| **Update** | `PUT` / `PATCH` | Modify a resource |
| **Delete** | `DELETE` | Remove a resource |

### Update one interface

Suppose a lab API exposes Day 60’s second interface at `/interfaces/2`.

| Request | Intended result |
| --- | --- |
| `GET /interfaces/2` | Read the current interface settings. |
| `PATCH /interfaces/2` with `{"enabled":true}` | Change one field if this API accepts partial JSON updates. |
| `PUT /interfaces/2` with `{"name":"Gi0/2","enabled":true}` | Replace the resource with its complete representation. |

Check the API’s contract before using PUT. Omitting a field can reset it.

---

## URI Structure

**URI** stands for **Uniform Resource Identifier**.

Example:

```text
https://sandboxdnac.cisco.com/dna/intent/api/v1/network-device
```

This can be divided into:

```text
Scheme:    https
Authority: sandboxdnac.cisco.com
Path:      /dna/intent/api/v1/network-device
```

The URI identifies the resource or API endpoint the client wants to access.

---

## HTTP Response Codes

HTTP status codes are grouped into classes:

| Class | Meaning |
| ---: | --- |
| **1xx** | Informational |
| **2xx** | Successful |
| **3xx** | Redirection |
| **4xx** | Client error |
| **5xx** | Server error |

Common examples:

| Code | Meaning |
| ---: | --- |
| **102** | Processing |
| **200** | OK |
| **201** | Created |
| **301** | Moved Permanently |
| **204** | No Content. The request succeeded with no response body. |
| **401** | Unauthorized. Check credentials or token expiry. |
| **403** | Forbidden. Check permissions for this action. |
| **404** | Not Found |
| **500** | Internal Server Error |

> **Memory aid:** **200 OK, 201 created, 204 empty success.** For errors, check **401** credentials, **403** permission, **404** resource, **500** server.

---

## Basic Authentication

**Basic authentication** uses a username and password.

The credentials are placed in the HTTP **Authorization** header and encoded using **Base64**.

```text
Authorization: Basic <Base64 credentials>
```

<br>
Base64 is **encoding, not encryption**. It is easily reversible, so Basic authentication should be protected by HTTPS.

---

## Bearer Authentication

**Bearer authentication** uses a token instead of repeatedly sending a username and password.

```text
Authorization: Bearer <token>
```

<br>
Bearer tokens normally expire after a defined period of time.

---

## API Key Authentication

With **API key authentication**, the API provider issues a static key that identifies or authorizes the client.

The key can be sent in different locations depending on the API. The recommended method is normally the HTTP **Authorization** header.

Unlike temporary bearer tokens, API keys are commonly static and non-expiring until revoked or replaced.

---

## OAuth 2.0

**OAuth 2.0** provides **access delegation**. It allows an application to access a resource on behalf of a user without requiring the user to give the application their actual credentials.

Four main entities are involved:

| Entity | Role |
| --- | --- |
| **Resource owner** | Owns the protected data/resource |
| **Client application** | Requests access to the resource |
| **Authorization server** | Authenticates/authorizes and issues tokens |
| **Resource server** | Hosts the protected resource |

```text
Resource Owner
      |
Client Application ---- Authorization Server
      |
      | access token
      v
Resource Server
```

<br>
A **refresh token** can be used to obtain a new access token without requiring the user to authenticate again.
