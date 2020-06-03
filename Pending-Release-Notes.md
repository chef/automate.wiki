## New Features
- When creating projects, you can now automatically create Admin, Editor, and Viewer teams for those projects [#3762](https://github.com/chef/automate/pull/3762)

## Improvements
- An improved policies dropdown on create token modal that separates the chef managed policies from custom policies [#3810](https://github.com/chef/automate/pull/3810)
- Extended project filtering to apply to scanned manually added nodes with an environment value that matches a project's rules, meaning your node lists from scan jobs nodes to compliance report nodes will now match where applicable. [#3707](https://github.com/chef/automate/pull/3707)
- Added the control results to the node detail view for waived controls so users can see the full results. [#3856](https://github.com/chef/automate/pull/3856)
- Added waived status, waiver justification, and waiver expiration date to the compliance CSV export. [#3855](https://github.com/chef/automate/pull/3855)

## Bug Fixes
- We fixed a bunch of accessibility bugs: all inputs now have labels, all headings are in sequence, we increased all small text to at least 11px.
- Updated the Habitat supervisor. The previous version had a memory leak.

## Backward Incompatibilities
-

