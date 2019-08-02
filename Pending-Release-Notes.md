## Upgrade Impact

ICYMI: If you are upgrading from a version prior to 20190410001346, please read our [Important Compliance Outage Announcement](https://discourse.chef.io/t/important-compliance-outage-information-on-automate-2-april-15th-upgrade/14909).

## New Features
- Login with SAML: you can now configure the _name ID format_ to use. When left untouched, it still defaults to `urn:oasis:names:tc:SAML:2.0:nameid-format:persistent`. Please consult the documentation for the list of accepted values.
* The following compliance profiles are now available:
  * CIS Apple OSX 10.12, v1.0.0
  * CIS Apple OSX 10.11, v1.1.0
  * CIS Apple OSX 10.10, v1.2.0
  * CIS Apple OSX 10.9, v1.3.0
  * CIS Apple OSX 10.8, v1.3.0
  * CIS Apple OSX 10.6, v1.0.0
  * CIS Apple OSX 10.5, v1.1.0
  * CIS Ubuntu 18.04 LTS, v1.0.0

## Improvements
- We've removed the shadows from the top-navigation and the left-navigation to make using Automate a little bit easier on your eyes.
- Updated the Automate version of InSpec to 4.7.18.
- Increased the maximum number of suggestions on the Compliance page’s search bar to 100.
- Improvements made to how local users are filtered in the following Windows profiles:
  * CIS Microsoft Windows Server 2016, v1.1.0
  * CIS Microsoft Windows Server 2016, v1.0.0
  * CIS Microsoft Windows Server 2012, v2.0.1
  * CIS Microsoft Windows Server 2012 R2, v2.3.0
  * CIS Microsoft Windows Server 2012 R2, v2.2.1
  * STIG Microsoft Windows Server 2016, v001.009
  * STIG Microsoft Windows Server 2016, v001.006

## Bug Fixes
- Fixed the problem where the Compliance page’s search bar was missing some suggested values.
- Fixed a bug where notifications were not being sent for some custom InSpec profiles.
- Turned off browser form autocompletion for both the Client Runs and Compliance pages’ search bars—preventing that annoying box from showing up while entering a filter.

## Backward Incompatibilities
-



