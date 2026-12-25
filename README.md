# NilePantry Orders — Network and API Landscape

**ITIDA Train to Hire | Sprint 1 — Final Project**

## 1. Project Overview

This project investigates the proposed network and API landscape for **NilePantry**, an online grocery ordering platform operating across four dark stores in Greater Cairo.

The project explores how customers connect to the platform, how DNS resolution and network communication work, how REST APIs handle requests, and how security and frontend quality can be evaluated.

It also includes a responsive order-status page prototype demonstrating how customers could track their grocery orders.

> **Note:** The network architecture and NilePantry API endpoints documented in this project represent a proposed design. JSONPlaceholder is used as a demonstration API for HTTP and API testing, not as a live NilePantry backend.

## 2. Project Objectives

- Understand the network communication between customers and backend services.
- Document DNS resolution, TCP connections and TLS encryption.
- Analyze HTTP requests, responses and status codes.
- Test REST API operations using cURL and Postman.
- Compare HTTP and HTTPS traffic using Wireshark.
- Propose RESTful endpoints for the NilePantry order service.
- Build a responsive order-status page prototype.
- Evaluate frontend quality using Lighthouse and accessibility checks.

## 3. Proposed Platform Architecture

The proposed architecture includes the following components:

- **Customer devices:** Mobile phones and browsers used to access the platform.
- **DNS infrastructure:** Resolves platform hostnames into IP addresses.
- **CDN:** Delivers website assets to customers.
- **Load balancer:** Receives API requests and distributes them to backend services.
- **Order service:** Handles order creation and order management.
- **Catalogue service:** Provides product and store information.
- **PostgreSQL database:** Stores application data.
- **Payment provider:** Processes payment requests.
- **Rider application:** Sends delivery location updates.
- **Dark-store tablets:** Support store operations.

### Network Landscape Diagram

![NilePantry Network Landscape](network/landscape-diagram.png)

See the detailed architecture walkthrough in [`docs/landscape_report.md`](docs/landscape_report.md).

## 4. Store Locations

The proposed platform supports four dark stores:

| Store ID | Area | Governorate | Opening Hours |
|---|---|---|---|
| NSR | Nasr City | Cairo | 08:00–24:00 |
| MAA | Maadi | Cairo | 08:00–24:00 |
| DOK | Dokki | Giza | 08:00–24:00 |
| OCT | 6th October City | Giza | 09:00–23:00 |

## 5. Technologies and Tools

| Tool | Purpose |
|---|---|
| HTML | Order-status page structure |
| Tailwind CSS | Responsive page styling |
| cURL | HTTP requests and network timing tests |
| Postman | REST API testing and automated assertions |
| Wireshark | Network traffic capture and analysis |
| Google Lighthouse | Performance, accessibility, best practices and SEO audits |
| W3C Markup Validation Service | Planned HTML validation |
| Google Chrome DevTools | Responsive testing and Lighthouse audits |
| Git and GitHub | Version control and project submission |

## 6. Repository Structure

```text
nilepantry-orders/
│
├── docs/
│   ├── landscape_report.md
│   └── screenshots/
│       ├── order-desktop.png
│       ├── order-tablet.png
│       ├── order-mobile.png
│       ├── lighthouse-desktop.png
│       └── lighthouse-mobile.png
│
├── network/
│   ├── landscape-diagram.png
│   │
│   ├── curl/
│   │   ├── 01-dns-lookup.txt
│   │   ├── 02-timing.txt
│   │   ├── 03-get-customer.txt
│   │   ├── 04-head.txt
│   │   ├── 05-post-task.txt
│   │   ├── 06-not-found.txt
│   │   └── 07-plain-http.txt
│   │
│   └── wireshark/
│       ├── https-to-api.pcapng
│       ├── plain-http.pcapng
│       ├── https-evidence.png
│       └── http-evidence.png
│
├── postman/
│   └── NilePantry API Tests.postman_collection.json
│
├── web/
│   └── order-status/
│       ├── index.html
│       └── styles.css
│
└── README.md
```

## 7. Order Status Page Prototype

A responsive order-status page was developed to demonstrate a potential customer-facing order tracking experience.

### Desktop View

![Order Desktop](docs/screenshots/order-desktop.png)

### Tablet View

![Order Tablet](docs/screenshots/order-tablet.png)

### Mobile View

![Order Mobile](docs/screenshots/order-mobile.png)

### Running the Prototype

The page can be opened locally using a development server.

For example, using the VS Code Live Server extension:

1. Open the project folder in Visual Studio Code.
2. Open `web/order-status/index.html`.
3. Select **Open with Live Server**.
4. View the page in your browser.

## 8. API Testing

The project includes a Postman collection containing nine requests covering:

- Retrieving customer information.
- Creating a delivery task.
- Retrieving all users.
- Retrieving a specific task.
- Updating a task using PUT.
- Partially updating a task using PATCH.
- Deleting a task.
- Handling a non-existent resource.
- Filtering tasks by user ID.

The collection uses JSONPlaceholder as a demonstration API.

### Importing the Collection

1. Open Postman.
2. Select **Import**.
3. Choose `postman/NilePantry API Tests.postman_collection.json`.
4. Open the imported collection.
5. Configure the `baseUrl` variable as:

   `https://jsonplaceholder.typicode.com`

6. Run the collection using Postman Runner.

## 9. Network Testing Evidence

### cURL

The `network/curl/` directory contains evidence for:

- DNS lookup.
- Request timing.
- GET requests.
- HEAD requests.
- POST requests.
- HTTP error responses.
- Plain HTTP communication.

### Wireshark

The `network/wireshark/` directory contains packet captures and screenshots documenting the comparison between HTTPS and plain HTTP communication.

## 10. Lighthouse Results

The order-status prototype was evaluated in desktop and mobile/responsive modes.

| Category | Desktop | Mobile / Responsive |
|---|---:|---:|
| Performance | 91 | 99 |
| Accessibility | 100 | 100 |
| Best Practices | 96 | 96 |
| SEO | 100 | 100 |

The results indicate strong accessibility and SEO performance, with further opportunities to optimize mobile rendering performance.

## 11. Known Limitations

- The NilePantry architecture is a proposed design and does not represent a verified production deployment.
- JSONPlaceholder is used for demonstration API requests; it is not connected to a real NilePantry database.
- The proposed NilePantry REST endpoints are design recommendations.
- The W3C HTML Validator was unavailable during testing, so official HTML validation could not be completed.
- Lighthouse results were collected in a local development environment and may differ from production measurements.

## 12. Detailed Documentation

For the complete investigation, test results, architecture walkthrough, API design and recommendations, see:

**[NilePantry Network and API Landscape Report](docs/landscape_report.md)**

## 13. Author

**Name:** Menna Mohamed Anwar
**Program:** ITIDA Train to Hire  
**Project:** Sprint 1 — Network and API Landscape  
**Date:** 25th December, 2026

---

*This repository was prepared as part of the ITIDA Train to Hire Sprint 1 final project.*