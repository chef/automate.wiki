## Upgrade Impact

ICYMI: If you are upgrading from a version prior to 20190410001346, please read our [Important Compliance Outage Announcement](https://discourse.chef.io/t/important-compliance-outage-information-on-automate-2-april-15th-upgrade/14909).

## New Features
- Login with SAML: you can now configure the _name ID format_ to use. When left untouched, it still defaults to `urn:oasis:names:tc:SAML:2.0:nameid-format:persistent`. Please consult the documentation for the list of accepted values.

## Improvements
- We've removed the shadows from the top-navigation and the left-navigation to make using Automate a little bit easier on your eyes.
- Updated the Automate version of InSpec to 4.7.18.
- Increased the maximum number of suggestions on the Compliance page’s search bar to 100.

## Bug Fixes
- Fixed the problem where the Compliance page’s search bar was missing some suggested values.
- Fixed a bug where notifications were not being sent for some custom InSpec profiles.
- Turned off browser form autocompletion for both the Client Runs and Compliance pages’ search bars—preventing that annoying box from showing up while entering a filter.

## Backward Incompatibilities
-
