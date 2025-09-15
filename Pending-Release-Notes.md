## Upgrade Journey

Chef lets you choose your **upgrade journey** based on your current version of Chef Automate. You can do all the version upgrades manually.

| Your Current Version | Upgrade To |
| -------------------- | ---------- |
| Any version before 20220329091442| 20220329091442|
| 20220329091442| 3.0.x|
| 3.0.49| 4.x|

See the [Chef Automate 4.x upgrade documentation](https://docs.chef.io/automate/major_upgrade_4.x/) for more information. 

## Bug Fixes

- Chef Automate now properly allows and validates extended validation certificates when Chef Infra Server services connect to external databases.
- Ensure that upgrading the hab version (Habitat supervisor / service binaries) in a Chef Automate HA cluster with shared backends happens with minimal disruption and cluster health.
## Compliance Profile Updates

- We updated the Chef compliance profiles to version 1.0.0/20250901083043. This includes the new and improved profiles for:

  - CIS Apache Tomcat 10.1 v1.1.0 (Audits)  
  - CIS IBM AIX 7 v1.1.0 (Audits) 

## Chef Packaged Product Versions

This release uses:
- Chef Habitat version: 1.6.1243/20241227194506  
- Chef Habitat Builder version: 10717/20250805204117  
- Chef Infra Server version: 15.10.63  
- Chef InSpec version: 5.22.95/20250805133317  

## Service Versions

This release uses:
- Postgres: 13.21.0  
- OpenSearch: 1.3.20-tuxcare  
- Nginx: 1.25.4  
- HAProxy: 2.8.15  

## Supported External Chef Products

This release supports the following external chef products:
- Chef Infra Server version: 14.0.58+
- Chef Inspec version: 4.3.2+
- Chef Infra Client: 17.0.242+
- Chef Habitat: 0.81+

View the [package manifest](https://packages.chef.io/manifests/current/automate/latest_semver.json) for the latest release.

