## New Features
-

## Improvements
-

## Bug Fixes
- Fixed a bug that caused selecting the last day of the year on the date filter on the compliance reports page to show all data for the entire year

## Backward Incompatibilities
-

## Beta Features
### Applications
- We added applications related [API docs](https://automate.chef.io/docs/api/)

### Identity and Access Management v2
- A project now needs to have zero ingest rules and be up-to-date in order to be deleted
- Fixed a bug that caused errors to be displayed poorly when adding users to teams and when adding members to policies
- Improvements to the accuracy of project update progress percentage
- Underscores are no longer changed to hyphens when creating teams, tokens, and projects using the UI
- IAM related error messages now use "members" instead of "subjects" to align with IAM v2