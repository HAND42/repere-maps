# Repère illustrated places

`latest.json` points to a schema-1 catalogue pinned to an immutable Git commit.
The app checks it from Discover (at most once per 24 hours automatically),
verifies its byte length and SHA-256, then retains the last valid catalogue
offline. A manual Refresh places action bypasses the check interval.

Current contents: 40 Paris landmarks and 30 Écrins landmarks. More territories
can be added through the catalogue's `groups` and `items` without an app release.
Unsupported schema changes still require an app update.

Écrins coverage includes lakes, glaciers, summits, the Emparis plateau, Pré de
Madame Carle, Voile de la Mariée and six villages across the surrounding valleys.
Version `2026-12-06.4` adds 24 places with approximately 0.69 MB of optional
photos (0.88 MB for the whole Écrins pack). All 46 earlier entries and their
photo digests are retained, so already downloaded photos are reused. Ailefroide
summit and village are explicitly distinguished; mountain feature points are
geographic landmarks, not walking access points.

The catalogue contains place metadata and reviewed photo URLs, not photo files.
Photos are downloaded directly from Wikimedia Commons only when users request
their offline packs or enable downloading photos with maps. An unchanged photo
digest reuses the already downloaded file.

## Attribution and licenses

Each place provides its coordinate source (Wikipedia/Wikidata, or the explicitly
linked source). Wikidata data is CC0; Wikipedia source material is subject to
its applicable attribution/share-alike terms. Short catalogue descriptions are
original Repère text, not copied article extracts.

Every photo has its Commons file page, author, license URL, reviewed revision,
thumbnail SHA-256, byte length, dimensions and crop focus. Photo licenses vary
(CC BY, CC BY-SA, CC0 or public domain); consult the metadata/file page for each.
Circular map previews are cropped; the detail card shows the full photo and
credits. There is no blanket license that replaces these individual terms.
The ODbL license of the separate map datasets does not supersede photo licenses.

## Publishing

In the app workspace, curate/review `assets/map/illustrated_places.json`, increment
its `YYYY-MM-DD.sequence` version and run:

```powershell
python tools/publish_illustrated_catalog.py
python tools/publish_illustrated_catalog.py --publish
```

The first command validates and displays a publication plan. The second uses
the signed-in GitHub CLI, uploads a new versioned JSON file, then updates the
pointer. Existing versions cannot be silently overwritten. No credentials are
embedded in the app, and this process does not upload/rebuild map files.
