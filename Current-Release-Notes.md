To support upcoming features in Automate (control filtering in Scan jobs and IAM v2 Beta), there will be a migration of the data for compliance results to a new format.  

For most users, this migration will happen quickly and in the background. However if the system has tens of gigabytes of compliance results for the current day the migration may take hours.
 
While the current date's results are being migrated, the system will be unresponsive in the following ways:
 
* Compliance APIs and UI will not be responsive
* Scan jobs and incoming scan reports (from audit cookbook or inspec exec) will not be processed
 
Once the current day's data is migrated, the system will be responsive again. At this point the historical data will be migrated in the background. During this time, the results for previous days may appear inconsistent. We expect this process to complete at a rate of about 6 GB of index data per hour.

## New Features
-

## Improvements
-

## Bug Fixes
-

## Backward Incompatibilities
-
