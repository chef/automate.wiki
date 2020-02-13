## New Features
-

## Improvements
- Access Management projects can now be updated from any page, and a progress banner is also shown on every page whenever an update is in progress.
- Backups for Builder Habitat hartifacts are now incremental. Only hartifacts that do not exist in the backup repository will be copied over.
- Applications data will now be backed up like the rest of the data in Automate. 
- Compliance reporting control list items that have been waived now have waiver data included at the API level.


## Bug Fixes
- Chrome 80 related bugs in Automate and in the Automate API Documentation have been resolved.
- Fixed an issue that resulted in incompatible profiles when migrating A1 to A2.
- [2688][docs] Be more explicit about how Automate interacts with proxy environment variables during deployment.
- Fix goroutine/memory leak 
- CCRs with no `entity_uuid` field will now be rejected, as this prevents ingestion of the report (https://github.com/chef/automate/pull/2826)
- Profiles that no longer pass InSpec check will now be skipped in the migration from Automate 1->2, allowing the migration to complete instead of fail (https://github.com/chef/automate/pull/2827).

## Backward Incompatibilities
-

