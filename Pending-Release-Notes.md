## Improvements

- Independent: The Go representation of Chef Automate's external API is now available as a self-contained Go module. Write type-safe integrations with the Chef Automate API in Go when importing packages underneath `github.com/chef/automate/api/external`. ([#4298](https://github.com/chef/automate/pull/4298))
- Status?: Filter for all connected Applications services when querying the Chef Automate API. ([#4339](https://github.com/chef/automate/pull/4339))
- A Better List: Filter secrets by name when querying the Chef Automate API. ([#4341](https://github.com/chef/automate/pull/4341))

## Bug Fixes

- No Foul: Fixed a bug where a harmless browser console error appeared if you had any pending project edits and viewed _Project Details_ for any project. ([#4362](https://github.com/chef/automate/pull/4362))
- Unobstructed View: _Add User_ and _Cancel_ correctly appear separate from a full list of users when adding users to a local team in the browser. ([#4361](https://github.com/chef/automate/pull/4361))

## Chef Product Versions

This release uses:

- Chef Habitat version 1.6.56/20200618202635
- Chef Habitat Builder version 20200812161534
- Chef Infra Server version 14.0.25/20200828081545
- Chef InSpec version 4.23.4/20200909235900

