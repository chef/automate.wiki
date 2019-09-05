## New Features
- The Asset Store now includes compliance profiles for CIS MacOS 10.13 v1.0.0
- The Asset Store now includes compliance profiles for CIS AWS v1.0.0 - this provides both a Level 1 and Level 2 profile and supersedes the previously released "Foundations" profile, which is no longer available in the Asset Store.

## Improvements
-

## Bug Fixes
- The platform column on `compliance/reports/nodes` now correctly sorts by both platform name and platform version.
- Dex, part of Chef Automate's authentication system, now uses a more secure set of TLS ciphers.
- Compliance profile for CIS Windows 2016 v1.1.0 - fixed a bug where controls for security policy depended on a specific ordering of results, when the ordering is not significant.
- Compliance profile for CIS RHEL 7 v2.2.0 - fixed the expected result of control 4.1.12 to not expect the option `-S all`, in line with CIS's recommendation.
- Compliance profile for CIS Ubuntu 18.04 - fixed the logic in control 4.1.7 to match CIS's recommendation. 
- Corrected the metadata for compliance profiles for STIGs so that they use valid semver version strings.

## Backward Incompatibilities
-
