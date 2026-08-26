# Spring Boot API Project

![Build Status](https://img.shields.io/badge/build-passing-brightgreen) ![License](https://img.shields.io/badge/license-MIT-blue) ![Java Version](https://img.shields.io/badge/java-15-orange)

### Overview
This project is a foundational RESTful API built with **Spring Boot** to manage student records through a layered architecture.


### Features
* **Layered Architecture**: Implements clear separation between API, service, and data access layers.
* **Database Integration**: Full connectivity with *PostgreSQL* using *Spring Data JPA*.
* **RESTful Endpoints**: Supports standard CRUD operations including GET, POST, and DELETE.
* **Dependency Injection**: Utilizes Spring's inversion of control for maintainable code.

### Installation
1. **Prerequisites**: Ensure you have *Java 15* or higher and *PostgreSQL* installed and running.
2. **Database Setup**: Create a database named `student` in your *PostgreSQL* instance.
3. **Clone the Repository**:
   bash
   git clone <repository-url>
   cd demo
   
4. **Build the Application**:
   bash
   ./mvnw clean install
   

### Usage
Once the application is running, you can access the API via the following base path: `http://localhost:8080/api/v1/student`.

* **Fetch Students**: `GET` request to the base URL.
* **Register Student**: `POST` request to the base URL with a JSON payload.
* **Delete Student**: `DELETE` request to `/api/v1/student/{id}`.

### Contributing
We welcome contributions to improve this project. Please read our [CONTRIBUTING.md](CONTRIBUTING.md) guide before submitting a pull request.

### License
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for more details.