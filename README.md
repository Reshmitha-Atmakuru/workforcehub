# 🏢 WorkforceHub — Smart Employee & Project Management System

## 📌 Project Description

**WorkforceHub** is an enterprise-grade, full-stack **Smart Employee & Project Management System** that enables organizations to manage their workforce, projects, and tasks with role-based access control.

The system supports multiple user roles (**Admin, Manager, HR, Finance, Employee**) and provides:
- A full **Admin Control Center** with analytics, employee directory, project & task management, reports, and audit logs.
- A focused **Employee Workstation** view showing only personally assigned tasks, projects, Kanban board, and profile.
- Automatic **project progress recalculation** whenever tasks are created, updated, or completed.
- **REST API** backed by Spring Boot 3 with JWT login and OpenAPI/Swagger documentation.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔐 **Role-Based Access Control** | Admin/Manager/HR/Finance/Employee roles with separate dashboard views |
| 👥 **Employee Directory** | Add, edit, delete employees with skills, department, job title, salary |
| 📁 **Project Management** | Create projects with initial tasks, track budget, deadline, and progress |
| ✅ **Task Management** | Assign tasks to employees; status auto-updates project progress |
| 📊 **Admin Dashboard** | Real-time KPIs: total employees, projects, tasks, pending/completed counts |
| 🗂️ **Employee Dashboard** | Personal task workstation with upcoming deadlines and Kanban view |
| 🔄 **Auto Progress Calculation** | Project progress = (Completed Tasks / Total Tasks) × 100% |
| 📜 **Audit Logs** | Immutable log of all CREATE, UPDATE, DELETE, LOGIN actions |
| 📄 **PDF & Excel Export** | One-click export of reports to `.pdf` and `.xlsx` |
| 🌙 **Dark / Light Mode** | Theme preference saved in the browser |
| 📷 **Profile Avatar Upload** | Upload and serve profile images via REST API |
| 📖 **Swagger UI** | Full interactive API documentation at `/swagger-ui.html` |
| 🐳 **Docker Support** | Dockerfile + docker-compose for MySQL + Spring Boot |

---

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| **Backend** | Java 17+, Spring Boot 3.2.3, Spring Security (JWT/HMAC-SHA512), Spring Data JPA, Hibernate, Maven |
| **Frontend** | React 19, React Router 7, Axios, TailwindCSS v4, Lucide Icons, Vite 6 |
| **Database** | MySQL 8.0+ |
| **Testing** | JUnit 5, Mockito, Spring Boot Test |
| **API Docs** | SpringDoc OpenAPI 3.0 (Swagger UI) |
| **Containerization** | Docker, Docker Compose |
| **Security** | BCrypt password hashing, JWT (HMAC-SHA512), CORS configuration |

---

## 📂 Folder Structure

```
workforcehub/
├── .env.example                              # Environment variable template (copy to .env)
├── .gitignore                                # Git ignore rules
├── database.sql                              # Full MySQL schema + seed data
├── WorkforceHub.postman_collection.json      # Postman API collection (all endpoints)
├── Workforce_Employee_Productivity_Report.xlsx # Employee Productivity Report Excel spreadsheet
├── Workforce_Project_Portfolio_Health_Report.xlsx # Project Portfolio Health Excel spreadsheet
├── Workforce_Task_Status_Report.xlsx         # Task Status Report Excel spreadsheet
├── WorkforceHub_productivity_Report.pdf     # Employee Productivity Report PDF document
├── screenshots/                              # Application screenshots
│   ├── system_flowchart.png                  # System architecture flowchart
│   ├── admindashboard.png
│   ├── EmployeeManagement.png
│   └── ...
├── photos/                                   # Additional application screenshots
│
├── backend/                                  # Spring Boot 3 Backend
│   ├── database.sql                          # MySQL schema & seed script
│   ├── WorkforceHub.postman_collection.json  # Postman collection (backend copy)
│   ├── docker-compose.yml                    # Docker Compose setup
│   ├── Dockerfile                            # Multi-stage Docker build
│   ├── pom.xml                               # Maven dependencies
│   └── src/
│       ├── main/java/com/workforcehub/
│       │   ├── config/                       # OpenApiConfig, DataInitializer
│       │   ├── controller/                   # REST Controllers (Auth, Employee, Project, Task, Profile, Audit, Dashboard)
│       │   ├── dto/                          # Data Transfer Objects
│       │   ├── exception/                    # Global Exception Handlers
│       │   ├── model/                        # JPA Entities (User, Employee, Project, Task, AuditLog)
│       │   ├── repository/                   # Spring Data JPA Repositories
│       │   ├── security/                     # JWT Filter, SecurityConfig, UserDetailsService
│       │   └── service/                      # Business Logic & Service Implementations
│       ├── main/resources/
│       │   └── application.yml               # Application configuration (uses env vars)
│       └── test/java/com/workforcehub/
│           └── service/                      # JUnit 5 + Mockito Unit Tests
│
└── frontend/                                 # React 19 + Vite Frontend
    ├── package.json
    ├── vite.config.js
    ├── index.html
    └── src/
        ├── App.jsx                           # Main router with role-based route guards
        ├── main.jsx                          # React entry point
        ├── index.css                         # Global styles + TailwindCSS
        ├── components/                       # Navbar, Sidebar, Modal
        ├── context/                          # AuthContext, ThemeContext
        ├── pages/                            # Dashboard, Employees, Projects, Tasks, Kanban, Reports, AuditLogs, Profile
        └── services/                         # Axios API instance + mock fallback
```

---

## ✅ Prerequisites

Before starting, ensure you have installed:

| Tool | Version |
|---|---|
| **Java JDK** | 17 or higher |
| **Maven** | 3.8+ |
| **Node.js** | 18+ with npm |
| **MySQL Server** | 8.0+ (running on port 3306) |
| **Git** | Any recent version |

---

## 🚀 Installation & Setup

### Step 1 — Clone the Repository

```bash
git clone https://github.com/Reshmitha-Atmakuru/workforcehub.git
cd workforcehub
```

---

### Step 2 — Database Setup

1. Open MySQL Workbench or MySQL CLI:
   ```bash
   mysql -u root -p
   ```

2. Create the database (the application creates all tables and the admin account automatically on first start):
   ```sql
   CREATE DATABASE IF NOT EXISTS workforce_hub;
   ```

3. After the backend has started once, verify the tables:
   ```sql
   USE workforce_hub;
   SHOW TABLES;
   SELECT username, role FROM users;
   ```

> `database.sql` in the repository holds the table definitions and sample data for reference.

---

### Step 3 — Backend Configuration

Spring Boot does not load a `.env` file by itself, so set the values from [`.env.example`](.env.example) as environment variables in your terminal or IDE run configuration, or edit `backend/src/main/resources/application.yml` directly:

```yaml
spring:
  datasource:
    password: ${SPRING_DATASOURCE_PASSWORD:your_password_here}
```

---

### Step 4 — Run the Backend

```bash
cd backend
mvn spring-boot:run
```

- ✅ Backend API: **http://localhost:8080**
- ✅ Swagger UI: **http://localhost:8080/swagger-ui.html**
- ✅ API Docs JSON: **http://localhost:8080/v3/api-docs**

---

### Step 5 — Run the Frontend

```bash
cd frontend
npm install
npm run dev
```

- ✅ Frontend App: **http://localhost:3000**

---

### Step 6 (Optional) — Run with Docker

```bash
cd backend
docker-compose up --build
```

This starts MySQL + Spring Boot in containers automatically.

---

## 🔑 Default Login Credentials

| Username | Password | Role | Access |
|---|---|---|---|
| `admin` | `password123` | ROLE_ADMIN | Created automatically on first start (when the users table is empty) |

Other accounts can be created from the **Register** page. Login works with username or email.

> If the backend cannot be reached, the frontend falls back to built-in demo data (`services/api.js`). In that mode the demo logins are `admin / admin123`, and `kiran` and `priya` with `password123`.

> ⚠️ Change the default password before deploying to production.

---

## 📡 API Overview

### Base URL: `http://localhost:8080`

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/login` | Login with username or email & receive JWT token |
| `POST` | `/api/auth/register` | Register new user |
| `GET` | `/api/auth/me` | Get current session user |
| `GET` | `/api/employees` | List all employees (paginated, searchable, sortable) |
| `POST` | `/api/employees` | Create employee |
| `PUT` | `/api/employees/{id}` | Update employee |
| `DELETE` | `/api/employees/{id}` | Delete employee |
| `GET` | `/api/projects` | List all projects |
| `POST` | `/api/projects` | Create project with tasks |
| `PUT` | `/api/projects/{id}` | Update project |
| `DELETE` | `/api/projects/{id}` | Delete project |
| `GET` | `/api/tasks` | List all tasks |
| `POST` | `/api/tasks` | Create task |
| `PUT` | `/api/tasks/{id}` | Update task / mark complete |
| `DELETE` | `/api/tasks/{id}` | Delete task |
| `GET` | `/api/tasks/my-tasks` | Employee's own tasks |
| `GET` | `/api/dashboard/stats` | Dashboard metrics |
| `GET` | `/api/reports/employee-productivity` | Employee productivity report data |
| `GET` | `/api/reports/project-health` | Project portfolio health report data |
| `GET` | `/api/reports/task-status` | Task status report data |
| `GET` | `/api/audit-logs` | System audit trail |
| `POST` | `/api/profile/upload-image` | Upload profile avatar |
| `GET` | `/api/profile/image/{filename}` | Serve profile image |

> Full API documentation: **http://localhost:8080/swagger-ui.html**
>
> Import `WorkforceHub.postman_collection.json` into Postman to try the requests.

---

## 🗄️ Database Scripting & Schema Architecture

The database initialization and schema scripts are located in [`database.sql`](database.sql) (Root) and [`backend/database.sql`](backend/database.sql).

### 📐 Relational Database Schema Overview

```
                          ┌──────────────┐
                          │    users     │
                          └──────┬───────┘
                                 │ 1:1 / 1:N
                                 ▼
┌──────────────────┐ 1:N  ┌──────────────┐ 1:N  ┌──────────────┐
│   departments    │◄─────│  employees   │◄─────│    tasks     │
└──────────────────┘      └──────┬───────┘      └──────▲───────┘
                                 │ 1:N                 │ N:1
                                 ▼                     │
                          ┌──────────────┐             │
                          │emp_skills    │             │
                          └──────────────┘      ┌──────┴───────┐
                                                │   projects   │
                                                └──────────────┘
```

### 📋 Database Tables & DDL Script Breakdown

| Table Name | Primary Key | Key Foreign Keys | Purpose |
|---|---|---|---|
| `users` | `id` (BIGINT) | — | User authentication accounts, roles (`ROLE_ADMIN`, `ROLE_EMPLOYEE`, `ROLE_MANAGER`, `ROLE_HR`), BCrypt password hashes |
| `employees` | `id` (BIGINT) | `user_id` ➔ `users(id)` | Employee directory records, job titles, department assignments, salary, contact info |
| `employee_skills` | — | `employee_id` ➔ `employees(id)` | Element collection table storing employee technical skills |
| `projects` | `id` (BIGINT) | — | Enterprise projects, budget, priority, status, auto-calculated progress % |
| `tasks` | `id` (BIGINT) | `project_id` ➔ `projects(id)`, `employee_id` ➔ `employees(id)` | Task deliverables, assignees, progress %, due dates, remarks |
| `departments` | `id` (BIGINT) | — | Organizational department structures, budgets, locations |
| `audit_logs` | `id` (BIGINT) | — | Immutable audit trail logging user mutations (`CREATE`, `UPDATE`, `DELETE`, `LOGIN`) |

### 💻 Sample Database Initialization Script (`database.sql`)

```sql
-- Database Initialization Script
CREATE DATABASE IF NOT EXISTS `workforce_hub` DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE `workforce_hub`;

-- 1. Users Table
CREATE TABLE `users` (
  `id` BIGINT NOT NULL AUTO_INCREMENT,
  `username` VARCHAR(50) NOT NULL UNIQUE,
  `email` VARCHAR(100) NOT NULL UNIQUE,
  `password` VARCHAR(255) NOT NULL,
  `first_name` VARCHAR(50) NOT NULL,
  `last_name` VARCHAR(50) NOT NULL,
  `role` VARCHAR(20) NOT NULL DEFAULT 'ROLE_EMPLOYEE',
  `department` VARCHAR(50) DEFAULT 'General',
  `created_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 2. Projects Table
CREATE TABLE `projects` (
  `id` BIGINT NOT NULL AUTO_INCREMENT,
  `code` VARCHAR(30) NOT NULL UNIQUE,
  `name` VARCHAR(100) NOT NULL,
  `department` VARCHAR(50) NOT NULL,
  `priority` VARCHAR(20) DEFAULT 'MEDIUM',
  `status` VARCHAR(30) DEFAULT 'In Progress',
  `progress` INT DEFAULT 0,
  `budget` DECIMAL(12,2) DEFAULT NULL,
  `deadline` DATE DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 3. Tasks Table
CREATE TABLE `tasks` (
  `id` BIGINT NOT NULL AUTO_INCREMENT,
  `task_number` VARCHAR(30) DEFAULT NULL,
  `title` VARCHAR(150) NOT NULL,
  `project_id` BIGINT DEFAULT NULL,
  `employee_id` BIGINT DEFAULT NULL,
  `priority` VARCHAR(20) DEFAULT 'MEDIUM',
  `status` VARCHAR(20) DEFAULT 'TODO',
  `progress` INT DEFAULT 0,
  `due_date` DATE DEFAULT NULL,
  `remarks` VARCHAR(500) DEFAULT NULL,
  PRIMARY KEY (`id`),
  CONSTRAINT `fk_tasks_project` FOREIGN KEY (`project_id`) REFERENCES `projects` (`id`) ON DELETE SET NULL,
  CONSTRAINT `fk_tasks_employee` FOREIGN KEY (`employee_id`) REFERENCES `employees` (`id`) ON DELETE SET NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

---

## 🔄 System Architecture & Flowchart

### 🏛️ 1. High-Level System Architecture

```mermaid
graph TB
    subgraph CLIENT["🖥️ Client"]
        USER(["Admin / Manager / HR / Finance / Employee"])
    end

    subgraph FRONTEND["⚛️ Frontend — React 19 + Vite"]
        LOGIN["Login / Register"]
        GUARDS["Role-based route guards"]
        PAGES["Dashboard · Employees · Projects · Tasks<br/>Kanban · Reports · Audit Logs · Profile"]
    end

    subgraph BACKEND["☕ Backend — Spring Boot 3.2"]
        FILTER["JWT Authentication Filter"]
        CTRL["REST Controllers"]
        SVC["Service Layer<br/>Business logic · Auto progress · Audit log"]
        REPO["Repository Layer<br/>Spring Data JPA / Hibernate"]
    end

    subgraph DB["🗄️ MySQL 8.0 — workforce_hub"]
        TABLES[("users · employees · projects<br/>tasks · departments · audit_logs")]
    end

    USER --> LOGIN
    LOGIN --> GUARDS
    GUARDS --> PAGES
    PAGES -->|"Axios + Bearer token"| FILTER
    FILTER --> CTRL
    CTRL --> SVC
    SVC --> REPO
    REPO --> TABLES
```

---

### 🔐 2. Authentication & JWT Token Flow

```mermaid
sequenceDiagram
    actor User
    participant FE as React Frontend
    participant AUTH as AuthController<br/>/api/auth/login
    participant SEC as Spring Security<br/>AuthenticationManager
    participant JWT as JwtTokenProvider
    participant DB as MySQL<br/>users table

    User->>FE: Enter username or email + password
    FE->>AUTH: POST /api/auth/login
    AUTH->>SEC: authenticate(username, password)
    SEC->>DB: Load user by username or email
    DB-->>SEC: User + stored password hash
    SEC-->>AUTH: Authenticated
    AUTH->>JWT: generateToken (24h expiry)
    JWT-->>AUTH: Signed JWT
    AUTH-->>FE: 200 OK { token, user }
    FE->>FE: Save token in localStorage

    Note over FE,JWT: Every later API call

    FE->>AUTH: Request with Authorization: Bearer token
    AUTH->>JWT: validateToken(token)
    JWT-->>AUTH: Valid, username extracted
```

---

### 🎭 3. Role-Based Access in the React App

```mermaid
graph LR
    subgraph ROLES["Roles"]
        R1(["ROLE_ADMIN"])
        R2(["ROLE_MANAGER"])
        R3(["ROLE_HR"])
        R4(["ROLE_FINANCE"])
        R5(["ROLE_EMPLOYEE"])
    end

    subgraph SCREENS["Screens"]
        S1["Employee Management"]
        S2["Create / manage Projects & Tasks"]
        S3["Reports"]
        S4["Audit Logs"]
        S5["Kanban Board"]
    end

    R1 --> S1 & S2 & S3 & S4
    R2 --> S2 & S3 & S4
    R3 --> S3 & S4
    R4 --> S3
    R5 --> S5
```

---

### 🗃️ 4. Database Entity Relationship Diagram

```mermaid
erDiagram
    USERS {
        BIGINT id PK
        VARCHAR username UK
        VARCHAR email UK
        VARCHAR password
        VARCHAR first_name
        VARCHAR last_name
        VARCHAR role
        VARCHAR department
        DATETIME created_at
    }

    EMPLOYEES {
        BIGINT id PK
        VARCHAR code UK
        VARCHAR first_name
        VARCHAR last_name
        VARCHAR email UK
        VARCHAR phone
        VARCHAR department
        VARCHAR job_title
        VARCHAR account_role
        DECIMAL salary
        DATE join_date
        VARCHAR status
        BIGINT user_id FK
    }

    EMPLOYEE_SKILLS {
        BIGINT employee_id FK
        VARCHAR skill
    }

    PROJECTS {
        BIGINT id PK
        VARCHAR code UK
        VARCHAR name
        VARCHAR department
        VARCHAR priority
        VARCHAR status
        INT progress
        DECIMAL budget
        DATE start_date
        DATE deadline
    }

    TASKS {
        BIGINT id PK
        VARCHAR task_number
        VARCHAR title
        VARCHAR description
        BIGINT project_id FK
        BIGINT employee_id FK
        VARCHAR priority
        VARCHAR status
        INT progress
        DATE due_date
        VARCHAR remarks
    }

    DEPARTMENTS {
        BIGINT id PK
        VARCHAR code UK
        VARCHAR name
        VARCHAR description
        VARCHAR location
        DECIMAL budget
    }

    AUDIT_LOGS {
        BIGINT id PK
        DATETIME timestamp
        VARCHAR action
        VARCHAR entity_type
        VARCHAR entity_id
        VARCHAR performed_by
        TEXT details
    }

    USERS ||--o| EMPLOYEES : "linked account"
    EMPLOYEES ||--o{ EMPLOYEE_SKILLS : "has skills"
    EMPLOYEES ||--o{ TASKS : "assigned to"
    PROJECTS ||--o{ TASKS : "contains"
```

---

### ⚡ 5. Task Completion → Auto Project Progress

```mermaid
flowchart TD
    A(["Employee / Admin updates a task"]) --> B["PUT /api/tasks/{id}"]
    B --> C["TaskServiceImpl.updateTask()"]
    C --> D["Save task"]
    D --> E{"Task belongs to a project?"}
    E -->|"No"| F(["Task saved"])
    E -->|"Yes"| G["updateProjectProgress(project)"]
    G --> H["progress = completed tasks / total tasks × 100"]
    H --> I{"progress == 100?"}
    I -->|"Yes"| J["Project status = Completed"]
    I -->|"No"| K["Project status = In Progress"]
    J --> L["Save project"]
    K --> L
    L --> M(["Dashboard shows updated progress"])
```

---

### 🔁 6. Full Request Lifecycle

```mermaid
flowchart LR
    A(["HTTP request"]) --> B["CORS"]
    B --> C["JwtAuthenticationFilter<br/>reads Bearer token"]
    C --> D{"Token valid?"}
    D -->|"Yes"| E["Set user in SecurityContext"]
    D -->|"No"| F["Continue without a user"]
    E --> G["REST Controller"]
    F --> G
    G --> H["Service layer"]
    H --> I["JPA Repository"]
    I --> J[("MySQL")]
    J --> K(["JSON response"])
```

---

## 🖼️ Application Screenshots

| Screenshot | View |
|---|---|
| ![Admin Login](screenshots/adminlogin.png) | Admin Login |
| ![Admin Dashboard](screenshots/admindashboard.png) | Admin Dashboard — KPI Cards |
| ![Employee Management](screenshots/EmployeeManagement.png) | Employee Directory |
| ![Add Employee](screenshots/addEmployee.png) | Add Employee Modal |
| ![Project Management](screenshots/ProjectManagement.png) | Project Cards |
| ![Create Project](screenshots/CreateNewproject.png) | Create Project with Tasks |
| ![Kanban Board](screenshots/EmployeeKanban.png) | Employee Kanban Board |
| ![Reports](screenshots/ReportsAndAnalytics.png) | Reports & Analytics |
| ![Audit Logs](screenshots/Audittrails.png) | Audit Trail |
| ![Task Management Admin](screenshots/TaskManagementAdmin.png) | Task Management — Admin View |
| ![Task Management Employee](screenshots/TaskManagementEmployee.png) | Task Management — Employee View |
| ![Swagger OpenAPI - Directory & Projects](screenshots/swagger_ui_1.png) | Swagger OpenAPI UI — Employee Directory & Project Management APIs |
| ![Swagger OpenAPI - Tasks, Auth & Audit](screenshots/swagger_ui_2.png) | Swagger OpenAPI UI — Tasks, Auth, User Profile & Audit Logs |
| ![Swagger OpenAPI - Controllers Overview](screenshots/swagger_ui_3.png) | Swagger OpenAPI UI — Leave, Department, Attendance & Reports |
| ![Swagger OpenAPI - DTO Schemas](screenshots/swagger_ui_schemas.png) | Swagger OpenAPI UI — Data Schemas & DTO Models |
| ![System Flowchart](screenshots/system_flowchart.png) | Architecture Flowchart |

---

## 📊 Reports & Analytics (PDF & Excel Exports)

WorkforceHub provides three comprehensive report modules with automated **PDF** and **Excel (.xlsx)** export capabilities:

1. 👥 **Employee Productivity Report**: Aggregates task distribution, completed counts, pending items, and completion percentages per employee.
2. 📁 **Project Portfolio Health Report**: Tracks project progress percentages, status, departments, budgets, and deadlines.
3. ✅ **Task Status Report**: Lists tasks with their project, assignee, priority, status, and due date.

### 📄 Exported Report Deliverables

- 📄 **PDF Report File**: [`WorkforceHub_productivity_Report.pdf`](WorkforceHub_productivity_Report.pdf)
- 📊 **Excel Spreadsheets**:
  - 👥 [`Workforce_Employee_Productivity_Report.xlsx`](Workforce_Employee_Productivity_Report.xlsx)
  - 📁 [`Workforce_Project_Portfolio_Health_Report.xlsx`](Workforce_Project_Portfolio_Health_Report.xlsx)
  - ✅ [`Workforce_Task_Status_Report.xlsx`](Workforce_Task_Status_Report.xlsx)

### 📋 1. Employee Productivity Report Data Preview

| Employee Code | Employee Name | Department | Total Assigned | Pending | Completed | Completion Rate |
|---|---|---|---|---|---|---|
| `EMP-1001` | Vikram M | Engineering | 0 | 0 | 0 | 0% |
| `EMP-1002` | John Doe | Engineering | 0 | 0 | 0 | 0% |
| `EMP-1003` | Riya Joseph | Engineering | 0 | 0 | 0 | 0% |
| `EMP-1004` | Sarah Jenkins | Product | 1 | 1 | 0 | 0% |
| `EMP-1005` | Kumar Varma | Finance | 1 | 0 | 1 | **100%** |
| `EMP-1006` | Krishna K | Human Resources | 5 | 5 | 0 | 0% |

### 📋 2. Project Portfolio Health Report Data Preview

| Project Code | Project Name | Department | Status | Budget | Deadline | Progress % |
|---|---|---|---|---|---|---|
| `PRJ-101` | Enterprise Cloud Migration | Engineering | In Progress | ₹1,200,000 | 2026-08-30 | 0% |
| `PRJ-102` | Smart Workforce Portal | Product | In Progress | ₹850,000 | 2026-07-31 | **50%** |
| `PRJ-103` | Automated Payroll System | Finance | Not Started | ₹500,000 | 2026-11-30 | 0% |

---

## 🧪 Running Unit Tests

```bash
cd backend
mvn test
```

Tests cover:
- `AuthServiceImplTest` — login, registration
- `EmployeeServiceImplTest` — CRUD, pagination, search
- `ProjectServiceImplTest` — create, update, delete, initial tasks
- `TaskServiceImplTest` — task lifecycle, progress sync
- `DashboardServiceImplTest` — dashboard statistics

---

## 🔒 Security Notes

- Passwords of registered accounts are stored as **BCrypt** hashes
- JWT tokens expire in **24 hours**
- All sensitive config (DB password, JWT secret, email) loaded via **environment variables**
- Never commit `.env` to Git — use `.env.example` as template
- Route guards in the React app limit which screens each role can open

---

## 🚀 Future Enhancements

- [ ] Enforce role-based authorization on the backend API endpoints
- [ ] Real-time notifications using WebSockets
- [ ] Multi-tenant organization support
- [ ] Advanced analytics with charts (Recharts / Chart.js)
- [ ] Mobile app (React Native)
- [ ] GitHub Actions CI/CD pipeline
- [ ] Redis caching for dashboard stats
- [ ] Bulk import employees via Excel/CSV

---

## 📮 Postman API Collection

1. Open Postman
2. Click **Import** → select `WorkforceHub.postman_collection.json`
3. Set collection variable `base_url = http://localhost:8080`
4. Run **Authentication > Login (Admin)** — token is auto-saved to `jwt_token`
5. All other requests use `{{jwt_token}}` automatically

---

## 🐳 Docker Deployment

```bash
cd backend
docker-compose up --build -d
```

Edit `backend/docker-compose.yml` to set your MySQL root password before running.

---

## 👤 Author

**WorkforceHub Enterprise** — Smart Employee & Project Management System

Built with ☕ Java + Spring Boot 3 & ⚛️ React 19
