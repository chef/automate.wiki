## Improvements

- Good Times: The Elasticsearch gateway timeout default value increases from 5 minutes to 10 minutes to support installations with frequent backups in Amazon S3. Users also can configure the Elasticsearch gateway timeout value. The new configuration parameters are `proxy_read_timeout` and `proxy_send_timeout` under the `esgateway.v1.sys.ngx.http` configuration stanza.
- That's the Way: The Project Update banner respects a multi-user environment. All users' browsers display pending edit notifications for projects and for project updates in progress.
- Don't Stop 'Til You Get Enough: Check out our expanded [IAM API documentation](https://automate.chef.io/docs/api/#operation/UpdateSelfMixin50)!
- Stayin' Alive: The "Your System is Compliant" banner appears when the scanned infrastructure's status is `waived` on the Compliance _Reports_ page.
- Turn the Beat Around: Failed Compliance Scan Jobs return a more verbose error message.

## Bug Fixes

- Got to Be Real: The Project Update banner shows on all pages consistently.
- Jump to It: The _Project Details_ page updates correctly.
- Second Time Around: The *Save* button on the _IAM detail_ pages disables in a consistent manner when you return a value to its original state.
- Stomp: IP addresses in a Compliance report no longer experience overwriting with incorrect values. 
- Celebration: The region value for an AWS Account scan populates correctly.
