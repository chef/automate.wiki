## New Features

- [API docs](https://automate.chef.io/docs/api) are live! This is a work in progress, expect to see more documentation being added over the next few months.
- New endpoint: export historical reports for a node (`curl --silent --insecure -H "api-token: token" https://a2-url/api/v0/compliance/reporting/node/export -d '{"type":"json","filters":[{"type": "node_id", "values": ["7cd60e64-addf-3aa9-ae01-a1cbfe1cdda1"]}, {"type":"start_time","values":["2019-10-16T00:00:00Z"]},{"type":"end_time","values":["2019-11-27T23:59:59Z"]}]}'> out.txt`)
- InSpec profiles for new STIGs are now available
  - RHEL 6 V1R25
  - RHEL 7 V2R5
  - Windows 2012 and 2012 R2 (member server) V2R17
  - Windows Server 2016 V1R11
- An InSpec profile for the CIS Debian Linux 9 v1.0.0 benchmark is now available.

## Improvements

- Improved the compliance date selector label, and the compliance scan job schedule date selector and adjusted them both to use UTC time
- Provide an http `/status` endpoint (and documentation!) for monitoring a Chef Automate installation.
- Auth related pages in the UI will load much faster
- Compliance related UI pages now use the 3-dot control menu to improve the experience on smaller screens
- Event feed now displays all dates and times in UTC
- Users now have the ability to sign out if their license has expired
- Added the ability to filter by a control tag that does not have values in compliance reporting UI
- Allow users to specify a default region to use when accessing the AWS API with an AWS Node Integration

## Bug Fixes

- Fixed an issue with control 4.1.6 in the CIS Ubuntu 18.04 compliance profile
- Fixed control 1.4.3 in the CIS CentOS 7 compliance profile so that it will match either  either `/usr/sbin/sulogin` or `/sbin/sulogin`
- Fixed control 4.1.12 in the CIS CentOS 7 compliance profile so that it correctly tests auditd entries.
- The compliance profile for CIS OSX 10.13 v1.0.0 no longer attempts to pull InSpec resource code from GitHub.
- Compliance export fields with more than 32k characters in a cell will be truncated to avoid excel reading errors

## Backward Incompatibilities

-

## Known Issues

- Formatting issues with the profile search input and node integration create/edit inputs. This will be resolved in the next release. (https://github.com/chef/automate/issues/2380)

## Beta Features
### Applications

- API refactor for consistency (https://github.com/chef/automate/pull/2071)
- Deleted the disconnected service CLI command
- Resolved timewizard filtering bug
- Updated apps url paths from beta -> v0

### Identity and Access Management v2

- When creating a project we now automatically create owner, editor, and viewer policies for that project
- It is now possible to [configure the project limit](https://automate.chef.io/docs/iam-v2-guide/#configuring-project-limit)
- Custom roles may now be deleted directly from the UI.
- Fixed bug that prevented email addresses to be used when adding member expressions in the UI.
