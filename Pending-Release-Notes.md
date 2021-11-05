## New Features
-

## Improvements
- Easy to use accordion to select credentials while adding node under `Compliance -> Scan Jobs` ([#5788](https://github.com/chef/automate/pull/5788))
- Azure compliance scan now allows you to filter subscriptions based on tags ([#5870](https://github.com/chef/automate/pull/5870))
- Infra Server UI now provides the option to change the number of items in a page ([#6025](https://github.com/chef/automate/pull/6025))

## Compliance Profile Updates
-

## Bug Fixes
- Automate allows you to add organisations of same name but in different Chef Server under `Infrastructure->Infra Server` ([#6017](https://github.com/chef/automate/pull/6017))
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
- [CVE-2021-37713](https://nvd.nist.gov/vuln/detail/CVE-2021-37713) - Updated `tar` to `4.4.19`
- [CVE-2020-7789](https://nvd.nist.gov/vuln/detail/CVE-2020-7789) - Updated `node-notifier` to `10.0.0`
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

