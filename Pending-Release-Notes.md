## New Features
-

## Improvements
- The Event Feed shows datetime in UTC and is now appropriately labeled as such
- The Dashboards top nav now only shows when a user has permission to access the **Event Feed** page
- Updated documentation for compliance reports to provide some details on waivers/what the waived status is all about.
- The top and left navigation in the UI is now responsive and will work and display correctly on smaller screens
- You can now specify the maximum number of inflight data collector requests. By default, it is 60 * the number of CPUs.
```toml
[gateway.v1.sys.data_collector.limiter]
# Setting disable to true will allow an unbounded number of
# data collector requests to remain inflight concurrently.
disable = false
# max_inflight_requests will set the maximum number of
# concurrent inflight data collector requests. By default,
# this value is 60 * runtime.CpuCount()
max_inflight_requests = 100
```

## Bug Fixes
- Fixed a bug that caused members of the Viewer policy to not be able to export compliance reports
- Fixed a bug that caused data for the remove nodes, and label nodes as missing to be swapped in the UI
- Fixed a bug that caused Applications channel names to be displayed in all caps

## Backward Incompatibilities
-

