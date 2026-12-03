# Quiz Application – Dockerized Microservices Architecture

A Spring Boot-based Quiz Application redesigned from a monolithic application into a microservices architecture and packaged for deployment using Docker Compose.

The application separates question management from quiz management. The services communicate through Spring Cloud OpenFeign, register with a central Netflix Eureka Service Registry, and are accessed through a Spring Cloud API Gateway.

This repository contains the complete source code of the four Spring Boot microservices, along with Docker Compose configuration and PostgreSQL initialization scripts.

The application runs using prebuilt Docker images published on Docker Hub. You do not need to build the application locally or install Maven to start the services.

The project demonstrates microservices architecture, service discovery, client-side load balancing, synchronous inter-service communication, REST API design, Docker containerization, and independent database configuration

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

