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

## Application Overview

The following diagrams illustrate the backend structure, frontend structure, and application flow.

### Backend Structure

![Backend structure](https://github.com/rahulsahay19/Blog-Images/assets/3886381/3a62b6c5-6d93-464d-b839-fe59e029f5e0)

### Frontend Structure

![Frontend structure](https://github.com/rahulsahay19/Blog-Images/assets/3886381/828864a9-2828-49be-bb29-81d1a3a7bef2)

### Application Flow

![Application flow 1](https://github.com/rahulsahay19/Blog-Images/assets/3886381/07216dbf-893e-44d5-8bb0-08279e2ad7d1)

![Application flow 2](https://github.com/rahulsahay19/Blog-Images/assets/3886381/ae496c3d-9a2f-4b28-888e-d2529153c0e6)

![Application flow 3](https://github.com/rahulsahay19/Blog-Images/assets/3886381/c172e9d1-ef2c-48a5-b39b-43d061302494)

![Application flow 4](https://github.com/rahulsahay19/Blog-Images/assets/3886381/8ba3203b-180e-4bdc-bf95-9d0244807626)

![Application flow 5](https://github.com/rahulsahay19/Blog-Images/assets/3886381/67759f82-82c6-441c-a9f9-82504b14b3ee)

![Application flow 6](https://github.com/rahulsahay19/Blog-Images/assets/3886381/3efeaaae-f61f-4775-8d0e-a4621e2e2e83)

![Application flow 7](https://github.com/rahulsahay19/Blog-Images/assets/3886381/7d90509f-3697-430b-9040-0782bb80edfb)

![Application flow 8](https://github.com/rahulsahay19/Blog-Images/assets/3886381/9481896f-3fa2-4114-9173-df523444fa6b)

![Application flow 9](https://github.com/rahulsahay19/Blog-Images/assets/3886381/c486930a-2928-4305-968c-134d9479c321)

![Application flow 10](https://github.com/rahulsahay19/Blog-Images/assets/3886381/b12573a7-bac8-47de-9ca5-c7747273b0e7)

![Application flow 11](https://github.com/rahulsahay19/Blog-Images/assets/3886381/f9b42116-2782-4f14-8e41-e08ae0a45a6f)

![Application flow 12](https://github.com/rahulsahay19/Blog-Images/assets/3886381/1b29163b-480a-4b9e-a8e3-c362874bb720)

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
