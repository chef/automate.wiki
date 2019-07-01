## Upgrade Impact

ICYMI: If you are upgrading from a version prior to 20190410001346, please read our [Important Compliance Outage Announcement](https://discourse.chef.io/t/important-compliance-outage-information-on-automate-2-april-15th-upgrade/14909).

## New Features
-

## Improvements
- Client runs CSV export now includes the error message for failed runs.
- Compliance wildcard search is now case-insensitive
- JSON export for compliance is now properly formatted JSON
- Compliance export endpoint now respects start time
- New endpoint: /compliance/reporting/report-ids that returns a list of report ids given a set of filters, and is NOT limited by the 10k ES pagination issue 
- Appending `?pretty` to most API endpoints now gives you a pretty-printed JSON response
- Search and filter by InSpec Version in compliance reporting searchbar

## Bug Fixes
- Resolved issue where notifications for client run failures incorrectly identified failing cookbook when using 'ignore_failure' property (https://github.com/chef/automate/issues/529)
- Resolved issue where users logging in using SAML had been kicked out after 1 minute.
- Resolved issue where editing tags on one node added via bulk add resulted in other nodes' tags being modified (https://github.com/chef/automate/issues/600)

## Backward Incompatibilities
-
