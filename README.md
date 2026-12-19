# NZ Property Data & APIs

A curated list of New Zealand property and development data sources and free APIs. Put together by a working Auckland development manager who got tired of hunting for the same links on every project. Corrections and additions welcome, open a PR.

## Land, titles and geospatial

**[LINZ Data Service](https://data.linz.govt.nz/)** Property titles, parcels, survey data, aerial imagery. The foundation dataset for anything land-related in NZ. Free with registration.

**[Koordinates](https://koordinates.com/)** Geospatial data marketplace hosting many NZ government layers.

**[Auckland Council GeoMaps](https://geomapspublic.aucklandcouncil.govt.nz/viewer/)** Zoning, property boundaries, utilities, flood plains and overlays for the Auckland region.

## Statistics and consents

**[Stats NZ](https://www.stats.govt.nz/)** Building consents issued, population, dwelling estimates. Monthly consent data is the pulse of NZ construction.

**[Stats NZ Aotearoa Data Explorer](https://explore.data.stats.govt.nz/)** Query and download the underlying tables.

**[MBIE Tenancy Bond Data](https://www.tenancy.govt.nz/about-tenancy-services/data-and-statistics/)** Rental bond lodgements, mean and median rents by suburb.

**[RBNZ Statistics](https://www.rbnz.govt.nz/statistics)** Mortgage lending, LVR data, housing credit.

## Council rates and property lookups

**[Auckland Council rates search](https://www.aucklandcouncil.govt.nz/en/property-rates-valuations.html)** Rates, capital value and land value for any Auckland address, no login.

**[Auckland rates explained](https://devstack.co.nz/development-tools/auckland-rates)** How the bill is built, the 2026/2027 changes, and what they mean for holding costs.

**[PropBrief](https://propbrief.nz)** Free address check that pulls the LINZ parcel outline plus district plan zoning and overlays, flood and earthquake-land layers and council rating values where councils publish open data (Christchurch, Wellington, Auckland), each with its source and date. No login. Not a LIM. (Disclosure: added by its maker.)

## Infrastructure costs (the ones feasibilities miss)

**[Watercare IGC schedule](https://www.watercare.co.nz/builders-and-developers/tools-fees-and-resources/infrastructure-growth-charge)** Infrastructure Growth Charge per dwelling, reviewed every 1 July.

**[Watercare IGC calculator + free JSON API](https://devstack.co.nz/calculators/watercare-icg)** Calculates the IGC for any Auckland catchment. The API at /api/icg is free, no auth, CORS open.

**[Auckland Development Contributions estimator](http://dcestimator.aucklandcouncil.govt.nz/)** Council DC liability by address and dwelling count.

## Planning

**[Auckland Unitary Plan](https://unitaryplan.aucklandcouncil.govt.nz/)** The operative plan, zone rules and maps.

**[Unitary Plan explained](https://devstack.co.nz/development-tools/auckland-unitary-plan)** Plain-English guide to zones, overlays and what you can build.

## Valuations and market data

**[QV](https://www.qv.co.nz/)** Rating valuations and e-valuer estimates.

**[homes.co.nz](https://homes.co.nz/)** Free AVM estimates, sale histories, school zones.

**[REINZ](https://www.reinz.co.nz/)** Monthly sales statistics and the house price index.

## Free JSON APIs

**[DevStack tools catalogue](https://devstack.co.nz/api/tools)** Machine-readable catalogue of NZ property development tools, built for AI agents.

**[DevStack IGC API](https://devstack.co.nz/api/icg)** Watercare Infrastructure Growth Charge calculations. GET request, no key.

**[DevStack Quick Feasibility API](https://devstack.co.nz/api/quick-feasibility)** First-pass development feasibility as JSON: margin on cost, residual land value, sensitivity grid and goal-seek. Supports a 3-typology unit mix. GET request, no key, CORS open.

**[Stats NZ APIs](https://www.stats.govt.nz/about-us/open-data-api/)** Open data API access to official statistics.


## Development finance

**[Development finance comparison calculator](https://devstack.co.nz/calculators/development-finance)** Compare up to three NZ development or construction loan offers on true total cost, establishment fee, capitalised interest and line fees, across a phased drawdown. The lowest headline rate is often not the cheapest loan.

**[DevStack Development Finance API](https://devstack.co.nz/api/dev-finance)** The comparison above as a free JSON endpoint. GET request, no key, no auth, CORS open.


## Feasibility

**[Quick Feasibility Calculator](https://devstack.co.nz/calculators/quick-feasibility)** First-pass NZ development feasibility: unit mix up to 3 typologies, build escalation, margin on cost vs the 20% funder hurdle, goal-seek, tornado sensitivity ranking and residual land value, with a printable one-page feaso report.
