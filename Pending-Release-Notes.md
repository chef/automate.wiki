## New Features
-

## Improvements
- The Clear Selection button in the project filter now only clears the selection instead of clearing and applying

## Bug Fixes
- After removing a user from a team, we now show the correct list of users who are still left on the team
- No more infinite loading after navigating away from compliance profiles before the page finishes loading
- We fixed a bug in the IAM v2 upgrade that prevented custom v1 policies with a single-term resource (like `cfgmgmt`) from being migrated to IAM v2.
- [3301](https://github.com/chef/automate/issues/3301) We fixed a bug where the Automate-deployed Infra Server's `/universe` and `/version` endpoints were handled incorrectly.

## Backward Incompatibilities
-

