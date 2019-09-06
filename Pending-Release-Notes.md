## New Features
- Compliance profiles now include CIS MacOS 10.13 v1.0.0
- Compliance profiles now include CIS AWS v1.0.0 - this provides both a Level 1 and Level 2 profile and supersedes the previously released "Foundations" profile, which is no longer available in the Asset Store.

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
- The `data-lifecycle-service` has been removed and data retention is now configured on a per-service and per-policy basis though remote procedure calls to individual services. During the upgrade, any configured service retention settings will be migrated. After the upgrade has completed, configuration of data retention with `chef-automate config` is no longer supported. See the [data retention documentation for more information](https://automate.chef.io/docs/configuration/#data-retention) on configuring retention policies. After upgrade, the following configuration keys will not be accepted:
```toml
[compliance.v1.sys.retention]
  compliance_report_days = 1
[event_feed_service.v1.sys.service]
  purge_event_feed_after_days = 1
[ingest.v1.sys.service]
  purge_converge_history_after_days = 1
  purge_actions_after_days = 1
[data_lifecycle]
```