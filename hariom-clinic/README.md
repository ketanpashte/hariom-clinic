# Hari Om Clinic — Full Stack Web Application

## Quick Start

### Prerequisites
- Java 17+
- Maven 3.8+
- MySQL 8 running on localhost:3306
- Node.js 18+

---

### 1. Backend Setup

```bash
cd backend
mvn spring-boot:run
```

- Backend starts at: http://localhost:8080
- Swagger UI: http://localhost:8080/swagger-ui.html
- Default login: username=`doctor`, password=`hariom@2024`

MySQL database `hariomclinic` is auto-created on first run.

---

### 2. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

- Frontend starts at: http://localhost:3000
- Public website: http://localhost:3000
- Admin login: http://localhost:3000/login
- Admin panel: http://localhost:3000/admin

---

## Project Structure

```
hariom-clinic/
├── backend/
│   └── src/main/java/com/hariomclinic/
│       ├── config/          SecurityConfig, SwaggerConfig, DataInitializer, GlobalExceptionHandler
│       ├── controller/      AuthController, PatientController, PublicController
│       ├── service/         AuthService, PatientService
│       ├── repository/      AdminRepository, PatientRepository, PatientNoteRepository
│       ├── model/           Admin, Patient, PatientNote
│       ├── dto/             LoginRequest/Response, PatientRequest/Response, NoteRequest
│       └── security/        JwtUtil, JwtAuthFilter, CustomUserDetailsService
├── frontend/
│   └── src/
│       ├── context/         AuthContext (global auth state)
│       ├── services/        api.js (Axios + interceptors)
│       ├── pages/           PublicWebsite, LoginPage, Dashboard, PatientList, PatientDetail
│       └── components/      SplashScreen, Layout
├── INTERVIEW_PREP.md        Complete interview guide
└── README.md
```

## Running Tests

```bash
cd backend
mvn test
```
