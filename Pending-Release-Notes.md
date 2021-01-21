## New Features
-

## Improvements
- Secure the credentials/secrets passed via user configuration ([#4571](https://github.com/chef/automate/pull/4571)):
   * The secrets configured in the configuration is no more kept in the plain text file. The ldap/msad bind password are currently the only supported secret fields.
   * The secrets can be passed as environmental variable instead in the configuration file.
   * The _config show_ command is not going to show the secrets in the 
- Minor UI clean ups ([#4593](https://github.com/chef/automate/pull/4593)):
   * Make all _createForm_ functions as private
   * Make access for all _ngOnDestroy_ functions as default 
- Minor backend clean ups ([#4594](https://github.com/chef/automate/pull/4594), [#4596](https://github.com/chef/automate/pull/4596), [#4597](https://github.com/chef/automate/pull/4597))
   * Improving _semgrep_ integrations to build pipeline

## Bug Fixes
- Fixed documentation for postgres/elasticsearch dns resolver config examples 

## Backward Incompatibilities
-

## Chef Product Versions

This release uses:
- Chef Habitat version 1.6.181/20201030172917
- Chef Habitat Builder version 8997/20200812161534
- Chef Infra Server version 14.0.65/20201020065137
- Chef InSpec version 4.23.4/20200909235900

