# Users API

NestJS REST API for user registration, login, and profile access. The service stores users in MongoDB, issues JSON Web Tokens (JWT) on sign-up and sign-in, and restricts the user list to accounts with the `admin` role.

Interactive OpenAPI docs are served at [http://localhost:3000/api](http://localhost:3000/api).

## Features

- **JWT authentication** — sign-up and sign-in return a bearer token that expires in 1 hour. Protected routes read the token from the `Authorization` header.
- **Role-based authorization** — each user has a role of `admin` or `normal`. `GET /users/all` requires a valid JWT and the `admin` role. A signed-in `normal` user receives `401 Unauthorized`.
- **MongoDB persistence** — users are stored with Mongoose in the `users-app` database. Passwords are hashed with bcrypt before they are saved. Profile and list responses omit the password field.
- **Request validation** — a global `ValidationPipe` checks email, password, age, and mobile number on incoming bodies.
- **Swagger UI** — the API is documented at `/api`, including bearer-token authorization.

## Tech stack

Versions below are the ranges declared in `package.json`.

| Technology | Version | Role |
| --- | --- | --- |
| Node.js | 20+ recommended | Runtime |
| TypeScript | ^5.7.3 | Language |
| NestJS (`@nestjs/common`, `@nestjs/core`, `@nestjs/platform-express`) | ^11.0.1 | HTTP framework |
| `@nestjs/mongoose` | ^11.0.3 | NestJS MongoDB integration |
| Mongoose | ^8.15.1 | MongoDB ODM |
| MongoDB | local instance | Database |
| `@nestjs/jwt` | ^11.0.0 | JWT signing |
| `@nestjs/passport` | ^11.0.5 | Auth guards |
| Passport / `passport-jwt` | ^0.7.0 / ^4.0.1 | JWT strategy |
| bcrypt | ^6.0.0 | Password hashing |
| class-validator | ^0.14.2 | DTO validation |
| class-transformer | ^0.5.1 | DTO transformation |
| `@nestjs/swagger` | ^11.2.0 | OpenAPI docs |
| swagger-ui-express | ^5.0.1 | Swagger UI |

## API endpoints

Base URL: `http://localhost:3000`

| Method | Path | Auth / role | Description |
| --- | --- | --- | --- |
| `POST` | `/users/sign-up` | Public | Register a user and return a JWT. Duplicate emails return `400`. |
| `POST` | `/users/sign-in` | Public | Authenticate with email and password and return a JWT. Invalid credentials return `401`. |
| `GET` | `/users/my-profile` | JWT (`admin` or `normal`) | Return the authenticated user's profile without the password. |
| `GET` | `/users/all` | JWT + `admin` | Return every user except the requesting admin, without passwords. Non-admin callers receive `401`. |
| `GET` | `/api` | Public | Swagger UI for this API. |

Send the token on protected routes as:

```http
Authorization: Bearer <token>
```

### User roles

| Role | Value | Access |
| --- | --- | --- |
| Admin | `admin` | Own profile and the full user list |
| Normal | `normal` | Own profile only. This is the default when `role` is omitted at sign-up. |

### Request validation

**Sign-up** (`CreateUserDto`)

| Field | Rules |
| --- | --- |
| `email` | Valid email address |
| `password` | At least 8 characters; must contain a letter and a number |
| `fullName` | String |
| `age` | Number from 16 to 60 |
| `mobileNumber` | Exactly 11 characters and must start with `01` |
| `role` | Optional. `admin` or `normal`. Defaults to `normal`. |

**Sign-in** (`LoginUserDto`)

| Field | Rules |
| --- | --- |
| `email` | Valid email address |
| `password` | At least 8 characters; must contain a letter and a number |

## Getting started

### Prerequisites

- Node.js 20 or later
- npm
- MongoDB running locally on the default port (`27017`)

This project does not read environment variables. Connection settings are defined in source:

| Setting | Value | Location |
| --- | --- | --- |
| MongoDB URI | `mongodb://localhost/users-app` | `src/app.module.ts` |
| HTTP port | `3000` | `src/main.ts` |
| JWT secret | `your_jwt_secret` | `src/app.module.ts`, `src/users/users.module.ts`, `src/users/jwt.strategy.ts` |
| JWT lifetime | `1h` | JWT module registration |

Start MongoDB before the API. With a local `mongod` process, the default URI above is enough; the `users-app` database is created on first write.

### Install

```bash
git clone https://github.com/fady-ezzat-garras/Nest.js_lab2.git
cd Nest.js_lab2
npm install
```

### Run

```bash
# development with file watching
npm run start:dev

# one-off start
npm run start

# production build, then run compiled output
npm run build
npm run start:prod
```

The server listens on [http://localhost:3000](http://localhost:3000). Open [http://localhost:3000/api](http://localhost:3000/api) for Swagger UI.

### Other scripts

```bash
npm run lint        # ESLint
npm run format      # Prettier
npm run test        # unit tests
npm run test:e2e    # end-to-end tests
npm run test:cov    # unit tests with coverage
```

## Example requests

### Register a normal user

```bash
curl -X POST http://localhost:3000/users/sign-up \
  -H "Content-Type: application/json" \
  -d '{
    "email": "sayed@gmail.com",
    "password": "Password123",
    "fullName": "sayed hany",
    "age": 38,
    "mobileNumber": "01140943934",
    "role": "normal"
  }'
```

Successful response (`201`):

```json
{
  "token": "<jwt>"
}
```

### Register an admin user

```bash
curl -X POST http://localhost:3000/users/sign-up \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@example.com",
    "password": "Password123",
    "fullName": "Admin User",
    "age": 30,
    "mobileNumber": "01012345678",
    "role": "admin"
  }'
```

### Sign in

```bash
curl -X POST http://localhost:3000/users/sign-in \
  -H "Content-Type: application/json" \
  -d '{
    "email": "sayed@gmail.com",
    "password": "Password123"
  }'
```

Successful response (`200`):

```json
{
  "token": "<jwt>"
}
```

### Get the authenticated profile

```bash
curl http://localhost:3000/users/my-profile \
  -H "Authorization: Bearer <token>"
```

Example response (`200`):

```json
{
  "_id": "68408a2c09e9b4f31d345765",
  "email": "ahmed@gmail.com",
  "fullName": "mostafa hosny",
  "age": 30,
  "mobileNumber": "01140943934",
  "role": "normal",
  "__v": 0
}
```

### List all users (admin)

```bash
curl http://localhost:3000/users/all \
  -H "Authorization: Bearer <admin-token>"
```

A `normal` user calling this route receives:

```json
{
  "message": "Only admins can view all users",
  "error": "Unauthorized",
  "statusCode": 401
}
```

## Screenshots

The images below are Swagger UI captures of the flows above.

### User endpoints

<img src="userAPI.png" alt="User API Endpoints" title="User API Endpoints" style="width: 300px; border-radius: 15px; box-shadow: 0 8px 16px rgba(0,0,0,0.25); display: block; margin: 20px auto;" />

### Create a normal user

<img src="createNormal.png" alt="create user (Normal)" title="create user (Normal)" style="width: 300px; border-radius: 15px; box-shadow: 0 8px 16px rgba(0,0,0,0.25); display: block; margin: 20px auto;" />

### Sign in as a normal user

<img src="loginNormal.png" alt="login as normal" title="login as normal" style="width: 300px; border-radius: 15px; box-shadow: 0 8px 16px rgba(0,0,0,0.25); display: block; margin: 20px auto;" />

### Authorize with a bearer token

<img src="authorization.png" alt="authorizations (Add token)" title="authorizations (Add token)" style="width: 300px; border-radius: 15px; box-shadow: 0 8px 16px rgba(0,0,0,0.25); display: block; margin: 20px auto;" />

### Normal user profile

<img src="normalProfile.png" alt="normal profile" title="normal profile" style="width: 300px; border-radius: 15px; box-shadow: 0 8px 16px rgba(0,0,0,0.25); display: block; margin: 20px auto;" />

### All users as a normal user (unauthorized)

<img src="allUsersNormal.png" alt="All users as admin (Unauthorized)" title="All users as admin (Unauthorized)" style="width: 300px; border-radius: 15px; box-shadow: 0 8px 16px rgba(0,0,0,0.25); display: block; margin: 20px auto;" />

### Create an admin user

<img src="createAdmin.png" alt="create user (Admin)" title="create user (Admin)" style="width: 300px; border-radius: 15px; box-shadow: 0 8px 16px rgba(0,0,0,0.25); display: block; margin: 20px auto;" />

### Sign in as an admin

<img src="loginAdmin.png" alt="login as admin" title="login as admin" style="width: 300px; border-radius: 15px; box-shadow: 0 8px 16px rgba(0,0,0,0.25); display: block; margin: 20px auto;" />

### Authorize as an admin

<img src="authorization.png" alt="authorizations (Add token)" title="authorizations (Add token)" style="width: 300px; border-radius: 15px; box-shadow: 0 8px 16px rgba(0,0,0,0.25); display: block; margin: 20px auto;" />

### Admin profile

<img src="AdminProfile.png" alt="admin profile" title="admin profile" style="width: 300px; border-radius: 15px; box-shadow: 0 8px 16px rgba(0,0,0,0.25); display: block; margin: 20px auto;" />

### All users as an admin (authorized)

<img src="allUsers-admin.png" alt="All users as admin (Authorized)" title="All users as admin (Authorized)" style="width: 300px; border-radius: 15px; box-shadow: 0 8px 16px rgba(0,0,0,0.25); display: block; margin: 20px auto;" />

## Project structure

```text
src/
  main.ts                 # bootstrap, ValidationPipe, Swagger at /api
  app.module.ts           # MongoDB and JWT registration
  users/
    users.controller.ts   # HTTP routes
    users.service.ts      # sign-up, sign-in, profile, admin list
    jwt.strategy.ts       # Passport JWT strategy
    jwt-auth.guard.ts     # bearer-token guard
    dto/                  # sign-up and sign-in payloads
    schemas/user/         # Mongoose user schema and roles
```

## Author

**Fady Ezzat**

- GitHub: [https://github.com/fady-ezzat-garras](https://github.com/fady-ezzat-garras)
- LinkedIn: [https://www.linkedin.com/in/fady-ezzat-garras/](https://www.linkedin.com/in/fady-ezzat-garras/)
