## Upgrade Impact

If you are upgrading from a version prior to 20190410001346, please read our [Important Compliance Outage Announcement](https://discourse.chef.io/t/important-compliance-outage-information-on-automate-2-april-15th-upgrade/14909).

## New Features
-

## Improvements
- Scan results nodes list (viewable from the compliance reporting profiles list) is now in end_time descending order and includes when it was scanned in the scan results view.
- Introduced case-insensitive searching when using the Asset Store search functionality.
- Names are now one of the available tags for filtering Azure-VM nodes when creating a scan job.
- You can now override any default config value for the Microsoft AD integration instead of being forced to switch over to the generic LDAP adapter if you need to override an MSAD default.
- The compliance profiles for STIG RHEL 7 V2R1 have two additional controls (SV-86587r4 and SV-95719r1) implemented. These controls previously resulted in a "skipped" result.

## Bug Fixes
- Resolved 400 issue when sorting by control failures in the compliance reporting nodes list view.
- Resolved a status inconsistency observed on the overview page for skipped nodes.
- Resolved an issue where the applications-service would fail to start when a feature flag was not enabled on the upstream events-service.

## Backward Incompatibilities
-
