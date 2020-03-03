## New Features
-

## Improvements
- Lots of new [API Docs](https://automate.chef.io/docs/api/), including: API Tokens, IAM Policies, Scan Jobs, and Node Managers (i.e., Node Integrations)
- Nodes marked as missing in Client Runs will now update their state to "missing" with the Node Manager, meaning that the nodes found at the `api/v0/nodes` endpoint will now reflect the "missing" state.

## Bug Fixes
- IAM v2 users can now add a new data collector token by patching their existing config.
- Resolved issue where export of large amount of client runs would result in invalid JSON.

## Backward Incompatibilities
- We have removed all instances of paths using `/iam/v2beta/`. We are now exclusively using `/iam/v2/` 

