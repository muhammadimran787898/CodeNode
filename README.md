# Enterprise-Level Node.js Architecture

This project provides a robust, scalable, and secure architecture for a Node.js Express application.

## Core Features
1.  **Architecture**: Clean directory structure (`src/controllers`, `src/services`, `src/models`, etc.).
2.  **Authentication**: Modern JWT-based authentication using **Access Tokens** and **Refresh Tokens**.
    *   **Access Token**: Short-lived, sent in the `Authorization` header.
    *   **Refresh Token**: Long-lived, stored in a **`Secure`, `HttpOnly` cookie** to prevent XSS.
3.  **Documentation**: Automated API documentation using **Swagger (OpenAPI 3.0.0)**. Access at `/api-docs`.
4.  **Validation**: Strict request data validation using **Zod**.
5.  **Security**:
    *   `cors` configuration with credential support.
    *   `cookie-parser` for secure token management.
    *   Input sanitization (minimal example via `express.json`).
4.  **Error Handling**:
    *   Global error middleware with stack traces in development.
    *   Custom `AppError` class for operational errors.
    *   Handling of `unhandledRejection` and `uncaughtException`.
5.  **Utilities**:
    *   Environment-based configuration.
    *   Basic logging system.

## Directory Structure
- `src/config`: Environment variables and app configuration.
- `src/controllers`: Request handlers and application logic.
- `src/middlewares`: Security (auth) and global error handlers.
- `src/routes`: API endpoint definitions.
- `src/services`: Business logic and data access abstraction.
- `src/utils`: Helper functions (JWT, Logger, Custom Errors).

## Getting Started
1. Set secrets in `.env`.
2. Install dependencies: `npm install`.
3. Start development: `npm run dev`.

## APIs
- `POST /api/v1/auth/login`: Authenticate and receive tokens.
- `POST /api/v1/auth/refresh-token`: Get a new access token using the refresh cookie.
- `POST /api/v1/auth/logout`: Clear the refresh cookie.
- `GET /api/v1/users/me`: Protected route example.
