## New Features
-

## Improvements
- Improved telemetry coverage for Chef Infra Server Environments, Clients, Nodes and Data Bags under Infrastructure ([#6740](https://github.com/chef/automate/pull/6740), [#6749](https://github.com/chef/automate/pull/6749), [#6760](https://github.com/chef/automate/pull/6760), [#6775](https://github.com/chef/automate/pull/6775))
- 
 
## Compliance Profile Updates
-

## Bug Fixes
- Fix backup timeout issue for large data backups ([#6733](https://github.com/chef/automate/pull/6733))

## Maintenance
- Upgrade Postgres to 9.6.24 ([#6759](https://github.com/chef/automate/pull/6759))

## Backward Incompatibilities
-

## Security

### Security Improvements
(examples: new security configurations)
-
### Security Updates

Upgraded PostgreSQL to 9.6.24:
- CVE-2021-23222
- CVE-2021-23214

## Chef Product Versions

This release uses:
- Chef Habitat version: 1.6.181/20201030172917
- Chef Habitat Builder version: 9978/20211221122808
- Chef Infra Server version: 14.11.36/20211227114241
- Chef InSpec version: 4.24.32/20210112215549

## Service Versions

This release uses:
- Postgres: 9.6.24
- ElasticSearch: 6.8.23
- Nginx: 1.21.3
- Haproxy: 2.2.2

View the [package manifest](https://packages.chef.io/manifests/current/automate/latest.json) for the latest release.

