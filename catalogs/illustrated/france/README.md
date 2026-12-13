# Repère · Illustrated France

The national directory covers the 101 French departments (mainland and the five
overseas departments), grouped into 18 regions, plus **four overseas territories**:
French Polynesia (987), New Caledonia (988), Saint-Martin (978) and
Saint-Barthélemy (977). The combined selection now contains **25,819 candidate
places in 12,780 documented current municipalities** across 105 download areas.
It is not a guarantee of an image for every municipality or every attraction.
The 70 reviewed Paris and Écrins places are integrated into their department
lists; the Écrins theme spans Hautes-Alpes and Isère. Their legacy collection IDs
are retained internally to preserve downloaded photo caches.

## Data and coverage

Candidates have a French Wikipedia article, a geographic coordinate, a JPEG/PNG
image statement in Wikidata, and a documented French commune. Types include
monuments, churches, castles, museums, parks, bridges, archaeological sites,
mountains, lakes, waterfalls, caves and tourist attractions. The targeted
overseas selection also includes islands and beaches. SVGs and identified
logos/coats of arms/plans are excluded. Department bounding boxes from the 2026 Etalab administrative contours reject
distant coordinate/administrative mismatches, with a small border tolerance.
Stable
Wikidata IDs deduplicate places across administrative assignments. More widely
documented places appear at lower zoom levels. This is automatic selection,
not individual editorial/photo review.

Version `2026-12-06.3` adds **146 places**: Polynesia **93**, New Caledonia **37**,
Saint-Barthélemy **10**, Saint-Martin **6**. The four packs total **160,019 bytes**
of metadata and an estimated **5.84 MB** of optional photos; actual transfers
depend on confirmed photo rights and available thumbnails. All 101 original
department descriptors keep their exact previous paths, byte sizes and hashes,
so this extension does not invalidate existing offline metadata or photos.

Territory codes follow [INSEE overseas codification](https://www.insee.fr/fr/information/7929495).
They are displayed under **Collectivités et territoires d’outre-mer**, separately
from departments. `regionCode: "99"` is an internal display grouping, not an
INSEE region. The existing schema-1 `departments` array also contains these
territory descriptors for backwards compatibility, with `kind: "territory"`
and the matching map `mapRegionId`. Existing app versions can read all 105 packs.
Other overseas territories are not included in this extension.

Version `2026-12-06.4` integrates all 70 reviewed Paris/Écrins records into their
department selections: 40 Paris, 21 Hautes-Alpes and 9 Isère, assigned by pin
position against the same cached Etalab contours. This is a browsing/download
assignment; a mountain massif or border summit can extend beyond its pin's
department. The Écrins thematic filter still spans both departments. Forty-one
reviewed entries missing from the automatic type query are added, bringing the
national total to **25,819**. The other 102 area snapshots stay byte-for-byte
unchanged. All reviewed image URLs, cache keys, digests and sizes are preserved.
`assets/map/illustrated_memberships.json` retains the legacy collection and
department membership; no cached photo needs moving or downloading again.
The small published national directory is also bundled for offline browsing on
first launch; department metadata and photos still load only on demand.

`tools/illustrated_overseas.py` records the targeted Wikidata query. It requires
an administrative membership path to the specific territory (the French
collectivity for Saint-Martin), a French article, coordinates and a photo.
Existing map-catalogue bounds reject distant coordinate errors. A current
commune is named only when its INSEE code matches the territory and the cached
official commune list; otherwise the commune remains unspecified. Geographic
features can therefore be included without inventing municipal assignments.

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

Published mirror packs include verified attribution, byte sizes and SHA-256
checksums for their GitHub thumbnails. Repère uses the pinned GitHub commit in
the pack and keeps the Wikimedia source and original license in the place card.
Places with no verified reusable thumbnail remain in Discover. Circular map
previews are cropped and the detail card shows the full thumbnail.

The photo publisher can resume the national import from local metadata and
thumbnail caches. It publishes files with individual credit records before
pointing the app at them. The full import waits for Wikimedia's retry time
before resuming source requests if the service asks it to slow down.

```powershell
python tools/publish_illustrated_photos.py --pilot
python tools/publish_illustrated_photos.py --area 31
python tools/publish_illustrated_photos.py --all
```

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
Unchanged packs retain their original immutable version and URL; only changed
snapshots are uploaded. Increment `YYYY-MM-DD.sequence` before publishing changed data. Map releases,
the curated catalogue and app source are separate channels.
