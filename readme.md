# ShopSphere E-Commerce

ShopSphere is a full-stack e-commerce application built with Spring Boot and Angular.

## Features

- Product catalog and category browsing
- Shopping basket management
- User registration and login
- JWT-based authentication and authorization
- Order and checkout workflows
- Responsive Angular user interface

## Technology Stack

### Backend

- Java 21
- Spring Boot 3.2
- Spring Data JPA
- Spring Security
- JWT
- MySQL
- Redis

### Frontend

- Angular
- TypeScript
- Bootstrap
- Font Awesome

## Project Structure

- `src/` - Spring Boot backend source and configuration
- `client/` - Angular frontend application
- `docker/` - Docker-related configuration
- `pom.xml` - Maven backend configuration

## Getting Started

### Prerequisites

- Java 21
- Node.js and npm
- MySQL
- Redis

### Backend

1. Configure the database and Redis settings in `src/main/resources/application.properties`.
2. Start the backend:

   ```bash
   ./mvnw spring-boot:run
   ```

### Frontend

1. Navigate to the frontend directory:

   ```bash
   cd client
   ```

2. Install dependencies and start the development server:

   ```bash
   npm install
   npm start
   ```

## Author

Developed by **Abhishrut Singh**.
