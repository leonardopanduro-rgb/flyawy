# Flyawy API

Spring Boot API for the Fly Away Travel flight booking lab.

The code is organized like the class screenshots:

```text
src/main/java/com/example/s7solution
├── controller
├── dto
├── model
├── repository
└── service
```

## Main endpoints

- `POST /flights/create`: public flight creation with `RequestFlightDTO`.
- `POST /users/register`: public user registration with `RequestUserDTO`.
- `POST /auth/login`: public login, returns `{ "token": "<jwt>" }`.
- `GET /flights/search`: protected flight search by `flightNumber`, `airlineName`, `departureFrom`, `departureTo`.
- `POST /flights/book`: protected booking using `{ "flightId": ... }`.
- `GET /flight/book/{id}`: protected booking lookup required by the lab.
- `DELETE /cleanup`: public database cleanup for tests.

## Run

```powershell
.\mvnw.cmd spring-boot:run
```

The default database is in-memory H2. PostgreSQL can be configured with environment variables:

```properties
DB_URL=jdbc:postgresql://localhost:5432/flyawy
DB_USER=postgres
DB_PASSWORD=postgres
DB_DRIVER=org.postgresql.Driver
```
