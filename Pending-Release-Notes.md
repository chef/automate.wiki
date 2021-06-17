## New Features
- You can check and update the attributes of the nodes from Chef Infra Server. Navigate to the attributes tab: Infrastructure > Chef Infra Server > Server Name > Organization > Nodes. ([#5194](https://github.com/chef/automate/pull/5194))

## Improvements
- Disabled the ability of editing of Roles of Environment other then _Default. ([#5201](https://github.com/chef/automate/pull/5201))
- Added spinner to every delete operation performed in Chef Infra Server ([#5234](https://github.com/chef/automate/pull/5234))

## Compliance Profile Updates
- Compliance profiles are updated to version 1.0.0/20210605110738, which includes the following profiles ([#5195](https://github.com/chef/automate/pull/5195)):
> Tomcat8 V1.1.0 - Bug Fix (Fixed Nokogiri dependency )
>
> CIS sles15 v1.0.0 - Optimisation and code clean  
>
> CIS Mssql server 2017 V1.2.0

## Bug Fixes
- Fix to redirect user to the correct page while adding node credential from the Scan Job tab in Compliance page. ([#5009](https://github.com/chef/automate/pull/5009))
- The Chef Environment Attributes capitalization has been fixed ([#5205](https://github.com/chef/automate/pull/5205))


## Maintenance
- Chef Infra Server is updated from 14.1.0 to 14.4.4 which has the following changes ([#5213](https://github.com/chef/automate/pull/5213)):
  - Error pages no longer display the running version of OpenResty
  - The opscode user which runs Chef Infra Server is no longer configured with an interactive shell.
  - Reindexing will now gracefully fail if there is not 2.2x the current ElasticSearch data available on disk before attempting the reindex
  - The HTTP Strict-Transport-Security (HSTS) max-age value for the default Chef Infra Server website can now be configured. Set the new node['private_chef']['nginx']['hsts_max_age'] to define the time in seconds the browser should remember that a site is only to be accessed using HTTPS. This configuration defaults to 31536000 (1 year) and accepts a maximum value of 63072000 (2 years).
  - The Bifrost service was previously exposed externally on port 9683. This service is no longer required externally and is now only exposed to the local system to improve security.
  - Chef Infra Server now defaults to supporting only TLS 1.2 for API communication. This new default may require upgrading older releases of Chef Infra Client, which do not support TLS 1.2. On Linux/Unix/macOS systems TLS 1.2 is supported in Chef Infra Client 10.16.4 and later. On Windows systems, TLS 1.2 is supported on Chef Infra Client 12.8 or later.

## Backward Incompatibilities
-

## Chef Product Versions

This release uses:
- Chef Habitat version: 1.6.181/20201030172917
- Chef Habitat Builder version: 8997/20200812161534
- Chef Infra Server version: 14.4.4/20210520120637
- Chef InSpec version: 4.24.32/20210112215549

## Service Versions

This release uses:
- Postgres: 9.6.11
- ElasticSearch: 6.8.14
- Nginx: 1.19.2
- Haproxy: 2.2.2

View the [package manifest](https://packages.chef.io/manifests/current/automate/latest.json) for the latest release.

