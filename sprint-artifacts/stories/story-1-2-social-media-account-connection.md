# Story 1.2: Social Media Account Connection

Status: drafted

## Story

As a new user,
I want to connect my social media accounts,
so that I can publish content to multiple platforms.

## Acceptance Criteria

1. User can connect Facebook, Instagram, TikTok, LinkedIn, YouTube, Twitter, Zalo accounts (AC: 1.2.1)
2. OAuth authentication flow works for each platform (AC: 1.2.2)
3. User can manage connected accounts (add/remove/reconnect) (AC: 1.2.3)
4. System displays connection status for each platform (AC: 1.2.4)
5. User gets clear error messages for connection failures (AC: 1.2.5)

## Tasks / Subtasks

### Backend Implementation
- [ ] Set up OAuth provider configurations (AC: 1.2.1, 1.2.2)
  - [ ] Configure Facebook Graph API with permissions
  - [ ] Configure Instagram Basic Display API
  - [ ] Configure TikTok API with required scopes
  - [ ] Configure LinkedIn API for company pages
  - [ ] Configure YouTube Data API v3
  - [ ] Configure Twitter/X API v2
  - [ ] Configure Zalo OA API (Vietnamese-specific)
- [ ] Implement OAuth flow service (AC: 1.2.2)
  - [ ] Create OAuth state management with JWT
  - [ ] Implement callback endpoint for each platform
  - [ ] Handle OAuth token exchange and refresh
  - [ ] Store encrypted tokens in database
  - [ ] Implement token refresh scheduling
- [ ] Create social account management API (AC: 1.2.3)
  - [ ] POST /api/social/connect - Initiate OAuth flow
  - [ ] POST /api/social/disconnect - Remove account
  - [ ] GET /api/social/accounts - List connected accounts
  - [ ] POST /api/social/reconnect - Refresh expired tokens
  - [ ] PUT /api/social/accounts/:id - Update account settings
- [ ] Implement database schema (AC: 1.2.3)
  - [ ] Create social_accounts table with platform fields
  - [ ] Create oauth_tokens table with encrypted storage
  - [ ] Add indexes for user_id and platform
  - [ ] Implement audit fields for connection tracking
- [ ] Add security measures (Dev Process Rules)
  - [ ] Encrypt all OAuth tokens at rest
  - [ ] Implement rate limiting for OAuth flows
  - [ ] Add CSRF protection for state parameters
  - [ ] Log all OAuth activities for audit

### Frontend Implementation (Angular)
- [ ] Create social connections component (AC: 1.2.1, 1.2.3)
  - [ ] Platform selection grid with icons
  - [ ] Vietnamese labels for each platform
  - [ ] Connected accounts management view
  - [ ] Connection status indicators (connected/disconnected/error)
  - [ ] Last sync timestamp display
- [ ] Implement OAuth flow UI (AC: 1.2.2)
  - [ ] Platform-specific connect buttons
  - [ ] OAuth popup/redirect handling
  - [ ] Loading states during connection
  - [ ] Success confirmation with platform details
  - [ ] Account preview after connection
- [ ] Create account management interface (AC: 1.2.3, 1.2.4)
  - [ ] Connected accounts dashboard
  - [ ] Account details modal (username, followers, etc.)
  - [ ] Disconnect confirmation dialog
  - [ ] Reconnect button for expired tokens
  - [ ] Account visibility toggle
- [ ] Implement error handling (Dev Process Rules) [Source: tech-spec-epic-1.md#Security]
  - [ ] User-friendly error messages for:
    - OAuth denied/rejected
    - Invalid credentials
    - Platform API limits
    - Network failures
    - Token expiration
  - [ ] Retry mechanism with exponential backoff
  - [ ] Help links for platform-specific issues

### Mobile Implementation (Flutter)
- [ ] Create social connection screens (AC: 1.2.1, 1.2.3)
  - [ ] Platform grid with Vietnamese naming
  - [ ] Native OAuth flow integration
  - [ ] Deep link handling for OAuth callbacks
  - [ ] Connected accounts management view
  - [ ] Pull-to-refresh for account status
- [ ] Implement OAuth integration (AC: 1.2.2)
  - [ ] Custom tabs for OAuth flow
  - [ ] OAuth state management via secure storage
  - [ ] Platform-specific OAuth handling
  - [ ] Success/failure navigation
  - [ ] Biometric confirmation for sensitive actions
- [ ] Create account management UI (AC: 1.2.3, 1.2.4)
  - [ ] Swipe-to-delete for accounts
  - [ ] Account detail screens with metrics
  - [ ] Reconnect workflow with animations
  - [ ] Status cards with Vietnamese descriptions
  - [ ] Haptic feedback for interactions

### Testing
- [ ] Write unit tests for OAuth service (Dev Process Rules)
  - [ ] Test token encryption/decryption
  - [ ] Test state parameter generation/validation
  - [ ] Test token refresh logic
  - [ ] Test platform-specific configurations
- [ ] Write integration tests for API endpoints (Dev Process Rules)
  - [ ] Test complete OAuth flow simulation
  - [ ] Test account connection/disconnection
  - [ ] Test error scenarios
  - [ ] Test concurrent connections
- [ ] Write end-to-end tests (Dev Process Rules)
  - [ ] Test full connection flow for each platform
  - [ ] Test mobile OAuth deep links
  - [ ] Test cross-platform connection management
  - [ ] Test error recovery flows

### Vietnamese Platform Integration
- [ ] Zalo OA Integration (AC: 1.2.1) [Source: prd.md#Vietnamese-Market-Requirements]
  - [ ] Configure Zalo Official Account API
  - [ ] Implement Zalo OAuth 2.0 flow
  - [ ] Handle Vietnamese phone number validation
  - [ ] Support Vietnamese content policies
  - [ ] Add Zalo-specific permission scopes
- [ ] Cultural adaptation for social platforms
  - [ ] Vietnamese platform icons and branding
  - [ ] Localized connection instructions
  - [ ] Vietnamese help documentation
  - [ ] Cultural sensitivity in messaging

### Error Handling and Edge Cases
- [ ] Backend error handling [Source: tech-spec-epic-1.md#Reliability]
  - [ ] OAuth provider rate limits: Queue requests, notify user
  - [ ] Invalid tokens: Force re-authentication
  - [ ] Platform API changes: Graceful degradation
  - [ ] Network timeouts: Retry with backoff
  - [ ] Account deauthorization: Clean up tokens
- [ ] Frontend error handling
  - [ ] Platform-specific error messages
  - [ ] Progressive disclosure of technical details
  - [ ] Fallback UI for API failures
  - [ ] Offline mode indication
- [ ] Mobile error handling
  - [ ] Deep link interception failures
  - [ ] WebView authentication issues
  - [ ] Network connectivity problems
  - [ ] App backgrounding during OAuth

## Dev Notes

### Architecture Patterns and Constraints
- Use Node.js Social Media Integration Service for OAuth coordination [Source: architecture.md#Decision-Summary]
- Implement provider abstraction pattern for easy platform addition [Source: tech-spec-epic-1.md#Services]
- Encrypt all tokens using AES-256-GCM with rotation support
- Use JWT with short expiry for OAuth state management [Source: architecture.md#Security]
- Vietnamese platform integration must prioritize Zalo requirements [Source: prd.md#Vietnamese-Market]

### Source Tree Components to Touch
- `atp-services/social-media-service/` - OAuth and platform integration
- `atp-database/schemas/social_media.sql` - Database schema
- `atp-web/src/app/features/social/` - Angular social components
- `atp-mobile/lib/features/social/` - Flutter social screens

### Security Requirements
- Never store plaintext tokens [Source: architecture.md#Security]
- Implement PKCE for mobile OAuth flows
- Use HTTP-only cookies for sensitive tokens
- Validate OAuth state parameters strictly
- Log all OAuth events for security monitoring

### Vietnamese Market Compliance
- Zalo integration is mandatory for Vietnamese users [Source: prd.md#Zalo-Integration]
- All error messages must be Vietnamese-localizable
- Respect Vietnamese data protection regulations
- Handle Vietnamese character encoding properly

### Learnings from Previous Story

**From Story 1-1 (Status: review)**

- **Authentication Patterns**: JWT-based authentication established - reuse same patterns for OAuth state management
- **Database Security**: Encrypted storage patterns implemented - extend to OAuth tokens
- **Error Handling Framework**: Vietnamese error message structure defined - apply to social platform errors
- **Testing Setup**: Test infrastructure initialized - follow same patterns for social media tests
- **OTP System**: 6-digit verification implemented - consider for sensitive account operations

[Source: stories/story-1-1-user-registration-with-email.md#Dev-Agent-Record]

### Testing Standards Summary
- Unit tests with 80% coverage minimum [Source: dev-process-rules.md#Rule-4]
- OAuth flows require integration testing with provider sandboxes
- Mobile OAuth must be tested on both Android and iOS
- Vietnamese content rendering must be tested on all platforms

### Project Structure Notes
- Follow unified project structure with proper module separation
- Platform configurations should be environment-specific
- Use TypeScript interfaces for type safety
- Implement proper error boundaries for OAuth flows

### References
- [Source: specs/epics-and-stories.md#EPIC-1] - Story requirements and ACs
- [Source: specs/architecture.md#Decision-Summary] - Technical decisions and patterns
- [Source: specs/tech-spec-epic-1.md] - Epic 1 technical specifications
- [Source: specs/prd.md#Vietnamese-Market-Requirements] - Vietnamese market requirements

## Dev Agent Record

### Context Reference

<!-- Path(s) to story context XML will be added here by context workflow -->

### Agent Model Used

Claude Opus 4.5

### Debug Log References
- 2025-12-12: Initial story creation based on epics-and-stories.md
- 2025-12-12: Analyzed previous story 1-1 for patterns and learnings
- 2025-12-12: Incorporated Vietnamese market requirements for Zalo
- 2025-12-12: Designed OAuth architecture following security patterns from story 1-1

### Completion Notes List
- Story created with complete acceptance criteria from epics.md
- Tasks aligned with Dev Process Rules requirements
- Vietnamese market compliance addressed with Zalo integration
- Security requirements implemented per architecture decisions
- OAuth patterns designed to leverage authentication infrastructure from story 1-1
- Error handling framework extended from previous story patterns

### File List
- Stories: `/specs/sprint-artifacts/stories/story-1-2-social-media-account-connection.md`

### Change Log
- 2025-12-12: Initial story creation
- 2025-12-12: Added comprehensive task breakdown
- 2025-12-12: Included Vietnamese platform requirements
- 2025-12-12: Added OAuth security patterns from story 1-1
- 2025-12-12: Designed mobile OAuth integration with deep linking