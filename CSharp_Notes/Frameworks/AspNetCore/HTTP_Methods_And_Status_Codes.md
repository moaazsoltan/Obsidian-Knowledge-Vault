---
tags:
  - csharp/aspnetcore
aliases:
  - HTTP Methods
  - Status Codes
  - HTTP Verbs
created: 2026-04-30
modified: 2026-04-30 17:38:09
---

# HTTP Methods & Status Codes

[[AspNetCore_MOC|← ASP.NET Core]]

---

## How REST API Communication Works

Clients send an HTTP request to a URL; the server returns a response with a status code and optional body.

![[aspnetcore_rest_http_methods.png]]

## HTTP Methods

| Method | Action | Body? |
|---|---|---|
| `GET` | Retrieve a resource or list | No |
| `POST` | Create a new resource | Yes |
| `PUT` | Replace an existing resource | Yes |
| `DELETE` | Remove a resource | No |

## Typical CRUD Route Pattern

![[aspnetcore_crud_routes.png]]

```
GET    /games       → list all games
GET    /games/1     → get game with id 1
POST   /games       → create a new game
PUT    /games/1     → update game with id 1
DELETE /games/1     → delete game with id 1
```

## Common Status Codes

| Code | Meaning | Typical use |
|---|---|---|
| `200 OK` | Success | GET, PUT responses |
| `201 Created` | Resource created | POST response |
| `204 No Content` | Success, no body | PUT, DELETE response |
| `400 Bad Request` | Invalid input | Validation failure |
| `404 Not Found` | Resource missing | GET/PUT/DELETE on unknown id |
| `500 Internal Server Error` | Server fault | Unhandled exception |

## Request / Response Example

![[aspnetcore_http_get_example.png]]

![[aspnetcore_http_post_example.png]]

---

## Related Notes

- [[REST_Principles|REST Principles]]
- [[CRUD_Endpoints|CRUD Endpoints]]
