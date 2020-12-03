## Improvements
- The default Automate Compliance APIs will now show data for the last 24 hours as opposed to the current UTC day and not any other time zone. ([#4310](https://github.com/chef/automate/pull/4310))
- You can now select the last 24 hours option for compliance reports. ([#4358](https://github.com/chef/automate/pull/4358)), ([#4437](https://github.com/chef/automate/pull/4437)), ([#4448](https://github.com/chef/automate/pull/4448))

## Bug Fixes
- The pagination issue has been fixed. Previously, the selectable page was not counted in the sidebar. ([#4441](https://github.com/chef/automate/pull/4441))

This release uses:
- Chef Habitat version 1.6.181/20201030172917
- Chef Habitat Builder version 8997/20200812161534
- Chef Infra Server version 14.0.25/20200828081545
- Chef InSpec version 4.23.4/20200909235900

