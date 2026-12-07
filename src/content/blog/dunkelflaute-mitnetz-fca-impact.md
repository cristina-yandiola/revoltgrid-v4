---
title: "How the December Dunkelflaute affected modelled battery margins under MITNETZ FCAs"
description: "Preliminary analysis covering 3–7 December 2026: what three pairings of MITNETZ's published FCA terms could cost a 100 MW / 400 MWh battery during a period of low wind and solar generation."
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

*Preliminary analysis covering 3–7 December 2026. The Dunkelflaute was still ongoing when we ran the analysis.*

How much could the terms of a flexible connection agreement (FCA) cost a battery during a period of low wind and solar generation? We modelled a 100 MW / 400 MWh standalone battery under three pairings of MITNETZ's published import and export terms.

![Modelled battery margin impact of MITNETZ FCA variants during the December 2026 Dunkelflaute](/images/blog/dunkelflaute-mitnetz-fca.png)

## The FCA impact depends on which markets you model

| MITNETZ FCA pairing | Day-ahead only | Across all modelled markets |
|---|---|---|
| Type 1 | −21.7% | −9.3% |
| Type 2 | −34.5% | −14.6% |
| Type 3 | −38.5% | −17.1% |

*Modelled change in trading margin versus each case's own unrestricted baseline, 3–7 December. The multi-market case includes day-ahead, intraday, FCR, aFRR and mFRR.*

Type 3 produced the largest modelled loss in both cases. The multi-market case still found opportunities outside day-ahead arbitrage, including upward reserve. The two cases use different dispatch models, so the gap reflects both the market mix and the modelling approach.

## The battery could reach the biggest spike almost fully charged

The day-ahead price reached €994/MWh on 3 December. To see whether the FCA could leave the battery short of energy going into that spike, we ran a separate continuous day-ahead simulation from 1–7 December, with 1–2 December as lead-in days. Both cases started at the same state of charge and could carry energy across midnight.

At the start of 3 December, the Type 3 battery held 167 MWh, versus 70 MWh with an unrestricted connection. By 14:45 CET, at the start of the highest-priced four-hour block, the two cases were at 397 MWh and 400 MWh, respectively.

With perfect foresight, the model brought charging forward under the FCA and reached the peak block almost full. Even so, the Type 3 case recorded €113,000 less day-ahead margin over 3–7 December. A further €32,000 of the margin difference was recorded over the two lead-in days. Showing both periods matters because some energy bought before the event was sold during it.

## What to check before signing an FCA

The timing of the restrictions matters as much as their severity. For a live project, we'd look at when the battery can charge, what that energy costs, and which trading and reserve opportunities remain available under the offered terms.

Assessing a battery project ahead of M&A or FID? We can quantify how the FCA terms you've been offered could affect dispatch and trading margin for your project.
