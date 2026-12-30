<p align="center"><img src="assets/banner.svg" width="100%" alt="Ports and harbours: 5,474 API endpoints for AI agents. agentpopulation.com."></p>

# Ports and harbours API endpoints

**5,474 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1,266 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Ports_and_harbours_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 5,474.

Selection rule: rows whose title contains one of these words: `port, ports, harbor, harbour, marina`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Ports_and_harbours_API_Endpoints_AgentPopulation_part01.csv.gz` | 5,474 |
| `data/Ports_and_harbours_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Ports_and_harbours_API_Services_AgentPopulation.csv` | 1,266 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| encdirect.noaa.gov | encdirect.noaa.gov | 213 |
| gis.charttools.noaa.gov | gis.charttools.noaa.gov | 201 |
| ext-geodata-lokala-visning.lansstyrelsen.se | ext-geodata-lokala-visning.lansstyrelsen.se | 128 |
| ogc.geo-ide.developpement-durable.gouv.fr | ogc.geo-ide.developpement-durable.gouv.fr | 112 |
| gis.lja.com | gis.lja.com | 94 |
| data.ny.gov | data.ny.gov | 84 |
| data.lacity.org | data.lacity.org | 64 |
| ArcGIS organization zX8NTiUjIKUVyth8 | services7.arcgis.com | 53 |
| mapprod3.environment.nsw.gov.au | mapprod3.environment.nsw.gov.au | 52 |
| warehouse.ausseabed.gov.au | warehouse.ausseabed.gov.au | 46 |

## Examples

- [State Environmental Planning Policy (Precincts – Eastern Harbour City) 2021](https://mapprod3.environment.nsw.gov.au/arcgis/rest/services/Planning/SEPP_Precincts_Eastern_Harbour_City_2021/MapServer?f=pjson) · mapprod3.environment.nsw.gov.au · 2026-12-16
- [Harbor.Landmark point](https://encdirect.noaa.gov/arcgis/rest/services/encdirect/enc_harbour/MapServer/26/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · encdirect.noaa.gov · 2026-12-17
- [COM Haleakala Port](https://services.arcgis.com/HQ0xoN0EzDPBOEci/arcgis/rest/services/COM_Radio_Tower_Coverage/FeatureServer/4/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Hawaiʻi Statewide GIS Program (ArcGIS Online) · 2026-12-19
- [Harbour Anchorage Area](https://services6.arcgis.com/7J7xKhWzm5wnlQir/arcgis/rest/services/FTRP_07_14_2024_WFL1/FeatureServer/65/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization 7J7xKhWzm5wnlQir · 2026-12-20
- [Aquatics/AQ\_ENC\_Public / Port Management Agreement (PMA) Boundaries](https://gis-dev.dnr.wa.gov/site3/rest/services/Aquatics/AQ_ENC_Public/MapServer/104/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · gis-dev.dnr.wa.gov · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 4,915, xml 243, geojson 158, csv 158.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
