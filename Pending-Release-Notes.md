## New Features
- View your Chef Servers in infrastructure tab. ([4638](https://github.com/chef/automate/pull/4638), [4640](https://github.com/chef/automate/pull/4640), [4673](https://github.com/chef/automate/pull/4673), [4675](https://github.com/chef/automate/pull/4675), [4679](https://github.com/chef/automate/pull/4679), [4725](https://github.com/chef/automate/pull/4725))
> - Add multiple Chef Servers to the infrastructure tab to have a comprehensive view of the Chef managed Infrastructure.
> - Add organizations to each Chef Server.
> - View cookbooks, roles, environments, data bags, clients for each organization.
> - Search and find roles, environments, data bag items and clients in an easy way.  

## Improvements
- Ruby version is upgraded to version 2.6 ([4425](https://github.com/chef/automate/pull/4425))
- Minor UI improvement to show IDs on project list and role list pages in **Settings Page** ([4393](https://github.com/chef/automate/pull/4393))

## Bug Fixes
- When data-collector is enabled, if the Automate server isn't running the chef-automate deployed Chef Infra Server would not start. This change allows for nginx to start even if Automate server isn't running or external automate upstream fails to resolve. ([4684](https://github.com/chef/automate/pull/4684))

## Backward Incompatibilities
- 

## Chef Product Versions

This release uses:
- Chef Habitat version 1.6.181/20201030172917
- Chef Habitat Builder version 8997/20200812161534
- Chef Infra Server version 14.0.65/20201020065137
- Chef InSpec version 4.24.32/20210112215549

