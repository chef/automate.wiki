## New Features
- The [Applications tab](https://automate.chef.io/docs/applications-setup/) is now generally available. There will be more information in a blog post about the habitat 1.5 release which is also going out on 27 January.
- [Automate-deployed on-prem Builder](https://automate.chef.io/docs/on-prem-builder/) is available!!

## Improvements
- We improved the 3-dot menu at the end of table rows, so UI pages load much faster now.
- Consistency improvements to user management in the UI.
- We've started adding more information to `chef-automate backup show <backup_id>` to support debugging.
- Modified profiles search endpoint to use 1 for the first page (instead of zero) for consistency with other APIs.

## Bug Fixes
- Fix broken `--patch-config` flag for backup restore. Under most cases, this flag was being ignored and would result in a restore having the exact configuration as the backup.

## Backward Incompatibilities

## Beta Features
### Identity and Access Management v2
- We increased the project limit from 6 to 300
- Fixed bug associated with using the back button after navigating to a user's page from a teams page
- The project filter and project assignment dropdown now have the ability to search for specific projects!
- It's now possible to clear all your project selections at once in the project filter.

