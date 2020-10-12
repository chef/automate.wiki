## Improvements

- All internal services now listen only on localhost. ([#4338](https://github.com/chef/automate/pull/4338))
- The _Node Detail_ view for _Reports_ shows a "No tests were executed" results message when applicable. ([#4352](https://github.com/chef/automate/pull/4352))
- Filter in _Applications_ with case-insensitive health filters. ([#4388](https://github.com/chef/automate/pull/4388))
- A confirmation screen appears when deleting a Node Integration. ([#4348](https://github.com/chef/automate/pull/4348))
- Delete a Node Integration and their associated nodes are also deleted. ([#4348](https://github.com/chef/automate/pull/4348))

## Bug Fixes

- The rule name, not the rule ID, appears in the notification banner after creating an ingest rule for a project. ([#4331](https://github.com/chef/automate/pull/4331))
- The _Report Metadata_ display in _Reports_ no longer needs a horizontal scrollbar. ([#4356](https://github.com/chef/automate/pull/4356))
- The controls in the _Reports_ scan results sidebar correctly map to their respective nodes. ([#4357](https://github.com/chef/automate/pull/4357))

## Chef Product Versions

This release uses:
- Chef Habitat version 1.6.139/20200824142405
- Chef Habitat Builder version 20200812161534
- Chef Infra Server version 14.0.25/20200828081545
- Chef InSpec version 4.23.4/20200909235900

