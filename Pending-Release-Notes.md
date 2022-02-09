## New Features
-

## Improvements
-

## Compliance Profile Updates
-

## Bug Fixes
- Automate can now run Compliance cloud scan to any AWS-API resource outside private cloud using proxy settings ([#6641](https://github.com/chef/automate/pull/6641))
- chef-server-ctl commands like cleanup-bifrost, grant-server-admin-permissions etc., will work with external postgres as well([#6643](https://github.com/chef/automate/pull/6643))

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
- [CVE-2021-23017](https://nvd.nist.gov/vuln/detail/CVE-2021-23017) - Upgraded Nginx to 1.21.3 for habitat builder-api-proxy
## Chef Product Versions

This release uses:
- Chef Habitat version:
- Chef Habitat Builder version: 9978/20211221122808
- Chef Infra Server version:
- Chef InSpec version:

## Service Versions

This release uses:
- Postgres:
- ElasticSearch:
- Nginx:
- Haproxy:

View the [package manifest](https://packages.chef.io/manifests/current/automate/latest.json) for the latest release.

