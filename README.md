<p align="center"><img src="assets/banner.svg" width="100%" alt="Ukraine: 1,557 API endpoints for AI agents. agentpopulation.com."></p>

# Ukraine API endpoints

**1,557 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 28 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Ukraine_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 1,557.

Selection rule: rows where `country` is `UA` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Ukraine_API_Endpoints_AgentPopulation_part01.csv.gz` | 1,557 |
| `data/Ukraine_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Ukraine_API_Services_AgentPopulation.csv` | 28 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| api.spending.gov.ua | api.spending.gov.ua | 315 |
| gis.kyivcity.gov.ua | gis.kyivcity.gov.ua | 299 |
| LLC GEOSPATIAL SOLUTIONS AGENCY “AGEORA" (ArcGIS Online) | services-eu1.arcgis.com | 214 |
| Тернопільська міська рада (ArcGIS Online) | services-eu1.arcgis.com | 117 |
| opendata.nas.gov.ua | opendata.nas.gov.ua | 106 |
| data.gov.ua | data.gov.ua | 88 |
| ТОВ "ОДЕСЬКА ПРОЕКТНА ЗЕМЛЕВПОРЯДНА ГРУПА" (ArcGIS Online) | services-eu1.arcgis.com | 76 |
| Житомирська спеціалізована школа № 20 (ArcGIS Online) | services4.arcgis.com | 65 |
| MagneticOne Municipal Technologies (ArcGIS Online) | services8.arcgis.com | 53 |
| ГС Всесвітній фонд природи України (ArcGIS Online) | services-eu1.arcgis.com | 42 |

## Examples

- [Державний реєстр свідоцтв про реєстрацію авторського права на твір](https://sis.nipo.gov.ua/api/v1/open-data/?obj_type=10) · sis.nipo.gov.ua · 2026-12-16
- [Перелік інвестиційних договорів, додатків, додаткових угод та інші матеріалів до](http://api.spending.gov.ua/api/v2/disposers/contracts?disposerId=40293230) · api.spending.gov.ua · 2026-12-16
- [2.26. Перелік укладених договорів КЗ ЗДО "Яблунька" ВМР"](http://api.spending.gov.ua/api/v2/disposers/contracts?disposerId=38309246) · api.spending.gov.ua · 2026-12-16
- [Parking/Паркувальні\_місця / Паркувальні місця](https://gis.kyivcity.gov.ua/server/rest/services/Parking/%D0%9F%D0%B0%D1%80%D0%BA%D1%83%D0%B2%D0%B0%D0%BB%D1%8C%D0%BD%D1%96_%D0%BC%D1%96%D1%81%D1%86%D1%8F/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · gis.kyivcity.gov.ua · 2026-12-16
- [Results of Experimental–Numerical Modeling of Smoke Flow under Various Temperatu](https://opendata.nas.gov.ua/api/datasets/:persistentId/?persistentId=doi:10.48788/DVUA/9HBL0K) · opendata.nas.gov.ua · 2026-12-16

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 1,512, xml 19, csv 14, geojson 12.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
