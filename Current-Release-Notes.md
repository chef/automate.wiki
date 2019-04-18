## New Features
- Deep filtering is now available under the Compliance page. Users can now view insights from the perspective of a particular profile and upto one of its associated controls. When performing deep filtering, the statuses of the nodes returned will reflect that of the particular profile instead of all the profiles and controls being scanned. This feature is enabled when users filter by a single profile, or a single profile with upto one of its associated control.  
- Compliance profiles for CIS Windows Server 2016 v1.1.0, L1 & L2 for Domain Controller and Member Server are now available in the Asset Store. In addition to the standard Level 1 and Level 2 profiles, we also include CIS's newly defined Next Generation Windows Security profiles. CIS intend this to be an optional compliance standard to be used in addition to Level 1 or Level 2.

## Improvements
- Skipped profiles under compliance reporting node details got a refresh! You will now see the name of the profile first, bolded, followed by the skip message from InSpec if one exists.

## Bug Fixes
- Resolved an issue where a scan job node read would fail (500) if the credential was deleted. We now return the node object regardless of the state of its associated credentials.
- Resolved an issue where a "Report" button would show up on a completed recurring job. The "Report" button should only appear on the actual scans list for a recurring job.
- Fixed a bug in control 2.2.1.3 of the CIS CentOS 7 v2.2.0 compliance profile where the control depended on a `/etc/sysconfig/ntpd` file that does not exist on all systems and is not required by CIS's specification.

## Backward Incompatibilities
-

## Notices
If you are upgrading from a version prior to 20190410001346, please take the time to read https://discourse.chef.io/t/important-compliance-outage-information-on-automate-2-april-15th-upgrade/14909.  