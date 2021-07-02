## New Features
- The Chef Automate allows you to add **Disclosure Text** to the login page. ([#5106](https://github.com/chef/automate/pull/5106))
- You can add a **Banner** or a warning message across the Chef Automate Interface. ([#5106](https://github.com/chef/automate/pull/5106))
- You can now check all the Policy Files from Chef Infra Server. Navigate to the Policy files tab: **Infrastructure > Chef Infra Server > Server Name > Organization > Policyfiles**. ([#5277](https://github.com/chef/automate/pull/5277))

## Improvements
- We have removed the unnecessary Chef Infra Server object classes from the Chef Infra Server tab. ([#5276](https://github.com/chef/automate/pull/5276))
- The buttons are now aligned properly throughout the Chef Infra Server tabs. ([#5276](https://github.com/chef/automate/pull/5276))
- The margin between the search box and the list in the **Data Bags** tabs has been reduced. ([#5276](https://github.com/chef/automate/pull/5276))
- The buttons in the Data Bags details page and the Environment tab will now have **Mouse hover styles**. ([#5276](https://github.com/chef/automate/pull/5276))
- In the Chef Infra Server, the **Create** and **Save** buttons get enabled only when you are done and ready to save. ([#5276](https://github.com/chef/automate/pull/5276))
- A `subscription id` is added in **Node Integration** for Azure API in **Settings > Node Integration > Azure > API** ([#5291](https://github.com/chef/automate/pull/5291))

## Compliance Profile Updates
- Compliance profiles are updated to version 1.0.0/20210625122945, which includes the following profiles ([#5292](https://github.com/chef/automate/pull/5292))
> STIG Windows 10 v2.1.0
>
> Bug Fix - CentOS 8 v1.0.0

## Bug Fixes
- Removed the ability to change the data bag `id` on the **Edit Data Bag** model. ([#5249](https://github.com/chef/automate/pull/5249))
- Fixed extra node creation in Chef Automate Interface while running `Node Scans`. ([#5290](https://github.com/chef/automate/pull/5290))

## Security

### Security Updates
The node modules are updated to fix the following CVE issues:
- [CVE-2020-28499](https://github.com/advisories/GHSA-7wpw-2hjm-89gp) - Updated `merge` to **2.1.1**
- [CVE-2021-23337](https://github.com/advisories/GHSA-35jh-r3h4-6jhm) - Updated `lodash` to **4.17.21**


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
