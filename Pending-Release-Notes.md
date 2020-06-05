## New Features

- Automatically create `admins`, `editors`, and `viewers` teams during Project creation.

## Improvements

- An improved Policies drop-down list in the _API Tokens_ creation window sorts and labels Chef-managed policies and custom policies.
- Project filtering extends for scanned, manually-added nodes with an environment value that matches a project's rules. Node lists from _Scan Jobs_ and _Compliance Reports_ will match where applicable. 
- Control results in the _Node Detail_ display waived controls' execution results if applicable.
- _Compliance Reports_ CSV exports include `waived status`, `waiver justification`, and `waiver expiration date` fields.

## Bug Fixes

- We fixed a number of accessibility bugs: all inputs now have labels, all headings are in sequence, and all small text increased to a minimum 11px font size.
- We updated the Chef Habitat supervisor version to fix a memory leak issue.
