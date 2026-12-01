# Project scope

## In scope

- Describe purchasing behavior, repeat activity, household value, and engagement among observed panel households. Analyze campaign, redemption, and category patterns only if the necessary links and denominators are verified.
- In Phase 2, review credible secondary sources on grocery loyalty, promotion, and online commerce. If useful, draft a questionnaire or interview guide for Indonesian grocery or food delivery customers. Keep any collected research separate from transaction evidence and do not report findings for research that was not conducted.
- Use Python/pandas in Jupyter for preparation and analysis, PostgreSQL/SQL for relational checks and business queries, Excel for analytical reporting, and Looker Studio for stakeholder dashboards. Keep preparation reproducible without a separate warehouse or application.
- Produce business recommendations and one **proposed**, not completed, experiment. Discuss what a retailer could test and how it would measure success. Use English throughout except for the requested Bahasa Indonesia executive summary.

## Out of scope

- Acquisition or confirmed churn measurement, customer lifetime value, customer-level deployment, and predictive modeling as a project goal.
- Campaign ROI, incremental revenue, and causal effectiveness claims without a defensible identification strategy and the necessary data.
- Representing this case as Grab operational data, or treating panel behavior as representative of modern Indonesian customers or delivery platforms.
- Sourcing alternatives, generating synthetic records, or filling gaps with fabricated observations. The user will provide the dataset.

## Provisional assumptions and fallbacks

| Assumption to verify in Phase 2 | If it does not hold |
| --- | --- |
| The supplied release documents permitted use and sharing, and has reliable household, basket, product, and date/day fields. | Restrict outputs to permitted use, and narrow or omit metrics whose grain or coverage cannot be established. |
| A verified observation period supports complete follow-up; month or holiday labels require a documented date mapping. | Use a verified day index if available; flag gaps or partial periods, suppress unsupported horizons, and do not assign calendar or holiday labels without evidence. |
| Recorded sales, quantity, discounts, and returns can be interpreted from source documentation and observed values. | Reconcile before defining a sales or unit measure; report unresolved items and avoid ambiguous metrics. Do not remove negative or extreme records by default. |
| Campaigns have usable dates and recorded eligibility; redemptions can be attributed with validated keys or documented rules. | Report only metrics supported at the verified grain. Do not infer exposure or a campaign link from dates alone, or publish a rate without its eligible denominator. |
| Category mapping, optional demographics, and segmentation history have enough coverage for useful comparisons. | Show unknown and unclassified coverage, omit unsupported breakdowns, and label or suppress sparse comparisons rather than generalize from them. |

## Interpretation and data handling limits

- The project uses selected households with existing shopping histories. First observed purchase is not acquisition; unobserved purchases outside the panel are not evidence of churn. When follow-up ends too soon to know whether a household returned, treat its outcome as unobserved for that horizon, not as a failure to return.
- Campaign targeting, household self-selection, seasonality, and calendar overlap may explain observed differences. Report magnitude and coverage, not just statistical significance. If inference is justified later, use household-level measurements or account for repeated households, and state what comparisons can and cannot establish.
- Keep raw inputs unchanged and local in `02_data_collection/raw/`. Keep restricted derived data, credentials, and identifiable research responses out of Git, screenshots, and public dashboards. Share only licensed and suitably aggregated outputs.

## Phase 1 review gate

Approve the stakeholder focus, question priorities, and provisional KPI rules before inspection. Specifically review later-day repeat, the 90-day inactivity threshold, and the 180-day RFM lookback. If promotion data are incomplete, decide in Phase 2 whether a narrower descriptive comparison is worth keeping; any rate still requires a valid denominator. Record the release, license, grain, relationships, coverage, and supported questions before approving any cleaning work. See [ROADMAP.md](../ROADMAP.md).
