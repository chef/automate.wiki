## Announcements
- This release includes a migration of Chef Server Actions (changes made to a Chef Server) for the Event Feed dashboard, folks with more than 30,000 actions will have Ingest Service downtime during the migration.

## New Features
- [Azure AD as a SAML Identity Provider](https://automate.chef.io/docs/saml/#azure-ad) is now supported and documented [#4136](https://github.com/chef/automate/pull/4136) [#2887](https://github.com/chef/automate/issues/2887)
- Application services can now be individually deleted from the Application service groups page [#4079](https://github.com/chef/automate/pull/4079) [#1192](https://github.com/chef/automate/issues/1192)
- New API to download event feed data in JSON or CSV format.(https://github.com/chef/automate/pull/4181)

## Improvements
- Data Lifecycle inputs now adjust to the length of the value, so the information is no longer hidden [#4121](https://github.com/chef/automate/pull/4121) [#4040](https://github.com/chef/automate/issues/4040)
- Added API Documentation for profile download and upload (https://github.com/chef/automate/pull/4159)
- Desktop Dashboard now has an empty state view (https://github.com/chef/automate/pull/4156)
- Event feed JSON output now includes the value for the chef server and organization associated with the event when applicable. (https://github.com/chef/automate/pull/4181)

## Bug Fixes
- We have removed the ability to automatically create local teams when creating a project [#4149](https://github.com/chef/automate/pull/4149)
- Add bookshelf key pair to bootstrap bundle for HA deploys. This is needed for the Chef Server sandbox APIs to work correctly [#4161](https://github.com/chef/automate/pull/4161)

## Backward Incompatibilities
-

## Chef Product Versions

This release uses:
- Chef Habitat version
- Chef Habitat Builder version
- Chef Infra Server version
- Chef InSpec version

