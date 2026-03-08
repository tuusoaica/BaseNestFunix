# NestJS Auth API (PostgreSQL & Prisma)

A robust NestJS backend application implementing user management and JWT-based authentication, refactored to use PostgreSQL and Prisma ORM.

## 🚀 Overview

This project provides a professional-grade starting point for a NestJS application with built-in:
- **User Management**: Registration and user profile handling (using PostgreSQL).
- **Authentication**: Secure JWT-based authentication using Passport.
- **API Documentation**: Fully interactive Swagger UI.
- **Database Integration**: PostgreSQL connectivity via Prisma ORM.
- **Containerization**: Ready-to-use Docker and Docker Compose configuration.

---

## 🛠 Tech Stack

- **Core**: [NestJS](https://nestjs.com/) (v11+)
- **Language**: TypeScript
- **Database**: [PostgreSQL](https://www.postgresql.org/) with [Prisma](https://www.prisma.io/)
- **Security**: [Passport.js](http://www.passportjs.org/), [JWT](https://jwt.io/), [bcrypt](https://github.com/kelektiv/node.bcrypt.js)
- **Documentation**: [Swagger (OpenAPI)](https://swagger.io/)
- **Infrastructure**: Docker, Docker Compose

---

## 📂 Project Structure

```text
src/
├── prisma/          # Global Prisma Service and Module
├── auth/            # Authentication logic, JWT strategies, and guards
│   ├── dto/         # Data Transfer Objects for Auth
│   ├── auth.controller.ts
│   ├── auth.module.ts
│   ├── auth.service.ts
│   └── jwt.strategy.ts
├── users/           # User resource management
│   ├── dto/         # Data Transfer Objects for Users
│   ├── users.controller.ts
│   ├── users.module.ts
│   └── users.service.ts
├── app.module.ts    # Main application module (config & Prisma setup)
└── main.ts          # Application entry point & Swagger configuration
prisma/
└── schema.prisma    # Prisma schema definition
```

---

## ⚙️ Setup & Installation

### 1. Prerequisites
- Node.js (v18+)
- PostgreSQL (Local or Cloud)
- Docker (Optional)

### 2. Environment Configuration
Copy the `.env.example` to `.env` and fill in your details:
```bash
cp .env.example .env
```
Ensure `DATABASE_URL` (PostgreSQL connection string) and `JWT_SECRET` are correctly set.

### 3. Install Dependencies
```bash
npm install
```

### 4. Database Migration
Run the following command to sync your database with the Prisma schema:
```bash
npx prisma migrate dev --name init
```

### 5. Running the Application
**Development Mode:**
```bash
npm run start:dev
```

**Using Docker:**
```bash
docker-compose up --build
```

---

## 📖 API Documentation

Once the application is running, you can access the interactive Swagger documentation at:
- **URL**: `http://localhost:3000/api`

This UI allows you to explore all available endpoints, see request/response schemas, and test the API directly from your browser.

---

## 🧪 Testing

```bash
# Unit tests
npm run test

# e2e tests
npm run test:e2e

# Test coverage
npm run test:cov
```
