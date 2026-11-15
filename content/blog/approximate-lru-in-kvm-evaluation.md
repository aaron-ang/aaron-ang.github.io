+++
title = "KVM Page Eviction, Part 2: Tracking Page Use"
date = "2026-10-09"
slug = "approximate-lru-in-kvm-evaluation"
tags = ["Engineering", "Research"]
+++

In [Part 1](/approximate-lru-in-kvm/), we replaced FIFO with CLOCK in KVM’s legacy memory management unit (MMU) for a UCSD class project. KVM caches address mappings in [_shadow pages_](https://docs.kernel.org/virt/kvm/x86/mmu.html#shadow-pages). Evicting a shadow page discards those mappings while leaving guest memory intact. If the guest accesses that memory again, a page fault lets KVM rebuild the missing mapping.

FIFO evicts the oldest shadow pages first. CLOCK skips a shadow page marked as recently used and clears the mark so it can reconsider the page on its next pass. I wanted to see whether those marks were enough to keep the mappings the guest used repeatedly.

## The Original CLOCK Implementation

On a bare-metal Intel host, I ran the `lru_reuse_test` selftest.[^setup] The guest accesses 256 regions of 2 MiB each. One last-level shadow page per region holds up to 512 mappings, one for each 4 KiB guest page. The guest touches the individual 4 KiB pages, while KVM evicts their mappings a shadow page at a time.

The guest directs 90% of its accesses to 16 hot regions. The _random_ workload chooses cold regions pseudorandomly, while the _scan_ workload visits them in order. Both choose guest pages within each region pseudorandomly. With room for 32 shadow pages, the original CLOCK and FIFO produced exactly the same fault and eviction counts on every seed.

The original implementation set the software reference bit, `lru_ref`, mainly as KVM built a link to the shadow page. Hardware could then keep using that page without returning to KVM. Rebuilding the link could set the bit again, but this happened infrequently for hot and cold pages alike.[^initial-marking] Once the clock hand cleared the initial bits, it tended to evict pages in FIFO order.

I tested two ways to track more of the guest’s activity: marking shadow pages when KVM installs mappings and consulting hardware accessed bits during eviction. The [code](https://github.com/aaron-ang/kvm) is based on [Linux 6.14-rc7](https://github.com/torvalds/linux/tree/v6.14-rc7).

## Tracking Recent Use

### Marking on Entry Installation

A newly created last-level shadow page has few mappings installed. When the guest accesses a page whose shadow entry is not present, KVM installs the missing mapping through `mmu_set_spte()`. Adding one call here records recent use by setting the containing shadow page’s `lru_ref` bit. This change is called _marking on install_. The `sp` argument below points to the shadow page’s metadata (`struct kvm_mmu_page`):

```c
/* in mmu_set_spte(), when a fault installs or updates an entry of sp */
if (!prefetch)
    mark_kvm_page_accessed(sp);
```

The same call also marks the page when a fault updates an entry that is already present. One example is a first write, which KVM must record by setting the dirty bit in the guest’s own page table.

While the guest first accesses the 4 KiB pages of a hot region, each missing mapping causes a fault, during which KVM installs the mapping and re-marks the containing shadow page. If one of these faults occurs after the clock hand has cleared `lru_ref`, it sets the bit again, giving the page a second chance when the hand returns. With fewer accesses, a cold region is less likely to have its shadow page re-marked before the hand returns.

Once all 512 entries are present and permit the guest’s reads and writes, those accesses proceed in hardware without reaching KVM, so they no longer re-mark the shadow page. A region can therefore remain hot without its shadow page being re-marked. If KVM evicts the shadow page, later accesses have to rebuild its entries and mark it again as they do so. The figure below compares one hot page and one cold page with marking on creation only and with marking on install:

![Hot shadow page H and cold shadow page C each map one 2 MiB region. In panel (a), both bits are 0 when the hand returns, and it zaps the older H. In panel (b), installing a mapping re-marks H first, so C is zapped.](/images/approximate-lru-in-kvm/ref-signals.svg "Only two of the cache's shadow pages are shown, and the clock hand's trips around the rest of the ring are skipped.")

### Reading Hardware Accessed Bits

Hardware _accessed_ bits provide information about uses that do not fault into KVM. The CPU sets these bits as it uses shadow entries, and the `lru_age` module parameter lets the eviction sweep consult them. When it finds an accessed bit set, the sweep clears it and gives the page a second chance, as it would for `lru_ref`. In the next figure, a hit on $H$ leaves that hardware record even though KVM receives no fault and both pages have `lru_ref` cleared.

![H and C both have lru_ref 0, and each entry now carries an accessed bit. A hit on H sets one without a fault. The clock hand finds it set, clears it and keeps H; C has none set and is zapped.](/images/approximate-lru-in-kvm/ref-abits.svg "Compare panel (a) of the previous figure: the same two pages with `lru_ref` at 0, where the hand zapped $H$ instead.")

`lru_age` has two modes, which differ in which entries the sweep reads:

- **Leaf:** all 512 entries in the shadow page. In a last-level page, these are _leaf_ entries: the bottom level of the shadow page table, where each present entry maps guest memory directly.
- **Parent:** the entry in the next level up that points to the shadow page; a shadow page usually has only one. The CPU sets that entry's accessed bit whenever it walks through it to reach any of the page's entries.

Leaf mode also clears the bits that host reclaim uses to identify recently accessed guest pages. Parent mode leaves those bits available to reclaim:

![One parent entry points to shadow page sp, which holds 512 leaf entries. Leaf mode (lru_age=1) reads and clears all 512 leaf accessed bits, the same bits host reclaim ages. Parent mode (lru_age=2) reads only the parent entry.](/images/approximate-lru-in-kvm/leaf-vs-parent.svg "`kvm_age_gfn` and `kvm_test_age_gfn` are the KVM functions that host reclaim calls to read and age the leaf bits.")

The sweep checks the software reference bit first. A set accessed bit can give a shadow page another chance after its software bit has been cleared.[^sweep-budget]

### Reuse-Test Results

I replayed the same access sequences under each policy at three cache limits and averaged the fault counts across runs. A reported 0% is an exact tie.[^reuse-method]

{{< table title="Change in page faults vs FIFO in lru_reuse_test" caption="Negative values mean fewer faults than FIFO. Best result per row is bold; rows where no policy beats FIFO have no bold entry." >}}

| Workload | Cache pages | FIFO faults | on creation | on install | install + leaf bits | install + parent bits |
| --- | --: | --: | --: | --: | --: | --: |
| random | 32 | 208,396 | 0% | 0% | +0.2% | 0% |
| random | 64 | 174,454 | −8% | −61% | −62% | **−81%** |
| random | 128 | 118,977 | +3% | −65% | **−74%** | −61% |
| scan | 32 | 208,644 | 0% | 0% | +0.2% | 0% |
| scan | 64 | 178,357 | −10% | **−81%** | **−81%** | **−81%** |
| scan | 128 | 142,826 | −22% | **−81%** | **−81%** | **−81%** |
{{< /table >}}

In the 32-page cache, every policy evicted as many shadow pages as FIFO on every seed. Fault counts also matched FIFO, except under leaf mode, which took 0.2% more, or about 380 extra faults per run.

The eviction batch explains why marking on install still behaved like FIFO at this limit. Each eviction call runs until the cache has room for 25 more shadow pages. Because a call starts with room for fewer than 5, it evicts about 20 shadow pages, most of the cache. Before the next call, faults install new mappings in nearly every page left in the cache and mark it again. The sweep's first lap therefore clears every bit and zaps nothing; its second lap zaps the oldest pages first, as FIFO does. The figure shows one such call with only `lru_ref` in use:

![Eight pages of the 32-page cache, all with bit 1, drawn from head to tail. In one eviction call, the hand's first lap clears every bit and zaps nothing; its second lap zaps from the tail, oldest page first.](/images/approximate-lru-in-kvm/small-cache.svg "With accessed bits enabled, the hand spends its second lap clearing those bits and zaps on its third.")

At 64 and 128 pages, marking on install reduced faults by 61–81% relative to FIFO. Marking on creation cut faults by at most 22% and added about 3% in the 128-page random test.[^paired-comparisons]

Reading accessed bits helped only in the random workload. In the larger scan caches, both modes matched marking on install alone on every seed. Leaf mode reduced faults by up to 25% relative to marking on install alone, in the 128-page random test. Parent mode had a larger benefit in the 64-page random test, where it roughly halved faults. In the 128-page random test, parent mode incurred 12% more faults than marking on install alone.[^paired-comparisons] The fault counts favor different modes at different cache sizes, but each sweep also has to pay for the entries it reads.

## Redis Results

To see whether fewer faults improved application throughput, I ran [Redis](https://redis.io/) in a guest and measured SET, GET, LPUSH, and LPOP with [`redis-benchmark`](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/benchmarks/). The workload needed a little over 128 shadow pages, so I tested limits of 80, 96, and 128 pages to force eviction. KVM’s default limit for the 1 GiB guest was about 10,500 pages.[^redis-cache-limit]

The rankings varied from run to run, so I repeated each comparison 16 times and shuffled the policy order to spread changes in host load across the policies.[^redis-method]

{{< table title="Redis: evictions and throughput by policy" caption="Medians of 16 runs per policy and cache size. Throughput is the mean requests per second across the four benchmark tests. Percentages show the change in each median relative to FIFO." >}}

| Cache pages | Measure | FIFO | on install | install + leaf bits | install + parent bits |
| --- | --- | --- | --- | --- | --- |
| 80 | evictions | 982,858 | −47% | +1% | −53% |
| 80 | requests/s | 5,006 | +107% | −27% | +134% |
| 96 | evictions | 139,095 | −39% | −28% | −64% |
| 96 | requests/s | 27,930 | +58% | +1% | +121% |
| 128 | evictions | 1,929 | −19% | −35% | −36% |
| 128 | requests/s | 179,399 | +0.6% | +0.6% | +0.9% |
| KVM’s default | evictions | 0 | 0 | 0 | 0 |
| KVM’s default | requests/s | 182,967 | +0.2% | +0.1% | +0.1% |
{{< /table >}}

At 80 pages, leaf mode took 25% fewer faults than FIFO but handled 27% fewer requests per second. It scanned a median of 1.4 billion entries per run, compared with about 1.1 million in parent mode. The profile of the two host cores running the guest shows the cost of those scans: the functions that read and clear accessed bits accounted for 34–37% of samples in leaf mode and 0.3% in parent mode.[^profile] At 96 pages, the sweep ran less often, and leaf mode roughly matched FIFO’s throughput while evicting 28% fewer pages.

Marking on install alone and parent mode cut faults by 41–60% in the two small caches. Both raised throughput, with confidence intervals that excluded zero. Parent mode led in each, more than doubling FIFO’s request rate.[^redis-intervals] At 128 pages, CLOCK still reduced evictions and cut faults by 4–7%, but throughput changed by less than 1%. At KVM’s default limit, Redis evicted nothing. All policies still took about 100,000 faults, leaving CLOCK no eviction-related faults to prevent. Runs with 1,000,000 requests per test showed the same pattern.[^metal-long]

## pgbench Results

I used pgbench to test CLOCK with a workload that could fill KVM’s cache at its default limit. PostgreSQL starts a separate server process for each client connection, with its own address space and shadow pages. At 16 clients, their mappings fit and KVM evicted nothing. With 200 clients, the workload exceeded KVM’s default shadow-page limit and triggered eviction. Every run finished under each policy.[^pgbench-method]

{{< table title="pgbench at KVM’s default cache size" caption="Medians of 8 runs per policy. Counts cover only the benchmark. Percentages show the change in each median relative to FIFO." >}}

| Clients | Measure | FIFO | on install | install + leaf bits | install + parent bits |
| --- | --- | --- | --- | --- | --- |
| 16 | evictions | 0 | 0 | 0 | 0 |
| 16 | transactions/s | 7,070 | +0.1% | −0.1% | +0.2% |
| 200 | evictions | 521,552 | −18% | −44% | −45% |
| 200 | transactions/s | 3,452 | +17% | +18% | +33% |
{{< /table >}}

At 200 clients, every CLOCK run beat the fastest FIFO run. Leaf and parent mode evicted about the same number of pages, but parent mode processed 12% more transactions per second, consistent with the cost of scanning leaf entries in Redis. In one reference run with a cache large enough to avoid eviction, pgbench reached 4,807 transactions per second. Parent mode recovered more than 80% of the roughly 1,350 transactions per second that FIFO lost relative to that run. The size of the gap is approximate because the reference is a single run.

## Accessed Bits and Host Reclaim

Can CLOCK erase the evidence the host uses to decide which guest pages to swap out? Under memory pressure, the host checks leaf accessed bits for signs of recent use. Leaf mode can erase that record by clearing the bits during a sweep. Any policy can erase it by evicting the shadow page that holds them. I tested both cases using the same hot and cold regions as in the reuse test.[^reclaim-lists]

### Clearing Accessed Bits

The first test uses the kernel's [idle-page tracking](https://docs.kernel.org/admin-guide/mm/idle_page_tracking.html), which asks KVM about recent use the same way host reclaim does but swaps nothing. In a 128-page cache under leaf mode, idle-page tracking reported about 8% of hot pages as idle after the guest had used them, and every seed produced some of these reports. Under FIFO and marking on install alone, it reported none. Under parent mode, only one of ten seeds produced such reports, and that seed reported two pages.

The second test checks whether those false reports lead host reclaim to swap out hot pages. It boots the host with 8 GiB of memory, forces reclaim to swap a fixed amount of guest memory to a dedicated disk, and records which pages reclaim picks. In the 128-page cache, leaf mode lost an average of 1.4% of hot pages to swap. FIFO, marking on install alone, and parent mode lost 0.0–0.2%. For each of those three policies, the interval for leaf mode's excess lay entirely above zero. Nearly all the hot pages swapped out under leaf mode still had shadow entries, suggesting that clearing their accessed bits mattered more than evicting those entries.[^swap-intervals]

Leaf mode changes which shadow pages CLOCK evicts as well as which accessed bits it clears. To test clearing on its own, I added a variant of marking on install. When the hand spares a shadow page because its reference bit is set, the variant clears that page’s leaf accessed bits and still bases eviction decisions on the reference bit alone. Without host reclaim, its eviction counts matched marking on install exactly.

With reclaim running, the variant swapped out 0.1% of hot pages, about the same as marking on install alone. Leaf mode reaches the accessed bits only on pages that went unmarked since the hand’s previous visit, and it scanned about twice as many entries as the variant. The different pages it scanned may explain why the variant did not reproduce the extra swapping.

### Eviction and Access History

Zapping a last-level shadow page removes the entries for its 2 MiB region along with their accessed bits. Until the guest faults those mappings back in, KVM has no shadow entries from which to report recent use:

![One last-level shadow page maps the 4 KiB guest pages of one 2 MiB region, and the CPU has set the accessed bits of the hot pages' entries. The eviction policy zaps the page, and its accessed bits go with it. KVM then reports no recent use for the region, and host reclaim may swap out some of its pages, hot ones included.](/images/approximate-lru-in-kvm/eviction-drops-abits.svg "Only 16 of the shadow page's 512 entries are drawn, and which pages host reclaim swaps out is illustrative.")

The swap test found no sign of this effect. Under FIFO in the 128-page cache, 27% of hot pages had no shadow entry at the end of a test interval. Even so, reclaim swapped out hot pages in only one of 64 runs, and that run lost 8 of them. A 2,048-page cache, which never evicted, lost hot pages about as rarely.

One likely reason is that KVM marks the host page accessed, through `mark_page_accessed()`, each time it handles a fault on that page. A hot page whose entry is zapped is soon used again, and the fault that rebuilds the entry records the use that the zap erased. Two more variants restored that record at zap time instead of waiting for the next fault, either by marking the page accessed or by setting its young flag. Under FIFO and marking on install alone, neither variant changed the share of hot pages swapped out by more than 0.2 percentage points.

## What the Measurements Show

Marking on install accounted for most of the fault reduction in the reuse test. Parent accessed bits also let CLOCK recognize some accesses that did not fault, at a fraction of the scan cost of leaf mode. Parent mode had the highest median throughput wherever Redis or pgbench triggered eviction, and the reclaim tests found no measurable increase in hot-page swapping.

These measurements cover the legacy MMU under shadow paging on one Intel host. The TDP MMU was outside the scope of the tests. The application gains depended on eviction pressure. Redis needed a deliberately small cache to create that pressure. Pgbench with 200 clients reached KVM’s default limit, and parent mode raised median throughput by 33% over FIFO.

[^setup]: The host was an AWS c5n.metal instance with two 18-core Intel Xeon Platinum 8124M CPUs. All measurements use the legacy MMU under true shadow paging, with Intel’s extended page tables disabled (`kvm_intel.ept=0`, `kvm.tdp_mmu=0`). Selecting the legacy MMU alone does not disable hardware translation; [Part 1 explains the distinction](/approximate-lru-in-kvm/#which-kvm-path-the-patch-changes) and [reports correctness checks on the same host](/approximate-lru-in-kvm/#correctness-checks-on-a-bare-metal-host). The selftests used a test build of the published code without debugging options. Its extra module parameters select marking on creation only, disable the FIFO fallback, or enable the test variants described below. The Redis and pgbench runs used the published code, which behaves like the test build for the four policies they compare. Each selftest and guest ran with one vCPU, pinned to two physical cores on one NUMA node.

[^initial-marking]: `__kvm_mmu_get_shadow_page` marks a page when it is looked up or created while KVM builds a parent link. The initial implementation also marks successful `fast_page_fault` operations, which update permissions without taking `mmu_lock`. The `lru_ref_skips` counter records each page the hand spares because its reference bit is set. With marking on creation only, it recorded a median of about 1.1 skips per shadow page created in every reuse-test configuration, consistent with one skip for each creation mark and few afterward. [Part 1 covers the marking paths and their interaction with the sweep](/approximate-lru-in-kvm/#implementing-clock).

[^sweep-budget]: A sweep without accessed-bit checks can take up to two laps: one to clear software reference bits and one to return to the pages it spared. With accessed-bit checks enabled, KVM allows a third lap because a page can be spared once for its software bit and again for its hardware bits. If the bounded sweep frees nothing, KVM falls back to FIFO. Running vCPUs can set accessed bits again after the sweep clears them. The `lru_fifo_fallbacks` counter stayed at zero in the reuse and swap tests and in the [stress tests in Part 1](/approximate-lru-in-kvm/#correctness-checks-on-a-bare-metal-host).

[^reuse-method]: Each seed generates a sequence of 200,000 accesses, and rows average 20 seeds each. The exceptions are the random row at 128 pages and the two larger scan rows, which average 35. All seed counts were fixed before the runs. Every policy replays the same seeds, each in a fresh VM. The guest has 256 regions of 2 MiB each. A hot set of 16 regions receives 90% of accesses.

[^paired-comparisons]: Percentage changes are calculated within each seed and then averaged, rather than reconstructed from the table’s rounded percentages. Each interval is an unadjusted 95% t-interval over the seeds of its row. In the random workload at 128 pages (random/128), the interval for creation-only CLOCK ran from 2.5% to 3.0% more faults than FIFO. Relative to marking on install alone, leaf mode’s interval ran from 23% to 28% fewer faults in random/128. In random/64, leaf mode’s interval ran from 0.1% to 2.6% fewer. For parent mode, the interval ran from 48% to 54% fewer faults in random/64. In random/128, it ran from 6% to 18% more.

[^redis-cache-limit]: In this kernel version, the default limit is 2% of the guest memory pages KVM tracks, with a minimum of 64. KVM tracks guest memory twice, once for normal operation and once for [System Management Mode](https://en.wikipedia.org/wiki/System_Management_Mode).

[^redis-method]: Each policy ran 16 times per cache size, and each benchmark test within a run sent 20,000 requests. The guest ran Ubuntu’s 6.8 kernel with 1 GiB of memory. Each run booted a fresh guest, and cache-size order and policy order were shuffled within each round after one discarded warm-up run. Counts cover the whole run, including the guest’s boot. The eviction counter is `mmu_recycled`. No run crashed or hung.

[^redis-intervals]: Each interval is a 95% percentile bootstrap interval for the change in a median, not adjusted for multiple comparisons. Relative to marking on install alone, parent mode’s throughput was 13% higher at 80 pages (interval 1% to 23%) and 40% higher at 96 pages (34% to 44%). It evicted 13% fewer pages at 80 pages (3% to 22%) and 40% fewer at 96 pages (35% to 42%).

[^profile]: `perf` sampled both cores for the whole of three runs per mode. The two functions are `kvm_mmu_sp_test_and_clear_young`, which walks a shadow page’s entries, and `spte_test_and_clear_young`, which tests and clears one entry. Under both modes, zapping shadow pages took another 17–24% of samples.

[^metal-long]: These runs used eight runs per policy and cache size. Relative to FIFO, marking on install raised throughput by 60% at 80 pages and 48% at 96 pages, and parent mode by 85% and 94%. Leaf mode changed it by −29% and −4%. At 128 pages and at KVM’s default size, throughput differed by less than 1%.

[^pgbench-method]: The guest had 2 GiB of memory and ran PostgreSQL 16 with 512 MB of shared buffers, a scale-40 database prewarmed into those buffers, and the read-only `pgbench -S` workload with one pgbench thread. Each run used a fresh copy of the database. Runs processed 12,000 transactions per client with 16 clients and 1,000 with 200, lasting about 30 and 60 seconds. In a pilot run with 100 clients and a cache too large to require eviction, the highest sample showed about 22,000 shadow pages in use, only slightly above the default limit, so the main runs used 200 clients. Policy order was shuffled within each of 8 rounds.

[^reclaim-lists]: Both tests ran with the host’s [multi-generational LRU](https://docs.kernel.org/admin-guide/mm/multigen_lru.html) disabled, so reclaim used the classic active and inactive lists. With it enabled, idle-page tracking also reported about 6% of hot pages as idle under FIFO. That LRU’s version of `folio_mark_accessed()` does not clear a page’s idle flag. As a result, a use recorded through a fault does not count once the page’s shadow entry has been zapped.

[^swap-intervals]: Each policy ran the same 64 seeds. After a warm-up, each run turned swap on and locked host memory until only 40 MiB remained available, then kept locking more during six test intervals until 24 MiB in total had been swapped out, while the guest kept accessing its hot regions. At the end of each interval, the test read the host's page map to see which hot and cold guest pages were swapped out. Percentages are means over seeds. Each interval is a 95% percentile bootstrap interval over seeds, paired by seed for comparisons between policies and not adjusted for multiple comparisons. Swap went to a dedicated 2 GiB EBS volume, the host used the classic LRU lists, and proactive memory compaction was off. A 2,048-page cache, large enough that nothing was evicted, served as a no-eviction baseline. The host's out-of-memory killer ended six runs early; each was rerun with the same seed. Before the main runs, one run per policy without reclaim confirmed that no hot pages were swapped out.
