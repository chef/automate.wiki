## New Features
- Exposed: The output of Habitat health checks is now exposed via the applications APIs.
- Initialized: Working towards support of InSpec waivers.

## Improvements
- Updated: Automate is now using Habitat 0.90.6, ElasticSearch 6.8.3, and OpenJDK 11.
- Clarified: When an earlier bug (where purge workflows would be queued up, but would not run because nothing was listening for them) was fixed, people were confused by why Automate was deleting data on purging. More confusingly, the policy that would be used was the old one and not the current one as a workflow had been queued but not executed. We don't want these to run, so if each step of the purge does not happen within 10 minutes of when it was requested to happen, we now fail.
- Bite-sized: Compliance profiles now have server-side filtering and pagination. To maintain backward compatibility, only requests with the `per_page` parameter set to a non-default value (i.e., other than zero) will be paginated.
- Condensed: Client and compliance run detail views now have "info accordions".
- Freshened: The license-about-to-expire banner has been moved from the top of the main pane to the top of the page, making for a cleaner display.

## Bug Fixes
- Sensibilized: Previously if you passed `/path/to/backupid/` to restore, it would interpret that..., well, let's just say in a way that didn't make sense, wanting to see only `/path/to/backupid`. Now, the system is tolerant of that final virgule.
- Compensated: Users on SLES have seen Automate fail to start with the message "fork rejected by pids controller". This was due to SLES having a low `DefaultMaxTasks` by default. Setting it now to infinity in our configuration eliminates this source of error.
- Restored: during recent layout updates we apparently lost input styles on a random assortment of input fields. Those have now resumed their normal, happy, uniform styles.

## Backward Incompatibilities
-

## Beta Features

### Applications
-

### Identity and Access Management v2
- Quickened: Loading of the projects list page has been substantially improved by removing a network call per project.
- Rendered: The Project and Profile dropdowns were hidden behind the chef-loading-spinner; fixed!
- Re-ordered: Upon selecting <kbd>Update Projects</kbd>, the percentage done would sometimes start at 100% then quickly reset due to a minor race condition, which has been fixed.
- While the global project picker is open (as you are deciding which projects to tick off), your choices previously would have gotten lost due to the periodic auto-refresh of that contained project list. Now, the auto-refresh is disabled until you have finalized your choices and closed the project picker.
