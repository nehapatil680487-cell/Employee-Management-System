\# Employee-Management-System



A Full Stack Employee Management System built using React, Spring Boot, Spring Security, JWT Authentication, Hibernate, JPA, and MySQL.



The application provides secure employee management with role-based access control and token-based authentication.



\---



\## Features



\### Authentication \& Security



\- User Registration

\- User Login

\- JWT Authentication

\- Role-Based Authorization

\- BCrypt Password Encryption

\- Protected REST APIs



\### Employee Management



\- Add Employee

\- View Employees

\- Update Employee

\- Delete Employee

\- Search Employee Records



\### Frontend Features



\- React Components

\- Responsive UI

\- API Integration with Axios

\- Authentication Handling

\- Protected Routes



\---



\## Technology Stack



\### Frontend



\- React.js

\- JavaScript

\- HTML5

\- CSS3

\- Axios

\- Bootstrap



\### Backend



\- Java 21

\- Spring Boot 3

\- Spring Security 6

\- JWT

\- Spring Data JPA

\- Hibernate

\- Maven



\### Database



\- MySQL



\---



\## Project Architecture



```text

React Frontend

&#x20;     │

&#x20;     ▼

Spring Boot REST APIs

&#x20;     │

&#x20;     ▼

Spring Security + JWT

&#x20;     │

&#x20;     ▼

Spring Data JPA

&#x20;     │

&#x20;     ▼

MySQL Database

```



\---



\## Project Structure



```text

Employee-Management-System

│

├── Employe\_Mgt\_Backend

│   ├── src

│   ├── pom.xml

│   └── ...

│

├── employee\_mgt\_frontend

│   ├── src

│   ├── public

│   ├── package.json

│   └── ...

│

└── README.md

```



\---



\## Setup Instructions



\### Clone Repository



```bash

git clone https://github.com/yourusername/Employee-Management-System.git

```



\---



\### Backend Setup



```bash

cd Employe\_Mgt\_Backend

mvn clean install

mvn spring-boot:run

```



Backend runs on:



```text

http://localhost:8080

```



\---



\### Frontend Setup



```bash

cd employee\_mgt\_frontend

npm install

npm start

```



Frontend runs on:



```text

http://localhost:3000

```



\---



\## API Endpoints



\### Authentication



```http

POST /auth/register

POST /auth/login

```



\### Employees



```http

GET    /employees

GET    /employees/{id}

POST   /employees

PUT    /employees/{id}

DELETE /employees/{id}

```



\---



\## Security



| Role | Permissions |

|--------|-------------|

| ADMIN | Full CRUD Access |

| USER | Read Access |



\---











