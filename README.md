# Spring Boot JWT Authentication (MySQL)

Stateless JWT authentication with Spring Security 6 and MySQL. Users sign up, log in to receive a signed token, and send it as a `Bearer` header to reach protected endpoints.

This is the MySQL variant of [spring-jwt-auth](https://github.com/sammoww/spring-jwt-auth), which uses PostgreSQL.

## How it works

1. `POST /auth/signup` stores the user with a BCrypt-hashed password.
2. `POST /auth/login` authenticates the user and returns a JWT plus its expiry time.
3. On every later request, `JwtAuthenticationFilter` validates the token and sets the Spring Security context. No server-side session is kept.
4. A global exception handler returns clean error responses for bad credentials, expired tokens and invalid signatures.

## Tech stack

Java 17 · Spring Boot 3.4 · Spring Security 6 · JJWT 0.11 · Spring Data JPA · MySQL · Maven

## API

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/auth/signup` | none | Register a new user |
| POST | `/auth/login` | none | Get a JWT |
| GET | `/users/me` | Bearer | Current user's profile |
| GET | `/users/` | Bearer | List all users |

## Running locally

Requirements: Java 17+, MySQL 8, with a database called `taskdb`.

```bash
export DB_USERNAME=root
export DB_PASSWORD=your_password
export JWT_SECRET=$(openssl rand -base64 32)
./mvnw spring-boot:run
```

The API starts on `http://localhost:8005`.

```bash
curl -X POST localhost:8005/auth/signup -H 'Content-Type: application/json' \
  -d '{"fullName":"Test User","email":"test@example.com","password":"secret123"}'
curl -X POST localhost:8005/auth/login -H 'Content-Type: application/json' \
  -d '{"email":"test@example.com","password":"secret123"}'
```
