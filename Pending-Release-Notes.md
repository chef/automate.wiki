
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
- Fixing the bug which was stopping Automate to turn off the maintenance mode once turned on. ([#8849](https://github.com/chef/automate/pull/8849))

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
- Updated action mailer to 7.0.8.5 which fixes
> CVE-2024-47889

## Chef Packaged Product Versions

This release uses:
- Chef Habitat version:1.6.1205/20241107140309
- Chef Habitat Builder version: 9497/20221221224518
- Chef Infra Server version: 15.10.33/20250220084434
- Chef InSpec version: 4.56.61/20240809111842

## Service Versions

This release uses:
- Postgres: 13.18
- OpenSearch: 1.3.20
- Nginx: 1.25.4
- HAProxy: 2.2.29
- Dex: 2.35.0

## Supported External Chef Products

This release supports the following external chef products:
- Chef Infra Server version: 14.0.58+
- Chef Inspec version: 4.3.2+
- Chef Infra Client: 17.0.242+
- Chef Habitat: 0.81+

## Supported framework versions

This release is built on the following framework versions:

- GoLang: 1.22.5
- OpenJDK: 11.0.22+7
- Angular: 17.3.0

View the [package manifest](https://packages.chef.io/manifests/current/automate/latest_semver.json) for the latest release.

