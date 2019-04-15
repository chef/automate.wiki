Upgrading to this version will require migration of the compliance results data to a new format. This migration will support the new features of deep filtering for Compliance and of IAM v2 Beta in Automate.

First, the current day's data will be migrated. In order to protect the data integrity in the system while the current day's results are migrated, the system will be unresponsive in the following ways:

- Compliance APIs and UI will not be responsive. e.g., Compliance page, Scan Jobs, or Asset Store
- Scan jobs and incoming scan reports from audit cookbook or inspec exec will not be processed

The length of this period is solely determined by the amount of data in the current date and the resources allocated to your environment. Once the current day's data is migrated, the system will be responsive again. Then, the historical data will be migrated in the background. We recommend that users manually upgrading do so at 00:01 UTC or shortly after to minimize downtime. Additionally, some performance impact could continue to occur as older data is migrated to the new format, based on your hardware profile and the resources assigned to the various Automate services.

Chef-client runs will not be affected during this migration, and Event Feed, Client Runs, and Settings UI will not be affected.

## New Features

- Zoom and Enhance: New Detail View for Node Manager now available. Navigating to a node manager's detail view will display its status and a list of the nodes that belong to that node manager.

## Improvements

- Easier to ID: Client run exports now include an IP address column.
- R-E-S-P-E-C-T: Compliance suggestions now show results that match with your selected filter.
- Make it Better, Do it Faster: We changed the controls in the CIS Windows Server 2012R2 V2.2.1 compliance profiles to be faster and have less load on domain controller instances.

## Bug Fixes

- Once, Mice, Three Times an Exterminator: Fixed a number of controls in the CIS CentOS 7 v2.2.0 compliance profile:
    - Controls that check home directories now correctly exclude system accounts
    - Controls are now correctly marked as passed when previously marked as skipped in 6.2.10 and 6.2.13
    - Control in 6.2.10 now accounts for symlinks and directories starting with a `.` character
- On Time: The compliance profiles for CIS Windows 2012, 2012R2, and 2016 should now expect a value in seconds for `user lockout duration` rather than minutes.

## Backward Incompatibilities

