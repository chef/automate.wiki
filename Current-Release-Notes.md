## Upgrade Impact

ICYMI: If you are upgrading from a version prior to 20190410001346, please read our [Important Compliance Outage Announcement](https://discourse.chef.io/t/important-compliance-outage-information-on-automate-2-april-15th-upgrade/14909).

## New Features

- Expanded Forecast: Test your Azure configuration with API scanning, and scan the nodes in your Azure cloud account with Azure VM scanning. You can also test your Google Cloud Platform nodes with API scanning. 

- Improved Inspection: The _Node Details_ page in Compliance includes the ability to show InSpec version.

## Improvements

- Please Excuse Our Dust: The user menu in the top navigation bar features design consistency and accessibility improvements.

## Bug Fixes

- Refreshing: A node rerun no longer results in a `No ssm plugin found for train` error.
- Analyze This!: Better error handling exists for remote (ssm) scan jobs.
