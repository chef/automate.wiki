## Upgrade Journey

Chef lets you choose your **upgrade journey** based on your current version of Chef Automate. You can do all the version upgrades manually.

| Your Current Version | Upgrade To |
| -------------------- | ---------- |
| Any version before 20220329091442| 20220329091442|
| 20220329091442| 3.0.x|
| 3.0.49| 4.x|

Click [here](/automate/major_upgrade/) to know more.

## New Features
-

## Improvements
- Automate now checks the proxy environment setting while trying to download latest manifest. ([#7170](https://github.com/chef/automate/pull/7170))
- Support for OpenSearch connectivity over HTTP ([#7209](https://github.com/chef/automate/pull/7209))

## Compliance Profile Updates
-

## Bug Fixes
- Fixed the listing of requested reports for Project Editor and Viewer roles when Large Compliance Report ingestion enabled. ([#7206](https://github.com/chef/automate/pull/7206))

## Maintenance
-

## Backward Incompatibilities
-

## Security

### Security Improvements
(examples: new security configurations)
- The Login id_token flow is modified not to use cookie but from the HTTP response ([#7145](https://github.com/chef/automate/pull/7145))

### Security Updates
(examples: dependency updates, CVE fixes)
-

## Chef Packaged Product Versions

This release uses:
- Chef Habitat version: 1.6.181/20201030172917
- Chef Habitat Builder version: 9978/20211221122808
- Chef Infra Server version: 14.15.10/20220510065931
- Chef InSpec version: 4.56.22/20220517052126  
 
## Service Versions

This release uses:
- Postgres: 13.5
- OpenSearch: 1.2.4
- Nginx: 1.21.3
- Haproxy: 2.2.2  

View the [package manifest](https://packages.chef.io/manifests/current/automate/latest_semver.json) for the latest release.

