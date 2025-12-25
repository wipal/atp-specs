# ATPOST DEVELOPMENT PROCESS - RULES & GUIDELINES

**Version**: 1.0
**Last Updated**: 2025-12-03
**Applies to**: All Stories and Implementation Tasks

---

## 🔧 RULE 0: MANDATORY READING REQUIREMENT

### 0.1. ALL AGENTS MUST READ DOCUMENTATION BEFORE WORK

**MANDATORY PRE-WORK READING SEQUENCE (PRIORITY ORDER):**

#### **Step 1: Read Repository Priority Files (Highest Priority)**
Each agent **MUST** read their target repository files FIRST:
```
{project-root}/atp-services/CLAUDE.md      # Alexander, NodeBEDev
{project-root}/atp-web/CLAUDE.md           # Christina
{project-root}/atp-mobile/CLAUDE.md        # Nina
{project-root}/atp-devops/CLAUDE.md        # Michael
{project-root}/atp-database/CLAUDE.md      # David
```

**Required Reading Sections:**
- Repository Overview and Technology Stack
- Development Environment Setup
- Architecture Overview
- Development Patterns
- Testing Strategy
- Security Requirements
- Performance Standards
- Deployment Configuration
- Troubleshooting Guide
- Expert Team Support

**Additional Required Files in Each Repository:**

**atp-services Repository:**
- `package.json` - Dependencies, scripts, and project metadata
- `tsconfig.json` - TypeScript configuration and compiler options
- `.env.example` - Environment variables template
- `README.md` - Repository-specific setup and usage instructions
- Docker files and configurations
- API documentation (OpenAPI/Swagger specs)

**atp-web Repository:**
- `package.json` - Frontend dependencies and build scripts
- `next.config.js` or `angular.json` - Framework configuration
- `tailwind.config.js` - CSS framework configuration
- `tsconfig.json` - TypeScript configuration
- `.env.local.example` - Environment variables template
- `README.md` - Frontend-specific setup and development guide

**atp-mobile Repository:**
- `pubspec.yaml` - Flutter dependencies and project configuration
- `analysis_options.yaml` - Dart/Flutter linting rules
- `README.md` - Mobile development setup and platform guides
- iOS-specific configuration files (`ios/` directory)
- Android-specific configuration files (`android/` directory)

**atp-database Repository:**
- Schema files and migration scripts
- Database configuration files
- Backup and recovery scripts
- Performance tuning configurations
- `README.md` - Database setup and administration guide

**atp-devops Repository:**
- Terraform configuration files (`.tf` files)
- Kubernetes manifests and Helm charts
- CI/CD pipeline configurations
- Docker compose files
- Infrastructure documentation and architecture diagrams
- Monitoring and alerting configurations

#### **Step 2: Read Service Documentation (If Applicable)**
Read atp-services documentation if integration needed:
- **Backend Agents** → Already read in Step 1
- **Frontend Agents** → Read `{project-root}/atp-services/CLAUDE.md` for API integration
- **Mobile Agents** → Read `{project-root}/atp-services/CLAUDE.md` for mobile API
- **All Agents** → Read if story requires backend service interaction

#### **Step 3: Read Cross-Repository Dependencies**
Read additional repositories for integration:
- **Database Dependencies** → `{project-root}/atp-database/CLAUDE.md` (if story uses database)
- **DevOps Context** → `{project-root}/atp-devops/CLAUDE.md` (for deployment context)
- **Other Repositories** → As required by story dependencies

#### **Step 4: Read Workspace Context (Last)**
Read main workspace documentation for overall context:
```
Path: {project-root}/CLAUDE.md (File gốc trong root)
```

**Required Reading Sections:**
- Project Overview and Architecture
- Development Environment Setup
- MCP-Powered Development tools
- Architecture (Original State)
- Development Patterns
- Language Policy
- Naming Conventions
- Development Workflow
- Restoration Requirements

#### **Step 5: Compliance Verification**
Before starting any implementation work, each agent must:
1. **Confirm Understanding**: "I have read and understood the workspace and repository documentation"
2. **Identify Constraints**: "Based on the documentation, these constraints apply to my work..."
3. **Verify Integration**: "My work will integrate with these other repositories..."
4. **Confirm Standards**: "I will follow these established patterns and standards..."

#### **Step 6: Documentation Compliance Checklist**
Every implementation **MUST** follow these documentation-derived rules:

**Workspace Rules (from main CLAUDE.md):**
- [ ] **English Only**: All code, documentation, commit messages in English
- [ ] **Vietnamese Exception**: Only for direct communication with project owner
- [ ] **Folder Naming**: kebab-case for directories
- [ ] **File Naming**: kebab-case, PascalCase for React components
- [ ] **Environment Variables**: UPPER_SNAKE_CASE
- [ ] **API Endpoints**: kebab-case paths
- [ ] **Component Boundaries**: Respect independent repository structure
- [ ] **MCP Integration**: Use Serena and Memory server tools
- [ ] **Semantic Development**: Use Serena tools for code navigation

**Repository-Specific Rules (from repository CLAUDE.md):**
- [ ] **Technology Stack**: Use specified technologies and versions
- [ ] **Architecture Patterns**: Follow documented architecture
- [ ] **Performance Standards**: Meet specified response times and throughput
- [ ] **Security Requirements**: Implement documented security measures
- [ ] **Testing Requirements**: Follow documented testing strategy
- [ ] **Code Organization**: Use documented file structure
- [ ] **API Standards**: Follow documented API design patterns
- [ ] **Deployment Process**: Follow documented deployment procedures

#### **ENFORCEMENT:**
- **Story Assignment**: Agents cannot claim stories without completing reading requirements
- **Implementation Work**: All work must reference specific documentation sections
- **Code Review**: Reviewers verify documentation compliance
- **Integration Testing**: Cross-repository integration follows documented patterns
- **Deployment**: Only documentation-compliant code approved for deployment

#### **VIOLATION CONSEQUENCES:**
- **First Violation**: Warning and immediate remediation required
- **Second Violation**: Story reassignment and documentation review
- **Third Violation**: Agent removal from active development rotation

---

## 🔧 RULE 1: STORY STRUCTURE REQUIREMENTS

### 1.1. Each Story MUST have detailed structure:

```markdown
## Story Structure Template:

### 1. User Story
- As a [user type]
- I want to [action]
- So that [benefit]

### 2. Acceptance Criteria (AC)
- AC[x.y]: [Specific requirement]
- AC[x.y]: [Specific requirement]
- AC[x.y]: [Specific requirement]

### 3. Tasks (High Level)
- [ ] Task 1: [Description]
- [ ] Task 2: [Description]

### 4. Subtasks (Atomic - 2-4 hours each)
#### Backend Tasks:
- [ ] BE.T1.1: [Specific backend subtask]
- [ ] BE.T1.2: [Specific backend subtask]
- [ ] BE.T1.3: [Specific backend subtask]

#### Frontend Tasks:
- [ ] FE.T1.1: [Specific frontend subtask]
- [ ] FE.T1.2: [Specific frontend subtask]
- [ ] FE.T1.3: [Specific frontend subtask]

#### Database Tasks:
- [ ] DB.T1.1: [Specific database subtask]
- [ ] DB.T1.2: [Specific database subtask]

#### Testing Tasks:
- [ ] TEST.T1.1: [Specific testing subtask]
- [ ] TEST.T1.2: [Specific testing subtask]
```

**Minimum Requirements:**
- Each story has 3-7 tasks
- Each task has 3-10 atomic subtasks
- Each subtask can be completed in 2-4 hours
- All subtasks must have clear AC mapping

---

## 🧪 RULE 2: TDD MANDATORY PROCESS

### 2.1. Test-First Development Required:
```mermaid
graph LR
    A[Design Tests] --> B[Tests FAIL - Red]
    B --> C[Implement Code]
    C --> D[Tests PASS - Green]
    D --> E[Refactor]
    E --> F[100% Coverage]
```

### 2.2. NO implementation before tests:
- Every atomic subtask NEEDS test case first
- Tests MUST fail on first run
- Code implementation only enough to pass tests
- Refactor after tests pass

---

## 📋 RULE 3: TEST CLASSIFICATION & DESIGN

### 3.1. Test Categories Required:

#### **A. Database Tests (DB)**
```sql
-- Test Types Required:
- DB.TC.1: Schema validation tests
- DB.TC.2: Data integrity tests
- DB.TC.3: Performance benchmarks
- DB.TC.4: Migration tests
- DB.TC.5: Backup/restore tests
```

#### **B. Backend Service Tests (API)**
```typescript
// Test Types Required:
- API.TC.1: Unit tests for each service
- API.TC.2: Integration tests for endpoints
- API.TC.3: Security vulnerability tests
- API.TC.4: Performance/load tests
- API.TC.5: Error handling tests
```

#### **C. Frontend Tests (Web/Mobile)**
```typescript
// Test Types Required:
- FE.TC.1: Component unit tests
- FE.TC.2: Integration tests
- FE.TC.3: User interaction tests
- FE.TC.4: Responsive design tests
- FE.TC.5: Accessibility tests
```

### 3.2. Test Case Template for each category:

```markdown
## Database Test Case Template:
### DB.TC.x: [Test Name]
**Objective**: [Test goal]
**Test Data**: [Sample data]
**Expected Result**: [Specific outcome]
**Performance Benchmark**: [Time/memory limits]

## Backend Service Test Case Template:
### API.TC.x: [Test Name]
**Endpoint**: [API endpoint]
**Method**: [HTTP method]
**Input**: [Request body/params]
**Expected Output**: [Response format]
**Edge Cases**: [Boundary conditions]

## Frontend Test Case Template:
### FE.TC.x: [Test Name]
**Component**: [Component name]
**User Action**: [User interaction]
**Expected Behavior**: [UI response]
**Test States**: [Component states to test]
```

---

## 🔄 RULE 4: STORY IMPLEMENTATION FLOW

### 4.1. Detailed Flow for 1 Story:

```mermaid
graph TB
    A[Start Story] --> B[Read Documentation]
    B --> C[Define Test Cases]
    C --> D[Review Test Cases]
    D --> E{Approved?}
    E -->|No| F[Revise Tests]
    F --> C
    E -->|Yes| G[Database Implementation]
    G --> H[Run DB Tests]
    H --> I[DB Review]
    I --> J{DB Approved?}
    J -->|No| K[Fix DB]
    K --> H
    J -->|Yes| L[Implement Unit Tests - BE]
    L --> M[Unit Test Review]
    M --> N{Tests Approved?}
    N -->|No| O[Fix Tests]
    O --> L
    N -->|Yes| P[Implement BE Services]
    P --> Q[Run BE Tests]
    Q --> R[Test Report]
    R --> S[Review + Feedback]
    S --> T{Approved?}
    T -->|No| U[Fix BE Code]
    U --> P
    T -->|Yes| V[Implement Unit Tests - FE]
    V --> W[FE Test Review]
    W --> X[Implement FE Code]
    X --> Y[Run FE Tests]
    Y --> Z[FE Test Report]
    Z --> AA[FE Review + Feedback]
    AA --> AB{FE Approved?}
    AB -->|No| AC[Fix FE Code]
    AC --> X
    AB -->|AD[Integration Tests]
    AD --> AE[Story Complete]
```

### 4.2. Detailed Steps:

#### **Phase 0: Documentation Reading (All Assigned Agents)**
1. **Read Workspace CLAUDE.md** for project context and standards
2. **Read Repository-Specific CLAUDE.md** for technical requirements
3. **Read Cross-Repository CLAUDE.md** for integration dependencies
4. **Confirm Understanding** with compliance verification
5. **Identify Constraints** from documentation requirements
6. **Verify Integration** patterns with other repositories

#### **Phase 1: Test Design (Murat)**
1. **Define Test Cases** for all categories (DB, API, FE)
2. **Create Test Data** and expected results
3. **Review Test Coverage** with entire team
4. **Approval** from Architecture + PM before implementation

#### **Phase 2: Database Implementation**
1. **Implement Schema** according to test requirements
2. **Run Database Tests** (Unit + Integration)
3. **Review Results** with Database expert
4. **Approval** before moving to services

#### **Phase 3: Backend Services Implementation**
1. **Write Unit Tests** for each service (TDD Red phase)
2. **Implement Services** to pass tests (TDD Green)
3. **Run Full Test Suite** with coverage report
4. **Code Review** + Feedback incorporation
5. **Final Approval** before frontend

#### **Phase 4: Frontend Implementation**
1. **Write Unit Tests** for components (TDD Red phase)
2. **Implement Components** to pass tests (TDD Green)
3. **Run Frontend Tests** with coverage report
4. **UI/UX Review** with Sally
5. **Final Approval** + integration testing

#### **Phase 5: Integration & Completion**
1. **End-to-End Testing** of entire story
2. **Performance Testing** under load
3. **Documentation Updates** (README, API docs)
4. **Story Sign-off** from Product Manager

---

## 👥 RULE 5: SPECIALIZED TEAM ROLE ASSIGNMENTS

### 5.1. Go Backend Development:
- **Primary**: Alexander (Senior Go Backend Expert & Systems Architect)
- **Specialization**: High-performance APIs, microservices, distributed systems
- **Technology Stack**: Go 1.21+, Gin/Fiber, PostgreSQL, Redis, gRPC
- **Support**: Marcus (Tech Lead) for architecture review
- **Testing**: Murat for test design + validation

### 5.2. Angular Frontend Development:
- **Primary**: Christina (Senior Angular Development Expert & Frontend Architect)
- **Specialization**: Enterprise Angular apps, performance optimization, state management
- **Technology Stack**: Angular 17+, RxJS 7+, NgRx, TypeScript 5.2+
- **Support**: Sally (UX Designer) for UX validation
- **Testing**: Murat for test design + validation

### 5.3. Database Architecture:
- **Primary**: David (Senior Database Architect & Performance Expert)
- **Specialization**: Database design, performance tuning, data architecture
- **Technology Stack**: PostgreSQL, MySQL, MongoDB, ClickHouse, Redis
- **Support**: Marcus (Tech Lead) for architectural alignment
- **Testing**: Murat for test design + validation

### 5.4. Flutter Mobile Development:
- **Primary**: Nina (Senior Flutter Development Expert & Mobile Performance Specialist)
- **Specialization**: Cross-platform mobile apps, native integration, mobile UX
- **Technology Stack**: Flutter 3.16+, Dart 3.2+, Provider/Riverpod, Firebase
- **Support**: Christina (Angular Expert) for shared component patterns
- **Testing**: Murat for test design + validation

### 5.5. Node.js Backend Development:
- **Primary**: NodeBEDev (Node.js Backend Development Expert)
- **Specialization**: REST APIs, real-time applications, event-driven architecture
- **Technology Stack**: Node.js, Express/Fastify, TypeScript, MongoDB/PostgreSQL
- **Support**: Alexander (Go Expert) for performance benchmarking
- **Testing**: Murat for test design + validation

### 5.6. DevOps & Cloud Infrastructure:
- **Primary**: Michael (Senior DevOps Engineer & Cloud Infrastructure Specialist)
- **Specialization**: Cloud infrastructure, CI/CD automation, security compliance
- **Technology Stack**: AWS, GCP, Azure, Kubernetes, Terraform, Ansible, Docker
- **Responsibilities**: Infrastructure design, deployment automation, monitoring setup
- **Cross-cutting**: Provides infrastructure support for all development teams

### 5.7. Technology Leadership:
- **Primary**: Marcus (Principal Tech Lead & Multi-Technology Systems Architect)
- **Specialization**: Multi-technology architecture, technology strategy, team leadership
- **Technology Stack**: Go, Node.js, Angular, Flutter, Python, Cloud Platforms
- **Responsibilities**: Architecture governance, technology evaluation, team mentoring
- **Cross-cutting**: Reviews all technical decisions and implementations

### 5.8. Automation Testing & Quality Assurance:
- **Primary**: Sarah (Senior Automation Testing Expert & Quality Assurance Architect)
- **Specialization**: Test automation, performance testing, quality metrics
- **Technology Stack**: Playwright, Appium, K6, Cypress, Selenium
- **Responsibilities**: Test strategy, automation frameworks, quality gates
- **Cross-cutting**: Provides testing expertise for all development teams

### 5.9. AI Engineering & Machine Learning:
- **Primary**: Dr. Chen (Senior AI Engineering Expert & Machine Learning Architect)
- **Specialization**: AI strategy, MCP development, LLM integration, RAG systems
- **Technology Stack**: LLMs, Vector DBs, TensorFlow, PyTorch, MCP
- **Responsibilities**: AI architecture, MCP servers, ML pipelines, AI ethics
- **Cross-cutting**: Provides AI expertise and innovation guidance

### 5.10. Cross-cutting Roles:
- **Test Design**: Murat (Master Test Architect) - ALL categories
- **System Architecture**: Winston (System Architect) - Technical review
- **UX/Design**: Sally (UX Designer) - Frontend and mobile UX validation
- **Product Management**: John (Product Manager) - Requirements validation
- **Scrum Process**: Bob (Scrum Master) - Process enforcement and coordination

---

## 🔧 RULE 6: TECHNOLOGY SELECTION GUIDELINES

### 6.1. Technology Assignment Matrix:

| Category | Primary Expert | Secondary Expert | Support | Stack Specialization |
|----------|------------------|------------------|---------|-------------------|
| **Go Backend** | Alexander | Marcus | Winston | High-performance APIs |
| **Node.js Backend** | NodeBEDev | Alexander | Marcus | Real-time applications |
| **Angular Frontend** | Christina | Nina | Sally | Enterprise applications |
| **Flutter Mobile** | Nina | Christina | Sally | Cross-platform mobile |
| **Database** | David | Marcus | Winston | Performance optimization |
| **DevOps** | Michael | Marcus | ALL | Infrastructure & CI/CD |
| **Testing & QA** | Sarah | Marcus | ALL | Test automation & quality |
| **AI Engineering** | Dr. Chen | Marcus | ALL | AI strategy & integration |
| **Tech Leadership** | Marcus | ALL experts | PM/Scrum | Architecture & strategy |

### 6.2. Technology Stack Guidelines:

#### **Backend Technology Selection:**
- **Go**: For high-performance APIs, microservices, systems programming
- **Node.js**: For rapid development, real-time applications, event-driven systems
- **Python**: For data processing, ML integration, automation
- **Java**: For enterprise applications, Spring ecosystem

#### **Frontend Technology Selection:**
- **Angular**: For enterprise applications, complex UI, state management
- **React**: For dynamic applications, component libraries
- **Flutter**: For cross-platform mobile, unified codebase

#### **Database Selection:**
- **PostgreSQL**: For relational data, transactions, ACID compliance
- **MongoDB**: For document storage, flexible schemas
- **ClickHouse**: For real-time analytics, columnar storage
- **Redis**: For caching, session management, real-time data

### 6.3. Technology Decision Process:

#### **Phase 1: Requirements Analysis**
1. **Performance Requirements**: Concurrent users, response time expectations
2. **Team Expertise**: Current team skills vs technology learning curve
3. **Scalability Needs**: Expected growth patterns and volume
4. **Integration Requirements**: Existing systems and APIs
5. **Time to Market**: Development velocity and complexity

#### **Phase 2: Technology Evaluation**
1. **Technology Research**: Marcus leads evaluation team
2. **Proof of Concept**: Small-scale implementation testing
3. **Performance Benchmarking**: Load testing and comparison
4. **Risk Assessment**: Security, maintainability, vendor lock-in
5. **Cost Analysis**: Total cost of ownership over 3 years

#### **Phase 3: Decision & Approval**
1. **Recommendation**: Marcus provides technology recommendation with rationale
2. **Architecture Review**: Winston validates architectural implications
3. **Team Review**: Specialists provide feedback on implementation complexity
4. **Product Approval**: John confirms alignment with business requirements
5. **Final Decision**: Documentation and team onboarding

### 6.4. Technology Stack Examples:

#### **High-Performance API Backend:**
```
Primary: Go (Alexander)
Secondary: Node.js (NodeBEDev)
Database: PostgreSQL (David) + Redis (David)
Architecture: Microservices (Marcus)
DevOps: Docker + Kubernetes (Michael)
Monitoring: Prometheus + Grafana (Michael)
Testing: Playwright + K6 (Sarah)
AI: MCP + LLM Integration (Dr. Chen)
```

#### **Enterprise Web Application:**
```
Frontend: Angular (Christina)
Backend: Go (Alexander) + Node.js (NodeBEDev)
Database: PostgreSQL (David)
Mobile: Flutter (Nina)
DevOps: Docker + Kubernetes (Michael)
Architecture: Microservices (Marcus)
Testing: E2E + Performance (Sarah)
AI: RAG + Intelligent Search (Dr. Chen)
```

#### **Real-time Analytics Platform:**
```
Backend: Node.js (NodeBEDev) + Go (Alexander)
Database: ClickHouse (David) + Redis (David)
Frontend: Angular (Christina)
Mobile: Flutter (Nina)
DevOps: Docker + Kubernetes + CI/CD (Michael)
Processing: Python/ML (Marcus)
Architecture: Data streaming (Marcus)
Testing: Performance + Load (Sarah)
AI: Predictive Analytics (Dr. Chen)
```

---

## 📚 RULE 7: DOCUMENTATION REQUIREMENTS

### 7.1. README Updates MANDATORY:

#### **After each phase completion:**

```markdown
## Implementation Progress Update

### Database Implementation ✅
- [x] Schema: [Table descriptions]
- [x] Migrations: [Migration files]
- [x] Tests: [Test coverage %]
- [x] Performance: [Benchmark results]

### Backend Services ✅
- [x] Auth Service: [Features implemented]
- [x] API Endpoints: [List of endpoints]
- [x] Security: [Security measures]
- [x] Tests: [Coverage % + results]

### Frontend Implementation ✅
- [x] Components: [List of components]
- [x] User Stories: [Stories supported]
- [x] Responsive: [Breakpoint support]
- [x] Tests: [Coverage % + results]

### Integration Testing ✅
- [x] E2E Tests: [User flows tested]
- [x] Performance: [Load test results]
- [x] Security: [Security test results]
```

### 6.2. API Documentation Updates:
- Update OpenAPI/Swagger docs after each API implementation
- Include Vietnamese language support notes
- Document security requirements and rate limiting

### 6.3. Component Documentation:
- Storybook documentation for frontend components
- Database schema documentation
- Service architecture diagrams

---

## ✅ APPROVAL CHECKLIST

### Each Story needs approval checklist:

```markdown
## Story Approval Checklist:

### Pre-Work Documentation Reading (MANDATORY):
- [ ] Workspace CLAUDE.md read and understood by all assigned agents
- [ ] Repository-specific CLAUDE.md read by primary agent(s)
- [ ] Cross-repository CLAUDE.md files read for integration dependencies
- [ ] Documentation compliance confirmation received from all agents
- [ ] Integration constraints identified from documentation
- [ ] Performance standards acknowledged from repository docs
- [ ] Security requirements understood from repository guidelines
- [ ] Architecture patterns confirmed from documentation

### Test Design Phase:
- [ ] Test cases cover all AC requirements
- [ ] Database tests defined and approved by David
- [ ] API tests designed and approved by Alexander/NodeBEDev
- [ ] Frontend tests designed and approved by Christina/Nina
- [ ] Architecture review completed by Winston/Marcus
- [ ] Testing strategy approved by Sarah (QA)
- [ ] AI integration tests planned by Dr. Chen
- [ ] PM approval for test scope

### Implementation Phase:
- [ ] Database implementation complete (David)
- [ ] All database tests passing
- [ ] Backend services complete (Alexander/NodeBEDev)
- [ ] Unit tests 100% coverage
- [ ] Security tests passed
- [ ] Frontend complete (Christina/Nina)
- [ ] UI/UX approved by Sally
- [ ] DevOps infrastructure ready (Michael)
- [ ] CI/CD pipelines configured (Michael)
- [ ] Test automation implemented (Sarah)
- [ ] AI integration complete (Dr. Chen)
- [ ] Integration tests passed
- [ ] Documentation compliance verified during code review
- [ ] Repository-specific patterns and standards followed
- [ ] Cross-repository integration follows documented patterns

### Documentation Phase:
- [ ] README updated
- [ ] API documentation updated
- [ ] Component docs updated
- [ ] Performance benchmarks documented

### Final Approval:
- [ ] Product Manager sign-off
- [ ] Tech Lead sign-off (Marcus)
- [ ] QA sign-off (Murat)
- [ ] Testing Automation sign-off (Sarah)
- [ ] AI Engineering sign-off (Dr. Chen)
- [ ] DevOps sign-off (Michael)
- [ ] Ready for production deployment
```

---

## 🚀 STORY 1.1 APPLICATION

### Apply these rules to Story 1.1:

**Current Status**: Ready for Phase 0 - Documentation Reading
**Next Action**: All assigned agents must complete documentation reading requirements
**Team Ready**: All roles assigned and waiting for documentation compliance verification

**Documentation Reading Requirements for Story 1.1:**
1. **All Agents** must read `{project-root}/CLAUDE.md`
2. **Assigned Agents** must read their repository-specific CLAUDE.md files
3. **Integration Dependencies** must be identified from cross-repository documentation
4. **Compliance Confirmation** must be received before test design phase

**Start applying this process now?**