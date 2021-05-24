## New Features

- A new tab **Nodes** has been included in the Chef Infra Server, which allows you to search for a specific node, view the list of nodes, and delete a node. You can access it at: **Infrastructure** >> **Chef Infra Server** >> `Server Name` >> **Organization**. ([#5018](https://github.com/chef/automate/pull/5018)) ([#5042](https://github.com/chef/automate/pull/5042))

- In addition, selecting a specific node lets you view the information on Metadata, Update History, and Associated Tags for the selected node. ([#5071](https://github.com/chef/automate/pull/5071))

## Improvements

- An improved text validation has been included in the text fields of the roles, data bags, clients, and environment in Chef infra Server. ([#5026](https://github.com/chef/automate/pull/5026))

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

