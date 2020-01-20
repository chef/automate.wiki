## New Features

- Point of Reference: Check out our InSpec profiles for the CIS RHEL 8 v1.0.0 benchmark.

## Improvements

- Specific: Filtering by one or more control filters returns Compliance Reports with only the specified controls.

## Bug Fixes

- Less is More: Selecting the last day of the year on the _Compliance Reports_ date filter no longer shows all data for the entire year.
- How Stimulating: You may notice a few fixes for various display issues, which previously required refreshing the web browser for the display to work.
- Only the Guest List: The compliance profiles for CIS Azure Foundations v1.1.0 have a performance fix to control 1.3 that limits the query of AD users to only Guest users.
- Full Report: Exported reports from the _Client Runs_ page now includes full results, and matches the displayed results on the _Client Runs_ page.
- Enforced: You can now select `policy_name` as a filter in _Compliance Reports_ page.
- Dedupe: Adding an `aws-ec2` integration no longer creates duplicate node records as Chef Automate now recognizes nodes already reported by `chef-client`. 

## Beta Features
### Applications

- More API Docs: We added Applications-related [API docs](https://automate.chef.io/docs/api/) for [Service Groups and Services](https://automate.chef.io/docs/api/#tag/service_groups) and for [Service Management](https://automate.chef.io/docs/api/#tag/retention).
- New Option: Filter service groups and services by disconnected status.
- No More Switch: We removed the backend feature flag for the Applications Dashboard.

### Identity and Access Management v2

- Required Conditions: A project now needs to have zero ingest rules and be up-to-date in order to be deleted.
- Better: Fixed a bug that caused errors to display poorly when adding users to teams or adding members to policies.
- Accurate: Experience improved progress percentage calculation for project updates.
- As Is: Underscores no longer change to hyphens when using the UI to create names for teams, tokens, and projects.
- Correct Terminology: IAM-related error messages now use "members" instead of "subjects" to align with [IAM v2](https://automate.chef.io/docs/iam-v2-overview/#members-and-policies).