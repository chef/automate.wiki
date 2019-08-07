## New Features
-

## Improvements
- Various interface fixes for managing local teams and their members.

## Bug Fixes
- Input validation for IAM v2 policies now forbids policies without statements (which are invalid).
- Periodic "Apply Rules" backend calls now only happen when using IAM v2.1 (beta) *and* having the permissions required. Gone is the constant stream of 403 responses for all users.

## Backward Incompatibilities
-
