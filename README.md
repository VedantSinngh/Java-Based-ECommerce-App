# E-Commerce Microservices Platform

Scalable, event-driven microservices architecture for an e-commerce platform built with Spring Boot and Spring Cloud.

---

## Features

* **Product Service** – Catalog management (MongoDB)
* **Inventory Service** – Real-time inventory tracking (MySQL)
* **Order Service** – Event-driven order processing
* **Notification Service** – Email notifications
* **API Gateway** – Single entry point, routing & load balancing
* **Event-Driven Architecture** – Apache Kafka for async communication
* **Containerized** – Docker & Docker Compose
* **API Documentation** – Swagger UI

---

## Tech Stack

* **Backend**: Java 21, Spring Boot 3.3, Spring Cloud 2023
* **Database**: MongoDB, MySQL
* **Messaging**: Apache Kafka
* **DevOps**: Docker & Docker Compose

---

## Prerequisites

* Java 21+
* Docker Desktop
* Maven 3.9+
* Git

---

## Quick Start

```bash
git clone <repository-url>
cd spring-boot-microservices
mvn clean install
docker-compose up -d
docker-compose ps
```

---

## Services & URLs

| Service              | URL                                            | Port |
| -------------------- | ---------------------------------------------- | ---- |
| API Gateway          | [http://localhost:8080](http://localhost:8080) | 8080 |
| Product Service      | [http://localhost:8081](http://localhost:8081) | 8081 |
| Inventory Service    | [http://localhost:8082](http://localhost:8082) | 8082 |
| Order Service        | [http://localhost:8083](http://localhost:8083) | 8083 |
| Notification Service | [http://localhost:8084](http://localhost:8084) | 8084 |
| Kafka UI             | [http://localhost:8086](http://localhost:8086) | 8086 |

---

## API Documentation

* **API Gateway** – [Swagger UI](http://localhost:8080/swagger-ui.html)
* **Product Service** – [Swagger UI](http://localhost:8081/swagger-ui.html)
* **Inventory Service** – [Swagger UI](http://localhost:8082/swagger-ui.html)
* **Order Service** – [Swagger UI](http://localhost:8083/swagger-ui.html)

---

## Project Structure

```
.
├── api-gateway/
├── product-service/
├── order-service/
├── inventory-service/
├── notification-service/
└── docker-compose.yml
```

---

## Communication

* **Synchronous** – REST APIs
* **Asynchronous** – Kafka events

---

## Testing

* Run all services tests:

```bash
mvn test
```

* Individual service tests:

```bash
cd <service-directory>
mvn test
```

---

## Debugging

```bash
docker-compose stop <service>
cd <service-directory>
mvn spring-boot:run -Dspring-boot.run.jvmArguments="-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005"
```

---

## Clean Up

```bash
docker-compose down -v
```
