## New Features

- Compliance Reports now saves the selected filters in the URL, which means a copied URL from Compliance Reports will reflect your applied filters!
- Time Scale: You can now use the trend graph in Compliance Reports to select a date for the calendar filter. Simply find the preferred date on the trend graph, click, and watch the page update with the new date filter!
- Try It Out: The Compliance Reports bubble graphs are now interactive! Click on one of the bubbles to apply the desired filter to the report.
- Sorted: You can now filter by control tag in the Compliance Reports UI! We appreciate your patience with this new functionality as we continue to squash some small bugs.
- A new API endpoint is available for listing controls in compliance reporting with `a2-url/compliance/reporting/controls`
- More!: Check out our new compliance profiles:
    - CIS Apple MacOS 10.13 v1.0.0
    - STIG Windows Server 2019 V1R1

## Improvements

- Consistency: Entering an invalid url will now redirect users to the _Event Feed_ page.
- API This: We expanded API support for filtering by control tags, as well as for getting suggestions on control tags when searching.
- New, Yet the Same: The Compliance Reports search bar has been updated to use "Chef Organization" and "Chef Tag" instead of "Organization" and "Chef Tags," which is consistent with the _Client Runs_ search bar.
- Are You Sure?: When deleting a node credential, a confirmation dialog box will now appear before executing the delete query.

## Bug Fixes

- : Chef tags are now exported in the Client Runs JSON export!
- Ancient History: The Client Runs Run History panel no longer closes when filtering by date.
- Fixed several controls in the CIS Windows Server 2016 v1.1.0 compliance profile where REG_MULTI_SZ registry keys were not being correctly tested.
- Squashed: Resolved a bug where stale user membership data would load briefly on the _Team Details_ page.
- Fixed an issue where long profile titles and descriptions would be partially covered by action buttons.
- Fixed an issue in Compliance Reports where clicking on a day in the previous or next month on the calendar widget incorrectly selected that day in the currently selected month. 
