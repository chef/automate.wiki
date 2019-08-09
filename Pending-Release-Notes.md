## Improvements

- Teamwork: Look for an improved experience when managing local teams and their users.

## Bug Fixes

- Bugs Done-y: Periodic "Apply Rules" backend calls would return 403 errors for most users on IAM v1, but this no longer happens.
- Don't Be Buggin': When migrating compliance data in ElasticSearch, incomplete reports are now skipped, which prevents service failures.