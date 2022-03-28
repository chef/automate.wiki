## Announcement
_This is the last release of the current series of releases. The upcoming release will be a **Major Version Upgrade**. Chef Automate will not upgrade automatically to the major upgrade. Click [here](https://www.chef.io/blog/change-to-chef-automate-version-and-release-numbering) to know more._

## Bug Fixes
- The License expiration issue of the banner being shown at the incorrect time has now been fixed ([#6830](https://github.com/chef/automate/pull/6830)).
- Fixed `chef-server-ctl test` command for Chef Server running embedded with Chef Automate ([#6726](https://github.com/chef/automate/pull/6726)).

## Improvements
- Improved **Telemetry Coverage** for notifications under **Settings** page ([#6812](https://github.com/chef/automate/pull/6812)).

## Chef Product Versions

This release uses:
- Chef Habitat version:1.6.181/20201030172917
- Chef Habitat Builder version: 9978/20211221122808
- Chef Infra Server version: 14.13.42/20220228221324
- Chef InSpec version: 4.24.32/20210112215549

## Service Versions

This release uses:
- Postgres: 9.6.24
- ElasticSearch: 6.8.23
- Nginx: 1.21.3
- Haproxy: 2.2.2

View the [package manifest](https://packages.chef.io/manifests/current/automate/latest.json) for the latest release.
