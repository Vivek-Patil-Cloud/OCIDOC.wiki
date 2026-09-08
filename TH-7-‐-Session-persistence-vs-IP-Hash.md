# Session Persistence vs IP Hash

Both **Session Persistence** and **IP Hash** are used to maintain **client-to-backend server affinity**, meaning requests from the same client are directed to the same backend server as much as possible. However, the way they achieve this is different.

## 1. What is Session Persistence?

**Session Persistence**, also called **Sticky Session**, is a Load Balancer feature that keeps a client connected to the **same backend server** 
for subsequent requests.

It commonly uses a **cookie-based mechanism** to identify the backend server associated with the client.

**Example**

```
Client
   |
   v
Load Balancer
   |
   v
Backend Server 1
```

After the first request, the Load Balancer maintains the client-to-server association.

```
Client → LB → Server 1

Client → LB → Server 1

Client → LB → Server 1
```

This is useful when the application stores **session information locally on the backend server**.

**Example Use Case**

Suppose a user logs into a banking application:

```
User → Load Balancer → App Server 1
                         |
                    User Session
```

If the next request goes to another server, that server may not have the user's local session information.

With Session Persistence:

```
User → LB → App Server 1

User → LB → App Server 1

User → LB → App Server 1
```

The user's session remains associated with Server 1.

## 2. What is IP Hash?

**IP Hash** is a Load Balancing method where the Load Balancer uses the **client's IP address** to calculate a hash and determine which backend 
server should receive the request.

**The basic concept is:**

```
Client IP
    ↓
Hash Function
    ↓
Backend Server
```

**For example:**

```
Client IP: 10.10.10.50
        ↓
     IP Hash
        ↓
    Server 2
```

Subsequent requests from the same source IP will generally be directed to the same backend server.

```
10.10.10.50 → Server 2

10.10.10.50 → Server 2

10.10.10.50 → Server 2
```

Unlike cookie-based session persistence, **IP Hash does not require a persistence cookie**.


## 3. Session Persistence vs IP Hash


Feature | Session   Persistence | IP Hash
-- | -- | --
Mechanism | Sticky   session | Hash-based   routing
Based on | Cookie/session   information | Client IP   address
Cookie   required | Typically yes | No
Main purpose | Maintain   session affinity | Deterministic   backend selection
Session-based   applications | Very suitable | Can be used,   but has limitations
NAT/Proxy   impact | Generally   less dependent on source IP | Can be   significant
Load   distribution | Depends on   persistence behavior | Can become   uneven with shared IPs


## 4. Important Limitation of IP Hash

A major limitation of IP Hash occurs when **multiple users access the application through the same NAT Gateway or Proxy**.

**For example:**

```
User A ─┐
User B ─┤
User C ─┼──> NAT/Proxy ──> Load Balancer
User D ─┘
                  |
             Same Source IP
                  ↓
               IP Hash
                  ↓
             Backend Server 1
```

The Load Balancer may see the same source IP for multiple users.

As a result, many users can be mapped to the **same backend server**, potentially causing **uneven load distribution**.


## Interview Answer

**Question: What is the difference between Session Persistence and IP Hash?**

**Session Persistence** is a sticky-session mechanism that maintains a client-to-backend server association, typically using a cookie, so subsequent requests from the same client are directed to the same backend server.

**IP Hash** is a load-balancing method that uses the client's IP address to calculate a hash and select a backend server.
The main difference is that **Session Persistence is typically cookie/session based, whereas IP Hash is IP-address based**. IP Hash can also result in uneven load distribution when multiple clients are behind the same NAT or proxy.

**Easy way to remember**

**Session Persistence** → Cookie/Session → Same Backend

**IP Hash** → Client IP → Hash → Backend

