# 📘 Volume 11 — Web Technologies

> HTTP, REST, JSON, cookies/sessions, and the client-server model are the exam essentials, plus modern buzzwords (Docker, microservices) for viva.

## Table of Contents
1. [How the Web Works](#1-how-the-web-works)
2. [HTML](#2-html)
3. [CSS](#3-css)
4. [JavaScript](#4-javascript)
5. [HTTP in Depth](#5-http-in-depth)
6. [REST API & JSON](#6-rest-api--json)
7. [AJAX, Cookies, Sessions, JWT](#7-ajax-cookies-sessions-jwt)
8. [GraphQL & WebSocket](#8-graphql--websocket)
9. [Architecture: Microservices, MVC](#9-architecture-microservices-mvc)
10. [Cloud, Docker, Kubernetes](#10-cloud-docker-kubernetes)
11. [Redis & Message Queues](#11-redis--message-queues)
12. [Chapter Question Bank](#-chapter-question-bank)
13. [Cheat Sheet](#-cheat-sheet)
14. [Revision Notes](#-revision-notes)

---

## 1. How the Web Works

**Client-server model:** a browser (**client**) requests resources; a **web server** responds.
```
Browser → DNS lookup → TCP connect → HTTP request → Server → HTTP response → render
```
- **Frontend** (client-side): HTML/CSS/JS runs in the browser.
- **Backend** (server-side): application logic + database (PHP, Node, Java, Python).
- **URL structure:** `https://www.site.com:443/path?query=1#frag` → scheme, host, port, path, query, fragment.
- **Static** (fixed files) vs **Dynamic** (generated per request) websites.

---

## 2. HTML

**HyperText Markup Language** — structures web content using **tags/elements**.
```html
<!DOCTYPE html>
<html>
  <head><title>Page</title></head>
  <body>
    <h1>Heading</h1>
    <p>Paragraph</p>
    <a href="url">Link</a>
    <img src="x.png" alt="desc">
    <ul><li>item</li></ul>
    <form><input type="text"></form>
  </body>
</html>
```
- **Semantic tags (HTML5):** `<header> <nav> <main> <section> <article> <footer>` — meaningful structure, good for SEO/accessibility.
- **Block** (`<div>`, `<p>`) vs **inline** (`<span>`, `<a>`) elements.
- **Attributes:** id, class, href, src, alt.

---

## 3. CSS

**Cascading Style Sheets** — styles HTML (colors, layout, fonts).
- **Ways to apply:** inline (`style=""`), internal (`<style>`), **external** (`.css` file — best).
- **Selectors:** element (`p`), class (`.x`), id (`#y`), descendant, pseudo (`:hover`).
- **Box model:** content → padding → border → margin.
- **Layout:** **Flexbox** (1D), **Grid** (2D), position (static/relative/absolute/fixed/sticky), float.
- **Responsive design:** media queries, relative units (%, em, rem, vw), mobile-first.
- **Specificity:** inline > id > class > element.

---

## 4. JavaScript

Client-side scripting language that makes pages interactive (also server-side via Node.js).
- **Types:** string, number, boolean, null, undefined, object, symbol, bigint. **`==`** (loose) vs **`===`** (strict, type + value).
- **Variables:** `var` (function-scoped), `let`/`const` (block-scoped).
- **Functions:** declarations, expressions, arrow functions, callbacks.
- **DOM manipulation:** `document.getElementById`, `querySelector`, event listeners.
- **Async:** callbacks → **Promises** → **async/await**; the **event loop** (single-threaded, non-blocking).
- **JSON:** `JSON.parse()` / `JSON.stringify()`.
- **ES6+:** let/const, arrow functions, template literals, destructuring, spread/rest, modules, classes.
- **Frameworks/libraries:** React, Angular, Vue (frontend); Node/Express (backend).

---

## 5. HTTP in Depth

**HTTP** — stateless, text-based request/response protocol (see Vol 8 for ports).
- **Methods:** GET (read), POST (create), PUT (replace), PATCH (partial), DELETE, HEAD, OPTIONS.
- **Idempotent** methods: GET, PUT, DELETE (same result if repeated); POST is **not** idempotent.
- **Status codes:** 2xx success (200, 201, 204), 3xx redirect (301, 304), 4xx client (400, 401, 403, 404, 429), 5xx server (500, 502, 503).
- **Headers:** Content-Type, Authorization, Cache-Control, Cookie, User-Agent.
- **HTTPS** = HTTP over TLS (encrypted). HTTP/1.1 vs HTTP/2 (multiplexing) vs HTTP/3 (QUIC/UDP).
- **Stateless:** each request is independent → state maintained via cookies/sessions/tokens.

---

## 6. REST API & JSON

**REST (Representational State Transfer)** — architectural style for web APIs.
**Principles:** stateless, client-server, uniform interface, resource-based (URIs), cacheable, layered.
```
GET    /users        → list users
GET    /users/1      → get user 1
POST   /users        → create user
PUT    /users/1      → update user 1
DELETE /users/1      → delete user 1
```
- **Resource** = noun (URI); **method** = verb (action). Use proper status codes.
- **JSON (JavaScript Object Notation):** lightweight data-interchange format.
  ```json
  { "id": 1, "name": "Karim", "roles": ["admin"], "active": true }
  ```
- **REST vs SOAP:** REST is lightweight (JSON, HTTP); SOAP is heavier (XML, strict standards).

> **Exam:** REST maps CRUD → HTTP methods (POST/GET/PUT/DELETE). Stateless + resource-based. JSON is the common data format.

---

## 7. AJAX, Cookies, Sessions, JWT

- **AJAX (Asynchronous JavaScript and XML):** update part of a page without full reload (via `fetch`/`XMLHttpRequest`).
- **Cookie** — small data stored in the browser, sent with each request. Attributes: HttpOnly, Secure, SameSite, Expires.
- **Session** — server-side state; the browser holds a session ID (usually in a cookie).
- **Cookie vs Session:** cookie = client-side; session = server-side (ID stored in cookie).
- **JWT** — stateless token auth (see Vol 10). Stored in localStorage or an HttpOnly cookie.
- **CORS (Cross-Origin Resource Sharing)** — browser security controlling cross-domain requests.
- **Local vs Session Storage:** localStorage persists; sessionStorage clears on tab close.

---

## 8. GraphQL & WebSocket

- **GraphQL** — query language for APIs; client requests exactly the data it needs (single endpoint), avoids over/under-fetching. Contrast REST (multiple endpoints, fixed responses).
- **WebSocket** — full-duplex, persistent connection over a single TCP socket → **real-time** bidirectional communication (chat, live updates, gaming). Unlike HTTP request/response.
- **Server-Sent Events (SSE)** — one-way server→client streaming.
- **Polling vs Long-polling vs WebSocket** for real-time updates.

---

## 9. Architecture: Microservices, MVC

- **Monolithic** — one deployable unit; simple but hard to scale independently.
- **Microservices** — small, independent services communicating via APIs; independently deployable/scalable; more operational complexity.
- **MVC** — Model (data), View (UI), Controller (logic) — see Vol 3.
- **API Gateway** — single entry point routing to microservices.
- **3-tier architecture:** presentation → application/logic → data.

| Monolith | Microservices |
|----------|---------------|
| Single codebase | Many services |
| Easy to start | Scales independently |
| Hard to scale parts | Complex to operate |

---

## 10. Cloud, Docker, Kubernetes

- **Cloud service models:** **IaaS** (infrastructure — AWS EC2), **PaaS** (platform — Heroku), **SaaS** (software — Gmail).
- **Deployment:** public, private, hybrid cloud.
- **Docker** — containerization; packages an app + dependencies into a portable **container** (lightweight, shares host OS kernel — unlike VMs which include a full OS).
- **Kubernetes (K8s)** — container orchestration: automates deployment, scaling, load balancing, self-healing of containers.
- **Container vs VM:** container shares host kernel (fast, small); VM runs a full guest OS (heavy, isolated).

> **Exam:** IaaS/PaaS/SaaS distinction; Docker = containers; Kubernetes = orchestration; container ≠ VM.

---

## 11. Redis & Message Queues

- **Redis** — in-memory key-value store; used for **caching**, sessions, rate limiting, pub/sub, leaderboards (very fast).
- **Caching** — store frequent data closer to reduce DB/latency (cache hit/miss, TTL, eviction: LRU).
- **Message Queue (RabbitMQ, Kafka)** — asynchronous communication between services (producer → queue → consumer); decouples, buffers load. Kafka = high-throughput streaming; RabbitMQ = traditional broker.
- **CDN (Content Delivery Network)** — geographically distributed servers caching static content close to users.

---

# 📝 Chapter Question Bank

## ✅ 40 Multiple Choice Questions
1. HTML is used for? → **Structure/content.**
2. CSS is used for? → **Styling.**
3. Best way to apply CSS? → **External stylesheet.**
4. JS makes pages? → **Interactive.**
5. `===` checks? → **Type + value (strict).**
6. Block-scoped variable? → **let/const.**
7. Semantic HTML5 tag? → **`<header>`/`<nav>`/`<article>`.**
8. CSS box model order? → **content-padding-border-margin.**
9. 1D CSS layout system? → **Flexbox.**
10. 2D CSS layout? → **Grid.**
11. HTTP is? → **Stateless.**
12. Method to create a resource? → **POST.**
13. Idempotent method? → **GET/PUT/DELETE.**
14. 404 means? → **Not Found.**
15. 500 means? → **Server error.**
16. HTTPS = HTTP over? → **TLS.**
17. REST resource = ? → **Noun (URI).**
18. REST DELETE maps to? → **Delete (CRUD).**
19. Lightweight data format? → **JSON.**
20. REST vs SOAP: REST uses? → **JSON/HTTP (lightweight).**
21. AJAX allows? → **Partial page updates without reload.**
22. Client-side storage sent each request? → **Cookie.**
23. Server-side state? → **Session.**
24. Persists after tab close? → **localStorage.**
25. Controls cross-domain requests? → **CORS.**
26. Real-time bidirectional protocol? → **WebSocket.**
27. Query exactly needed data? → **GraphQL.**
28. Independent deployable services? → **Microservices.**
29. Single entry to microservices? → **API Gateway.**
30. AWS EC2 is? → **IaaS.**
31. Gmail is? → **SaaS.**
32. Heroku is? → **PaaS.**
33. Docker provides? → **Containers.**
34. Container orchestration? → **Kubernetes.**
35. Container vs VM: container shares? → **Host OS kernel.**
36. In-memory key-value store? → **Redis.**
37. Async service communication? → **Message queue (RabbitMQ/Kafka).**
38. Caches static content near users? → **CDN.**
39. Cache eviction policy? → **LRU.**
40. JSON.parse converts? → **String → object.**

## ✍️ 15 Short Questions
1. Explain the client-server model and request flow.
2. HTML vs CSS vs JS roles.
3. Semantic HTML and why it matters.
4. CSS box model and Flexbox vs Grid.
5. `var` vs `let` vs `const`; `==` vs `===`.
6. HTTP methods and idempotency.
7. HTTP status code categories.
8. Why is HTTP stateless and how is state kept?
9. REST principles and CRUD mapping; REST vs SOAP.
10. What is JSON? AJAX?
11. Cookie vs session vs localStorage.
12. GraphQL vs REST; WebSocket vs HTTP.
13. Monolith vs microservices.
14. IaaS vs PaaS vs SaaS; Docker vs VM.
15. Redis, caching, message queues, CDN.

## 🧾 8 Long Questions
1. Explain how a web page loads end-to-end (DNS→TCP→HTTP→render).
2. Explain HTML, CSS, and JavaScript with examples.
3. Explain HTTP in depth: methods, status codes, headers, HTTPS, stateless.
4. Explain REST API design, principles, CRUD mapping, and JSON.
5. Explain cookies, sessions, JWT, CORS, and storage.
6. Explain GraphQL, WebSocket, and real-time techniques.
7. Explain microservices vs monolith and API gateway/3-tier.
8. Explain cloud models, Docker, Kubernetes, Redis, and message queues.

## 🎤 15 Viva Questions (answers)
1. **HTML/CSS/JS?** Structure/style/behavior.
2. **HTTP stateless?** Each request independent; state via cookies/sessions/tokens.
3. **POST vs PUT?** Create vs replace/update.
4. **Idempotent methods?** GET/PUT/DELETE.
5. **REST?** Stateless, resource-based API style.
6. **JSON?** Lightweight data-interchange format.
7. **Cookie vs session?** Client vs server side.
8. **CORS?** Cross-origin request policy.
9. **WebSocket?** Persistent full-duplex real-time connection.
10. **GraphQL benefit?** Fetch exactly needed data.
11. **Microservices?** Independent deployable services.
12. **IaaS/PaaS/SaaS?** Infra/platform/software as a service.
13. **Docker?** Containerization of app+deps.
14. **Kubernetes?** Container orchestration.
15. **Redis?** In-memory cache/key-value store.

## 💻 Practical Exercises
1. Build a simple HTML form with CSS styling.
2. Write JS to fetch JSON from an API and display it (fetch/async-await).
3. Design REST endpoints for a blog (posts/comments) with methods & status codes.
4. Write a JSON object and parse it.
5. Write a Dockerfile for a simple app.

## 🧩 Interview Questions
- Explain what happens from typing a URL to seeing the page.
- When would you choose microservices over a monolith?
- How do you keep a stateless HTTP app "logged in"?
- REST vs GraphQL — trade-offs?
- Why use Docker and Kubernetes together?

---

# 📄 Cheat Sheet
```
WEB: client(browser/HTML-CSS-JS) ↔ server(backend+DB); DNS→TCP→HTTP→render
HTML=structure CSS=style JS=behavior; semantic tags; box model(content-padding-border-margin)
CSS layout: Flexbox(1D) Grid(2D); external CSS best; specificity inline>id>class>element
JS: let/const(block) var(func); == loose === strict; DOM; async(Promise/await); JSON.parse/stringify
HTTP: stateless; GET POST PUT PATCH DELETE; idempotent=GET/PUT/DELETE
  2xx ok 3xx redirect 4xx client(404) 5xx server(500); HTTPS=HTTP+TLS
REST: resource(URI)+method(verb); CRUD→POST/GET/PUT/DELETE; JSON; vs SOAP(XML,heavy)
STATE: cookie(client) session(server,ID in cookie) JWT(stateless) localStorage(persist)
CORS cross-origin; AJAX partial update
GRAPHQL(exact data,1 endpoint) WEBSOCKET(realtime full-duplex)
ARCH: monolith vs microservices(independent); API gateway; 3-tier
CLOUD: IaaS(EC2) PaaS(Heroku) SaaS(Gmail); Docker(containers) K8s(orchestration)
  container shares host kernel (VM=full OS)
REDIS(in-mem cache/KV) MQ(RabbitMQ/Kafka async) CDN(static near user)
```

# 🔁 Revision Notes
- Client-server flow; HTML/CSS/JS roles.
- HTTP methods + idempotency + status codes; stateless → cookies/sessions/JWT.
- REST principles + CRUD mapping + JSON; REST vs SOAP.
- Cookie(client) vs session(server); CORS; localStorage.
- GraphQL vs REST; WebSocket real-time.
- Monolith vs microservices; IaaS/PaaS/SaaS.
- Docker(containers) vs Kubernetes(orchestration); container vs VM.
- Redis/caching/message queues/CDN.

---
*End of Volume 11. Next: Volume 12 — Linux.*
