## New Features

- Fresh: Use the now available compliance profiles for STIG updates:
    - RHEL 7 V2R6
    - RHEL 6 V1R26
    - Windows 2012 and 2012R2 Member Server V2R18
    - Windows 2016 V1R12

## Improvements

- Enhanced: The compliance profiles for CIS RHEL 8 include a number of improvements for logical correctness and readability.
- Elective: Chef Habitat Builder may be deployed with only Chef Automate Authorization services rather all of Chef Automate.

## Bug Fixes

- Better: Elasticsearch clusters managed externally to Chef Automate can now use Amazon S3 snapshots to successfully run back-ups.
- Consistency: When users modify their display names, the display name updates in the User Menu.
- Direct Effect: Deleting a project will be reflected immediately in the global project filter.

## Known Issues and Workarounds

- Alert!: If you use Chrome 80.0.3987.87 and experience problems with modal windows, navigate to a different page in Chef Automate, and then return the original page, which should resolve the issue. This modal window issue also affects our [API Documentation](https://automate.chef.io/docs/api), which should resolve by refreshing the page. We will have this issue fixed in the next release of Chef Automate. 
