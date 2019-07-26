## Upgrade Impact

ICYMI: If you are upgrading from a version prior to 20190410001346, please read our [Important Compliance Outage Announcement](https://discourse.chef.io/t/important-compliance-outage-information-on-automate-2-april-15th-upgrade/14909).

## New Features
-

## Improvements
- Compliance search bar has been updated to have the same look as client runs search bar.
- Performance improvements for multi-es node setups ingesting high load of Chef Infra reports (parallelization of bulk publisher for high loads: https://github.com/chef/automate/pull/927)
- Numerous improvements have been made to the CIS RHEL 7 v2.2.0 and CIS Ubuntu 18.04 v1.0.0 compliance profiles. Changes include code readability improvements and updates to the control logic to ensure that controls pass and fail correctly for certain edge cases.

## Bug Fixes
- Resolved issue where items further down in the alphabet did not show up as suggested values when suggested values exceeded 100 items (https://github.com/chef/automate/issues/690)

## Backward Incompatibilities
-
