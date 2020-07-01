## Improvements

- Vroom: Experience improved report ingestion speed!
- When migrating from Chef Automate 1 with a Chef Infra Server to Chef Automate 2 we now migrate the Chef Infra Server configuration along with Chef Infra Server data.
- Application Service Group data lifecycle settings can now be changed in the UI

## Bug Fixes

- No Misdirection: Users no longer redirect to the Event Feed when trying to view the Scans list on a scheduled Scan Job.
- Less Clicks: Chef Automate closes the "no license" pop-up window automatically within a few minutes for all users once a new license is applied, rather than requiring users to manually refresh the browser.
- Fixed some bugs that caused some of the Event Feed filters not to work when filtering by chef server, policy and cookbook.
- Fixed bug that prevented folks from changing an inactive token to active on the token detail pages
- Fixed bug that prevented a control match when using the export functionality in combination with a control tag filter with a key and no value.
