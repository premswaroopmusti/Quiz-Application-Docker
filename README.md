# Quiz Application – Dockerized Microservices Architecture

A Spring Boot-based Quiz Application redesigned from a monolithic application into a microservices architecture and packaged for deployment using Docker Compose.

The application separates question management from quiz management. The services communicate through Spring Cloud OpenFeign, register with a central Netflix Eureka Service Registry, and are accessed through a Spring Cloud API Gateway.

This repository contains the complete source code of the four Spring Boot microservices, along with Docker Compose configuration and PostgreSQL initialization scripts.

The application runs using prebuilt Docker images published on Docker Hub. You do not need to build the application locally or install Maven to start the services.

The project demonstrates microservices architecture, service discovery, client-side load balancing, synchronous inter-service communication, REST API design, Docker containerization, and independent database configuration

