---
title: "What did MITNETZ's FCA terms cost a battery during the December Dunkelflaute?"
description: "Preliminary analysis, 3–7 December 2026: the three MITNETZ FCA configurations reduced co-optimised trading margin by 9.3% to 17.1% for a 100 MW / 400 MWh battery."
pubDate: 2026-12-07
category: 'FCA Analysis'
tags:
  - FCA
  - BESS
  - Dunkelflaute
  - MITNETZ
  - Grid Connection
  - Revenue
featured: true
heroImage: '/images/blog/dunkelflaute-mitnetz-fca.png'
heroImageAlt: 'Modelled battery margin impact of MITNETZ FCA variants during the December 2026 Dunkelflaute'
author: 'Revolt Energy'
---

In our preliminary analysis, the three MITNETZ FCA configurations reduced co-optimised trading margin by 9.3% to 17.1% for a 100 MW / 400 MWh battery. We modelled 3–7 December 2026, while the Dunkelflaute was still ongoing.

Wind and solar covered roughly 5–8% of German electricity demand on 3–6 December, down from 35–36% on 1–2 December. The German–Luxembourg day-ahead price reached €994/MWh at 16:45 CET on 3 December. For a battery, a price spike like that makes the timing of its grid access commercially important. The value of being able to discharge depends on when the battery could charge, what it paid for that energy, and how much capacity it can still offer to other markets. *Source: api.energy-charts.info*

![Modelled battery margin impact of MITNETZ FCA variants during the December 2026 Dunkelflaute](/images/blog/dunkelflaute-mitnetz-fca-cropped.png)

## How the three MITNETZ FCA configurations work

MITNETZ's published framework links a standalone battery's import and export limits to forecast wind and solar generation at reference locations assigned to the project. The applicable forecast is converted into a reference generation level using MITNETZ's published curves. For day-ahead and intraday trading, the operating band uses the forecast available 90 minutes before delivery. Reserve marketing uses the band determined at 07:00 on the preceding day. The applicable reference technology, locations and terms are set for each connection point. *Source: mitnetz-strom.de*

We paired the published import and export variants by number for this comparison. The table shows where each limit starts to reduce available power. Between those thresholds and their endpoints the limits taper linearly — the daytime charging limit falls towards zero as reference generation approaches zero, and the discharging limit falls to zero at the endpoints shown.

| Reference generation level | Type 1 | Type 2 | Type 3 |
|---|---|---|---|
| Charging starts to be restricted below | 10% | 20% | 30% |
| Discharging starts to be restricted above | 50% | 40% | 30% |
| Discharging limit falls to zero at | 100% | 80% | 60% |

The percentages in the table refer to reference generation as a share of rated reference output. For a 100 MW connection, at 15% reference generation outside the night window, Type 1 would allow 100 MW of charging, Type 2 75 MW, and Type 3 50 MW. At 60% reference generation, the respective export limits would be 80 MW, 50 MW and zero. This is how the same agreement can constrain charging in low-generation hours and constrain discharging when regional output is higher.

![MITNETZ FCA operating bands: allowed charging and discharging power versus reference generation for the three published types](/images/blog/mitnetz-fca-operating-bands.png)

Two other terms matter to the commercial result:

- **Night charging.** Where granted, the 23:00–05:00 window generally allows full import outside Dunkelflaute conditions and provides a 25% minimum import entitlement during them. The floor matters most when the daytime rule would otherwise leave little charging capacity.
- **Reserve capacity and ramping.** In the published high-voltage template, FCR is capped at 25% of operational installed power and its activation is exempt from the general ramp limit. aFRR is capped at 30% of installed power and subject to a 6% per minute gradient. MITNETZ also specifies a 6% per minute active-power ramp for scheduled operation. The applicable operating band still has to be respected when committing reserve capacity. *Source: MITNETZ high-voltage operating template, §§7–8*

## What we modelled

The case study uses a 100 MW / 400 MWh standalone battery, with 87.5% round-trip efficiency, a two-cycle daily limit and 95% availability. We used quarter-hourly day-ahead and intraday prices, reserve auction data, and weather inputs for a representative location in the MITNETZ area. We applied MITNETZ's reference curves to those weather inputs to build the modelled import and export limits. A project assessment would use the locations and terms specified in the actual offer.

The co-optimiser allocates the same battery across day-ahead, intraday, FCR, aFRR and mFRR. An energy trade changes the battery's state of charge and the headroom available to commit to reserves. A reserve commitment can, in turn, limit how much power can be used for energy trading. We re-optimised the whole schedule for each FCA pairing and compared the resulting margin with the same battery operating with an unrestricted connection.

That matters when valuing an FCA. Taking away an hour of charging can affect a discharge opportunity several hours later, and changing a reserve commitment can free capacity for another market. The model captures those interactions by applying each set of terms together.

## What the co-optimised results show

| MITNETZ FCA pairing | 3–7 Dec 2026, co-optimised | 3–7 Dec 2026, day-ahead only | 12-month context, Oct 2025–Sep 2026 |
|---|---|---|---|
| Type 1 | −9.3% | −21.7% | −8.8% |
| Type 2 | −14.6% | −34.5% | −11.6% |
| Type 3 | −17.1% | −38.5% | −15.8% |

*Modelled change in trading margin versus an unrestricted connection. The day-ahead-only figures, shown in the chart above, come from a separate day-ahead dispatch run. The December event falls outside the 12-month comparison period.*

The choice of terms moved the result by 7.8 percentage points during the December window and 7.0 points over the separate 12-month run. That spread is commercially relevant when comparing connection offers or setting an acquisition price.

During low-generation hours, the charging limit can tighten while the export band remains open. A battery with enough energy stored can still discharge into high prices and may be able to offer upward reserve, subject to its state of charge, available headroom and the applicable reserve terms. When reference generation rises, the export taper can become the more important constraint. Type 3 exposes the battery to both effects over a wider range of conditions.

## Could the battery get charged before the €994/MWh spike?

The main co-optimised runs schedule dispatch day by day. To examine charging across midnight, we ran a separate continuous day-ahead dispatch test for Type 3. The test starts on 1 December, with both cases at 200 MWh, and carries state of charge through 7 December. The two lead-in days let the model account for charging ahead of the event.

| State of charge on 3 December | Unrestricted connection | MITNETZ Type 3 |
|---|---|---|
| 00:00 | 70 MWh | 167 MWh |
| 14:45 CET, start of the highest-priced four-hour block | 400 MWh | 397 MWh |

With advance knowledge of the modelled prices and limits, the Type 3 battery brought charging forward. By the time the highest-priced four-hour block began, both cases were effectively full.

The Type 3 case still recorded €145,000 less modelled day-ahead margin over 1–7 December, with €32,000 of the difference booked over the two lead-in days and €113,000 booked over 3–7 December. Charging costs and sales can fall on different days, so the split shows when the differences were booked. The continuous test assumes perfect foresight and was used to examine the charging behaviour of this specific case.

## Which terms are worth negotiating?

Before signing an FCA or pricing a battery project, we'd test the clauses that can change the investment decision:

1. **Charging access.** How much import capacity remains in low-generation hours? What would a guaranteed night window or a higher minimum import entitlement be worth at this site?
2. **Export and reserve access.** When does the export taper cut into valuable discharge hours? How much capacity can still be committed to reserves once the operating band and ramp limits are applied?
3. **Project value.** Holding the other terms fixed, how much margin does each proposed amendment recover across a full historical year and in stress periods? Where a flexible offer brings forward energisation, how does that benefit compare with the operating restrictions?

Quantifying those effects helps developers prioritise negotiations and gives investors a basis for pricing grid risk ahead of M&A or FID.

This is a preliminary case study for a representative site and battery configuration. A project assessment depends on the offered connection terms, the assigned reference locations and the intended trading strategy.

**Reviewing an FCA or evaluating a battery acquisition?** We can quantify what the terms you've been offered mean for dispatch and trading margin, and test which changes are worth negotiating.
