## New Features
-

## Improvements
- Notifications service updated to correctly report the count of test results when results have been truncated for size.
- Allow configuring non-persistent browser session (https://github.com/chef/automate/pull/3725)

## Bug Fixes
- Various accessibility fixes across the entire UI.
- Fixed GCP cloud account scans in Automate (were previously failing with error "project_id must be included").
- Fixed some filtering issues on the Applications page (https://github.com/chef/automate/pull/3877).
- Fixed bug where adding a tag with a double quote inside would result in a failure to read the scan job nodes (https://github.com/chef/automate/pull/3890).
- Fixed intermittent failure to accurately show associated projects of teams or tokens in the UI (https://github.com/chef/automate/pull/3910).

## Backward Incompatibilities
-

