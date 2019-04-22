## New Features

- Deep filtering: Users can now view insights from the perspective of a particular profile and up to one of its associated controls under the Compliance page. When performing deep filtering, the statuses of the nodes returned will reflect that of the particular profile instead of all the profiles and controls being scanned. This feature is enabled when users filter by a single profile, or a single profile with up to one of its associated control.  
- Compliance improvements: Compliance profiles for CIS Windows Server 2016 v1.1.0 (Domain Controller and Member Server) are now available in the Asset Store. In addition to the standard Level 1 and Level 2 profiles, we also include CIS's newly defined Next Generation Windows Security profiles. CIS intend these profiles to be an optional compliance standard to be used in addition to Level 1 or Level 2.

## Improvements

- So Fresh: Skipped Profiles under Compliance Reporting node details got a refresh! You will now see the bolded name of the profile first, followed by the skip message from InSpec if one exists.

## Bug Fixes

- Previously, a scan job node read would fail with a 500 error if the credential was deleted. We now return the node object, regardless of the state of its associated credentials.
- The "Report" button will only appear on the actual scans list for a recurring job, rather than erroneously for a completed recurring job. 
- Compliance Fix: Control 2.2.1.3 of the CIS CentOS 7 v2.2.0 compliance profile no longer depends on a `/etc/sysconfig/ntpd` file that does not exist on all systems and is not required by CIS's specification.

## Notices
If you are upgrading from a version prior to 20190410001346, please read our [important announcement](https://discourse.chef.io/t/important-compliance-outage-information-on-automate-2-april-15th-upgrade/14909).  