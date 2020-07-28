## New Features

-

## Improvements

- Coming to You Live: _Desktop_'s _Node Details_ displays live data for all fields. ([#4058](https://github.com/chef/automate/pull/4058))
- Beta This: Learn more about our Data Feed beta feature with our [Data Feed documentation](https://automate.chef.io/docs/datafeed/). ([#3590](https://github.com/chef/automate/pull/3590))
- Desktop dashboard update, Use the attributes menu to select columns to display on the list view (https://github.com/chef/automate/pull/4083).
- Added support for a root level status and status message on InSpec reports to support ingestion of reports generated from InSpec runtime exceptions (https://github.com/chef/automate/pull/4131).

## Bug Fixes

- Across the World: The date picker in _Compliance Reports_ no longer switches to the day before the selected date for users in Australia and parts of Asia. ([#4030](https://github.com/chef/automate/pull/4030))
- Expanded Buildability: A Chef Automate + Chef Habitat Builder instance now successfully restores a backup taken from a Chef Habitat Builder-only instance. ([#4061](https://github.com/chef/automate/pull/4061))
- Performance enhancement for compliance suggestions on controls and control tags (https://github.com/chef/automate/pull/4134).
- [PR 4069](https://github.com/chef/automate/pull/4069) We've bumped the maximum request size for the Infra Server to 4MB to minimize the chances of large reports being dropped. The change only affects new installs; if you are running an earlier version of the Automate-deployed Infra Server and are seeing dropped reports, you can patch your config by hand to get the same effect.

## Backward Incompatibilities

-

## Chef Product Versions

This release uses:

- Chef Habitat version:
- Chef Habitat Builder version:
- Chef Infra Server version:
- Chef InSpec version:
