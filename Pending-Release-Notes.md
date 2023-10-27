
## Upgrade Journey

Chef lets you choose your **upgrade journey** based on your current version of Chef Automate. You can do all the version upgrades manually.

| Your Current Version | Upgrade To |
| -------------------- | ---------- |
| Any version before 20220329091442| 20220329091442|
| 20220329091442| 3.0.x|
| 3.0.49| 4.x|

See the [Chef Automate 4.x upgrade documentation](https://docs.chef.io/automate/major_upgrade_4.x/) for more information. 

## New Features
-

## Improvements
- Config generator command now allows to provide Minio URL path for Automate HA ([#8241](https://github.com/chef/automate/pull/8241))
- Automate version command will now print the CLI version in bastion host too of Automate HA ([#8242](https://github.com/chef/automate/pull/8242))
- `chef-automate status` and `chef-automate service-version` commands have the flag to accept habitat license. ([#8267](https://github.com/chef/automate/pull/8267))

## Compliance Profile Updates
- Compliance profiles are updated to version 1.0.0/20231018131051, which includes the new and improved profiles for:
> STIG Windows Server 2022 v1.2.0  
> CIS Windows Server 2022 v2.0.0(Audits)  
> CIS Windows Server 2016 v2.0.0(Audits)  

## Bug Fixes
- Fixed bug to allow `verify` check to run on 5 nodes setup of Automate HA. ([#8251](https://github.com/chef/automate/pull/8251))
- Fixed the issue which enables Centralised Logging for PG and OS in automate HA ([#8259](https://github.com/chef/automate/pull/8259))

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
- The Inspec commands like archive, json, check and exec are run in sandboxed and secured environment which will fix:  

| ID | Category | Fixed Issue |  
| ------ | ------ | ------ |  
| xxxx | security | xxxxx  |   

- Updated Terraform to version 1.5.7 which fixes [CVE-2023-4782](https://nvd.nist.gov/vuln/detail/CVE-2023-4782)

## Chef Packaged Product Versions

This release uses:
- Chef Habitat version: 1.6.521/20220603154827
- Chef Habitat Builder version: 9497/20221221224518
- Chef Infra Server version: 15.4.0/20230105061154
- Chef InSpec version: 4.56.22/20220517052126

## Service Versions

This release uses:
- Postgres: 13.5
- OpenSearch: 1.3.7
- Nginx: 1.21.3
- Haproxy: 2.2.29
- Dex: 2.27.0

## Supported External Chef Products

This release supports the following external chef products:
- Chef Infra Server version: 14.0.58+
- Chef Inspec version: 4.3.2+
- Chef Infra Client: 17.0.242+
- Chef Habitat: 0.81+

## Supported Framework Versions
This release is built on the following framework versions:
- GoLang: 1.19.3
- OpenJDK: 11.0.20+8
- Angular: 11.2.6

View the [package manifest](https://packages.chef.io/manifests/current/automate/latest_semver.json) for the latest release.

