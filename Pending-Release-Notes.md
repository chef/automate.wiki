## Improvements

- Presto Chango: `Create Rule`, `Save Rule`, and `Add Condition` in Settings > Projects > Project Details do not appear for users without the `iam:projects:update` permission. ([#4316](https://github.com/chef/automate/pull/4316), [#4317](https://github.com/chef/automate/pull/4317), and [#4300](https://github.com/chef/automate/issues/4300))
- Did You Know?: The user menu in the top navigation bar includes a link for Chef Patents. ([#4283](https://github.com/chef/automate/pull/4283))

## Bug Fixes

- Focused: Only users with the relevant `iam:projects:update` permission may edit a project. ([#4304](https://github.com/chef/automate/pull/4304) and [#4301](https://github.com/chef/automate/issues/4301))
- Softcoded: `fakechefserver.eastus.cloudapp.azure.com` no longer appears in the _Desktop Dashboard_'s _Node Details_ display. ([#4299](https://github.com/chef/automate/pull/4299))

## Chef Product Versions

This release uses:

- Chef Habitat version 1.6.56/20200618202635
- Chef Habitat Builder version 20200812161534
- Chef Infra Server version 14.0.25/20200828081545
- Chef InSpec version 4.22.22/20200826191347

