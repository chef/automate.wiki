## New Features
- InSpec profiles for the CIS RHEL 8 v1.0.0 benchmark are now available.

## Improvements
- Version Catch-ups: Third-party packages used in the UI have been brought up-to-date as much as possible (exceptions are noted in the component's readme). Also, the version of node.js itself has been updated from v10 to v12.
- Specifying multiple control filters on compliance reporting export returns only those controls.


## Bug Fixes
- Fixed a bug that caused selecting the last day of the year on the date filter on the compliance reports page to show all data for the entire year
- Found and fixed a couple minor errors on the browser console (mostly harmless, at most having needed an extra browser refresh previously).
 - The compliance profiles for CIS Azure Foundations v1.1.0 have a performance fix to control 1.3 that limits the query of AD users to only Guest users.
 - Resolved issue where exporting reports from client runs returned [only partial results](https://github.com/chef/automate/issues/2284).
 - Resolved issue where filtering by policy_name in compliance reporting did not apply the filter.
 - Resolved issue where adding an aws-ec2 integration created duplicate node records under the nodes api when chef-client was running on those nodes and reporting in to Automate.


## Backward Incompatibilities
-

## Beta Features
### Applications
- We added applications related [API docs](https://automate.chef.io/docs/api/) for [Service Groups and Services](https://automate.chef.io/docs/api/#tag/service_groups) and for [Service Management](https://automate.chef.io/docs/api/#tag/retention)
- Filter service groups and services by disconnected status.
- Removed backend feature flag.

### Identity and Access Management v2
- A project now needs to have zero ingest rules and be up-to-date in order to be deleted
- Fixed a bug that caused errors to be displayed poorly when adding users to teams and when adding members to policies
- Improvements to the accuracy of project update progress percentage
- Underscores are no longer changed to hyphens when creating teams, tokens, and projects using the UI
- IAM related error messages now use "members" instead of "subjects" to align with [IAM v2](https://automate.chef.io/docs/iam-v2-overview/#members-and-policies)