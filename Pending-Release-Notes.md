## Upgrade Journey

Chef lets you choose your **upgrade journey** based on your current version of Chef Automate. You can do all the version upgrades manually.

| Your Current Version | Upgrade To |
| -------------------- | ---------- |
| Any version before 20220329091442| 20220329091442|
| 20220329091442| 3.0.49|
|3.0.49 | 4.x|


Click [here](/automate/major_upgrade/) to know more.

## New Features
- Automate can now ingest and process Inspec Scan reports of size larger than 4MB ([#7074](https://github.com/chef/automate/pull/7074)).  
Please refer: https://docs.chef.io/automate/large_compliance_report/

## Improvements
- Automate HA documentation improvements

## Compliance Profile Updates
- Compliance profiles are updated to version 1.0.0/20220609120848, which includes the fixes for:
> CIS RHEL 8 v2.0.0

## Bug Fixes
- To reduce the scope for SSH from bastion node of Automate HA ([#7186](https://github.com/chef/automate/pull/7188))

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
- Chef Habitat version: 1.6.181/20201030172917  
- Chef Habitat Builder version: 9978/20211221122808  
- Chef Infra Server version: 14.15.10/20220510065931  
- Chef InSpec version: 4.56.22/20220517052126  

## Service Versions

This release uses:
- Postgres: 13.5  
- OpenSearch: 1.2.4  
- Nginx: 1.21.3  
- Haproxy: 2.2.2  

View the [package manifest](https://packages.chef.io/manifests/current/automate/latest_semver.json) for the latest release.

 