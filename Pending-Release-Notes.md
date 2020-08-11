## New Features

- Knowledge is Power: Learn more about [Azure AD as a SAML Identity Provider](https://automate.chef.io/docs/saml/#azure-ad). [#4136](https://github.com/chef/automate/pull/4136)
- Weeding: Delete individual services from the _Applications_ dashboard's _Service Groups_ display. [#4079](https://github.com/chef/automate/pull/4079)

## Improvements

- No Matter How Far: Number inputs in _Data Lifecycle_ adjust to show the entire value rather than limiting the display to two digits. [#4121](https://github.com/chef/automate/pull/4121)
- Data Not Found: _Desktop_ dashboard displays an empty state view when no data is available. [#4156](https://github.com/chef/automate/pull/4156)

## Bug Fixes

- Better Option: Creating a project no longer automatically creates local teams. [#4149](https://github.com/chef/automate/pull/4149)
- High Availability: Adds and populates the bookshelf key pair, ensuring communication with the Chef Infra Server sandbox APIs. This is particularly important for bootstrapping HA deploys. [#4161](https://github.com/chef/automate/pull/4161)

## Chef Product Versions

This release uses:

- Chef Habitat version: 1.6.56/20200618202635
- Chef Habitat Builder version: 8929/20200601120044
- Chef Infra Server version: 13.0.47/20200421235032
- Chef InSpec version: 4.22.8/20200804103652

