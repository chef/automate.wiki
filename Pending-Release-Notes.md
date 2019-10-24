## New Features
- New API endpoint to download historical reports for a client runs node: `curl --insecure -H "api-token: token-val" https://a2-url/api/v0/cfgmgmt/reports/export -d '{"output_type":"json","node_id":"68656f04-c3d6-4fd7-ab9d-cf46b55587ae"}'`. Respects time filters.

## Improvements
- _Client Run_ filter suggestions now display names with accurate casing.
- Controls tab in compliance reporting now has the total amount of controls in the tab header

## Bug Fixes
- Fixed a bug that caused some displays of local time to be labeled as UTC, now those correctly display UTC time. 
- Fixed a bug that caused _Client Run_ nodes to not display their attributes.

## Backward Incompatibilities
-
