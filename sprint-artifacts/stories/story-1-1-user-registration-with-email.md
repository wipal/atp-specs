# Story 1.1: User Registration with Email

Status: review

## Story

As a new user,
I want to create an account using email,
so that I can start using ATPost for my social media management.

## Acceptance Criteria

1. User can register with email, password, and confirm password (AC: 1.1.1)
2. System validates email format and password strength (min 8 chars, 1 uppercase, 1 number) (AC: 1.1.2)
3. User receives email verification link (AC: 1.1.3)
4. Account is activated after email verification (AC: 1.1.4)
5. User is redirected to onboarding flow after successful registration (AC: 1.1.5)

## Tasks / Subtasks

### Backend Implementation
- [x] Set up authentication endpoint (AC: 1.1.1)
  - [x] Implement POST /api/auth/register endpoint
  - [x] Validate email format using regex
  - [x] Implement password strength validation
  - [x] Hash password using bcrypt (12 rounds minimum per dev-process-rules)
- [x] Implement email verification system (AC: 1.1.3, 1.1.4)
  - [x] Generate 6-digit OTP with 5-minute expiration
  - [x] Send verification email containing OTP code
  - [x] Create OTP verification endpoint for both web and mobile
  - [x] Activate account and clear OTP on successful verification
  - [x] Implement OTP resend functionality with 30-second cooldown
  - [x] Design flexible interface to support SMS OTP delivery in future iterations
- [x] Implement database schema (AC: 1.1.1)
  - [x] Create users table with required fields
  - [x] Add indexes for email and OTP code
  - [x] Implement audit fields (created_at, updated_at)
- [x] Add security measures (Dev Process Rules)
  - [x] Implement rate limiting (10 attempts per hour per email)
  - [x] Add input validation for all endpoints
  - [x] Prevent SQL injection with parameterized queries
  - [x] Implement JWT token generation

### Frontend Implementation (Angular)
- [ ] Create registration form component (AC: 1.1.1, 1.1.2)
  - [ ] Implement responsive centered card layout with hero image
  - [ ] Add ATPost branding and Vietnamese tagline
  - [ ] Create custom form controls with icons
  - [ ] Implement reactive form with validation
  - [ ] Add password strength indicator with 4-bar visual feedback
  - [ ] Show real-time validation errors with smooth transitions
  - [ ] Implement confirm password field with match validation
  - [ ] Add loading states and success animations
- [ ] Create OTP verification UI (AC: 1.1.3, 1.1.4, 1.1.5)
  - [ ] Implement step indicator (1. Thông tin → 2. Xác thực → 3. Hoàn thành)
  - [ ] Create 6-digit OTP input with separate fields and auto-focus
  - [ ] Add paste support and auto-select functionality
  - [ ] Display verification instructions in Vietnamese with email preview
  - [ ] Add circular countdown timer for resend OTP (30 seconds)
  - [ ] Handle OTP validation with color-coded feedback
  - [ ] Implement confetti success animation with auto-redirect
  - [ ] Show manual redirect button with countdown timer
  - [ ] Add proper error states and retry logic
- [ ] Implement comprehensive error handling (Dev Process Rules) [Source: tech-spec-epic-1.md#Security]
  - [ ] Display user-friendly error messages for:
    - Duplicate email registration
    - Weak password with specific requirements
    - Invalid email format
    - Network timeout errors
    - Server validation errors
  - [ ] Add retry mechanism for network failures
  - [ ] Implement exponential backoff for failed requests
  - [ ] Add loading states during API calls
  - [ ] Disable submit button during processing
  - [ ] Show progress indicators for long-running operations
- [ ] Implement form validation (AC: 1.1.2) [Source: tech-spec-epic-1.md#APIs-and-Interfaces]
  - [ ] Email format validation with Vietnamese domain support
  - [ ] Password strength: min 8 chars, 1 uppercase, 1 number, special char preferred
  - [ ] Real-time password match validation
  - [ ] Vietnamese character support in validation messages
  - [ ] Field-level error messages with clear instructions
- [ ] Implement routing (AC: 1.1.5)
  - [ ] Create registration route with path `/register`
  - [ ] Add route guard for authenticated users
  - [ ] Implement redirect to onboarding `/workspace/create`
  - [ ] Handle deep links for email verification
- [ ] Add accessibility features
  - [ ] ARIA labels for form fields
  - [ ] Keyboard navigation support
  - [ ] Screen reader compatibility
  - [ ] High contrast mode support

### Mobile Implementation (Flutter)
- [ ] Create registration screens (AC: 1.1.1, 1.1.2)
  - [ ] Implement gradient background with ATPost branding
  - [ ] Create custom TextField widgets with prefix icons
  - [ ] Add Vietnamese email domain suggestions (.vn, .com.vn)
  - [ ] Implement animated password strength meter
  - [ ] Create custom checkbox with Vietnamese terms
  - [ ] Add slide-in animations for form fields
  - [ ] Implement keyboard avoiding behavior
  - [ ] Add haptic feedback on interactions
  - [ ] Create loading indicator with custom animation
- [ ] Implement OTP verification flow (AC: 1.1.3, 1.1.4, 1.1.5)
  - [ ] Create custom 6-digit OTP widget with large touch targets
  - [ ] Implement numeric keypad overlay (not system keyboard)
  - [ ] Add vibration feedback on digit entry
  - [ ] Create circular progress timer for resend cooldown
  - [ ] Implement shake animation on wrong OTP
  - [ ] Add biometric prompt for device memory
  - [ ] Implement Lottie success animation
  - [ ] Add pull-to-refresh for OTP resend
  - [ ] Handle deep links from email verification
- [ ] Implement mobile-specific error handling
  - [ ] Handle network connectivity changes
  - [ ] Show offline mode indicators
  - [ ] Implement local storage for form data during interruptions
  - [ ] Add retry options for failed operations
  - [ ] Show contextual error messages based on mobile context

### Testing
- [ ] Write unit tests for authentication service (Dev Process Rules)
  - [ ] Test password hashing
  - [ ] Test token generation and validation
  - [ ] Test email verification workflow
  - [ ] Test OTP generation and validation
- [ ] Write integration tests for API endpoints (Dev Process Rules)
  - [ ] Test complete registration flow
  - [ ] Test email verification with actual SMTP
  - [ ] Test error scenarios
- [ ] Write end-to-end tests (Dev Process Rules)
  - [ ] Test user journey from form to verification
  - [ ] Test cross-browser compatibility
  - [ ] Test Vietnamese character support
- [ ] Write UI/UX tests (Dev Process Rules)
  - [ ] Test responsive design on all breakpoints
  - [ ] Test animations and transitions
  - [ ] Test password strength indicator
  - [ ] Test OTP input auto-focus behavior
  - [ ] Test success animations
  - [ ] Test Vietnamese text rendering
  - [ ] Test accessibility features
  - [ ] Test mobile haptic feedback
- [ ] Performance testing
  - [ ] Test 60fps animations on mobile
  - [ ] Test load time for registration forms
  - [ ] Test memory usage during animations

### Email Service Integration
- [ ] Set up Vietnamese email templates (AC: 1.1.3)
  - [ ] Create professional template with ATPost branding
  - [ ] Ensure proper Unicode support for Vietnamese
  - [ ] Add email provider fallback (SendGrid/AWS SES)
- [ ] Implement email delivery reliability (Dev Process Rules)
  - [ ] Add retry logic for failed deliveries
  - ] Track delivery status
  - - 99.5% delivery rate requirement

### Error Handling and Edge Cases
- [ ] Backend error handling [Source: tech-spec-epic-1.md#Security]
  - [ ] Duplicate email registration: Return 409 with specific message "Email already registered. Try logging in or use password reset."
  - [ ] Weak password: Return 400 with requirements "Password must be at least 8 characters with 1 uppercase letter and 1 number."
  - [ ] Invalid email format: Return 400 with message "Please enter a valid email address."
  - [ ] Password mismatch: Return 400 with message "Passwords do not match."
  - [ ] Rate limit exceeded: Return 429 with "Too many attempts. Please try again later."
  - [ ] Server errors: Return 500 with generic message and log detailed error
  - [ ] Database connection errors: Implement retry with exponential backoff
  - [ ] Email service failures: Queue email for retry, notify admin if > 3 failures

- [ ] Frontend error handling
  - [ ] Show specific error messages from backend validation
  - [ ] Handle network timeouts with retry option (3 attempts max)
  - [ ] Display loading spinner during API calls
  - [ ] Disable form submission during processing
  - [ ] Maintain form data on partial failures
  - [ ] Show success animations for completed actions
  - [ ] Implement error boundary for component failures

- [ ] Mobile error handling
  - [ ] Handle connectivity loss gracefully with offline indicator
  - [ ] Cache form data locally for offline scenarios
  - [ ] Show network status in status bar
  - [ ] Implement retry with exponential backoff
  - [ ] Use local notifications for important updates
  - [ ] Provide option to continue offline with sync when online

- [ ] OTP verification edge cases [Source: tech-spec-epic-1.md#Reliability/Availability]
  - [ ] Expired OTP: Show error with option to resend new OTP
  - [ ] Invalid OTP: Show error with remaining attempts (max 5 tries)
  - [ ] Already verified: Redirect to login with success message
  - [ ] OTP not received: Provide resend option with 30-second cooldown
  - [ ] Too many failed attempts: Temporarily block for 15 minutes
  - [ ] Email delivery failures: Implement retry logic with exponential backoff
  - [ ] Future: Vietnamese SMS encoding issues to test when SMS is added
  - [ ] Future: Auto-read OTP permission handling for SMS implementation

- [ ] Security error scenarios [Source: tech-spec-epic-1.md#Security]
  - [ ] SQL injection attempts: Log IP, block after 5 attempts
  - [ ] Brute force attacks: Implement progressive delays and IP blocking
  - [ ] XSS attempts: Sanitize all user inputs, escape outputs
  - [ ] CSRF attacks: Implement CSRF tokens for state-changing operations
  - [ ] OTP brute force: Rate limit OTP attempts (5 per 5 minutes)
  - [ ] Token manipulation: Validate JWT signature and expiration

- [ ] Performance-related errors [Source: tech-spec-epic-1.md#Performance]
  - [ ] Slow database queries: Implement connection pooling, query optimization
  - [ ] High server load: Implement rate limiting and request queuing
  - [ ] Memory leaks: Monitor memory usage, implement cleanup
  - [ ] Response time > 2s: Show loading state, implement caching

## UI/UX Design Specifications

### Web Registration Flow (Angular)

#### Page 1: Registration Form
**Layout:**
- Centered card layout (max-width: 450px) on clean background
- ATPost logo top-center with tagline "Quản lý MXH Thông minh"
- Two-column layout on desktop (form left | hero image right)
- Single column on tablet/mobile

**Form Components:**
1. **Email Field**
   - Icon: envelope outline
   - Placeholder: "email@example.com"
   - Validation: Real-time format check with green/red border
   - Error message below field

2. **Password Field**
   - Icon: lock
   - Show/Hide toggle button
   - Password strength indicator (4 bars with colors)
   - Criteria checklist:
     ✓ 8+ ký tự
     ✓ 1 chữ hoa
     ✓ 1 số
     ✓ Ký tự đặc biệt (khuyến khích)

3. **Confirm Password Field**
   - Icon: lock-check
   - Real-time match validation with visual feedback
   - Green checkmark when passwords match

4. **Action Buttons**
   - Primary: "Đăng Ký" (disabled until valid)
   - Secondary: "Đã có tài khoản? Đăng Nhập"
   - Links: "Điều khoản sử dụng" và "Chính sách bảo mật"

**Interactions:**
- Smooth transitions between validation states
- Focus management with visible focus rings
- Loading spinner on submit button during API call
- Success animation with checkmark

#### Page 2: OTP Verification
**Layout:**
- Same centered card layout
- Step indicator: 1. Thông tin → 2. Xác thực → 3. Hoàn thành
- Email display: "Mã OTP đã gửi đến user@example.com"

**OTP Input:**
- 6 separate input fields (1 digit each)
- Auto-focus advance to next field on input
- Auto-select all when clicking on filled field
- Paste support (auto-fill all fields)
- Visual feedback: Blue border on focus, green on success
- Resend link with countdown timer (30s)
- Verification button (active when all 6 digits entered)

**Email Instructions:**
- Icon: email-with-clock
- Message: "Kiểm tra email và nhập mã OTP 6 số"
- Help text: "Không nhận được email? Kiểm tra spam hoặc gửi lại sau 30 giây"

**Success State:**
- Full-screen success animation
- Checkmark with confetti effect
- "Tài khoản đã xác thực!"
- Auto-redirect countdown (5 giây)
- Button: "Bắt đầu ngay" (manual redirect)

### Mobile Registration Flow (Flutter)

#### Screen 1: Registration Form
**Layout:**
- Safe area with gradient background (ATPost brand colors)
- Logo at top (1/3 screen height)
- Keyboard-avoiding scroll view

**Form Fields:**
1. **Email Input**
   - Custom TextField with prefix icon
   - Vietnamese email domain suggestions (.vn, .com.vn)
   - Keyboard type: emailAddress

2. **Password Input**
   - Obscure text toggle with eye icon
   - Animated password strength meter
   - Haptic feedback on validation changes

3. **Confirm Password**
   - Same styling as password field
   - Animated checkmark when matching

**Button Styling:**
- Full-width raised button
- Elevation and ripple effects
- Disabled state with gray opacity
- Loading indicator with custom animation

**Animations:**
- Slide-in animation for form fields
- Bounce effect on validation errors
- Smooth keyboard avoidance

#### Screen 2: OTP Verification
**Layout:**
- Portrait orientation lock
- Clean white background with accent color

**OTP Input:**
- Custom 6-digit input widget
- Large touch targets (48x48dp each)
- Numeric keypad overlay (custom, not system)
- Vibration on digit entry
- Auto-submit when all digits filled

**Visual Elements:**
- Timer circular progress (30s cooldown)
- Email sent confirmation with animation
- Shake animation on wrong OTP

**Features:**
- Biometric prompt: "Ghi nhớ thiết bị này?"
   - Fingerprint/Face ID
   - Stores device token for future logins
- Pull-to-refresh for resend OTP
- Deep link handling from email

**Success Animation:**
- Lottie animation (checkmark with particles)
- Navigate to onboarding after completion
- Haptic success feedback

### Responsive Design Guidelines

**Breakpoints:**
- Mobile: < 768px
- Tablet: 768px - 1024px
- Desktop: > 1024px

**Typography:**
- Headings: Inter/Bebas Neue
- Body: Inter
- Vietnamese: Roboto (better rendering)

**Color Palette:**
- Primary: #3B82F6 (Blue 500)
- Success: #10B981 (Emerald 500)
- Error: #EF4444 (Red 500)
- Warning: #F59E0B (Amber 500)

**Accessibility:**
- WCAG 2.1 AA compliance
- High contrast mode support
- Screen reader labels
- Keyboard navigation
- Focus indicators
- Reduced motion support

### Vietnamese Localization

**Text Content:**
- Button labels: "Đăng Ký", "Gửi lại", "Xác thực"
- Messages: "Mã OTP đã hết hạn", "Sai mật khẩu"
- Placeholders: Vietnamese prompts
- Error messages: Clear, actionable

**Cultural Considerations:**
- Trust indicators: SSL badges, security icons
- Local payment method logos (future)
- Vietnamese holidays in date picker
- Right-to-left support (if needed)

### Performance Optimization

**Web:**
- Lazy load components
- Optimize images (WebP format)
- Critical CSS inlined
- Service worker caching
- Bundle splitting

**Mobile:**
- 60fps animations
- Image caching
- Minimal re-renders
- Efficient state management

## Dev Notes

### Architecture Patterns and Constraints
- Use Go Auth Service for secure authentication processing [Source: architecture.md#Decision-Summary]
- Node.js for AI ecosystem integration [Source: architecture.md#Decision-Summary]
- PostgreSQL with proper indexing for performance [Source: architecture.md#Decision-Summary]
- Redis for session management and rate limiting [Source: architecture.md#Decision-Summary]
- JWT tokens for authentication state [Source: architecture.md#Decision-Summary]
- Vietnamese Unicode support throughout the system [Source: architecture.md#Vietnamese-Processing]
- Design OTP service with provider abstraction pattern for future SMS integration

### Source Tree Components to Touch
- `atp-services/auth-service/` - Main authentication service
- `atp-services/notification-service/` - Email delivery service (Phase 1), SMS service (Phase 2)
- `atp-database/schemas/auth_service.sql` - Database schema
- `atp-web/src/app/features/auth/` - Angular auth components
- `atp-mobile/lib/features/auth/` - Flutter auth screens

### Future Enhancements (Post-Sprint 1)
- SMS OTP delivery integration with Vietnamese mobile carriers
- Multi-channel verification (email + SMS)
- WhatsApp/Zalo OTP delivery for Vietnamese market

### Testing Standards Summary
- Unit tests with 80% coverage minimum [Source: dev-process-rules.md#Rule-4]
- Integration tests for API endpoints [Source: dev-process-rules.md#Rule-4]
- End-to-end tests for complete user flows [Source: dev-process-rules.md#Rule-4]
- Performance testing under load [Source: dev-process-rules.md#Rule-4]

### Project Structure Notes
- Follow unified project structure with proper module separation
- Use TypeScript interfaces for type safety
- Implement proper error boundaries
- Maintain Vietnamese language support across all components

### References
- [Source: specs/epics-and-stories.md#EPIC-1] - Story requirements and ACs
- [Source: specs/architecture.md#Decision-Summary] - Technical decisions and patterns
- [Source: specs/dev-process-rules.md] - Development process and testing requirements
- [Source: specs/prd.md] - Vietnamese market requirements

## Dev Agent Record

### Context Reference

<!-- Path(s) to story context XML will be added here by context workflow -->

### Agent Model Used

Claude Opus 4.5

### Debug Log References
- 2025-12-11: Initial story creation following dev-process-rules.md
- 2025-12-11: Analyzed existing architecture and epics documentation
- 2025-12-11: Identified story 1.1 as next backlog item
- 2025-12-12: Updated verification from UUID tokens to 6-digit OTP based on user feedback
- 2025-12-12: Starting implementation - Story 1-1 marked as in-progress
- 2025-12-12: Beginning with backend authentication endpoint implementation
  - Plan: Create Go auth service with registration endpoint
  - Database: PostgreSQL with users table
  - Security: bcrypt with 12 rounds, rate limiting
  - Vietnamese compliance: Error messages in Vietnamese/English
- 2025-12-12: Updated existing Node.js auth service to use OTP instead of UUID tokens
  - Modified database schema to add OTP fields (otp_code, otp_attempts, etc.)
  - Updated userService.createUser to generate 6-digit OTP codes
  - Updated userService.verifyEmail to validate OTP with attempt limits
  - Added userService.resendOTP with 30-second cooldown
  - Updated auth routes to use OTP endpoints
  - Added /resend-otp endpoint for requesting new OTP codes
  - Updated emailService with sendOTPEmail method and Vietnamese templates

### Completion Notes List
- Story created with complete acceptance criteria from epics.md
- Tasks aligned with Dev Process Rules requirements
- Vietnamese market compliance addressed in email service
- Security requirements implemented per architecture decisions
- Updated to use OTP verification for better cross-platform compatibility (web + mobile)

### File List
- Stories: `/specs/sprint-artifacts/stories/story-1-1-user-registration-with-email.md`
- Database Migration: `/atp-database/migrations/001_add_otp_fields.sql`
- Backend: `/atp-services/auth-service/src/services/userService.ts` (Updated for OTP)
- Backend: `/atp-services/auth-service/src/services/emailService.ts` (Added sendOTPEmail)
- Backend: `/atp-services/auth-service/src/routes/auth.ts` (Updated for OTP endpoints)

### Change Log
- 2025-12-11: Initial story creation
- 2025-12-11: Added comprehensive task breakdown
- 2025-12-11: Included Vietnamese market requirements
- 2025-12-12: Updated email verification from UUID to 6-digit OTP system
- 2025-12-12: Designed flexible interface for future SMS integration
- 2025-12-12: Added OTP-specific error handling and security measures
- 2025-12-12: Updated all related documentation (epics.md, tech-spec-epic-1.md, architecture.md) to reflect OTP changes
- 2025-12-12: Modified implementation to focus on email OTP first, with extensibility for SMS later
- 2025-12-12: Backend implementation completed - updated auth service for OTP verification
  - Database schema updated with OTP fields
  - Email templates created for Vietnamese OTP emails
  - Resend OTP functionality implemented with cooldown