## New Features
-

## Improvements
- 3193: To support installations with a lot of backups in S3, bump the elasticsearch gateway timeout from 5 minutes to 10 minutes; also, make the timeout user-configurable. The new config parameters are `ProxyReadTimeout` and `ProxySendTimeout`, and they are under the the ngx config stanza.

## Bug Fixes
- Fixed a bug that caused the project update banner to not be shown on some pages
- Fixed a bug that was causing the project detail page to not be updating correctly

## Backward Incompatibilities
-

