+++
title = "opthash: Bridging Theory with Hardware"
date = "2026-09-06"
slug = "building-opthash"
tags = ["Design", "Research", "Engineering"]
+++

I first heard about Elastic Hashing and Funnel Hashing in a Quanta video on the biggest computer science breakthroughs of 2025. Both come from _Optimal Bounds for Open Addressing Without Reordering_, a paper that resolves a roughly 40-year-old conjecture about hash tables. The two designs keep insertion and successful lookup cheap even when the table is nearly full, without moving entries after insertion. [Quanta video](https://www.quantamagazine.org/videos/2025s-biggest-breakthroughs-in-computer-science/) · [Paper](https://arxiv.org/abs/2501.02305)

In [open addressing](https://en.wikipedia.org/wiki/Open_addressing), keys and values live in the table’s array rather than in separately allocated chains. When a key hashes to an occupied slot, the table follows a _probe sequence_ to find another. As the table fills, finding an empty slot generally takes more probes. The paper counts the slots visited. On a CPU, elapsed time also depends on how many instructions it takes to choose and check those slots, how often branches are mispredicted, and which cache lines the probes touch. Elastic can visit fewer slots, while a greedy table modeled on [`hashbrown`](https://github.com/rust-lang/hashbrown) can check a group of nearby slots together. I wanted to see how those costs played out as the tables filled.

I could not find an official implementation, so I built [opthash](https://github.com/aaron-ang/opthash-rs) in Rust to try the comparison myself. Implementing both constructions gave me a way to understand them beyond the proofs. Rust let me experiment with memory layout and SIMD while learning more of the language. [Project discussion](https://news.ycombinator.com/item?id=48365720)

## Two Ways to Fill a Nearly Full Table

### Elastic Hashing

A _greedy_ table takes the first empty slot its probe sequence reaches. Andrew Yao proved that the average insertion cost for such a table has to increase as it fills.[^greedy] Elastic avoids that restriction by limiting how long an insertion searches one array before trying another, even when the first array still has empty slots.

The table is split into arrays, each half the size of the previous one, and an insertion receives a budget for probing an array. If those probes find no room, it continues in the next array rather than spending longer in the crowded one. This non-greedy placement is what allows Elastic to keep its average insertion cost constant. The comparison with uniform probing illustrates the difference:

![Both walks hit the same crowded array, and the third slot they probe is empty. Uniform probing takes it. Elastic has used up its budget of two probes here, so it never tries that slot and moves on to the next, emptier array.](/images/building-opthash/probe-walk.svg "Skipping one free slot costs Elastic little, because the next array has far more room.")

The largest array fills to about 75 percent first. Subsequent batches work on a neighboring pair: the larger $A_i$ and the smaller $A_{i+1}$. A batch brings $A_i$ close to full and $A_{i+1}$ to 75 percent, ready for the next pair:

![Elastic fills its arrays in batches. Each array fills to 75 percent while it is the smaller of its pair, then to nearly full while it is the larger. After that, the next batch moves one array down.](/images/building-opthash/elastic-fill.svg)

Within each batch, the free space in $A_i$ and $A_{i+1}$ determines how an insertion proceeds. Those two occupancy checks select one of three cases; Case 1 is the one that limits the probes in $A_i$ before falling back to $A_{i+1}$:

![Three keys, one per case. Each checks whether Aᵢ is nearly full (Case 2: go to Aᵢ₊₁) and whether Aᵢ₊₁ is already 3/4 full (Case 3: stay in Aᵢ); otherwise it probes Aᵢ within a budget (Case 1).](/images/building-opthash/elastic-insert.svg "The budget grows as Aᵢ fills: keys late in a batch probe Aᵢ longer before falling back.")

Suppose a Case 1 insertion has a budget of two probes in $A_i$. The key’s hash gives it two positions within that array, $A_i[17]$ and $A_i[203]$. If both slots are occupied, Elastic moves on even though $A_i$ still has room elsewhere. If its first probe in $A_{i+1}$ finds slot 88 free, the key lands there.

A lookup cannot simply retrace those three insertion probes, because it does not know which batch placed the key. Instead, it uses a fixed global sequence that interleaves probes across the arrays and may visit every array before finding the key.

### Funnel Hashing

Funnel takes a different approach: it remains greedy. In 1985, Yao conjectured that uniform probing was close to optimal for worst-case insertion among greedy tables. Farach-Colton and his coauthors disproved that conjecture with Funnel, whose worst-case bound is substantially lower.[^greedy]

Funnel also has shrinking levels. Each main level uses buckets of the same width, with fewer buckets at each successive level. The table’s headroom determines the bucket width, level count, and shrink rate, and opthash uses one of the parameter choices the paper allows. An insertion checks one bucket at each level and takes the first free slot it finds. If all those buckets are full, it tries a small special area.

![Funnel insertion: the first key falls through full buckets until Level 3 has room. The second key finds every bucket full, fails in special area B, and lands in special area C, in the emptier of two buckets.](/images/building-opthash/funnel-insert.svg "Special area C uses the [power of two choices](https://www.eecs.harvard.edu/~michaelm/postscripts/handbook2001.pdf): checking two buckets instead of one keeps them far more evenly filled.")

The first implementation translated these placement rules as literally as possible. That made it straightforward to compare with the paper, but the timings showed how much work remained between a bound on probes and a fast table.

## Making Each Probe Cheaper

The first implementation stored each level in a `Vec<Option<Entry>>`. A slot check had to access the memory holding the entry because the `Option` tag sat beside it.

The paper counts each probe as one step, but the processor has to execute the instructions and fetch the memory behind that step. A probe may fetch a 64-byte _cache line_, load a key that does not match, or take a mispredicted branch. Before adding deletion and growth, I worked on those costs with fixed-size, insert-only tables, so library operations would not obscure the effect of a layout change.

[SwissTable](https://abseil.io/about/design/swisstables), the design behind Abseil’s hash tables and `hashbrown`, offered a way to reject most lookup candidates before reading their keys. It stores a small hash fingerprint in a control byte associated with each slot and compares a group of those bytes with vector instructions. Only slots with matching fingerprints need a full key comparison. This made the metadata layout a natural place to start.

Separating control bytes from entries lets a lookup scan the metadata without loading keys. opthash also groups the levels and their control bytes in one shared allocation.

```mermaid {caption="Yellow marks slot metadata. Gaps separate allocations."}
block-beta
  columns 10
  t1["Inline tags"]:10
  a0t["tag"] a0e["L0 entry"] a0t2["tag"] a0e2["entry ..."] space a1t["tag"] a1e["L1 ..."] space a2t["tag"] a2e["L2 ..."]
  t2["Separate control bytes"]:10
  b0["L0 slots"]:3 b0c["L0 ctrl"]:1 space b1["L1 slots"]:1 b1c["ctrl"]:1 space b2["L2 slots"]:1 b2c["ctrl"]:1
  t3["One shared allocation"]:10
  c0["ctrl L0 L1 L2"]:3 c1["L0 slots"]:4 c2["L1"]:2 c3["L2"]:1
  classDef ctrl fill:#f4c95d,stroke:#8a6d1d,color:#000
  classDef title fill:none,stroke:none
  class a0t,a0t2,a1t,a2t,b0c,b1c,b2c,c0 ctrl
  class t1,t2,t3 title
```

## Checking Whether a Speedup Holds

As the layout changed, some optimizations helped in one comparison and hurt in the next. Moving a field or changing the alignment of a hot loop could alter the generated code or the cache lines it touched. A lower timing therefore needed more investigation before I could attribute it to the intended optimization.

The clearest example was a mini-hash experiment that stored four extra hash bytes per slot to reject more candidates before comparing keys. Three Funnel workloads in the Python bindings initially improved by 33 to 39 percent. Before accepting the extra memory cost, I checked the comparison and found that the runs had used different classes of CPU core, one clocked a gigahertz higher than the other.

On the same pinned core, the suite’s median was flat. That did not justify four more bytes per slot, so I dropped the change.

For local comparisons, I pin the runs to one core and repeat an unchanged baseline to see how much the timings vary. When a difference persists, I use assembly and hardware counters to see whether it comes from instruction work, cache behavior, or branch prediction. CodSpeed tracks regressions in CI alongside the local runs. [Benchmark guide](https://github.com/aaron-ang/opthash-rs/blob/main/benches/README.md)

The benchmark fixture itself can also skew a comparison. In an early run, 20,000 entries filled Funnel completely while leaving Elastic and hashbrown about 70 percent full. Since occupancy affects how many slots a lookup may have to check, the [high-load sweep](#inserting-into-a-nearly-full-table) measures lookups at the same occupancy for each map.

## Checking Placement Against the Paper

Rounding Elastic’s levels to powers of two would let it select slots with a bit mask, but it would also change where keys land. opthash keeps the level sizes prescribed by the construction. The tests compare the optimized tables with simple reference implementations to check where keys land and how each table probes for them.

## Optimizing Within the Placement Rules

Elastic’s probes can scatter across cache lines, so skipping a probe can save a memory access. A Bloom filter uses a compact record of inserted keys to rule out some searches early. When the filter indicates that a key might be present, Elastic can narrow the search to the levels where it could be stored.

Funnel also uses its filter to rule out absent keys and skip levels. Within the remaining buckets, it scans the control bytes in groups and loads keys only where the fingerprints match. The filter narrows where it searches, and the fingerprints narrow which entries it reads.

## Inserting Into a Nearly Full Table

I wanted to see how close to full a table had to get before Elastic or Funnel could make up for the cost of their placement logic. The high-load benchmark measures insertions as each table approaches four target occupancies, with 65,536 and 1,048,576 slots. Each batch starts with 1.5 times the target number of free slots and inserts down to that target without growing. The benchmark also times hits and misses at each final occupancy. [Benchmark method](https://github.com/aaron-ang/opthash-rs/blob/v0.12.1/benches/README.md#high-load-sweep)

The greedy control uses hashbrown's metadata layout and probing strategy with its load cap removed. Hashbrown itself runs at 87.5% occupancy, where the control was within 1.10× of hashbrown across all three workloads and both sizes in this run.

| Final occupancy | Elastic | Funnel | Greedy control |
| ---: | ---: | ---: | ---: |
| 87.5% | 49.6 | 37.0 | 12.7 |
| 96.9% | 71.2 | 73.4 | 23.8 |
| 99.2% | 106.6 | 102.3 | 70.3 |
| 99.9% | 267.4 | 187.3 | 408.9 |

*Timings from an earlier exploratory run with 1,048,576 slots. Each number is the median batch time divided by the number of inserts, in nanoseconds per insert.*

At the first three sampled loads, the greedy control led on insertion at both sizes. At 99.9%, both maps beat it in the larger table. With 65,536 slots at that same load, Elastic took 122 ns per insert, the control took 139 ns, and Funnel took 250 ns.

The lookup results from the same run tell a different story. At 99.9% in the larger table, the control found an existing key in 7 ns, compared with 56 ns for Elastic and 62 ns for Funnel. On a miss, the control took 507 ns, while Elastic took 97 ns and Funnel took 20 ns. A membership filter can end a search early when it rules out the key. Measuring how much filtering contributed to the gap would require timing each map with and without its filter.

The two table sizes help show how much the timings can vary at the same occupancy. A larger table can put more pressure on data caches and the CPU’s cache of address translations. Probe counts and hardware counters from the same workloads would help explain the insertion crossover. Key type also limits what we can infer from the timings. These runs used 64-bit integer keys, and hashing or comparing long strings can account for more of each operation.

## Extending the Tables Into a Library

The high-load sweep starts with preallocated tables and fresh keys, close to the setting the paper analyzes for insertion and successful lookup. It also measures unsuccessful lookups, which the paper analyzes for Funnel and opthash provides for Elastic as a library operation. A general-purpose map also needs to grow and delete entries. Those operations can change what a later lookup or insertion has to do.

Suppose Funnel places a key in a later level because its first bucket is full. Deleting an entry from that first bucket leaves a slot that a future insert can reuse. A lookup for the key in the later level still needs to search past that slot. Funnel marks it as deleted with a _tombstone_ so the lookup can distinguish it from an empty slot where the search could stop.

Under churn, Elastic can exhaust the slots available to a key in its active batch while the table still has room. Recovering space can require rebuilding the table at the same size. If Elastic places a key outside its usual probe sequence, a later lookup can fall back to scanning the whole table.

## What I Would Do Differently

The measurement checks and the placement checks answered different questions. Pinning a core and rerunning an unchanged baseline helped establish whether a timing difference held under the same conditions. The reference comparison established whether that difference still described the chosen algorithm.

For another paper implementation, I would start with a simple reference and identify which choices the paper fixes before borrowing optimizations from an existing library. That gives me a test for placement changes from the first optimization. A simple reference makes it easier to check those decisions against the paper.

## What's Still Open

Both maps were faster on insertion at 99.9% occupancy in the larger benchmark table. I want to see whether that advantage holds when a long-lived map mixes inserts, lookups, and deletes. In Elastic, a rebuild reinserts every live key, and a full scan can make an individual lookup much more expensive. A mixed workload would show how often those recovery costs matter near capacity.

opthash is licensed under Apache 2.0 and available from [PyPI](https://pypi.org/project/opthash/) (`pip install opthash`) or [crates.io](https://crates.io/crates/opthash) (`cargo add opthash`). The Rust crate also builds without `std`.

Building opthash gave me a way to connect the paper’s probe bounds with the instructions, memory accesses, and library operations needed to use them. Contributions are welcome, whether you want to make the paper’s algorithms run faster or improve the library around them. [opthash on GitHub](https://github.com/aaron-ang/opthash-rs)

[^greedy]: Here $\delta$ is the fraction of the table left free. [Yao](https://doi.org/10.1145/3828.3836) proved that among greedy tables, uniform probing's average insertion cost of $\Theta(\log(1/\delta))$ probes is optimal, and conjectured that the worst-case insertion must cost about $1/\delta$. Funnel's worst case is $O(\log^2(1/\delta))$, and the paper proves that no greedy table can do better. Elastic's average cost is $O(1)$ and its worst case is $O(\log(1/\delta))$.
