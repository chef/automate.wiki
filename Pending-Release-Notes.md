## New Features
-

## Improvements
- We've added the ability to filter Service Groups by Connected Services. ([#4452](https://github.com/chef/automate/pull/4452))
- Waived nodes and controls are now visualized on the Compliance Trend Graph. ([#4456](https://github.com/chef/automate/pull/4456))
- The event feed displays the name of policyfile cookbook updates. ([#4469](https://github.com/chef/automate/pull/4469))
- We have added the ability to resolve the externally deployed ElasticSearch and Postgres hostnames dynamically using resolvers/Dynamic Name Servers. ([#4454](https://github.com/chef/automate/pull/4454), [#4486](https://github.com/chef/automate/pull/4486), [#4502](https://github.com/chef/automate/pull/4502))
- Updated documentation on node credentials ([#4483](https://github.com/chef/automate/pull/4483)), on-prem Chef Habitat Builder ([#4494](https://github.com/chef/automate/pull/4494)), and other minor doc updates ([#4411](https://github.com/chef/automate/pull/4411), [#4492](https://github.com/chef/automate/pull/4492)).

## Bug Fixes
- When all Elasticsearch publishers are full, the log message is now an error rather than a warning. ([#4443](https://github.com/chef/automate/pull/4443))

## Backward Incompatibilities
-

## Chef Product Versions

This release uses:
- Chef Habitat version 1.6.181/20201030172917
- Chef Habitat Builder version 8997/20200812161534
- Chef Infra Server version 14.0.65/20201020065137
- Chef InSpec version 4.23.4/20200909235900

