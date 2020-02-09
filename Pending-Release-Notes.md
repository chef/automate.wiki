## New Features
- Compliance profiles for STIG updates are now available
  - RHEL 7 V2R6
  - RHEL 6 V1R26
  - Windows 2012 and 2012R2 Member Server V2R18
  - Windows 2016 V1R12

## Improvements
- Go binaries rebuilt with go 1.13.7
- External ElasticSearch clusters can now snapshot to S3
- Chef Habitat Builder can now be deployed without the entire Chef Automate stack
- The compliance profiles for CIS RHEL 8 received a number of improvements for logical correctness and readability.

## Bug Fixes
- When users change their display names it will not be correctly reflected in the user menu without requiring a sign out/sign in.
- After deleting a project, it will be reflected right away in the project filter.

## Backward Incompatibilities
-

## Known Issues and Workarounds
- Folks who are using Chrome 80.0.3987.87 and experience issues with modals should navigate to a different page in Automate and then return and the issues should resolve themselves, we will have this fixed in the next release of Automate. This issue is also affecting our [API Documentation](https://automate.chef.io/docs/api) if you notice issues refreshing the page should resolve them.