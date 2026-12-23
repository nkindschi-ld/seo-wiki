# Research scout seed sources

Lanes start here, then search the open web. This is not a whitelist: a
source not listed here can still get into the digest by passing the gate.

- **Curated** belongs to you. The agent never edits or removes these
  entries. Move a Discovered entry here to make it permanent.
- **Discovered** is maintained by the agent. A source is added after one
  gate pass with rigor ≥ 4, or gate passes on two separate run dates.
- **Caution** sources failed the gate (g1–g3) on two separate run dates,
  or were flagged by you. Lanes treat them skeptically.

Entry format: `- key: <key> | name: <name> | …` (one line per entry; the
scripts in `scripts/` parse these lines).

## Curated

### Academic
- key: arxiv-cs-ir | name: arXiv cs.IR (Information Retrieval) | url: https://arxiv.org/list/cs.IR/recent | note: core venue for retrieval, RAG, generative search papers
- key: arxiv-cs-cl | name: arXiv cs.CL (Computation and Language) | url: https://arxiv.org/list/cs.CL/recent | note: LLM citation, attribution, manipulation papers
- key: acl-anthology | name: ACL Anthology | url: https://aclanthology.org/ | note: ACL/EMNLP/NAACL proceedings
- key: sigir | name: ACM SIGIR | url: https://sigir.org/ | note: premier IR conference
- key: the-web-conference | name: The Web Conference (WWW) | url: https://www2026.thewebconf.org/ | note: web search and generative-engine papers
- key: semantic-scholar | name: Semantic Scholar | url: https://www.semanticscholar.org/ | note: cross-venue paper search

### Industry research
- key: semrush | name: Semrush | url: https://www.semrush.com/blog/ | note: most-cited publisher in the wiki (24 sources); large AI-search data studies
- key: ahrefs | name: Ahrefs | url: https://ahrefs.com/blog/ | note: 13 wiki sources; large-sample citation and AIO studies
- key: google | name: Google Search Central | url: https://developers.google.com/search/blog | note: official guidance and announcements; primary source for Google behavior
- key: dejan | name: DEJAN AI (Dan Petrovic) | url: https://dejan.ai/blog/ | note: 10 wiki sources; grounding and model-internals experiments
- key: otterly | name: Otterly.AI | url: https://otterly.ai/blog/ | note: AI-search monitoring studies
- key: tryprofound | name: Profound | url: https://www.tryprofound.com/blog | note: 680M-citation cross-platform analyses
- key: peec | name: Peec AI | url: https://peec.ai/blog | note: ChatGPT query fan-out studies
- key: lumar | name: Lumar | url: https://www.lumar.io/blog/ | note: candidate page selection and semantic relevance
- key: amplifying | name: Amplifying | url: https://amplifying.ai/research | note: coding-agent tool-selection studies (Claude Code, Codex)
- key: similarweb | name: Similarweb | url: https://www.similarweb.com/corp/ | note: AI-referral traffic data
- key: sparktoro | name: SparkToro (Rand Fishkin) | url: https://sparktoro.com/blog/ | note: clickstream research on AI vs. search traffic
- key: brightedge | name: BrightEdge | url: https://www.brightedge.com/resources | note: AI Overviews prevalence research
- key: seer-interactive | name: Seer Interactive | url: https://www.seerinteractive.com/insights | note: AIO CTR-impact studies
- key: airops | name: AirOps | url: https://www.airops.com/report | note: fan-out effect reports
- key: detailed | name: Detailed (Glen Allsopp) | url: https://detailed.com/ | note: AI answer-volatility study
- key: nozzle | name: Nozzle | url: https://nozzle.io/research | note: SERP research
- key: mintlify | name: Mintlify | url: https://www.mintlify.com/blog | note: llms.txt and agent docs-retrieval benchmarks
- key: vercel | name: Vercel | url: https://vercel.com/blog | note: AI crawler traffic data
- key: rankability | name: Rankability | url: https://www.rankability.com/blog | note: SEO and AI-search research
- key: nngroup | name: Nielsen Norman Group | url: https://www.nngroup.com/articles/ | note: user research on AI search behavior
- key: github | name: GitHub Blog | url: https://github.blog/ | note: agents.md and coding-agent guidance

### Practitioner
- key: growth-memo | name: Growth Memo (Kevin Indig) | url: https://www.growth-memo.com/ | note: data-driven AI-search analyses; 4 wiki sources
- key: zyppy | name: Zyppy Signal (Cyrus Shepard) | url: https://signal.zyppy.com/ | note: fan-out and AI visibility studies
- key: ipullrank | name: iPullRank (Mike King) | url: https://ipullrank.com/ | note: AI Mode / personal-intelligence experiments
- key: metehan-yesilyurt | name: Metehan Yesilyurt | url: https://metehan.ai/ | note: ChatGPT/Perplexity retrieval reverse-engineering
- key: lily-ray | name: Lily Ray | url: https://lilyraynyc.substack.com/ | note: E-E-A-T and AI-search analyses
- key: aleyda-solis | name: Aleyda Solis | url: https://www.aleydasolis.com/en/ | note: AI-search optimization research and checklists
- key: chris-long | name: Chris Long | url: https://www.linkedin.com/in/chris-long-marketing/ | note: frequent original AI-search tests
- key: visively | name: Visively (Pedro Dias) | url: https://visively.com/kb | note: ranking-fundamentals research
- key: derivatex | name: DerivateX (Apoorv Sharma) | url: https://derivatex.agency/ | note: AIO vs. SERP benchmark studies
- key: search-engine-land | name: Search Engine Land | url: https://searchengineland.com/ | note: original experiments and study coverage (prefer the primary study it covers)
- key: search-engine-journal | name: Search Engine Journal | url: https://www.searchenginejournal.com/ | note: original experiments and study coverage (prefer the primary study it covers)
- key: gofishdigital | name: Go Fish Digital | url: https://gofishdigital.com/blog/ | note: AI-search experiments

## Discovered
- key: university-of-toronto | name: University of Toronto (Nick Koudas group) | lane: academic | added: 2026-11-09 | evidence: https://arxiv.org/abs/2610.15033
- key: university-of-delaware | name: University of Delaware (Li, Qiao, Gao) | lane: academic | added: 2026-11-09 | evidence: https://arxiv.org/abs/2610.14334
- key: fudan-university | name: Fudan University (Min Yang security group) | lane: academic | added: 2026-11-09 | evidence: https://arxiv.org/abs/2610.11932
- key: politecnico-di-milano | name: Politecnico di Milano (Francesco Pierri group) | lane: academic | added: 2026-11-09 | evidence: https://arxiv.org/abs/2609.24407
- key: northwestern-university | name: Northwestern University (Emőke-Ágnes Horvát group) | lane: academic | added: 2026-11-09 | evidence: https://arxiv.org/abs/2610.39339
- key: nara-institute-of-science-and-technology | name: Nara Institute of Science and Technology (Kula, Matsumoto SE group) | lane: academic | added: 2026-11-09 | evidence: https://arxiv.org/abs/2611.04367
- key: north-carolina-state-university | name: North Carolina State University (Wesley Assunção group) | lane: academic | added: 2026-11-09 | evidence: https://arxiv.org/abs/2611.09802
- key: university-of-windsor | name: University of Windsor (Asaduzzaman, Ngom) | lane: academic | added: 2026-11-09 | evidence: https://arxiv.org/abs/2611.02383
- key: xi-an-jiaotong-university | name: Xi'an Jiaotong University / NUS (Xiaokui Xiao) | lane: academic | added: 2026-11-09 | evidence: https://arxiv.org/abs/2610.15382
- key: maastricht-university | name: Maastricht University Law & Tech Lab | lane: academic | added: 2026-11-09 | evidence: https://arxiv.org/abs/2609.18729
- key: university-of-texas-at-dallas | name: University of Texas at Dallas (Dokyun Lee et al.) | lane: academic | added: 2026-11-09 | evidence: https://arxiv.org/abs/2609.38946
- key: indian-institute-of-science | name: Indian Institute of Science, Bangalore (Kriplani, Wang) | lane: academic | added: 2026-11-16 | evidence: https://arxiv.org/abs/2611.04005
- key: comsats-university-islamabad | name: COMSATS University Islamabad (Abbas, Zia; with Middlesex University) | lane: academic | added: 2026-11-23 | evidence: https://arxiv.org/abs/2611.17161
- key: university-of-california-los-angeles | name: University of California, Los Angeles (Yuan Tian security group) | lane: academic | added: 2026-11-23 | evidence: https://arxiv.org/abs/2611.26564
- key: chalmers-university-of-technology | name: Chalmers University of Technology / University of Gothenburg (Muoi Tran group) | lane: academic | added: 2026-11-30 | evidence: https://arxiv.org/abs/2611.28911
- key: elementera-ai | name: Elementera AI (Mehri, Mehrbod, Ebadi, Gomrokchi) | lane: academic | added: 2026-11-30 | evidence: https://arxiv.org/abs/2611.36714
- key: graphite | name: Graphite (Ethan Smith) | lane: industry | added: 2026-11-30 | evidence: https://graphite.io/research/aeo-tools
- key: king-abdullah-university-of-science-and-technology | name: KAUST (Marco Canini group, with LUMS) | lane: academic | added: 2026-11-30 | evidence: https://arxiv.org/abs/2611.30546
- key: rptu-kaiserslautern-landau | name: RPTU Kaiserslautern-Landau / DFKI (Sebastian Vollmer group) | lane: academic | added: 2026-11-30 | evidence: https://arxiv.org/abs/2611.30819
- key: searchpilot | name: SearchPilot | lane: industry | added: 2026-11-30 | evidence: https://www.searchpilot.com/ai-visibility-study
- key: university-of-new-brunswick | name: University of New Brunswick (Canadian Institute for Cybersecurity, Ghorbani) | lane: academic | added: 2026-11-30 | evidence: https://arxiv.org/abs/2611.21577
- key: university-of-victoria | name: University of Victoria (Daniela Damian group) | lane: academic | added: 2026-11-30 | evidence: https://arxiv.org/abs/2611.29916
- key: washington-university-in-st-louis | name: Washington University in St. Louis (Olin, Meng Liu) | lane: academic | added: 2026-11-30 | evidence: https://arxiv.org/abs/2611.37645
- key: carnegie-mellon-university | name: Carnegie Mellon University (Beibei Li group, with UC Santa Cruz) | lane: academic | added: 2026-12-07 | evidence: https://arxiv.org/abs/2612.00972
- key: mohamed-bin-zayed-university-of-artificial-intelligence | name: Mohamed bin Zayed University of Artificial Intelligence (Fakhri Karray group) | lane: academic | added: 2026-12-07 | evidence: https://arxiv.org/abs/2611.38549
- key: pontifical-catholic-university-of-sao-paulo | name: Pontifical Catholic University of São Paulo (TIDD, Diogo Cortiz) | lane: academic | added: 2026-12-07 | evidence: https://arxiv.org/abs/2612.03698
- key: prerender | name: Prerender.io (Jens d'Hondt) | lane: academic | added: 2026-12-07 | evidence: https://arxiv.org/abs/2612.02670
- key: siege-media | name: Siege Media | lane: practitioner | added: 2026-12-07 | evidence: https://www.siegemedia.com/research/google-ai-ctr
- key: weizenbaum-institute | name: Weizenbaum Institute / TU Berlin (Hartmann, Asghari, Berendt) | lane: academic | added: 2026-12-07 | evidence: https://arxiv.org/abs/2612.05667
- key: national-university-of-singapore | name: National University of Singapore (Jin Song Dong / Kailong Wang, with Peking University and HUST) | lane: academic | added: 2026-12-14 | evidence: https://arxiv.org/abs/2612.14628
- key: rankfor-ai | name: Rankfor.AI (Dmitrij Żatuchin) | lane: academic | added: 2026-12-14 | evidence: https://arxiv.org/abs/2612.09228
- key: th-koln | name: TH Köln / GESIS (Philipp Schaer IR group) | lane: academic | added: 2026-12-14 | evidence: https://arxiv.org/abs/2612.18464
- key: university-of-illinois-urbana-champaign | name: University of Illinois Urbana-Champaign / Cornell Tech (Mor Naaman group) | lane: academic | added: 2026-12-14 | evidence: https://arxiv.org/abs/2612.08402
- key: usermaven | name: Usermaven | lane: practitioner | added: 2026-12-14 | evidence: https://usermaven.com/research/organic-search-traffic-benchmark
- key: huawei-canada | name: Huawei Canada Centre for Software Excellence (Ahmed E. Hassan, with Queen's University) | lane: academic | added: 2026-12-22 | evidence: https://arxiv.org/abs/2612.26833
- key: macquarie-university | name: Macquarie University (Xiao Cheng group) | lane: academic | added: 2026-12-22 | evidence: https://arxiv.org/abs/2612.12725
- key: omniscient-digital | name: Omniscient Digital | lane: industry | added: 2026-12-22 | evidence: https://beomniscient.com/blog/chatgpt-pdf-citations/
- key: ranqo-labs | name: Ranqo Labs (Pratyush Kumar) | lane: academic | added: 2026-12-22 | evidence: https://arxiv.org/abs/2612.20318
- key: singapore-management-university | name: Singapore Management University (Christoph Treude) | lane: academic | added: 2026-12-22 | evidence: https://arxiv.org/abs/2612.30697
- key: sistrix | name: SISTRIX | lane: industry | added: 2026-12-22 | evidence: https://www.sistrix.com/blog/ai-search-2026/
- key: stanford-university | name: Stanford University (Kundaje lab, with scverse and Helmholtz Munich) | lane: academic | added: 2026-12-22 | evidence: https://arxiv.org/abs/2612.27552
- key: university-of-rome-tor-vergata | name: University of Rome Tor Vergata (Fabio Massimo Zanzotto group) | lane: academic | added: 2026-12-22 | evidence: https://arxiv.org/abs/2612.34833

## Caution
- key: thedigitalbloom | name: The Digital Bloom | added: 2026-08-03 | reason: "reports" are secondary aggregations of other studies, with a provenance red flag (relabeled Profound's 680M figure as its own)
- key: jisem | name: Journal of Information Systems Engineering and Management (JISEM) | added: 2026-08-06 | reason: low-rigor venue; papers observed with zero quantitative results
- key: scrunch-ai | name: Scrunch | added: 2026-12-22 | reason: gate fails on 2026-11-23, 2026-12-22 (g2): panel and prompt counts not disclosed
