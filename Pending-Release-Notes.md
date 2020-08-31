## New Features

- Moving Day: The Chef Automate documentation has a new URL -- [docs.chef.io/automate](https://docs.chef.io/automate) -- and the same design as the rest of our Chef documentation. You can still make pull requests for documentation changes in the Chef Automate repository, but the documentation directory has changed to `github.com/chef/automate/components/docs-chef-io`. 
- Builder: RBAC implementation see: https://forums.habitat.sh/t/rbac-in-builder-saas/1343

## Improvements
- Builder: You no longer have to be authenticated via the UI to be able to see public packages under a public origin. [$4269[(https://github.com/chef/automate/pull/4269)

- The Chef Server included with Automate now supports a wider range of TLS certificates when configured to send data collector data to an external Automate server. [#4279](https://github.com/chef/automate/pull/4279)

## Bug Fixes

- data-feed-service moved from port 14001 to 10501 [#4171](https://github.com/chef/automate/pull/4271)

## Backward Incompatibilities

-

## Chef Product Versions

This release uses:
- Chef Habitat version 1.6.56/20200618202635
- Chef Habitat Builder API version 20200827185135
- Chef Infra Server version 14.0.25/20200828081545
- Chef InSpec version 4.22.8/20200804103652