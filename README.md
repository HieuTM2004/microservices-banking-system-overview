# Microservices-Based Banking System

This is a personal project designed to simulate a complete core banking system using a distributed microservices architecture. It was developed to deepen my understanding of system design, asynchronous communication, and modern backend technologies, inspired by my internship experience in the fintech sector.

## System Architecture

_You can create a simple architecture diagram using a tool like diagrams.net (draw.io) and embed the image here for a huge professional bonus!_

The system consists of 8 distinct services, each with a single responsibility:

| Service         | Description                                                                                                                         | GitHub Repository                         |
| :-------------- | :---------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------- |
| **GATEWAY**     | The single entry point for all client requests, responsible for routing traffic to the correct internal service.                    | https://github.com/trananhvu14785/gateway |
| **AUTH**        | Manages user authentication (signup, signin) and authorization using JWT. Orchestrates calls to other services during registration. | https://github.com/trananhvu14785/auth    |
| **CUSTOMER**    | Acts as the Single Source of Truth for all customer data (CIF - Customer Information File).                                         | https://github.com/HieuTM2004/customer    |
| **ORIGINATION** | Handles the business logic for new product applications, such as loans or credit cards.                                             | https://github.com/HieuTM2004/origination |
| **CORE**        | Manages core banking products and service offerings.                                                                                | https://github.com/HieuTM2004/core        |
| **MESSAGE**     | A Kafka Producer service responsible for publishing events (e.g., `USER_REGISTERED`) to message queues for asynchronous processing. | https://github.com/HieuTM2004/message     |
| **EMAIL**       | A Kafka Consumer service that listens for events and handles sending emails, decoupling it from core transactions.                  | https://github.com/HieuTM2004/email       |
| **COMMON**      | A shared library containing common code for security, exception handling, DTOs, etc., used as a dependency by other services.       | https://github.com/trananhvu14785/common  |

## Key Technologies & Concepts

- **Backend:** Java 17+, Spring Boot 3
- **Communication:** REST API (Synchronous), Apache Kafka (Asynchronous, Event-Driven)
- **Database:** PostgreSQL with Flyway for schema migration
- **Caching:** Redis
- **Security:** Spring Security, JWT
- **Containerization:** Docker
- **Architecture Patterns:** Microservices, API Gateway, CQRS (implied), Service Discovery (potential extension)
- **Best Practices:** Centralized Configuration, Shared Library for Cross-Cutting Concerns (AOP)
