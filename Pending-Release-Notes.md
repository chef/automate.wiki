## New Features

- The Chef Infra Server has come up with three new features in the node object. Using Chef Automate you can:
  - View the list of the node object. ([#5018](https://github.com/chef/automate/pull/5018)
  - View the details of a particular node. ([#5071](https://github.com/chef/automate/pull/5071))
  - Delete a created node. ([#5042](https://github.com/chef/automate/pull/5042) 

## Improvements
- An improved text validation has been included in the text input tab of the roles, data bags, clients, and environment in Chef infra Server. The validation has also been added to the create popup text bars as well as the search bars of the mentioned objects. ([#5026](https://github.com/chef/automate/pull/5026))

## Bug Fixes
- The empty event feed in Chef Automate with an embedded Chef Server enabled has been fixed. ([#5052](https://github.com/chef/automate/pull/5052))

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

