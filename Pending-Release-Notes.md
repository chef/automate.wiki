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
- Ability to install Automate HA on instances configured to use a different SSH port other than the default one ([#7261](https://github.com/chef/automate/pull/7261))
- Improve Automate upgrade process in Automate HA ([#7270](https://github.com/chef/automate/pull/7270))

## Compliance Profile Updates
-

## Bug Fixes
- To display Organisation name in the breadcrumbs in Infra Server View ([#7213](https://github.com/chef/automate/pull/7213))
- To display the disclosure banner in the Automate UI ([#7243](https://github.com/chef/automate/pull/7243))
- To delete the corresponding Client when a Node is deleted in Infra Server View ([#7271](https://github.com/chef/automate/pull/7271))
- To display controls with special characters in the Compliance Report Controls page ([#7289](https://github.com/chef/automate/pull/7289))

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
-

## Chef Packaged Product Versions

This release uses:
- Chef Habitat version: 1.6.181/20201030172917
- Chef Habitat Builder version: 9978/20211221122808
- Chef Infra Server version: 14.13.42/20220228221324
- Chef InSpec version: 4.51.1/20211201163039

## Service Versions

This release uses:
- Postgres: 13.5
- OpenSearch: 6.8.23
- Nginx: 1.21.3
- Haproxy: 2.2.18

Supported External Chef Products 

This release supports the following external chef products:
- Chef Infra Server version: 14.0.58+
- Chef Inspec version: 4.3.2+
- Chef Infra Client: 17.0.242+
- Chef Habitat: 0.81+

View the [package manifest](https://packages.chef.io/manifests/current/automate/latest_semver.json) for the latest release.

