## Upgrade Impact

ICYMI: If you are upgrading from a version prior to 20190410001346, please read our [Important Compliance Outage Announcement](https://discourse.chef.io/t/important-compliance-outage-information-on-automate-2-april-15th-upgrade/14909).

## New Features
-

## Improvements
- Filled in the profiles information on the api response for compliance/reporting/nodes/search, so that an array of each profile's basic metadata (name, version, sha, status) will now be included as part of each node entry.

## Bug Fixes
- Resolved issue where duplicate node names with uppercase characters caused the export client runs functionality to go into an infinite loop.

## Backward Incompatibilities
-
