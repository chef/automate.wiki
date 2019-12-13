Editor's Note: _"-ized"_ is used in this edition of release notes as a shorthand for "made into _x_"--totally improper use of grammar... but fun. Example: "made into fruit" becomes "fruitized".

## New Features
- Initialized: Working towards support of InSpec waivers.
- Added: We added a new configuration lifecycle method (`ConfigureProducts`) where a service can do things with the products that are deployed.

## Improvements
- Updated: Automate is now using Habitat 0.90.6, ElasticSearch 6.8.3, and OpenJDK 11.
- Whacked-a-mole: Periodic `npm audit` popped up a few vulnerabilities that were resolved. (No actual moles were harmed while doing this.)
- Clarified: When an earlier bug (where purge workflows would be queued up, but would not run because nothing was listening for them) was fixed, people were confused by why Automate was deleting data on purging. More confusingly, the policy that would be used was the old one and not the current one as a workflow had been queued but not executed. We don't want these to run, so if each step of the purge does not happen within 10 minutes of when it was requested to happen, we now fail.
- Bite-sized: Compliance profiles now have server-side filtering and pagination. To maintain backward compatibility, only requests with the `per_page` parameter set to a non-default value (i.e., other than zero) will be paginated.
- Client run and compliance node detail views now display more metadata.
- Documented: Added a new section to the API docs on our authentication header format (per the OpenAPI specs for security definitions objects).

## Bug Fixes
- Sensibilized: Previously if you passed `/path/to/backupid/` to restore, it would interpret that..., well, let's just say in a way that didn't make sense, wanting to see only `/path/to/backupid`. Now, the system is tolerant of that final virgule.
- Compensated: Users on SLES have seen Automate fail to start with the message "fork rejected by pids controller". This was due to SLES having a low `DefaultMaxTasks` by default. Setting it now to infinity in our configuration eliminates this source of error.
- Restored: during recent layout updates we apparently lost input styles on a random assortment of input fields. Those have now resumed their normal, happy, uniform styles.
- Fixed: Menus in the top navigation were displaying behind the "working..." (Chef spinner) overlay.
- Constantized: Names and tags on ingested nodes (nodes with no manager) were editable, but those should be invariant, collected at ingestion time from the chef-client and inspec reports. Other fields (credential id for the node or backend, port, host information, etc.) remain editable.

## Backward Incompatibilities
- _None_

## Beta Features

### Applications
- Exposed: The output of Habitat health checks is now exposed via the applications APIs.
- Suppressed: Selecting a service filter with zero services in the Applications tab was causing a new service group to be selected; that has been vanquished, quelled, and stamped out.
- Corrected: When a status filter is selected on the Applications tab, the user's selection for current service group, status filter for services, and current page on the services list, were being reset. Now the service group selection gets reset only when the service group content loads but does not contain the selected service group.
- Reversed: The Applications tab switched current and previous status when generating "timewizard" messages.
- Offed-by-one: Small performance improvement by avoiding a double fetch of data.

### Identity and Access Management v2
- Quickened: Loading of the projects list page has been substantially improved by removing a network call per project.
- Re-ordered: Upon selecting <kbd>Update Projects</kbd>, the percentage done would sometimes start at 100% then quickly reset due to a minor race condition, which has been fixed.
- While the global project picker is open (as you are deciding which projects to tick off), your choices previously would have gotten lost due to the periodic auto-refresh of that contained project list. Now, the auto-refresh is disabled until you have finalized your choices and closed the project picker.
