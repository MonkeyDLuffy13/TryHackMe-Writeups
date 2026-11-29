# El Bandito — Walkthrough

- **Room:** El Bandito
- **Difficulty:** Hard
- **Topics:** Request Smuggling (WebSocket + HTTP/2 Desync) · SSRF · Nginx Reverse Proxy Abuse · Session Hijacking
- **Flags:** 2

---

## TL;DR

An Nginx load balancer (port `8080`) fronts a Spring Boot backend. Direct access to internal admin endpoints is blocked, so we chain an SSRF into a **rogue WebSocket server** to fool Nginx into opening an unrestricted tunnel — smuggling requests straight to the admin endpoints. In the second half, an **H2.CL desync** in the chat app lets us capture another user's session cookie from the smuggled request queue.

---

## Recon

Start broad, then deep:

```bash
nmap -sS -p- -T4 <MACHINE_IP>
nmap -sC -sV --script=http-enum -p 22,80,631,8080 <MACHINE_IP>
```

| Port | Service |
|------|---------|
| 22 | SSH |
| 80 | HTTP — "El Bandito Server" |
| 631 | IPP |
| 8080 | HTTP — Nginx load balancer |

---

## Enumeration

### Port 80 — the crypto app

Directory brute-forcing with `gobuster` surfaces three interesting routes:

- `/access` — login page
- `/ping`
- `/save` — POST handler

The app is a cryptocurrency dashboard. Its "burn tokens" feature fires a WebSocket connection to `/ws`, which dies with a **404** — remember this, it becomes important.

### Port 8080 — behind the load balancer

The `http-enum` script plus gobusting uncover `/mappings/`, which leaks the Spring Boot endpoint map. Two stand out:

- `/admin-creds`
- `/admin-flag`

Both are unreachable when requested directly — the backend only talks to the Nginx proxy. The goal is now clear: **make a request that Nginx itself forwards to those endpoints**.

---

## Task 1 — Admin flag via WebSocket request smuggling

### 1. The blocker

Classic WebSocket request smuggling tunnels a second hidden request piggybacked on a legitimate WebSocket upgrade. But this Nginx configuration **inspects the backend's response** before agreeing to tunnel: our `/ws` upgrade comes back `404`, Nginx aborts, and nothing gets smuggled.

We need the backend to answer an upgrade request with `101 Switching Protocols` — even a fake one.

### 2. SSRF as a foothold

The service-status page calls `checkServiceStatus()`, which fetches whatever URL we hand it:

```
/isOnline?url=<URL>
```

Confirm the server-side fetch with a local listener:

```bash
python3 -m http.server 80
```

```
/isOnline?url=http://<YOUR_IP>:80/
```

The hit lands in our log — full SSRF confirmed. Now we control **where the backend sends a request**, and if we point it at a server *we* run, we also control the **response**.

### 3. The rogue 101 server

The room provides a Python script (run it with `python3 myscript.py 5555`) built on `BaseHTTPRequestHandler` that answers **every** request with:

```
HTTP/1.1 101 Switching Protocols
```

Feed the load balancer the chain it wants:

```
Browser → Nginx :8080 → SSRF (isOnline?url=) → rogue server :5555 → 101
```

Nginx sees a successful protocol upgrade from "the backend" and opens the tunnel. From this moment, anything we append after the upgrade headers is parsed as a **fresh request on the established connection**, bypassing Nginx's routing rules.

### 4. Smuggling the admin requests

In Burp, capture a real `/ws` upgrade first to harvest a valid `Sec-WebSocket-Key`.

First smuggled request — grab the credentials:

```http
GET /admin-creds HTTP/1.1
Host: <MACHINE_IP>:8080
Sec-WebSocket-Version: 13
Sec-WebSocket-Key: <captured-key>
Connection: Upgrade
Upgrade: websocket
```

Second smuggled request — only the `Host` header is needed, followed by **two blank lines**:

```http
GET /admin-flag HTTP/1.1
Host: <MACHINE_IP>:8080


```

First flag:

```
THM{:::MY_DECLINATION:+62°_14'_31.4'’:::}
```

Log in on port `80` with the recovered admin credentials.

---

## Task 2 — User flag via HTTP/2 desync (H2.CL)

### 1. The target

Behind the login sits a chat application (users Jack and Oliver). Reading `messages.js` reveals the API:

- `send_message()` → `POST /send_message`
- `getMessages()` → `GET /getMessages`

The frontend speaks **HTTP/2**, while the backend speaks **HTTP/1.1** — a desync waiting to happen.

### 2. Confirming the desync

Send a `POST /send_message` with `Content-Length: 0` but a body still attached. The frontend (HTTP/2, which ignores CL framing) forwards everything; the backend (HTTP/1.1) trusts the `Content-Length`, treats the leftover body as **the next request on the connection**, and the socket is now poisoned.

Verify it: smuggle a harmless prefix such as `Foo: x` and then browse the site. If your own request path shows up appended to the `Foo` header in the backend's error/redirect to `/ping`, the queue is confirmed desynced.

### 3. Weaponizing — stealing the victim's cookie

Any victim unlucky enough to have their request land on our poisoned socket gets prepended with whatever we queued. We queue a `POST /save` with a fat `data=` parameter (`Content-Length: 900`) whose body swallows the front of the victim's request — but everything **after** our declared length spills into a visible field.

Loop it every 5–10 seconds:

```
POST /save  →  smuggled POST /send_message (data=..., Content-Length: 900)
```

Then watch `/getMessages` in Burp. Eventually a victim's `/login` request lands in the poisoned queue, and its `Cookie:` header slides past our declared length — straight into the chat messages we can read. That's the victim's session cookie.

Use the stolen cookie on `/access`, load the user's session, and retrieve the second flag:

```
THM{¡!¡RIGHT_ASCENSION_12h_36m_25.46s!¡!}
```

---

## Lessons Learned

| Vulnerability | Vector | Fix |
|---------------|--------|-----|
| SSRF | `/isOnline?url=` fetches arbitrary URLs | Allowlist destinations, block private/self ranges |
| WebSocket smuggling | Nginx tunnels based on backend's 101 response | Terminate & re-originate WebSockets; never chain client-controlled upgrade hops |
| Response-override trust | Rogue 101 server legitimized the tunnel | Nginx should upgrade only to pre-approved backends |
| H2.CL desync | HTTP/2 frontend, HTTP/1.1 backend, conflicting CL | Reject mismatched Content-Length, normalize framing at the proxy |
| Session exposure | Victim requests readable via chat API | `HttpOnly`/`Secure` cookies, HSTS, no raw request data in app responses |

## Tools Used

- `nmap` + `http-enum` — enumeration, `/mappings/` discovery
- `gobuster` — directory brute-forcing
- Burp Suite — request capture, smuggling, victim-response interception
- `python3 -m http.server` — SSRF canary
- Rogue `BaseHTTPRequestHandler` server — fake 101 responses
