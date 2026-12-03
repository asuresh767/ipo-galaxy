# IPO tracker workflow and report contract

This describes the **recovered operating method** from the accessible Monday IPO Opportunity Research and IPO Shareholder Quota Watch reports, the vault's research skills, and the data contract. The exact hosted ChatGPT automation prompt was not accessible, so this is a documented reconstruction, not a claim that its hidden configuration was copied. The existing schedules and automation prompts have not been changed.

## Purpose and cadence

- Monday opportunity report: screen Indian mainboard and SME IPOs for short-term listing gains; review a roughly 14–21-day forward window and revisit prior decisions and listings. The recovered reports ran on 9, 16, 23 and 30 November 2026 at about 8 AM IST.
- Monday shareholder-quota watch: check parent-share reservations and the RHP eligibility cutoff. The user changed this watch to weekly in the recovered chat. Treat it as a separate feed, not proof of application eligibility.
- Additional company deep dives or urgent closing-day checks are ad hoc. Every report states its own as-of time, source retrieval time and research horizon. Scheduled research is not a live feed.
- The historical reports considered an application budget of roughly ₹25,000–₹27,000. Keep personal budget and holdings out of the public vault; report application-size suitability only when explicitly relevant.

## Inputs and source order

1. **Issue identity and terms:** SEBI DRHP/RHP/final prospectus; NSE/BSE issue notices and company or merchant-banker filings. Record issuer, segment, issue size, fresh issue versus OFS, dates, price band, lot size, registrar and listing venue. A draft is provisional; a final document supersedes it.
2. **Fundamentals:** audited or restated prospectus periods, including revenue, PAT, EBITDA, operating cash flow, capex, debt, ROE/ROCE, related-party transactions, litigation, customer concentration and use of proceeds. State standalone versus consolidated basis and units. Recalculate ratios with named numerator/denominator and period.
3. **Valuation:** use post-issue diluted shares where applicable; compare consistent earnings periods and relevant listed peers. Explain loss-making or incomparable peers. Do not label an issue cheap from GMP alone.
4. **Demand:** exchange category-wise QIB, NII, retail and overall subscriptions with exact timestamp and units. Separate anchor allocation and shareholder portion. Missing category data is `null`/N/A, never zero.
5. **GMP:** unofficial tracker quotation with source and timestamp, in INR per share. Compare at least two independent trackers if available. Compute indicative premium as `GMP / upper price-band price × 100`; this is neither an executable quote nor a listing forecast. Record disagreement and stale quotes.
6. **Quota:** use the filed DRHP/RHP and official notice to identify the parent, eligible holder definition, cutoff, reservation cap/quantity and bid restrictions. Mark proposed, confirmed, absent or unknown. Parent ownership alone does not establish a quota; an unknown RHP date cannot yield a purchase deadline.
7. **Outcomes:** after listing, use the exchange opening price and final issue price. Listing return is `(opening price / issue price − 1) × 100`. Keep opening, closing and later returns distinct.

Public sources are the default. Unofficial trackers are labelled as such. Prior ChatGPT output is a source for **historical opinions and what was reported**, not for independent verification of market data. Never fabricate missing values or use paid services.

## Processing each weekly run

1. Timestamp the run in IST and set the forward window. Identify open, closing, upcoming and newly listed issues from official calendars and filings. Reconcile date changes with the latest document.
2. Recheck each carried-forward candidate. Record what changed since the last report, including a reversal of a prior call. Do not silently replace old snapshots.
3. For each plausible issue, fill the company note and append dated observations in `data/ipos.json`. Deduplicate by IPO ID, metric, timestamp and source. Link to sector, demand, financial, quota and research notes.
4. Evaluate business quality, cash conversion, valuation, issue structure, demand, GMP movement, application amount, liquidity and downside. Separate listing-gain and long-term views. Produce a bear case and explicit missing-data list.
5. Apply [[Listing Gain Scoring]] only to components with evidence. Report **points earned / points assessed**, components omitted, confidence and why. Scores are subjective screening aids and were not backtested as calibrated probabilities. Do not invent component scores retrospectively to reproduce an old total.
6. Give an actionable dated call: consider one lot conditionally, watch until Day 3, avoid at current signals/budget, or insufficient data. State what observation would change it. Verify broker and UPI deadlines before any time-sensitive call.
7. Calculate illustrative gross one-lot outcomes from verified price and lot size under explicit positive, flat and negative listing-price scenarios. Exclude taxes/charges unless sourced. Never equate a GMP-implied scenario with a guaranteed return or a precise allotment probability.
8. Review prior listings and backtest only when a fixed pre-listing GMP timestamp, final issue price and official opening price can be paired. Report sample size, directional accuracy and mean absolute error in percentage points; leave unmatched cases out and explain omissions.
9. Draft the report using `10 - Templates/Weekly Tracker Report.md`. Check every number against its source, date, unit and calculation. Publish the dated report and update the relevant notes/data only after a diff and reference check.

## Final report order

1. IST as-of time, window, objective and one-sentence executive verdict.
2. Ranked shortlist: issuer, segment, bidding window, minimum application, verified subscription snapshot, unofficial GMP snapshot, score where assessable and current call.
3. Material changes since the preceding report and deadline/eligibility alerts.
4. Individual company analysis: business; issue terms and use of proceeds; financials/cash flow; valuation; demand/GMP; quota; bull/bear case; score, missing components and confidence; listing and long-term conclusions.
5. Closing-day scenario table and application execution checks where relevant.
6. Upcoming pipeline, recent listing outcomes and honest backtest status.
7. Source list with direct URLs, publication dates, access times and page numbers; gaps and the next checks.

## Publication boundary

`data/ipos.json` stores verified issuer facts, dated observations, assessments, outcomes and source records. Historical assistant judgments can be preserved as assessments with the original denominator and a conversation source ID; they must not be merged with verified exchange observations. The public vault contains no personal holdings, account identifiers, credentials or private-chat transcript dumps. The recovered workflow does not establish that a scheduled ChatGPT run can write directly to GitHub. Until that path is tested, review and commit updates manually. No automation change is needed to use this workflow.

## Next implementation steps

1. Run the next weekly report against this template and capture exact public-source timestamps and page references.
2. Verify the remaining historical issuers and any live bidding data before importing their numeric observations.
3. Compare the first produced report with the template and resolve missing fields or broken links.
4. Only after a successful manual run, decide whether to test automated GitHub ingestion; preserve the existing trackers until that separate change is explicitly requested.
