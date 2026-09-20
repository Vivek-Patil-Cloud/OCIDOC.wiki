# OCI Load Balancer 

## 1. Load Balancer?

A **Load Balancer** is a service that distributes incoming client traffic across multiple backend servers.

For **Layer 7 load balancing**, the Load Balancer operates at the **Application Layer** and can handle application-level **HTTP/HTTPS traffic.**

Instead of sending all requests to a single server, the Load Balancer receives the request and forwards it to an appropriate healthy backend 
server.

**Basic Flow**

```
Client
   |
   v
Load Balancer
   |
   +------> Backend Server 1
   |
   +------> Backend Server 2
   |
   +------> Backend Server 3
```
**Main Benefits**



* **High Availability** – traffic can be redirected if one backend fails. 

* **Load Distribution** – prevents a single server from becoming overloaded. 

* **Scalability** – additional backend servers can be added. 

* **Health Monitoring** – unhealthy backend servers can be removed from traffic. 

* **Security** – SSL termination, WAF, and network security controls can be used. 

* **Better Performance** – requests can be distributed efficiently. 



## 2. Public vs Private Load Balancer

OCI Load Balancer can be created as either **Public** or **Private.**

### Public Load Balancer

A Public Load Balancer has a **public IP address** and can receive traffic from the Internet.

```
Internet
    |
Public IP
    |
Load Balancer
    |
Backend Servers
```

**Use Cases**

* Public websites 

* Internet-facing applications 

* APIs 

* Web applications 

### Private Load Balancer

A Private Load Balancer has a **private IP address** and is accessible only through private network connectivity.

```
Internal Client
      |
Private Network
      |
Private Load Balancer
      |
Backend Servers

```

**Use Cases**

* Internal applications 

* Application-to-application communication 

* Internal APIs 

* Multi-tier architectures 

**Difference**


**Public   LB** | **Private   LB**
-- | --
Has public IP | Has private   IP
Internet-facing | Internal   traffic
Used for   public applications | Used for   internal applications
Can receive   Internet traffic | Not directly   reachable from Internet


## 3. Ephemeral vs Reserved Public IP

For a **Public Load Balancer**, OCI provides options for assigning a public IP.

### Ephemeral Public IP

An ephemeral public IP is automatically assigned from Oracle's public IP pool.

It is generally associated with the resource for its lifecycle and is not intended as a permanent reusable IP.

### Reserved Public IP

A Reserved Public IP is a persistent public IP that can be reserved in advance and assigned to a resource.

**When to use Reserved IP?**

If you need a **stable public IP**, such as when:

* DNS records point to the Load Balancer 

* Firewall rules allowlist the IP 

* External systems depend on a fixed IP 

then a Reserved Public IP is preferred. 


## 4. Load Balancer Bandwidth 

The Load Balancer's **bandwidth** determines the amount of network traffic that the Load Balancer can handle.

OCI allows you to configure:

* Minimum bandwidth 

* Maximum bandwidth 

Depending on the configuration, the Load Balancer can scale bandwidth within the specified range.

**Example**

```
Suppose:

Minimum = 10 Mbps

Maximum = 100 Mbps
```

The Load Balancer can operate within that configured bandwidth range.

**Why is it important?**

Bandwidth planning helps ensure that the Load Balancer can handle expected traffic without becoming a bottleneck. 



## 5. Backend Set and Backend Servers

### Backend Set

A **Backend Set** is a logical grouping of backend servers along with:

* Load balancing policy 

* Health check policy 

* Backend servers 

**Example**

```
Backend Set: Web-Backend

Policy: Least Connections

Backend 1

Backend 2

Backend 3

Health Check: HTTP : 80
```

**The Load Balancer uses the backend set to determine:**

1. Which servers are available 

2. Which server should receive traffic 

3. Whether a backend server is healthy 

A Load Balancer can have multiple backend sets for different applications or traffic requirements.


### Backend Servers

Backend servers are the actual servers that process client requests.

```
Load Balancer
      |
      +---- Web Server 1
      |
      +---- Web Server 2
      |
      +---- Web Server 3
```

These backend servers can be OCI Compute instances or other supported backend targets.

The Load Balancer forwards incoming requests to these backend servers according to the configured load balancing policy. 


## 6. Load Balancing Policies

The load balancing policy determines **how incoming requests are distributed among backend servers.**

OCI provides policies such as:

* Weighted Round Robin 

* IP Hash 

* Least Connections 

### Weighted Round Robin

**Weighted Round Robin** distributes traffic based on the **weight assigned to each backend server.**

A server with a higher weight receives **more traffic**, while a server with a lower weight receives less traffic.

It is suitable when backend servers have **different processing capacities.**

**Example**

```
Server A → Weight 5

Server B → Weight 3

Server C → Weight 2
```

**Approximately:**

```
A → 50%

B → 30%

C → 20%
```

**Use Case**

Useful when backend servers have **different processing capacities.**

**For example:**

```
Server A → 8 CPU

Server B → 4 CPU

Server C → 2 CPU
```

The larger server can receive a higher weight.


### Round Robin

**Round Robin** distributes incoming requests **sequentially and approximately equally** across all healthy backend servers.

It is suitable when all backend servers have **similar processing capacity.**

**Example:**

```
Server 1 → Request 1, 4

Server 2 → Request 2, 5

Server 3 → Request 3, 6
```

### IP Hash

**IP Hash** uses the client's IP address to determine which backend server receives the request.

The Load Balancer calculates a hash based on the client IP and uses that result to select a backend.

**Example:**

```
Client A → Backend 1

Client B → Backend 2

Client C → Backend 3
```
The same client is generally directed to the same backend while the backend set conditions remain suitable.

**Use Case**

IP Hash can be useful when applications benefit from client-to-backend consistency.


### Least Connections

**Least Connections** sends new requests to the backend server that currently has the **fewest active connections.**

**Example**

```
Server A → 50 connections

Server B → 20 connections

Server C → 35 connections
```

The next connection is directed toward:

```Server B```

because it has the fewest active connections.

**Use Case**

Useful when requests have different processing times or connections remain open for different durations.


### Weighted Round Robin vs Round Robin vs IP Hash vs Least Connections

Policy | Traffic is distributed based on | Best suited for
-- | -- | --
Weighted Round Robin | Assigned server weight | Servers with different capacities
Round Robin | Sequential order | Servers with similar capacity
IP Hash | Client IP address | Client-to-server consistency
Least Connections | Number of active connections | Different connection loads/durations


**Easy Way to Remember**

**Round Robin →** Turn by turn

**Weighted Round Robin →** Turn by turn + server capacity

**IP Hash →** Client IP decides

**Least Connections →** Fewest connections gets traffic 

## 7. Health Check

A **Health Check** continuously verifies whether backend servers are available and able to process requests.

```
Load Balancer
      |
      | Health Check
      v
Backend Server
      |
      +---- HTTP : 80
```

If the backend fails the configured health check, the Load Balancer can mark it **unhealthy** and stop sending new traffic to it.

Once it becomes healthy again, it can be returned to service.

### Health Check Parameters

Important health check parameters include:

**Protocol**

Examples:

```
HTTP 

HTTPS 

TCP 
```
**Port**

The port on which the application is listening.

```
HTTP → Port 80

HTTPS → Port 443
```

**Interval**

How frequently the Load Balancer performs the health check.

Example:

Every 10 seconds

**Timeout**

Maximum time allowed for a health check response.

**Number of Retries**

Number of attempts made before determining that a backend is unhealthy.

**Status Code**

Expected HTTP response code.

Example:

200 OK

**URL Path**

The endpoint used for the health check.

Example:

```
/
or

/health
```

**Response Body Regex**

Can be used to verify that the response body contains an expected pattern. 


## 8. Listener

A **Listener** is a logical entity on the Load Balancer that listens for incoming client traffic on a specific protocol and port.

```
Client
   |
HTTP : 80
   |
Listener
   |
Backend Set
   |
Backend Servers
```

**A listener can handle protocols such as:**

* HTTP 

* HTTPS 

* TCP 

**Example**

```
Listener:

Protocol → HTTP

Port → 80

Backend Set → Web-Backend
```

The listener receives the incoming connection and forwards traffic to the associated backend set.

**Listener Port**

The **listener port** is the port on which the Load Balancer accepts incoming traffic.

Common examples:

HTTP  → 80

HTTPS → 443

**For example:**

```
https://example.com
       |
       v
Load Balancer : 443
```


## 9. SSL/TLS Configuration

SSL/TLS is used to secure communication between clients and the Load Balancer.

For HTTPS traffic, the Load Balancer can use an **SSL certificate** to terminate the client TLS connection.

```
Client
   |
HTTPS / TLS
   |
Load Balancer
   |
HTTP or HTTPS
   |
Backend Server
```

This is commonly called **SSL termination** when TLS is terminated at the Load Balancer.

SSL Certificate

An SSL/TLS certificate allows the Load Balancer to establish a secure HTTPS connection with clients.

The certificate contains information such as:

* Domain name 

* Public key 

* Certificate authority information 

* Validity period 

OCI Certificate service can be used to manage certificates used by the Load Balancer.

TLS Version

TLS defines the security protocol used to protect communication.

For example:

TLS 1.2

The Load Balancer can be configured with supported TLS versions according to security requirements.

Using modern and secure TLS versions is recommended instead of outdated protocols.

Cipher Suite

A **cipher suite** defines the cryptographic algorithms used to secure a TLS connection.

It determines things such as:

* Encryption 

* Key exchange 

* Authentication 

* Integrity protection 

OCI provides predefined cipher suites and also supports custom cipher configurations.

Simple Answer

"A cipher suite is a set of cryptographic algorithms used during a TLS connection to provide encryption, authentication, and data integrity."

SSL Session Resumption

SSL/TLS session resumption allows a client to reuse information from a previous TLS session instead of performing the complete TLS handshake 
again.

**Benefit**

* Reduces TLS handshake overhead 

* Reduces latency 

* Improves performance 

However, depending on the security requirements, there can be trade-offs. 

## 10. Session Persistence

Session persistence, also called **sticky sessions**, helps ensure that requests from the same client continue going to the same backend server.

**Example**

```
Client
   |
   +---- Request 1 → Server A
   |
   +---- Request 2 → Server A
   |
   +---- Request 3 → Server A
```

This can be useful for applications that maintain session information locally on a backend server.

OCI supports options such as:

•	Application cookie persistence 



•	Load Balancer cookie persistence 

**Without Persistence**

```
Request 1 → Server A

Request 2 → Server B

Request 3 → Server C
```

**With Persistence**

```
Request 1 → Server A

Request 2 → Server A

Request 3 → Server A

```

## 11. Security Lists – Ingress and Egress

Security Lists control ingress and egress traffic for resources in a subnet.

For a Load Balancer, security rules should allow the required traffic.

```
Internet
   |
TCP 80
   |
Load Balancer Subnet
```

The Load Balancer subnet's security rules must allow the required incoming traffic.

Backend communication also requires appropriate network rules.

**Ingress**

Controls **incoming traffic.**

**Example:**

```
Internet → Load Balancer

TCP 80
```

You need an appropriate ingress rule to allow HTTP traffic.

**Egress**

Controls **outgoing traffic.**

**Example:**

```
Load Balancer → Backend Server

TCP 80
```

An appropriate egress rule must allow the required backend communication. 


## 12. WAF – Web Application Firewall

**Web Application Firewall** is a security service that protects web applications from Layer 7 attacks by inspecting and filtering HTTP/HTTPS 
traffic before it reaches the application.

**It can help protect against attacks such as:**

* SQL Injection 

* Cross-Site Scripting (XSS) 

* Malicious HTTP requests 

* Other web-based threats 

**Architecture**

```
Internet
   |
   v
WAF
   |
   v
Load Balancer
   |
   v
Backend Servers
```

WAF operates at the **application layer (Layer 7).**


## 13. Maximum Backend Connections

Maximum backend connections allows you to limit the number of active connections to backend servers.

**Example**

Maximum Connections = 1000

Once the configured limit is reached, additional connections may not be sent to that backend according to the Load Balancer's behavior and 
configuration.

**Why is it useful?**

It prevents backend servers from being overwhelmed by excessive concurrent connections. 




## 14. Load Balancer Timeout

A timeout defines how long the Load Balancer waits for a particular operation or response before considering it timed out.

**Example**

```
Client
   |
   | Request
   v
Load Balancer
   |
   |---- Backend processing
   |
   |<--- Response
```

If the backend takes longer than the configured timeout, the Load Balancer can terminate the operation.

Timeout values should be configured according to the application's expected response time. 



## 15. Logging & Troubleshooting

**Access Logs**

**Access logs** record information about requests received by the Load Balancer.

**They can help you understand:**

* Who made the request 

* Which URL was requested 

* HTTP method 

* Response status 

* Request details 

* Request timing 

**They are useful for:**

* Troubleshooting 

* Monitoring 

* Traffic analysis 

* Auditing 

**Error Logs**

**Error logs** provide information related to errors and problems involving Load Balancer requests and backend communication.

**They are especially useful when troubleshooting:**

* Backend failures 

* Connection issues 

* HTTP errors 

* Request processing problems 

**Example Troubleshooting**

If users receive errors through the Load Balancer:

```
Client
  ↓
Load Balancer
  ↓
Backend
```

You can check the Load Balancer error logs to understand what is happening.

**Log Group and Log Retention**

OCI Logging stores Load Balancer logs inside a **Log Group.**

You can configure how long logs should be retained.

```
Log Group
   |
   +--- Access Logs
   |
   +--- Error Logs
```

**Log Retention** defines how long the logs are retained before they are removed.

Retention is important for:

* Troubleshooting 

* Auditing 

* Compliance 

* Historical analysis 

Request ID / X-Request-ID

A **Request ID** is a unique identifier associated with a request.

The Load Balancer can use an HTTP header such as:

X-Request-Id


This is useful for **request tracing and troubleshooting.**

**Example**

```
Client Request
     |
X-Request-Id: abc123
     |
Load Balancer
     |
Backend
```

If an issue occurs, the request ID can help correlate the request with log entries. 

## 16. Overall OCI Load Balancer Architecture

Putting everything together:

```
                    Internet
                       |
                       |
                  Public IP
                       |
                       v
              +----------------+
              | Load Balancer  |
              +----------------+
                       |
                 HTTP : 80
                       |
                    Listener
                       |
                  Backend Set
                       |
          +------------+------------+
          |            |            |
          v            v            v
      Server 1      Server 2      Server 3
       Healthy       Healthy       Healthy
          |            |            |
          +------------+------------+
                |
        Health Checks
```

**The overall process is:**

```Client → Load Balancer IP → Listener → Load Balancing Policy → Healthy Backend → Application Response```

