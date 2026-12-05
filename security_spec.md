# Security Specification for KobulCrew

## Data Invariants
1. A contractor profile MUST be linked to a valid Firebase Auth UID.
2. A contractor can only modify their own profile.
3. Only verified applications can result in a contractor profile creation (though rules check the fields, business logic handles the mapping).
4. Timestamp fields (`createdAt`, `updatedAt`) must be set by the server.

## The "Dirty Dozen" Payloads

1. **Identity Spoofing**: Attempt to create an application with a different email than the authenticated user (if auth is required for application).
2. **State Shortcutting**: Attempt to create an application with `status: "verified"`.
3. **Resource Poisoning**: Attempt to inject a 1MB string into the `fullName` field of an application.
4. **Privilege Escalation**: A contractor attempting to update `isVerified: true` on their own profile if it was false.
5. **Unauthorized Access**: User A attempting to update User B's contractor profile.
6. **Orphaned Write**: Attempting to create a contractor profile for a non-existent region ID.
7. **System Field Injection**: Attempting to set `rating` or `reviewsCount` during profile update (these should be system-calculated or only updated by admins).
8. **Malicious Application**: Application with invalid characters in the `id`.
9. **Spam Applications**: Attempting to create applications without being signed in (if we enforce auth).
10. **Admin Bypass**: Non-admin attempting to list all applications.
11. **PII Leak**: Non-admin attempting to read an application by ID.
12. **Metadata Poisoning**: Attempting to set a future date for `createdAt`.

## Test Runner (Draft)
A `firestore.rules.test.ts` will be implemented to verify these denials.
