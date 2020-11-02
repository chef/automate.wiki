## New Features
-

## Improvements
- The server name will no longer appear in network response headers. Some security scanners flagged this as a security weakness so we cleaned it up. (https://github.com/chef/automate/pull/4397)
- Added some security scanning of our own, checking the code base for weaknesses with the rulesets provided by semgrep (https://github.com/chef/automate/pull/4402, https://github.com/chef/automate/pull/4404)
- Maintenance: updated hugo (https://github.com/chef/automate/pull/4401), swagger-ui (https://github.com/chef/automate/pull/4406), and automate-elasticsearch (https://github.com/chef/automate/pull/4405)

## Bug Fixes
-

## Backward Incompatibilities
-

## Chef Product Versions

This release uses:
- Chef Habitat version 1.6.139/20200824142405
- Chef Habitat Builder version 8997/20200812161534
- Chef Infra Server version 14.0.25/20200828081545
- Chef InSpec version 4.23.4/20200909235900

