## Upgrade Journey

Chef lets you choose your **upgrade journey** based on your current version of Chef Automate. You can do all the version upgrades manually.

| Your Current Version | Upgrade To |
| -------------------- | ---------- |
| Any version before 20220329091442| 20220329091442|
| 20220329091442| 3.0.x|
| 3.0.49| 4.x|

Click [here](/automate/major_upgrade/) to know more.

## New Features
-

## Improvements
- Updated contextual CLI messages for a seamless upgrade journey
- Copying Elasticsearch configuration to equivalent OpenSearch configuration
- Better disk space detection and improved shard allocation
- Auto-deletion of old indexes which are no longer required
- Added habitat package to ensure that knife-ec-backup can be performed on air-gapped bundle and is available in the manifest file
- Added Automate HA documentation for Data Recovery setup 
- Documented steps to add/remove/replace nodes in existing Automate HA cluster  
- Automation of backup configuration during on-prem deployment



## Compliance Profile Updates
-

## Bug Fixes
- Auto-correction of old AWS S3 URL pattern for S3 backup
- Fixed bug related to mismatch of controls in compliance report
- Fixed bug related to limitation of data collector to process blank or duplicate values
- Fixed a bug to handle empty key in compliance report
- Fixed a bug to reduce failure possibility of data-collector API by ensuring that token is added to member policy
- Fixed a bug to improve search capability on client run reports
- We now support node name search with “.” in Infrastructure tab 
- Fixed a bug related to using AWS S3 bucket access and secret key while deploying HA on AWS infrastructure 

## Maintenance
-

## Backward Incompatibilities
-

## Security

### Security Improvements
(examples: new security configurations)
-
### Security Updates
(examples: dependency updates, CVE fixes)
-

## Chef Packaged Product Versions

This release uses:
- Chef Habitat version:
- Chef Habitat Builder version:
- Chef Infra Server version:
- Chef InSpec version:

## Service Versions

This release uses:
- Postgres:
- OpenSearch:
- Nginx:
- Haproxy:

## Supported External Chef Products

This release supports the following external chef products:
- Chef Infra Server version: 14.0.58+
- Chef Inspec version: 4.3.2+
- Chef Infra Client: 17.0.242+
- Chef Habitat: 0.81+

View the [package manifest](https://packages.chef.io/manifests/current/automate/latest_semver.json) for the latest release.

