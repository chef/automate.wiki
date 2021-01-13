## Improvements
- We added a button to make downloading compliance node details easier. ([#4513](https://github.com/chef/automate/pull/4513))

## Compliance Profiles

<span style="padding: 8px; color: white; background-color: #4CAF50;">Added</span>
- Added the community Google Cloud Platform CIS Profile 1.1.0 [inspec-gcp-cis-benchmark](https://github.com/GoogleCloudPlatform/inspec-gcp-cis-benchmark)
- Added CIS Profiles for Windows 2019

## Bug Fixes

- Selecting a specific date from the trend graph on the Compliance Tab loads the compliance data for that day. ([#4536](https://github.com/chef/automate/pull/4536))
- Selecting the pie chart on the Compliance Tab opens the corresponding report.
- Selecting "3 months" or "1 year" from the drop-down on the services sidebar loads data on the trend graph. ([#4489](https://github.com/chef/automate/pull/4489))
- We made the services sidebar easier to navigate by limiting the page-picker to load a maximum of five pages at one time. ([#4508](https://github.com/chef/automate/pull/4508))
- ServiceNow request failures give you a notification. ([#4500](https://github.com/chef/automate/pull/4500))

## Chef Product Versions

This release uses:
- Chef Habitat version 1.6.181/20201030172917
- Chef Habitat Builder version 8997/20200812161534
- Chef Infra Server version 14.0.65/20201020065137
- Chef InSpec version 4.23.4/20200909235900

View the [package manifest](https://packages.chef.io/manifests/current/automate/latest.json) for the latest release.