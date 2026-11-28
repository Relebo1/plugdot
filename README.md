# PlugDot

**Discover skills. Build trust. Get things done.**

PlugDot is a professional services marketplace that connects customers with independent professionals and service businesses. It provides a platform where people can discover service providers, explore their work, request services, compare quotations, manage bookings and build trusted professional relationships.

Our goal is to make finding and engaging reliable professionals simpler, more accessible and more transparent.

---

## Project Overview

PlugDot brings customers and service providers together through a single marketplace.

The platform supports:
- Customers looking for professional services.
- Independent professionals offering their skills.
- Registered businesses managing services and employees.
- Business staff and technicians handling assigned work.
- Administrators overseeing platform operations.

A user can operate as both a customer and a service provider.

## Core Features

### Customer
- Account registration and authentication.
- Discover and search for service providers.
- Browse provider profiles, services and portfolios.
- Submit service requests.
- Receive and compare quotations.
- Accept quotations and create bookings.
- Track booking progress.
- Review providers after completed bookings.

### Individual Providers
- Create and manage professional profiles.
- Publish services and pricing.
- Upload portfolios and work samples.
- Submit verification information.
- Receive and manage service requests.
- Prepare and submit quotations.
- Manage bookings and work history.

### Businesses
- Create and manage business profiles.
- Publish business services.
- Manage employees and technicians.
- Assign permissions and responsibilities.
- Receive service requests and submit quotations.
- Assign jobs and monitor service delivery.

### Administration
- Manage users and provider accounts.
- Review provider verification submissions.
- Moderate platform content.
- Monitor marketplace activity.
- Manage platform operations.

---

## Technology Stack

PlugDot uses a modern Java-based backend and an Angular-powered web and mobile frontend.

| Layer | Technology |
|---|---|
| Backend | Java |
| Backend Framework | Spring Boot |
| Security | Spring Security |
| Persistence | Spring Data JPA / Hibernate |
| Database | MySQL |
| Database Migrations | Flyway |
| Web Frontend | Angular |
| Mobile Application | Ionic + Angular |
| Native Mobile Runtime | Capacitor |
| API Documentation | OpenAPI |
| Testing | JUnit 5, Mockito, Testcontainers |
| Containerisation | Docker |
| Version Control | Git |

Compatible stable dependency versions will be pinned during project setup.

---

## System Architecture

PlugDot follows a **Modular Monolith Architecture**.

The application is organised around clearly separated business modules while remaining within a single backend application.

```text
                  ┌─────────────────────┐
                  │    PlugDot Clients  │
                  │                     │
                  │   Angular Web App   │
                  │   Ionic Mobile App  │
                  └──────────┬──────────┘
                             │
                         HTTPS / REST
                             │
                  ┌──────────▼──────────┐
                  │   Spring Boot API   │
                  │                     │
                  │  Controllers        │
                  │  Services           │
                  │  DTOs & Mappers     │
                  │  Security           │
                  └──────────┬──────────┘
                             │
                  ┌──────────▼──────────┐
                  │   Data Access Layer │
                  │                     │
                  │  Repositories       │
                  │  JPA / Hibernate    │
                  └──────────┬──────────┘
                             │
                  ┌──────────▼──────────┐
                  │       MySQL         │
                  └─────────────────────┘
```

### Backend Modules

The backend is organised around business capabilities:

- Authentication and authorisation
- User management
- Customer management
- Provider management
- Business management
- Provider verification
- Service categories
- Service listings
- Provider discovery
- Service requests
- Quotations
- Bookings
- Reviews
- Notifications
- Administration
- Shared components

---

## Engineering Standards

PlugDot is being developed with production-quality engineering practices in mind.

### Separation of Concerns

The backend follows strict architectural boundaries:

- Controllers handle HTTP requests and responses.
- Services contain business logic and return DTOs.
- Repositories handle data persistence.
- DTOs define API request and response contracts.
- Dedicated mappers handle entity-to-DTO and DTO-to-entity conversions.
- Controllers never access repositories directly.
- JPA entities are never exposed through API responses.
- Collection endpoints use pagination.
- Global exception handling provides consistent API errors.

### Test-Driven Development (TDD)

TDD is mandatory for feature development.

Every feature follows the RED → GREEN → REFACTOR approach:

- **RED:** Write a test that describes the expected behaviour and confirm that it fails for the intended reason.
- **GREEN:** Implement the minimum production code required to make the test pass.
- **REFACTOR:** Improve the implementation's structure, readability and maintainability without changing its behaviour. Run the tests again to confirm everything still passes.

Testing covers:
- Unit tests.
- Repository tests.
- Integration tests.
- REST API tests.
- Authentication and authorisation tests.
- Frontend tests.
- End-to-end tests.

Features are not considered complete simply because they work manually.

### Security

Security is considered throughout the development lifecycle.

Key considerations include:
- Secure password hashing.
- Authentication and role-based authorisation.
- Resource-level access control.
- Business ownership and membership validation.
- Input validation.
- Protection against IDOR and mass assignment vulnerabilities.
- Secure file upload handling.
- Rate limiting and abuse protection.
- Audit logging.
- Secure handling of sensitive information.

### Performance

Performance is a design requirement, not a last-minute optimisation.

The project prioritises:
- Efficient database queries.
- Appropriate database indexing.
- Pagination.
- Avoidance of N+1 query problems.
- Efficient entity relationships and fetching strategies.
- DTO projections and targeted queries where appropriate.
- Optimised frontend requests.
- Image optimisation.
- Monitoring and investigation of slow operations.

Initial performance targets include:
- Common API operations: p95 response time below 500 ms.
- Provider search: response time below 2 seconds.
- Monthly availability target: 99.5%.

These targets will be validated against defined workloads.

---

## Development Roadmap

PlugDot will be developed incrementally.

| Phase | Focus |
|---|---|
| 1 | Project foundation, architecture, database and security |
| 2 | Authentication, users and profiles |
| 3 | Provider services, portfolios and verification |
| 4 | Provider discovery and search |
| 5 | Service requests, quotations and bookings |
| 6 | Reviews and notifications |
| 7 | Administration, testing and deployment |

The initial release focuses on the core marketplace experience. Complex payment processing, AI matching, live GPS tracking and advanced accounting are outside the initial MVP scope.

---

## Getting Started

### Prerequisites

Install the following before development:

- Java 21 or a compatible project-required JDK.
- Node.js and npm.
- MySQL.
- Git.
- Docker.
- An IDE such as IntelliJ IDEA or Visual Studio Code.

### Clone the Repository

```bash
git clone <repository-url>
cd PlugDot
```

Detailed setup instructions, environment configuration and database migration procedures will be maintained as the respective components are implemented.

---

## Project Principles

The following principles guide development:

1. **Understand before implementing** — establish the requirement and its acceptance criteria.
2. **Design before coding** — consider architecture, data relationships and security.
3. **Test before implementation** — follow RED → GREEN → REFACTOR.
4. **Keep it simple** — avoid unnecessary complexity and infrastructure.
5. **Secure by design** — enforce permissions and validate data on the backend.
6. **Measure performance** — optimise based on evidence.
7. **Build for maintainability** — write readable, modular and testable code.

---

## Project Status

**Status:** In Development

PlugDot is currently being developed as an MVP, beginning with its technical foundation and core marketplace capabilities.

The initial target market is Lesotho, with potential expansion into other Southern African markets as the platform grows.

---

## Vision

We believe finding the right professional should be straightforward.

Whether someone needs a technician, designer, developer, consultant, contractor or another skilled professional, PlugDot aims to be the place where customers and professionals connect.

**Plug in. Find your people. Get things done.**
