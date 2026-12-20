---
title: "Shuffle Sharding"
date: 2026-09-06
publishdate: 2026-09-06
lastmod: 2026-12-19
summary: "Why does Route 53 give your hosted zone four seemingly random name servers instead of the same ones everyone else gets? There are 2,048 of them, arranged into 730 billion possible combinations. That's what keeps another customer's failure domain separate from yours."
tags: ["sharding", "reliability", "distributed"]
image: /images/shuffle-sharding.svg
draft: false
---

![Why does Route 53 give your hosted zone four seemingly random name servers instead of the same ones everyone else gets? There are 2,048 of them, arranged into 730 billion possible combinations. That's what keeps another customer's failure domain separate from yours.](/images/shuffle-sharding.svg)

## Shuffle sharding

A volumetric DDoS attack floods one customer's DNS name servers with random labels, causing elevated latency. On a normal shared fleet of machines, that attack would cause delays for other customers too. At Route 53, only that single customer's name servers are impacted.

## What is shuffle sharding?

Shuffle sharding gives each customer their own random handful of servers from a shared pool. Colm MacCárthaigh found the idea in Knuth's TAOCP 4F3{{< cite 1 "Knuth, Donald E. (2005). The Art of Computer Programming, Volume 4, Fascicle 3: Generating All Combinations and Partitions. Addison-Wesley." >}}. Colm's six-person team at Amazon was working out how Route 53 would survive DDoS attacks. Give every customer a unique set of four virtual name servers from a pool of about 2,000, and you minimize the impact from noisy neighbors{{< cite 2 "MacCárthaigh, Colm (2025). Comment on Donald Knuth's 2024 Christmas Lecture: Strong and Weak Components. Hacker News." >}}.

As a regular sharding example, split eight workers into four shards of two. When one customer receives requests that crash the server, both workers in that shard are affected (one in four customers).

With shuffle-sharding the same eight workers produce `(8 * 7) / 2! = 28` distinct pairs{{< cite 3 "MacCárthaigh, Colm (2019). Workload Isolation Using Shuffle-Sharding. Amazon Builders' Library." >}}. By spreading customers across all 28, that one (crashing) customer now knocks out only one in 28, down from one in four.

## The maths scale combinatorially

Route 53 runs this at a scale where the effect gets absurd. It uses 2,048 virtual name servers and assigns each hosted zone to a shard of four name servers{{< cite 3 "MacCárthaigh, Colm (2019). Workload Isolation Using Shuffle-Sharding. Amazon Builders' Library." >}}. The count of distinct four-server combinations is `(2048 choose 4) = (2048 * 2047 * 2046 * 2045) / 4! = 730,862,190,080`.

When the same 2,048 servers are cut into (regular) shards of four, you get 512. Shuffling them gets you 730 billion, enough for every hosted zone.

730 billion possible shards is massive, but it doesn't rule out two customers colliding. Route 53 assigns each new zone only after searching for and rejecting any candidate that would share more than two of four virtual name servers with an existing hosted zone{{< cite 3 "MacCárthaigh, Colm (2019). Workload Isolation Using Shuffle-Sharding. Amazon Builders' Library." >}}. That number is two because testing showed domain resolution is reliable even while two of its four name servers are unreachable{{< cite 2 "MacCárthaigh, Colm (2025). Comment on Donald Knuth's 2024 Christmas Lecture: Strong and Weak Components. Hacker News." >}}.

Input 2,048 servers (four per customer) into MacCárthaigh's blast-radius calculator{{< cite 4 "MacCárthaigh, Colm. shardcalc.py. GitHub Gist." >}}. Assuming purely random draws, 99.22% of customer pairs share zero servers and 0.78% share one. Only about 0.0017% share two or more. When one domain gets attacked, almost nobody else notices.

## Beyond AWS

Grafana Cloud is built on Mimir (a fork of Weaveworks/CNCF Cortex), which shuffle-shards tenants across ingesters, queriers, store-gateways, and compactors{{< cite 5 "Grafana Labs (2024). Configure Shuffle Sharding. Grafana Mimir Documentation." >}}.

Kubernetes API Priority and Fairness (APF) shuffle-shards each request across a subset of queues. The subset size (handSize) prevents one noisy client from starving the rest of them{{< cite 6 "Kubernetes. API Priority and Fairness. Kubernetes Documentation." >}}. At a handSize of 10 across 64 queues, the odds of a noisy client starving a quiet one are about 1 in 150 billion.

HashiCorp Terraform Cloud uses a cellular architecture to schedule customer workloads across a pool of Nomad clusters. Each customer is assigned a random but deterministic subset, "the odds that any two customers share the exact same virtual shard assignment is exceedingly small"{{< cite 7 "Ludden, Chris, and Anthony Davis (2023). Using Temporal at HashiCorp. Replay 2023." >}}.

## Common mistakes

You draw random shards without bounding overlap. Two customers can still end up with overlapping shards.

Shuffle sharding only isolates independent failures, like one crashing worker. Any SPoF (e.g., shared config, shared datastore) impacts everyone at once.

Mimir documents a failure mode where a query-frontend retries a crashing query (e.g., oomkiller trigger, panic, segv) against a fresh querier, so the crash works its way through the whole fleet. Mimir mitigates it with a forget-delay setting that pins retries to the same querier{{< cite 5 "Grafana Labs (2024). Configure Shuffle Sharding. Grafana Mimir Documentation." >}}.

Route53's name servers are stateless, so resizing a customer's shard costs nothing. Ingesters in Mimir hold tenant data, so shrinking a shard too soon can silently return incomplete results. Mimir documents a specific rollout order for changing shard size{{< cite 5 "Grafana Labs (2024). Configure Shuffle Sharding. Grafana Mimir Documentation." >}}.

## Put it into practice

Find the one customer who could ruin everyone else's day and identify which servers they share with other customer tenants.

Measure the maximum overlap between any two tenants' assignments. Route 53's open source Infima library enforces that bound and rejects any draw that violates it{{< cite 3 "MacCárthaigh, Colm (2019). Workload Isolation Using Shuffle-Sharding. Amazon Builders' Library." >}}.

You'll reduce your blast radius for basically nothing. Route 53's original team proved it on a total infrastructure budget in the tens of thousands of dollars, versus the tens of millions for proper packet-scrubbing hardware{{< cite 2 "MacCárthaigh, Colm (2025). Comment on Donald Knuth's 2024 Christmas Lecture: Strong and Weak Components. Hacker News." >}}.

---

## References

<ol class="references">
  <li id="ref-1">Knuth, Donald E. (2005). <em>The Art of Computer Programming, Volume 4, Fascicle 3: Generating All Combinations and Partitions</em>. Addison-Wesley. <a href="https://www.informit.com/store/art-of-computer-programming-volume-4-fascicle-3-generating-9780201853940">https://www.informit.com/store/art-of-computer-programming-volume-4-fascicle-3-generating-9780201853940</a></li>
  <li id="ref-2">MacCárthaigh, Colm (2025). Comment on "Donald Knuth's 2024 Christmas Lecture: Strong and Weak Components." Hacker News. <a href="https://news.ycombinator.com/item?id=42975315">https://news.ycombinator.com/item?id=42975315</a></li>
  <li id="ref-3">MacCárthaigh, Colm (2019). "Workload Isolation Using Shuffle-Sharding." <em>Amazon Builders' Library</em>. <a href="https://d1.awsstatic.com/builderslibrary/pdfs/workload-isolation-using-shuffle-sharding.pdf">https://d1.awsstatic.com/builderslibrary/pdfs/workload-isolation-using-shuffle-sharding.pdf</a></li>
  <li id="ref-4">MacCárthaigh, Colm. "shardcalc.py." GitHub Gist. <a href="https://gist.github.com/colmmacc/4a39a6416d2a58b6c70bc73027bea4dc/0cbe948c3b2e60289aed25f40e1a6a72dca2cec9">https://gist.github.com/colmmacc/4a39a6416d2a58b6c70bc73027bea4dc/0cbe948c3b2e60289aed25f40e1a6a72dca2cec9</a></li>
  <li id="ref-5">Grafana Labs (2024). "Configure Shuffle Sharding." <em>Grafana Mimir Documentation</em>. <a href="https://grafana.com/docs/mimir/latest/configure/configure-shuffle-sharding/">https://grafana.com/docs/mimir/latest/configure/configure-shuffle-sharding/</a></li>
  <li id="ref-6">Kubernetes. "API Priority and Fairness." <em>Kubernetes Documentation</em>. <a href="https://kubernetes.io/docs/concepts/cluster-administration/flow-control/">https://kubernetes.io/docs/concepts/cluster-administration/flow-control/</a></li>
  <li id="ref-7">Ludden, Chris, and Anthony Davis (2023). "Using Temporal at HashiCorp." <em>Replay 2023</em>. <a href="https://temporal.io/resources/on-demand/temporal-hashicorp">https://temporal.io/resources/on-demand/temporal-hashicorp</a></li>
</ol>

---

## Outtakes

MacCárthaigh described "recursively" shuffle sharding the caller's caller too, so a misbehaving downstream client burns through only its own slice of the assigned shard ([MacCárthaigh, 2021](https://www.youtube.com/watch?v=xorjrw7Xu7w)).

MacCárthaigh noted that shuffle sharding applied to rate limits resembles Stochastic Fair Blue, a fairness algorithm for stopping one flow from hogging a shared link ([Feng et al., 2001](https://www.thefengs.com/wuchang/blue/41_2.PDF)).

Infrastructure wasn't the only cost. Route 53 needed 2,048 anycast IP addresses for its virtual name servers, and had to register 512 domains to satisfy TLD glue-record requirements ([MacCárthaigh, 2025](https://news.ycombinator.com/item?id=42975315)).

Route 53 allocates each customer's four name servers from four independent stripes, one per TLD (co.uk (2LD actually), com, net, org). If one of those TLDs has a problem (e.g., TLD key-rollover mistake, DS/DNSKEY mismatch), only one of the four name servers is affected ([MacCárthaigh, 2025](https://news.ycombinator.com/item?id=42975315)).

---

## Changelog

**2026-09-07** Dropped references to Cortex (CNCF).  
**2026-09-06** Initial release.  
