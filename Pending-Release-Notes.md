## New Features

- InSpec profiles for new STIGs are now available
  - RHEL 6 V1R25
  - RHEL 7 V2R5
  - Windows 2012 and 2012 R2 (member server) V2R17
  - Windows Server 2016 V1R11

## Improvements

- Improved the compliance date selector label, and the compliance scan job schedule date selector and adjusted them both to use UTC time
- Provide an http `/status` endpoint (and documentation!) for monitoring a Chef Automate installation.
- Auth related pages in the UI will load much faster
- Compliance related UI pages now use the 3-dot control menu to improve the experience on smaller screens
- Event feed now displays all dates and times in UTC
- Users now have the ability to sign out if their license has expired

## Bug Fixes

- Fixed an issue with control 4.1.6 in the CIS Ubuntu 18.04 compliance profile
- Fixed control 1.4.3 in the CIS CentOS 7 compliance profile so that it will match either  either `/usr/sbin/sulogin` or `/sbin/sulogin`
- Fixed control 4.1.12 in the CIS CentOS 7 compliance profile so that it correctly tests auditd entries.
- Fixed bug in the UI that caused menus in the top nav to display behind the loading overlay.

## Backward Incompatibilities

-

## Beta Features
### Applications

- 

### Identity and Access Management v2

- When creating a project we now automatically create owner, editor, and viewer policies for that project
- It is now possible to [configure the project limit](https://automate.chef.io/docs/iam-v2-guide/#configuring-project-limit)
- Custom roles may now be deleted directly from the UI.
- Fixed bug that prevented email addresses to be used when adding member expressions in the UI.
