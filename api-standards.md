# ATPost API Standards

## Table of Contents
- [Response Format Standards](#response-format-standards)
- [Error Codes Definition](#error-codes-definition)
- [Message Keys Definition](#message-keys-definition)
- [Service-Specific Codes](#service-specific-codes)
- [Implementation Guidelines](#implementation-guidelines)

## Response Format Standards

### Standard Success Response
```typescript
interface SuccessResponse<T = any> {
  success: true;
  data: T;
  message?: string; // Optional success message
  messageKey?: string; // Message key for localization
  metadata?: { // Optional - controlled by ?metadata query parameter
    timestamp: string; // ISO 8601 UTC
    requestId: string;
    processingTime: number; // milliseconds
    version: string; // API version
    pagination?: {
      page: number;
      limit: number;
      total: number;
      totalPages: number;
    };
  };
}
```

### Standard Error Response
```typescript
interface ErrorResponse {
  success: false;
  error: {
    code: string; // Format: ERR_{SERVICE}_{ERROR_ID}
    message: string; // English message
    messageKey: string; // Message key for localization
    details?: any; // Additional error details
    field?: string; // Field name for validation errors
    timestamp?: string; // Only included with metadata
    requestId?: string; // Only included with metadata
  };
  metadata?: { // Optional - controlled by ?metadata query parameter
    timestamp: string; // ISO 8601 UTC
    requestId: string;
    version: string; // API version
  };
}
```

### Metadata Control

Clients can control whether metadata is included via query parameter:
- **Include metadata** (default): `GET /api/users` or `GET /api/users?metadata=true`
- **Exclude metadata**: `GET /api/users?metadata=false`

**Best Practices:**
- Include metadata during development and debugging
- Exclude metadata in production to reduce response size
- Always include requestId in error logs server-side for debugging

### Vietnamese Error Context
```typescript
interface VietnameseErrorContext {
  region?: 'HN' | 'HCM' | 'DN' | 'OTHER';
  supportHotline?: string;
  workingHours?: {
    start: string;
    end: string;
    timezone: string;
  };
  holidaySupport?: boolean;
  vietnameseLocalized?: boolean;
}
```

## Error Codes Definition

### Format: `ERR_{SERVICE}_{CATEGORY}_{ID}`

**Service Abbreviations:**
- `AUT` - Authentication Service
- `USR` - User Management Service
- `SOC` - Social Media Integration Service
- `BRD` - Brand Intelligence Service
- `NOT` - Notification Service
- `WRK` - Workspace Service
- `TMS` - Team Management Service
- `CNT` - Content Service
- `ANA` - Analytics Service
- `SCH` - Scheduler Service
- `SEC` - Security Service
- `COM` - Common/Generic

**Categories:**
- `VAL` - Validation
- `AUTH` - Authentication/Authorization
- `NOTF` - Not Found
- `PERM` - Permission
- `BUS` - Business Logic
- `SYS` - System
- `NET` - Network
- `EXT` - External Service
- `DB` - Database
- `SEC` - Security

### Generic Error Codes

```typescript
// System Errors (1000-1999)
ERR_COM_SYS_1000: "Internal server error"
ERR_COM_SYS_1001: "Service unavailable"
ERR_COM_SYS_1002: "Database connection error"
ERR_COM_SYS_1003: "Cache service error"
ERR_COM_SYS_1004: "Configuration error"

// Validation Errors (2000-2999)
ERR_COM_VAL_2000: "Invalid request format"
ERR_COM_VAL_2001: "Required field missing"
ERR_COM_VAL_2002: "Invalid field format"
ERR_COM_VAL_2003: "Field value out of range"
ERR_COM_VAL_2004: "Duplicate field value"

// Authentication Errors (3000-3999)
ERR_COM_AUTH_3000: "Unauthorized access"
ERR_COM_AUTH_3001: "Token expired"
ERR_COM_AUTH_3002: "Invalid token"
ERR_COM_AUTH_3003: "Insufficient permissions"
ERR_COM_AUTH_3004: "Account locked"
ERR_COM_AUTH_3005: "Account suspended"
ERR_COM_AUTH_3006: "Too many authentication attempts"

// Not Found Errors (4000-4999)
ERR_COM_NOTF_4000: "Resource not found"
ERR_COM_NOTF_4001: "Endpoint not found"
ERR_COM_NOTF_4002: "User not found"
ERR_COM_NOTF_4003: "Workspace not found"

// Business Logic Errors (5000-5999)
ERR_COM_BUS_5000: "Operation not allowed"
ERR_COM_BUS_5001: "Quota exceeded"
ERR_COM_BUS_5002: "Feature not available"
ERR_COM_BUS_5003: "Invalid operation state"
ERR_COM_BUS_5004: "Business rule violation"

// Network/External Service Errors (6000-6999)
ERR_COM_NET_6000: "Network timeout"
ERR_COM_NET_6001: "Service unreachable"
ERR_COM_EXT_6002: "External API error"
ERR_COM_EXT_6003: "Rate limit exceeded"
ERR_COM_EXT_6004: "External service unavailable"
```

## Message Keys Definition

### Format: `MSG_{SERVICE}_{CATEGORY}_{ID}`

```typescript
// Success Messages
MSG_COM_SUCCESS_0001: "Operation completed successfully"
MSG_COM_SUCCESS_0002: "Resource created successfully"
MSG_COM_SUCCESS_0003: "Resource updated successfully"
MSG_COM_SUCCESS_0004: "Resource deleted successfully"

// Error Messages
MSG_COM_ERROR_0001: "An error occurred"
MSG_COM_ERROR_0002: "Invalid request"
MSG_COM_ERROR_0003: "Permission denied"
MSG_COM_ERROR_0004: "Resource not found"
```

## Service-Specific Codes

### Authentication Service (AUT)

```typescript
// Registration
ERR_AUT_VAL_1001: "Invalid email format"
ERR_AUT_VAL_1002: "Password too weak"
ERR_AUT_VAL_1004: "Email already registered"
ERR_AUT_VAL_1005: "Invalid Vietnamese phone number"

MSG_AUT_VAL_1001: "MSG_AUT_VAL_EMAIL_INVALID"
MSG_AUT_VAL_1002: "MSG_AUT_VAL_PASSWORD_WEAK"
MSG_AUT_VAL_1004: "MSG_AUT_VAL_EMAIL_EXISTS"
MSG_AUT_VAL_1005: "MSG_AUT_VAL_PHONE_INVALID"

// OTP Verification
ERR_AUT_AUTH_2001: "Invalid OTP code"
ERR_AUT_AUTH_2002: "OTP expired"
ERR_AUT_AUTH_2003: "OTP attempts exceeded"
ERR_AUT_AUTH_2004: "Email not verified"
ERR_AUT_AUTH_2005: "OTP resend cooldown active"

MSG_AUT_AUTH_2001: "MSG_AUT_AUTH_OTP_INVALID"
MSG_AUT_AUTH_2002: "MSG_AUT_AUTH_OTP_EXPIRED"
MSG_AUT_AUTH_2003: "MSG_AUT_AUTH_OTP_EXCEEDED"
MSG_AUT_AUTH_2004: "MSG_AUT_AUTH_EMAIL_NOT_VERIFIED"
MSG_AUT_AUTH_2005: "MSG_AUT_AUTH_OTP_COOLDOWN"

// Login
ERR_AUT_AUTH_3001: "Invalid credentials"
ERR_AUT_AUTH_3002: "Account not verified"
ERR_AUT_AUTH_3003: "Account locked due to failed attempts"
ERR_AUT_AUTH_3004: "Social authentication failed"
ERR_AUT_AUTH_3005: "SAML authentication failed"

MSG_AUT_AUTH_3001: "MSG_AUT_AUTH_INVALID_CREDENTIALS"
MSG_AUT_AUTH_3002: "MSG_AUT_AUTH_NOT_VERIFIED"
MSG_AUT_AUTH_3003: "MSG_AUT_AUTH_ACCOUNT_LOCKED"
MSG_AUT_AUTH_3004: "MSG_AUT_AUTH_SOCIAL_FAILED"
MSG_AUT_AUTH_3005: "MSG_AUT_AUTH_SAML_FAILED"
```

### User Management Service (USR)

```typescript
// Profile Management
ERR_USR_VAL_1001: "Invalid user data"
ERR_USR_VAL_1002: "Display name too long"
ERR_USR_VAL_1003: "Invalid profile image format"
ERR_USR_VAL_1004: "Bio exceeds character limit"

MSG_USR_VAL_1001: "MSG_USR_VAL_INVALID_DATA"
MSG_USR_VAL_1002: "MSG_USR_VAL_DISPLAY_NAME_TOO_LONG"
MSG_USR_VAL_1003: "MSG_USR_VAL_INVALID_IMAGE"
MSG_USR_VAL_1004: "MSG_USR_VAL_BIO_TOO_LONG"

// Avatar/Profile Picture
ERR_USR_BUS_2001: "Avatar size exceeds limit"
ERR_USR_BUS_2002: "Avatar upload failed"
ERR_USR_BUS_2003: "Profile incomplete"

MSG_USR_BUS_2001: "MSG_USR_BUS_AVATAR_TOO_LARGE"
MSG_USR_BUS_2002: "MSG_USR_BUS_AVATAR_UPLOAD_FAILED"
MSG_USR_BUS_2003: "MSG_USR_BUS_PROFILE_INCOMPLETE"
```

### Social Media Integration Service (SOC)

```typescript
// OAuth Flow
ERR_SOC_AUTH_1001: "OAuth token invalid"
ERR_SOC_AUTH_1002: "OAuth token expired"
ERR_SOC_AUTH_1003: "OAuth refresh failed"
ERR_SOC_AUTH_1004: "Platform authorization failed"
ERR_SOC_AUTH_1005: "Invalid state parameter"

MSG_SOC_AUTH_1001: "MSG_SOC_AUTH_TOKEN_INVALID"
MSG_SOC_AUTH_1002: "MSG_SOC_AUTH_TOKEN_EXPIRED"
MSG_SOC_AUTH_1003: "MSG_SOC_AUTH_REFRESH_FAILED"
MSG_SOC_AUTH_1004: "MSG_SOC_AUTH_PLATFORM_FAILED"
MSG_SOC_AUTH_1005: "MSG_SOC_AUTH_INVALID_STATE"

// Platform API
ERR_SOC_EXT_2001: "Facebook API error"
ERR_SOC_EXT_2002: "Instagram API error"
ERR_SOC_EXT_2003: "TikTok API error"
ERR_SOC_EXT_2004: "LinkedIn API error"
ERR_SOC_EXT_2005: "YouTube API error"
ERR_SOC_EXT_2006: "Twitter API error"
ERR_SOC_EXT_2007: "Zalo API error"

MSG_SOC_EXT_2001: "MSG_SOC_EXT_FACEBOOK_ERROR"
MSG_SOC_EXT_2002: "MSG_SOC_EXT_INSTAGRAM_ERROR"
MSG_SOC_EXT_2003: "MSG_SOC_EXT_TIKTOK_ERROR"
MSG_SOC_EXT_2004: "MSG_SOC_EXT_LINKEDIN_ERROR"
MSG_SOC_EXT_2005: "MSG_SOC_EXT_YOUTUBE_ERROR"
MSG_SOC_EXT_2006: "MSG_SOC_EXT_TWITTER_ERROR"
MSG_SOC_EXT_2007: "MSG_SOC_EXT_ZALO_ERROR"

// Rate Limits
ERR_SOC_BUS_3001: "Platform rate limit exceeded"
ERR_SOC_BUS_3002: "Daily post limit reached"
ERR_SOC_BUS_3003: "Connection limit exceeded"

MSG_SOC_BUS_3001: "MSG_SOC_BUS_RATE_LIMIT"
MSG_SOC_BUS_3002: "MSG_SOC_BUS_DAILY_LIMIT"
MSG_SOC_BUS_3003: "MSG_SOC_BUS_CONNECTION_LIMIT"
```

### Notification Service (NOT)

```typescript
// Email Service
ERR_NOT_EXT_1001: "SMTP server unavailable"
ERR_NOT_EXT_1002: "Email delivery failed"
ERR_NOT_EXT_1003: "Email bounced"
ERR_NOT_EXT_1004: "Email marked as spam"
ERR_NOT_EXT_1005: "Email provider rate limit"

MSG_NOT_EXT_1001: "MSG_NOT_EXT_SMTP_UNAVAILABLE"
MSG_NOT_EXT_1002: "MSG_NOT_EXT_DELIVERY_FAILED"
MSG_NOT_EXT_1003: "MSG_NOT_EXT_EMAIL_BOUNCED"
MSG_NOT_EXT_1004: "MSG_NOT_EXT_EMAIL_SPAM"
MSG_NOT_EXT_1005: "MSG_NOT_EXT_RATE_LIMIT"

// Push Notifications
ERR_NOT_BUS_2001: "Push notification disabled"
ERR_NOT_BUS_2002: "Device token invalid"
ERR_NOT_BUS_2003: "Notification send failed"

MSG_NOT_BUS_2001: "MSG_NOT_BUS_PUSH_DISABLED"
MSG_NOT_BUS_2002: "MSG_NOT_BUS_DEVICE_INVALID"
MSG_NOT_BUS_2003: "MSG_NOT_BUS_SEND_FAILED"

// Templates
ERR_NOT_VAL_3001: "Template not found"
ERR_NOT_VAL_3002: "Template variables missing"
ERR_NOT_VAL_3003: "Template rendering error"

MSG_NOT_VAL_3001: "MSG_NOT_VAL_TEMPLATE_NOT_FOUND"
MSG_NOT_VAL_3002: "MSG_NOT_VAL_VARIABLES_MISSING"
MSG_NOT_VAL_3003: "MSG_NOT_VAL_RENDER_ERROR"
```

### Workspace Service (WRK)

```typescript
// Workspace Management
ERR_WRK_VAL_1001: "Invalid workspace name"
ERR_WRK_VAL_1002: "Workspace name already exists"
ERR_WRK_VAL_1003: "Invalid brand colors"
ERR_WRK_VAL_1004: "Logo format not supported"
ERR_WRK_VAL_1005: "Workspace limit exceeded"

MSG_WRK_VAL_1001: "MSG_WRK_VAL_INVALID_NAME"
MSG_WRK_VAL_1002: "MSG_WRK_VAL_NAME_EXISTS"
MSG_WRK_VAL_1003: "MSG_WRK_VAL_INVALID_COLORS"
MSG_WRK_VAL_1004: "MSG_WRK_VAL_LOGO_FORMAT"
MSG_WRK_VAL_1005: "MSG_WRK_VAL_LIMIT_EXCEEDED"

// Member Management
ERR_WRK_PERM_2001: "Not workspace owner"
ERR_WRK_PERM_2002: "Cannot remove owner"
ERR_WRK_PERM_2003: "Insufficient workspace permissions"
ERR_WRK_PERM_2004: "Member already exists"

MSG_WRK_PERM_2001: "MSG_WRK_PERM_NOT_OWNER"
MSG_WRK_PERM_2002: "MSG_WRK_PERM_CANNOT_REMOVE_OWNER"
MSG_WRK_PERM_2003: "MSG_WRK_PERM_INSUFFICIENT"
MSG_WRK_PERM_2004: "MSG_WRK_PERM_MEMBER_EXISTS"
```

## Message Localization

### Vietnamese Message Mapping
```typescript
const errorMessages: Record<string, { en: string; vi: string }> = {
  // Generic
  "ERR_COM_SYS_1000": {
    en: "Internal server error",
    vi: "Lỗi hệ thống nội bộ"
  },
  "ERR_COM_VAL_2000": {
    en: "Invalid request format",
    vi: "Định dạng yêu cầu không hợp lệ"
  },
  "ERR_COM_AUTH_3000": {
    en: "Unauthorized access",
    vi: "Truy cập không được ủy quyền"
  },
  "ERR_COM_NOTF_4000": {
    en: "Resource not found",
    vi: "Không tìm thấy tài nguyên"
  },

  // Authentication
  "ERR_AUT_VAL_1001": {
    en: "Invalid email format",
    vi: "Định dạng email không hợp lệ"
  },
  "ERR_AUT_VAL_1002": {
    en: "Password must be at least 8 characters with 1 uppercase letter and 1 number",
    vi: "Mật khẩu phải có ít nhất 8 ký tự, 1 chữ hoa và 1 số"
  },
  "ERR_AUT_VAL_1004": {
    en: "Email already registered. Try logging in or use password reset",
    vi: "Email đã được đăng ký. Vui lòng đăng nhập hoặc sử dụng tính năng đặt lại mật khẩu"
  },
  "ERR_AUT_AUTH_2001": {
    en: "Invalid OTP code",
    vi: "Mã OTP không hợp lệ"
  },
  "ERR_AUT_AUTH_2002": {
    en: "OTP has expired. Please request a new one",
    vi: "Mã OTP đã hết hạn. Vui lòng yêu cầu mã mới"
  },
  "ERR_AUT_AUTH_2003": {
    en: "Too many OTP attempts. Please try again later",
    vi: "Quá nhiều lần thử OTP. Vui lòng thử lại sau"
  },

  // Social Media
  "ERR_SOC_AUTH_1004": {
    en: "Platform authorization failed",
    vi: "Xác thực nền tảng thất bại"
  },
  "ERR_SOC_BUS_3001": {
    en: "Platform rate limit exceeded. Please try again later",
    vi: "Vượt giới hạn tốc độ nền tảng. Vui lòng thử lại sau"
  },

  // Vietnamese Context
  "ERR_VN_TIME_9001": {
    en: "Service unavailable during Vietnamese holiday hours",
    vi: "Dịch vụ không khả dụng trong giờ nghỉ lễ của Việt Nam"
  },
  "ERR_VN_REGION_9002": {
    en: "Feature not available in your region",
    vi: "Tính năng không khả dụng trong khu vực của bạn"
  }
};

// Success messages
const successMessages: Record<string, { en: string; vi: string }> = {
  "MSG_COM_SUCCESS_0001": {
    en: "Operation completed successfully",
    vi: "Thao tác hoàn tất thành công"
  },
  "MSG_COM_SUCCESS_0002": {
    en: "Resource created successfully",
    vi: "Tạo tài nguyên thành công"
  },
  "MSG_AUT_SUCCESS_1001": {
    en: "Registration successful. Please check your email for verification",
    vi: "Đăng ký thành công. Vui lòng kiểm tra email để xác thực"
  },
  "MSG_AUT_SUCCESS_2001": {
    en: "Email verified successfully",
    vi: "Xác thực email thành công"
  },
  "MSG_SOC_SUCCESS_3001": {
    en: "Social account connected successfully",
    vi: "Kết nối tài khoản mạng xã hội thành công"
  }
};
```

## Implementation Guidelines

### 1. Error Handling Middleware

```typescript
// Node.js/Express Example
class ErrorHandler {
  static handleError(error: Error, req: Request, res: Response, next: NextFunction) {
    const errorCode = this.getErrorCode(error);
    const messageKey = this.getMessageKey(errorCode);

    const errorResponse: ErrorResponse = {
      success: false,
      error: {
        code: errorCode,
        message: error.message,
        messageKey: messageKey,
        details: error.details,
        field: error.field,
        timestamp: new Date().toISOString(),
        requestId: req.id
      },
      metadata: {
        timestamp: new Date().toISOString(),
        requestId: req.id,
        version: 'v1'
      }
    };

    // Set HTTP status based on error code
    const statusCode = this.getHttpStatusCode(errorCode);
    res.status(statusCode).json(errorResponse);
  }

  private static getErrorCode(error: Error): string {
    // Map error to error code
    if (error instanceof ValidationError) return `ERR_${error.service}_VAL_${error.id}`;
    if (error instanceof AuthenticationError) return `ERR_${error.service}_AUTH_${error.id}`;
    // ... other error types
    return `ERR_COM_SYS_1000`;
  }
}
```

### 2. Service Response Helper

```typescript
// Go Example
package response

import (
	"net/http"
	"time"
)

type SuccessResponse struct {
	Success bool        `json:"success"`
	Data    interface{} `json:"data"`
	Message string      `json:"message,omitempty"`
	Metadata struct {
		Timestamp      string      `json:"timestamp"`
		RequestID      string      `json:"requestId"`
		ProcessingTime int64       `json:"processingTime"`
		Version        string      `json:"version"`
		Pagination     interface{} `json:"pagination,omitempty"`
	} `json:"metadata"`
}

type ErrorResponse struct {
	Success bool `json:"success"`
	Error   struct {
		Code        string      `json:"code"`
		Message     string      `json:"message"`
		MessageKey  string      `json:"messageKey"`
		Details     interface{} `json:"details,omitempty"`
		Field       string      `json:"field,omitempty"`
		Timestamp   string      `json:"timestamp"`
		RequestID   string      `json:"requestId"`
	} `json:"error"`
	Metadata struct {
		Timestamp string `json:"timestamp"`
		RequestID string `json:"requestId"`
		Version   string `json:"version"`
	} `json:"metadata"`
}

func Success(w http.ResponseWriter, data interface{}, message string) {
	resp := SuccessResponse{
		Success: true,
		Data:    data,
		Message: message,
	}

	resp.Metadata.Timestamp = time.Now().UTC().Format(time.RFC3339)
	resp.Metadata.Version = "v1"
	// ... set other metadata

	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusOK)
	json.NewEncoder(w).Encode(resp)
}

func Error(w http.ResponseWriter, errCode string, errMessage string, details interface{}) {
	resp := ErrorResponse{
		Success: false,
	}

	resp.Error.Code = errCode
	resp.Error.Message = errMessage
	resp.Error.MessageKey = getMessageKey(errCode)
	resp.Error.Details = details
	resp.Error.Timestamp = time.Now().UTC().Format(time.RFC3339)

	// ... set request ID from context

	resp.Metadata.Timestamp = time.Now().UTC().Format(time.RFC3339)
	resp.Metadata.Version = "v1"

	statusCode := getHttpStatusCode(errCode)
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(statusCode)
	json.NewEncoder(w).Encode(resp)
}
```

### 3. Centralized Error Code Definitions

```typescript
// error-codes.ts
export const ERROR_CODES = {
  // Authentication
  AUT_EMAIL_INVALID: 'ERR_AUT_VAL_1001',
  AUT_PASSWORD_WEAK: 'ERR_AUT_VAL_1002',
  AUT_PASSWORD_MISMATCH: 'ERR_AUT_VAL_1003',
  AUT_EMAIL_EXISTS: 'ERR_AUT_VAL_1004',
  AUT_OTP_INVALID: 'ERR_AUT_AUTH_2001',
  AUT_OTP_EXPIRED: 'ERR_AUT_AUTH_2002',
  AUT_OTP_EXCEEDED: 'ERR_AUT_AUTH_2003',

  // Generic
  SYS_INTERNAL_ERROR: 'ERR_COM_SYS_1000',
  SYS_SERVICE_UNAVAILABLE: 'ERR_COM_SYS_1001',
  VAL_INVALID_FORMAT: 'ERR_COM_VAL_2000',
  AUTH_UNAUTHORIZED: 'ERR_COM_AUTH_3000',
  NOT_FOUND: 'ERR_COM_NOTF_4000',
} as const;

export type ErrorCode = typeof ERROR_CODES[keyof typeof ERROR_CODES];
```

### 4. Frontend Error Handling

```typescript
// api-client.ts
class ApiClient {
  async request<T>(config: RequestConfig): Promise<T> {
    try {
      const response = await fetch(config.url, {
        ...config.options,
        headers: {
          'Content-Type': 'application/json',
          'Accept-Language': getLanguage(), // 'en' or 'vi'
          ...config.options?.headers,
        },
      });

      const data = await response.json();

      if (!data.success) {
        throw new ApiError(data.error.code, data.error.message, data.error.messageKey);
      }

      return data.data;
    } catch (error) {
      if (error instanceof ApiError) {
        // Handle localized error
        const localizedMessage = getLocalizedMessage(error.messageKey);
        throw error;
      }

      // Handle network errors
      throw new ApiError('ERR_COM_NET_6000', 'Network error', 'MSG_COM_NET_ERROR');
    }
  }
}

// error-handler.ts
export function handleApiError(error: ApiError): void {
  const message = getLocalizedMessage(error.messageKey) || error.message;

  switch (error.code) {
    case 'ERR_AUT_VAL_1001':
      showToast(message, 'error');
      break;
    case 'ERR_AUT_AUTH_2001':
      showToast(message, 'error');
      break;
    // ... handle other errors
    default:
      showToast('An unexpected error occurred', 'error');
  }
}
```

## Best Practices

1. **Always include message keys** for localization support
2. **Use specific error codes** rather than generic ones when possible
3. **Include request ID** in all responses for debugging
4. **Log errors with context** before returning generic error to client
5. **Never expose sensitive information** in error messages
6. **Use HTTP status codes** appropriately (400 for client errors, 500 for server errors)
7. **Provide Vietnamese context** when relevant to Vietnamese market
8. **Rate limit error responses** to prevent enumeration attacks
9. **Cache error messages** client-side to improve performance
10. **Document all error codes** in API documentation

## Localization Management

All localization files are centrally managed in the `atp-infa/locales/` directory:

### File Structure
```
atp-infa/locales/
├── en.json      # English messages
├── vi.json      # Vietnamese translations
└── README.md     # Usage documentation
```

### Loading Localizations

```typescript
// Node.js/TypeScript
import enMessages from '../../../atp-infa/locales/en.json';
import viMessages from '../../../atp-infa/locales/vi.json';

const locales = {
  en: enMessages,
  vi: viMessages
};

// Get localized message
const message = locales[language].error_messages[errorCode];
```

```go
// Go
import "encoding/json"
import "io/ioutil"
import "path/filepath"

type Localization map[string]interface{}

func LoadLocalization(language string) (Localization, error) {
  data, err := ioutil.ReadFile(filepath.Join("atp-infa/locales", language+".json"))
  if err != nil {
    return nil, err
  }

  var loc Localization
  err = json.Unmarshal(data, &loc)
  return loc, err
}
```

```dart
// Flutter/Dart
import 'dart:convert';
import 'package:flutter/services.dart';

Future<Map<String, dynamic>> loadLocalization(String language) async {
  final String jsonContent = await rootBundle.loadString('atp-infa/locales/$language.json');
  return json.decode(jsonContent);
}
```

### Message Categories
- **success_messages**: Success response messages
- **error_messages**: Error response messages
- **ui_messages**: UI text organized by feature area
  - common: Shared UI elements
  - auth: Authentication flows
  - navigation: Menu items
  - workspace: Workspace management
  - social: Social media integration
  - content: Content management
  - notifications: Notification system