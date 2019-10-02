## New Features
- Compliance reporting now saves the selected filters in the url - meaning you can now share a copied url from compliance reporting and ALL THE FILTERS WILL BE APPLIED! (https://github.com/chef/automate/pull/1268)
- You can now use the trend graph in compliance reporting to select a date for the calendar filter. Simply find the date you're interested in on the trend graph, click, and watch the page update with the new date filter!
- Compliance reporting bubble graphs are now interactive! Click on one of the bubbles to apply the desired filter.
- Filter by control tag in the compliance reporting ui. This is new functionality and we are still working out some small bugs, so please be patient! We're working on some improvements now.
- New endpoint to list controls in compliance reporting: `a2-url/compliance/reporting/controls`
- Compliance includes new profiles:
  - CIS Apple MacOS 10.13 v1.0.0
  - STIG Windows Server 2019 V1R1

## Improvements
- Entering an invalid url will now redirect users to the event feed page, bringing consistency to our landing page.
- API support for filtering by controls tags as well as getting suggestions on control tags.
- Compliance reporting search bar has been updated to use "Chef Organization" and "Chef Tag" where it was previously "Organization" and "Chef Tags", done for consistency with client runs search bar.
- When deleting a node credential, a confirmation dialog box will now appear before executing the delete query.

## Bug Fixes
- Chef tags are now exported in the client runs json export! (https://github.com/chef/automate/pull/1578)
- Fixed a bug that caused the Client Runs Run History panel to close when filtering by date.
- Fixed several controls in the CIS Windows Server 2016 v1.1.0 compliance profile where REG_MULTI_SZ registry keys were not being correctly tested.
- Fixed a bug where stale user membership data was loaded briefly on the team details page
- Fixed an issue where long profile titles and descriptions would be partially covered by action buttons.
- Fixed an issue where clicking on a date in the previous or next month on the calendar widget on compliance reporting incorrectly selected that date in the currently selected month. 

## Backward Incompatibilities
-
