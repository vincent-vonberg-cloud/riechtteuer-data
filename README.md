---
classification: Public
---

# Perfume dataset: 45,000 perfumes with notes, barcodes, prices and dupes

Open perfume database behind the German fragrance index [riechtteuer.com](https://riechtteuer.com/). It covers 45,006 perfumes from 1,450 houses, 16,171 barcodes (GTIN/EAN) and 38,425 pairs of an original and a cheaper alternative, with the YouTube videos and Reddit threads that name them. CSV and JSON Lines, no key. Counts are for release `d-20261222-0240` (22 December 2026).

## Ask it from an AI assistant

The same index is available as a public MCP server, without a key:

```sh
claude mcp add --transport http riechtteuer https://riechtteuer-mcp.vercel.app/mcp
```

Setup for ChatGPT, Cursor and curl: [riechtteuer.com/agents.html](https://riechtteuer.com/agents.html)

## Download

```sh
curl -fLO https://github.com/vincent-vonberg-cloud/riechtteuer-data/releases/latest/download/perfumes.csv.gz
```

```python
import pandas as pd

perfumes = pd.read_csv("perfumes.csv.gz", dtype=str)
print(perfumes[["name", "house", "concentration"]].head())
```

```sql
SELECT house, count(*) AS perfumes
FROM read_csv('perfumes.csv.gz', header = true, all_varchar = true)
GROUP BY house ORDER BY perfumes DESC LIMIT 10;
```

## Which perfume is named most often as an alternative?

One YouTube channel, Reddit account or comment section counts as one voice. The current ranking with prices is at [riechtteuer.com/magazin/parfum-dupes-liste.html](https://riechtteuer.com/magazin/parfum-dupes-liste.html). A voice shows that somebody compared two perfumes. It does not prove that they smell the same.

## Files

| Resource | Contents |
| --- | --- |
| perfumes | Site IDs, names, houses and lines, concentration, year, GTINs, layered notes and provenance, families, scored alternatives, links |
| houses / lines | House routes and names, line membership |
| notes | Canonical German and English labels, observed English aliases, families |
| gtins | 14-digit GTIN strings, matching perfume IDs, status and source URLs |
| dupes | Directed original → alternative pairs, similarity scores, evidence counts and sourced links |
| offers_latest | Shop observations with item URL, currency, price, size, availability and fetch time |
| community | Public YouTube and Reddit links and available title, date, channel or subreddit, and counts |
| releases | Dated, sourced release-watch observations with their basis |
| rows.json | Version, source commit, cutoff, counts and file list |
| schema.json / datapackage.json | JSON Schema row definitions keyed by filename and the Frictionless CSV package |
| CHANGELOG.md | Details of the exported snapshot |

Tables are UTF-8 CSV, with JSON Lines also available for perfumes and gzip companions for large files. Nested CSV cells are serialized as JSON. Load GTIN columns as strings to preserve leading zeroes. Empty CSV cells correspond to null values. Use `perfume_id` to join by `perfumes.id`; `house_id` and the IDs in `line` reference their own tables. Evidence counts and similarity scores describe the tagged index. A release-watch observation can describe a sighting or catalogue addition. Offers were fetched within 48 hours before the snapshot cutoff; verify current price and availability at the shop.

## Updates and reproducibility

The source store receives rolling snapshots. Each open-data release pins one source tag. The release date, counts and source version are in `data/rows.json`. Reproduce the first release with Python 3.12+ and Git:

```sh
git fetch origin --tags
ops/export-data --tag d-20261218-1507 --output /tmp/riechtteuer-d-20261218-1507
```

The exporter uses the lexically latest local store tag when `--tag` is omitted. For subsequent updates, export into an empty directory, replace `data/` with the generated files, commit and push, and run `ops/publish-data`. Release asset URLs explicitly pinned to `open-data-<version>` remain reproducible. See [license](LICENSE) and [citation metadata](CITATION.cff).

## Licence and citation

Cite **riechtteuer.com, CC BY 4.0**, with the [release version](https://github.com/vincent-vonberg-cloud/riechtteuer-data/releases) you used. Keep source attribution when redistributing, including [Scento](https://github.com/Scento-com/perfume-dataset) where applicable, and indicate changes. Barcode data contains information from [Open Beauty Facts](https://world.openbeautyfacts.org/data) under the ODbL 1.0.
