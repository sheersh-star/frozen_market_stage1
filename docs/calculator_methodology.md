# Calculator; methodology

Status: first real pass, live. Written 2026-12-02. Powers the Calculator tab's three modes in `index.html`. Same discipline as the rest of this project: real data wherever possible, gaps labeled honestly, no invented precision.

## The premise

Every other tab in this console answers "what's true, right now." The Calculator answers "what if": select something, get a result computed live, built entirely from data already fetched for the other tabs. None of the three modes invents a new fact or a new scoring formula; each applies simple, documented logic to data that was already real and cited before this tab existed.

## Brand mode

**Input:** one of TMICC's 11 real brands, from `magnum_ecosystem.json`'s `brand_portfolio` array (already rendered, unchanged, in the Ecosystem tab).

**What happens:** the brand's own `note` field is scanned (client-side, `renderBrandResult()` in `index.html`) for two things:
- A `carrying value` mention, extracted verbatim (e.g. "carrying value ~€362m (2025)").
- A case-insensitive match against `better-for-you`, `carb smart`, or `high-protein`; if found, the card names the GLP-1/weight-loss-drug demand risk (`disclosed_risk_factors[6]`) as what that brand hedges against, since the Annual Report itself already draws that connection for Yasso and Breyers.

Brands with neither signal (Wall's, Cornetto, Twister, Magnum, Popsicle, Carte d'Or, Kwality Wall's) show "No specific disclosed-risk hedge noted for this brand" rather than forcing a link that isn't in the source data.

## Scenario mode

**Input:** one of 7 scenarios, from the new `data/raw/magnum_scenario_mapping.json`. Each scenario is a selectable rephrasing of one of the 7 `disclosed_risk_factors` already in `magnum_ecosystem.json`; nothing here adds an 8th risk or removes one of the 7.

**The mitigation field**, per scenario, is one of two honest states:
- **Found** (5 of 7 scenarios): a real, already-cited initiative or commitment from `magnum_strategic_commitments.json` (or a brand note from `magnum_ecosystem.json`) that genuinely connects to that risk. Three of these five are tagged `confidence: real` (the connection is already stated explicitly in the source data itself; e.g. "Cabinet and frontline digitalisation" is already described as directly connecting to the freezer-fleet carbon-tax risk). Two are tagged `confidence: estimated` (the closest related commitment is general, not named specifically for that risk; packaging and customer-relationship scenarios).
- **Not found** (1 of 7, "Unilever relationship changes"): the Annual Report names this as a transition-dependency risk without a counter-initiative, and the card says exactly that rather than inventing one.

**Related timeline events**: `magnum_correlated_timeline.json`'s 48 real, dated events are filtered at render time by a small `timeline_keywords` list per scenario (plain substring match against each event's own text and actor, case-insensitive). Two scenarios (Unilever, commodity) surface real, directly relevant events this way (14 and 7 respectively). Four scenarios (packaging, customer, cold-chain, carbon, GLP-1) surface zero; rather than loosen the keyword match to force a result, the card reports "No related timeline event found this pass," which is itself an honest finding: these are real disclosed risks the timeline simply hasn't recorded a dated event against yet.

## Revenue mode

**Input:** a slider, 0-10% organic growth, defaulting to 4.0% (the midpoint of TMICC's own disclosed 3-5% guidance).

**What happens:** `computeRevenueProjection()` compounds the real FY2025 reported revenue base (`magnum_revenue_scenario.json`'s `base_year`, €7.9bn) forward five years at the slider's rate; the exact same compounding math already behind the Financials tab's shaded low/high band, just computed live instead of precomputed. Verified before shipping: running this function at the guidance band's own 3% and 5% endpoints reproduces `magnum_revenue_scenario.json`'s own precomputed `scenario_eur_billion` figures for all 5 years, to the cent.

Moving the slider outside the 3-5% guidance band is flagged directly on the result card ("Off TMICC's own guidance"), rather than silently extrapolating a number dressed the same as the in-guidance ones.

## What this explicitly is not

- **Not a new data source.** All three modes read from payload keys the pipeline already produced (`ecosystem`, `strategic_commitments`, `correlated_timeline`, `revenue_scenario`) plus one new, clearly-labeled `scenario_mapping` file carrying the same "ANALYSIS, not fact" framing as `magnum_consultant_brief.json`.
- **Not a scored/ranked output.** Brand mode shows a profile, not a score; Scenario mode shows a mapping, not a severity rating; Revenue mode shows a projection band position, not a recommendation. None of the three modes produces a single number meant to stand in for "how exposed is TMICC," on purpose.
- **Not validated against a second data source.** The scenario-to-mitigation links are this project's own editorial synthesis of TMICC's disclosed facts, not independently verified against a third-party analyst note or a second primary source.

## Honest gaps that remain

- 4 of 7 scenarios have no matching timeline event yet; a future research pass could search more broadly (not just keyword substring match) before concluding nothing relevant has happened.
- Brand mode's "Better-For-You" detection is a simple text-match against each brand's own note field; it would miss a brand positioned that way in a future Annual Report update if the note doesn't use one of the three matched phrases.
- The Unilever scenario's "mitigation not found" is itself worth re-checking on the next research pass; TMICC's own strategic commitments may address transition-dependency risk somewhere not yet captured in `magnum_strategic_commitments.json`.
