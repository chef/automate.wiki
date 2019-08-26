## Improvements

- Bumped: We updated the InSpec version included with Automate to version 4.12.0.

## Bug Fixes

- Searching for Something: We now prevent empty string suggestions from being returned for the 'Error Message' filter type in the Client Runs search.
- No Detours: Clicking on a past Chef Infra run from Run History would incorrectly navigate the user back to the Client Runs nodes list rather than the Node Details page, but no longer!