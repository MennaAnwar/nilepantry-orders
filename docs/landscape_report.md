# NilePantry Order Platform
## Sprint 1 — Network and API Landscape Report

**Project:** NilePantry Order Platform  
**Sprint:** Sprint 1 — Network and API Landscape  
**Prepared by:** Menna Mohamed Anwar
**Date:** December 25, 2026
**Repository:** [\[GitHub Repository: nilepantry-orders\]](https://github.com/MennaAnwar/nilepantry-orders)

---

## 1. Introduction

This report documents the proposed network and API landscape for the NilePantry order platform. It explains how a customer accesses the platform, how network communication takes place, how the proposed services interact, and how API requests can support the ordering and delivery process.

The report also presents practical evidence collected using cURL, Postman, and Wireshark, alongside the HTML prototype validation, Lighthouse evaluation, responsive design checks, and accessibility improvements.

The architecture is based on the planning notes provided by Mariam Fathy, Head of Engineering, in November 2026. It represents a proposed design rather than a currently deployed production system.

### 1.1 Project objectives

The main objectives of this project are to:

- Understand the network communication required by the NilePantry platform.
- Illustrate the journey of an order from a customer's device to the backend services.
- Explain DNS resolution, TCP connections, and TLS encryption.
- Investigate HTTP methods and response status codes.
- Test representative API operations using cURL and Postman.
- Compare encrypted HTTPS communication with plain HTTP at a conceptual level using Wireshark evidence.
- Propose RESTful API endpoints for order management.
- Evaluate the order-status prototype for validation, performance, responsiveness, and accessibility.

### 1.2 Scope and assumptions

The NilePantry architecture is a planned system design. The following assumptions are used throughout this report:

- Customers access the platform using mobile devices or web browsers.
- Public application traffic uses HTTPS.
- The load balancer terminates external TLS connections.
- Internal application services communicate using private network addresses.
- PostgreSQL is used as the planned database.
- External payment processing is handled by a payment provider.
- Store tablets and rider applications communicate with backend services through HTTPS.

For practical API testing, JSONPlaceholder was used as a public stand-in service:

- `/users` represents customer-related data.
- `/todos` represents delivery-task data.

These are simulated examples. Requests made to JSONPlaceholder do not create or modify real NilePantry customer orders or delivery records.

### 1.3 Evidence and tools

| Tool | Purpose |
|---|---|
| cURL | DNS, timing, HTTP request and response testing |
| Postman | Testing REST API methods and response assertions |
| Wireshark | Capturing and documenting HTTP/HTTPS network traffic |
| Lighthouse | Evaluating performance, accessibility, best practices and SEO |
| Google Chrome DevTools | Responsive testing and browser inspection |
| Git and GitHub | Version control and submission evidence |

**Additional information to complete:**

- GitHub repository: [\[INSERT REPOSITORY URL\]](https://github.com/MennaAnwar/nilepantry-orders)
- Lighthouse test date: December 24, 2026
- Wireshark capture date: December 25, 2026

---

# 2. Network Landscape Architecture

## 2.1 Architecture overview

The proposed NilePantry architecture follows a layered client-server model. Customers access the platform through mobile devices or web browsers. Public requests pass through DNS resolution and the CDN before reaching the API load balancer.

The load balancer distributes requests to internal application services, including the Order Service and Catalogue Service. These services communicate with the PostgreSQL database and external integrations when required.

The architecture is designed to separate public-facing components from internal services and databases, improving security, scalability, and maintainability.

**Architecture diagram:**

![NilePantry Network Landscape](../network/landscape-diagram.png)

*Figure 1: Proposed NilePantry network and application architecture.*

> If the diagram does not render in your Markdown preview, check that the image exists at `network/landscape-diagram.png` relative to the repository root.

## 2.2 Architecture components

| Component | Responsibility |
|---|---|
| Customer phone | Allows customers to browse products, submit orders, and check order status. |
| DNS resolver | Resolves domain names into IP addresses. Examples include ISP DNS and public resolvers such as `1.1.1.1` and `8.8.8.8`. |
| Authoritative DNS server | Provides authoritative DNS records for the NilePantry domain. |
| CDN edge | Handles public website traffic and delivers cached or static content where applicable. |
| Load balancer | Receives API requests and distributes them across internal application services. It also terminates external TLS connections. |
| Order Service | Handles order creation, retrieval, updates, and order-status management. |
| Catalogue Service | Provides product catalogue information and store-specific availability. |
| PostgreSQL database | Stores application data required by backend services. |
| Payment provider | Processes customer payment requests through a secure external integration. |
| Rider Android app | Sends delivery-location updates while an order is being delivered. |
| Dark-store tablet | Receives order information for store staff to prepare and fulfil orders. |

## 2.3 Network protocols and ports

The following table summarizes the planned network communication.

| Communication | Protocol | Port | TCP/IP layer |
|---|---|---:|---|
| Customer to website/CDN | HTTPS | TCP 443 | Application / Transport |
| Customer to API load balancer | HTTPS | TCP 443 | Application / Transport |
| DNS resolver to DNS server | DNS | UDP/TCP 53 | Application / Transport |
| Load balancer to internal services | HTTP | TCP 8080 | Application / Transport |
| Order Service to database | PostgreSQL | TCP 5432 | Application / Transport |
| Catalogue Service to database | PostgreSQL | TCP 5432 | Application / Transport |
| Backend to payment provider | HTTPS | TCP 443 | Application / Transport |
| Rider app to backend | HTTPS | TCP 443 | Application / Transport |
| Backend to store tablet | HTTPS | TCP 443 | Application / Transport |

At the Internet layer, IP addresses are used to route packets between networks. At the Network Access layer, the local network technology carries frames across the physical or wireless connection.

**Diagram verification:**

- [ ] Every connection has a protocol and port label.
- [ ] TCP/IP layers are identified for each communication step.
- [ ] The TLS start and termination points are shown.
- [ ] Internal and external communication are distinguished.
- [ ] The database is shown as an internal component.

## 2.4 DNS configuration

The planning notes specify the following DNS configuration:

| Setting | Planned value |
|---|---|
| Authoritative DNS hostname | `ns1.dns-provider.example` |
| DNS TTL | 300 seconds |
| Website hostname | `www.nilepantry.example` |
| API hostname | `api.nilepantry.example` |
| Example public resolvers | `1.1.1.1`, `8.8.8.8` |

DNS resolution allows users to access services using readable domain names rather than remembering IP addresses.

The recursive resolver checks its cache before requesting information from authoritative DNS servers. If a valid cached record exists, it can return the result without performing a new authoritative lookup.

## 2.5 TLS termination and internal communication

Customer-facing API requests use HTTPS over TCP port 443. TLS protects the communication between the customer and the public-facing load balancer.

The load balancer terminates the external TLS connection and forwards requests to internal services over HTTP on TCP port 8080, according to the supplied architecture notes.

The internal services communicate with PostgreSQL through TCP port 5432.

This design reduces the complexity of managing external TLS connections across multiple internal services. However, because the internal application connection is described as HTTP, the internal network must be appropriately isolated and protected. Production deployments should also assess whether encryption between internal services is required.

## 2.6 Customer order journey

A typical customer order follows these steps:

1. The customer opens the NilePantry website using a mobile device.
2. DNS resolution identifies the appropriate destination for the requested hostname.
3. The customer establishes a secure HTTPS connection.
4. The request reaches the CDN or API load balancer, depending on the requested resource.
5. The load balancer forwards API requests to the appropriate internal service.
6. The Catalogue Service provides available products for the selected store.
7. The customer submits an order through the Order Service.
8. The Order Service validates the request and stores the order information.
9. The payment provider handles the payment process.
10. The relevant dark-store tablet receives the order for fulfilment.
11. The customer checks the order status through subsequent API requests.
12. The rider application sends location updates every 15 seconds while delivery is active.

The planned customer status-check interval is every 30 seconds.

---

# 3. DNS, TCP, TLS and Network Timing

## 3.1 What happens before the first response byte?

When a customer accesses the NilePantry platform, several networking operations may take place before the browser receives the first response byte.

The process includes:

1. **DNS resolution:** The browser or operating system checks whether the requested hostname is already cached. If not, it contacts a recursive DNS resolver to obtain the destination IP address.
2. **TCP connection:** The client establishes a TCP connection with the destination server.
3. **TLS handshake:** For HTTPS connections, the client and server negotiate encryption parameters and establish secure session keys.
4. **HTTP request:** The client sends an HTTP request to the server.
5. **Server processing:** The CDN or backend processes the request and prepares the response.
6. **First response byte:** The server begins returning the response to the client.

Some of these steps may be reduced or skipped when DNS results or connections are reused.

## 3.2 DNS resolution

DNS (Domain Name System) translates human-readable hostnames into IP addresses.

For example, when a customer visits:

`www.nilepantry.example`

The client uses a DNS resolver to obtain the corresponding IP address.

The resolver may already have the answer in its cache. Otherwise, it obtains the information through DNS queries, potentially involving the authoritative DNS server.

The planned DNS TTL is 300 seconds. This means a resolver can generally cache a record for up to five minutes before it should refresh the record.

## 3.3 DNS incident — 14 October 2026

According to the project planning notes, the `www` DNS record was changed to point to an old server.

This caused inconsistent access because DNS resolvers did not all have the same cached information. Some resolvers continued returning a previously cached correct address, while others received the incorrect destination.

DNS caching explains why the issue did not necessarily affect all customers at the same time.

A TTL determines how long a resolver may reuse a DNS record before refreshing it. With a planned TTL of 300 seconds, cached records may remain available until their expiration, which can delay the full propagation of a DNS change.

**Possible prevention measures:**

- Verify DNS records before applying changes.
- Reduce TTL in advance of planned migrations.
- Monitor DNS resolution from multiple resolvers.
- Keep the previous server available during a migration window.
- Confirm that authoritative DNS records point to the correct destination.

## 3.4 TCP and TLS

TCP (Transmission Control Protocol) provides reliable, ordered communication between two endpoints.

Before sending application data over a new TCP connection, the client and server perform a TCP handshake.

For HTTPS, TLS is then negotiated to establish an encrypted connection.

TLS provides:

- Confidentiality through encryption.
- Integrity to help detect data modification.
- Authentication through server certificates.

In the proposed NilePantry architecture, TLS starts on the external HTTPS connection and terminates at the load balancer.

The internal connection from the load balancer to application services uses HTTP over TCP port 8080 according to the supplied design.

## 3.5 Network visibility on shared Wi-Fi

When a customer uses public Wi-Fi, another person connected to the same network may potentially observe certain connection metadata, depending on the network configuration.

Examples include:

- Destination IP addresses.
- Connection timing.
- Traffic volume.
- Some DNS information, if DNS queries are not encrypted.

However, properly configured HTTPS encrypts the HTTP application content in transit.

A person monitoring the Wi-Fi should not be able to read protected HTTP request paths, headers, or request bodies from the encrypted TLS connection.

The protection described here applies to the HTTPS connection up to the TLS termination point. Internal communication after the load balancer must be protected through suitable network isolation and security controls.

## 3.6 cURL timing experiment

cURL was used to measure the timing of a request to the public JSONPlaceholder API.

The recorded results are:

| Measurement | Recorded time |
|---|---:|
| DNS lookup | 0.022166 seconds |
| TCP connection | 0.049950 seconds |
| TLS handshake | 0.083385 seconds |
| Start transfer | 0.104400 seconds |
| Total time | 0.104450 seconds |
| HTTP status | 200 |

### Timing interpretation

The request completed successfully with HTTP status `200 OK`.

The total recorded request time was **104.450 milliseconds**. The first response byte arrived after **104.400 milliseconds**.

The timing milestones are cumulative measurements. They should not be added together as independent durations.

The DNS lookup took approximately 22.166 milliseconds, while the TCP connection milestone was reached at 49.950 milliseconds. The TLS handshake milestone was reached at 83.385 milliseconds.

The small difference between the first response byte and total completion time indicates that the remaining response transfer took approximately 0.050 milliseconds in this particular measurement.

**Evidence file:**

`network/curl/02-timing.txt`

## 3.7 Timing experiment conclusion

The experiment demonstrates that a successful HTTPS request involves multiple stages, including name resolution, connection establishment, TLS negotiation, and server response processing.

The measurements provide a snapshot of one request under the tested network conditions. Results may vary depending on DNS caching, network latency, server load, and connection reuse.

---

# 4. cURL Testing and HTTP Response Analysis

## 4.1 Purpose of the cURL Tests

cURL was used to investigate how HTTP requests are sent to remote servers and how servers respond. The tests covered DNS resolution, request timing, retrieving data, sending data, handling missing resources, and accessing a plain HTTP website.

The public JSONPlaceholder service was used as a test API. Its `/users` and `/todos` resources are demonstration data and are not connected to NilePantry's actual customer or order database.

## 4.2 Test Evidence and Results

The following evidence files are stored in `network/curl/`:

| Evidence file | Test | Result |
|---|---|---|
| `01-dns-lookup.txt` | DNS lookup | Successfully resolved jsonplaceholder.typicode.com to 104.21.59.19 and 172.67.167.151. |
| `02-timing.txt` | DNS, TCP, TLS and total request timing | HTTP 200 |
| `03-get-customer.txt` | GET `/users/1` | HTTP 200 |
| `04-head.txt` | HEAD request | HTTP 200 |
| `05-post-task.txt` | POST `/todos` | HTTP 201 |
| `06-not-found.txt` | GET `/todos/9999` | HTTP 404 |
| `07-plain-http.txt` | HTTP request to `example.com` | HTTP 200 |

### GET request — Retrieve a customer

The request retrieved the demonstration user resource:

`https://jsonplaceholder.typicode.com/users/1`

The server returned **HTTP 200 OK**, indicating that the request was successful. The response contained a JSON object with user information, including an ID, name, username and email address.

This demonstrates the expected response pattern when a resource is created. JSONPlaceholder is a demonstration API, so this response should not be interpreted as proof that a real NilePantry order or task was saved permanently.

### GET request — Resource not found

The request:

`https://jsonplaceholder.typicode.com/todos/9999`

returned **HTTP 404 Not Found**.

This indicates that the requested resource could not be found. An API should return an appropriate error response rather than presenting missing data as a successful result.

### HEAD request

A HEAD request was used to retrieve response headers without requesting the response body.

**Observed result:** HTTP/2 200 

HEAD requests can be useful for checking resource availability and metadata while avoiding the transfer of the full response body.

### Plain HTTP request

The plain HTTP test used:

`http://example.com`

Unlike HTTPS, plain HTTP does not encrypt application data in transit. The request uses TCP port 80 by default, whereas HTTPS normally uses TCP port 443.

**Observed result:** HTTP/1.1 200 OK

## 4.3 Understanding HTTP Status Codes

HTTP status codes communicate the outcome of a request.

| Status code | Meaning | Example in an order platform |
|---|---|---|
| 200 OK | Request completed successfully. | Retrieving an order. |
| 201 Created | A resource was created successfully. | Creating a new order. |
| 204 No Content | Request succeeded with no response body. | Successfully deleting a resource. |
| 301 Moved Permanently | Resource has permanently moved to another URL. | Redirecting an old website URL. |
| 304 Not Modified | Cached resource has not changed. | Reusing a cached catalogue response. |
| 400 Bad Request | Request contains invalid or malformed data. | Submitting an order with invalid fields. |
| 404 Not Found | Requested resource does not exist. | Requesting an unknown order ID. |
| 500 Internal Server Error | Server encountered an unexpected problem. | An unhandled error in the order service. |

## 4.4 Key Findings

The cURL tests demonstrated several important networking and API concepts:

- DNS resolution is required to locate the destination server by hostname.
- TCP establishes a connection before application data is exchanged.
- HTTPS adds TLS encryption to protect communication.
- GET retrieves resources, while POST submits data to create a resource.
- HTTP status codes help clients understand whether requests succeeded or failed.
- Error responses such as 404 should be handled explicitly by client applications.

**Evidence location:** All cURL command outputs are available in `network/curl/` in the project repository.

---

# 5. Wireshark Traffic Analysis

## 5.1 Purpose

Wireshark was used to capture and examine network traffic generated during HTTP and HTTPS communication. The purpose was to understand the difference between encrypted and unencrypted web traffic and identify the role of common networking protocols.

Two captures were prepared:

- `network/wireshark/https-to-api.pcapng`
- `network/wireshark/plain-http.pcapng`

Screenshots of the evidence are stored in:

- `network/wireshark/https-evidence.png`
- `network/wireshark/http-evidence.png`

## 5.2 HTTPS Traffic

The HTTPS capture represents communication with an API over an encrypted connection.

HTTPS uses TLS to protect application data while it travels between the client and server. This helps prevent other people on the network from reading or modifying the contents of the communication.

The capture can be used to demonstrate network-level connection activity and the presence of encrypted HTTPS communication.


![HTTPS Wireshark evidence](../network/wireshark/https-evidence.png)

## 5.3 Plain HTTP Traffic

The plain HTTP capture represents communication without TLS encryption.

Unlike HTTPS, HTTP does not encrypt application-level content by itself. Information exchanged over an unencrypted connection may therefore be visible to someone who can observe the network traffic.

![HTTP Wireshark evidence](../network/wireshark/http-evidence.png)

## 5.4 HTTPS and HTTP Comparison

| Aspect | HTTP | HTTPS |
|---|---|---|
| Encryption | No encryption by default | Uses TLS encryption |
| Default port | TCP 80 | TCP 443 |
| Data confidentiality | Application data may be readable in transit | Application data is protected in transit |
| Integrity protection | Not provided by HTTP itself | Provided by TLS |
| Typical use | Non-sensitive web communication | Login, checkout, APIs and sensitive communication |

## 5.5 Security Implications for NilePantry

NilePantry handles customer information, delivery addresses, order details and payment-related interactions. These communications should use HTTPS.

TLS should protect communication between customers, the public-facing services and external providers. Internal service communication should also be protected according to the platform's security requirements.

The architecture specifies that TLS terminates at the load balancer. Communication from the load balancer to internal services uses the planned internal HTTP connection on TCP port 8080. This internal segment should be restricted to trusted infrastructure and protected with suitable network controls. For stronger defence in depth, TLS can also be used between internal services.

## 5.6 Conclusion

The Wireshark exercise demonstrates why HTTPS is important for a customer-facing order platform. Although both HTTP and HTTPS use network connections to exchange data, HTTPS adds encryption and integrity protection through TLS.

For NilePantry, HTTPS should be used for customer-facing services, API requests, payment-provider communication and store-device communication.

---

# 6. Postman API Testing and REST API Design

## 6.1 Purpose of Postman Testing

Postman was used to create and organize API requests for testing common REST operations. The collection contains nine requests covering data retrieval, resource creation, updates, deletion, filtering and error handling.

The JSONPlaceholder API was used as a demonstration service. These tests illustrate API behavior and do not represent live NilePantry production endpoints.

**Collection file:** `postman/NilePantry API Tests.postman_collection.json`

## 6.2 API Test Collection

The collection includes the following requests:

| # | Request | HTTP method | Expected status | Purpose |
|---|---|---|---|---|
| 1 | Get Customer | GET | 200 | Retrieve a customer record. |
| 2 | Create Task | POST | 201 | Submit a new delivery task. |
| 3 | Get All Users | GET | 200 | Retrieve a collection of users. |
| 4 | Get Single Task | GET | 200 | Retrieve a specific task. |
| 5 | Update Task | PUT | 200 | Replace/update a task resource. |
| 6 | Partial Update Task | PATCH | 200 | Update selected task fields. |
| 7 | Delete Task | DELETE | 200 | Request deletion of a task. |
| 8 | Get Non-existent Task | GET | 404 | Test handling of a missing resource. |
| 9 | Filter Tasks by User | GET | 200 | Retrieve tasks matching a user ID. |

## 6.3 Automated Test Assertions

Postman test scripts were included to validate response behavior.

The assertions cover:

- Expected HTTP status codes.
- JSON response format.
- Required fields such as `id`, `name`, `email`, `title` and `completed`.
- Expected values in returned resources.
- Filtering results by `userId`.
- Empty response objects where expected by the demonstration API.

**Important implementation note:** The Create Task assertion script must be placed in the request's **Tests** tab (or Post-response script section), not the Pre-request Script section, because it uses `pm.response` to inspect the server response.

**Evidence screenshot:** 

![Postman evidence](../postman/run-evidence.png)

## 6.4 Proposed NilePantry REST API Endpoints

Based on the project requirements, the following five endpoints are proposed for the NilePantry order service. They are design recommendations and are not confirmed to be implemented or publicly available.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/orders` | Retrieve orders, with optional filters such as status or store. |
| GET | `/api/orders/{orderId}` | Retrieve details for a specific order. |
| POST | `/api/orders` | Create a new customer order. |
| PATCH | `/api/orders/{orderId}` | Update selected order fields, such as status. |
| DELETE | `/api/orders/{orderId}` | Cancel or remove an order where business rules permit. |

## 6.5 Example Order Creation Request

A proposed request for creating a NilePantry order could use the following JSON structure:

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

The API should validate the customer, store, products, quantities and delivery details before accepting the order.

A successful creation should return **201 Created**, together with the new order's identifier and relevant order information.

## 6.6 REST API Design Considerations

The proposed API should follow these principles:

1. **Resource-based URLs:** Use nouns such as `/orders` rather than action-based URLs.
2. **Correct HTTP methods:** Use GET for retrieval, POST for creation, PATCH for partial updates and DELETE for deletion.
3. **Consistent JSON responses:** Use predictable response structures.
4. **Appropriate status codes:** Return meaningful HTTP status codes for successful requests and errors.
5. **Validation:** Reject missing, invalid or inconsistent order data.
6. **Authentication and authorization:** Ensure customers can access only their own orders, while authorized staff can access operational order information.
7. **Pagination and filtering:** Support efficient retrieval of large order collections.
8. **Error handling:** Return clear error messages without exposing internal implementation details.

## 6.7 Key Findings

Postman provided a structured way to test REST API behavior and automate response checks. The collection covered the main CRUD operations and included a negative test for a missing resource.

The proposed NilePantry endpoints provide a starting point for a consistent order API that can support customer ordering, store operations and order-status management.

---

# 7. Web Page Validation, Performance and Accessibility

## 7.1 Order Status Page Prototype

A responsive order-status page prototype was developed for the NilePantry platform.

The prototype is located in:

- `web/order-status/index.html`
- `web/order-status/styles.css`

Tailwind CSS was used for styling and responsive layout.

The page is intended to provide customers with a clear view of their order progress, helping them understand the current status of an order without needing to contact the store.

**Screenshot:** [Insert the path to your order-status page screenshot.]

## 7.2 HTML Validation

HTML validation was planned as part of the project quality checks using the W3C Markup Validation Service. However, the validation website was unavailable during the testing period, so the HTML file could not be submitted for validation.

As a result, no official W3C validation result or error count is available.

**Status:** Not completed — external validation service unavailable.

**Limitation:** The HTML markup has not been officially verified using the W3C Validator. This check should be repeated when the service becomes accessible.

## 7.3 Responsive Design Testing

The prototype was checked at three viewport sizes to evaluate its layout on different devices.

| Device category | Viewport width | 
|---|---:|
| Mobile | 360px | 
| Tablet | 768px | 
| Desktop | 1280px | 

The responsive checks focused on:

- Readability of order information.
- Navigation and content spacing.
- Appropriate sizing of buttons and interactive controls.
- Avoiding horizontal overflow.
- Keeping important order information accessible on smaller screens.

**Evidence:** 

**Desktop View — 1280px**

![Order Desktop](../docs/screenshots/order-desktop.png)

*Figure 1: NilePantry order-status page displayed at desktop viewport width (1280px).*

**Tablet View — 768px**

![Order Tablet](../docs/screenshots/order-tablet.png)

*Figure 2: NilePantry order-status page displayed at tablet viewport width (768px).*

**Mobile View — 360px**

![Order Mobile](../docs/screenshots/order-mobile.png)

*Figure 3: NilePantry order-status page displayed at mobile viewport width (360px).*


## 7.4 Lighthouse Performance and Quality Checks

Google Lighthouse was used to evaluate the page across relevant quality categories for both desktop and mobile/responsive modes.

### Desktop Audit Results

| **Category** | **Score** |
| :--- | :---: |
| Performance | 91/100 |
| Accessibility | 100/100 |
| Best Practices | 96/100 |
| SEO | 100/100 |

**Testing environment (Desktop):** Google Chrome (Desktop mode in DevTools), responsive viewport `1973 × 1450`, local server (`http://127.0.0.1:5500/web/order-status/index.html#support`), Lighthouse run at 9:20:02 PM.

**Desktop Screenshot:** 
![lighthouse desktop](../docs/screenshots/lighthouse-desktop.png)

### Mobile / Responsive Audit Results

| **Category** | **Score** |
| :--- | :---: |
| Performance | 99/100 |
| Accessibility | 100/100 |
| Best Practices | 96/100 |
| SEO | 100/100 |

**Testing environment (Mobile / Responsive):** Google Chrome (Mobile/Responsive emulation mode in DevTools), stacked layout viewport, local server (`http://127.0.0.1:5500/web/order-status/index.html#support`), Lighthouse run at 10:07:47 AM.

**Mobile/Responsive Screenshot:** 
![lighthouse mobile](../docs/screenshots/lighthouse-mobile.png)

The results provide an indication of page quality and identify areas that may need improvement. Both runs achieved perfect **100/100** scores for Accessibility and SEO and **96/100** for Best Practices. Performance was **91/100** on desktop and **99/100** on the mobile/responsive run, where slightly slower Speed Index (SI) and First Contentful Paint (FCP) reduced the score.

## 7.5 Accessibility Improvements

Two accessibility improvements were identified or implemented in the prototype.

### Improvement 1 — Form Control Labels in the Support Panel

**Problem:** The "Need help with this order?" form includes an Order number field, Mobile number field, Reason dropdown and Message textarea. Without explicit `<label for="...">` associations, screen reader users may not be able to determine what each field expects.

**Solution:** Added visible, programmatically associated labels for each input and select control, along with descriptive placeholders (`NP-MAA-29874`, `+20 10 1234 5678`) and a clear default option ("Missing item").

**Evidence:** Visible in the right-hand support card of both screenshots. Accessibility scored **100/100** on both desktop and mobile audits.

### Improvement 2 — Non-Color Status Cues and Contrast

**Problem:** The order progress tracker uses green (completed), orange (current step) and grey (pending) indicators. If color alone conveys status, users with color vision deficiency or low vision may struggle to track order progress.

**Solution:** Combined color with distinct icons (checkmarks and an exclamation icon) and explicit text labels ("Completed", "Current step", "Pending"), while keeping text and buttons in high-contrast dark green/charcoal against white/light-green backgrounds.

**Evidence:** Visible in the "Order progress" card (e.g., "Out for delivery — Current step" versus "Order placed — Completed"). Accessibility scored **100/100** on both runs.

## 7.6 Key Findings

The validation and testing activities help assess whether the order-status prototype is usable across different devices and meets important web quality expectations.

HTML validation checks structural correctness, responsive testing evaluates usability across screen sizes, Lighthouse highlights performance and quality issues, and accessibility improvements help make the page more inclusive.

**Desktop results:**
- Performance: **91/100**
- Accessibility: **100/100**
- Best Practices: **96/100**
- SEO: **100/100**

**Mobile/Responsive results:**
- Performance: **99/100**
- Accessibility: **100/100**
- Best Practices: **96/100**
- SEO: **100/100**

The prototype achieved strong Lighthouse results in both testing modes, with perfect Accessibility and SEO scores. The mobile/responsive run showed a modest five-point performance decrease compared with desktop (91 versus 99), driven by Speed Index (SI) and First Contentful Paint (FCP).

For production optimisation, further attention should be given to reducing render-blocking assets and improving initial rendering on mobile connections.

**HTML validation limitation:** The W3C Markup Validation Service was unavailable during testing, so official HTML validation could not be completed. This check should be repeated when the service becomes accessible.

The results should be reviewed alongside further real-device testing before the prototype is considered ready for production.

---

# 8. Findings, Recommendations and Conclusion

## 8.1 Overall Findings

The Sprint 1 investigation explored the network architecture, DNS resolution, HTTP communication, API behavior, traffic security and frontend quality of the proposed NilePantry order platform.

The main findings are:

1. **Network architecture:** The proposed architecture separates customer-facing services from internal application services and the database.
2. **DNS resolution:** The DNS lookup demonstrated that a hostname can resolve to multiple IP addresses. The documented DNS incident also highlighted the importance of correct DNS configuration and caching behavior.
3. **Network timing:** cURL measurements demonstrated the time involved in DNS resolution, TCP connection establishment, TLS negotiation and receiving the first response byte.
4. **HTTP communication:** GET, POST and HEAD requests demonstrated common HTTP operations and response handling.
5. **Traffic security:** The Wireshark captures provided a comparison between encrypted HTTPS communication and unencrypted HTTP communication.
6. **API testing:** The Postman collection covered resource retrieval, creation, updates, deletion, filtering and error handling.
7. **Frontend quality:** The order-status prototype was evaluated across desktop and mobile/responsive modes using Lighthouse and responsive screenshots.
8. **Accessibility:** Improvements to form labels and order-status indicators helped make the prototype more accessible.

## 8.2 Recommendations

Based on the investigation, the following recommendations are proposed for NilePantry:

| Area | Recommendation | Expected benefit |
|---|---|---|
| DNS | Maintain accurate DNS records and monitor changes. | Reduce service availability issues. |
| Security | Enforce HTTPS and maintain valid TLS certificates. | Protect customer information in transit. |
| API design | Use consistent REST endpoints and appropriate HTTP methods. | Improve maintainability and integration. |
| API security | Implement authentication, authorization and request validation. | Protect customer and order data. |
| Performance | Optimize render-blocking resources and initial page rendering. | Improve mobile loading performance. |
| Accessibility | Maintain semantic HTML, visible labels and non-color status indicators. | Improve usability for different users. |
| Monitoring | Monitor API availability, response times and application errors. | Detect and resolve problems earlier. |
| Reliability | Apply appropriate error handling, backups and recovery procedures. | Reduce the impact of service failures. |

## 8.3 Limitations

Some activities had limitations during the project:

- The W3C HTML Validator was unavailable during testing, so official HTML validation could not be completed.
- JSONPlaceholder was used as a demonstration API rather than a live NilePantry backend.
- The proposed REST endpoints describe the recommended design and are not confirmed production endpoints.
- Lighthouse results were collected in a local testing environment and may differ from real-user production measurements.
- The architecture represents the planned platform design, not a verified live deployment.

These limitations should be considered when interpreting the findings.

## 8.4 Conclusion

This project provided an overview of the network and API landscape required to support the proposed NilePantry order platform.

The investigation covered DNS resolution, TCP and TLS communication, HTTP request behavior, API testing and network traffic analysis. It also included a responsive order-status prototype evaluated through Lighthouse and accessibility checks.

The results demonstrate the importance of secure communication, clear API design, reliable network infrastructure and accessible frontend development.

The proposed architecture and recommendations provide a foundation for further implementation and testing of the NilePantry platform.

## 8.5 Project Evidence and Repository

The project source code, test collections, network evidence, screenshots and documentation are organized in the repository.

**Repository:** [Insert GitHub repository URL]

Key evidence directories:

| Directory | Contents |
|---|---|
| `docs/` | Project report and screenshots. |
| `network/curl/` | cURL request and response outputs. |
| `network/wireshark/` | Packet captures and traffic screenshots. |
| `network/` | Network landscape diagram. |
| `postman/` | Postman API test collection. |
| `web/order-status/` | Order-status page prototype and stylesheets. |