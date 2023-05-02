
## Upgrade Journey

Chef lets you choose your **upgrade journey** based on your current version of Chef Automate. You can do all the version upgrades manually.

| Your Current Version | Upgrade To |
| -------------------- | ---------- |
| Any version before 20220329091442| 20220329091442|
| 20220329091442| 3.0.x|
| 3.0.49| 4.x|

See the [Chef Automate 4.x upgrade documentation](https://docs.chef.io/automate/major_upgrade_4.x/) for more information. 

## New Features
- You can now get the status of all the nodes in Automate HA cluster using `chef-automate status summary` command from Automate HA Bastion host. ([#7776](https://github.com/chef/automate/pull/7776))

## Improvements
- Ability to pass Sudo Password using environment variable while running `chef-automate deploy` command in Automate HA Bastion node. ([#7774](https://github.com/chef/automate/pull/7774))
- You can now run `iam` commands from Automate HA bastion node. ([#7695](https://github.com/chef/automate/pull/7695))
- You can now run `license` commands from Automate HA bastion node. ([#7768](https://github.com/chef/automate/pull/7768))
- The `chef-automate cert-rotate` command now rotates checks for new certificates before applying them in the HA nodes ([#7700](https://github.com/chef/automate/pull/7700))
- The deploy command with unique CN for every nodes will deploy OpenSearch nodes with updated list of Domain Names. ([#7771](https://github.com/chef/automate/pull/7771))
- Automate HA deployment command won't show warning or error related to unused or unset terraform variables. ([#7702](https://github.com/chef/automate/pull/7702))
- The `chef-automate backup restore` now shows all the errors properly when invoked from the Automate HA Bastion host. ([#7734](https://github.com/chef/automate/pull/7734))
- The `chef-automate config patch` can now reconfigure the OpenSearch backup location. ([#7744](https://github.com/chef/automate/pull/7744))
- Improved the migration document from Infra Server/Backend to Automate HA. ([#7759](https://github.com/chef/automate/pull/7759))
- Improved the migration document from Automate to Automate HA. ([#7769](https://github.com/chef/automate/pull/7769), [#7786](https://github.com/chef/automate/pull/7786))
- Improved the migration document from A2HA to Automate HA. ([#7790](https://github.com/chef/automate/pull/7790))
- Modified the `default_max_size` config for maximum request size to 4MB for Automate shipped Chef Server. ([#7783](https://github.com/chef/automate/pull/7783))


## Compliance Profile Updates
-

## Bug Fixes
- Fixed the bug to display Node Error log data for failed nodes in the client runs report. ([#7705](https://github.com/chef/automate/pull/7705))
- Fixed the bug which was causing Automate to download zero byte report on export of compliance and client run report for large number of nodes. ([#7707](https://github.com/chef/automate/pull/7707), [#7710](https://github.com/chef/automate/pull/7710))
- Fixed the bug which changes the assigned project of an Automate token on toggling the status ([#7720](https://github.com/chef/automate/pull/7720))
- Fixed the bug to show the client run report for scans older than a day for a node. ([#7724](https://github.com/chef/automate/pull/7724))
- Fixed the bug to apply the `fqdn` passed from the Automate HA Bastion host to the Automate HA frontend nodes during deployment and upgrade. ([#7729](https://github.com/chef/automate/pull/7729))
- Fixed the bug which abruptly stops `gather-logs` when invoked from Automate HA Bastion host. ([#7732](https://github.com/chef/automate/pull/7732))
- Fixed the bug to show proper error message while testing data feed integration using S3. ([#7736](https://github.com/chef/automate/pull/7736))
- Fixed the bug to show chef infra server name in the breadcrumb navigation bar of Infra Server nodes. ([#7737](https://github.com/chef/automate/pull/7737))
- Fixed the bug to list the correct nodes when searched using error suggestions through Client Run reports. ([#7745](https://github.com/chef/automate/pull/7745))
- Fixed the bug to display trend graph of Compliance ingestions for 10 days. ([#7748](https://github.com/chef/automate/pull/7748))
- Fixed the bug to allow multiple edits of notification service settings. ([#7752](https://github.com/chef/automate/pull/7752))
- Fixed the bug to show waived controls in the Compliance reports of a node. ([#7753](https://github.com/chef/automate/pull/7753))
- Fixed the bug to filter events correctly by timeline in the event-feed dashboard. ([#7756](https://github.com/chef/automate/pull/7756))
- Fixed the bug to allow scroll to the top using floating scroll button in the Client Run tab. ([#7791](https://github.com/chef/automate/pull/7791))

## Maintenance
- Updated Elixir version to 1.14.0 for notification service. ([#7784](https://github.com/chef/automate/pull/7784))

## Backward Incompatibilities
-

## Security

### Security Improvements
(examples: new security configurations)
-
### Security Updates
(examples: dependency updates, CVE fixes)
- Updated node package minimist to version 1.2.7 which fixes [CWE-1321](https://cwe.mitre.org/data/definitions/1321.html)
- Updated node package karma to version 1.2.7 which fixes [CVE-2022-2421](https://nvd.nist.gov/vuln/detail/CVE-2022-2421)


## Chef Packaged Product Versions

This release uses:
- Chef Habitat version:
- Chef Habitat Builder version:
- Chef Infra Server version:
- Chef InSpec version:

## Service Versions

This release uses:
- Postgres:
- OpenSearch:
- Nginx:
- Haproxy:

## Supported External Chef Products

This release supports the following external chef products:
- Chef Infra Server version: 14.0.58+
- Chef Inspec version: 4.3.2+
- Chef Infra Client: 17.0.242+
- Chef Habitat: 0.81+

View the [package manifest](https://packages.chef.io/manifests/current/automate/latest_semver.json) for the latest release.

