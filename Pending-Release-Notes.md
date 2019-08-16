## New Features

- Why Not Both?: You can now configure Automate to use both LDAP and SAML, rather than choosing only one. However, you can configure only one use of a LDAP or SAML service.

## Improvements

- Chef Organization and Chef Server filters have been moved from the left-navigation to the on-page filter box for both the _Event Feed_ and _Client Runs_ pages. This also improves the filtering experience by allowing you to filter by multiple Organizations and Servers and share and bookmark links that keep the filters applied.
- We have added a filter box to the _Event Feed_ page which allows for filtering by Chef Organization, Chef Server, and Event Type.
- Top Navigation Changes: _Event Feed_ can now be found under _Dashboards_, and _Client Runs_ can now be found under _Infrastructure_.
- Compliance > Reports > Nodes now has filters for _Failed_, _Passed_, and _Skipped_ states
- We improved keyboard accessibility on the Automate Sign in page

## Bug Fixes

- Resolved UI failure in older browsers without native `customElements` support.
- Fix bug where the "Mark Nodes Missing" data lifecycle job would be run with the wrong threshold.