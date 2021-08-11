## New Features
- You can now check the `Included Policies` and `Revisions` in the Policy Details page. Navigate to the Policyfiles tab: **Infrastructure > Chef Infra Server > Server Name > Organization > Policyfiles > PolicyFile** ([#5398](https://github.com/chef/automate/pull/5398))
- You can view and search the list of `Policy Group` in the Policy Groups page. Navigate to the Policy Groups tab: **Infrastructure > Chef Infra Server > Server Name > Organization > Policy Groups** ([#5409](https://github.com/chef/automate/pull/5409))

## Improvements
- Data feed service can now process 50k+ nodes in a given feed 

## Compliance Profile Updates
- Compliance profiles are updated to version 1.0.0/20210806131012, which includes the following profile changes: ([#5406](https://github.com/chef/automate/pull/5406))
> Bootloader permission check for CIS CentOS Linux 8 ver-1.0.0
> CIS windows 10 enterprise 1909 v1.8.1
> Update azure-inspec version for azure foundation profile
> Ensure no unconfined services exist fails to check for unconfined_service_t 

## Bug Fixes
- Fix filtering out nodes using tags for Azure VMs in scan `job -> create job` page. ([#5355](https://github.com/chef/automate/pull/5355))
- Fix frequent logouts for `/refresh` api failures ([#5395](https://github.com/chef/automate/pull/5395))
- Fetch correct serial number for `windows` platform ([#5445](https://github.com/chef/automate/pull/5445))

## Maintenance
-

## Backward Incompatibilities
-

## Security

### Security Improvements
(examples: new security configurations)
- [CVE-2021-23362](https://github.com/advisories/GHSA-43f8-2h32-f4cj) - updated **hosted-git-info** to 2.8.9
- Upgrade **prismjs** to version 1.24.0
- [CWE-1333](https://cwe.mitre.org/data/definitions/1333.html) - updated **addressable** to 2.8.0
- Upgrade the **tar** version to 3.2.3

### Security Updates
(examples: dependency updates, CVE fixes)
-
## Chef Product Versions

This release uses:
- Chef Habitat version: 1.6.181/20201030172917
- Chef Habitat Builder version: 8997/20200812161534
- Chef Infra Server version: 14.4.4/20210520120637
- Chef InSpec version: 4.24.32/20210112215549

## Service Versions

This release uses:
- Postgres: 9.6.11
- ElasticSearch: 6.8.14
- Nginx: 1.19.2
- Haproxy: 2.2.2

View the [package manifest](https://packages.chef.io/manifests/current/automate/latest.json) for the latest release.

