## Improvements

- Live 24/7: The _Desktop_ dashboard's _Node Details_ displays live data for all fields. ([#4058](https://github.com/chef/automate/pull/4058))
- Nifty: Customize your columns for the _Filtered Desktop List_ in the _Desktop_ dashboard. ([#4083](https://github.com/chef/automate/pull/4083))
- Beta Boom: Learn more about our Data Feed beta feature with our [Data Feed documentation](https://automate.chef.io/docs/datafeed/). ([#3590](https://github.com/chef/automate/pull/3590))
- More Context: Chef Automate now ingests reports generated from Chef InSpec runtime exceptions with the addition of status and root level status messages. ([#4131](https://github.com/chef/automate/pull/4131))

## Bug Fixes

- Across the World: The date picker in _Compliance Reports_ no longer switches to the day before the selected date for users in Australia and parts of Asia. ([#4030](https://github.com/chef/automate/pull/4030))
- Unlocked: Fixes to Chef Habitat Builder and `backup-gateway` address issues caused by an MinIO upgrade, where configuration became encrypted with an ephemeral key. ([#4061](https://github.com/chef/automate/pull/4061))([#4077](https://github.com/chef/automate/pull/4077))
- Better: Experience improved performance for control and control tag suggestions in the _Reports_ search bar. ([4134](https://github.com/chef/automate/pull/4134))
- New Standard: The default maximum request size for the Chef Infra Server is now 4MB to minimize the chances of dropping large reports. This change only affects new installs. You can patch your configuration manually to get the same effect if seeing dropped reports when running an earlier version of the Chef Automate-deployed Chef Infra Server. ([#4069](https://github.com/chef/automate/pull/4069))
- Not From Around Here: Chef Automate now detects non-local Chef Habitat users and groups. ([#4110](https://github.com/chef/automate/pull/4110)) ([#4122](https://github.com/chef/automate/pull/4122))

## Chef Product Versions

This release uses:

- Chef Habitat version: 1.6.56/20200618202635
- Chef Habitat Builder version: 20200601120044
- Chef Infra Server version: 13.0.47/20200421235032
- Chef InSpec version: 4.21.3/20200702113741
