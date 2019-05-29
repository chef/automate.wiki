## Upgrade Impact

ICYMI: If you are upgrading from a version prior to 20190410001346, please read our [Important Compliance Outage Announcement](https://discourse.chef.io/t/important-compliance-outage-information-on-automate-2-april-15th-upgrade/14909).

## New Features
- New API support: upon ingestion of a report from Chef Infra or Chef InSpec, we are now sending metadata information about the node and status of the report to the `nodes` API. This means you can now make API calls to the `api/v0/nodes/search` endpoint to find out which of your nodes passed their penultimate scan and failed the most recent one. The same can be done for the ccr status, and filters can be combined. See the docs under "Nodes" for more information and examples.
- New search support: You can now search and filter your client runs nodes by common error message! What a great way to help you understand which nodes are failing in the same way!

## Improvements
- Same _Event Feed_, now with larger text sizes for better readability
- Same Compliance pages, now all under _Compliance_ in the top nav.
    - Compliance reports: compliance/reports
    - Compliance scan jobs: compliance/scan-jobs
    - Compliance profiles: compliance/profiles
- New nodes can now be added directly from the _Automate_ Node Integration
- You can now specify to only send ServiceNow InSpec scan failure notifications for critical control failures
- You can now filter nodes for a scan job using multiple tag key/value selections (the tag filters are ORd together)
- Improved error handling for scan jobs: if a report is too large to be ingested, we will now fail the job and pass the error message up
- Client runs now has filtered suggestions. This means if you enter one filter in the client runs ui, the next filters available to you will only be filters that are applicable given the first one.

## Bug Fixes
- Resolved issue in client runs searchbar where wildcard filters of the same type were not being treated as 'OR' filters

## Backward Incompatibilities
-
