## Improvements

- The Chef Automate Compliance APIs show data for the last 24 hours by default unless an `end_time` is specified. ([#4310](https://github.com/chef/automate/pull/4310))
- Select the _Last 24 hours_ option in the _Reports_ search bar to view scan results for the last 24 hours. Select _Choose Date (UTC)_ to see scan results from a selected day based on UTC timestamps. ([#4358](https://github.com/chef/automate/pull/4358), [#4437](https://github.com/chef/automate/pull/4437), and [#4448](https://github.com/chef/automate/pull/4448))

## Bug Fixes

- Resolved pagination issues in the _Client Runs_ Run History means that pagination should now appear as expected. ([#4441](https://github.com/chef/automate/pull/4441))

## Chef Product Versions

This release uses:
- Chef Habitat version 1.6.181/20201030172917
- Chef Habitat Builder version 8997/20200812161534
- Chef Infra Server version 14.0.25/20200828081545
- Chef InSpec version 4.23.4/20200909235900

