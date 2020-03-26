## New Features
-

## Improvements
- 3193: To support installations with a lot of backups in S3, bump the elasticsearch gateway timeout from 5 minutes to 10 minutes; also, make the timeout user-configurable. The new config parameters are `proxy_read_timeout` and `proxy_send_timeout`, and they are under the `esgateway.v1.sys.ngx.http` config stanza.
- The project update banner now has more appreciation for a multi-user environment. Notifications of pending edits for projects and for project updates in progress are pushed to all users' browsers. 
- Chef Automate has gone all Angular 9, with all the benefits that entails both for development (it helps us deliver cleaner code) and for production (it delivers smaller bundles, making your browser just a bit more peppy).
- The final section of IAM API documentation--covering project rules--is now published on our documentation site.

## Bug Fixes
- Fixed a bug that caused the project update banner to not be shown on some pages
- Fixed a bug that was causing the project detail page to not be updating correctly
- Fixed a bug where the Save button on a variety of IAM details' pages was not disabling in a consistent manner if you returned a value to its original state (so if you have not changed the value, the button was supposed to provide a visual cue to that effect).

## Backward Incompatibilities
-

