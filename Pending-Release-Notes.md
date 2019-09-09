## New Features

- New!: Check out the now available compliance profiles for CIS MacOS 10.13 v1.0.0.
- Level Up: Compliance profiles for CIS AWS v1.0.0 now provide both a Level 1 and Level 2 profile, and supersedes the previously released "Foundations" profile, which is no longer available in the Asset Store.

## Improvements

- Solid: Dex, part of Chef Automate's authentication system, now uses a more secure set of TLS ciphers.

## Bug Fixes

- Sorted: Within the compliance reports' _Nodes_ tab, the Platform column now correctly sorts by both platform name and platform version.
- Out of Order: For the CIS Windows 2016 v1.1.0 compliance profile, we fixed a bug where the security policy controls depended on a specific ordering of results when the ordering is not significant.
- In Line: We matched CIS's recommendations by fixing the following compliance profiles:
    - CIS RHEL 7 v2.2.0 compliance profile - fixed the expected result of control 4.1.12 to not expect the option `-S all`
    - CIS Ubuntu 18.04 compliance profile features fixed logic in control 4.1.7
- Render: We corrected the metadata for STIG compliance profiles, so that they use valid SemVer version strings.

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