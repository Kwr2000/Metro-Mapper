# Validation report — 2026-12-04 07:02 UTC

Hard checks passed.
New data published.

## Hard checks

| check | result | detail |
|---|---|---|
| Every layer has a source, an as-of date and at least half of last month's features | ✅ pass | 63 layers (63 live) |
| No demographic field feeds any score, ranking or value input | ✅ pass | 3 score(s) declared |
| No personal fields in published files | ✅ pass | 12 published files scanned |
| APD block-group counts add up to APD's total for the same period | ✅ pass | block groups in APD area 83,252; APD total 86,968 less 439 without a block group and 3,277 in block groups outside the APD area = 83,252 |

## Soft checks

| check | result | detail |
|---|---|---|
| Block-group rankings match H3 res-8 hexagons (Spearman ≥ 0.8) | ✅ pass | 14 of 14 attributes at or above target |
| Due adapters refreshed successfully | ⚠️ check | 2 of 4 succeeded |
| No layer shows test data or is out of date | ⚠️ check | 10 layer(s) to look at |
| Tract appraisal-based values vs HMDA property values (Phase 2+) | — skipped | not applicable yet |
| ZIP medians vs Redfin/Zillow (Phase 2+) | — skipped | not applicable yet |

**Block-group rankings match H3 res-8 hexagons (Spearman ≥ 0.8)**

- bike_basket (access, 1,087 areas): 0.99
- walk_basket (access, 596 areas): 0.97
- bike_grocery (access, 1,147 areas): 0.96
- walk_grocery (access, 951 areas): 0.95
- bike_park (access, 1,161 areas): 0.87
- walk_park (access, 1,106 areas): 0.87
- bike_school (access, 1,159 areas): 0.91
- walk_school (access, 1,066 areas): 0.91
- transit_per_hour (access, 1,205 areas): 0.85
- density_part1 (apd, 605 areas): 0.91
- rate_part1 (apd, 601 areas): 0.85
- rate_violent (apd, 601 areas): 0.86
- flood_share_1pct (fema_nfhl, 1,194 areas): 0.82
- rate_part1 (dps_agency, 1,200 areas): 0.93

**Due adapters refreshed successfully**

- access: failed — previous data kept (ValueError: access: OSM download failed (URLError); HTTP 502)
- fema_nfhl: failed — previous data kept (ValueError: nfhl_0: HTTP 500)

**No layer shows test data or is out of date**

- access_basket_bike: stale
- access_basket_walk: stale
- access_grocery_bike: stale
- access_grocery_walk: stale
- access_park_bike: stale
- access_park_walk: stale
- access_school_bike: stale
- access_school_walk: stale
- access_transit: stale
- flood_share: stale

## Refresh runs

| adapter | why | status | features | calls |
|---|---|---|---|---|
| access | last live success 2026-10-28 | failed | 0 | 1 |
| apd | last live success 2026-10-25 | success | 1,210 | 4 |
| fema_nfhl | last live success 2026-10-29 | failed | 0 | 2 |
| fhfa_hpi | last live success 2026-10-28 | success | 143 | 1 |

## Layers

| layer | features | last month | as of | note |
|---|---|---|---|---|
| access_basket_bike | 1,206 | 1,206 | 2026-10-28 |  |
| access_basket_walk | 1,206 | 1,206 | 2026-10-28 |  |
| access_grocery_bike | 1,206 | 1,206 | 2026-10-28 |  |
| access_grocery_walk | 1,206 | 1,206 | 2026-10-28 |  |
| access_park_bike | 1,206 | 1,206 | 2026-10-28 |  |
| access_park_walk | 1,206 | 1,206 | 2026-10-28 |  |
| access_school_bike | 1,206 | 1,206 | 2026-10-28 |  |
| access_school_walk | 1,206 | 1,206 | 2026-10-28 |  |
| access_transit | 1,206 | 1,206 | 2026-10-28 |  |
| acs_age_18_34_share_bg | 1,206 | 1,206 | 2024-12-31 |  |
| acs_age_18_34_share_tract | 471 | 471 | 2024-12-31 |  |
| acs_age_65_plus_share_bg | 1,206 | 1,206 | 2024-12-31 |  |
| acs_age_65_plus_share_tract | 471 | 471 | 2024-12-31 |  |
| acs_bachelors_plus_share_bg | 1,206 | 1,206 | 2024-12-31 |  |
| acs_bachelors_plus_share_tract | 471 | 471 | 2024-12-31 |  |
| acs_family_children_share_bg | 1,206 | 1,206 | 2024-12-31 |  |
| acs_family_children_share_tract | 471 | 471 | 2024-12-31 |  |
| acs_hispanic_latino_share_bg | 1,206 | 1,206 | 2024-12-31 |  |
| acs_hispanic_latino_share_tract | 471 | 471 | 2024-12-31 |  |
| acs_median_age_bg | 1,206 | 1,206 | 2024-12-31 |  |
| acs_median_age_tract | 471 | 471 | 2024-12-31 |  |
| acs_median_gross_rent_bg | 1,206 | 1,206 | 2024-12-31 |  |
| acs_median_gross_rent_tract | 471 | 471 | 2024-12-31 |  |
| acs_median_home_value_bg | 1,206 | 1,206 | 2024-12-31 |  |
| acs_median_home_value_tract | 471 | 471 | 2024-12-31 |  |
| acs_median_household_income_bg | 1,206 | 1,206 | 2024-12-31 |  |
| acs_median_household_income_tract | 471 | 471 | 2024-12-31 |  |
| acs_median_year_built_bg | 1,206 | 1,206 | 2024-12-31 |  |
| acs_median_year_built_tract | 471 | 471 | 2024-12-31 |  |
| acs_nh_aian_share_bg | 1,206 | 1,206 | 2024-12-31 |  |
| acs_nh_aian_share_tract | 471 | 471 | 2024-12-31 |  |
| acs_nh_asian_share_bg | 1,206 | 1,206 | 2024-12-31 |  |
| acs_nh_asian_share_tract | 471 | 471 | 2024-12-31 |  |
| acs_nh_black_share_bg | 1,206 | 1,206 | 2024-12-31 |  |
| acs_nh_black_share_tract | 471 | 471 | 2024-12-31 |  |
| acs_nh_nhpi_share_bg | 1,206 | 1,206 | 2024-12-31 |  |
| acs_nh_nhpi_share_tract | 471 | 471 | 2024-12-31 |  |
| acs_nh_some_other_share_bg | 1,206 | 1,206 | 2024-12-31 |  |
| acs_nh_some_other_share_tract | 471 | 471 | 2024-12-31 |  |
| acs_nh_two_or_more_share_bg | 1,206 | 1,206 | 2024-12-31 |  |
| acs_nh_two_or_more_share_tract | 471 | 471 | 2024-12-31 |  |
| acs_nh_white_share_bg | 1,206 | 1,206 | 2024-12-31 |  |
| acs_nh_white_share_tract | 471 | 471 | 2024-12-31 |  |
| acs_one_person_share_bg | 1,206 | 1,206 | 2024-12-31 |  |
| acs_one_person_share_tract | 471 | 471 | 2024-12-31 |  |
| acs_owner_occupied_share_bg | 1,206 | 1,206 | 2024-12-31 |  |
| acs_owner_occupied_share_tract | 471 | 471 | 2024-12-31 |  |
| acs_population_bg | 1,206 | 1,206 | 2024-12-31 |  |
| acs_population_tract | 471 | 471 | 2024-12-31 |  |
| acs_under_18_share_bg | 1,206 | 1,206 | 2024-12-31 |  |
| acs_under_18_share_tract | 471 | 471 | 2024-12-31 |  |
| apd_part1_density | 1,206 | 1,206 | 2026-11-30 |  |
| apd_part1_rate | 1,206 | 1,206 | 2026-11-30 |  |
| apd_violent_rate | 1,206 | 1,206 | 2026-11-30 |  |
| block_groups | 1,206 | 1,206 | 2020-01-01 |  |
| elections_president_2024 | 553 | 553 | 2024-11-05 |  |
| elections_turnout_2024 | 553 | 553 | 2024-11-05 |  |
| flood_share | 1,206 | 1,206 | 2026-10-29 |  |
| safety_agency_rate | 1,206 | 1,206 | 2025-12-31 |  |
| school_campuses | 596 | 596 | 2026-10-25 |  |
| school_district_ratings | 31 | 31 | 2026-10-25 |  |
| school_districts | 31 | 31 | 2026-10-25 |  |
| tracts | 471 | 471 | 2020-01-01 |  |
