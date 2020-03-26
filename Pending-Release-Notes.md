## New Features
-

## Improvements
- 3193: To support installations with a lot of backups in S3, bump the elasticsearch gateway timeout from 5 minutes to 10 minutes; also, make the timeout user-configurable. The new config parameters are `proxy_read_timeout` and `proxy_send_timeout`, and they are under the `esgateway.v1.sys.ngx.http` config stanza.

## Bug Fixes
- Fixed a bug that caused the project update banner to not be shown on some pages
- Fixed a bug that was causing the project detail page to not be updating correctly

## Backward Incompatibilities
-

