## Improvements

- We made Chef Automate more secure by moving the credentials from your user configuration into a secrets store. ([#4571](https://github.com/chef/automate/pull/4571)):
   * Supports LDAP and MSAD bind passwords in the secret field
   * You can pass secrets as environment variables
   * The terminal output from the `config show` command is secrets-free

## Chef Product Versions

This release uses:
- Chef Habitat version 1.6.181/20201030172917
- Chef Habitat Builder version 8997/20200812161534
- Chef Infra Server version 14.0.65/20201020065137
- Chef InSpec version 4.23.4/20200909235900

View the [package manifest](https://packages.chef.io/manifests/current/automate/latest.json) for the latest release.