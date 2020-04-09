## New Features
- In this release, anyone not already on [Identity and Access Management v2](https://automate.chef.io/docs/iam-v2-overview/) (IAM v2) will be **automatically upgraded**. All IAM v1 users, teams, tokens, and policies will be migrated to IAM v2.
    - [API Tokens](https://automate.chef.io/docs/api-tokens/) created in the UI work a bit different in IAM v2. After [creating a token](https://a2-docs-acceptance.cd.chef.co/docs/api-tokens/#creating-api-tokens) it will have zero permissions: it will need to be added to a policy to be given permissions.
    - Creating admin API Tokens from the CLI in IAM v2 uses a new command: `chef-automate iam token create <your token name here> --admin`. The old command will not work.
    - If you had created IAM v1 local team names that contained non-alphanumeric characters (besides hyphens and underscores) those local teams will need to be recreated/re-added to policies to function correctly in IAM v2.
    - Editor and Viewer roles in IAM v2 have changed from using `infra:*` to the more specific `infra:nodeManagers:*` and `infra:nodes:*` and we recommend you to do the same for any custom roles you have created.
- [Data Lifecycle settings](https://automate.chef.io/docs/data-lifecycle/) can now be set directly in the UI!!!
- Waiver information for nodes, profiles, and individual controls is now included on all appropriate views in Compliance Reporting.

## Improvements
- Builder should now be able to authenticate with HA Automate without needing sticky sessions

## Bug Fixes
- Fixed the report buttons on recurring/scheduled scan jobs to correctly filter the reports by job id
- Fixed bug that caused refreshing a page to not filter projects correctly
- Fixed bug that caused Builder backups to not work correctly
- Fixed bug in scheduling time of Scan Jobs
- Totals included with the response for compliance nodes and profiles now ignore the status filter, ensuring that the accurate numbers are always returned.

## Backward Incompatibilities
-

