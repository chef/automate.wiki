
## Upgrade Journey

Chef lets you choose your **upgrade journey** based on your current version of Chef Automate. You can do all the version upgrades manually.

| Your Current Version | Upgrade To |
| -------------------- | ---------- |
| Any version before 20220329091442| 20220329091442|
| 20220329091442| 3.0.x|
| 3.0.49| 4.x|

See the [Chef Automate 4.x upgrade documentation](https://docs.chef.io/automate/major_upgrade_4.x/) for more information. 

## New Features
- Ability to set configuration from Bastion host of Automate HA ([#7670](https://github.com/chef/automate/pull/7670)) 
- Ability to add nodes in AWS deployed Automate HA cluster ([#7683](https://github.com/chef/automate/pull/7683))  
- Added document to upgrade AMI for AWS deployment of Automate HA ([#7680](https://github.com/chef/automate/pull/7680))  
- Added document to upgrade in-place of A2HA to Automate HA ([#7685](https://github.com/chef/automate/pull/7685), [#7701](https://github.com/chef/automate/pull/7701))  

## Improvements
- Rotate certificate command can fetch certificates with read-only access for root users ([#7678](https://github.com/chef/automate/pull/7678))  
- Improved documentation for Automate HA ([#7661](https://github.com/chef/automate/pull/7661))  
- Improved CLI documentation to segregate Automate HA and Standalone commands ([#7669](https://github.com/chef/automate/pull/7669))  
- Improved Automate configuration for S3 bucket in Automate HA ([#7681](https://github.com/chef/automate/pull/7681))  
- Improved API documentation by adding different Status codes returned by the APIs ([#7693](https://github.com/chef/automate/pull/7693))   
- Improved Service Now Integration and Incident App documentation to add compatible Service Now versions ([#7694](https://github.com/chef/automate/pull/7694))  
- Improved documentation to create VPC for AWS deployment of Automate HA ([#7699](https://github.com/chef/automate/pull/7699))  

## Compliance Profile Updates
Compliance profiles are updated to version 1.0.0/20230207130355, which includes the new and improved profiles for:
- CIS Oracle Linux 8 v2.0.0  

## Bug Fixes
- Fixes to handling symbolic links while running the `automate cleanup` command in Automate HA ([#7679](https://github.com/chef/automate/pull/7679))
- Fixes to restore Automate HA cluster even when a front-end node is unhealthy ([#7688](https://github.com/chef/automate/pull/7688))
- Fixed to optimize compliance report ingestion into OpenSearch ([#7704](https://github.com/chef/automate/pull/7704))  

## Maintenance
-

## Backward Incompatibilities
-

## Security

### Security Improvements
(examples: new security configurations)
- Changes are made to fix CWE-409 vulnerability ([#7676](https://github.com/chef/automate/pull/7676))  

### Security Updates
(examples: dependency updates, CVE fixes)
- Updated OpenSearch to version 1.3.7 which fixes the following vulnerabilities:
> CVE-2022-42889 

## Chef Packaged Product Versions

This release uses:
- Chef Habitat version: 1.6.521/20220603154827
- Chef Habitat Builder version: 10078/20220929100217
- Chef Infra Server version: 15.4.0/20230105061154
- Chef InSpec version: 4.56.22/20220517052126

## Service Versions

This release uses:
- Postgres: 13.5
- OpenSearch: 1.3.7
- Nginx: 1.21.3
- Haproxy: 2.2.18
- Dex: 2.27.0

## Supported External Chef Products

This release supports the following external chef products:
- Chef Infra Server version: 14.0.58+
- Chef Inspec version: 4.3.2+
- Chef Infra Client: 17.0.242+
- Chef Habitat: 0.81+

## Supported Framework Versions 

This release is built on the following framework versions:

- GoLang: 1.15  
- OpenJDK: 11.0.17+8  
- Angular: 11.2.6  

View the [package manifest](https://packages.chef.io/manifests/current/automate/latest_semver.json) for the latest release.

