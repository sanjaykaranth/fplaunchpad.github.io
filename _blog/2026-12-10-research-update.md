---
layout: blog-post
title: "What we work on: FP Launchpad's research projects"
date: 2026-12-10
author: Sanjay Karanth
permalink: /blog/2026-12-research-update/
published: true
unlisted: true
blurb: >-
  A guide to FP Launchpad's projects for people who want to contribute:
  verified garbage collectors, OCaml runtimes, replicated data types,
  verified compilers, explainable cryptography, hardware compartments, typed
  pipelines for climate data, and our teaching and community work.
---

Through recent events like the currently running [PL Winter School](/winter-school-2026/) and our [outreach activities](/blog/2026-11-fp-launchpad-in-the-community/) earlier this year, we've met many people enthusiastic about participating in our activities. In this blog post we do a whirlwind tour with many references and links to understand more about them. Find out what interests you and get in touch!

FP Launchpad works on runtimes, compilers and security mechanisms whose behaviour can be proved, and teaches and builds a community around functional programming. This post describes each project, what the team is working on now, and where a newcomer can start.

Volunteers who fill in the [contributor interest form](https://fplaunchpad.org/work-with-us/) are matched to one or two projects based on their background, and work with the team on our [Zulip](https://fplaunchpad.zulipchat.com/join/xc4hb7eprn2xidfgpkamor5q/) by forking the project's repository and opening pull requests. The [volunteers page](https://github.com/fplaunchpad/public_docs/blob/main/volunteers.md) lists the projects open to volunteers, and the [Active projects](/projects-preview/) page lets you filter every project by theme, output type, research group and status, or browse [everything by output type](/projects-preview/#by-output), such as all papers or all talks.

<p style="font-size:0.9em;color:#666;border-top:1px solid #eee;border-bottom:1px solid #eee;padding:0.5em 0;margin:1.2em 0;"><strong>In this post:</strong> <a href="#how-it-fits-together">Overview</a> · <a href="#runtimes-and-memory-management">Runtimes</a> · <a href="#concurrency-and-replicated-data">Concurrency</a> · <a href="#formal-methods">Formal methods</a> · <a href="#security">Security</a> · <a href="#social-good">Social good</a> · <a href="#education-and-training">Education and training</a> · <a href="#community-and-mentorship">Community and mentorship</a> · <a href="#getting-involved">Getting involved</a></p>

## How it fits together

Every project has one or more of five themes, and produces one or more of five types of output. The tags under each project below use this colour code, with a label if the project is planned or paused.

{% include projects-legend.html %}

## Runtimes and memory management

A language runtime manages memory, threads and effects for the programs that run on it, and these projects work on the runtimes of [OCaml](https://ocaml.org/) 5 and its extension [OxCaml](https://oxcaml.org/).

<figure style="margin:1.5em 0;" markdown="0"><svg viewBox="0 0 680 300" width="100%" role="img" aria-labelledby="gcfig-t" style="max-width:680px;font-family:inherit;"><title id="gcfig-t">The OCaml runtime with three garbage collectors that plug into it, measured by benchmarks and an agent harness; the verified collector runs on OCaml 4.14 today, and OCaml 5 support is planned</title><defs><marker id="gcarr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#555"/></marker></defs><rect x="150" y="20" width="300" height="50" rx="6" fill="#eef5fe" stroke="#2a7ae2"/><text x="300" y="42" text-anchor="middle" font-size="15" font-weight="600" fill="#1f3b63">OCaml 5 runtime</text><text x="300" y="60" text-anchor="middle" font-size="12" fill="#1f3b63">memory, domains, effect handlers</text><line x1="210" y1="70" x2="105" y2="140" stroke="#555" marker-end="url(#gcarr)"/><line x1="300" y1="70" x2="300" y2="140" stroke="#555" marker-end="url(#gcarr)"/><line x1="390" y1="70" x2="495" y2="140" stroke="#555" stroke-dasharray="5 4" marker-end="url(#gcarr)"/><rect x="452" y="88" width="46" height="15" fill="#fdfdfd"/><text x="456" y="99" font-size="11" fill="#666">planned</text><rect x="212" y="117" width="176" height="15" fill="#fdfdfd"/><text x="300" y="128" text-anchor="middle" font-size="11" fill="#666">garbage collectors that plug in</text><rect x="20" y="140" width="170" height="64" rx="6" fill="#f3f4f6" stroke="#999"/><text x="105" y="166" text-anchor="middle" font-size="13" font-weight="600" fill="#333">Stock collector</text><text x="105" y="184" text-anchor="middle" font-size="11" fill="#555">the baseline</text><a href="#ocaml-on-mmtk"><rect x="215" y="140" width="170" height="64" rx="6" fill="#fff7d6" stroke="#d4a017"/><text x="300" y="166" text-anchor="middle" font-size="13" font-weight="600" fill="#5a4300">MMTk + Bactrian</text><text x="300" y="184" text-anchor="middle" font-size="11" fill="#5a4300">try new collector designs</text></a><a href="#a-verified-garbage-collector"><rect x="410" y="140" width="170" height="64" rx="6" fill="#fff7d6" stroke="#d4a017"/><text x="495" y="161" text-anchor="middle" font-size="13" font-weight="600" fill="#5a4300">Verified collector</text><text x="495" y="178" text-anchor="middle" font-size="11" fill="#5a4300">proved correct in F* and Pulse</text><text x="495" y="194" text-anchor="middle" font-size="11" fill="#5a4300">runs on OCaml 4.14 today</text></a><a href="#benchmarking-ocaml"><rect x="20" y="236" width="300" height="46" rx="6" fill="#f0faf2" stroke="#3a9a52"/><text x="170" y="256" text-anchor="middle" font-size="13" font-weight="600" fill="#1d4d2a">Benchmarks and agent harness</text><text x="170" y="272" text-anchor="middle" font-size="11" fill="#1d4d2a">measure every collector the same way</text></a><path d="M105 222 H495 M105 222 V208 M300 222 V208 M495 222 V208 M170 236 V222" stroke="#3a9a52" stroke-dasharray="4 3" fill="none"/><a href="#finding-runtime-bugs-with-agents"><rect x="360" y="236" width="300" height="46" rx="6" fill="#fdecec" stroke="#d05a5a"/><text x="510" y="256" text-anchor="middle" font-size="13" font-weight="600" fill="#6b1f1f">Agents and proofs find runtime bugs</text><text x="510" y="272" text-anchor="middle" font-size="11" fill="#6b1f1f">fixes go upstream to OCaml</text></a><path d="M640 236 C 670 150, 620 60, 452 45" stroke="#d05a5a" stroke-dasharray="4 3" fill="none" marker-end="url(#gcarr)"/></svg><figcaption style="font-size:0.9em;color:#666;margin-top:0.4em;">How the runtime projects relate. Each box links to its section.</figcaption></figure>

### A verified garbage collector

When a program no longer needs an object, the garbage collector reclaims its memory; if it gets this wrong, it corrupts data the program is still using. This project builds a collector for OCaml in [F\*](https://fstar-lang.org/) and its concurrent separation logic, Pulse, with machine-checked proofs that it is correct, and runs it inside the real OCaml runtime. It started from the [verified collector](https://link.springer.com/article/10.1007/s10817-025-09721-0) built by [Sheera Shamsu](https://in.linkedin.com/in/sheera-shamsu-70377522) (Research Staff) for her PhD, and continues with Microsoft Research in [pulse-verified-gc](https://github.com/FStarLang/pulse-verified-gc).

What began as a stop-the-world mark-and-sweep collector is now generational and incremental, with an OCaml 5-style page allocator. Its proofs guarantee that each cycle frees exactly the garbage, within two cycles, without changing what the program sees. Now under review: making these proofs [plug-and-play](https://github.com/FStarLang/pulse-verified-gc/pull/66), so any allocator, marker, sweeper or write barrier that meets its contract inherits them. Next, [Akhil Tulluri](https://tulluri.me/) (Research Staff) is adding weak references and ephemerons: modelling, implementing, proving and integrating them into the runtime. Sheera is working on a pacing theorem, proving that the heap stays within OCaml's space-overhead bound. The verified runtime is still slower than stock OCaml, about 10.2 s against 8.8 s on binarytrees.

{% include project-meta.html id="verified-gc" %}

### OCaml on MMTk

OCaml's own collector is highly tuned and tied closely to the runtime, which makes trying a different collector design a large engineering task. [ocaml-mmtk](https://github.com/fplaunchpad/ocaml-mmtk), led by [Pragyansh Chaturvedi](https://people.ubuntu.com/~r41k0u/portfolio/) (Fellow), connects OCaml to the [Memory Management Toolkit](https://www.mmtk.io/) (MMTk), a framework with several collectors to experiment with. The OCaml-like collector in MMTk, Bactrian, now matches stock OCaml on most benchmarks, and multi-domain programs using effects through [Eio](https://github.com/ocaml-multicore/eio) run faster than on stock OCaml. Current work is on parallel marking, a nursery that adapts its size, and a cheaper write barrier.

{% include project-meta.html id="ocaml-mmtk" %}

### Benchmarking OCaml

[Navaneeth Nambiar](https://www.linkedin.com/in/navaneeth-nambiar/) (Research Staff) and [B Sanjeev Reddy](https://www.linkedin.com/in/sanjeev-sde/) (MS student) work with [Tarides](https://tarides.com/) on the [ocaml-bench](https://github.com/ocaml-bench) suites, which measure the OCaml runtime. They are working out how to pick a small set of benchmarks that still covers the range of program behaviour, using profiling data and clustering, and plan to port the [DaCapo](https://www.dacapobench.org/) workloads used in the garbage collection literature. Navaneeth used the suites to evaluate automatic compaction for upstream OCaml.

{% include project-meta.html id="benchmarking" %}

### Agents for runtime performance

[Madan Vijayaraghavan](https://github.com/MadandotV), an IIT Madras undergraduate doing a research project with us, is building a harness in which coding agents propose changes to make the OCaml 5 multicore runtime faster. Each change goes through the OCaml test suite and repeated, statistically sound measurements, focusing on stop-the-world synchronisation and collector overheads, with known upstream fixes as ground truth.

{% include project-meta.html id="agentic-harness" %}

### Finding runtime bugs with agents

[KC Sivaramakrishnan](https://kcsrk.info) (Faculty) has been pointing coding agents at the OCaml 5 runtime to find bugs, and has the agents write formal proofs to check what they find. He describes the approach in [The Unreasonable Effectiveness of Vibeproving for Bug Finding](https://kcsrk.info/ocaml/verification/llm/2026/12/02/vibeproving-for-bug-finding/), and several of the fixes are in the runtime support for effect handlers.

{% include project-meta.html id="runtime-bug-finding" %}

### Typed effects for OCaml

[Alina Banerjee](https://www.blue-indus.in/) (Research Staff) is reviewing the literature on effect systems, to propose how OCaml could type its effects.

{% include project-meta.html id="ocaml-effects" %}

## Concurrency and replicated data

These projects build model checkers and proofs for concurrent and distributed programs.

### Lock-free transactional memory

[Reagents](https://aturon.github.io/academic/reagents.pdf) are composable lock-free operations: small atomic steps that can be combined into larger ones that still take effect atomically. [Durwasa Chakraborty](https://durwasa-chakraborty.github.io) (PhD student) and [Vimala Soundarapandian](https://sites.google.com/view/vimala90/) (Research Scientist) are building them up in layers and proving them correct against an operational semantics in Lean. The proof for pessimistic locking is complete; the proof for optimistic locking, which needs a stronger invariant, is in progress, with [Emmadisetty Sai Shervan](https://github.com/shervan0714) and [Krutarth Patel](https://github.com/kuku929) recently joining the work.

{% include project-meta.html id="lock-free-stm" %}

### Replicated data types

Replicated data types let copies of data on different machines change independently and merge later, as in collaborative editors. The copies must converge, and the merged result must also preserve what the application intends. [Nitish Yadav](https://yadavnitishyn.github.io/NitishYadavWebpage/) (PhD student), with Vimala, KC and [Kartik Nagar](https://kartiknagar.github.io), builds model checkers that explore every way replicas can interleave, and has moved from operation-based to state-based CRDTs. Sal combines automated proofs in Lean with testing and visual counterexamples, and has verified collaborative editing algorithms such as RGA and Peritext; Vimala is restructuring its proofs into reusable modules.

{% include project-meta.html id="rdt-model-checking" %}

{% include project-meta.html id="sal" full=true %}

### LLM inference on CPU

Running large language models on CPUs is limited by memory bandwidth, much of which goes to the key-value cache, and [Aadi Srivastava](https://in.linkedin.com/in/aadi-srivastava) (BTech student) is studying how to compress that cache.

{% include project-meta.html id="llm-inference-cpu" %}

DSCheck, a model checker for lock-free OCaml code used in the Concurrent Programming course, is paused for now.

{% include project-meta.html id="dscheck" full=true %}

## Formal methods

These projects apply machine-checked proofs, often written with coding agents, to compilers, kernel code, cryptography and network protocols.

### F\* to eBPF

eBPF lets programs run inside the Linux kernel, and the kernel checks each one with a verifier before loading it. Pragyansh and [Somnath Pai](https://github.com/spai006) (Intern) are compiling verified [F\*](https://fstar-lang.org/) programs to eBPF, so the guarantees come from a proof rather than from the kernel's checks alone. The same work turned up a bug in the kernel's BPF code that allowed escaping nested containers, which Pragyansh reported and fixed upstream.

{% include project-meta.html id="fstar-ebpf" %}

### Verified compilers, written with agents

[Vipul Cariappa](https://vipulcariappa.xyz/) (Fellow) synthesises verified compilers from a language's formal semantics in [compsynth](https://github.com/fplaunchpad/compsynth): a search proposes a translation for each grammar rule, an SMT solver checks it, and a Lean proof shows that checked translations compose into a correct compiler, and a C-to-WebAssembly compiler written with Claude has been verified this way. [Nandha Gopi Krishna N](https://github.com/nandhagk) (BTech student) works on verified program analysis, including deriving running-time bounds from Rocq definitions. A related direction translates OCaml into [Hax](https://hax.cryspen.com/) and [Aeneas](https://aeneasverif.github.io/) for verification.

{% include project-meta.html id="verified-compilers" %}

### Explainable cryptography and verifiable voting

With [Pramaana Labs](https://pramaanalabs.ai/), KC and [Aishwarya Thiruvengadam](https://cystar.iitm.ac.in/aishwarya-inner-people/) (IIT Madras) are building machine-checked explanations of cryptography in Lean: a reader asks whether a definition or protocol rules something out, and gets an answer backed by a proof, a counterexample or an attack. [Avik Shakhari](https://github.com/recluse099) (Fellow) is formalising the textbook *Introduction to Modern Cryptography* by Katz and Lindell chapter by chapter. [Vishakh Desai](https://github.com/vishakhdesai) (MS student) has proved ballot secrecy for the Helios voting protocol, including a known attack and its repair, and receipt-freeness for BeleniosRF in [EasyCrypt](https://www.easycrypt.info/), as steps towards an open-source, verifiable voting system.

{% include project-meta.html id="explainable-crypto" %}

### Towards a verified internet

KC has started formalising the TCP specification, as part of a broader effort led by [Anil Madhavapeddy](https://anil.recoil.org) to turn the prose RFCs that specify internet protocols into formal specifications that implementations can be checked against.

{% include project-meta.html id="verified-internet" %}

### Planned

One project is planned but not yet started: using type systems to constrain what LLM agents can do.

{% include project-meta.html id="types-llm-agents" full=true %}

## Security

Several projects fit together into one stack, from the processor up to a voting application, where each layer's guarantees can be checked.

<figure style="margin:1.5em 0;" markdown="0"><svg viewBox="0 0 680 330" width="100%" role="img" aria-labelledby="stackfig-t" style="max-width:680px;font-family:inherit;"><title id="stackfig-t">A layered stack from the Shakti processor up to a verifiable voting system, with the project that works on each layer</title><a href="#explainable-cryptography-and-verifiable-voting"><rect x="20" y="16" width="420" height="44" rx="6" fill="#ffffff" stroke="#7c5cc4" stroke-dasharray="5 4"/><text x="230" y="43" text-anchor="middle" font-size="14" font-weight="600" fill="#3d2a6b">Verifiable voting system (the goal)</text></a><a href="#explainable-cryptography-and-verifiable-voting"><rect x="20" y="68" width="420" height="44" rx="6" fill="#efeafb" stroke="#7c5cc4"/><text x="230" y="95" text-anchor="middle" font-size="14" font-weight="600" fill="#3d2a6b">Cryptography with machine-checked proofs</text></a><a href="#cryptography-in-oxcaml"><rect x="20" y="120" width="420" height="44" rx="6" fill="#fdecec" stroke="#d05a5a"/><text x="230" y="147" text-anchor="middle" font-size="14" font-weight="600" fill="#6b1f1f">Cryptographic code in OxCaml</text></a><a href="#runtimes-and-memory-management"><rect x="20" y="172" width="420" height="44" rx="6" fill="#fff7d6" stroke="#d4a017"/><text x="230" y="199" text-anchor="middle" font-size="14" font-weight="600" fill="#5a4300">OCaml and OxCaml runtime, MirageOS</text></a><a href="#fides-compartments-for-ocaml-and-c"><rect x="20" y="224" width="420" height="44" rx="6" fill="#fdecec" stroke="#d05a5a"/><text x="125" y="251" text-anchor="middle" font-size="14" font-weight="600" fill="#6b1f1f">OCaml</text><line x1="230" y1="230" x2="230" y2="262" stroke="#d05a5a" stroke-width="3"/><text x="335" y="251" text-anchor="middle" font-size="14" font-weight="600" fill="#6b1f1f">C</text></a><a href="#security"><rect x="20" y="276" width="420" height="44" rx="6" fill="#f3f4f6" stroke="#999"/><text x="230" y="303" text-anchor="middle" font-size="14" font-weight="600" fill="#333">Shakti RISC-V processor</text></a><g font-size="12" fill="#444"><text x="456" y="34">Vishakh: Helios, BeleniosRF</text><text x="456" y="50">proofs (Explainable cryptography)</text><text x="456" y="86">Avik: Katz-Lindell in Lean,</text><text x="456" y="102">with Pramaana Labs</text><text x="456" y="146">Anirudh: Cryptography in OxCaml</text><text x="456" y="198">Runtime projects above</text><text x="456" y="242">FIDES: hardware compartments</text><text x="456" y="258">keep C bugs away from OCaml</text><text x="456" y="294">Bluespec designs verified</text><text x="456" y="310">in Lean (planned)</text></g></svg><figcaption style="font-size:0.9em;color:#666;margin-top:0.4em;">From the processor to a voting application. Each layer links to the project working on it; the top layer is the long-term goal.</figcaption></figure>

### FIDES: compartments for OCaml and C

OCaml programs often call C libraries, where a single memory error can compromise the whole program. [FIDES](https://kcsrk.info/papers/fides_asiaccs_2026.pdf) puts each component in a hardware compartment on the [Shakti](https://shakti.org.in/) RISC-V processor, so a bug in C code cannot reach OCaml's data. [Sai Venkata Krishnan](https://saivk.github.io/) (PhD student), [Prakhand Patel](https://www.linkedin.com/in/prakhand) (MTech student) and [Dhruv](https://github.com/ButteryPaws) (Fellow) are extending it: protecting global and static data, which FIDES does not yet model, building a sanitizer for the OCaml-C interface, and formalising the security guarantees so they can be proved.

{% include project-meta.html id="fides" %}

### Cryptography in OxCaml

Where most OCaml cryptography wraps C code, [Anirudh Sudhir](https://anirudhsudhir.com/) (Intern) is implementing primitives directly in OxCaml, and comparing their speed and generated code with C implementations such as [Cryptokit](https://github.com/xavierleroy/cryptokit) and [mirage-crypto](https://github.com/mirage/mirage-crypto) on ARM and x86, so that native implementations can later be verified with tools like Hax.

{% include project-meta.html id="crypto-oxcaml" %}

Information flow control in OxCaml, tracking sensitive data through programs with types, is paused for now.

{% include project-meta.html id="oxcaml-ifc" full=true %}

Verifying hardware designs written in Bluespec, in Lean, is planned but not yet started.

{% include project-meta.html id="bluespec-lean" full=true %}

## Social good

As technologists, we want to help solve problems in the real world that are underserved by mainstream institutions, especially in the areas of climate and governance. We take our skills and toolset, collaborate with domain experts, understand their problems and provide technical solutions where feasible.

These projects apply the same techniques to software that planners and communities rely on, starting with climate and environmental data.

<figure style="margin:1.5em 0;" markdown="0"><svg viewBox="0 0 680 240" width="100%" role="img" aria-labelledby="climfig-t" style="max-width:680px;font-family:inherit;"><title id="climfig-t">From satellite imagery through TESSERA embeddings and CoRE Stack pipelines to planners, with our checks on the pipelines</title><defs><marker id="clarr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#555"/></marker></defs><rect x="10" y="40" width="110" height="60" rx="6" fill="#f3f4f6" stroke="#999"/><text x="65" y="66" text-anchor="middle" font-size="13" font-weight="600" fill="#333">Satellite</text><text x="65" y="83" text-anchor="middle" font-size="13" font-weight="600" fill="#333">imagery</text><line x1="120" y1="70" x2="150" y2="70" stroke="#555" marker-end="url(#clarr)"/><a href="#geospatial-embeddings"><rect x="152" y="40" width="120" height="60" rx="6" fill="#e6f7ef" stroke="#3a9a52"/><text x="212" y="66" text-anchor="middle" font-size="13" font-weight="600" fill="#1d4d2a">TESSERA</text><text x="212" y="83" text-anchor="middle" font-size="13" font-weight="600" fill="#1d4d2a">embeddings</text></a><line x1="272" y1="70" x2="302" y2="70" stroke="#555" stroke-dasharray="4 3" marker-end="url(#clarr)"/><text x="287" y="24" text-anchor="middle" font-size="10" fill="#666">evaluating</text><a href="#core-stack"><rect x="304" y="30" width="170" height="80" rx="6" fill="#e6f7ef" stroke="#3a9a52" stroke-width="2"/><text x="389" y="60" text-anchor="middle" font-size="14" font-weight="600" fill="#1d4d2a">CoRE Stack</text><text x="389" y="78" text-anchor="middle" font-size="12" fill="#1d4d2a">Python data pipelines:</text><text x="389" y="94" text-anchor="middle" font-size="12" fill="#1d4d2a">water, land, crops</text></a><line x1="474" y1="70" x2="504" y2="70" stroke="#555" marker-end="url(#clarr)"/><rect x="506" y="40" width="164" height="60" rx="6" fill="#f3f4f6" stroke="#999"/><text x="588" y="66" text-anchor="middle" font-size="13" font-weight="600" fill="#333">Maps and reports for</text><text x="588" y="83" text-anchor="middle" font-size="13" font-weight="600" fill="#333">planners, communities</text><path d="M304 150 H474" stroke="#2a7ae2" stroke-width="2" fill="none"/><path d="M389 150 V112" stroke="#2a7ae2" stroke-width="2" fill="none" marker-end="url(#clarr)"/><rect x="200" y="150" width="380" height="76" rx="6" fill="#eef5fe" stroke="#2a7ae2"/><text x="390" y="172" text-anchor="middle" font-size="13" font-weight="600" fill="#1f3b63">Our guard rails, contributed upstream</text><text x="390" y="192" text-anchor="middle" font-size="12" fill="#1f3b63">types and runtime type checks · property-based tests</text><text x="390" y="210" text-anchor="middle" font-size="12" fill="#1f3b63">data sanity checks · restructured tests · Lean checks of formulas</text></svg><figcaption style="font-size:0.9em;color:#666;margin-top:0.4em;">The climate data pipeline, and where our work fits in.</figcaption></figure>

### CoRE Stack

[CoRE Stack](https://core-stack.org/), built by [Prof. Aaditeshwar Seth](https://www.cse.iitd.ac.in/~aseth/)'s team at IIT Delhi, provides environmental data and tools for local planning: water, land use, crops and biodiversity. Much of it is Python data pipelines, and we work on making them more reliable, contributing upstream. Alina is adding types, runtime type checks and property-based tests, starting with the hydrology pipeline. [Kaustubh M](https://kaustubh.page) (Fellow) is building a data sanity framework that checks pipeline outputs against declared rules. Koushik has restructured the test suite in 18 merged pull requests, reported more than 20 potential security issues in the backend to the CoRE Stack team, and is checking a pipeline's formulas against a model in Lean.

{% include project-meta.html id="corestack-reliability" %}

[S Naveen](https://github.com/Sajjan-Naveen-87) (Exchange student) is adding a biodiversity layer from [GBIF](https://www.gbif.org/) data, and built a Docker setup that runs personal test copies of CoRE Stack side by side.

{% include project-meta.html id="corestack-features" %}

### Geospatial embeddings

[TESSERA](https://geotessera.org/) is a foundation model that turns satellite imagery into embeddings, compact summaries of each patch of land. [Smayan Agarwal](https://github.com/SmayanAgarwal) (Fellow) is measuring how well these embeddings support practical tasks, starting with detecting solar panels, against alternatives such as AlphaEarth and models trained from scratch, and comparing them with CoRE Stack's own land-use classification.

{% include project-meta.html id="tessera" %}

## Education and training

We are strongly involved in training people of all levels of maturity, from young students to experienced industry professionals, in our core areas of functional programming, systems, formal verification and programming language theory. We produce teaching material in the form of notebooks, lecture videos and expository articles, and also conduct workshops and schools, live and in person, all around the country.

{% include project-meta.html id="ocaml-book" full=true %}

{% include project-meta.html id="courses-and-schools" full=true %}

Two teaching projects are paused for now, with their material open for reuse: the OCaml workshops, and Lean for elementary mathematics.

{% include project-meta.html id="workshops" full=true %}

{% include project-meta.html id="learn2lean" full=true %}

## Community and mentorship

As mentioned in our [charter](/charter/), we are interested in growing the community of technologists and open source contributors in our areas of interest.

{% include project-meta.html id="fellowship" full=true %}

{% include project-meta.html id="volunteer-programme" full=true %}

{% include project-meta.html id="events-outreach" full=true %}

### Internships

Six students interned with us in summer 2026: Anubhav Paul formalised school arithmetic in Lean, S Naveen added a biodiversity layer to CoRE Stack, Harisankar Binod built a tombstone-free replicated growable array, V Krishnan implemented cryptographic primitives in OxCaml, Zeeshan model-checked lock-free data structures with DSCheck, and Chaitanya Agarwal gave a two-part introduction to separation logic. [What the Interns Built This Summer](/blog/what-the-interns-built/) describes their work. Anirudh Sudhir and Somnath Pai are interning with us now, on cryptography in OxCaml and F\* to eBPF, and undergraduates at IIT Madras also do research projects with us, such as Madan's agent harness and Nandha's verified compilers above.

## Getting involved

When a project finds a bug or needs a feature in a tool it depends on, we contribute the fix to that tool's own repository.

- **OCaml.** KC's runtime fixes, and fixes from Durwasa ([#15274](https://github.com/ocaml/ocaml/pull/15274)), Dhruv ([#15270](https://github.com/ocaml/ocaml/pull/15270)), Anirudh ([#15394](https://github.com/ocaml/ocaml/pull/15394)) and [Koushik Sri](https://github.com/srikoushik) (External collaborator, [#15440](https://github.com/ocaml/ocaml/pull/15440)), have been merged into the compiler and runtime, and Navaneeth's [automatic compaction](https://github.com/ocaml/ocaml/pull/15228) work came out of the benchmarking project.
- **The Linux kernel.** Pragyansh's [patch](https://lore.kernel.org/bpf/20261208070905.128385-1-r41k0u@ubuntu.com/T/) for the BPF bug found by the eBPF project.
- **CoRE Stack.** Tests, types, sanity checks and fixes, described under [Social good](#social-good).
- **Our own libraries and tools,** such as the collectors, [Sal](https://github.com/fplaunchpad/sal), [reagents_core](https://github.com/fplaunchpad/reagents_core) and the [ocaml-bench](https://github.com/ocaml-bench) suites, are open for contributions.

The [Code section of the projects page](/projects-preview/#output-code) lists every repository across projects in one place.

To contribute, fill in the [contributor interest form](https://fplaunchpad.org/work-with-us/), join our [Zulip](https://fplaunchpad.zulipchat.com/join/xc4hb7eprn2xidfgpkamor5q/), and look through the [volunteers page](https://github.com/fplaunchpad/public_docs/blob/main/volunteers.md) or the [Active projects](/projects-preview/) page for each project's repositories, reading list and starter issues, and write to [contact@fplaunchpad.org](mailto:contact@fplaunchpad.org) with any questions.
