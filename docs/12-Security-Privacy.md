# ADHD Execution Assistant --- Security & Privacy

## 1. Privacy Position

The product may contain personal schedules, routines, notes, and
behavioral history. Treat this information as private by default.

## 2. Data Minimization

Only collect data necessary for product functionality, security, and
explicitly approved analytics.

Avoid collecting sensitive information merely because it could be useful
later.

## 3. Authentication

Requirements:

-   strong password hashing,
-   secure session/token handling,
-   secure logout,
-   account recovery,
-   brute-force protection,
-   no password logging.

## 4. Authorization

Every user-owned resource must enforce ownership server-side.

Never rely on frontend visibility as authorization.

## 5. Input Security

Protect against:

-   SQL injection,
-   XSS,
-   injection into logs,
-   malformed JSON,
-   oversized requests,
-   unsafe file uploads if introduced later.

## 6. Secrets

Never commit:

-   passwords,
-   API keys,
-   session secrets,
-   database credentials,
-   production tokens.

Use environment configuration and secret management.

## 7. Data Lifecycle

Document:

-   retention,
-   export,
-   account deletion,
-   backup deletion,
-   recovery behavior.

## 8. Logging

Logs must not contain:

-   passwords,
-   authentication tokens,
-   unnecessary personal notes,
-   private task descriptions unless explicitly justified.

Use request IDs to correlate errors.

## 9. Analytics Privacy

Analytics should use the minimum event data needed to answer a product
question.

Avoid behavioral surveillance.

## 10. Medical Boundary

The application must not:

-   diagnose ADHD,
-   infer a diagnosis from user behavior,
-   recommend medication,
-   present productivity metrics as clinical measurements,
-   claim treatment efficacy without appropriate evidence.

## 11. User Transparency

Users should understand:

-   what data is stored,
-   why it is stored,
-   how reminders work,
-   how data can be deleted/exported.

## 12. Security Testing

Minimum:

-   authentication tests,
-   authorization tests,
-   input validation tests,
-   dependency audit,
-   secret scanning,
-   common OWASP risk review.
