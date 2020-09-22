## New Features
-

## Improvements
- The Go(lang) representation of Automate's external API is now available as a self-contained Go module. Importing packages underneath `github.com/chef/automate/api/external`, you can write type-safe integrations with the Automate API in go. ([#4298](https://github.com/chef/automate/pull/4298))
- Added the ability to filter for all connected services when querying the Automate API for applications service status. ([#4339](https://github.com/chef/automate/pull/4339)) Equivalent UI change coming soon. 
- Added the ability to filter by name when querying the ListSecrets API ([#4341](https://github.com/chef/automate/pull/4341))

## Bug Fixes
-

## Backward Incompatibilities
-

## Chef Product Versions

This release uses:
- Chef Habitat version 1.6.56/20200618202635
- Chef Habitat Builder version 20200812161534
- Chef Infra Server version 14.0.25/20200828081545
- Chef InSpec version 4.23.4/20200909235900

