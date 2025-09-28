# Complete MERN Authentication

A MERN-based authentication system with OTP verification (email or phone), JWT auth via httpOnly cookies, password reset flow, and periodic cleanup of unverified accounts.

## API Documentation

Base URL: `/api/v1/user`

- **POST `/register`**
  - Purpose: Create unverified user and send OTP via email or phone.
  - Body: `{ name, email, phone:"+91XXXXXXXXXX", password, verificationMethod: "email" | "phone" }`
  - Responses:
    - 200: `{ success, message }` (OTP sent via email or phone call)
    - 400: validation errors (missing fields, invalid phone, duplicate verified email/phone, >3 unverified attempts)

- **POST `/otp-verification`**
  - Purpose: Verify OTP and issue auth cookie.
  - Body: `{ email, phone:"+91XXXXXXXXXX", otp }`
  - Responses:
    - 200: `{ success, user, message, token }` and sets `token` as httpOnly cookie
    - 400/404/500: error messages (invalid/expired OTP, user not found)

- **POST `/otp-resend`**
  - Purpose: Resend a new OTP via chosen channel.
  - Body: `{ email?, phone?, verificationMethod: "email" | "phone" }`
  - Responses:
    - 200: `{ success, message }`
    - 400/404/500: error messages

- **POST `/login`**
  - Purpose: Authenticate and issue auth cookie.
  - Body: `{ email, password }`
  - Responses:
    - 200: `{ success, user, message, token }` with httpOnly cookie
    - 400: invalid email/password

- **GET `/logout`** (auth required)
  - Purpose: Clear auth cookie.
  - Responses:
    - 200: `{ success, message }`

- **GET `/me`** (auth required)
  - Purpose: Get current authenticated user.
  - Responses:
    - 200: `{ success, user }`

- **POST `/password/forgot`**
  - Purpose: Send password reset email link.
  - Body: `{ email }`
  - Responses:
    - 200: `{ success, message }`
    - 404: user not found

- **PUT `/password/reset/:token`**
  - Purpose: Reset password using emailed token.
  - Body: `{ password, confirmPassword }`
  - Responses:
    - 200: `{ success, user, message, token }` with new auth cookie
    - 400: invalid/expired token or mismatched passwords

Notes:
- Auth cookie name: `token` (httpOnly).
- CORS: Origin restricted to `process.env.FRONTEND_URL`.
- OTP via email or Twilio voice call (requires Twilio env vars).

## Database Schema

Model: `User` (`server/models/userModel.js`)

- **name**: String
- **email**: String
- **password**: String (bcrypt-hashed on save, `select: false`, 8–32 chars)
- **phone**: String (expects `+91XXXXXXXXXX`; validated in controllers)
- **accountVerified**: Boolean (default false)
- **verificationCode**: Number (5 digits)
- **verificationCodeExpire**: Date (+10 minutes)
- **resetPasswordToken**: String (SHA-256 of random token)
- **resetPasswordExpire**: Date (+15 minutes)
- **createdAt**: Date (default `Date.now`)

Instance methods:
- `comparePassword(enteredPassword)` → bcrypt compare
- `generateVerificationCode()` → sets code and expiry, returns code
- `generateToken()` → JWT with `{ id }`, expiry `JWT_EXPIRE`
- `generateResetPasswordToken()` → sets hash + expiry, returns raw token

## Architecture Overview

- **Express app** (`server/app.js`) wires middleware, routes, DB connection, and a cron cleanup task.
- **Routes** in `server/routes/userRouter.js` map to controllers in `server/controllers/userController.js`.
- **Mongoose** model `User` encapsulates auth helpers and schema.
- **JWT** issued and stored in httpOnly cookie via `server/utils/sendToken.js`.
- **Error handling** centralized with `server/middlewares/error.js` and async wrapper `server/middlewares/catchAsyncError.js`.
- **Background job** `server/automation/removeUnverifiedAccounts.js` deletes stale unverified accounts every 30 minutes.
- **Email/Twilio** utilities for OTP and reset emails: `server/utils/sendEmail.js` and Twilio via `twilio` package.

```mermaid
flowchart LR
  Client <--> |CORS| Express["Express App (/api/v1/user)"]
  Express --> |Routes| Controllers
  Controllers --> |CRUD/Auth| MongoDB[(MongoDB via Mongoose)]
  Controllers --> |JWT| Cookie[httpOnly Cookie]
  Controllers --> |Emails| SMTP[(SMTP)]
  Controllers --> |OTP Calls| Twilio[(Twilio)]
  Express --> |Errors| ErrorMW[errorMiddleware]
  Cron[Node-Cron] --> |Cleanup| MongoDB
```

## Authentication & Security

- **JWT** signed with `JWT_SECRET_KEY`, expiry `JWT_EXPIRE`. Sent as httpOnly cookie.
- **Password hashing** with `bcrypt` in `pre('save')` hook.
- **CORS** restricted to `FRONTEND_URL`.
- **OTP verification**: 5-digit code valid for 10 minutes; verified in `verifyOTP()`.
- **Password reset**: Time-limited token (hashed in DB) via email.
- **Login** checks only verified accounts and returns generic errors to avoid enumeration.
- **Unverified cleanup** reduces attack surface and data clutter.

Hardening recommendations:
- Set cookie flags in `sendToken()` to `{ httpOnly: true, secure: true, sameSite: "lax" }` (enable `secure` in production over HTTPS).
- Add rate limiting and IP/device throttling on register/verify/login/resend.
- Add `helmet`, `hpp`, and input validation (Joi/Zod) for all routes.
- Consider CSRF protection for cookie-based auth on state-changing routes.
- Validate Twilio/SMTP env vars at startup and fail fast if missing.

## Error Handling Strategy

- **Centralized middleware** standardizes status and message.
- Mapped errors: Mongoose `CastError`, JWT errors, Mongo duplicate key (11000).
- **Async wrapper** `catchAsyncError()` reduces boilerplate and ensures rejections propagate to the handler.
- Error response format: `{ success: false, message }`.

## Environment Variables

From server configuration and utilities:

- `FRONTEND_URL`
- `JWT_SECRET_KEY`
- `JWT_EXPIRE` (e.g., `7d`)
- `COOKIE_EXPIRE` (days, e.g., `7`)
- SMTP: `SMTP_HOST`, `SMTP_SERVICE`, `SMTP_PORT`, `SMTP_MAIL`, `SMTP_PASSWORD`
- Twilio: `TWILIO_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_PHONE_NUMBER`
- Database: typically `MONGODB_URI` (see `server/database/dbConnection.js`)

## Setup & Run

1. **Install dependencies**
   - Server
     ```bash
     cd server
     npm install
     ```
   - Client
     ```bash
     cd client
     npm install
     ```

2. **Configure environment**
   - Create `server/config.env` (see variables above). Ensure `FRONTEND_URL` matches the client origin.

3. **Run development**
   - Server (from `server/`):
     ```bash
     npm run dev
     ```
   - Client (from `client/`):
     ```bash
     npm run dev
     ```

## Scaling & Improvement Suggestions

- **Database & indexing**
  - Add unique indexes on `email` and `phone`. If allowing multiple unverified records, use partial unique index for `{ accountVerified: true }`.
  - Add schema-level validation for `email` format and E.164 phone numbers.
  - Track OTP attempts and apply lockouts per user/IP.

- **Auth/session**
  - Consider access + refresh token rotation and short-lived access tokens.
  - Use managed OTP services (e.g., Twilio Verify) for rate-limited OTPs.

- **Performance & reliability**
  - Offload email/OTP sending to a job queue (BullMQ/Redis, SQS) to reduce API latency.
  - Add structured logging (Winston/Pino) and tracing; include request IDs.
  - Implement health checks and graceful shutdown.

- **API robustness**
  - Centralized request validation (Joi/Zod/Celebrate).
  - Define an OpenAPI spec and consider response envelope consistency.

- **Security**
  - Add `helmet`, `express-rate-limit`, `hpp`, and strict CORS config (methods/headers).
  - Secrets management and startup validation of required envs.

- **Operations**
  - Containerize, add CI/CD, separate staging/prod envs.
  - Horizontal scaling behind a load balancer (stateless JWT makes it straightforward).
