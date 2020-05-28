## New Features
-

## Improvements
- All on-page filter controls are now keyboard accessible [#3375](https://github.com/chef/automate/issues/3375)
- Compliance report API now includes a field for "removed_control_results" that shows how many failed/passed/skipped results were truncated from the report in cases where the report was too large for Automate to handle and needed to be truncated. This should only happen if a single control has more than 100 results attached to it. (https://github.com/chef/automate/pull/3769). Please see https://automate.chef.io/docs/configuration/#compliance-configuration for more info.

## Bug Fixes
- Fixed a bug that caused Data feeds to not always include compliance reports if there is no infra data for the node [#3756](https://github.com/chef/automate/issues/3756)
- Fixed an issue that caused labels in the Applications right-panel to not wrap correctly [#3767](https://github.com/chef/automate/pull/3767)
- Fixed a bug that was introduced in build [20200429153636](https://automate.chef.io/release-notes/?v=20200429153636) and caused the *Delete Nodes* button and the checkboxes to be missing from the Client Runs page. [#3802](https://github.com/chef/automate/issues/3802)

## Backward Incompatibilities
-

