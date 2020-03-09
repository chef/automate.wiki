## Improvements

- Reference Section: Explore lots of new [API Docs](https://automate.chef.io/docs/api/), which include API Tokens, IAM Policies, Scan Jobs, and Node Managers.
- Ripple Effect: Mark nodes as _Missing_ on the _Chef Client Runs_ page, and their state will update to _Missing_ with the Node Manager and for nodes found at the `api/v0/nodes` endpoint.

## Bug Fixes

- New Fix: IAM v2 users can now add a new data collector token when patching their existing configuration. 
- Clear: We resolved an issue where a large Chef Client Runs export would result in invalid JSON.

## Backward Incompatibilities

- Permanent Change: We removed all instances of `/iam/v2beta/` in paths. We now exclusively use `/iam/v2/`.
