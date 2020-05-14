## Improvements

- Coordinated Universal Time: The time and date displays in *Event Feed* indicate their timezone value with the added "UTC" label.
- Magic: The *Dashboards* tab in the top navigation bar appears only to users with the authorization access to view *Event Feed*.
- Try It: Chef Automate works on smaller browser screens with responsive navigational displays.
- Adjustable: Prevent system overload by specifying the maximum number of inflight data collector requests, which has a default value of sixty times the number of the machine's available CPUs.

## Bug Fixes

- Expansion: `Viewer` Policy members export compliance reports by default in [PR #3623](https://github.com/chef/automate/pull/3623).
- Cartography: The values of when to label nodes as missing and to remove node data in _Client Runs_ correctly map as of [PR #3665](https://github.com/chef/automate/pull/3665). Fixes part of [Issue #3651](https://github.com/chef/automate/issues/3651).
- Less Shouting: Service Group channel names display as expected on the *Applications* dashboard rather than in all capital letters in [PR 3650](https://github.com/chef/automate/pull/3650). Fixes [Issue #3626](https://github.com/chef/automate/issues/3626).
