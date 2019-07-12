## Upgrade Impact

ICYMI: If you are upgrading from a version prior to 20190410001346, please read our [Important Compliance Outage Announcement](https://discourse.chef.io/t/important-compliance-outage-information-on-automate-2-april-15th-upgrade/14909).

## New Features
- Compliance Updates, Part One: Compliance profiles for STIG Red Hat Enterprise Linux 7 v2.2 (Cat 1, 2, and 3) are now available.
- Compliance Updates, Part Two: Compliance profiles for STIG Red Hat Enterprise Linux 7 v002.003 (Cat 1, 2, and 3) are now available.
- Compliance Updates, Part Three: Compliance profiles for STIG Red Hat Enterprise Linux 6 v001.023 (Cat 1, 2, and 3) are now available.
- Compliance Updates, Part Four: Compliance profiles for STIG Microsoft Windows Server 2012/2012 R2 MS v002.015 are now available.
- Compliance Updates, Part Five: Compliance profiles for STIG Microsoft Windows Server 2016 v001.009 are now available.

## Improvements
- Filled in the profiles information on the api response for compliance/reporting/nodes/search, so that an array of each profile's basic metadata (name, version, sha, status) will now be included as part of each node entry.
- Allow the maximum number of bundled CCR and Chef server action messages during ingestion to be adjusted with the Automate config

## Bug Fixes
- Resolved issue where duplicate node names with uppercase characters caused the export client runs functionality to go into an infinite loop.

## Backward Incompatibilities
-