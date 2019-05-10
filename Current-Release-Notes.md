## Upgrade Impact

ICYMI: If you are upgrading from a version prior to 20190410001346, please read our [Important Compliance Outage Announcement](https://discourse.chef.io/t/important-compliance-outage-information-on-automate-2-april-15th-upgrade/14909).

## Bug Fixes

- Token of our Appreciation: We resolved an error involving running the CIS AWS profile as a scan job in Automate. If ran with no session token, and using only an AWS access key id and secret, an error would result with the message: `The security token included in the request is invalid`.
- Won't Leave You Hanging: Quickly running sequential backups no longer results in the backup process freezing.
