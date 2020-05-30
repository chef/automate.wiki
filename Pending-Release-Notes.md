## Improvements

- No Mouse: Navigate on-page filter controls by keyboard, such as the Health Status buttons in the _Applications_ dashboard.
- Keeping Tally: Compliance Report API includes a "removed_control_results" field, which shows how many failed/passed/skipped results are truncated when the report is too large. Learn more about these truncation settings in our [Compliance Configuration documentation](https://automate.chef.io/docs/configuration/#compliance-configuration].

## Bug Fixes

- As Expected: Labels in the _Applications_ Service Group Details sidebar wrap correctly in [PR #3767](https://github.com/chef/automate/pull/3767). Fixes [Issue #2150](https://github.com/chef/automate/issues/2150).
- Abracadabra: _Client Runs_ includes restored checkboxes and **Delete Nodes** in [PR #3804](https://github.com/chef/automate/pull/3804). Fixes [Issue #3802](https://github.com/chef/automate/issues/3802).
