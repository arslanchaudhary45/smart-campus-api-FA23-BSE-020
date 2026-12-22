# Fixes

## 1. App did not start (syntax error)
- File: `src/models/ServiceRequest.js`
- Why: A comma was missing after the `priority` field, so Node could not parse the file.
- Fix: Added the missing comma.

## 2. Every student passed the admin check
- File: `src/middleware/auth.js`
- Why: `requireAdmin` used `=` (assignment) instead of `===` (comparison), so the condition was always true.
- Fix: Changed `req.user.role = 'admin'` to `req.user.role === 'admin'`.

## 3. Status workflow allowed skipping steps
- File: `src/utils/workflow.js`
- Why: `canTransition` returned `next > current`, which allows jumping over steps, e.g. Submitted to Resolved.
- Fix: Changed it to `next === current + 1` so a request moves one step at a time.

## 4. Students could view other students' requests
- File: `src/routes/requests.js`
- Why: `GET /api/requests/:id` had no ownership check, unlike the edit and delete routes.
- Fix: Added the same `isOwnerOrAdmin` check, returning 403 for other students.

## 5. Unresolved statistics counted Closed requests
- File: `src/routes/requests.js`
- Why: The stats query matched `status != 'Resolved'`, which also includes Closed requests.
- Fix: Matched only the open statuses: Submitted, Assigned and In Progress.

## 6. Password hash was returned in auth responses
- File: `src/models/User.js`
- Why: The user object was sent as-is, so register, login and `/me` responses included the hashed password.
- Fix: Added a `toJSON` transform on the user schema that deletes the password before sending.

## 7. Error responses leaked the stack trace
- File: `src/middleware/errorHandler.js`
- Why: The error handler included `err.stack` in every error response, exposing internal file paths and code.
- Fix: Removed the stack from the response; only the message is sent now.

## 8. Warning: duplicate index on email
- File: `src/models/User.js`
- Why: Email already had `unique: true` in the schema, and a second identical index was defined below it, so Mongoose warned about a duplicate index.
- Fix: Removed the extra `userSchema.index(...)` line.