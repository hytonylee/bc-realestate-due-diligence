# Neighbourhood Due Diligence Report (Claude skill)

Generate a structured, use-case-tailored research checklist for evaluating any Canadian neighbourhood in the province of British Columbia — with direct links to the data sources that matter.

## What this skill does

Given a target neighbourhood and use case, this skill produces:

- A 3-line summary snapshot with top priority research items
- A structured checklist across up to 10 research categories
- Specific, direct data source links for every signal
- Red flag callouts (flood plains, STR bans, contaminated sites) before the detail

## Use cases

| Use case | What gets weighted |
|---|---|
| **Family** | Schools, safety, parks, walkability, healthcare |
| **Investor (long-term rental)** | HPI trend, vacancy rate, rental yield, zoning/upzoning |
| **Investor (short-term rental)** | STR bylaws, occupancy benchmarks, tourism demand |
| **Commercial** | Foot traffic, zoning, BIA presence, daytime population, competitor density |

## Research categories covered

1. Market conditions (HPI, DOM, sales ratio)
2. Zoning and development pipeline
3. Transit and walkability (Walk Score, TransLink, commute time)
4. Schools — catchment + Fraser Institute rankings (family use)
5. Safety and crime (Statistics Canada CSI, local police maps)
6. Demographics and community (StatCan 2021 Census)
7. Amenities and liveability
8. Environmental and physical risk (flood, earthquake, wildfire, contaminated sites)
9. Investment signals — rental yield, CMHC vacancy, STR rules (investor use)
10. Commercial signals — zoning, foot traffic, BIA, vacancy (commercial use)

## Geographic focus

Canada-first, BC-primary. Most data sources cover all of Canada; BC-specific sources (BC Assessment, LTSA, BC Flood Mapping) are flagged clearly. Non-BC users can substitute equivalent provincial sources.

## Sources

This skill draws on publicly available data from:

- [CREA HPI Tool](https://www.crea.ca/housing-market-stats/mls-home-price-index/hpi-tool/)
- [CMHC Housing Data](https://www.cmhc-schl.gc.ca/en/data-and-research)
- [Statistics Canada Census Profile 2021](https://www12.statcan.gc.ca/census-recensement/2021/dp-pd/prof/index.cfm?Lang=E)
- [Fraser Institute BC School Rankings](https://www.fraserinstitute.org/school-performance)
- [BC Assessment](https://www.bcassessment.ca)
- [BC Land Title & Survey Authority](https://ltsa.ca)
- [Walk Score](https://www.walkscore.com)
- [BC Short-Term Rental Accommodation Act Registry](https://www2.gov.bc.ca/gov/content/housing-tenancy/short-term-rentals)
- [BC Flood Hazard Mapping](https://www2.gov.bc.ca/gov/content/environment/air-land-water/water/drought-flooding-dikes-dams/integrated-flood-hazard-management/flood-hazard-land-use-management)
- [Metro Vancouver Regional Planning](https://metrovancouver.org/services/regional-planning)

## Skill file

- `SKILL.md`
# bc-realestate-due-diligence
