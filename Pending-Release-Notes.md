## New Features
-

## Improvements
- Added more logging to the inspec runner code to aid in troubleshooting problems with "Operation not permitted" errors on compliance profile install (https://github.com/chef/automate/pull/3909).

## Bug Fixes
- You can now successfully copy the JSON for an IAM role in the UI. (https://github.com/chef/automate/pull/3919)
- Non-local users were inadvertently seeing an error upon login saying "Could not get logged in user". This error did **not** cause any failures or omissions, the only error was that that error displayed itself!  (https://github.com/chef/automate/pull/3944)
- Resolved an issue where the compliance reporting nodes were not correctly filtering by status when using the "deep filtering" feature. (https://github.com/chef/automate/pull/3915)

## Backward Incompatibilities
-

