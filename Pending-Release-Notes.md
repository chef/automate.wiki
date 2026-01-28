
## Upgrade Journey

Chef lets you choose your **upgrade journey** based on your current version of Chef Automate. You can do all the version upgrades manually.

| Your Current Version | Upgrade To |
| -------------------- | ---------- |
| Any version before 20220329091442| 20220329091442|
| 20220329091442| 3.0.x|
| 3.0.49| 4.x|

See the [Chef Automate 4.x upgrade documentation](https://docs.chef.io/automate/major_upgrade_4.x/) for more information. 

## New Features
- Added a new CLI `chef-automate package-cleanup` to clean older packages of Chef Automate which are no more used after an upgrade. ([#80](https://github.com/chef/automate-private/pull/180))

## Improvements
- Automate now supports for TLSv1.3 ([#57](https://github.com/chef/automate-private/pull/157))
- Modified Automate Inspec CLI parameters to reduce the time to check inspec profile during upload. ([#190](https://github.com/chef/automate-private/pull/190))

## Compliance Profile Updates
-

## Bug Fixes
- Fixed the issue which was clearing the project list on selecting an Unassigned Project. [#150](https://github.com/chef/automate-private/pull/150)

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
- Update NodeJs to v22.17.1 to fix the following CVEs:
> CVE-2025-27209  
> CVE-2025-27210  
- Update Golang to v1.25.4 to fix the following CVE:
> CVE-2025-47907 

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

