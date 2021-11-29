## Improvements
- New global events have been added to understand Node Summary Count ([#5810](https://github.com/chef/automate/pull/5810)).
- You can enable Content-Security-Policy Header ([#5757](https://github.com/chef/automate/pull/5757)).
- You can search **Node Managers** by name and filter Node Managers by Cloud Provider in `Settings -> Node-Integration` ([#6039](https://github.com/chef/automate/pull/6039)).
- You can now modify the number of items in a page for `Infrastructure -> Infra-Server` page ([#6074](https://github.com/chef/automate/pull/6074), [#6196](https://github.com/chef/automate/pull/6196)).


## Compliance Profile Updates
- Compliance profiles are updated to version 1.0.0/20211110062104, which includes the following profile changes:
> Window 2016 v1.2.0

## Bug Fixes
- Blank page while adding new credentials has been fixes. Navigate to the page by: `Compliance -> scan job -> Nodes Added` ([#6073](https://github.com/chef/automate/pull/6073)).
- Improper display of Webhook Type has been fixed. Navigate to the page by: `Settings -> Notifications` ([#6104](https://github.com/chef/automate/issues/6104)).
- The issue with the **Save** button for `Reset Credentials` under `Settings -> Node Credential` has been fixed  ([#6147](https://github.com/chef/automate/pull/6147)).

## Maintenance
- Upgraded Ruby to v3.0 ([#5852](https://github.com/chef/automate/pull/5852))
- Upgraded OpenJDK to 11.0.12+7 ([#5405](https://github.com/chef/automate/pull/5405))

## Security

### Security Improvements
(examples: new security configurations)
- Added more request id validation in the authentication module ([#6085](https://github.com/chef/automate/pull/6085))

### Security Updates
(examples: dependency updates, CVE fixes)
- [CVE-2021-23017](https://nvd.nist.gov/vuln/detail/CVE-2021-23017) - Upgraded Nginx to 1.21.3
- [CVE-2021-2161](https://nvd.nist.gov/vuln/detail/CVE-2021-2161), [CVE-2021-2163](https://nvd.nist.gov/vuln/detail/CVE-2021-2163) - Upgraded OpenJDK to 11.0.12+7
- [CVE-2019-20149](https://nvd.nist.gov/vuln/detail/CVE-2019-20149) - Upgraded kind-of to 6.0.3
- [CVE-2020-7789](https://nvd.nist.gov/vuln/detail/CVE-2020-7789) - Upgraded node-notifier to 8.0.2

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
- Nginx: 1.21.3
- Haproxy: 2.2.2

View the [package manifest](https://packages.chef.io/manifests/current/automate/latest.json) for the latest release.
