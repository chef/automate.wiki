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
-

## Bug Fixes
-

## Maintenance
-

## Backward Incompatibilities
-

## Security

### Security Improvements
(examples: new security configurations)
- The X-XSS-Protection and CSP-header values are now configurable. ([#8767](https://github.com/chef/automate/pull/8767))

### Security Updates
(examples: dependency updates, CVE fixes)
- Updated `open-policy-agent/opa` to v0.42.0 which solves
> CVE-2022-33082
- Updated `lodash` to v4.17.19 which solves 
> CVE-2020-8203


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