## Improvements
- We've made UI Improvements for **Chef Infra Server** ([#5819](https://github.com/chef/automate/pull/5819), [#5837](https://github.com/chef/automate/pull/5837))
- **Azure API scan** can now run on multiple subscription ids. ([#5792](https://github.com/chef/automate/pull/5792))

## Compliance Profile Updates
Compliance profiles are updated to version 1.0.0/20211007053103, which includes the following profile changes:  
> RHEL 8 V1.0.0 fixed for removing extra escape characters  
> Apple Mac OS 11 Profile V1.2.0  

## Bug Fixes
- Chef Automate can now accommodate more than 100 nodes for Compliance Scan. ([#5761](https://github.com/chef/automate/pull/5761))

## Security

### Security Improvements
(examples: new security configurations)
- Changes are made to mask user credentials in **Data Feed Debug Logs**. ([#5845](https://github.com/chef/automate/pull/5845))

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
