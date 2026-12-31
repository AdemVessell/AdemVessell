<p align="center">
<img src="assets/hero-v2.png" alt="Adem Vessell, independent engineer. AI evaluation, compilers, creative computation." width="100%">
</p>

<p align="center">
  <a href="https://www.xn--arkh-eva.org/about/">About me</a> ·
  <a href="https://www.xn--arkh-eva.org/reviews/">Work with me</a> ·
  <a href="https://x.com/AdemVessell">X</a>
</p>

I'm Adem, an independent engineer working on **AI evaluation, software reliability, compiler correctness, and developer tools**. I also build interactive experiments in physics, graphics, and music.

I like tracking down bugs that are easy to miss. In [pytest-xdist](https://github.com/pytest-dev/pytest-xdist/pull/1383), I fixed a scheduling bug that could run a test only once when pytest had collected it twice.

[Sponsor my work for $5 a month](https://github.com/sponsors/AdemVessell) to help me reproduce bugs, write regression tests and see fixes through review.

## AI safety, evaluation, and reliability

I want useful AI systems whose claims and actions can be checked. My work connects evaluation reporting, bounded controls for agent actions, and reproducible evidence—including results that do not support the original idea.

- **Evaluation:** [SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator/pull/63) reporting changes were merged; my [monitorability reference correction](https://github.com/openai/monitorability-evals/pull/57) remains an open proposal. Neither establishes improved model capability.
- **Action boundaries:** [ProofRail and Tideglass](https://www.xn--arkh-eva.org/isaac/) demonstrate host-enforced checks in controlled settings. [AI PR Governor](https://github.com/AdemVessell/ai-pr-governor) is a public alpha. These are bounded tools, with field effectiveness still unproved.
- **Inspectable evidence:** [Glass Mind](https://github.com/AdemVessell/glass-mind) exposes a small language model's computations; [receipt-engine](https://github.com/AdemVessell/receipt-engine) checks supplied text deterministically. Inspectability is useful, but neither is a general truth or safety detector.
- **Research that can fail:** [PARS Audit](https://github.com/AdemVessell/pars-audit) preserves a no-advantage result; the [Numerical Research Kit](https://github.com/AdemVessell/numerical-research-kit) makes numerical comparisons and their limits easier to inspect.

[Explore the evidence and limits](https://www.xn--arkh-eva.org/work/#ai-reliability). I use AI tools throughout this work and document their roles in the individual projects.

## Merged upstream contributions

Fourteen authored upstream pull requests have merged across eight repositories, checked on 16 December 2026. Acceptance applies to the individual changes.

**[NVIDIA SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator/pull/63)**  
Added uncertainty estimates and paired-outcome reporting to help interpret agent-skill evaluations.

**[NVIDIA SkillSpector #1164](https://github.com/NVIDIA/SkillSpector/pull/1164)** · Static-scan startup  
Deferred OpenAI and Anthropic SDK imports for static `--no-llm` scans while preserving provider-control provenance and reporting. Added fresh-process regression tests that block the SDK imports and check the reports. Merged on 25 November 2026.

**[pytest-xdist #1383](https://github.com/pytest-dev/pytest-xdist/pull/1383)** · Grouped test scheduling  
With `--keep-duplicates`, pytest could collect a test twice while a grouped scheduler ran it only once. My fix tracks each occurrence separately, including when a worker restarts. Added regression tests for `loadscope`, `loadfile` and `loadgroup`. Merged into `master` on 15 December 2026.

**[xDSL](https://github.com/xdslproject/xdsl/pulls?q=is%3Apr+is%3Amerged+author%3AAdemVessell)** · Six merged fixes  
Repaired silent wrong results in loop flattening, floating-point optimizations, and dynamic-shape interpretation, alongside loop-rewrite and LLVM-backend checks.

<details>
<summary>Explore the six xDSL changes</summary>

- [Preserve iteration counts when flattening loops](https://github.com/xdslproject/xdsl/pull/6437)
- [Keep positive and negative zero distinct during optimization](https://github.com/xdslproject/xdsl/pull/6434)
- [Preserve special values when folding division by zero](https://github.com/xdslproject/xdsl/pull/6435)
- [Use runtime shapes in the linalg interpreter](https://github.com/xdslproject/xdsl/pull/6444)
- [Require positive factors when folding loop ranges](https://github.com/xdslproject/xdsl/pull/6436)
- [Reject unsupported LLVM call operand bundles](https://github.com/xdslproject/xdsl/pull/6443)

</details>

Also contributed a [test fix to DESC](https://github.com/PlasmaControl/DESC/pull/2330), a stellarator optimization code.

**[CrocSwap / integer-mult-bounds #851](https://github.com/CrocSwap/integer-mult-bounds/pull/851)** · Research-verifier correctness  
Hardened a verifier so incomplete or duplicate bridge-control evidence cannot pass. Added regression coverage while preserving valid reordered records and the selected mathematical result. Merged into `main` on 13 October 2026.

**[Swift Foundation #2281](https://github.com/swiftlang/swift-foundation/pull/2281)** · JSON coding-path correctness  
Fixed escaped-key reporting so coding paths use decoded JSON keys. Merged into the experimental `new-codable` branch on 6 November 2026.

**[Swift Foundation #2320](https://github.com/swiftlang/swift-foundation/pull/2320)** · Gregorian week-year boundary matching  
Fixed `Calendar.nextDate` matching at week-year boundaries and added public-API regression coverage. Merged into `release/6.5.x`.

**[Google nsjail #368](https://github.com/google/nsjail/pull/368)** · Guest-network source validation  
Rejected the unspecified IPv4 source address `0.0.0.0` in the opt-in nstun backend, with regression tests. This closes a source-validation gap that could let a workload retaining `CAP_NET_RAW` bypass source-qualified network rules. Merged into `master` on 20 November 2026.

## Open proposals

7 authored upstream proposals were open when this profile was checked on 16 December 2026. [See their detailed status and current limits](https://www.xn--arkh-eva.org/work/#pending).

## Review and qualification work

**[NVIDIA SkillEvaluator #860](https://github.com/NVIDIA/SkillEvaluator/pull/860)** · Incorporated review  
Contributed [native-resume review evidence](https://github.com/NVIDIA/SkillEvaluator/pull/860#issuecomment-7059553900); the repair and regression coverage were incorporated in deepujain’s merged PR. This is review work on another author’s implementation, not my authored patch or proof of live-model two-step Gym acceptance.

**[NVIDIA SkillEvaluator #41 / #876](https://github.com/NVIDIA/SkillEvaluator/issues/41#issuecomment-7177553826)** · Independent qualification  
Ran the corrected 100k-vector registry-overlap workload against PostgreSQL/pgvector and Qdrant and published the [results, commands and controls](https://gist.github.com/AdemVessell/8d0eea35e8caaba3d0ad054feeb8e67d). Neither backend met the full stated gate in that local proxy run. One run per engine, independent of the PR author’s runs; not production-provider validation.

Narendran Raghavan’s [pilot later merged](https://github.com/NVIDIA/SkillEvaluator/pull/876) and [shipped in SkillEvaluator v1.3.0](https://github.com/NVIDIA/SkillEvaluator/releases/tag/v1.3.0); he [publicly acknowledged my qualification work](https://github.com/NVIDIA/SkillEvaluator/issues/41#issuecomment-7257932385). In [bounded follow-up checks](https://github.com/NVIDIA/SkillEvaluator/issues/41#issuecomment-7340030909), I reproduced selected search failures on retained data and tested how they changed with search settings. Full scale qualification remains open.

**[Swift Foundation #2291](https://github.com/swiftlang/swift-foundation/pull/2291)** · Performance review  
An access-order comparison exposed repeated eviction in a proposed Chinese-calendar cache. The author replaced the direct-mapped design with a three-entry LRU and added benchmarks. A bounded local recheck confirmed the selected collision was resolved at that revision; the PR remains open, and later source integration is outside that measurement result. [Author response](https://github.com/swiftlang/swift-foundation/pull/2291#issuecomment-6147308421)

## Public security reporting

Apple credited me alongside seven other researchers for reporting [CVE-2026-132452 in WebKit](https://support.apple.com/en-us/150149). The flaw could expose sensitive user information when WebKit processed malicious web content. Apple shipped the fix on 14 December 2026 across Safari, iOS, iPadOS, macOS and visionOS.

Credited as **Arkhe**, alongside nine other reporters, in [Joomla’s CVE-2026-120653 advisory](https://developer.joomla.org/security-centre/1099-20261101-core-improper-acl-checks-in-webservice-endpoints.html) for missing access-control checks in webservice read actions. Joomla lists fixes in 5.4.11 and 6.2.1. This is shared reporting credit, not authorship of the fix or an independent fixed-version retest.

## Tools and experiments

### AI PR Governor

A local CLI for checking repository state and pull-request evidence before acting on AI-generated code. It provides machine-readable decisions and queue planning. Currently a public alpha.

[Explore the tool](https://github.com/AdemVessell/ai-pr-governor)

<table>
<tr>
<td width="50%" valign="top">
<a href="https://www.xn--arkh-eva.org/countercurrent/"><img src="https://raw.githubusercontent.com/AdemVessell/countercurrent/main/docs/assets/countercurrent.png" alt="Countercurrent public demo: a float interacting with simulated water" width="100%"></a>
<h3>Countercurrent</h3>
<p>A playable WebGPU experiment in how a moving float and shallow water affect each other. Includes model notes and numerical checks.</p>
<p><a href="https://www.xn--arkh-eva.org/countercurrent/">Try it</a> · <a href="https://github.com/AdemVessell/countercurrent">Source</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/AdemVessell/arkhe-lyric-lock"><img src="https://raw.githubusercontent.com/AdemVessell/arkhe-lyric-lock/main/docs/showcase_poster.jpg" alt="Published lyric-video output made with Arkhē Lyric Lock" width="100%"></a>
<h3>Arkhē Lyric Lock</h3>
<p>A local workflow for aligning lyrics to vocals, flagging uncertain timings, and repairing them in a browser.</p>
<p><a href="https://github.com/AdemVessell/arkhe-lyric-lock">Source and video demos</a></p>
</td>
</tr>
</table>

### ARSENAL First Drop

<p align="center">
<a href="https://ademvessell.github.io/arsenal-first-drop/"><img src="https://raw.githubusercontent.com/AdemVessell/arsenal-first-drop/main/docs/assets/cloth-webgpu.png" alt="ARSENAL's public interactive cloth-simulation workspace" width="640"></a>
</p>

Browser-native water and cloth experiments, built around interaction and documented tests. These are computational demonstrations with stated limits.

[Open the demos](https://ademvessell.github.io/arsenal-first-drop/) · [Source](https://github.com/AdemVessell/arsenal-first-drop)

## Working together

I'm interested in practical work on AI evaluation, software reliability, and developer workflows. My [website](https://www.xn--arkh-eva.org/work/) has more about the work and ways to get in touch.

I use AI tools in my workflow and document their role in individual projects. Reproducers, tests, and review feedback are part of what I share.
