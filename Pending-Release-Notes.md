## New Features
-

## Improvements
- Updated some postgres logic to improve the speed of report ingestion. (https://github.com/chef/automate/pull/3953)
- Internal InSpec version (used for scan jobs) upgraded to 4.20.10

## Bug Fixes
- Fixed bug that caused users to get redirected to the event feed when trying to view the scans list on a scheduled scan job. (https://github.com/chef/automate/pull/3950)
- Either during initial setup of Automate, or if an admin happens to remove the license, all users would see a modal pop-up indicating there is no license. Once a new license was applied, you previously had to refresh your browser for that modal to go away, but now it will notice during a periodic license check and close the modal automatically within a couple minutes. (https://github.com/chef/automate/pull/3949)

## Backward Incompatibilities
-

