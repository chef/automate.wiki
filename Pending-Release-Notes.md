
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
-

## Compliance Profile Updates 
- Compliance profiles are updated to version 1.0.0/20240704055643, which includes the new and improved profiles for:  
> * CIS AIX 7.2 v1.1.0  
> * CIS Microsoft Windows Server 2012 R2 v3.0.0  
> * CIS MariaDB 10.6 v1.0.0  
> * CIS MacOS 13 Ventura v2.0.0  
> * CIS Microsoft Windows 11 Enterprise v3.0.0  
> * STIG Oracle Linux 8 v1.8.0  
> * CIS RHEL 8 v3.0.0  
> * CIS RHEL 7 v4.0.0  

- This version improves the following profiles:  
> * CIS RHEL 7 v3.1.1 - code optimisation  
> * CIS CentOS Linux 7 v3.1.2 Benchmark Level 1 - Server controls was incorrect improved the password regex check  

- This version also fixes the following issues:  
> * CIS PostgresSQL v1.0.0 - removed default values from configuration.

## Bug Fixes
-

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
- Chef Habitat version: 1.6.521/20220603154827  
- Chef Habitat Builder version: 9497/20221221224518  
- Chef Infra Server version: 15.4.0/20230105061154  
- Chef InSpec version: 4.56.22/20220517052126  
## Service Versions

This release uses:
- Postgres: 13.5  
- OpenSearch: 1.3.14  
- Nginx: 1.21.3  
- Haproxy: 2.2.29  
- Dex: 2.27.0  

## Supported External Chef Products

This release supports the following external chef products:
- Chef Infra Server version: 14.0.58+
- Chef Inspec version: 4.3.2+
- Chef Infra Client: 17.0.242+
- Chef Habitat: 0.81+

## Supported framework versions
This release is built on the following framework versions:

- GoLang: 1.19.3
- OpenJDK: 11.0.22+7
- Angular: 11.2.6

View the [package manifest](https://packages.chef.io/manifests/current/automate/latest_semver.json) for the latest release.

