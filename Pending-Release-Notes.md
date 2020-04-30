## New Features

- Select one or more policies in a new dropdown option during the creation and assignment of your API token.
- Validate the integrity of your Chef Habitat Builder snapshots that utilize a shared repository. `chef-automate backup integrity` supports several subcommands to run validation checks and show snapshots' validation status.

## Improvements

- Project filtering features a **Apply Changes** button with more consistent behavior.
- [IAM Actions](https://automate.chef.io/docs/iam-actions/) are now documented.
- New Scan Jobs require a defined version for Chef Automate Profiles and validates this requirement at creation.
- We added a "created_at" field for the Nodes API endpoint, so you can see when the node first reported into Chef Automate.
- All Chef Automate services were rebuilt against new core Habitat plans.

## Bug Fixes

- Filters remain as expected in Compliance Reports when using breadcrumbs to navigate between a single node or profile and the previous page.
- Check out our corrected examples and paths in the [API Docs](https://automate.chef.io/docs/api/).
- Detect Jobs correctly skip nodes that use System Storage Manager (SSM) back end functionality.
- Chef Automate rejects reports when too many messages exist in the buffer during ingestion, and now allows buffer size configuration.
- Compliance and ingest services will no longer crash if they fail to contact authz when ingesting.
- The ElasticSearch sidecar service no longer double-validates snapshot repositories during backups.
- ElasticSearch now configures the replica count, default refresh interval, and max shards per node at startup.
