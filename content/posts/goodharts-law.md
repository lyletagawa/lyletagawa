---
title: "Goodhart's Law"
date: 2026-06-07
publishdate: 2026-06-07
lastmod: 2026-08-08
summary: "Goodhart's Law says every metric used to track progress eventually gets used to fake progress instead."
tags: ["management", "metrics"]
image: /images/goodharts-law.png
draft: true
---

![Goodhart's Law says every metric used to track progress eventually gets used to fake progress instead.](/images/goodharts-law.png)
*Image generated with Google Gemini (2026).*

## Goodhart's Law

The engineering org had twelve open roles and 30 days left in the fiscal year when leadership introduced a new metric: 30-day time-to-fill target per role.

Phone screens got shorter and panels went from four rounds to two. Reference checks moved faster.

Time-to-fill dropped to 23 days, down from 54 and leadership cited it as proof the process had improved. But six months later, four of those hires have already left.

## What Is Goodhart's Law?

"Any observed statistical regularity will tend to collapse once pressure is placed upon it for control purposes"{{< cite 1 "Goodhart, Charles (1975). Problems of Monetary Management: The UK Experience. Papers in Monetary Economics, Reserve Bank of Australia." >}}. Charles Goodhart was writing about British monetary policy. The Bank of England targeted money supply figures to steer the economy, but once those figures became the target, they decoupled from it.

Marilyn Strathern distilled it into the more widely quoted phrasing, "When a measure becomes a target, it ceases to be a good measure"{{< cite 2 "Strathern, Marilyn (1997). Improving Ratings: Audit in the British University System. European Review, 5(3): 305-321." >}}.

A metric is valuable because it correlates with something real. Once you start managing the metric instead of the thing it tracks, that correlation breaks.

Campbell's Law is another variation that describes the incentive structure, "The more any quantitative social indicator is used for social decision-making, the more subject it will be to corruption pressures and the more apt it will be to distort and corrupt the social processes it is intended to monitor"{{< cite 3 "Campbell, Donald T. (1979). Assessing the Impact of Planned Social Change. Evaluation and Program Planning, 2(1): 67-90." >}}.

## How the correlation breaks

Sprint velocity is one example. A team's historical velocity estimates how much work fits in a sprint. Once velocity becomes a target, estimation inflates. Engineers pad points and work gets split artificially.

DORA metrics are subtler. Deployment frequency, lead time for changes, change failure rate, and time to restore service, are the four metrics defined by DevOps Research and Assessment (DORA) as markers of high-performing engineering organizations{{< cite 4 "Forsgren, Nicole, Jez Humble, and Gene Kim (2018). Accelerate: The Science of Lean Software and DevOps. IT Revolution Press." >}}. When an org mandates them as targets, teams optimize directly for the metrics. Deployment frequency of trivial changes increase. Lead time of increasingly small features drop.

When teams are measured on open bug count, bugs get flagged as known-issues, closed as by-design, or marked as duplicates.

## How teams get this wrong

Despite Goodhart's Law, measurements are still essential. Metrics give teams a basis for monitoring, learning, and making informed decisions.

Adding a second metric to catch gaming of the first (and a third for the second, etc) just repeats the same cycle.

The team that inflated their velocity responded rationally to the incentive structure they were given. Goodhart's Law is a systems problem. The metric created the pressure that produced the behavior.{{< cite 5 "Deming, W. Edwards (1986). Out of the Crisis. MIT Press." >}}.

Public dashboards and broader visibility reduce some forms of gaming. But when team survival or promotion depends on a number, people find ways to produce that number. Transparency changes which methods are socially acceptable, but the gaming still happens.

## Put It Into Practice

Look at the metrics your team is currently measured on. For each one, ask what behavior a rational person would exhibit if this were their only goal. If that behavior diverges from what you actually want, the metric is already working against you, whether or not anyone is gaming it yet.

Then ask how the metric is actually being used. A metric consulted in a retrospective to understand trends does different work than the same metric reported upward as evidence of team health. The same number carries different damage potential depending on how it's used.

Pick one metric that has become a target. Spend thirty minutes with the team asking what it would look like for that metric to appear healthy while the underlying reality got worse. Write down the answers. Those are the gaming strategies your team already knows are available, and that list is where the real conversation starts.

---

## References

<ol class="references">
  <li id="ref-1">Goodhart, Charles (1975). "Problems of Monetary Management: The UK Experience." <em>Papers in Monetary Economics</em>, Reserve Bank of Australia. <a href="https://www.semanticscholar.org/paper/Problems-of-Monetary-Management%3A-The-UK-Experience-Goodhart/0ae623749b30de53a39cf05813f5f3842e422c01">https://www.semanticscholar.org/paper/Problems-of-Monetary-Management%3A-The-UK-Experience-Goodhart/0ae623749b30de53a39cf05813f5f3842e422c01</a></li>
  <li id="ref-2">Strathern, Marilyn (1997). "Improving Ratings: Audit in the British University System." <em>European Review</em>, 5(3): 305-321. <a href="https://gwern.net/doc/statistics/decision/1997-strathern.pdf">https://gwern.net/doc/statistics/decision/1997-strathern.pdf</a></li>
  <li id="ref-3">Campbell, Donald T. (1979). "Assessing the Impact of Planned Social Change." <em>Evaluation and Program Planning</em>, 2(1): 67-90. <a href="https://ideas.repec.org/a/eee/epplan/v2y1979i1p67-90.html">https://ideas.repec.org/a/eee/epplan/v2y1979i1p67-90.html</a></li>
  <li id="ref-4">Forsgren, Nicole, Jez Humble, and Gene Kim (2018). <em>Accelerate: The Science of Lean Software and DevOps</em>. IT Revolution Press. <a href="https://itrevolution.com/product/accelerate/">https://itrevolution.com/product/accelerate/</a></li>
  <li id="ref-5">Deming, W. Edwards (1986). <em>Out of the Crisis</em>. MIT Press. <a href="https://direct.mit.edu/books/monograph/4192/Out-of-the-Crisis">https://direct.mit.edu/books/monograph/4192/Out-of-the-Crisis</a></li>
</ol>

---

## Outtakes

**Wells Fargo.** Wells Fargo employees opened millions of unauthorized accounts over more than a decade to meet cross-selling targets. The metric was accounts opened per customer. The goal was customer relationships. The bank paid $3 billion in settlements ([DOJ, 2020](https://www.justice.gov/archives/opa/pr/wells-fargo-agrees-pay-3-billion-resolve-criminal-and-civil-investigations-sales-practices)).

**UK emergency wait times.** When the UK's National Health Service (NHS) introduced a four-hour emergency department wait target, some hospitals held patients in ambulances outside to avoid starting the clock ([Bevan and Hood, 2006](https://eprints.lse.ac.uk/16211/)). The wait time metric improved while patients waited longer.

**The Soviet nail quota.** A cartoon in the Soviet satirical magazine *Krokodil* showed a factory worker proudly holding one giant nail. Production quotas by count produced tiny, unusable nails. Planners switched to weight quotas and factories made massive, unusable nails instead ([Nove, 1977](https://archive.org/details/sovieteconomicsy0000nove)).

---

## Changelog

**2026-08-08** Corrected the Goodhart and Campbell quotes to match their original wording exactly.  
**2026-06-07** Initial publication.  
