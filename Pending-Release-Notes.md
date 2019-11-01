## New Features
- IAM v2 Beta: Now with resource-scoped access! We have added resource-scoped access to the role-based access that was already in Beta. This allows you to create projects; when combined with policies, these projects refine your permissions around ingested client run nodes and compliance nodes, API Tokens, Teams, Roles, and Policies. Users with access to multiple projects can filter their view directly in the top navigation. Check out the updated [IAM v2 user guide](https://automate.chef.io/docs/iam-v2-guide/) to get started with our new features.

## Improvements
- Added the ability to filter by empty control tag value by requesting values with an empty string (api only for now, ui work coming soon).

## Bug Fixes
- Refs on controls are now being read in correctly in elasticsearch and included on the full compliance report. Refs should be objects with a "ref" key/value and a "uri" or "url" key/value. Anything not adhering to these standards will be ignored.
- Resolved issue on the client runs node history where all runs were listed as "a few seconds ago". This field represents the duration of the run and has been updated to make that clear.

## Backward Incompatibilities
-
