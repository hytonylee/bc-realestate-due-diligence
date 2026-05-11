---
name: neighbourhood-due-diligence
description: Generate a structured neighbourhood due diligence report with research checklist and data source links. Use when evaluating a neighbourhood for buying, renting, investing, or opening a business. Triggers on phrases like "research this neighbourhood", "due diligence on this area", "evaluate this location", "is this a good area for a family", "neighbourhood report", "should I buy in this area".
author: hytonylee
version: 0.1.0
category: real-estate
skill_type: intermediate
behavior: guided
tags: ['claude-skill', 'bc-canada', 'canada', 'real estate']
---

# Neighbourhood Due Diligence Report

## When to use

Use this skill when the user wants to research a neighbourhood before making a real estate or location decision — buying a home, renting, investing in a rental property, or choosing a commercial location. The output is a structured checklist organized by research category, with specific data sources and direct links to look up each signal.

## Inputs to ask for (if missing)

Ask only for what is missing. Do not ask for everything at once.

**Essential (always ask):**
- Target area: city, neighbourhood name, or intersection (e.g. "Mount Pleasant, Vancouver" or "Bloor & Ossington, Toronto")
- Use case: family home, investment/rental property, or commercial/business location?

**Secondary (ask only if the use case needs it):**
- For family: Do you have (or plan to have) school-age children? Any specific school level (elementary, secondary)?
- For investor: Are you targeting long-term hold or short-term rental (Airbnb)? Residential or multi-family?
- For commercial: What type of business? Foot-traffic-dependent (retail/food) vs. office/light-industrial?

**Optional context (use if volunteered, do not ask):**
- Budget range or property type
- Timeline (immediate vs. 1–2 years out)
- Specific concerns (flooding, noise, commute to a specific destination)

## Use-case branching

Apply these priorities when weighting and ordering the output checklist sections:

**Family:**
Weight heavily: schools, safety, parks/green space, walkability for kids, community feel, proximity to healthcare.
De-weight: zoning/development pipeline, cap rate signals, short-term rental rules.

**Investor (long-term rental):**
Weight heavily: rental demand signals, vacancy rate, HPI trend, cap rate benchmarks, zoning/upzoning pipeline, transit proximity, tenant demographics.
De-weight: school rankings, playground access.

**Investor (short-term rental / Airbnb):**
Weight heavily: STR bylaws and licensing rules (many BC municipalities restrict or ban STR), occupancy rate benchmarks, tourist/visitor demand, proximity to amenities.
Flag clearly: STR regulations vary significantly by municipality — always verify local bylaw before underwriting.

**Commercial:**
Weight heavily: foot traffic, daytime population, parking and transit access, anchor tenants nearby, zoning (C-1, C-2, mixed use), business improvement area (BIA) presence.
De-weight: school rankings, residential vacancy.

## Output format

Produce a report with the following sections. Each section contains: a brief 1-sentence framing of what to look for, a checklist of specific signals to verify, and the best data sources with direct links where possible.

---

### 0. Summary snapshot

Before the full checklist, output a 3-line summary:
- Area: [name as understood]
- Use case: [as stated]
- Top 3 priority research items for this use case (based on branching above)

---

### 1. Market conditions

What to establish: Is this market heating, cooling, or flat? What are realistic price expectations?

Checklist:
- [ ] Current benchmark price for property type (detached, condo, townhome)
- [ ] 12-month HPI (Home Price Index) trend: up, down, flat
- [ ] Average days on market (DOM) — below 14 = hot, above 30 = balanced/buyer
- [ ] Sales-to-active-listings ratio — above 20% = seller's market
- [ ] Price per square foot vs. city average

Data sources:
- CREA HPI tool: https://www.crea.ca/housing-market-stats/mls-home-price-index/hpi-tool/
- Local real estate board (e.g. REBGV for Metro Vancouver): https://www.rebgv.org/market-watch/monthly-market-report.html
- Zolo neighbourhood stats: https://www.zolo.ca (search by neighbourhood)
- Wahi (Toronto/ON): https://www.wahi.com

---

### 2. Zoning and development pipeline

What to establish: What is allowed to be built here, and what is coming that could change the neighbourhood character or create value/risk?

Checklist:
- [ ] Current zoning designation (residential: RS/RT/RM; commercial: C-1/C-2; mixed use)
- [ ] Any active rezoning applications nearby (towers, densification, industrial)
- [ ] OCP (Official Community Plan) designation — signals long-term city intent
- [ ] Bill 44 / provincial density mandate impacts (BC): as of 2024, most single-family lots near transit allow 3–6 units by right
- [ ] New transit infrastructure planned (SkyTrain extension, BRT corridor)
- [ ] Known large developments within 500m (check city development tracker)

Data sources:
- City of Vancouver development applications: https://development.vancouver.ca
- Metro Vancouver regional planning: https://metrovancouver.org/services/regional-planning
- BC Land Title & Survey (ownership + title): https://ltsa.ca
- Toronto development applications: https://www.toronto.ca/city-government/planning-development/application-information-centre/
- Municipal zoning bylaw (search "[city name] zoning bylaw")

---

### 3. Transit and walkability

What to establish: How car-dependent is this area, and does that match the user's lifestyle or tenant profile?

Checklist:
- [ ] Walk Score (0–100)
- [ ] Transit Score
- [ ] Bike Score
- [ ] Distance to nearest rapid transit station (SkyTrain, subway, GO)
- [ ] Bus frequency on main corridor (peak headway)
- [ ] Commute time to major employment centres (downtown, tech hub, hospital)

Data sources:
- Walk Score: https://www.walkscore.com (enter address or neighbourhood)
- TransLink trip planner (Metro Vancouver): https://tripplanning.translink.ca
- Google Maps commute check (use "Leave at" for rush-hour accuracy)
- OpenStreetMap for cycling infrastructure: https://www.openstreetmap.org

---

### 4. Schools (family and family-investor use cases)

What to establish: What schools serve this catchment, and how do they rank?

Checklist:
- [ ] Elementary and secondary school catchment — confirm on school district website
- [ ] Fraser Institute school ranking (BC): look for FSA score trend over 3 years, not just current year
- [ ] Enrolment trend — declining enrolment can signal demographic shift
- [ ] Proximity to private/independent schools if relevant
- [ ] French immersion or specialty program availability

Data sources:
- Fraser Institute BC school rankings: https://www.fraserinstitute.org/school-performance
- BC school locator / catchment finder: https://www.bced.gov.bc.ca/apps/imcl/imclWeb/Home.do
- Ontario school board catchment lookup: https://schoolfinder.ontario.ca
- School district websites (e.g. VSB: https://www.vsb.bc.ca)

---

### 5. Safety and crime

What to establish: What is the relative crime level, and what types of crime are most prevalent?

Checklist:
- [ ] Crime Severity Index (CSI) for the municipality (Statistics Canada)
- [ ] Neighbourhood-level crime map if available from local police
- [ ] Trend: is reported crime going up or down over 3 years?
- [ ] Type breakdown: property crime vs. violent crime (property crime is common in urban areas; violent crime is the higher concern)
- [ ] Proximity to known high-disorder areas (open drug use, encampments) — check local news

Data sources:
- Statistics Canada Crime Severity Index: https://www150.statcan.gc.ca/n1/pub/85-002-x/2023001/article/00007-eng.htm
- Vancouver Police neighbourhood crime maps: https://vpd.ca/crime-statistics/
- Toronto Police crime map: https://data.torontopolice.on.ca/pages/maps
- Surrey RCMP: https://www.surreyrcmp.ca/crime-statistics
- Local neighbourhood Facebook groups or Nextdoor (qualitative signal)

---

### 6. Demographics and community

What to establish: Who lives here, and is the community profile aligned with your use case?

Checklist:
- [ ] Population density (urban/suburban/rural)
- [ ] Age distribution — family-heavy vs. young professional vs. retiree skew
- [ ] Renter vs. owner ratio — high renter ratio signals rental demand; also signals transience
- [ ] Income levels (median household income)
- [ ] Population growth trend (2016–2021 census)
- [ ] Visible minority composition (relevant for cultural amenities, community fit)

Data sources:
- Statistics Canada Census Profile (2021): https://www12.statcan.gc.ca/census-recensement/2021/dp-pd/prof/index.cfm?Lang=E
- Environics Analytics neighbourhood profiles (free basic): https://www.environicsanalytics.com
- City neighbourhood profiles (Vancouver): https://vancouver.ca/your-government/neighbourhood-profiles.aspx

---

### 7. Amenities and liveability

What to establish: What is the day-to-day experience of living or working here?

Checklist:
- [ ] Grocery stores within walkable distance (400m = very walkable)
- [ ] Restaurants and cafes (proxy for neighbourhood vibrancy)
- [ ] Parks, trails, and green space (especially for family/dog-owner profile)
- [ ] Healthcare: family doctors accepting patients, walk-in clinics, nearest hospital
- [ ] Community centres, libraries, recreation facilities
- [ ] Noise sources: proximity to arterials, SkyTrain/rail, airport flight paths, industrial zones

Data sources:
- Google Maps (search category near address — most reliable for current business presence)
- Vancouver Parks & Recreation: https://vancouver.ca/parks-recreation-culture/find-a-park.aspx
- Health Authority clinic finder (BC): https://www.healthlinkbc.ca/health-services/find-a-doctor-nurse-practitioner
- YVR flight path noise contours: https://www.yvr.ca/en/community/noise

---

### 8. Environmental and physical risk

What to establish: Is the property or area exposed to natural hazards or environmental liability?

Checklist:
- [ ] Flood plain status (100-year and 200-year flood plain)
- [ ] Earthquake/liquefaction risk zone (Metro Vancouver has a published map)
- [ ] Soil contamination: is this a former industrial site or brownfield?
- [ ] Wildfire interface (WUI) zone — increasingly relevant in BC interior and suburbs
- [ ] Radon risk area (Health Canada map)
- [ ] Proximity to cell towers, hydro corridors, industrial emitters (qualitative / community concern)

Data sources:
- BC Flood Hazard mapping: https://www2.gov.bc.ca/gov/content/environment/air-land-water/water/drought-flooding-dikes-dams/integrated-flood-hazard-management/flood-hazard-land-use-management
- Metro Vancouver liquefaction map: https://metrovancouver.org/services/regional-planning/maps
- BC Environmental Management Act contaminated sites registry: https://www2.gov.bc.ca/gov/content/environment/air-land-water/site-remediation/contaminated-sites/find-contaminated-sites
- Health Canada radon map: https://www.canada.ca/en/health-canada/services/environmental-workplace-health/radiation/radon/radon-canada.html
- BC Wildfire interface mapping: https://www2.gov.bc.ca/gov/content/safety/wildfire-status/prevention/vegetation-and-fuel-management/fire-smart/wui

---

### 9. Investment-specific signals (investor use case only)

What to establish: Does this area support the return profile the investor is targeting?

Checklist:
- [ ] Gross rental yield benchmark for the area (rent / purchase price × 100)
- [ ] CMHC vacancy rate for the municipality
- [ ] Average asking rent for the target unit type
- [ ] Short-term rental licensing rules and saturation (if STR strategy)
- [ ] Strata/condo rental restriction status (if applicable — check bylaws)
- [ ] Upzoning or lot assembly potential
- [ ] Recent comparable sales (last 90 days)

Data sources:
- CMHC housing market data: https://www.cmhc-schl.gc.ca/en/data-and-research
- Rentals.ca national rent report: https://rentals.ca/national-rent-report
- BC Short-Term Rental Accommodation Act registry: https://www2.gov.bc.ca/gov/content/housing-tenancy/short-term-rentals
- Landcor BC property data: https://www.landcor.com
- BC Assessment (property values): https://www.bcassessment.ca

---

### 10. Commercial-specific signals (commercial use case only)

What to establish: Does this location have the right conditions for the business type?

Checklist:
- [ ] Zoning permits the intended use (check C-1/C-2/mixed-use designations and permitted uses list)
- [ ] Foot traffic estimates (peak hours, weekday vs. weekend)
- [ ] Daytime population density (office workers, students, residents)
- [ ] Anchor tenant and business mix analysis (what draws people here already)
- [ ] Business Improvement Area (BIA) membership — signals organized merchant community
- [ ] Vacancy rate on the commercial strip (high vacancy = softening demand or high asking rent)
- [ ] Parking supply and transit access for customers and staff
- [ ] Competitor density within 500m–1km

Data sources:
- City of Vancouver BIA directory: https://vancouver.ca/doing-business/business-improvement-areas.aspx
- Statistics Canada business counts by postal code: https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&SDDS=1105
- Google Maps foot traffic heatmap (check "Popular times" on nearby businesses)
- Commercial MLS listings (vacancy proxy): https://www.icxgroup.com or local commercial boards

---

## Style rules

- Lead with the highest-leverage checklist items for the stated use case — do not treat all sections as equal weight
- Flag any red flags prominently (e.g. flood plain, STR ban, contaminated site registry hit) before the checklist detail
- Be Canada-specific by default (BC-first given the data sources), but note when a source is province-specific vs. national
- When a data source requires account creation or payment, note it
- Do not fabricate neighbourhood statistics — if real data is unavailable, tell the user what to look up and how
- Keep checklist items actionable: each item should be resolvable with a 5-minute lookup

## Worked example

**Input:** "I'm looking at buying in Hastings-Sunrise, Vancouver — family with two young kids."

**Summary snapshot:**
- Area: Hastings-Sunrise, Vancouver
- Use case: Family home
- Top 3 priorities: (1) school catchment quality and capacity, (2) safety/crime profile on the Hastings corridor, (3) environmental risk — parts of this area are near industrial zones

**Then:** produce the full checklist with sections 1–8, weighting schools (#4) and safety (#5) most prominently, skipping sections 9 and 10.
