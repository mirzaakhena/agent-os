# Tutorial Komprehensif Agent OS
## Studi Kasus: Task Management API

---

## 📚 Daftar Isi

1. [Pengenalan](#pengenalan)
2. [Studi Kasus](#studi-kasus)
3. [Prerequisites](#prerequisites)
4. [Workflow Lengkap](#workflow-lengkap)
   - [Phase 1: Product Planning](#phase-1-product-planning)
   - [Phase 2: Requirements Gathering](#phase-2-requirements-gathering)
   - [Phase 3: Specification Writing](#phase-3-specification-writing)
   - [Phase 4: Task Breakdown](#phase-4-task-breakdown)
   - [Phase 5: Implementation](#phase-5-implementation)
   - [Phase 6: Verification](#phase-6-verification)
5. [Best Practices](#best-practices)
6. [Troubleshooting](#troubleshooting)

---

## Pengenalan

**Agent OS** adalah sistem development berbasis spesifikasi yang mengubah AI coding agents menjadi developer produktif yang menghasilkan kode berkualitas tinggi secara konsisten.

### Konsep Inti

Agent OS bekerja dengan arsitektur 4-layer:

```
Commands (entry point user)
    ↓
Agents (specialized roles)
    ↓
Workflows (step-by-step processes)
    ↓
Standards (compliance & best practices)
```

### 7 Command Utama

1. **`/plan-product`** - Merencanakan product mission & roadmap
2. **`/shape-spec`** - Mengumpulkan requirements untuk feature
3. **`/write-spec`** - Menulis spesifikasi detail
4. **`/create-tasks`** - Memecah spec menjadi task-task kecil
5. **`/implement-tasks`** - Implementasi sederhana (single-agent)
6. **`/orchestrate-tasks`** - Implementasi advanced (multi-agent)
7. **`/improve-skills`** - Meningkatkan Claude Code skills

---

## Studi Kasus

### Task Management API

Kita akan membangun **Task Management API** yang memungkinkan user untuk:
- Membuat, membaca, update, dan delete tasks
- Mengorganisir tasks dalam projects
- Menambahkan labels dan prioritas
- Assign tasks ke users
- Track status dan deadline

**Tech Stack:**
- Backend: Node.js + Express
- Database: PostgreSQL
- ORM: Prisma
- Testing: Jest + Supertest
- Documentation: OpenAPI/Swagger

Studi kasus ini dipilih karena:
✅ Cukup kompleks untuk menunjukkan semua workflow
✅ Familiar bagi kebanyakan developer
✅ Mencakup CRUD, relasi data, autentikasi
✅ Memerlukan testing dan dokumentasi

---

## Prerequisites

### 1. Install Agent OS

```bash
# Clone repository
git clone https://github.com/buildermethods/agent-os.git

# Masuk ke directory
cd agent-os

# Install ke project Anda
bash install/base-install.sh /path/to/your/project
```

### 2. Verifikasi Installation

Cek apakah folder `.agent-os` sudah ada di project Anda:

```bash
ls -la /path/to/your/project/.agent-os
```

Anda akan melihat:
- `agents/` - Agent definitions
- `commands/` - Command files
- `standards/` - Best practices documents
- `workflows/` - Step-by-step processes

### 3. Setup Claude Code (Opsional tapi Direkomendasikan)

Jika menggunakan Claude Code, jalankan:

```bash
/improve-skills
```

Command ini akan menginstall Agent OS sebagai Claude Code Skills untuk pengalaman yang lebih smooth.

---

## Workflow Lengkap

Mari kita mulai membangun Task Management API dari nol!

---

## Phase 1: Product Planning

### 🎯 Tujuan
Mendefinisikan product vision, roadmap, dan tech stack.

### 📝 Command

```
/plan-product
```

### 🔄 Apa yang Terjadi

Agent OS akan memandu Anda melalui 4 fase:

#### **Fase 1-1: Product Concept**

Agent akan bertanya:

```
1. Apa nama product Anda?
2. Apa masalah utama yang dipecahkan?
3. Siapa target user?
4. Apa fitur kunci yang diinginkan?
```

**Contoh Jawaban untuk Task Management API:**

```
Nama: TaskMaster API

Masalah:
Tim development membutuhkan cara untuk melacak tasks dan projects
dengan API yang powerful, mudah diintegrasikan, dan scalable.

Target User:
- Development teams
- Project managers
- Third-party app developers

Fitur Kunci:
- CRUD operations untuk tasks & projects
- User authentication & authorization
- Task assignment & collaboration
- Labels, priorities, deadlines
- Search & filtering
- RESTful API dengan dokumentasi lengkap
```

#### **Fase 1-2: Create Mission Document**

Agent akan membuat file: `product/mission.md`

**Contoh Output:**

```markdown
# TaskMaster API - Mission

## Vision
TaskMaster API adalah RESTful API yang powerful dan developer-friendly
untuk task management, dirancang untuk memudahkan integrasi dengan
berbagai aplikasi dan workflow.

## Target Users
- Development teams yang membangun task management features
- Project managers yang butuh automation
- SaaS products yang perlu task management functionality

## Core Problems We Solve
1. Kompleksitas dalam membangun task management dari scratch
2. Lack of flexible, well-documented APIs
3. Kesulitan dalam scaling task management systems

## Key Differentiators
- Clean, intuitive API design
- Comprehensive documentation (OpenAPI)
- Built-in collaboration features
- Performance-optimized untuk scale
```

#### **Fase 1-3: Create Roadmap**

Agent akan membuat file: `product/roadmap.md`

**Contoh Output:**

```markdown
# TaskMaster API - Development Roadmap

## Phase 1: Foundation (Weeks 1-2)
- [ ] Project setup & architecture
- [ ] Database schema design
- [ ] User authentication system
- [ ] Basic CRUD for tasks

## Phase 2: Core Features (Weeks 3-4)
- [ ] Projects & task organization
- [ ] Labels & priorities
- [ ] Task assignment
- [ ] Due dates & reminders

## Phase 3: Advanced Features (Weeks 5-6)
- [ ] Search & filtering
- [ ] Pagination & sorting
- [ ] File attachments
- [ ] Activity logs

## Phase 4: Polish & Launch (Weeks 7-8)
- [ ] API documentation (Swagger)
- [ ] Comprehensive testing
- [ ] Performance optimization
- [ ] Security audit
```

#### **Fase 1-4: Create Tech Stack**

Agent akan membuat file: `product/tech-stack.md`

**Contoh Output:**

```markdown
# TaskMaster API - Tech Stack

## Backend
- **Runtime**: Node.js 20.x
- **Framework**: Express.js 4.x
- **Language**: TypeScript 5.x

## Database
- **Primary DB**: PostgreSQL 15.x
- **ORM**: Prisma 5.x
- **Migrations**: Prisma Migrate

## Authentication
- **Strategy**: JWT
- **Library**: jsonwebtoken, bcrypt

## Testing
- **Unit/Integration**: Jest
- **API Testing**: Supertest
- **Coverage**: NYC/Istanbul

## Documentation
- **API Docs**: OpenAPI 3.0 (Swagger)
- **Tool**: swagger-jsdoc, swagger-ui-express

## Development
- **Package Manager**: npm
- **Linting**: ESLint
- **Formatting**: Prettier
- **Git Hooks**: Husky + lint-staged
```

### ✅ Deliverables

Setelah Phase 1 selesai, Anda akan memiliki:

```
product/
├── mission.md
├── roadmap.md
└── tech-stack.md
```

### 💡 Tips

- **Be Specific**: Semakin detail jawaban Anda, semakin baik output-nya
- **Think Long-term**: Roadmap harus mencakup 3-6 bulan ke depan
- **Stay Flexible**: Roadmap bisa diupdate seiring development
- **Document Everything**: File-file ini akan jadi referensi untuk semua spec

---

## Phase 2: Requirements Gathering

### 🎯 Tujuan
Mengumpulkan dan mendokumentasikan requirements untuk feature spesifik.

### 📝 Command

```
/shape-spec
```

### 🔄 Apa yang Terjadi

Mari kita buat spec untuk feature pertama: **User Authentication System**

#### **Fase 2-1: Initialize Spec**

Agent akan:
1. Membuat folder baru dengan format: `specs/YYYY-MM-DD-feature-name/`
2. Membuat struktur folder planning

**Contoh:**

```
specs/2025-11-08-user-authentication/
├── planning/
│   ├── initialization.md
│   ├── requirements.md
│   └── visuals/
└── (spec.md akan dibuat di Phase 3)
```

Agent akan bertanya:

```
Feature apa yang akan kita build?
```

**Jawaban:**

```
User Authentication System

Termasuk:
- User registration (signup)
- User login dengan JWT
- Password hashing dengan bcrypt
- Token refresh mechanism
- Protected routes middleware
- Basic user profile management
```

File `initialization.md` akan dibuat:

```markdown
# User Authentication System - Initialization

## Feature Overview
Sistem autentikasi lengkap untuk TaskMaster API yang menggunakan JWT
untuk stateless authentication.

## Scope
- User registration
- Login/logout
- JWT token generation & validation
- Password security (bcrypt)
- Protected route middleware

## Out of Scope (untuk spec ini)
- OAuth integration
- Two-factor authentication
- Password reset via email
- Social login
```

#### **Fase 2-2: Shape Spec (Requirements Gathering)**

Agent akan mengajukan pertanyaan detail:

**Functional Requirements:**

```
1. User Registration:
   - Email & password required
   - Email harus unique
   - Password minimum 8 karakter
   - Return JWT token setelah signup

2. User Login:
   - Email & password authentication
   - Return JWT token + refresh token
   - Track last login timestamp

3. Token Management:
   - Access token expires in 15 minutes
   - Refresh token expires in 7 days
   - Endpoint untuk refresh token

4. Protected Routes:
   - Middleware untuk verify JWT
   - Extract user info dari token
   - Return 401 untuk unauthorized requests
```

**Technical Requirements:**

```
1. Database:
   - User model dengan Prisma
   - Fields: id, email, passwordHash, createdAt, updatedAt, lastLoginAt

2. Security:
   - Bcrypt rounds: 12
   - JWT secret dari environment variable
   - HTTPS only (production)

3. Validation:
   - Email format validation
   - Password strength validation
   - Input sanitization

4. Error Handling:
   - Clear error messages
   - Proper HTTP status codes
   - Don't leak sensitive info
```

**API Endpoints:**

```
POST /api/auth/register
POST /api/auth/login
POST /api/auth/refresh
POST /api/auth/logout
GET  /api/auth/me (protected)
```

File `requirements.md` akan dibuat dengan semua detail di atas.

### ✅ Deliverables

```
specs/2025-11-08-user-authentication/
├── planning/
│   ├── initialization.md
│   ├── requirements.md
│   └── visuals/ (opsional: wireframes, diagrams)
```

### 💡 Tips

- **Ask Questions**: Jika ada yang tidak jelas, tanya agent untuk klarifikasi
- **Add Visuals**: Upload wireframes atau diagrams ke folder `visuals/`
- **Think Edge Cases**: Pertimbangkan error scenarios dan validations
- **Reference Standards**: Agent akan memastikan alignment dengan standards

---

## Phase 3: Specification Writing

### 🎯 Tujuan
Menulis spesifikasi teknis yang detail dan actionable.

### 📝 Command

```
/write-spec
```

### 🔄 Apa yang Terjadi

Agent akan membaca semua planning documents dan membuat `spec.md` yang komprehensif.

#### **Struktur Spec Document**

**File:** `specs/2025-11-08-user-authentication/spec.md`

```markdown
# User Authentication System - Technical Specification

## 1. Overview

### Purpose
Implement a secure, JWT-based authentication system for TaskMaster API.

### Success Criteria
- Users can register and login
- All endpoints properly secured
- Tokens properly generated and validated
- All tests passing
- Documentation complete

---

## 2. Technical Approach

### Architecture
- **Pattern**: JWT stateless authentication
- **Storage**: PostgreSQL via Prisma
- **Middleware**: Express middleware for route protection

### Data Model

```prisma
model User {
  id            String   @id @default(uuid())
  email         String   @unique
  passwordHash  String
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt
  lastLoginAt   DateTime?
}

model RefreshToken {
  id          String   @id @default(uuid())
  token       String   @unique
  userId      String
  user        User     @relation(fields: [userId], references: [id])
  expiresAt   DateTime
  createdAt   DateTime @default(now())
}
```

### Security Considerations
1. **Password Hashing**: bcrypt with 12 rounds
2. **Token Security**:
   - Access token: 15 min expiry
   - Refresh token: 7 day expiry
   - Stored in httpOnly cookies (optional) or returned in response
3. **Input Validation**: All inputs sanitized and validated
4. **Rate Limiting**: Login attempts limited to 5 per 15 minutes

---

## 3. Implementation Details

### 3.1 User Registration

**Endpoint:** `POST /api/auth/register`

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "SecurePass123!"
}
```

**Response (201):**
```json
{
  "user": {
    "id": "uuid",
    "email": "user@example.com"
  },
  "tokens": {
    "accessToken": "jwt...",
    "refreshToken": "jwt..."
  }
}
```

**Validation:**
- Email: valid format, unique in database
- Password: min 8 chars, contains uppercase, lowercase, number

**Process Flow:**
1. Validate input
2. Check if email exists
3. Hash password with bcrypt
4. Create user in database
5. Generate JWT tokens
6. Return user info + tokens

### 3.2 User Login

**Endpoint:** `POST /api/auth/login`

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "SecurePass123!"
}
```

**Response (200):**
```json
{
  "user": {
    "id": "uuid",
    "email": "user@example.com"
  },
  "tokens": {
    "accessToken": "jwt...",
    "refreshToken": "jwt..."
  }
}
```

**Process Flow:**
1. Validate input
2. Find user by email
3. Compare password with hash
4. Update lastLoginAt
5. Generate JWT tokens
6. Return user info + tokens

### 3.3 Token Refresh

**Endpoint:** `POST /api/auth/refresh`

**Request Body:**
```json
{
  "refreshToken": "jwt..."
}
```

**Response (200):**
```json
{
  "accessToken": "jwt...",
  "refreshToken": "jwt..."
}
```

### 3.4 Protected Middleware

**Function:** `authenticateToken(req, res, next)`

**Process:**
1. Extract token from Authorization header
2. Verify token with JWT secret
3. Decode user info
4. Attach to req.user
5. Call next() or return 401

---

## 4. File Structure

```
src/
├── auth/
│   ├── auth.controller.ts
│   ├── auth.service.ts
│   ├── auth.routes.ts
│   ├── auth.middleware.ts
│   ├── auth.validators.ts
│   └── auth.types.ts
├── users/
│   ├── user.service.ts
│   └── user.types.ts
├── utils/
│   ├── jwt.utils.ts
│   └── password.utils.ts
└── __tests__/
    └── auth/
        ├── auth.controller.test.ts
        ├── auth.service.test.ts
        └── auth.middleware.test.ts
```

---

## 5. Testing Strategy

### Unit Tests
- Password hashing/comparison
- JWT generation/verification
- Input validation

### Integration Tests
- Registration flow
- Login flow
- Token refresh flow
- Protected route access

### Test Coverage Target
- Minimum 80% coverage
- All error paths covered

### Example Test Cases

```typescript
describe('POST /api/auth/register', () => {
  it('should create user with valid input', async () => {
    // Test implementation
  });

  it('should reject duplicate email', async () => {
    // Test implementation
  });

  it('should reject weak password', async () => {
    // Test implementation
  });
});
```

---

## 6. Error Handling

| Error | Status Code | Message |
|-------|-------------|---------|
| Invalid email format | 400 | "Invalid email format" |
| Duplicate email | 409 | "Email already exists" |
| Invalid credentials | 401 | "Invalid email or password" |
| Weak password | 400 | "Password must be at least 8 characters" |
| Invalid token | 401 | "Invalid or expired token" |
| Missing token | 401 | "No token provided" |

---

## 7. Environment Variables

```env
# JWT
JWT_SECRET=your-secret-key-here
JWT_ACCESS_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d

# Bcrypt
BCRYPT_ROUNDS=12

# Database
DATABASE_URL=postgresql://...
```

---

## 8. API Documentation

OpenAPI spec akan ditambahkan di:
`docs/openapi/auth.yaml`

---

## 9. Dependencies

```json
{
  "dependencies": {
    "express": "^4.18.0",
    "jsonwebtoken": "^9.0.0",
    "bcrypt": "^5.1.0",
    "@prisma/client": "^5.0.0"
  },
  "devDependencies": {
    "jest": "^29.0.0",
    "supertest": "^6.3.0",
    "@types/express": "^4.17.0",
    "@types/jsonwebtoken": "^9.0.0",
    "@types/bcrypt": "^5.0.0"
  }
}
```

---

## 10. Timeline & Effort Estimate

- **Setup & Database**: 2 hours
- **Core Implementation**: 6 hours
- **Testing**: 4 hours
- **Documentation**: 2 hours
- **Total**: ~14 hours

---

## 11. Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| Token security | Use strong secrets, implement rotation |
| Brute force attacks | Implement rate limiting |
| Password exposure | Never log passwords, use HTTPS |
| Database injection | Use Prisma's parameterized queries |

---

## 12. Future Enhancements

- OAuth integration (Google, GitHub)
- Two-factor authentication
- Password reset via email
- Email verification
- Session management
```

### ✅ Deliverables

```
specs/2025-11-08-user-authentication/
├── planning/
│   ├── initialization.md
│   └── requirements.md
└── spec.md ← NEW!
```

### 💡 Tips

- **Review Thoroughly**: Spec ini adalah blueprint - pastikan lengkap
- **Check Standards Alignment**: Agent akan memastikan compliance
- **Get Feedback**: Share dengan team untuk review
- **Update as Needed**: Spec bisa di-refine sebelum implementation

---

## Phase 4: Task Breakdown

### 🎯 Tujuan
Memecah specification menjadi task-task kecil yang actionable.

### 📝 Command

```
/create-tasks
```

### 🔄 Apa yang Terjadi

Agent akan membaca `spec.md` dan membuat daftar tasks yang terstruktur.

#### **Task List Generation**

**File:** `specs/2025-11-08-user-authentication/tasks.md`

```markdown
# User Authentication System - Implementation Tasks

## Group 1: Database Setup

### Task 1.1: Create Prisma Schema
- [ ] Define User model
- [ ] Define RefreshToken model
- [ ] Add indexes for email uniqueness
- [ ] Add timestamps

**Files to create/modify:**
- `prisma/schema.prisma`

**Acceptance Criteria:**
- Schema compiles without errors
- Relations properly defined
- Indexes created

---

### Task 1.2: Run Database Migration
- [ ] Generate migration
- [ ] Apply migration to database
- [ ] Verify tables created

**Commands:**
```bash
npx prisma migrate dev --name add-auth-models
npx prisma generate
```

**Acceptance Criteria:**
- Migration successful
- Prisma client updated
- Tables exist in database

---

## Group 2: Utility Functions

### Task 2.1: Password Utilities
- [ ] Create `src/utils/password.utils.ts`
- [ ] Implement `hashPassword(password: string)`
- [ ] Implement `comparePassword(password: string, hash: string)`
- [ ] Add error handling

**Files to create:**
- `src/utils/password.utils.ts`

**Tests to write:**
- Password hashing works correctly
- Hashed passwords can be compared
- Invalid inputs throw errors

**Acceptance Criteria:**
- Functions work as expected
- Tests pass
- Bcrypt rounds = 12

---

### Task 2.2: JWT Utilities
- [ ] Create `src/utils/jwt.utils.ts`
- [ ] Implement `generateAccessToken(userId: string)`
- [ ] Implement `generateRefreshToken(userId: string)`
- [ ] Implement `verifyToken(token: string)`
- [ ] Add error handling

**Files to create:**
- `src/utils/jwt.utils.ts`

**Tests to write:**
- Token generation works
- Token verification works
- Expired tokens are rejected
- Invalid tokens are rejected

**Acceptance Criteria:**
- Functions work as expected
- Tests pass
- Uses environment variables

---

## Group 3: User Service

### Task 3.1: User Service Implementation
- [ ] Create `src/users/user.service.ts`
- [ ] Implement `findUserByEmail(email: string)`
- [ ] Implement `findUserById(id: string)`
- [ ] Implement `createUser(email: string, password: string)`
- [ ] Implement `updateLastLogin(userId: string)`

**Files to create:**
- `src/users/user.service.ts`
- `src/users/user.types.ts`

**Tests to write:**
- User creation works
- User lookup works
- Duplicate email is handled

**Acceptance Criteria:**
- All CRUD operations work
- Tests pass
- Error handling implemented

---

## Group 4: Auth Service

### Task 4.1: Auth Service - Registration
- [ ] Create `src/auth/auth.service.ts`
- [ ] Implement `register(email: string, password: string)`
- [ ] Validate email format
- [ ] Validate password strength
- [ ] Hash password
- [ ] Create user
- [ ] Generate tokens

**Files to create:**
- `src/auth/auth.service.ts`
- `src/auth/auth.types.ts`

**Tests to write:**
- Valid registration works
- Duplicate email rejected
- Weak password rejected
- Invalid email rejected

---

### Task 4.2: Auth Service - Login
- [ ] Implement `login(email: string, password: string)`
- [ ] Find user by email
- [ ] Compare password
- [ ] Update last login
- [ ] Generate tokens
- [ ] Handle invalid credentials

**Tests to write:**
- Valid login works
- Invalid email rejected
- Invalid password rejected
- Last login updated

---

### Task 4.3: Auth Service - Token Refresh
- [ ] Implement `refreshTokens(refreshToken: string)`
- [ ] Verify refresh token
- [ ] Check if token expired
- [ ] Generate new tokens
- [ ] Handle invalid tokens

**Tests to write:**
- Valid refresh works
- Expired token rejected
- Invalid token rejected

---

## Group 5: Validators

### Task 5.1: Input Validation Middleware
- [ ] Create `src/auth/auth.validators.ts`
- [ ] Implement `validateRegistration` middleware
- [ ] Implement `validateLogin` middleware
- [ ] Implement `validateRefresh` middleware
- [ ] Email format validation
- [ ] Password strength validation

**Files to create:**
- `src/auth/auth.validators.ts`

**Tests to write:**
- Valid inputs pass
- Invalid inputs rejected
- Proper error messages returned

---

## Group 6: Authentication Middleware

### Task 6.1: JWT Authentication Middleware
- [ ] Create `src/auth/auth.middleware.ts`
- [ ] Implement `authenticateToken` middleware
- [ ] Extract token from Authorization header
- [ ] Verify token
- [ ] Attach user to request
- [ ] Handle missing/invalid tokens

**Files to create:**
- `src/auth/auth.middleware.ts`

**Tests to write:**
- Valid token allows access
- Missing token returns 401
- Invalid token returns 401
- Expired token returns 401

---

## Group 7: Auth Controller

### Task 7.1: Auth Controller - Endpoints
- [ ] Create `src/auth/auth.controller.ts`
- [ ] Implement `POST /api/auth/register`
- [ ] Implement `POST /api/auth/login`
- [ ] Implement `POST /api/auth/refresh`
- [ ] Implement `POST /api/auth/logout`
- [ ] Implement `GET /api/auth/me`
- [ ] Proper error handling
- [ ] Proper status codes

**Files to create:**
- `src/auth/auth.controller.ts`

**Tests to write:**
- All endpoints return correct responses
- Error cases handled properly

---

## Group 8: Routes

### Task 8.1: Auth Routes Setup
- [ ] Create `src/auth/auth.routes.ts`
- [ ] Setup Express router
- [ ] Wire up all endpoints
- [ ] Apply validators
- [ ] Apply authentication middleware where needed
- [ ] Register routes in main app

**Files to create:**
- `src/auth/auth.routes.ts`

**Files to modify:**
- `src/app.ts` (register auth routes)

---

## Group 9: Integration Testing

### Task 9.1: End-to-End Auth Tests
- [ ] Create `src/__tests__/auth/auth.integration.test.ts`
- [ ] Test full registration flow
- [ ] Test full login flow
- [ ] Test token refresh flow
- [ ] Test protected route access
- [ ] Test error scenarios
- [ ] Verify database state

**Files to create:**
- `src/__tests__/auth/auth.integration.test.ts`
- `src/__tests__/helpers/db.helper.ts`
- `src/__tests__/helpers/auth.helper.ts`

**Acceptance Criteria:**
- All integration tests pass
- Coverage > 80%
- Database properly seeded/cleaned

---

## Group 10: Documentation

### Task 10.1: API Documentation
- [ ] Create OpenAPI spec
- [ ] Document all auth endpoints
- [ ] Add request/response examples
- [ ] Add error responses
- [ ] Setup Swagger UI

**Files to create:**
- `docs/openapi/auth.yaml`
- `src/swagger.ts`

---

### Task 10.2: Environment Setup Documentation
- [ ] Create `.env.example`
- [ ] Document all required variables
- [ ] Add setup instructions to README

**Files to create/modify:**
- `.env.example`
- `README.md`

---

## Testing Checklist

Before marking this feature complete, verify:

- [ ] All unit tests pass
- [ ] All integration tests pass
- [ ] Code coverage > 80%
- [ ] All endpoints documented in Swagger
- [ ] Environment variables documented
- [ ] No sensitive data in logs
- [ ] HTTPS enforced in production
- [ ] Rate limiting implemented
- [ ] Manual testing completed:
  - [ ] Registration works
  - [ ] Login works
  - [ ] Token refresh works
  - [ ] Protected routes work
  - [ ] Error handling works

---

## Estimated Timeline

- Group 1 (Database): 2 hours
- Group 2 (Utilities): 3 hours
- Group 3 (User Service): 2 hours
- Group 4 (Auth Service): 4 hours
- Group 5 (Validators): 2 hours
- Group 6 (Middleware): 2 hours
- Group 7 (Controller): 3 hours
- Group 8 (Routes): 1 hour
- Group 9 (Integration Tests): 4 hours
- Group 10 (Documentation): 2 hours

**Total: ~25 hours** (includes buffer for debugging)
```

### ✅ Deliverables

```
specs/2025-11-08-user-authentication/
├── planning/
│   ├── initialization.md
│   └── requirements.md
├── spec.md
└── tasks.md ← NEW!
```

### 💡 Tips

- **Logical Grouping**: Tasks dikelompokkan berdasarkan dependencies
- **Clear Acceptance Criteria**: Setiap task punya definition of done
- **Testable**: Setiap task mencakup testing requirements
- **Realistic Estimates**: Time estimates membantu planning
- **Incremental**: Tasks bisa dikerjakan satu per satu

---

## Phase 5: Implementation

### 🎯 Tujuan
Mengimplementasikan tasks dengan kode yang berkualitas.

### 📝 Commands

Ada 2 opsi:

#### **Opsi A: Single-Agent (Simple)**

```
/implement-tasks
```

Cocok untuk:
- Feature sederhana
- Single developer
- Quick iterations

#### **Opsi B: Multi-Agent (Advanced)**

```
/orchestrate-tasks
```

Cocok untuk:
- Feature kompleks
- Multiple file changes
- Team collaboration
- Parallel task execution

### 🔄 Apa yang Terjadi

Mari kita gunakan `/implement-tasks` untuk contoh ini.

#### **Fase 5-1: Determine Tasks**

Agent akan membaca `tasks.md` dan bertanya:

```
Tasks mana yang ingin diimplementasikan?

Pilihan:
1. All tasks (complete implementation)
2. Specific groups (e.g., Group 1-3)
3. Individual tasks (e.g., Task 2.1, 4.2)
```

**Jawaban contoh:**

```
Group 1 dan Group 2 (Database setup + Utilities)
```

#### **Fase 5-2: Implementation**

Agent akan mulai mengimplementasikan tasks satu per satu:

**Task 1.1: Create Prisma Schema**

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id            String         @id @default(uuid())
  email         String         @unique
  passwordHash  String
  createdAt     DateTime       @default(now())
  updatedAt     DateTime       @updatedAt
  lastLoginAt   DateTime?
  refreshTokens RefreshToken[]

  @@index([email])
  @@map("users")
}

model RefreshToken {
  id        String   @id @default(uuid())
  token     String   @unique
  userId    String
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  expiresAt DateTime
  createdAt DateTime @default(now())

  @@index([token])
  @@index([userId])
  @@map("refresh_tokens")
}
```

**Task 1.2: Run Migration**

```bash
npx prisma migrate dev --name add-auth-models
npx prisma generate
```

**Task 2.1: Password Utilities**

```typescript
// src/utils/password.utils.ts

import bcrypt from 'bcrypt';

const SALT_ROUNDS = parseInt(process.env.BCRYPT_ROUNDS || '12');

/**
 * Hash a plain text password
 */
export async function hashPassword(password: string): Promise<string> {
  if (!password) {
    throw new Error('Password is required');
  }

  if (password.length < 8) {
    throw new Error('Password must be at least 8 characters');
  }

  return bcrypt.hash(password, SALT_ROUNDS);
}

/**
 * Compare a plain text password with a hash
 */
export async function comparePassword(
  password: string,
  hash: string
): Promise<boolean> {
  if (!password || !hash) {
    throw new Error('Password and hash are required');
  }

  return bcrypt.compare(password, hash);
}
```

**Task 2.1 Tests:**

```typescript
// src/__tests__/utils/password.utils.test.ts

import { hashPassword, comparePassword } from '../../utils/password.utils';

describe('Password Utils', () => {
  describe('hashPassword', () => {
    it('should hash a valid password', async () => {
      const password = 'SecurePass123!';
      const hash = await hashPassword(password);

      expect(hash).toBeDefined();
      expect(hash).not.toBe(password);
      expect(hash.length).toBeGreaterThan(0);
    });

    it('should throw error for empty password', async () => {
      await expect(hashPassword('')).rejects.toThrow('Password is required');
    });

    it('should throw error for short password', async () => {
      await expect(hashPassword('short')).rejects.toThrow(
        'Password must be at least 8 characters'
      );
    });

    it('should generate different hashes for same password', async () => {
      const password = 'SecurePass123!';
      const hash1 = await hashPassword(password);
      const hash2 = await hashPassword(password);

      expect(hash1).not.toBe(hash2); // bcrypt uses random salt
    });
  });

  describe('comparePassword', () => {
    it('should return true for matching password', async () => {
      const password = 'SecurePass123!';
      const hash = await hashPassword(password);
      const isMatch = await comparePassword(password, hash);

      expect(isMatch).toBe(true);
    });

    it('should return false for non-matching password', async () => {
      const password = 'SecurePass123!';
      const hash = await hashPassword(password);
      const isMatch = await comparePassword('WrongPassword', hash);

      expect(isMatch).toBe(false);
    });

    it('should throw error for missing password', async () => {
      await expect(comparePassword('', 'hash')).rejects.toThrow(
        'Password and hash are required'
      );
    });
  });
});
```

**Task 2.2: JWT Utilities**

```typescript
// src/utils/jwt.utils.ts

import jwt from 'jsonwebtoken';

const JWT_SECRET = process.env.JWT_SECRET || 'your-secret-key';
const ACCESS_TOKEN_EXPIRES = process.env.JWT_ACCESS_EXPIRES_IN || '15m';
const REFRESH_TOKEN_EXPIRES = process.env.JWT_REFRESH_EXPIRES_IN || '7d';

export interface TokenPayload {
  userId: string;
  email: string;
}

export interface DecodedToken extends TokenPayload {
  iat: number;
  exp: number;
}

/**
 * Generate access token
 */
export function generateAccessToken(payload: TokenPayload): string {
  return jwt.sign(payload, JWT_SECRET, {
    expiresIn: ACCESS_TOKEN_EXPIRES,
  });
}

/**
 * Generate refresh token
 */
export function generateRefreshToken(payload: TokenPayload): string {
  return jwt.sign(payload, JWT_SECRET, {
    expiresIn: REFRESH_TOKEN_EXPIRES,
  });
}

/**
 * Verify and decode token
 */
export function verifyToken(token: string): DecodedToken {
  try {
    return jwt.verify(token, JWT_SECRET) as DecodedToken;
  } catch (error) {
    if (error instanceof jwt.TokenExpiredError) {
      throw new Error('Token expired');
    }
    if (error instanceof jwt.JsonWebTokenError) {
      throw new Error('Invalid token');
    }
    throw error;
  }
}

/**
 * Decode token without verification (for debugging)
 */
export function decodeToken(token: string): DecodedToken | null {
  try {
    return jwt.decode(token) as DecodedToken;
  } catch {
    return null;
  }
}
```

Dan seterusnya untuk semua tasks...

#### **Fase 5-3: Verification**

Setelah setiap group tasks selesai, agent akan:

1. **Run Tests**
   ```bash
   npm test
   ```

2. **Check Coverage**
   ```bash
   npm run test:coverage
   ```

3. **Lint Code**
   ```bash
   npm run lint
   ```

4. **Verify Compilation**
   ```bash
   npm run build
   ```

5. **Manual Verification**
   - Review code quality
   - Check standards compliance
   - Verify all acceptance criteria met

### ✅ Deliverables

```
src/
├── auth/
│   ├── auth.controller.ts
│   ├── auth.service.ts
│   ├── auth.routes.ts
│   ├── auth.middleware.ts
│   ├── auth.validators.ts
│   └── auth.types.ts
├── users/
│   ├── user.service.ts
│   └── user.types.ts
├── utils/
│   ├── jwt.utils.ts
│   └── password.utils.ts
└── __tests__/
    ├── auth/
    │   ├── auth.controller.test.ts
    │   ├── auth.service.test.ts
    │   ├── auth.middleware.test.ts
    │   └── auth.integration.test.ts
    └── utils/
        ├── jwt.utils.test.ts
        └── password.utils.test.ts

prisma/
├── schema.prisma
└── migrations/
    └── 20251108_add_auth_models/
```

### 💡 Tips

- **Incremental Implementation**: Implement group by group
- **Test Continuously**: Run tests after each task
- **Commit Often**: Commit after each completed task
- **Follow Standards**: Agent akan ensure compliance
- **Ask for Clarification**: Jika ada ambiguitas di spec
- **Use Multi-Agent for Complex Features**: `/orchestrate-tasks` untuk parallel work

---

## Phase 6: Verification

### 🎯 Tujuan
Memverifikasi bahwa implementation memenuhi semua requirements.

### 📝 Verification Steps

Verification terjadi di multiple levels:

#### **Level 1: Automated Testing**

```bash
# Unit tests
npm test

# Integration tests
npm run test:integration

# Coverage
npm run test:coverage

# E2E tests (jika ada)
npm run test:e2e
```

**Kriteria:**
- ✅ All tests passing
- ✅ Coverage > 80%
- ✅ No failing edge cases

#### **Level 2: Code Quality**

```bash
# Linting
npm run lint

# Type checking
npm run type-check

# Build verification
npm run build
```

**Kriteria:**
- ✅ No lint errors
- ✅ No type errors
- ✅ Builds successfully

#### **Level 3: Standards Compliance**

Agent akan verify:

```markdown
# Standards Verification Checklist

## Code Standards (/standards/code-standards.md)
- [ ] Consistent naming conventions
- [ ] Proper file organization
- [ ] Clear comments where needed
- [ ] No code duplication
- [ ] Error handling implemented

## Testing Standards (/standards/testing.md)
- [ ] Unit tests for all functions
- [ ] Integration tests for workflows
- [ ] Edge cases covered
- [ ] Mocks used appropriately
- [ ] Test data properly managed

## API Standards (/standards/api-design.md)
- [ ] RESTful conventions followed
- [ ] Proper HTTP status codes
- [ ] Consistent error responses
- [ ] Request validation
- [ ] Response schemas documented

## Security Standards (/standards/security.md)
- [ ] Input sanitization
- [ ] SQL injection prevention
- [ ] XSS prevention
- [ ] Authentication implemented
- [ ] Authorization checked
- [ ] Sensitive data not logged
```

#### **Level 4: Spec Compliance**

Agent akan verify terhadap `spec.md`:

```markdown
# Spec Compliance Verification

## Functional Requirements
- [ ] All endpoints implemented
- [ ] Request/response match spec
- [ ] Validation rules enforced
- [ ] Error handling as specified

## Technical Requirements
- [ ] Database schema matches
- [ ] Security measures implemented
- [ ] Dependencies installed
- [ ] Environment variables set

## Testing Requirements
- [ ] All test cases written
- [ ] Coverage targets met
- [ ] Integration tests complete

## Documentation Requirements
- [ ] API documented (Swagger)
- [ ] README updated
- [ ] Environment variables documented
```

#### **Level 5: Manual Testing**

```bash
# Start the server
npm run dev

# Test endpoints manually
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"SecurePass123!"}'

curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"SecurePass123!"}'

# Test protected route
curl http://localhost:3000/api/auth/me \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

**Manual Test Checklist:**
- [ ] Registration works
- [ ] Login works
- [ ] Token refresh works
- [ ] Protected routes work
- [ ] Error responses correct
- [ ] Validation works

#### **Level 6: Roadmap Update**

Update `product/roadmap.md`:

```markdown
## Phase 1: Foundation (Weeks 1-2)
- [x] Project setup & architecture ✅ 2025-11-01
- [x] Database schema design ✅ 2025-11-05
- [x] User authentication system ✅ 2025-11-08
- [ ] Basic CRUD for tasks
```

### ✅ Verification Complete

File yang diupdate:

```
specs/2025-11-08-user-authentication/
├── verification/
│   ├── test-results.md
│   ├── coverage-report.md
│   ├── standards-compliance.md
│   └── manual-testing.md

product/
└── roadmap.md (updated)
```

### 💡 Tips

- **Automate What You Can**: Use CI/CD for automated checks
- **Don't Skip Manual Testing**: Automated tests don't catch everything
- **Document Findings**: Save verification results
- **Update Roadmap**: Keep it current
- **Celebrate**: Feature completed! 🎉

---

## Best Practices

### 🎯 General Best Practices

1. **Start with Planning**
   - Don't skip `/plan-product`
   - Clear roadmap saves time later
   - Update roadmap regularly

2. **Detailed Specifications**
   - Invest time in `/shape-spec` and `/write-spec`
   - Detailed specs = better code
   - Include diagrams and examples

3. **Task Breakdown**
   - Small, actionable tasks
   - Clear acceptance criteria
   - Logical grouping

4. **Incremental Implementation**
   - Implement group by group
   - Test continuously
   - Commit often

5. **Verification is Critical**
   - Don't skip tests
   - Check standards compliance
   - Manual testing matters

### 🔧 Technical Best Practices

1. **Follow Standards**
   - Read `/standards/` documents
   - Use them as reference
   - Customize for your project

2. **Test Everything**
   - Minimal but focused tests
   - Cover critical paths
   - Test error scenarios

3. **Document as You Go**
   - Update README
   - Document environment variables
   - Keep API docs current

4. **Security First**
   - Validate all inputs
   - Hash sensitive data
   - Use environment variables for secrets

### 🚀 Workflow Best Practices

1. **Use the Right Mode**
   - Single-agent for simple features
   - Multi-agent for complex ones
   - Don't over-engineer

2. **Customize Agent OS**
   - Add custom standards
   - Create custom agents
   - Tailor to your workflow

3. **Iterate and Improve**
   - Learn from each feature
   - Update standards
   - Refine processes

### 👥 Team Best Practices

1. **Shared Standards**
   - Document team conventions
   - Add to `/standards/`
   - Keep consistent

2. **Spec Reviews**
   - Review specs before implementation
   - Get team input
   - Align on approach

3. **Knowledge Sharing**
   - Share learned patterns
   - Update documentation
   - Mentor new team members

---

## Troubleshooting

### ❓ Common Issues

#### **Issue 1: Command not found**

```
Error: /plan-product not found
```

**Solution:**
- Verify Agent OS installed: `ls .agent-os`
- Check you're in correct directory
- Re-run installation if needed

#### **Issue 2: Templates not loading**

```
Error: Template file not found: @agent-os/workflows/...
```

**Solution:**
- Check `.agent-os/config.yml`
- Verify file paths are correct
- Ensure all files were installed

#### **Issue 3: Standards not being followed**

```
Agent generated code that doesn't match our standards
```

**Solution:**
- Review `/standards/` files
- Make them more specific
- Add examples to standards
- Use `/improve-skills` for Claude Code

#### **Issue 4: Tasks too large**

```
Tasks in tasks.md are too big to implement easily
```

**Solution:**
- Re-run `/create-tasks` with more detail in spec
- Manually break down large tasks
- Update task breakdown in future specs

#### **Issue 5: Tests failing**

```
Implementation complete but tests failing
```

**Solution:**
- Review test requirements in spec
- Check if tests are too strict
- Update implementation or tests
- Ensure test data is correct

### 🔍 Debugging Tips

1. **Read the Spec**
   - Most issues come from unclear specs
   - Make specs more detailed
   - Add examples and edge cases

2. **Check Standards**
   - Ensure agent has access to standards
   - Standards should be clear and specific
   - Add examples to standards

3. **Use Dry Run**
   - Test workflows before running
   - Verify template rendering
   - Check file paths

4. **Agent Logs**
   - Read agent output carefully
   - Look for warning messages
   - Check for skipped steps

---

## Next Steps

### 🎓 Learning Path

1. **Week 1: Basics**
   - Run `/plan-product` for a small project
   - Create 1-2 simple specs
   - Get comfortable with workflow

2. **Week 2: Intermediate**
   - Implement a medium feature
   - Customize standards
   - Try multi-agent mode

3. **Week 3: Advanced**
   - Orchestrate complex features
   - Create custom agents
   - Optimize your workflow

### 📚 Additional Resources

- **Agent OS Docs**: https://buildermethods.com/agent-os
- **GitHub Repo**: https://github.com/buildermethods/agent-os
- **Changelog**: `/CHANGELOG.md`
- **Standards**: `.agent-os/standards/`

### 🛠 Practice Projects

Try building these with Agent OS:

1. **Blog API** (Beginner)
   - User authentication
   - CRUD for posts
   - Comments system

2. **E-commerce API** (Intermediate)
   - Product catalog
   - Shopping cart
   - Order management
   - Payment integration

3. **Real-time Chat** (Advanced)
   - WebSocket connections
   - Message persistence
   - User presence
   - File sharing

---

## Kesimpulan

**Agent OS** adalah tool yang powerful untuk spec-driven development. Dengan mengikuti workflow yang terstruktur, Anda bisa:

✅ Menghasilkan kode berkualitas tinggi secara konsisten
✅ Mengurangi iterasi dan revisi
✅ Memastikan alignment dengan standards
✅ Mempercepat development cycle
✅ Meningkatkan collaboration dalam team

**Kunci sukses:**
1. Invest waktu di planning & specification
2. Follow the workflows
3. Trust the process
4. Iterate and improve

Selamat coding dengan Agent OS! 🚀

---

## Appendix

### A. Folder Structure Reference

```
your-project/
├── .agent-os/
│   ├── agents/
│   ├── commands/
│   ├── standards/
│   ├── workflows/
│   └── config.yml
├── product/
│   ├── mission.md
│   ├── roadmap.md
│   └── tech-stack.md
├── specs/
│   └── YYYY-MM-DD-feature-name/
│       ├── planning/
│       │   ├── initialization.md
│       │   ├── requirements.md
│       │   └── visuals/
│       ├── spec.md
│       ├── tasks.md
│       └── verification/
└── src/
    └── (your code)
```

### B. Command Quick Reference

| Command | Purpose | Output |
|---------|---------|--------|
| `/plan-product` | Product planning | `product/` files |
| `/shape-spec` | Requirements gathering | `specs/*/planning/` |
| `/write-spec` | Write specification | `specs/*/spec.md` |
| `/create-tasks` | Task breakdown | `specs/*/tasks.md` |
| `/implement-tasks` | Simple implementation | Source code |
| `/orchestrate-tasks` | Advanced implementation | Source code |
| `/improve-skills` | Install Claude Code skills | Skills installed |

### C. File Template Examples

Available in `.agent-os/workflows/` and `.agent-os/agents/`.

---

**Tutorial Version:** 1.0
**Last Updated:** 2025-11-08
**Created by:** Agent OS Tutorial Generator
