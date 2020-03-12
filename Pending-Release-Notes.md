## New Features
-

## Improvements
- Nodes that are deleted from the Chef Client Runs page (via UI or job scheduler) will update will be deleted from the Node Manager.
- When fetching a single compliance node report, we will now observe the end time sent in with the request, speeding up these API calls. The Compliance Report IDs endpoint has also been modified to return a end date along with the IDs of the reports.
- Downloaded InSpec reports that had waivers applied to the InSpec execution will now display that waiver data on the downloaded report.
- Project updates will report the time to completion sooner 


## Bug Fixes
- Fixed a bug that caused Editors and Viewers to not be able to see Scan Jobs
- Fixed a bug where backup deletes would fail because Elasticsearch only allows one to be deleted at a time
- Reduced resources used for a project update by Elasticsearch
## Backward Incompatibilities
-

