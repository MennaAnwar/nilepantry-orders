# NilePantry Order Platform
## Sprint 1 — Network and API Landscape Report

**Prepared by:** Menna Mohamed Anwar  
**Date:** December 25, 2026  
**Repository:** [nilepantry-orders](https://github.com/MennaAnwar/nilepantry-orders)

---

# 1. Introduction

This report documents the proposed network and API landscape for the NilePantry order platform. It explains customer connectivity, network communication, DNS resolution, HTTP requests, API operations and security considerations.

The project also includes practical testing using cURL, Postman and Wireshark, alongside a responsive order-status prototype evaluated through Lighthouse and accessibility checks.

The architecture is based on planning notes provided by Mariam Fathy, Head of Engineering, in November 2026. It represents a proposed design, not a deployed production system.

### 1.1 Objectives

- Understand the network communication required by NilePantry.
- Illustrate the customer order journey and backend interactions.
- Explain DNS, TCP and TLS.
- Investigate HTTP methods and status codes.
- Test API operations using cURL and Postman.
- Compare HTTP and HTTPS traffic using Wireshark.
- Propose RESTful order-management endpoints.
- Evaluate frontend performance, responsiveness and accessibility.

### 1.2 Scope and assumptions

The proposed platform uses mobile devices and browsers, DNS resolution, a CDN, an API load balancer, internal application services and PostgreSQL. External payment processing is handled by a payment provider, while rider applications and store tablets communicate with backend services using HTTPS.

For practical testing, JSONPlaceholder was used as a demonstration API:

- `/users` represents customer-related data.
- `/todos` represents delivery-task data.

These are simulated examples and are not connected to real NilePantry orders or customer records.

### 1.3 Tools

| Tool | Purpose |
|---|---|
| cURL | DNS, timing and HTTP testing |
| Postman | API requests and automated assertions |
| Wireshark | Network traffic capture |
| Lighthouse | Performance, accessibility, best practices and SEO |
| Chrome DevTools | Responsive testing |
| Git and GitHub | Version control |

---

# 2. Network Landscape Architecture

### 2.1 Architecture overview

The proposed architecture follows a layered client-server model. Customers access the website through mobile devices or browsers. Public requests pass through DNS resolution and the CDN before reaching the API load balancer.

The load balancer distributes requests to internal services, including the Order Service and Catalogue Service. These services communicate with PostgreSQL and external integrations when required.

![NilePantry Network Landscape](../network/landscape-diagram.png)

*Figure 1: Proposed NilePantry network and application architecture.*

### 2.2 Main components and communication

| Component | Responsibility |
|---|---|
| Customer phone | Browsing, ordering and tracking |
| DNS resolver | Resolves domain names into IP addresses |
| Authoritative DNS | Provides official domain records |
| CDN | Delivers website assets |
| Load balancer | Distributes API requests and terminates external TLS |
| Order Service | Manages customer orders and statuses |
| Catalogue Service | Provides products and store availability |
| PostgreSQL | Stores application data |
| Payment provider | Processes payments |
| Rider Android app | Sends delivery-location updates |
| Store tablet | Receives orders for fulfilment |

| Communication | Protocol and port |
|---|---|
| Customer to website/API | HTTPS — TCP 443 |
| DNS resolver | DNS — UDP/TCP 53 |
| Load balancer to internal services | HTTP — TCP 8080 |
| Application services to database | PostgreSQL — TCP 5432 |
| Backend to payment provider | HTTPS — TCP 443 |
| Rider app and store tablets | HTTPS — TCP 443 |

IP handles routing between networks, while the Network Access layer carries frames across local wired or wireless connections.

### 2.3 DNS and TLS configuration

| Setting | Planned value |
|---|---|
| Authoritative DNS | `ns1.dns-provider.example` |
| TTL | 300 seconds |
| Website | `www.nilepantry.example` |
| API | `api.nilepantry.example` |
| Public resolvers | `1.1.1.1`, `8.8.8.8` |

DNS translates readable hostnames into IP addresses. Resolvers may reuse cached records until their TTL expires.

External HTTPS connections terminate at the load balancer. According to the supplied design, requests are forwarded internally using HTTP on TCP 8080. This internal segment should be isolated and protected; internal TLS can provide additional defence in depth.

### 2.4 Customer order journey

1. Customer opens the NilePantry website.
2. DNS resolves the requested hostname.
3. The client establishes a secure HTTPS connection.
4. The CDN or API load balancer receives the request.
5. The load balancer forwards API requests to the appropriate service.
6. The Catalogue Service provides available products.
7. The customer submits an order to the Order Service.
8. The service validates and stores the order.
9. The payment provider processes payment.
10. The relevant store tablet receives the order.
11. The customer checks order status every 30 seconds.
12. The rider application sends location updates every 15 seconds during delivery.

---

# 3. DNS, TCP, TLS and Network Timing

### 3.1 What happens before the first response byte?

When a customer accesses the platform, the following operations may occur:

1. **DNS resolution:** The client obtains the destination IP address, possibly using a cached result.
2. **TCP connection:** A TCP handshake establishes the connection.
3. **TLS handshake:** HTTPS negotiates encryption and establishes secure session keys.
4. **HTTP request:** The client sends its request.
5. **Server processing:** The server processes the request.
6. **First response byte:** The server begins returning data.

Cached DNS records and reused connections may reduce the steps required.

### 3.2 DNS incident — 14 October 2026

According to the planning notes, the `www` DNS record was changed to point to an old server.

Some resolvers retained a previously cached correct address, while others received the incorrect destination. This caused inconsistent access.

The planned TTL of 300 seconds means resolvers may reuse a cached record for up to five minutes before refreshing it.

**Prevention measures:**
- Verify DNS records before changes.
- Reduce TTL before planned migrations.
- Monitor resolution through multiple resolvers.
- Keep the previous server available during migration.
- Confirm authoritative records after updates.

### 3.3 TCP, TLS and shared Wi-Fi

TCP provides reliable, ordered communication. HTTPS adds TLS encryption, which provides confidentiality, integrity and server authentication.

On shared Wi-Fi, observers may see connection metadata such as destination IP addresses, timing and traffic volume. However, properly configured HTTPS protects HTTP application content while it travels through the encrypted connection.

In the proposed architecture, external TLS terminates at the load balancer. Internal HTTP communication therefore requires appropriate network isolation and security controls.

### 3.4 cURL timing experiment

A cURL request to JSONPlaceholder produced the following measurements:

| Measurement | Recorded time |
|---|---:|
| DNS lookup | 0.022166 s |
| TCP connection | 0.049950 s |
| TLS handshake | 0.083385 s |
| Start transfer | 0.104400 s |
| Total time | 0.104450 s |
| HTTP status | 200 |

The total request time was **104.450 ms**, and the first response byte arrived after **104.400 ms**.

These are cumulative timing milestones and should not be added together as independent durations. The difference between first-byte time and total time was approximately 0.050 ms.

**Evidence:** `network/curl/02-timing.txt`

---

# 4. cURL Testing and HTTP Response Analysis

### 4.1 Test results

cURL was used to investigate DNS resolution, request timing, retrieving and submitting data, handling missing resources and plain HTTP communication.

JSONPlaceholder was used as a demonstration API.

| Evidence file | Test | Result |
|---|---|---|
| `01-dns-lookup.txt` | DNS lookup | Resolved to `104.21.59.19` and `172.67.167.151` |
| `02-timing.txt` | Request timing | HTTP 200 |
| `03-get-customer.txt` | GET `/users/1` | HTTP 200 |
| `04-head.txt` | HEAD request | HTTP 200 |
| `05-post-task.txt` | POST `/todos` | HTTP 201 |
| `06-not-found.txt` | GET `/todos/9999` | HTTP 404 |
| `07-plain-http.txt` | HTTP request to `example.com` | HTTP 200 |

### 4.2 Request observations

**DNS lookup:** The hostname `jsonplaceholder.typicode.com` resolved to two IPv4 addresses: `104.21.59.19` and `172.67.167.151`. The output also listed STREAM, DGRAM and RAW socket types, which describe socket communication types.

**GET request:** `GET /users/1` returned HTTP 200 with a JSON user object containing fields such as ID, name and email.

**POST request:** A simulated delivery task was submitted:

```json
{
  "title": "Deliver NilePantry order NP-MAA-29874",
  "completed": false,
  "userId": 1
}
```

The server returned HTTP 201 Created and an ID. This demonstrates a successful creation response, but JSONPlaceholder does not permanently store the simulated task.

**HEAD request:** Returned HTTP 200. HEAD retrieves response headers without the response body.

**Not found:** `GET /todos/9999` returned HTTP 404, demonstrating how an API indicates that a resource cannot be found.

**Plain HTTP:** `http://example.com` returned HTTP 200. Plain HTTP uses TCP port 80 by default and does not encrypt application data.

### 4.3 Common HTTP status codes

| Code | Meaning | NilePantry example |
|---|---|---|
| 200 | OK | Retrieve an order |
| 201 | Created | Create an order |
| 204 | No Content | Successful deletion |
| 301 | Moved Permanently | Redirect an old URL |
| 304 | Not Modified | Reuse cached catalogue data |
| 400 | Bad Request | Invalid order data |
| 404 | Not Found | Unknown order ID |
| 500 | Internal Server Error | Unexpected backend error |

**Finding:** The tests demonstrated DNS resolution, connection timing, HTTPS communication, common HTTP methods and appropriate response handling.

---

# 5. Wireshark Traffic Analysis

### 5.1 Purpose

Wireshark was used to capture and document HTTP and HTTPS network traffic. The exercise demonstrates the difference between encrypted and unencrypted communication.

**Captures:**
- `network/wireshark/https-to-api.pcapng`
- `network/wireshark/plain-http.pcapng`

### 5.2 HTTPS evidence

HTTPS uses TLS to protect application data in transit. Network observers may identify connection metadata, but the application content is encrypted.

![HTTPS Wireshark evidence](../network/wireshark/https-evidence.png)

*Figure 2: HTTPS traffic capture.*

### 5.3 Plain HTTP evidence

HTTP does not encrypt application content by itself. Information exchanged over an unencrypted connection may be visible to someone who can observe the traffic.

![HTTP Wireshark evidence](../network/wireshark/http-evidence.png)

*Figure 3: Plain HTTP traffic capture.*

### 5.4 Comparison

| Aspect | HTTP | HTTPS |
|---|---|---|
| Default port | TCP 80 | TCP 443 |
| Encryption | No TLS encryption | TLS encryption |
| Confidentiality | Content may be readable | Content protected in transit |
| Integrity | Not provided by HTTP itself | Provided by TLS |
| Suitable for sensitive data | No | Yes, when correctly configured |

**Finding:** NilePantry should use HTTPS for customer-facing services, API requests, payment-provider communication and store-device communication. Internal services should also be protected through suitable network controls.

---

# 6. Postman API Testing and REST API Design

### 6.1 Postman collection

The Postman collection contains nine requests using JSONPlaceholder as a demonstration API.

| # | Request | Method | Expected status |
|---|---|---|---|
| 1 | Get Customer | GET | 200 |
| 2 | Create Task | POST | 201 |
| 3 | Get All Users | GET | 200 |
| 4 | Get Single Task | GET | 200 |
| 5 | Update Task | PUT | 200 |
| 6 | Partial Update Task | PATCH | 200 |
| 7 | Delete Task | DELETE | 200 |
| 8 | Get Non-existent Task | GET | 404 |
| 9 | Filter Tasks by User | GET | 200 |

Automated assertions check status codes, JSON responses, required fields, expected values and filtering behavior.

The Create Task assertion must be placed in the Tests/Post-response section because it reads `pm.response`.

![Postman evidence](../postman/run-evidence.png)

*Figure 4: Postman test execution evidence.*

### 6.2 Proposed NilePantry REST endpoints

The following endpoints are design recommendations, not implemented production endpoints.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/orders` | Retrieve and filter orders |
| GET | `/api/orders/{orderId}` | Retrieve a specific order |
| POST | `/api/orders` | Create an order |
| PATCH | `/api/orders/{orderId}` | Partially update an order |
| DELETE | `/api/orders/{orderId}` | Cancel or remove an order where permitted |

Example order-creation payload:

```json
{
  "customer_id": "[CUSTOMER_ID]",
  "store_id": "DOK",
  "items": [
    {
      "product_id": "[PRODUCT_ID]",
      "quantity": 2
    }
  ],
  "delivery_address": "[DELIVERY_ADDRESS]",
  "payment_method": "[PAYMENT_METHOD]"
}
```

The API should validate customer details, store availability, products, quantities and delivery information before accepting an order.

### 6.3 REST design recommendations

- Use resource-based URLs and appropriate HTTP methods.
- Return consistent JSON structures and meaningful status codes.
- Validate incoming data.
- Apply authentication and authorization.
- Support pagination and filtering.
- Return clear errors without exposing internal implementation details.

---

# 7. Web Page Validation, Performance and Accessibility

### 7.1 Order-status prototype

A responsive order-status page was developed using HTML and Tailwind CSS.

**Files:** `web/order-status/index.html` and `web/order-status/styles.css`

### 7.2 HTML validation

The W3C Markup Validation Service was unavailable during testing, so official HTML validation could not be completed.

**Status:** Not completed — external validation service unavailable.

The validation should be repeated when the service becomes accessible.

### 7.3 Responsive testing

The prototype was tested at three viewport widths.

| Device | Viewport width |
|---|---:|
| Mobile | 360px |
| Tablet | 768px |
| Desktop | 1280px |

**Desktop — 1280px**

![Order Desktop](screenshots/order-desktop.png)

*Figure 5: Order-status page at desktop width.*

**Tablet — 768px**

![Order Tablet](screenshots/order-tablet.png)

*Figure 6: Order-status page at tablet width.*

**Mobile — 360px**

![Order Mobile](screenshots/order-mobile.png)

*Figure 7: Order-status page at mobile width.*

### 7.4 Lighthouse results

The prototype was evaluated in Google Chrome using Lighthouse.

**Desktop audit**

| Category | Score |
|---|---:|
| Performance | 91/100 |
| Accessibility | 100/100 |
| Best Practices | 96/100 |
| SEO | 100/100 |

Environment: Chrome Desktop mode, viewport `1973 × 1450`, local server, run at 9:20:02 PM.

![Lighthouse Desktop](screenshots/lighthouse-desktop.png)

*Figure 8: Desktop Lighthouse results.*

**Mobile / Responsive audit**

| Category | Score |
|---|---:|
| Performance | 99/100 |
| Accessibility | 100/100 |
| Best Practices | 96/100 |
| SEO | 100/100 |

Environment: Chrome Mobile/Responsive emulation, local server, run at 10:07:47 AM.

![Lighthouse Mobile](screenshots/lighthouse-mobile.png)

*Figure 9: Mobile Lighthouse results.*

Both audits achieved perfect Accessibility and SEO scores and 96/100 for Best Practices. Mobile performance was eight points higher than desktop (99 versus 91). These results are snapshots from a local environment and may differ from production measurements.

### 7.5 Accessibility improvements

**1. Form control labels**

The support form includes order number, mobile number, reason and message fields. Visible labels were associated programmatically with their controls to help screen-reader users understand each field. Descriptive placeholders and a clear default option were also provided.

**2. Non-color status indicators**

The order progress tracker uses colors alongside icons and explicit labels such as "Completed", "Current step" and "Pending". This avoids relying on color alone to communicate order progress.

Both Lighthouse audits reported 100/100 for Accessibility.

---

# 8. Findings, Recommendations and Conclusion

### 8.1 Overall findings

The project demonstrated how the proposed NilePantry platform could use DNS, TCP, TLS, HTTP and REST APIs to support customer ordering and delivery.

The practical tests covered DNS resolution, request timing, HTTP responses, API operations and encrypted versus unencrypted traffic. The frontend prototype was also tested across desktop, tablet and mobile layouts.

### 8.2 Recommendations

| Area | Recommendation |
|---|---|
| DNS | Maintain accurate records and monitor changes. |
| Security | Enforce HTTPS and maintain valid TLS certificates. |
| API | Use consistent REST endpoints and request validation. |
| Access control | Apply authentication and authorization. |
| Performance | Optimize initial rendering and mobile resources. |
| Accessibility | Maintain semantic HTML, visible labels and non-color status cues. |
| Monitoring | Monitor API availability, response times and errors. |
| Reliability | Implement backups and recovery procedures. |

### 8.3 Limitations

- W3C HTML validation could not be completed because the service was unavailable.
- JSONPlaceholder was used instead of a live NilePantry backend.
- Proposed REST endpoints are design recommendations.
- Lighthouse results were collected in a local testing environment.
- The architecture represents a planned design, not a verified production deployment.

### 8.4 Conclusion

This project investigated the network and API landscape required for the proposed NilePantry order platform. It covered DNS resolution, TCP and TLS communication, HTTP requests, API testing, network traffic and frontend quality.

The findings highlight the importance of secure communication, reliable infrastructure, consistent API design and accessible frontend development.

The proposed architecture and recommendations provide a foundation for further implementation and testing.

### 8.5 Repository and evidence

**GitHub repository:** [MennaAnwar/nilepantry-orders](https://github.com/MennaAnwar/nilepantry-orders)

| Directory | Contents |
|---|---|
| `docs/` | Report and screenshots |
| `network/curl/` | cURL evidence |
| `network/wireshark/` | Packet captures and screenshots |
| `network/` | Architecture diagram |
| `postman/` | Postman collection and evidence |
| `web/order-status/` | Responsive prototype |

---

*Prepared as part of the ITIDA Train to Hire — Sprint 1 Final Project.*