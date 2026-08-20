# greasan-data

Distribution point for the pre-built **open-data layer bundles** consumed by
[Gréasán](https://github.com/flaxandteal/greasain) (the offline Goidelic
dictionary app).

Its whole reason to exist is to **decouple two things that change at very
different rates**:

- the **corpus** (large, slow-moving: rebuilt only when a Wiktionary dump
  refreshes or the layer-build code changes), and
- the **app code** (small, fast-moving: rebuilt on every push).

The app's CI pulls a *pinned* bundle from here instead of regenerating ~1 GB of
data on every build.

## What is here

Almost nothing, on purpose. The git tree holds only:

- this `README.md`
- `LICENSE.md` (the corpus licence)
- `manifests/` - a committed copy of each published bundle's
  `heads-versions.json` (`head -> snapshot_id`), for human reference and diffing

The actual data ships as **GitHub Release assets** under `bundle-*` tags, **not**
in the git tree and **not** via Git LFS. Rationale: release assets do not count
against the LFS storage/bandwidth quota, are fetched on demand by pinned tag
(`gh release download bundle-<tag>`), and never bloat the clone. Large binaries
in-tree (even via LFS) would grow the repo forever.

## Bundle contents

Each `bundle-<date-or-version>` release carries one zip per head plus a manifest:

| Asset | Head |
|---|---|
| `wiktionary-v2-full.zip` | Wiktionary lemmas/senses (Irish + Scottish Gaelic) |
| `macbain-v2.zip` | MacBain etymological dictionary |
| `gramadan-forms-v2.zip` | Gramadan computed inflection layer |
| `place-v2.zip` | Logainm placenames |
| `concept-v2.zip` | concept/SKOS metadata |
| `example-tatoeba-v2.zip` | Tatoeba example sentences |
| `example-gaois-v2.zip` | Gaois example sentences |
| `example-udt-v2.zip` | UD-tagged examples |
| `person-v2.zip` | person actors |
| `note-v2.zip` | editorial notes |
| `layer-v2.zip` | layer catalogue |
| `heads-versions.json` | manifest: `{ head: snapshot_id }` |

Each head is independently content-hashed (`snapshot_id`), so a corpus refresh
re-publishes **only the heads that changed** - a new Wiktionary dump re-uploads
`wiktionary-v2-full` and leaves `place-v2` untouched.

## What is NOT here

- **Téarma.** Cannot be redistributed (licensing); it is built on-device inside
  the app from a local TBX source. It never enters CI or this repo.
- **App code, nav-server, signing keys.** Those live in `flaxandteal/greasain`.

## Licensing

The bundled corpus is released under **CC BY-SA 4.0**, inherited from English
Wiktionary via [Kaikki.org](https://kaikki.org) (Wiktextract). See `LICENSE.md`.
Per-bundle attribution and provenance (dump date, Kaikki extract date, content
hashes) travel inside each head's `manifest.json`. Attribution links to
Wiktionary page history rather than enumerating contributor usernames, per the
standard reuse pattern.

## How a bundle is produced and consumed

- **Produced** by Gréasán's `data-bundle` CI workflow: it runs the pipeline,
  emits the per-head parquet zips, and `gh release create bundle-<date>`s them
  here (cross-repo, via a scoped token).
- **Consumed** by Gréasán's `app-release` CI workflow: it reads the pinned bundle
  tag from Gréasán, `gh release download`s the assets, and bakes them into the
  signed APK. Pinning keeps every app release reproducible against an exact
  corpus snapshot.
