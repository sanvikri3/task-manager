# Task Manager Application

A full-stack Task Manager application built using **Spring Boot**, **PostgreSQL (Neon Database)**, and **HTML/CSS/JavaScript**. The application allows users to create, view, update, complete, and delete tasks.

## Features

* Create new tasks
* View all tasks
* Mark tasks as completed/incomplete
* Update task descriptions
* Delete tasks
* Persistent cloud database storage using Neon PostgreSQL
* Responsive frontend using HTML, CSS, and JavaScript

## Tech Stack

### Backend

* Java 17
* Spring Boot
* Spring Data JPA
* PostgreSQL
* Maven

### Database

* Neon PostgreSQL (Cloud Hosted)

### Frontend

* HTML5
* CSS3
* JavaScript (Vanilla JS)

## Project Structure

```text
task-manager/
│
├── backend/
│   ├── src/main/java
│   ├── src/main/resources
│   ├── pom.xml
│   └── Dockerfile
│
└── frontend/
    ├── index.html
    ├── style.css
    └── script.js
```

## API Endpoints

### Get All Tasks

```http
GET /api/tasks
```

### Create Task

```http
POST /api/tasks
```

Request Body:

```json
{
  "title": "Learn Spring Boot",
  "description": "Complete CRUD project"
}
```

### Toggle Task Completion

```http
PUT /api/tasks/{id}
```

### Update Task Description

```http
PUT /api/tasks/updateDescription/{id}
```

Request Body:

```json
{
  "description": "Updated description"
}
```

### Delete Task

```http
DELETE /api/tasks/{id}
```

## Database Configuration

Update `application.properties`:

```properties
spring.datasource.url=YOUR_DATABASE_URL
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

## Running the Backend

```bash
mvn clean install
mvn spring-boot:run
```

Backend runs on:

```text
http://localhost:8080
```

## Running the Frontend

Open `index.html` directly in a browser or use VS Code Live Server.

Frontend URL:

```text
http://127.0.0.1:5500
```

Ensure the Spring Boot backend is running before using the frontend.

## Future Enhancements

* User Authentication & Authorization
* Task Categories
* Task Priority Levels
* Due Dates and Reminders
* Search and Filtering
* Docker Compose Deployment

## Author

Sanvi Kumari

B.Tech CSE | Full Stack Developer | Spring Boot Developer
