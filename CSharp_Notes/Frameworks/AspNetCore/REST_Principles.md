---
tags:
  - csharp/aspnetcore
aliases:
  - REST
  - RESTful
  - Representational State Transfer
created: 2026-04-30
modified: 2026-04-30 17:38:09
---

# REST Principles

[[AspNetCore_MOC|← ASP.NET Core]]

---

## What is REST?

REST (Representational State Transfer) is an architectural style for building APIs. An API that conforms to REST constraints is called a **RESTful API**.

## The Six Constraints

| Constraint | Meaning |
|---|---|
| **Stateless** | Each request contains all the info the server needs — no session state stored server-side |
| **Client-Server** | Client and server are separate concerns — UI vs data storage |
| **Uniform Interface** | Consistent resource URLs, HTTP methods, and response formats |
| **Layered System** | Client doesn't need to know if it's talking to the real server or an intermediary |
| **Cacheable** | Responses must define themselves as cacheable or not |
| **Code on Demand** | (Optional) Server can send executable code to clients |

## Resources

A **resource** is any object, document, or thing the API can receive or send — a game, a user, a post.

Resources are identified by URLs:

![[aspnetcore_url_anatomy.png]]

```
https://example.com/games
         ↑ domain    ↑ resource
```

Examples: Spotify → songs, LinkedIn → users/posts, GameStore → games/genres

> [!abstract] The key idea: clients interact with **representations** of resources (usually JSON), not the resources directly. The server manages the actual state.

---

## Related Notes

- [[HTTP_Methods_And_Status_Codes|HTTP Methods & Status Codes]]
- [[Minimal_API_Setup|Minimal API Setup]]
- [[CRUD_Endpoints|CRUD Endpoints]]
