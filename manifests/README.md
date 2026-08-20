# Bundle manifests

One committed `heads-versions.json` per published bundle, named by its release
tag:

```
manifests/
  bundle-2026-08-20.json    # { head: snapshot_id } as shipped in that release
```

These are small, human-readable, and diffable, so you can see exactly which
heads changed between two bundles without downloading either. The authoritative
copy always travels inside the release itself as `heads-versions.json`; this is
a convenience mirror.
