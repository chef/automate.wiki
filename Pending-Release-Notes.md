## New Features
- You can check and update the run list of the nodes from Chef Infra Server. Navigate to the run list tab: **Infrastructure > Chef Infra Server > Server Name > Organization > Nodes**. ([#5086](https://github.com/chef/automate/pull/5086))
- Reset the client key for a node from the Chef Infra Server page. ([#5088](https://github.com/chef/automate/pull/5088))
- Add tags to specific nodes by selecting **Manage Tags** from the node list options (Find it in the "more information" ellipses `...`). ([#5108](https://github.com/chef/automate/pull/5108))

## Compliance Profile Updates
- Compliance profiles are updated to version 1.0.0/20210527104155, which includes the following profiles:
> CIS Windows 10 2004 v1.9.1
> 
> CIS MSSQL Server 2019 V1.1.0

## Bug Fixes
- The Chef Environment Cookbooks constraints capitalization has been fixed. ([#5089](https://github.com/chef/automate/pull/5089))

## Chef Product Versions

This release uses:
- Chef Habitat version: 1.6.181/20201030172917
- Chef Habitat Builder version: 8997/20200812161534
- Chef Infra Server version: 14.1.0/20210225010013
- Chef InSpec version: 4.24.32/20210112215549

## Service Versions

This release uses:
- Postgres: 9.6.11
- ElasticSearch: 6.8.14
- Nginx: 1.19.2
- Haproxy: 2.2.2

View the [package manifest](https://packages.chef.io/manifests/current/automate/latest.json) for the latest release.