## Improvements

- Vroom: Experience improved report ingestion speed! ([PR #3953](https://github.com/chef/automate/pull/3953))
- Total Package: Chef Infra Server configuration now migrates with Chef Infra Server data as a part of the Chef Automate 1 migration process. ([PR #3988](https://github.com/chef/automate/pull/3988))
- Beyond API: We expanded Applications _Service Groups_ management to the browser! Look under the _Data Lifecycle_ settings. ([PR #4010](https://github.com/chef/automate/pull/4010))

## Bug Fixes

- No Misdirection: Users no longer redirect to the Event Feed when trying to view the Scans list on a scheduled Scan Job. ([PR #3950](https://github.com/chef/automate/pull/3950))
- Less Clicks: Chef Automate closes the "no license" pop-up window automatically within a few minutes for all users once a new license is applied, rather than requiring a manual browser refresh. ([PR #3949](https://github.com/chef/automate/pull/3949))
- Unblocked: We restored functionality to Event Feed filters when filtering by Chef Infra Server, policyfiles, and cookbooks. ([PR #3985](https://github.com/chef/automate/pull/3985), [PR #3986](https://github.com/chef/automate/pull/3986), [PR #3992](https://github.com/chef/automate/pull/3992))
- Reactivate: You may now change an inactive API token to `active` in _Token Details_. ([PR #3991](https://github.com/chef/automate/pull/3991))
- No More Blanks: Compliance Reports during exporting correctly account for control tag filters with a key and no value. ([PR #4001](https://github.com/chef/automate/pull/4001))
