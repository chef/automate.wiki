## New Features
- On API Token creation you can now also assign the token to a policy
- Users can now validate the integrity of Habitat Builder snapshots that utilize a shared repository. `chef-automate backup integrity` now supports several sub-commands to run validation checks and show validation status for snapshots.  

## Improvements
- Small improvements to improve the Apply Changes button in the global projects filter
- Data Feed UI consistency improvements
- [IAM Actions](https://automate.chef.io/docs/iam-actions/) are now documented
- Format of profiles defined when creating a scan job will now be validated (version must be included, and scan job requests without a profile version defined will be rejected).
- Upgraded Automate's InSpec to be 4.18.108
- Added a field to the GetNodes ConfigMgmt API: "created_at", to let the user know when the node first reported into Automate.
- All Chef Automate services have rebuilt against new core Habitat plans.
- Habitat has been upgraded to version 1.6.0.

## Bug Fixes
- Fixed the breadcrumb link on compliance report detail pages to maintain filters
- Examples and paths are now correct in the [API Docs](https://automate.chef.io/docs/api/)
- SSM job functionality (used for aws-ec2 and azure-vm integration node scanning) has been fixed.  
- Automate will now reject reports when there are too many messages in the buffer at the ingestion level. Buffer size is configurable via config.
```
[compliance.v1.sys.service]
message_buffer_size = 200
[ingest.v1.sys.service]
message_buffer_size = 200
```
- Compliance and ingest services will no longer crash if they fail to contact authz when ingesting
- The ElasticSearch sidecar service no longer double-validates snapshot repositories during backups.
- ElasticSearch now configures the replica count, default refresh interval, and max shards per node at startup.

## Backward Incompatibilities
-

