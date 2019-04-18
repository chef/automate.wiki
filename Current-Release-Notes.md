## New Features
- Deep filtering is now available under the Compliance page. Users can now view insights from the perspective of a particular profile and upto one of its associated controls. When performing deep filtering, the statuses of the nodes returned will reflect that of the particular profile instead of all the profiles and controls being scanned. This feature is enabled when users filter by a single profile, or a single profile with upto one of its associated control.  

## Improvements
- Skipped profiles under compliance reporting node details got a refresh! You will now see the name of the profile first, bolded, followed by the skip message from InSpec if one exists.

## Bug Fixes
- Resolved an issue where a scan job node read would fail (500) if the credential was deleted. We now return the node object regardless of the state of its associated credentials.
- Resolved an issue where a "Report" button would show up on a completed recurring job. The "Report" button should only appear on the actual scans list for a recurring job.

## Backward Incompatibilities
-

## Notices
If you are upgrading from a version prior to 20190410001346, please take the time to read https://discourse.chef.io/t/important-compliance-outage-information-on-automate-2-april-15th-upgrade/14909.  