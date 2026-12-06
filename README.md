# Data for the article "Optimising county relief stocks for eight-hour delivery when two earthquakes damage depots"

Citation: to be added on publication.

This repository holds the data needed to check the numbers of the article: the input tables of the case study of western Sichuan, China, the tables behind the results, tables and figures of the article, and the sources of the inputs. The algorithm code will be released upon article acceptance.

All files are comma-separated UTF-8 text with one header row. Stock, need and shortage are measured in persons, the number of people that the supplies can serve. Times are in hours (h) and distances in kilometres (km). Results are given at the precision of the computation; the article rounds them. Counties carry their romanised names; `Chengdu` in an origin column is the central relief depot in Chengdu, called the hub in the article. Lists inside a cell are separated by semicolons.

## Files

| File | Rows | Content | In the article | Licence |
|---|---:|---|---|---|
| `inputs/counties.csv` | 39 | county-level units, populations, seat coordinates and existing stocks | Section 5.1, Section 5.2 | ODbL 1.0 |
| `inputs/driving_time_h.csv` | 1,560 | fastest driving times from the hub and the county depots to the county seats | Figure 3, Figure 5, Section 5.1 | ODbL 1.0 |
| `inputs/seat_distance_km.csv` | 39 | great-circle distances between the county seats | Section 3.2 | ODbL 1.0 |
| `inputs/parameters.csv` | 13 | parameters, baselines and other values | Table 3 | CC BY 4.0 |
| `inputs/earthquake_anchors.csv` | 3 | intensity zones and relocations of three earthquakes | Section 5.2 | CC BY 4.0 |
| `results/table5_hub_reach.csv` | 6 | county seats and population beyond the hub | Table 5 | ODbL 1.0 |
| `results/table6_requirement.csv` | 6 | existing network and least additional stock at six driving budgets | Table 6, Section 6.2 | CC BY 4.0 |
| `results/table7_staircase.csv` | 4 | the stock requirement by interval of the driving budget | Table 7 | CC BY 4.0 |
| `results/table9_placement.csv` | 2 | targeted and proportional placement | Table 9 | CC BY 4.0 |
| `results/fig4_staircase_grid.csv` | 116 | stock requirement and safe stock ratio on a grid of driving budgets | Figure 4 | CC BY 4.0 |
| `results/fig4_steps.csv` | 47 | exact positions of the steps of these curves | Figure 4, Table 7 | CC BY 4.0 |
| `results/fig6_backup_depth.csv` | 39 | backup depth of every county at 5 h | Figure 6a | ODbL 1.0 |
| `results/fig6_multiplier_check.csv` | 56 | co-exposure multiplier on synthetic instances | Figure 6b | CC BY 4.0 |
| `results/fig7_frontier.csv` | 44 | security frontier, optimal and proportional placement | Figure 7 | CC BY 4.0 |
| `results/fig8_sensitivity.csv` | 36 | stock requirement with one assumption changed at a time | Figure 8 | CC BY 4.0 |
| `results/text_tier_limits.csv` | 2 | counties without an outside source within the limits of the 2024 notice | Section 6.1 | ODbL 1.0 |
| `results/text_depot_ranges.csv` | 2 | smallest and largest addition at the necessary depots | Section 6.5 | CC BY 4.0 |
| `results/text_mobile_reserve.csv` | 3 | stock requirement with a mobile reserve | Section 6.4 | CC BY 4.0 |
| `results/text_planning_difference.csv` | 3 | planning difference and upgrade requirement | Section 6.5 | CC BY 4.0 |
| `results/text_link_budgets.csv` | 4 | stock requirement with different budgets on hub and county links | Section 6.5 | CC BY 4.0 |
| `results/text_hub_capacity.csv` | 3 | critical hub capacity | Section 6.6 | CC BY 4.0 |
| `results/text_road_closures.csv` | 134 | one closed corridor at a time | Section 6.7, Section 7.2 | CC BY 4.0 |
| `results/text_footprint_check.csv` | 3 | footprints against the official intensity zones | Section 6.7 | ODbL 1.0 |
| `sources/data_sources.csv` | 21 | sources of the inputs |  | CC BY 4.0 |
| `sources/road_time_comparison.csv` | 18 | comparison with public mileages and travel times | Section 7.3 | ODbL 1.0 |
| `sources/osm_class_correspondence.csv` | 4 | OpenStreetMap road classes, highway classes and class speeds | Section 5.1 | CC BY 4.0 |

## Inputs

**inputs/counties.csv**: the 39 county-level units of the prefectures of Ganzi (18), Aba (13) and Ya'an (8).
- `county`, `county_zh`: romanised and Chinese name; `prefecture`: prefecture or prefecture-level city.
- `population_2020`: resident population at the census of 1 November 2020 (persons).
- `seat_lat`, `seat_lon`: latitude and longitude (degrees, WGS 84) of the road-network node at which the county seat is attached; the distances of `seat_distance_km.csv` are computed between these points.
- `existing_stock_persons`: baseline existing stock of the county depot, 0.1 times the population (persons).

**inputs/driving_time_h.csv**: 1,560 rows, one for each origin (the hub and the 39 county depots) and each destination county seat.
- `origin`, `origin_type` (`hub` or `county depot`; each county depot is at its county seat), `destination`.
- `driving_time_h`: time of the fastest route (h) over the road network at the class speeds (80 km/h on motorway, 60 km/h on trunk, 40 km/h on primary, 30 km/h on secondary; links take the speed of their class), without congestion or stops, including a connector of 2 km driven at 30 km/h at the destination seat. The time from a depot to its own seat is this connector time. The road graph built from the OpenStreetMap extract, including the hub, the 39 seat nodes and their connectors, has 41,386 nodes and 67,551 edges.

**inputs/seat_distance_km.csv**: great-circle distances (km) between the county seats, a symmetric 39 x 39 matrix with rows and columns in the order of `county`, computed with the haversine formula and an Earth radius of 6,371.0088 km from the coordinates in `counties.csv`. These distances define the footprints of the earthquakes.

**inputs/parameters.csv**: the parameters of Table 3. `baseline` and `other_values` (the values examined besides the baseline), `unit`, and `basis` (O: official document; D: derived from data of three earthquakes or from reported stocks; A: assumption). The last row lists the 12 counties of the catalogue-based event family.

**inputs/earthquake_anchors.csv**: the three earthquakes that set the footprint radius and the share needing relief (Section 5.2).
- `area_IX_km2` to `area_VI_km2`: areas of the intensity zones of the official intensity maps; `area_VIII_and_above_km2`, `area_VII_and_above_km2`, `area_VI_and_above_km2`: cumulative areas.
- `radius_..._km`: radius of the circle with the same area, sqrt(area / pi).
- `counties_in_VII_zone`, `n_counties_in_VII_zone`: counties of the case named in the official text for the zones of intensity VII and above. `county_list_complete` is False where the text names only the counties at the ends of each zone, so that the list is a lower bound.
- `population_of_VII_zone_counties`: their population in 2020; `relocated_persons`: people relocated, with the term used by the source (`relocation_term`) and the time of the figure (`relocation_figure_as_of`); `share_needing_relief` = `relocated_persons` / `population_of_VII_zone_counties`.

## Scenarios

The scenarios follow from the rules below applied to `counties.csv` and `seat_distance_km.csv`, so no scenario file is included.
- One-event family: one scenario per county, the earthquake striking that county (39 scenarios).
- Two-event family: the 39 single events and every pair of distinct counties struck at once, 39 + 741 = 780 scenarios.
- Footprint: an earthquake striking county e affects every county whose seat lies within the footprint radius r of the seat of e (`seat_distance_km` at most r; baseline 40 km). The affected counties of a scenario are the union of the footprints of its earthquakes.
- In every affected county a share s of the population needs relief (baseline 0.2). Every county depot of an affected county keeps the fraction rho of its stock (baseline 0.2); the other depots are intact, and a helping depot keeps the share beta of its existing stock for its own county (baseline 0).
- Catalogue-based family: the single events and pairs of the 12 counties listed in `parameters.csv` only.
- A depot or the hub can supply county i only if its driving time to the seat of i (`driving_time_h.csv`) does not exceed the driving budget T. The hub's stock is taken as ample.

## Results

Driving budgets T are in hours; `event_family` is `one event`, `up to two events` or `catalogue-based`; `retained_fraction_rho` 1 means intact depots and 0.2 co-exposed depots. Unless stated otherwise the other parameters are at their baselines. The stock requirement is the least additional stock X* (persons) with which the standard is met.

**results/table5_hub_reach.csv** (Table 5): `delivery_target_h` and `dispatch_time_h` give the driving budget `driving_budget_h`; `seats_beyond_hub`, `population_beyond_hub` and `population_share_beyond_hub` (fraction of the 3,364,621 inhabitants) for the seats whose driving time from the hub exceeds the budget.

**results/table6_requirement.csv** (Table 6 and Section 6.2): one row per driving budget.
- `existing_scenarios_with_shortage`, `existing_largest_shortage_persons`: existing network, two-event family, co-exposed depots; `existing_counties_short_in_every_dispatch`: counties that, in some scenario, are short in every dispatch attaining the shortage of that scenario.
- `stock_requirement_..._persons`: X* for one event or up to two events, with intact or co-exposed depots.
- `necessary_depots_two_events_coexposed`: depots found necessary: with the addition at the depot limited to 1 person, no plan meets the standard or X* rises by more than 0.001 persons (Appendix B).
- `existing_one_event_...`: the same test of the existing network for single events; `existing_equal_stocks_...`: the same total existing stock spread equally over the 39 counties, two-event family.

**results/table7_staircase.csv** (Table 7): one row per interval of the driving budget, from `interval_from_h` (a step position, or the smallest budget examined) to `interval_to_h`. `depots_reaching_Shiqu` are the county depots other than its own that reach Shiqu within `budget_evaluated_h`, a budget inside the interval at which the values are read; `depot_arriving_at_interval_start` is the depot whose arrival opens the interval. `safe_stock_ratio_kappa` and `largest_share_carried` refer to up to two events with co-exposed depots.

**results/table9_placement.csv** (Table 9): up to two events, co-exposed depots. Largest shortage that remains with no addition, with X* placed in proportion to population, and with X* placed optimally; `proportional_total_addition_meeting_standard_persons`: least total addition with which the proportional placement meets the standard; `ratio_proportional_to_stock_requirement`: that total divided by X*.

**results/fig4_staircase_grid.csv** (Figure 4): the stock requirement and the safe stock ratio on the grid of driving budgets from 5 to 12 h in steps of 0.25 h. `safe_stock_ratio_kappa`: county stock per person needing relief at which no addition is required, kappa = `uniform_stock_per_inhabitant_needed` / s, where `uniform_stock_per_inhabitant_needed` is the smallest stock, as a fraction of the population held in every county, that meets the standard with no addition. `largest_share_carried` = 0.1 / kappa, the largest share of the population needing relief that stocks of 10% of the population can carry.

**results/fig4_steps.csv** (Figure 4, Table 7): between grid budgets the two quantities are step functions; they change only at the driving times listed here (`step_position_h`), where the county pairs in `depot_pairs_entering_budget` (origin->destination) come within the budget. `value_below_step` and `value_above_step` are the values just below and from the step on.

**results/fig6_backup_depth.csv** (Figure 6a): `backup_depth_5h`, the backup depth of the county at a driving budget of 5 h: the number of other county depots that reach its seat within the budget, counted from `driving_time_h.csv` (the hub is not counted). `reached_by_hub_5h`: whether the hub reaches the seat within the budget.

**results/fig6_multiplier_check.csv** (Figure 6b): synthetic instances with `backup_depots_n` backup depots, of which a second earthquake may damage any `damaged_backups_m`, and a shortage of 6 persons before any addition. `stock_requirement_formula_persons`: the value of Proposition 1; `stock_requirement_programme_persons`: the value returned by the sizing programme; empty where no finite stock suffices (`outcome` infeasible). The co-exposure multiplier is the stock requirement divided by the shortage.

**results/fig7_frontier.csv** (Figure 7): largest shortage `largest_shortage_persons` that remains when the total addition `total_addition_persons` (`addition_multiple_of_stock_requirement` times X*) is placed optimally or in proportion to population; up to two events, co-exposed depots.

**results/fig8_sensitivity.csv** (Figure 8): up to two events, one assumption changed at a time. `factor`: rho, beta, sigma0, s, r_km (footprint radius), equal_stocks (the same total existing stock in equal amounts) or event_family (catalogue-based); `is_baseline` marks the baseline level. `outcome` infeasible: no fixed stock meets the standard, and `least_mobile_reserve_persons` is the smallest mobile reserve with which it is met.

**results/text_tier_limits.csv** (Section 6.1): limits of the 2024 notice, 6, 8 and 10 h from the dispatch order for supplies from another county depot, from the seat of the county's own prefecture and from the hub, less the dispatch time. Counties with no outside source within these limits and their population.

**results/text_depot_ranges.csv** (Section 6.5): up to two events, co-exposed depots. Smallest and largest addition that a necessary depot receives over all plans attaining X*, and X* when the addition at that depot is limited to 1 person.

**results/text_mobile_reserve.csv** (Section 6.4): X* of the fixed stock when a mobile reserve of `mobile_reserve_persons` is held; up to two events, co-exposed depots.

**results/text_planning_difference.csv** (Section 6.5): shortening the driving budget from `budget_from_h` to `budget_to_h`. `planning_difference_persons` = X*(to) - X*(from); `upgrade_requirement_persons`: least stock to add to the plan built for the longer budget to meet the standard at the shorter one.

**results/text_link_budgets.csv** (Section 6.5): X* when the links from the hub and the links between county depots and seats are held at different driving budgets.

**results/text_hub_capacity.csv** (Section 6.6): smallest stock that the hub must be able to send in a single scenario for X* to stay unchanged, and its ratio to the design capacity of the hub.

**results/text_road_closures.csv** (Section 6.7): each corridor by which a road leaves a county seat, closed one at a time. A corridor is the set of road crossings of a circle of 10 km around the seat between the bearings `bearing_from_deg` and `bearing_to_deg` (clockwise from north). The single earthquake in that county is evaluated with a driving budget of 8 h before and after the closure under three plans: the representative plan that meets the standard at 8 h (Appendix B), the same total addition placed in proportion to population, and the existing network. `driving_time_changed`: a driving time into the county became longer; `sources_changed`: the set of sources within the budget changed; `hub_within_budget_...` and `depots_within_budget_...`: whether the hub, and how many county depots (its own included), are within the budget with the corridor open and closed; for each plan, the shortage (persons) with the corridor open and closed and `..._new_shortage`, whether a shortage of more than one person appears.

**results/text_footprint_check.csv** (Section 6.7): counties whose seat lies within 40 km of the seat of the epicentral county, against the counties of the case named in the official text for the zones of intensity VII and above.

## Quantities in the text computed from these tables

- Number of counties n: rows of `counties.csv`; total population: sum of `population_2020`. Scenarios: n in the one-event family, n + n(n - 1)/2 in the two-event family.
- Total existing county stock: sum of `existing_stock_persons`. X* as a share of it, and the proportional total of `results/table9_placement.csv` divided by it.
- Need of an affected county: s x `population_2020`. Stock that a damaged depot retains: rho x `existing_stock_persons`.
- Backup depth of county i at driving budget T (Section 6.4, Figure 6a): the number of county depots j other than its own with `driving_time_h`(j to i) at most T; the hub is not counted. Seats beyond the hub (Table 5): seats whose driving time from the hub exceeds T.
- Hand calculation of Table 8 (earthquakes in Shiqu and Dege): below the first step the shortage is need(Shiqu) - rho stock(Shiqu) - rho stock(Dege) and X* = shortage / rho; between the steps of Ganzi and Luhuo the shortage is that value - stock(Baiyu) - stock(Ganzi) and X* equals it; between the steps of Baiyu and Ganzi X* = (U_D + U_B) / (1 + rho), with U_D = need(Shiqu) - rho stock(Shiqu) - rho stock(Dege) - stock(Baiyu) and U_B = need(Shiqu) - rho stock(Shiqu) - stock(Dege) - rho stock(Baiyu). The depots that reach Dege within 5 h are read from `driving_time_h.csv`.
- Cut-off county (Section 7.2): (s / rho - sigma0) x population.
- Readings of the steps (Section 6.3): the dispatch time that keeps the driving budget at or above a step under a delivery target is target - step position, in whole minutes rounded down; the speed factor is step position / 8 h; the minutes by which the drive from Luhuo exceeds 8 h are (step position - 8) x 60.
- Co-exposure ratio: X*(up to two events, co-exposed) / X*(up to two events, intact) at 5 h. Fixed stock replaced by a mobile reserve: (X* without mobile reserve - X* with 5,000) / 5,000 at 5 h.
- Closed corridors: number of rows of `results/text_road_closures.csv`, of rows with `driving_time_changed` True, with `sources_changed` True and with `..._new_shortage` True.
- Observed shares of people needing relief: `share_needing_relief` of `earthquake_anchors.csv`.

## Sources

**sources/data_sources.csv**: one row per input and source: `input`, the file and column it supplies (`used_in`), `publisher`, `title` (English translation for Chinese web sources, as noted), `published_in`, `date`, `url`, `access_date` and `note`. The note on the stock of Shimian County records that two reports give the figure of 17,000 in different units.

**sources/osm_class_correspondence.csv**: the OpenStreetMap road classes kept, the administrative highway classes to which the OpenStreetMap tagging guidelines for China assign them, with the original wording of the guideline, the technical class of the national highway standard JTG B01-2014 assumed for each, and the class speed. Assigning the map classes to technical classes is a modelling assumption of the article.

**sources/road_time_comparison.csv**: public road distances and travel times against the network. `osm_shortest_distance_km`: shortest route over the network; `osm_fastest_route_distance_km` and `osm_fastest_time_h`: length and time of the fastest route at the class speeds; `osm_time_on_shortest_route_h`: time along the shortest route. `Chengdu (city centre)` is the road node nearest to the centre of Chengdu (not the hub); county seats are taken without the connector. The original sentence of each source is in `quote_original`.

## Licence and attribution

The following files are derived from OpenStreetMap data, © OpenStreetMap contributors: their values are obtained from the road network or the seat locations without the sizing programme. OpenStreetMap makes its data available under the Open Database License (ODbL) 1.0 and requires databases built upon them to carry the same licence (see https://www.openstreetmap.org/copyright); these files are therefore distributed under the ODbL 1.0.
- `inputs/counties.csv` (seat coordinates)
- `inputs/driving_time_h.csv` (driving times)
- `inputs/seat_distance_km.csv` (distances between the seats)
- `sources/road_time_comparison.csv` (OpenStreetMap distances and times)
- `results/table5_hub_reach.csv` (seats beyond the hub, from the driving times)
- `results/fig6_backup_depth.csv` (backup depth, from the driving times)
- `results/text_tier_limits.csv` (outside sources within the limits, from the driving times)
- `results/text_footprint_check.csv` (counties within the footprint, from the distances between the seats)

All other files are distributed under the Creative Commons Attribution 4.0 License (CC BY 4.0, https://creativecommons.org/licenses/by/4.0/). The result tables among them were computed from the files above and so also rest on OpenStreetMap data, © OpenStreetMap contributors.

The populations are those of the 2020 census published in the bulletins of the statistical bureaus of Ganzi Prefecture, Aba Prefecture and Ya'an City; the other sources are listed in `sources/data_sources.csv`.
