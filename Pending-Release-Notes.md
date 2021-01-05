## Improvements

- Filter service instances in the Applications Dashboard by their connected or disconnected status. ([#4452](https://github.com/chef/automate/pull/4452))
- Visualize waived nodes and controls in the _Reports_ Overview graphs. ([#4456](https://github.com/chef/automate/pull/4456))
- The _Event Feed_ displays the Policyfile cookbook names in updates. ([#4469](https://github.com/chef/automate/pull/4469))
- Dynamically resolve externally deployed ElasticSearch and PostgreSQL hostnames using resolvers/Dynamic Name Servers. ([#4454](https://github.com/chef/automate/pull/4454), [#4486](https://github.com/chef/automate/pull/4486), and [#4502](https://github.com/chef/automate/pull/4502))

## Compliance Profiles
- Added the community Google Cloud Platform CIS Profile 1.1.0 [inspec-gcp-cis-benchmark](https://github.com/GoogleCloudPlatform/inspec-gcp-cis-benchmark)
- Added CIS Profiles for Windows 2019

## Bug Fixes

- The log message displays an error instead of a warning when all Elasticsearch publishers are full. ([#4443](https://github.com/chef/automate/pull/4443))

## Chef Product Versions

This release uses:
- Chef Habitat version 1.6.181/20201030172917
- Chef Habitat Builder version 8997/20200812161534
- Chef Infra Server version 14.0.65/20201020065137
- Chef InSpec version 4.23.4/20200909235900

