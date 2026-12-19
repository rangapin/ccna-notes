# REST APIs

An **API (Application Programming Interface)** defines how software can interact with another system.

**REST (Representational State Transfer)** is an architectural style commonly implemented using HTTP/HTTPS. A client requests a resource; the server returns a response.

## 1. CRUD and HTTP methods

CRUD describes four common operations on resources.

| CRUD | HTTP method | Action |
| --- | --- | --- |
| Create | POST | Create a resource or trigger an operation |
| Read | GET | Retrieve a resource |
| Update | PUT | Replace/set a resource representation |
| Update | PATCH | Partially modify a resource |
| Delete | DELETE | Remove a resource |

The API documentation defines the actual supported methods and behavior.

## 2. HTTP request and response

Example request:

```http
GET /dna/intent/api/v1/network-device HTTP/1.1
Host: controller.example.com
Accept: application/json
X-Auth-Token: <token>
```

A URI identifies the resource:

```
https://controller.example.com/api/devices?hostname=SW1
```

| Part | Example |
| --- | --- |
| Scheme | https |
| Authority | controller.example.com |
| Path | /api/devices |
| Query | hostname=SW1 |

Headers carry metadata such as authentication and content type. The body carries data when required, often JSON.

The server returns a status code, headers and possibly a response body.

| Code | Meaning |
| --- | --- |
| 1xx | Informational |
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 3xx | Redirection |
| 400 | Bad Request |
| 401 | Authentication required/failed |
| 403 | Forbidden (access denied) |
| 404 | Not Found |
| 429 | Too Many Requests |
| 5xx | Server error (e.g. 500, 503) |

A successful status code does not necessarily mean the returned data contains what was expected.

## 3. REST characteristics

| Constraint | Meaning |
| --- | --- |
| Client-server | Separate client and server responsibilities |
| Stateless | Each request contains the context needed to process it |
| Cacheable | Responses indicate whether they may be cached |
| Uniform interface | Consistent resource interaction |
| Layered system | Intermediaries can exist between client and server |

Code on demand is an optional REST constraint.

## 4. Authentication

| Method | How it works |
| --- | --- |
| Basic | Username/password encoded in Base64 in Authorization header; not encryption |
| Bearer token | Client presents an issued token, typically in Authorization header |
| API key | Client sends a key in the location defined by the API |
| OAuth 2.0 | Delegated authorization using access tokens and scopes |

OAuth roles: resource owner, client application, authorization server and resource server. Access tokens may expire; refresh tokens can sometimes obtain new access tokens.

Use HTTPS to protect credentials and tokens in transit. Expiration and header formats depend on the API.

## 5. Catalyst Center API example

The Cisco DNA Center (now Catalyst Center) demo obtains a token and then uses it in an API call.

| Step | Method and path |
| --- | --- |
| Authenticate | POST /dna/system/api/v1/auth/token |
| List devices | GET /dna/intent/api/v1/network-device |

Send Basic authentication in the first request. The server returns a token in the response. Send that token in the `X-Auth-Token` header of the second request.

Example using placeholders:

```bash
curl -u "$USER:$PASSWORD" -X POST \
  https://controller.example.com/dna/system/api/v1/auth/token

curl -H "X-Auth-Token: $TOKEN" \
  https://controller.example.com/dna/intent/api/v1/network-device
```

This is the same request/response workflow as using Postman. Do not hard-code real passwords or tokens into scripts.
