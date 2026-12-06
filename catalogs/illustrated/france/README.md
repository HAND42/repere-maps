# Repère · Illustrated France

The national directory covers the 101 French departments (mainland and the five
overseas departments), grouped into 18 regions. The first automatic selection
contains **25,632 candidate places in 12,735 documented current municipalities**.
It is not a guarantee of an image for every municipality or every attraction.
The manually reviewed Paris and Écrins selections remain available separately.

## Data and coverage

Candidates have a French Wikipedia article, a geographic coordinate, a JPEG/PNG
image statement in Wikidata, and a documented French commune. Types include
monuments, churches, castles, museums, parks, bridges, archaeological sites,
mountains, lakes, waterfalls, caves and tourist attractions. SVGs, identified
logos/coats of arms/plans and non-department collectivities are excluded. Department bounding boxes from the 2026 Etalab administrative contours reject
distant coordinate/administrative mismatches, with a small border tolerance.
Stable
Wikidata IDs deduplicate places across administrative assignments. More widely
documented places appear at lower zoom levels. This is automatic selection,
not individual editorial/photo review.

Sources: [Wikidata, CC0](https://www.wikidata.org/wiki/Wikidata:Licensing),
the [public QLever Wikidata mirror](https://qlever.dev/wikidata), and the
[French geographic API](https://geo.api.gouv.fr/) and
[Etalab administrative contours](https://www.data.gouv.fr/datasets/contours-administratifs). French place names are kept
in the English interface when no reviewed translated name is available.
Descriptions are generated factual templates, not copied article extracts.
`coverage.json` records actual counts. Commune coverage may change with source
updates and administrative changes; candidates with no confirmed photo rights
remain listed but never display/download an unconfirmed photo.

## Optional offline downloads

`latest.json` is a small directory. It lists each department's coverage, city
names, estimated photo transfer, exact metadata bytes and SHA-256, plus a URL
pinned to an immutable Git commit. The app downloads department metadata only
on request (or through the independently opt-in “photos with maps” setting).
Opening Discover or moving the map never downloads all France or its photos.
Metadata, resolved photo attribution and downloaded images remain on the phone.
Failures retain completed work and the last usable cached department.

National files initially contain photo **recipes** (`image.pending: true`), not
a claim that the image's redistribution rights have already been confirmed.
Before a photo download, the app requests Commons image metadata in paced
batches for that department. It accepts only confirmed CC BY, CC BY-SA, CC0 or
public-domain photos with author, license URL and file page. Missing images,
unclear licenses or unsupported formats are skipped. Each completed metadata
batch is cached, so a retry resumes preparation.

Resolved photos use reviewed Wikimedia hosts, a one-megabyte maximum per image,
no HTTP redirects, image signature checks and a local receipt with the actual
byte size and SHA-256. A cache version includes Commons URL, original SHA-1 and
revision timestamp. On later launches the receipt verifies stored bytes. The
national transfer sizes are **estimates**, not precomputed thumbnail sizes or
pre-published thumbnail checksums. The 70 curated pilot records retain their
exact published SHA-256 and size verification without this change.

Authors, source and individual license appear in the place card after rights
resolution. Circular map thumbnails are cropped; the detail card shows the full
photo. Wikidata CC0 does not replace the individual photo licenses. No national
photos are hosted in this GitHub repository.

## Rebuild and publish

In the app workspace, `tools/make_france_illustrated.py` contains the exact
SPARQL query and selection rules. Cache the official department/region/commune
exports and the query results in `data/logs/france-*.json`, then run:

```powershell
python tools/make_france_illustrated.py
# Refresh public source exports and the Wikidata selection when needed:
python tools/make_france_illustrated.py --refresh-sources
python tools/publish_france_illustrated.py
python tools/publish_france_illustrated.py --publish
```

The publisher validates every department and hash, writes immutable snapshots
in a dedicated checkout, then publishes the commit-pinned directory last.
Increment `YYYY-MM-DD.sequence` before publishing changed data. Map releases,
the curated catalogue and app source are separate channels.
