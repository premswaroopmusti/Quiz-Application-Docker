# Quiz Application – Dockerized Microservices Architecture

A **Spring Boot-based Quiz Application** redesigned from a **monolithic application** into a **microservices architecture** and packaged for deployment using **Docker Compose.**

The application separates **question management** from **quiz management.** The services communicate through **Spring Cloud OpenFeign**, register with a **central Netflix Eureka Service Registry**, and are accessed through a **Spring Cloud API Gateway.**

This repository contains the **complete source code** of the **four Spring Boot microservices**, along with **Docker Compose configuration** and **PostgreSQL initialization scripts.**

The application runs using **prebuilt Docker images** published on **Docker Hub**. You do not need to build the application locally or install Maven to start the services.

The project demonstrates **microservices architecture, service discovery, client-side load balancing, synchronous inter-service communication, REST API design, Docker containerization, and independent database configuration.**

---

## Table of Contents

1. [Project Evolution](#project-evolution)
2. [Architecture](#architecture)
3. [Docker Deployment](#docker-deployment)
4. [Services](#services)
5. [Technology Stack](#technology-stack)
6. [Database Design](#database-design)
7. [API Gateway Routes](#api-gateway-routes)
8. [API Documentation](#api-documentation)
9. [Application Flow](#application-flow)
10. [Load Balancing](#load-balancing)
11. [Concepts Demonstrated](#concepts-demonstrated)
12. [Current Scope and Notes](#current-scope-and-notes)
13. [Future Enhancements](#future-enhancements)
14. [Author](#author)

---

## Project Evolution

### 1. Monolithic Version – QuizApp

The application was initially developed as a single Spring Boot application containing:

- Question Controller and Question Service
- Quiz Controller and Quiz Service
- Question and Quiz repositories (DAOs)
- Question, Quiz, QuestionWrapper, and Response models

In this version, quiz creation, question retrieval, and score calculation were handled within the same application.

### 2. Microservices Version

The monolithic application was then used as the reference for a separate microservices implementation.

Responsibilities were divided into independent services:

- **Question Service:** Owns question data and provides question-related APIs.
- **Quiz Service:** Creates quizzes, stores question IDs, retrieves quiz questions, and submits answers.
- **Eureka Service Registry:** Maintains registered service instances and supports service discovery.
- **API Gateway:** Provides a common entry point and routes client requests to backend services.

The original monolithic application remains separate and unchanged.

---

## Architecture

The application follows a microservices architecture with Docker Compose managing the services and databases.

### Architecture Overview

```text
                    Client / Postman
                           |
                           | HTTP
                           v
                 +----------------------+
                 |     API Gateway      |
                 |      Port: 8765      |
                 +----------------------+
                           |
                    /quiz-service/**
                           |
                           v
                 +----------------------+
                 |     Quiz Service     |
                 |      Port: 8090      |
                 +----------------------+
                           |
                           | Spring Cloud OpenFeign
                           | @FeignClient("QUESTION-SERVICE")
                           v
                 +----------------------+
                 |   Question Service   |
                 |      Port: 8080      |
                 +----------------------+
                           |
                           v
                 +----------------------+
                 |      question-db     |
                 |      PostgreSQL      |
                 |      Port: 5435      |
                 +----------------------+

                 +----------------------+
                 |   Service Registry   |
                 |      Port: 8761      |
                 +----------------------+

                 +----------------------+
                 |        quiz-db       |
                 |      PostgreSQL      |
                 |      Port: 5434      |
                 +----------------------+

```

<img width="1126" height="480" alt="image" src="https://github.com/user-attachments/assets/7745746f-8a33-4441-b58f-5fa99a1bba1e" />

<img width="1050" height="600" alt="image" src="https://github.com/user-attachments/assets/f82ddfb3-6148-4c4a-941d-21de34b21dc1" />

---

## Docker Deployment

The application is containerized using Docker and orchestrated using Docker Compose.

The four Spring Boot microservices are available as prebuilt Docker images on Docker Hub.

### Docker Hub Images

| Service | Docker Hub Image |
|---|---|
| Service Registry | `premswaroopmusti/service-registry:v1` |
| Question Service | `premswaroopmusti/question-service:v1` |
| Quiz Service | `premswaroopmusti/quiz-service:v1` |
| API Gateway | `premswaroopmusti/api-gateway:v1` |

### Prerequisites

- Docker Desktop installed and running.
- Git installed.

No local Java or Maven installation is required to run the application using Docker Compose.

### Run the Application

**Clone the repository:**

```bash
git clone https://github.com/premswaroopmusti/Quiz-Application-Docker.git
```

**Navigate into the project:**

```
cd Quiz-Application-Docker
```

**Start all services:**

```
docker compose up -d
```

Docker Compose automatically pulls the required images from Docker Hub and starts all six containers.

**Verify Running Containers**

```
docker compose ps
```


---

## Services

### 1. Question Service

Question Service is responsible for managing question data and performing question-related operations.

**Responsibilities**

- Retrieve all questions.
- Retrieve questions by category.
- Add questions.
- Select a requested number of random question IDs for a category.
- Retrieve question details for a supplied list of IDs.
- Calculate scores by comparing submitted answers with the correct answers.

**Question Model**

The Question entity contains:

- id
- questionTitle
- option1
- option2
- option3
- option4
- rightAnswer
- difficultylevel
- category

**Question Response Model**

`QuestionWrapper` is used to return question details and the four options without exposing the `rightAnswer` field.

**Persistence**

- Database: PostgreSQL
- Container: `question-db`

### 2. Quiz Service

Quiz Service manages quiz creation and quiz-related operations.

It does not directly own the question records. Instead, it communicates with Question Service to obtain question IDs, question details, and scores.

**Responsibilities**

- Create a quiz using a category, number of questions, and title.
- Store the generated question IDs with the quiz.
- Retrieve quiz questions using a quiz ID.
- Submit answers and request score calculation from Question Service.

**Quiz Model**

The Quiz entity contains:

- id
- title
- questionIds – a list of question IDs stored using JPA `@ElementCollection`.

`QuizDto` is used as the request model for quiz creation.

**Persistence**

- Database: PostgreSQL
- Container: `quiz-db`

**OpenFeign Integration**

Quiz Service declares a Feign client:

```java
@FeignClient("QUESTION-SERVICE")
public interface QuizInterface {
    // Question Service API mappings
}
```

The Feign client calls Question Service to generate question IDs, retrieve question details, and calculate scores.

### 3. Eureka Service Registry
The Service Registry provides a central place for service registration and discovery.

**Implementation**

- Uses Spring Cloud Netflix Eureka Server.
- Enables the server using @EnableEurekaServer.
  
**Dashboard**

Open the Eureka dashboard:

`http://localhost:8761`

The dashboard can be used to view registered application instances and their status.

### 4. API Gateway
The API Gateway provides a single entry point for client requests and forwards requests to the appropriate backend service.

**Implementation**

- Spring Cloud Gateway Server MVC (Servlet-based Gateway).
- Eureka Client for service discovery.
  
**How the Route Works**

A client sends:

`http://localhost:8765/quiz-service/quiz/get/1`

The Gateway:
1. Matches the /quiz-service/** path.
2. Uses lb://quiz-service to resolve a Quiz Service instance through service discovery and Spring Cloud LoadBalancer.
3. Removes the first path segment (/quiz-service) using StripPrefix=1.
4. Forwards /quiz/get/1 to Quiz Service.

---

## Technology Stack

| Category | Technology |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot 4.1.2 |
| Microservices | Spring Cloud |
| API Development | Spring Web MVC, REST APIs |
| API Gateway | Spring Cloud Gateway Server MVC |
| Service Discovery | Spring Cloud Netflix Eureka Server and Client |
| Inter-service Communication | Spring Cloud OpenFeign |
| Load Balancing | Spring Cloud LoadBalancer |
| Persistence | Spring Data JPA, Hibernate |
| Databases | PostgreSQL 17 |
| Boilerplate Reduction | Project Lombok |
| Build and Dependency Management | Maven |
| Containerization | Docker |
| Container Orchestration | Docker Compose |
| API Testing | Postman |
| Database Administration | pgAdmin 4 |
| IDE | IntelliJ IDEA |

---

## Database Design

The application uses two independent PostgreSQL databases.

### 1. Question Database – questiondb

- Used by Question Service.
- Stores question details.
- Contains category, difficulty level, question title, four options, and the correct answer.
- Initialized with 10 sample Java questions using a PostgreSQL initialization script.

### 2. Quiz Database – quizdb

- Used by Quiz Service.
- Stores quiz details.
- Stores the generated question IDs associated with each quiz.
- Uses JPA `@ElementCollection` for the question ID list.

### Database Persistence

Docker Compose uses named volumes to persist PostgreSQL data.

The database data remains available when containers are stopped and recreated.

The Question DB initialization script runs automatically when PostgreSQL initializes a fresh, empty database volume. It does not execute again when an existing database volume is reused.

---

## API Gateway Routes

The API Gateway exposes the Quiz Service through the following route:

| Gateway Path | Destination |
|---|---|
| `/quiz-service/**` | `lb://quiz-service` |

The Gateway removes the `/quiz-service` prefix before forwarding requests to Quiz Service.

Question Service APIs are accessed internally by Quiz Service through OpenFeign. There is no separate public Gateway route for Question Service in the supplied configuration.

---

## API Documentation

All client requests are sent through the API Gateway at:

`http://localhost:8765`

### 1. Create a Quiz

Creates a quiz for the specified category and number of questions.

**Endpoint**

`POST /quiz-service/quiz/create`

**Request Body**

```json
{
  "category": "Java",
  "numQuestions": 5,
  "title": "Java Quiz"
}
```

**Expected Response**

```
201 Created
```

The response contains the created quiz details, including its generated quiz ID.

### 2. Get Quiz Questions
Retrieves the questions associated with a quiz.

**Endpoint**

`GET /quiz-service/quiz/get/{id}`


**Example**

`GET http://localhost:8765/quiz-service/quiz/get/1`

Replace 1 with the quiz ID returned by the Create a Quiz API.

The response contains the quiz details and question information without exposing the correct answers.

### 3. Submit Quiz Answers
Submits answers for a quiz and retrieves the calculated score.

**Endpoint**


`POST /quiz-service/quiz/submit/{id}`

Replace {id} with the quiz ID returned during quiz creation.

The request body must contain the answer responses expected by the Quiz Service.

The Quiz Service forwards the submitted answers to Question Service for score calculation.

---

## Application Flow

The application follows this sequence when a client creates and retrieves a quiz:

1. The client sends a request to the API Gateway.
2. The API Gateway forwards the request to Quiz Service using Eureka-based service discovery.
3. Quiz Service receives the quiz creation request.
4. Quiz Service calls Question Service through Spring Cloud OpenFeign.
5. Question Service selects random question IDs based on the requested category.
6. Quiz Service stores the quiz details and question IDs in quizdb.
7. When the client requests the quiz, Quiz Service retrieves the stored question IDs.
8. Quiz Service calls Question Service to retrieve the corresponding question details.
9. Question Service returns the question details without exposing the correct answers.
10. Quiz Service returns the quiz response to the client.

For answer submission, Quiz Service forwards the submitted answers to Question Service, which calculates and returns the score.

---

## Load Balancing

The application uses Eureka Service Discovery and Spring Cloud LoadBalancer.

Quiz Service communicates with Question Service using its logical service name:

`QUESTION-SERVICE`

Instead of specifying a fixed host and port, OpenFeign resolves the service through Eureka.

During the original microservices testing, two Question Service instances were started on ports 8080 and 8081 to demonstrate client-side load balancing.

The Docker Compose configuration in this repository runs one Question Service instance by default.

---

## Concepts Demonstrated

- Monolithic application to microservices migration.
- Service decomposition and independent responsibilities.
- Netflix Eureka Service Discovery.
- Spring Cloud API Gateway.
- Spring Cloud OpenFeign for synchronous inter-service communication.
- Client-side load balancing.
- REST API development.
- Spring Data JPA and Hibernate.
- Independent PostgreSQL databases.
- JPA `@ElementCollection`.
- Docker images and containers.
- Docker Hub image publishing and pulling.
- Docker Compose orchestration.
- PostgreSQL initialization scripts.
- Docker named volumes for persistent database storage.

---

## Current Scope and Notes

- The application consists of four Spring Boot microservices and two PostgreSQL databases.
- Docker Compose starts all six containers.
- The four Spring Boot services use prebuilt Docker Hub images.
- The complete Java source code is included in this repository and can be opened in IntelliJ IDEA.
- Running the application does not require building the Java projects locally.
- Changes made to the source code do not automatically update the running Docker containers. Updated Docker images must be built and published separately.
- The Question DB is initialized with 10 sample Java questions when its database volume is created for the first time.
- The Quiz DB starts empty. Create a quiz using the Create a Quiz API before retrieving or submitting a quiz.
- PostgreSQL data is persisted using Docker named volumes.

---

## Future Enhancements

Potential improvements for future versions include:

- Add centralized configuration management.
- Add distributed tracing and centralized logging.
- Add health checks, metrics, and monitoring.
- Add circuit breakers, timeouts, and retry policies for inter-service calls.
- Add automated testing and CI/CD pipelines.

---

## Author

**Prem Swaroop**

