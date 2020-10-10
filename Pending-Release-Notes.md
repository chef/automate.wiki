## New Features
-

## Improvements
- All internal services now listen only on localhost [#4338](https://github.com/chef/automate/pull/4338)
- Added a message to the compliance page when no tests were run [#4352](https://github.com/chef/automate/pull/4352)
- We made the applications health filters case insensitive [#4388](https://github.com/chef/automate/pull/4388)
- Added confirmation when deleting integrations (https://github.com/chef/automate/pull/4348)
- When deleting integrations, nodes associated with it are also deleted (https://github.com/chef/automate/pull/4348)
- When admin key is invalid when viewing infra node modules, now shows a message with a button to reset the admin key (https://github.com/chef/automate/pull/4369)


## Bug Fixes
- When an ingest rule is created for a project, now shows the rule name instead of the rule ID in the notification banner (https://github.com/chef/automate/pull/4331)
- Fixed a display issue on the compliance reporting page [#4356](https://github.com/chef/automate/pull/4356)
- Fixes [#4333](https://github.com/chef/automate/issues/4333), a display issue on the compliance report profiles sidebar [#4357](https://github.com/chef/automate/pull/4357)
- 401 error on infra modules no longer logs you out of automate; instead just shows an error banner (https://github.com/chef/automate/pull/4369)

## Backward Incompatibilities
-

## Chef Product Versions

This release uses:
- Chef Habitat version 1.6.139/20200824142405
- Chef Habitat Builder version 20200812161534
- Chef Infra Server version 14.0.25/20200828081545
- Chef InSpec version 4.23.4/20200909235900

