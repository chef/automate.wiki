## New Features
- Automate now has the ability to display `Disclosure Text` on the Login Page and `Warning Banner` across the UI ([#5273](https://github.com/chef/automate/pull/5273))
- You can now see all the Policy Files from Chef Infra Server. Navigate to the Policyfiles tab: Infrastructure > Chef Infra Server > Server Name > Organization > Policyfiles. ([#5277](https://github.com/chef/automate/pull/5277))

## Improvements
- The following improvements have been made in the Chef Infra Server tab ([#5276](https://github.com/chef/automate/pull/5276)): 
> Removed display of unnecessary infra server object class
>
> Create Button is aligned properly through all Infra chef servers tabs
>
> The margin between search box and list in Data bag details tab is reduced
>
> Mouse hover styles on buttons in data bag details page and Environment tab are added
>
> Disabled create, save button when they are in progress state for all tabs

- Added subscription id in `Nod Integration` for azure api in `Settings -> Node Integration -> Azure -> API` ([#5291](https://github.com/chef/automate/pull/5291))

## Compliance Profile Updates
- Compliance profiles are updated to version 1.0.0/20210625122945, which includes the following profiles ([#5292](https://github.com/chef/automate/pull/5292))
> STIG Windows 10 v2.1.0
>
> Bug Fix - CentOS 8 v1.0.0

## Bug Fixes
- Removed the ability to change the data bag ID on `Edit Data Bag` model ([#5249](https://github.com/chef/automate/pull/5249))
- Fixed extra node in Automate UI while running `Node Scans` ([#5290](https://github.com/chef/automate/pull/5290)):

## Maintenance
-

## Backward Incompatibilities
-
## Security
### Security Updates
Following CVE issues are fixed:
- [CVE-2020-28499](https://github.com/advisories/GHSA-7wpw-2hjm-89gp)
- [CVE-2021-23337](https://github.com/advisories/GHSA-35jh-r3h4-6jhm)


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
