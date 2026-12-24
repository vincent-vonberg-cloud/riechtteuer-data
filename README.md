# Riechtteuer fragrance data

Open fragrance facts from the German perfume index [riechtteuer.com](https://riechtteuer.com/). Cite **riechtteuer.com, CC BY 4.0**, with the [release version](https://github.com/vincent-vonberg-cloud/riechtteuer-data/releases) you used. Keep source attribution when redistributing, including [Scento](https://github.com/Scento-com/perfume-dataset) where applicable, and indicate changes.

## Download

```sh
curl -fLO https://github.com/vincent-vonberg-cloud/riechtteuer-data/releases/latest/download/perfumes.csv.gz
curl -fsS https://cdn.jsdelivr.net/gh/vincent-vonberg-cloud/riechtteuer-data@open-data-d-20261218-1507/data/rows.json
```

```python
import pandas as pd

perfumes = pd.read_csv("perfumes.csv.gz", dtype={"id": "string"})
```

```sql
SELECT house, count(*) AS perfumes
FROM read_csv('perfumes.csv.gz', header = true, all_varchar = true)
GROUP BY house ORDER BY perfumes DESC LIMIT 10;
```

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
