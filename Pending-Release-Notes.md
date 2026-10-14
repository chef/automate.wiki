## Chef Automate 4.13.535 Release Notes (Draft)
- Release date: October 22, 2026

## Upgrade Journey

Chef lets you choose your **upgrade journey** based on your current version of Chef Automate. You can do all the version upgrades manually.

| Your Current Version | Upgrade To |
| -------------------- | ---------- |
| Any version before 20220329091442| 20220329091442|
| 20220329091442| 3.0.x|
| 3.0.49| 4.x|

See the [Chef Automate 4.x upgrade documentation](https://docs.chef.io/automate/major_upgrade_4.x/) for more information. 


### New features
- None in this release.

### Improvements
- Upgraded Node.js to 24.21.0 and 22.23.0 to resolve multiple CVEs (CHEF-36808).
- Upgraded libcurl to 8.22.0 (CHEF-35190).
- Updated Chef Infra Server to 15.10.125 (CHEF-37584).
- Updated Nginx to 1.31.4 LTS-2024 (CHEF-37752).
- Bumped the OpenSearch tuxcare patch to 1.0.4.
- Updated the PostgreSQL 13 and PostgreSQL 14 client package versions, and the cs-nginx component packages.
- Rebuilt components on the latest dependency versions: Automate HA cluster-ctl, the load balancer, the local user service and OpenJDK.

### Compliance profile updates
- None in this release.

### Bug fixes
- Fixed OpenSearch flapping by ensuring the openjdk crypto policy directory has the correct permissions (CHEF-28284).
- Fixed escaping of commas in distinguished names so they are valid in TOML (CHEF-22891).
- Rebuilt backup-gateway with the S3 Object Lock fix (CHEF-37621).
- Updated the package cleanup command for Automate HA.
- Fixed a flaky license-control-service test race on  schema_migrations .
- Update the package cleanup command for Automate HA 


### Security
- Security fixes including a SQL injection on an endpoint

#### Security updates
- Bumped the PostgreSQL 13 tuxcare patch to 1.0.1 to fix CVE-2026-6471 (CHEF-38137).
- Bumped the OpenSearch tuxcare patch to 1.0.4 (1.3.20.tuxcare.1.0.4).
- Bumped the  core/ruby3_1  pin to fix rexml CVE-2025-58767 (CHEF-34533).
- The Node.js and libcurl upgrades resolve multiple CVEs (see Improvements).

### Supported framework versions

This release is built on the following framework versions:


## Chef Packaged Product Versions

This release uses:
- Chef Habitat version: 1.6.1243/20241227194506
- Chef Habitat Builder version: 10717/20250805204117
- Chef Infra Server version: 15.10.125
- Chef InSpec version: 5.24.7/20260324170007

## Service Versions

This release uses:
- Postgres: 13.23.tuxcare.1.0.1
- OpenSearch: 1.3.20.tuxcare.1.0.4
- Nginx: 1.31.4
- HAProxy: 2.8.16

## Supported External Chef Products

This release supports the following external chef products:
- Chef Infra Server version: 15.0.9+
- Chef InSpec version: 4.3.2+
- Chef Infra Client: 18.0.155+
- Chef Habitat: 0.81+

View the [package manifest](https://packages.chef.io/manifests/current/automate/latest_semver.json) for the latest release.

