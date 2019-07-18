## Upgrade Impact

ICYMI: If you are upgrading from a version prior to 20190410001346, please read our [Important Compliance Outage Announcement](https://discourse.chef.io/t/important-compliance-outage-information-on-automate-2-april-15th-upgrade/14909).

## New Features
-

## Improvements
- You can now configure the number of run msgs transformers used during ingestion of Chef Infra messages. 
- Readability improvements have been made to the CIS RHEL and Ubuntu compliance profiles.
- A number of fixes and improvements have been made to the CIS Ubuntu 16.04 v1.0.0 compliance profile.
- `chef-automate airgap bundle create` now retries failed downloads of Habitat artifacts.
- CBC-mode ciphers have been removed from our default cipher suite configuration.
- `chef-automate backup restore` will attempt to restore the latest backup if no backup ID is given.

## Bug Fixes
- Fixed an incorrect variable name in control SV-86877r3 of the STIG RHEL7 v002.003 compliance profile.
- Fixed a bug that would cause `chef-automate stop` to hang.
- Fixed a bug related to HTTP_PROXY support in data-feed-service that would prevent Automate from starting in some configurations.

## Backward Incompatibilities
-
