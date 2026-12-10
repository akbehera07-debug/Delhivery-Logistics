# Findings & recommendations

Delhivery logistics data: EDA & delivery time analysis.

### What the data shows

1. **The OSRM estimate is far too optimistic.** Across 26,327 route legs the actual time is a median **2.0×** the OSRM estimate (network total: 88,169 h actual vs 39,974 h estimated, **2.21×**). 98.4% of legs run longer than estimated, and at trip level the median ratio is 2.10 (95% bootstrap CI 2.08–2.11). Paired t and Wilcoxon tests are both overwhelmingly significant (p effectively 0), and the effect is large rather than marginal.
2. **The error is systematic, not noise.** Because nearly every leg is slower, a single correction factor fixes most of it. On held-out `test` legs, multiplying OSRM time by the training median (2.00) cuts the mean absolute error from 107.5 to 49.1 min and lifts the share of estimates within ±25% of actual from 9.9% to 53.7%.
3. **Geography matters most.** Of all factors tested, source state (Kruskal ε² ≈ 0.11) and source region (ε² ≈ 0.08) explain the most variation in the delay ratio, and the region effect holds after controlling for route type and distance. East (median ratio 2.41, 31% of legs at ≥3× the estimate) and North-East (2.52) are the worst; South is the best (1.82, 11% severe); West sits in between (2.22, 24% severe).
4. **Short urban hops are the least predictable.** Legs under 25 km have the highest median ratio (2.35 vs 1.9–2.0 for longer legs). The most inaccurate individual routes are short urban and feeder legs around Kolkata, Mumbai/Bhiwandi, Hyderabad, Ahmedabad, Bhopal and parts of Bihar (median 3.4–9.0× the estimate on routes with ≥20 legs).
5. **Lost hours are concentrated on long-haul corridors.** Their ratio is average (~1.8–2.0×), but volume and distance make them the biggest absolute losses: the Gurgaon ↔ Bangalore, Gurgaon → Kolkata, Gurgaon → Hyderabad and Gurgaon → Bhiwandi routes alone account for thousands of lost hours. 21 of 267 routes (7.9%) produce half of the excess hours on routes with ≥20 legs. Haryana (17.0%), Maharashtra (15.5%) and Karnataka (10.3%) sources carry the largest shares of total excess time.
6. **Time effects are small.** Night and morning trips run slightly slower than evening trips (median 2.11 / 2.09 vs 1.91), but the effect size is small (ε² ≈ 0.02). Weekday vs weekend shows no significant difference (p = 0.48). Carting is somewhat less accurate than FTL (median 2.15 vs 1.93; rank-biserial r = 0.17, small).

### Recommendations

| # | Action | Evidence |
|---|---|---|
| 1 | **Recalibrate the ETA model.** Stop using raw OSRM time. Apply a learned correction by route type, distance band and region, and re-estimate it regularly. | Halves the mean error on held-out legs; ±25% accuracy rises from ~10% to 54–56% |
| 2 | **Model short urban legs separately.** Add dwell, loading and congestion terms for legs under 25 km instead of scaling free-flow drive time. | Highest ratio (2.35) and the worst individual routes are intra-city feeders |
| 3 | **Prioritise operations work on a short list of routes.** Review the ~20 routes that cause half of the lost hours (long-haul corridors out of Gurgaon, Bhiwandi and Bangalore). | Pareto concentration in section 9.3 |
| 4 | **Treat the East and North-East as a separate planning zone**, with buffers or SLAs set to observed times. | Highest ratios and severe-delay shares; East 31% of legs at ≥3× |
| 5 | **Add the missing signals to the data**: vehicle type and speed, halt and loading durations, weather and road-closure flags, driver-level data. Hub-name gaps (14 hub codes never named) should be fixed at source. | Time of day and weekday explain little, so the remaining variance lives in factors not captured here |

### Caveats

- OSRM models free-flow driving and does not include loading, halts or traffic, so part of the gap is expected. The analysis measures *estimate error*, not driver performance.
- The data covers about three weeks in 2018 (12 Sep – 3 Oct); seasonality is not visible.
- Route-level rankings use legs with ≥20 observations and cover about a third of all legs. Smaller routes are not ranked.
- Results are associations in observational data, not causal effects. The calibration test uses a simple median correction, not a trained forecasting model.

