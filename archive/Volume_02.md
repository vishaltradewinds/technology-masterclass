# Technology Masterclass — Volume 02 (text transcription)
From technology literacy to deep-tech entrepreneurship
Volume 02 | Digital communication
Lessons 9–11: Networks, APIs, protocols and secure integration
5 December 2026 | Version 1.0

## Learning objectives
Understand how devices communicate, how applications exchange data, how systems authenticate requests, and how a CTO designs reliable integration without exposing sensitive infrastructure.

Chapter | Page
---|---
9. Networks, addresses and DNS | 2
9. Transport, HTTP and HTTPS | 3
10. APIs and communication patterns | 4
11. IoT and AI integration protocols | 5
11. Secure end-to-end architecture | 6
Laboratory, assessment and answer key | 7

Companion to Volume 01 (Lessons 1–8). All project examples are illustrative designs, not claims about deployed capabilities. Commands are for learning; do not expose services, credentials or production data.

Learning method: Read the concept, predict the result, inspect the example, and then ask what evidence would establish that the system actually works.

## Lesson 09 / A — Networks and digital addresses
A network connects devices so that they can exchange data. The internet is a global interconnection of networks. Information is divided into packets that can be forwarded through intermediate networks.

Network | Meaning / example
---|---
PAN | Personal area: Bluetooth
LAN / WLAN | Local area / wireless local area: office Ethernet or Wi-Fi
WAN | Wide area: geographically distributed offices
LPWAN | Low-power wide area: remote IoT devices
VPN | Virtual private network: logical private connection

Concept | Purpose
---|---
IP address | Network-layer address: e.g. 192.168.1.10 (private IPv4)
MAC address | Local link-layer identifier; can change or be randomized
Port | Transport-layer service endpoint number
DNS | Resolves names to network records, including IP addresses
Router | Forwards packets between networks
Firewall | Applies network traffic policies
Protocol | Rules and formats for communication

From domain name to website:
```
example.com -> DNS resolution -> destination IP
 -> network connection -> HTTPS request -> response
```
192.0.2.10 and 2001:db8::1 are documentation addresses, not real website lookup results. Private IPv4 addresses are not globally routable. A public address does not guarantee that a service accepts connections.

CTO perspective: Keep application endpoints public only when needed; protect databases and internal services using network policies and authentication.

## Lesson 09 / B — Transport, HTTP and HTTPS
Protocol / layer | What it does
---|---
IP | Addresses and forwards packets across networks
TCP | Reliable ordered byte stream, with retransmission
UDP | Datagrams without built-in delivery or ordering guarantees
TLS | Protects data in transit; authenticates peers as configured
HTTP | Application request/response semantics
HTTPS | HTTP protected by TLS; HTTP/3 uses QUIC over UDP

Common service ports:

Port | Typical service
---|---
22 | SSH
53 | DNS
80 / 443 | HTTP / HTTPS
1883 / 8883 | MQTT / MQTT over TLS
3000 | Common development web application
5432 | PostgreSQL

Ports are conventional defaults or assignments; services can use different ports.

Anatomy of a URL:
```
https://example.com:443/api/readings?site=01
 scheme | host | port | path | query
```

Network quality: Bandwidth is capacity; throughput is achieved transfer rate; latency is delay; packet loss is missing packets. Example: a remote sensor may have adequate bandwidth but intermittent connectivity. Use a local buffer and retry policy.

CTO perspective: HTTPS protects transit but does not prove sensor accuracy, authorisation, secure storage or correct business logic.

## Lesson 10 — APIs and communication patterns
An API (Application Programming Interface) defines how software exposes capabilities or data. A protocol defines how messages are exchanged. REST is an architectural style, not a transport protocol.

HTTP method | Typical use
---|---
GET | Read a resource
POST | Submit data / create a resource
PUT | Replace resource representation
PATCH | Partially update
DELETE | Request removal

Illustrative request: weighbridge to RupayKg
```
POST /api/readings HTTP/1.1
Host: example.com
Content-Type: application/json
Authorization: Bearer <placeholder>

{"reading_id":"R001","device_id":"WB001",
 "weight_kg":1250,"verified":false}
```

The application must authenticate the sender, check permission and schema, detect duplicate submissions and record provenance before returning a response. The route and token are illustrative.

Status | Meaning
---|---
200 / 201 | Success / created
400 | Bad request
401 / 403 | Authentication required or invalid / forbidden
404 / 409 | Not found / conflict
429 / 500 / 503 | Rate limited / server error / unavailable

Interaction styles: Polling: client repeatedly asks for updates. Webhook: a service calls a receiver when an event occurs; verify signature, timestamp and replay controls. WebSocket: persistent two-way communication. Queues buffer work for later processing.

CTO perspective: Document the API contract, version it, test failure cases, and make retried writes idempotent where needed.

## Lesson 11 / A — IoT and AI integration protocols
Technology | Best fit / distinction
---|---
HTTP / REST | Request-response web APIs
MQTT | Broker-based publish/subscribe telemetry
WebSocket | Interactive two-way updates
LoRaWAN | Low-power wide-area IoT networking
Modbus | Industrial device communication, often serial or TCP
OPC UA | Industrial interoperability and information models
MCP | Model Context Protocol: AI applications connect to exposed tools and resources

MQTT: publish and subscribe
```
Sensor -- publishes --> MQTT broker
                            |
                   topic: forest/beat01/temperature
                            |
                      subscribers
                 ingestion / monitoring
```
MQTT QoS 0, 1 and 2 offer different message delivery guarantees. QoS 2 does not guarantee exactly-once business effects in an entire system. A broker is an intermediary, not an authoritative evidence database.

MCP and agentic integration:
```
AI application / host
  -> MCP client -> MCP server -> authorised tool/resource
  <- structured result <- tool execution
```
MCP can expose capabilities to an AI application. It is not a swarm, an autonomous agent or an automatic grant of permissions. Agent-to-agent coordination requires orchestration, task contracts, identity and review.

CTO perspective: Choose protocols by device power, link reliability, latency, interoperability, security and operational cost. Reuse qualified OEM hardware rather than assume manufacturing is required.

## Lesson 11 / B — Secure end-to-end integration
ARANYA: conceptual field-to-officer workflow
```
Sensor -> firmware -> gateway / local buffer
 -> network -> secure ingestion API or broker
 -> validation and deduplication -> evidence database
 -> risk evaluation -> officer dashboard -> confirmation
```
For RupayKg, replace sensor readings with calibrated weighbridge measurements and risk evaluation with methodology-linked MRV workflows. Evidence must remain distinct from an independently verified claim.

Control | Purpose
---|---
Authentication | Establish identity: who or what is connecting?
Authorisation | Enforce permitted actions and resource scope
RBAC / RLS | Role-based access / database row-level isolation
Encryption | Protect data confidentiality in transit and at rest
Hash / signature | Integrity evidence / authenticated origin with trusted keys
Idempotency | Prevent repeated requests causing duplicate effects
Audit log | Record accountable actions, timestamps and outcomes
Retry and buffer | Handle intermittent connectivity and recover data
Monitoring | Detect failures, latency, backlog and security anomalies

What can go wrong? A valid TLS connection can carry inaccurate sensor readings. A retry can duplicate a record. A valid token may lack permission. A timestamp can be wrong. A disconnected gateway may have unsent data. Test these cases explicitly.

CTO perspective: Security must exist at multiple layers. Ask for evidence of identity, device provenance, access isolation, recovery, auditability and field validation before authorising production deployment.

## Practice laboratory — Assessment and CTO checklist
Safe local learning exercises:
```sh
nslookup example.com    # inspect DNS response
curl -I https://example.com    # inspect HTTP headers
```
These read-only examples require connectivity and installed utilities. Results vary. On Windows use curl.exe if needed. Do not probe private or production systems without authorisation.

Knowledge assessment:
1. What does DNS do?
2. What is a port?
3. What is the difference between TCP and UDP?
4. What does HTTPS protect?
5. Which HTTP method usually retrieves information?
6. What does 403 mean?
7. How does a webhook differ from polling?
8. What is an MQTT broker?
9. How do authentication and authorisation differ?
10. How can a gateway handle an offline link?
11. Does MCP automatically authorise AI agents?
12. How can duplicate sensor submissions be handled?

Answer key:
1. Resolves domain names to DNS records.
2. Identifies a transport service endpoint.
3. TCP provides a reliable ordered stream; UDP sends datagrams without that built-in guarantee.
4. HTTP traffic in transit.
5. GET.
6. Forbidden.
7. Event-triggered callback rather than repeated requests.
8. Intermediary for topic-based messages.
9. Identity vs permission.
10. Durable local buffering and controlled retry.
11. No.
12. Unique event IDs and idempotent ingestion.

CTO review checklist: Request the architecture diagram, protocol choices, versioned API contract, device and user identity model, permissions, network exposure, retry/deduplication tests, outage recovery evidence and monitoring plan.

Historical next checkpoint: Lesson 12: database engineering — relational models, primary and foreign keys, SQL joins, transactions, ACID, indexes, migrations, backups and row-level security. Coverage is not certified mastery. The current controlling checkpoint is F02 in CHECKPOINT.md.
