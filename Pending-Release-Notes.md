## New Features
- Chef Infra Servers comes with following new abilities ([#4786](https://github.com/chef/automate/pull/4786), [#4787](https://github.com/chef/automate/pull/4787), [#4788](https://github.com/chef/automate/pull/4788), [#4790](https://github.com/chef/automate/pull/4790), [#4791](https://github.com/chef/automate/pull/4791), [#4792](https://github.com/chef/automate/pull/4792), [#4793](https://github.com/chef/automate/pull/4793)):
> Chef Infra Servers can now be deleted from Automate User Interface. The Infra Server gets deleted along with it's associated Organisations and Cookbooks, Roles, Environments, Data-Bags and clients.
>
> Ability to create Clients.

## Improvements
- Compliance Profiles have been updated ([#4724](https://github.com/chef/automate/pull/4724)).
- Elasticsearch is upgraded to 6.8.14 ([#4761](https://github.com/chef/automate/pull/4761)).
- OpenJDK 11.0.2 is moved to AdoptOpenJDK version 11.0.10+9 ([#4761](https://github.com/chef/automate/pull/4761)).
- Chef Server updated to version 14.1 ([#4780](https://github.com/chef/automate/pull/4780)).

## Bug Fixes
- The connectivity of the Elasticsearch Service cluster nodes has been fixed ([#4769](https://github.com/chef/automate/pull/4769)).

## Known Issues
There are some investigated UI issues, listed here ([#4808](https://github.com/chef/automate/issues/4808)):
* __Create Client__ button is misaligned.
* __Delete popup modal__ width needs to be increased.
* __Roles List__ page is misaligned.

## Chef Product Versions

This release uses:
- Chef Habitat version 1.6.181/20201030172917
- Chef Habitat Builder version 8997/20200812161534
- Chef Infra Server version 14.1.0/20210225010013
- Chef InSpec version 4.24.32/20210112215549

## Service Versions
This release uses:
- Postgres: 9.6.11
- ElasticSearch: 6.8.14
- Nginx: 1.19.2
- Haproxy: 2.2.2

View the [package manifest](https://packages.chef.io/manifests/current/automate/latest.json) for the latest release.