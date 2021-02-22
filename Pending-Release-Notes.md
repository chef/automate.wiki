## New Features
- You can now view Chef Servers in Infrastructure tab ([4638](https://github.com/chef/automate/pull/4638), [4640](https://github.com/chef/automate/pull/4640), [4673](https://github.com/chef/automate/pull/4673), [4675](https://github.com/chef/automate/pull/4675), [4679](https://github.com/chef/automate/pull/4679), [4725](https://github.com/chef/automate/pull/4725)).
> - Add multiple Chef Servers to the infrastructure tab to have a comprehensive view of the Chef managed Infrastructure.
> - Add organizations to each Chef Server.
> - View cookbooks, roles, environments, data bags, clients for each organization.
> - Search and find roles, environments, data bag items and clients in an easy way.  

## Improvements
- Ruby version has been upgraded to Version 2.6 ([4425](https://github.com/chef/automate/pull/4425)).
- The **Settings Page** has been improved to show IDs on the Project list and Role List Pages ([4393](https://github.com/chef/automate/pull/4393)).

## Bug Fixes
- Chef Infra Server now works as expected when data collector is enabled. It works even if Automate server is not running or external automate upstream fails to resolve ([4684](https://github.com/chef/automate/pull/4684)).

## Chef Product Versions

This release uses:
- Chef Habitat version 1.6.181/20201030172917
- Chef Habitat Builder version 8997/20200812161534
- Chef Infra Server version 14.0.65/20201020065137
- Chef InSpec version 4.24.32/20210112215549

