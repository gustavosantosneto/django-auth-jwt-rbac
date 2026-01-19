# django-auth-jwt-rbac

A Django REST API that demonstrates authentication and authorization patterns using **JWT**, **refresh tokens**, and **Role-Based Access Control (RBAC)**.

## 🚀 Features

### 🔐 Authentication
- JWT-based authentication
- Short-lived **access tokens**
- Long-lived **refresh tokens**
- Token rotation and blacklist support
- Stateless authentication (API-first)

### 🛡 Authorization (RBAC)
- Role-Based Access Control (RBAC)
- Users can have one or multiple roles
- Roles are mapped to fine-grained permissions
- Permission-based access (e.g. `task.create`)
- Centralized authorization logic

### ⚙️ Middleware & Request Flow
- Custom authentication middleware
- Automatic user resolution from JWT
- Authorization checks before business logic
- Clear separation between auth, RBAC, and domain layers

---

## 🧱 Project Structure

The project follows a **domain-oriented and scalable structure**.

### 📂 Folder Responsibilities

- **core/** → Django settings, URLs, environment config
- **users/** → Custom user model and user-related logic
- **auth/** → JWT login, refresh, logout
- **rbac/** → Roles, permissions, authorization rules
- **tasks/** → Example business domain using RBAC
- **services.py** → Business logic (no HTTP or framework logic)

---

## 🔑 RBAC Model Overview

- **User**
- **Role**
- **Permission**
- **UserRole** (Many-to-Many)
- **RolePermission** (Many-to-Many)

Permissions are defined as string codes, for example:
  task.create
  task.read
  task.update
  task.delete

---

## 🧪 Testing

- Pytest + pytest-django
- Authentication flow tests
- Permission allow/deny scenarios
- Isolated authorization logic tests
