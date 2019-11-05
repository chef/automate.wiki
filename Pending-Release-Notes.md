## New Features
-

## Improvements
- The default worker count for scan job workers will now be calculated based on available CPU. The default will now be numCPUs + 2 (min: 2, max:10), where it was previously 10 unless user-configured.

## Bug Fixes
- 

## Backward Incompatibilities
-

## Beta Updates
### IAM v2
- 

### Applications
- Resolved bug where disconnected services were not reconnecting despite sending a new health check message.