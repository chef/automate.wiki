
## Upgrade Journey

Chef lets you choose your **upgrade journey** based on your current version of Chef Automate. You can do all the version upgrades manually.

| Your Current Version | Upgrade To |
| -------------------- | ---------- |
| Any version before 20220329091442| 20220329091442|
| 20220329091442| 3.0.x|
| 3.0.49| 4.x|

See the [Chef Automate 4.x upgrade documentation](https://docs.chef.io/automate/major_upgrade_4.x/) for more information. 


### New features


### Improvements
 

### Compliance profile updates


### Bug fixes

- Update the package cleanup command for Automate HA 


### Security
- Security Fix Summary: Certificate Header Authentication Bypass
- SQL injection on node search endpoint

#### Security updates


### Supported framework versions

This release is built on the following framework versions:


## Chef Packaged Product Versions

This release uses:
- Chef Habitat version: 1.6.1243/20241227194506
- Chef Habitat Builder version: 10717/20250805204117
- Chef Infra Server version: 15.10.114
- Chef InSpec version: 5.24.7/20260324170007

## Service Versions

This release uses:
- Postgres: 13.23.tuxcare.1.0.1
- OpenSearch: 1.3.20.tuxcare.1.0.3
- Nginx: 1.29.5
- HAProxy: 2.8.16

## Supported External Chef Products

This release supports the following external chef products:
- Chef Infra Server version: 15.0.9+
- Chef InSpec version: 4.3.2+
- Chef Infra Client: 18.0.155+
- Chef Habitat: 0.81+

View the [package manifest](https://packages.chef.io/manifests/current/automate/latest_semver.json) for the latest release.

