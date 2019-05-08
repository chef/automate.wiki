## Upgrade Impact

ICYMI: If you are upgrading from a version prior to 20190410001346, please read our [Important Compliance Outage Announcement](https://discourse.chef.io/t/important-compliance-outage-information-on-automate-2-april-15th-upgrade/14909).

## New Features
-

## Improvements
-

## Bug Fixes
- Resolved the bug where running the CIS AWS profile as a scan job in Automate with only an AWS access key id and secret (no session token) resulted in an error of `The security token included in the request is invalid`
- Fixed an issue where quickly running sequential backups could result in the backup process hanging.

## Backward Incompatibilities
-
