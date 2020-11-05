## Improvements

- The server name will no longer appear in network response headers. Some security scanners flagged this as a security weakness so we cleaned it up. ([#4397](https://github.com/chef/automate/pull/4397))
- Added some security scanning of our own, checking the code base for weaknesses with the rulesets provided by Semgrep. ([#4402](https://github.com/chef/automate/pull/4402)), ([#4404](https://github.com/chef/automate/pull/4404))

## Chef Product Versions

This release uses:
- Chef Habitat version 1.6.139/20200824142405
- Chef Habitat Builder version 8997/20200812161534
- Chef Infra Server version 14.0.25/20200828081545
- Chef InSpec version 4.23.4/20200909235900

