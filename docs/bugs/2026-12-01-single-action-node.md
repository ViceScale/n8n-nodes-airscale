# n8n verification: multiple action nodes

The Creator Portal manual review rejected 0.2.0 because package.json registered two regular nodes. Reproduced with a manifest regression test (2 action nodes, expected 1).

0.3.0 extracts email submission into a helper and resource-scoped properties used by Airscale. The results trigger remains unchanged. Existing Airscale actions retain their parameters and version. The removed airscaleEmail type requires workflow migration, documented in README and CHANGELOG; the bundled submission example is migrated.

Verification: build, lint, behavioral test suite including asynchronous submission/callback and retry safety, manifest single-action check, resource visibility and example migration check. No paid enrichment requests made.
