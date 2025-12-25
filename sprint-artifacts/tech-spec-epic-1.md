# Epic Technical Specification: User Onboarding & Management

Date: 2025-11-30
Author: wipal
Epic ID: 1
Status: Draft

---

## Overview

Epic 1: User Onboarding & Management establishes the foundational user experience for ATPost, enabling Vietnamese businesses to register, authenticate, and set up their social media management workspace. This epic covers the complete user journey from initial registration through team collaboration setup, integrating with ATPost's revolutionary conversational AI interface while maintaining enterprise-grade security and Vietnamese market specialization.

The epic implements critical user management infrastructure including email registration with Vietnamese language support, social media account connection across 7 platforms (Facebook, Instagram, TikTok, LinkedIn, Twitter, Zalo), brand profile setup with cultural intelligence, multi-workspace organization for agencies managing multiple clients, and team member invitation with role-based access control.

## Objectives and Scope

### In Scope
- User registration with email validation and Vietnamese language support
- OAuth authentication flow for 7 social media platforms (Facebook, Instagram, TikTok, LinkedIn, Twitter, Zalo)
- Brand profile setup with cultural intelligence and Vietnamese market adaptation
- Multi-workspace creation and management for agencies and multi-client businesses
- Team member invitation system with role-based access control (Admin, Editor, Viewer)
- Workspace switching and management with Vietnamese localization
- Enterprise-grade authentication and authorization

### Out of Scope
- Advanced AI content generation (Epic 2)
- Multi-platform publishing workflows (Epic 3)
- Vietnamese market intelligence features (Epic 4)
- Analytics and performance dashboards (Epic 5)
- Mobile voice interface features (Epic 6)
- Advanced enterprise collaboration (Epic 7)

## System Architecture Alignment

This epic aligns with ATPost's hybrid Node.js/Go architecture, implementing user management services primarily in Node.js for rapid AI integration while utilizing Go services for security-critical operations. The epic integrates with the Angular web dashboard and Flutter mobile applications, leveraging the multi-provider AI architecture for brand intelligence analysis and the PostgreSQL/Redis database stack for user data and session management.

Key architectural components include:
- **Go Auth Service**: Enterprise-grade authentication with JWT tokens and SAML SSO
- **Node.js User Management Service**: API endpoints for registration, workspace management, and team operations
- **Angular Web Dashboard**: User interface for workspace management and team collaboration
- **Flutter Mobile Apps**: Mobile-optimized user onboarding and workspace switching
- **PostgreSQL Database**: User accounts, workspaces, teams, and social media connections
- **Redis Cache**: Session management and real-time collaboration features

## Detailed Design

### Services and Modules

| Service | Language | Responsibilities | Key Dependencies |
|---------|----------|------------------|------------------|
| **Auth Service** | Go 1.21 | JWT token generation/validation, password hashing, SAML SSO, OAuth flow coordination | PostgreSQL, Redis, OAuth providers (7 platforms) |
| **User Management Service** | Node.js 20 | User registration, profile management, workspace operations, team invitations | PostgreSQL, Auth Service, AI Services |
| **Social Media Integration Service** | Node.js 20 | OAuth flow handling, platform API integration, connection management | OAuth providers, PostgreSQL, Auth Service |
| **Brand Intelligence Service** | Node.js 20 | Brand voice analysis, profile optimization, cultural intelligence integration | AI providers (Z.AI, OpenAI), PostgreSQL |
| **Notification Service** | Go 1.21 | Email notifications, team invitation emails, system alerts, OTP delivery | SMTP service, PostgreSQL, SMS gateway (future) |

**Module Breakdown:**
- **Authentication Module**: Login, registration, password reset, SSO, OTP verification (email-first, extensible to SMS)
- **User Profile Module**: Personal info, brand settings, preferences
- **Workspace Module**: Workspace CRUD, member management, role assignment
- **Social Platform Module**: OAuth flows, connection management, API refresh
- **Team Collaboration Module**: Invitations, role management, permissions

### Data Models and Contracts

```sql
-- Users table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    email_verified BOOLEAN DEFAULT false,
    email_otp_code VARCHAR(6),
    otp_expires_at TIMESTAMP,
    otp_attempts INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Workspaces table
CREATE TABLE workspaces (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    description TEXT,
    brand_logo_url VARCHAR(500),
    brand_colors JSONB, -- {"primary": "#FF0000", "secondary": "#00FF00"}
    brand_voice JSONB, -- {"tone": "professional", "formality": "formal", "emoji_usage": "moderate"}
    target_audience TEXT,
    business_type VARCHAR(100),
    industry VARCHAR(100),
    created_by UUID REFERENCES users(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Workspace members table
CREATE TABLE workspace_members (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    role VARCHAR(50) NOT NULL CHECK (role IN ('admin', 'editor', 'viewer')),
    invited_by UUID REFERENCES users(id),
    invited_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    joined_at TIMESTAMP,
    UNIQUE(workspace_id, user_id)
);

-- Social media connections table
CREATE TABLE social_connections (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
    platform VARCHAR(50) NOT NULL, -- facebook, instagram, tiktok, linkedin, twitter, zalo
    platform_user_id VARCHAR(255) NOT NULL,
    platform_username VARCHAR(255),
    access_token_encrypted TEXT,
    refresh_token_encrypted TEXT,
    token_expires_at TIMESTAMP,
    connection_status VARCHAR(50) DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Data Contracts:**
- **User Profile**: `{id, email, emailVerified, createdAt, updatedAt}`
- **Workspace**: `{id, name, description, brandSettings, createdBy, members}`
- **Social Connection**: `{id, platform, platformUserId, status, connectedAt}`

### APIs and Interfaces

**Authentication APIs (Go Auth Service):**
```typescript
// POST /api/auth/register
interface RegisterRequest {
  email: string;
  password: string;
  confirmPassword: string;
}

interface RegisterResponse {
  user: UserProfile;
  token: string;
  message: string;
}

// POST /api/auth/login
interface LoginRequest {
  email: string;
  password: string;
}

// POST /api/auth/verify-otp
interface VerifyOTPRequest {
  email: string;
  otp_code: string;
}

// POST /api/auth/resend-otp
interface ResendOTPRequest {
  email: string;
}

// OTP Provider Interface (extensible design)
interface OTPProvider {
  sendOTP(recipient: string, code: string): Promise<boolean>;
  verifyDeliveryStatus(messageId: string): Promise<DeliveryStatus>;
}

interface DeliveryStatus {
  delivered: boolean;
  timestamp: string;
  error?: string;
}

// POST /api/auth/oauth/{platform}
interface OAuthCallbackRequest {
  code: string;
  state: string;
  workspaceId: string;
}
```

**User Management APIs (Node.js Service):**
```typescript
// GET /api/users/profile
interface UserProfile {
  id: string;
  email: string;
  emailVerified: boolean;
  createdAt: string;
}

// POST /api/workspaces
interface CreateWorkspaceRequest {
  name: string;
  description?: string;
  brandSettings: BrandSettings;
}

// POST /api/workspaces/{id}/invite
interface InviteTeamMemberRequest {
  email: string;
  role: 'admin' | 'editor' | 'viewer';
}

// PUT /api/workspaces/{id}/brand
interface UpdateBrandSettingsRequest {
  brandLogo?: File;
  brandColors?: BrandColors;
  brandVoice?: BrandVoice;
  targetAudience?: string;
  businessType?: string;
  industry?: string;
}
```

**Social Platform APIs:**
```typescript
// GET /api/social-platforms
interface SocialPlatform {
  id: string;
  name: string;
  displayName: string;
  oauthUrl: string;
  connectionStatus: 'connected' | 'disconnected' | 'error';
}

// GET /api/social-connections?workspaceId={id}
interface SocialConnection {
  id: string;
  platform: string;
  platformUsername: string;
  connectedAt: string;
  status: 'active' | 'error' | 'refresh_needed';
}
```

### Workflows and Sequencing

**User Registration Workflow:**
1. User submits email/password via Angular form
2. Frontend validates format and password strength
3. POST /api/auth/register to Go Auth Service
4. Go service hashes password, creates user record, generates 6-digit OTP
5. Notification Service sends verification email with OTP code
6. User enters OTP → POST /api/auth/verify-otp
7. Account activated, user redirected to workspace creation

**Social Media Connection Workflow:**
1. User selects platform from Angular dashboard
2. Redirect to platform OAuth URL with state parameter
3. User authorizes ATPost on platform
4. Platform redirects to ATPost callback with authorization code
5. POST /api/auth/oauth/{platform} to Node.js service
6. Service exchanges code for access/refresh tokens
7. Store encrypted tokens in social_connections table
8. Return success to Angular dashboard

**Team Invitation Workflow:**
1. Workspace admin enters team member email and role
2. POST /api/workspaces/{id}/invite to Node.js service
3. Create invitation record in workspace_members table
4. Notification Service sends invitation email with registration link
5. New user registers via link → auto-joins workspace with assigned role
6. Update joined_at timestamp in workspace_members table

**Workspace Switching Workflow:**
1. User selects workspace from Flutter mobile app
2. GET /api/workspaces/{id}/validate-membership
3. Go Auth Service validates user membership and role
4. Return workspace context and permissions to mobile app
5. Mobile app updates UI with appropriate workspace data

## Non-Functional Requirements

### Performance

- **User Registration**: < 2 seconds response time from form submission to confirmation
- **Login Authentication**: < 500ms for JWT validation and user session creation
- **Social Media OAuth**: Complete OAuth flow < 10 seconds end-to-end
- **Workspace Switching**: < 1 second to load new workspace context
- **Team Invitation**: Email sent within 30 seconds of invitation creation
- **Concurrent Users**: Support 10,000+ concurrent user sessions
- **Database Performance**: < 100ms query response for user/workspace lookups
- **API Latency**: 95th percentile < 200ms for all user management APIs

### Security

- **Password Hashing**: bcrypt with minimum 12 rounds for password storage
- **JWT Tokens**: RS256 asymmetric encryption, 15-minute access tokens, 7-day refresh tokens
- **OAuth Security**: PKCE implementation for mobile apps, state parameter validation, HTTPS-only callbacks
- **Token Encryption**: AES-256 encryption for social media access/refresh tokens at rest
- **Rate Limiting**: 5 login attempts per 15 minutes per IP, 10 registration attempts per hour per email
- **Vietnamese Data Protection**: Comply with Vietnamese cybersecurity law requirements for data storage and processing
- **Input Validation**: Comprehensive validation for all user inputs, XSS protection, SQL injection prevention
- **Session Security**: Secure HTTP-only cookies, CORS policies, CSRF protection
- **Enterprise SSO**: SAML 2.0 integration for enterprise customers with role-based access
- **Audit Logging**: Complete audit trail for authentication events, workspace changes, team invitations

### Reliability/Availability

- **Service Availability**: 99.9% uptime for authentication and user management services
- **Database Availability**: PostgreSQL with hot standby replication, automatic failover < 30 seconds
- **Session Persistence**: Redis cluster with automatic failover for active user sessions
- **OAuth Token Refresh**: Automatic background refresh with retry logic, user notification on failure
- **Email Delivery**: 99.5% delivery rate with retry queues for verification and invitation emails
- **Disaster Recovery**: Daily database backups with point-in-time recovery, cross-region replication
- **Graceful Degradation**: Read-only mode during authentication service outages, social media connection queuing
- **Monitoring**: Health checks every 30 seconds, automated alerting for service degradation > 5 minutes

### Observability

- **Authentication Metrics**: Login success/failure rates, registration conversion, token refresh frequencies
- **User Activity Tracking**: Registration flow completion rates, workspace creation patterns, team invitation acceptance
- **Social Media Integration**: OAuth success rates by platform, token refresh failures, API quota monitoring
- **Performance Monitoring**: API response times, database query performance, concurrent session tracking
- **Error Tracking**: Failed authentication attempts, email delivery failures, OAuth token expiration warnings
- **Security Events**: Suspicious login patterns, brute force attempts, permission escalation attempts
- **Business Intelligence**: User retention metrics, workspace usage patterns, team collaboration frequency
- **Logging**: Structured JSON logs with correlation IDs across all microservices for distributed tracing

## Dependencies and Integrations

**Core Dependencies:**
- **PostgreSQL 15.0**: Primary database for user data, workspaces, and social media connections
- **Redis 7.0**: Session management, caching, and real-time features
- **Node.js 20**: User management and social platform integration services
- **Go 1.21**: Authentication and notification microservices
- **Angular 18**: Web dashboard with Vietnamese localization
- **Flutter 3.19**: Mobile applications for onboarding and workspace management

**External Service Integrations:**
- **OAuth Providers**: Facebook Graph API, Instagram Basic Display API, TikTok Developer API, LinkedIn API, Twitter API v2, Zalo Official Account API
- **Email Service**: SendGrid or equivalent for Vietnamese email delivery with Unicode support
- **AI Providers**: Z.AI for Vietnamese NLP, OpenAI GPT-4 for brand intelligence analysis
- **File Storage**: AWS S3 or equivalent for brand logo storage and CDN delivery
- **Enterprise SSO**: SAML 2.0 identity providers (Microsoft Azure AD, Google Workspace)

**Security Libraries:**
- **bcrypt**: Password hashing (Node.js)
- **jsonwebtoken**: JWT token handling (Node.js)
- **crypto/rsa**: RSA encryption for JWT (Go)
- **crypto/aes**: AES encryption for social media tokens (Go)

**Monitoring and Observability:**
- **Prometheus**: Metrics collection
- **Grafana**: Dashboard visualization
- **ELK Stack**: Log aggregation and analysis
- **Jaeger**: Distributed tracing across microservices

## Acceptance Criteria (Authoritative)

**Story 1.1: User Registration with Email**
- AC1.1.1: User can register with email, password, and confirm password
- AC1.1.2: System validates email format and password strength (min 8 chars, 1 uppercase, 1 number)
- AC1.1.3: User receives email with 6-digit OTP code
- AC1.1.4: Account is activated after OTP verification
- AC1.1.5: User is redirected to onboarding flow after successful registration

**Story 1.2: Social Media Account Connection**
- AC1.2.1: User can connect Facebook, Instagram, TikTok, LinkedIn, YouTube, Twitter, Zalo accounts
- AC1.2.2: OAuth authentication flow works for each platform
- AC1.2.3: User can manage connected accounts (add/remove/reconnect)
- AC1.2.4: System displays connection status for each platform
- AC1.2.5: User gets clear error messages for connection failures

**Story 1.3: Profile Setup with Brand Information**
- AC1.3.1: User can upload brand logo and set brand colors
- AC1.3.2: User can describe brand voice (formal, casual, professional, etc.)
- AC1.3.3: User can add target audience information
- AC1.3.4: User can set business type and industry
- AC1.3.5: Profile information is saved and can be edited later

**Story 1.4: Workspace Creation and Management**
- AC1.4.1: User can create multiple workspaces
- AC1.4.2: User can assign social media accounts to each workspace
- AC1.4.3: User can switch between workspaces easily
- AC1.4.4: User can edit workspace settings and branding
- AC1.4.5: User can delete workspaces (with confirmation)

**Story 1.5: Team Member Invitation**
- AC1.5.1: Owner can invite team members by email
- AC1.5.2: Invitation email includes workspace details and registration link
- AC1.5.3: New team member can accept invitation and create account
- AC1.5.4: Owner can assign roles (Admin, Editor, Viewer) to team members
- AC1.5.5: Owner can revoke team member access

## Traceability Mapping

| Acceptance Criteria | Spec Section | Component/API | Test Idea |
|-------------------|--------------|---------------|-----------|
| **AC1.1.1**: User registration form | APIs and Interfaces | POST /api/auth/register | Unit test registration endpoint with valid/invalid data |
| **AC1.1.2**: Email/password validation | APIs and Interfaces | Go Auth Service validation | Integration test password strength validation |
| **AC1.1.3**: Email verification sent | Workflows and Sequencing | Notification Service | End-to-end test email delivery with Vietnamese content |
| **AC1.1.4**: Account activation | Workflows and Sequencing | POST /api/auth/verify-otp | Integration test OTP validation and account activation |
| **AC1.1.5**: Redirect to onboarding | Workflows and Sequencing | Angular routing | UI test post-registration redirect flow |
| **AC1.2.1**: Multi-platform connection | APIs and Interfaces | POST /api/auth/oauth/{platform} | Integration test OAuth flow for each platform |
| **AC1.2.2**: OAuth authentication flow | Workflows and Sequencing | OAuth Service | End-to-end OAuth flow test for each platform |
| **AC1.2.3**: Manage connected accounts | APIs and Interfaces | GET/PUT/DELETE /api/social-connections | UI test add/remove/reconnect functionality |
| **AC1.2.4**: Display connection status | Data Models | social_connections table | Unit test status query and update logic |
| **AC1.2.5**: Error message handling | APIs and Interfaces | Error handling middleware | Integration test error scenarios and user messages |
| **AC1.3.1**: Brand logo/colors | Data Models | workspaces table brand columns | Unit test brand data storage and retrieval |
| **AC1.3.2**: Brand voice description | Services and Modules | Brand Intelligence Service | Integration test AI brand voice analysis |
| **AC1.3.3**: Target audience info | Data Models | workspaces.target_audience field | UI test audience information input |
| **AC1.3.4**: Business type/industry | APIs and Interfaces | PUT /api/workspaces/{id}/brand | Integration test workspace profile update |
| **AC1.3.5**: Profile editing | APIs and Interfaces | Angular workspace settings | UI test profile edit functionality |
| **AC1.4.1**: Multiple workspaces | Data Models | workspaces table | Unit test workspace CRUD operations |
| **AC1.4.2**: Assign social accounts | Data Models | social_connections.workspace_id | Integration test account-workspace assignment |
| **AC1.4.3**: Workspace switching | Workflows and Sequencing | GET /api/workspaces/{id}/validate-membership | UI test workspace switch flow |
| **AC1.4.4**: Edit workspace settings | APIs and Interfaces | PUT /api/workspaces/{id} | Integration test workspace update operations |
| **AC1.4.5**: Delete workspaces | APIs and Interfaces | DELETE /api/workspaces/{id} | UI test workspace deletion with confirmation |
| **AC1.5.1**: Invite team members | APIs and Interfaces | POST /api/workspaces/{id}/invite | Integration test invitation creation |
| **AC1.5.2**: Invitation emails | Services and Modules | Notification Service | End-to-end test invitation email delivery |
| **AC1.5.3**: Accept invitations | Workflows and Sequencing | Registration with invitation token | UI test invitation acceptance flow |
| **AC1.5.4**: Assign team roles | Data Models | workspace_members.role field | Unit test role-based permissions |
| **AC1.5.5**: Revoke team access | APIs and Interfaces | DELETE /api/workspaces/{id}/members/{userId} | Integration test member removal |

## Risks, Assumptions, Open Questions

**Risks:**
- **OAuth API Changes**: Social media platforms may change OAuth implementations breaking existing integrations
- **Vietnamese Email Delivery**: SMTP providers may have inconsistent support for Vietnamese Unicode characters
- **Token Storage Security**: Encrypted storage of social media access tokens requires robust key management
- **Multi-Platform Rate Limits**: Concurrent OAuth flows across 7 platforms may trigger rate limiting
- **Workspace Scaling**: Database query performance may degrade with large numbers of workspaces per user
- **Cross-Platform Session Sync**: Real-time session synchronization between web and mobile may face network inconsistencies

**Assumptions:**
- All 7 social media platforms provide stable OAuth 2.0 implementations for Vietnamese market
- Vietnamese users have reliable email delivery for OTP codes and invitation emails
- Enterprise customers will utilize SAML SSO integration for team management
- Brand voice analysis using AI providers will accurately understand Vietnamese cultural context
- PostgreSQL performance will remain acceptable with projected user growth patterns
- Mobile network conditions in Vietnam will support OAuth flows and real-time features

**Open Questions:**
- Should we implement social media connection retry logic for platform API failures?
- What is the maximum number of workspaces per user for optimal performance?
- How should we handle social media platform API deprecation and migration?
- Should brand logo storage include image optimization for Vietnamese networks?
- What are the specific Vietnamese data residency requirements for user data?
- Should we implement progressive workspace loading for mobile apps with limited bandwidth?
- When should we implement SMS OTP delivery for Vietnamese market? (Post-Sprint 1)

## Test Strategy Summary

**Test Levels:**
- **Unit Tests**: Individual service functions, database models, API endpoints
- **Integration Tests**: OAuth flows, database operations, microservice communication
- **End-to-End Tests**: Complete user journeys from registration to workspace management
- **Performance Tests**: Load testing for concurrent users and OAuth flow timing
- **Security Tests**: Authentication bypass attempts, token encryption validation

**Test Frameworks:**
- **Go Services**: Go testing package with testify for assertions
- **Node.js Services**: Jest with supertest for API testing
- **Angular Frontend**: Jasmine with Karma runner, Protractor for E2E
- **Flutter Mobile**: Flutter test framework for widget and integration tests
- **Database**: Testcontainers for isolated database testing

**Coverage Requirements:**
- **Unit Test Coverage**: 90%+ for critical authentication and user management logic
- **API Coverage**: 100% of public endpoints with positive and negative test cases
- **AC Coverage**: 100% of acceptance criteria mapped to automated tests
- **Edge Cases**: Vietnamese character encoding, network failures, token expiration

**Test Environments:**
- **Development**: Local test databases with mock OAuth providers
- **Staging**: Production-like environment with real social media platform sandbox APIs
- **Vietnamese Localization**: Dedicated test environment for Vietnamese language and cultural features
- **Performance Testing**: Load environment simulating Vietnamese network conditions

**Key Test Scenarios:**
- Complete registration flow with Vietnamese OTP verification
- OAuth authentication for all 7 social media platforms
- Workspace creation, branding setup, and team member invitations
- Cross-platform session synchronization between web and mobile
- Error handling for network failures and platform API rate limits
- Security testing for authentication bypass and token manipulation