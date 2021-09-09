## New Features
- You can now check the details of Runlist Dependencies in the Policyfiles details page. Navigate to the Policyfile tab: Infrastructure > Chef Infra Server > Server Name > Organization > Policyfiles > PolicyFile > Runlist ([#5619](https://github.com/chef/automate/pull/5619))
- You can now view the details of the nodes a Policy Group is associated with. Navigate to the Policy Group: Infrastructure > Chef Infra Server > Server Name > Organization > policygroups > PolicyGroup > Node ([#5630](https://github.com/chef/automate/pull/5630))

## Improvements
- Automate will validate the availability of Chef Infra Server while adding. ([#5643](https://github.com/chef/automate/pull/5643))  

## Compliance Profile Updates
- Compliance profiles are updated to version 1.0.0/20210902061132, which includes the following profile changes:
> CIS Ubuntu 20.04 v1.0.0  
> CIS Windows Server 2016 v1.2.0  

## Bug Fixes
- Will now allow updation of Roles without description of a Chef Infra Server ([#5648](https://github.com/chef/automate/pull/5648))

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
- [CVE-2020-15216](https://nvd.nist.gov/vuln/detail/CVE-2020-15216), [CVE-2020-7711](https://nvd.nist.gov/vuln/detail/CVE-2020-7711) - updated **goxmldsig** to 1.1.0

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

