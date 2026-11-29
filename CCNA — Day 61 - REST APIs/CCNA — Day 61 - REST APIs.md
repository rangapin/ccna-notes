# Day 61 — REST APIs

## Resources and Requests

**REST** (Representational State Transfer) is an architectural style. Clients access resources identified by **URIs**, usually over HTTP or HTTPS. Responses often carry JSON or XML.

REST separates client and server, uses a uniform interface, supports layered systems and lets responses declare whether they are cacheable. Requests are **stateless**. Each contains the context needed to process it. Code-on-demand is optional.

In `https://api.example.net/v1/devices?site=lab`, `https` is the scheme, `api.example.net` is the host, `/v1/devices` is the path and `site=lab` is the query.

| Operation | Typical HTTP method | Meaning |
| --- | --- | --- |
| Create | `POST` | Submit data, often to create a resource |
| Read | `GET` | Retrieve a representation |
| Update | `PUT` / `PATCH` | Replace the target representation / apply a partial change |
| Delete | `DELETE` | Remove a resource association |

## Read the Response

| Status class | Meaning | Examples |
| --- | --- | --- |
| 1xx | Informational | 100 Continue |
| 2xx | Success | 200 OK, 201 Created, 204 No Content |
| 3xx | Redirection | 301 Moved Permanently |
| 4xx | Client error | 401 missing or invalid authentication, 403 forbidden, 404 not found |
| 5xx | Server error | 500 Internal Server Error |

## Credentials and Delegation

| Method | How it works |
| --- | --- |
| Basic | Sends a Base64-encoded username and password in the Authorization header. HTTPS provides transport protection. |
| Bearer | Presents a token, commonly with `Authorization: Bearer TOKEN`. Whoever holds the token can use it within its scope. |
| API key | Presents a provider-issued key using the documented header or other required field. |
| OAuth 2.0 | Delegates access using tokens that can be limited by scope and lifetime. |

In OAuth 2.0, the **resource owner** controls access, the **client** requests it, the **authorization server** issues tokens and the **resource server** hosts the protected API. OAuth is an authorization framework. An API can use bearer tokens issued through OAuth.
