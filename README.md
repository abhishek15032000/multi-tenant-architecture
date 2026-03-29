# Multi-Tenant Architecture API in Go

This project demonstrates a basic implementation of a web application showcasing Role-Based Access Control, which acts as a fundamental building block for a Multi-Tenant Architecture. Built with Go, the [Echo](https://echo.labstack.com/) web framework, [GORM](https://gorm.io/) (PostgreSQL), and JWT for Authentication.

## Features

- **User Authentication**: Secure user registration and login endpoints.
- **JWT-based Authorization**: Issues and validates JSON Web Tokens for secure API access.
- **Role-Based Access Control (RBAC)**: Supports `admin`, `tenant`, and `user` roles with restrictive access to specific routes.
- **Database Integration**: Utilizes PostgreSQL via GORM for data persistence with automatic schema migration.

## Endpoints

### Public Routes
- `POST /register`: Register a new user. Required fields in JSON body: `name`, `email`, `password`, `role`.
- `POST /login`: Authenticate a user and receive a JWT token. Required fields in JSON body: `email`, `password`.

### Protected Routes (Requires JWT Token as Bearer Token)
- `POST /api/admin`: Accessible only by users with the `admin` role.
- `POST /api/tenant`: Accessible only by users with the `tenant` role.
- `POST /api/user`: Accessible only by users with the `user` role.

---

## About Multi-Tenant Architecture

Multi-tenant architecture is a software architecture paradigm where a single instance of a software application serves multiple customers or "tenants". Each tenant's data is isolated and remains invisible to other tenants, despite sharing the same underlying application infrastructure.

This pattern is highly common in B2B SaaS (Software as a Service) platforms (like Slack, Salesforce, or Shopify).

### Types of Multi-Tenant Data Architectures:

1. **Database per Tenant (Isolated)**: Highest isolation. Each tenant has its own separate database. Best for security, data compliance, and custom backups, but most expensive to scale and maintain.
2. **Schema per Tenant (Semi-Isolated)**: Shared database instance, but each tenant has its own schema (namespace). A good balance of isolation and resource sharing.
3. **Shared Database, Shared Schema (Pooled)**: Lowest physical isolation but highly scalable and cost-effective. All tenants share the exact same database and tables. A `tenant_id` column is rigorously used in every table to logically isolate data and queries.

*Currently, this project implements RBAC (Role-Based Access Control) which is often used in tandem with the Pooled data architecture to govern what specific users within a tenant can do.*

---

## 🚀 Potential Improvements & Next Steps

This project serves as a solid foundation, but there is substantial room for improvement toward creating a robust, production-ready application:

1. **Password Hashing (Critical)**: Currently, passwords seem to be handled in plain text. Implement secure password hashing using `bcrypt` before storing them in the database and comparing them during login.
2. **Environment Variables**: Move hardcoded credentials (like the database DSN `host=localhost user=postgres...` and the `jwtSecret`) to environment variables using a package like `joho/godotenv` to avoid exposing secrets in version control.
3. **True Tenant Data Isolation**: 
   - Introduce a `Tenant` model and add a `TenantID` foreign key to the `User` struct (and any future entities).
   - Configure GORM to automatically scope queries based on the authenticated user's `TenantID` to guarantee data isolation across endpoints.
4. **Middleware Abstraction**: Extract the role-checking logic from the dashboard handlers into custom Echo middleware functions (e.g., `RequireRole("admin")`). This will make handlers cleaner and routing definitions much more declarative.
5. **Architectural Restructuring**: Separate code concerns by moving handlers, domain models, database configurations, and middlewares into their own respective directories (e.g., following the Standard Go Project Layout).
6. **Graceful Shutdown**: Implement a graceful shutdown mechanism to allow the Echo server to finish processing active requests before terminating when a kill signal is received.
7. **Testing**: Add unit and integration tests for your handlers and database queries.
