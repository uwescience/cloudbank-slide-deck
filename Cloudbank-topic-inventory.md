# CloudBank Topic Inventory

A reusable, domain-agnostic library of talking points, pain-point quotes, success stories, and design suggestions for building custom CloudBank talks.

## How to use this file

- **Topics** are numbered building blocks (T01, T02, …). Each is self-contained and includes a time budget, a suggested slide count, an audience-priority tag, the core talking points, tunable examples for different fields, and design notes.
- **Success stories** live in their own library at the end (S01, S02, …), tagged by domain, methods, cloud provider, and which curriculum topics they align with. When you build a deck, pick one or two stories that match your audience.
- **Playbooks** at the top give ready-to-use topic sequences for common talk lengths (5 min lightning, 15 min conference, 30 min tutorial, etc.).
- To build a new deck, pick a playbook, list the topic IDs in order, then choose stories and tune the examples. Hand the resulting list to Claude Code with your existing slide template and it can generate the deck.
- **Priority tags** are: `essential` (nearly always include), `important` (usually include unless very short on time), `optional` (context-dependent), `advanced` (for technically ready audiences).

---

## Deck assembly playbooks

### 5-min lightning talk (panel remarks, hackweek intro, meeting kickoff)
Sequence: T01 → T04 → T06 → one story → T15
Total: ~5 topics, ~5 slides. Skip the pathway details and application flow — end on a URL and a "come talk to me" line.

### 10-min brief (workshop opener, seminar intro)
Sequence: T01 → T02 → T04 → T06 → T07 → one story → T13 → T15
Total: ~8 topics, ~8 slides.

### 15-min conference or plenary talk
Sequence: T01 → T02 → T03 → T04 → T05 → T06 → T07 → T08 → T09 → one story → T13 → T15
Total: ~12 topics, ~12 slides. This is the SICSS-UW deck shape.

### 20-min workshop intro
Sequence: 15-min sequence + T10 → T11 (or T12) → deeper story or a second story
Total: ~14 topics, ~14 slides.

### 30-min tutorial or teaching session
Sequence: 20-min sequence + T10 + T11 + T12 + T14 + a demo or hands-on moment
Total: ~16 topics. Consider a live walk-through of the application flow or a cost-calculator demo.

### 2-3 min panel remark or introduction
Sequence: T04 (elevator) → one story sentence → T15 (URL only)
Total: 1-2 slides at most, or no slides.

### When Hyak / Tillicum / other HPC is in the same session
Insert T16 (cloud-vs-HPC positioning) after T04. It builds credibility by acknowledging when cloud isn't the answer. Non-negotiable if you're speaking alongside HPC teams.

---

## Topics

### T01 — Why cloud (audience-tuned motivation)
**Time** 60–90s • **Slides** 1 • **Priority** essential • **Audiences** all

The hook: cloud has become the default substrate for computationally intensive science because it enables things a laptop or shared lab server can't. Frame around the five patterns that generalize across fields.

**Talking points (the five patterns):**
- Working with large datasets by moving compute to the data instead of downloading it
- Running many parallel replications, sweeps, or experiments
- Building shared, reproducible environments across collaborators
- Hosting participant-facing or downstream-facing infrastructure (dashboards, APIs, model endpoints)
- Fine-tuning or deploying models — especially LLMs — on GPU infrastructure that would be impractical to buy

**Tunable examples by audience:**
- Computational social science: text corpora, digital trace data, agent-based model sweeps, LLM-based content analysis
- Earth / environmental science: satellite imagery archives, geospatial pipelines, remote-sensing model training, cloud-native analysis-ready data (Zarr, COG)
- Bioinformatics / health: sequence data, model training on medical images, containerized reproducible pipelines
- Physics / HEP: simulation ensembles, generative-model training, event-selection at scale
- Data journalism / civic tech: web scraping at scale, dashboards, participant-facing tools
- Digital humanities: corpus-scale text mining, OCR pipelines, hosted archives

**Design:** Two-column or 5-icon layout. Keep it visual, not text-dense — this is a hook, not a definition.

**Related:** Sets up T02 (pain points) and T04 (what CloudBank is).

---

### T02 — Pain-point quotes from researchers
**Time** 45–60s • **Slides** 1 • **Priority** essential • **Audiences** all

The friction that's kept cloud adoption slower than the potential would predict. Delivered as quotes rather than analysis so the audience recognizes themselves in the room.

**Core quotes (pick 3–4):**
- "Setting up your first experiment in the cloud is too time-consuming, and different for each cloud platform."
- "I just don't have enough time to learn all this. Can you give me a jump start?"
- "We need billing help. It's opaque as to what is going on and I don't have the time to wade through this."
- "We don't know what we don't know. What is Flask? Should we containerize?" *(skip for technically-ready audiences — reads condescending)*
- "My training run works on my laptop but takes 40 hours. How do I move it to something faster without rewriting everything?" *(good substitute for AI-fluent audiences)*
- "I got a $12K bill last month and I still don't understand why." *(good for cost-anxious audiences)*

**Design:** Quote panel layout — 3–4 quotes with soft attribution ("researcher, R1 university" or similar). Do not use fake names.

**Related:** Pays off in T04 (CloudBank), T08 (operational features), T13 (support).

---

### T03 — Cloud vs local (when cloud actually wins)
**Time** 45–60s • **Slides** 1 • **Priority** optional • **Audiences** technically curious, budget-conscious

Explicit framing of when cloud is the right tool and when it isn't. Increases credibility by acknowledging tradeoffs before pitching.

**Talking points:**
- Cloud wins for: bursty compute you don't need year-round, GPU access without capital cost, sharing environments across institutions, hosting persistent services
- Local wins for: steady predictable workloads on modest hardware, air-gapped or highly restricted data with no cloud accreditation
- The most common mistake: leaving instances running when idle — this is what spend monitoring is for

**Design:** Two-column comparison, or a matrix (workload type × recommendation).

**Related:** T16 (cloud-vs-HPC) is a deeper version for HPC-adjacent audiences.

---

### T04 — What CloudBank is (elevator pitch)
**Time** 60–90s • **Slides** 1 • **Priority** essential • **Audiences** all

The elevator pitch. Six-year history, current phase 2 news, what it actually provides.

**Talking points:**
- Since 2019 as an NSF-funded cloud access entity, jointly led by UC San Diego (SDSC), UC Berkeley, and the University of Washington's eScience Institute
- Managed access to AWS, Google Cloud, IBM Cloud, Microsoft Azure, and NVIDIA DGX Cloud, plus onboarding, training, billing support, a shared portal
- 2025: $20M NSF award for CloudBank 2.0 — five-year horizon, ~500 projects/year, expanded eligibility beyond CISE-funded to any U.S. researcher or educator at academic, non-profit research, or educational institutions
- Now also the interface for private-sector cloud contributions to the NAIRR Pilot

**Tunable emphasis:**
- UW audiences: lean on the co-lead framing — "this isn't being pitched to you from outside; UW is one of the three institutions that built it"
- Non-CISE audiences (bio, humanities, education): emphasize the eligibility expansion
- AI audiences: foreground the NAIRR interface role
- Industry-adjacent: note the direct enterprise pathway also exists

**Design:** Text-light. Maybe a partner logo strip if brand-appropriate.

**Related:** Sets up T05 (pathways).

---

### T05 — Two pathways in: NAIRR and ACCESS
**Time** 90–120s • **Slides** 1 • **Priority** essential for AI/general audiences, important for narrowly-scoped audiences • **Audiences** all

The key orientation. There are two doors to CloudBank, and which one is right depends on whether the work is AI-focused.

**Talking points:**
- Doing AI research or research that uses AI? → NAIRR Pilot (nairrpilot.org). Free cloud credits on AWS, Azure, Google Cloud, plus pre-trained models, AI-ready datasets, sandboxes, and classroom resources. 12-month projects. Results must be open and publishable.
- Doing other computational research? → ACCESS (allocations.access-ci.org). ACCESS Credits, exchangeable for HPC time or CloudBank cloud dollars. Good if your work is broader than AI or you also need HPC.
- Either way, CloudBank is where cloud accounts actually live — same portal, same onboarding, same support team.

**Ordering guidance:**
- Lead with NAIRR for AI-heavy audiences (AI in Practice, SICSS-UW, ML workshops)
- Lead with ACCESS for general or non-AI audiences (broader science, humanities, education)
- Give roughly equal weight for mixed audiences

**Design:** Two-column layout with both paths converging on a single CloudBank portal graphic at the bottom.

**Related:** T04 (setup), T06 (tiers), T07 (application flow).

---

### T06 — Allocation tiers and how much money is on the table
**Time** 60–90s • **Slides** 1 • **Priority** essential • **Audiences** all

The concrete "how much" question, answered.

**ACCESS tiers table:**

| Tier | Dollar Range | Average Award | Best For |
|---|---|---|---|
| Explore | Up to $10,000 | $5,000 | Coursework, benchmarks, pilots, first-time users |
| Discover | $10,001–$37,500 | $18,750 | Modest research projects, gateway development |
| Accelerate | $37,501–$75,000 | $56,250 | Larger research programs, with a 3-page justification |
| Maximize | By semi-annual review | Varies | Large-scale, longer-horizon projects |

**Talking points:**
- ACCESS Credits are issued in two halves — the second half arrives after you submit a progress report
- Postdoctoral researchers are eligible to be PIs; graduate students may lead certain project types under their advisor's guidance
- NAIRR allocations work differently: direct resource awards rather than exchangeable credits, and can be much larger for AI-specific work — including grand-challenge partnerships with Azure at up to $3.5M

**Tunable emphasis:**
- Grad-student-heavy audiences: emphasize Explore and Discover as realistic starting points
- Faculty / research staff audiences: emphasize Accelerate and the NAIRR grand-challenge track
- Data journalists / non-academics: emphasize the eligibility slot for educators / non-profit research institutions

**Design:** Table plus 2–3 clarifying bullets. Don't clutter with more.

**Related:** Requires T05 to make sense.

---

### T07 — How to apply (the flow)
**Time** 60–90s • **Slides** 1 • **Priority** essential • **Audiences** all

The end-to-end mechanics, shown as a two-lane flow.

**NAIRR lane:**
1. Estimate cloud costs using vendor calculators
2. Submit a proposal at nairrpilot.org
3. Receive resource allocation
4. Complete CloudBank onboarding

**ACCESS lane:**
1. Estimate cloud costs using vendor calculators
2. Request an ACCESS allocation at allocations.access-ci.org
3. Exchange ACCESS Credits for CloudBank dollars
4. Complete CloudBank onboarding

**Convergence:** CloudBank assigns cloud accounts, monitors spend, issues alerts. You log in through vendor portals with federated credentials.

**Turnaround:** roughly two weeks for Explore/Discover/Accelerate ACCESS requests.

**Design:** Two-lane flowchart merging at "CloudBank onboarding." Inspiration: cloudbank.org/training/access-cloudbank-research.

**Related:** T06 (tiers) precedes; T08 (cost estimation) drills into step 1.

---

### T08 — Estimating cloud costs and preparing your request
**Time** 90–120s • **Slides** 1 • **Priority** important • **Audiences** all, especially budget-anxious ones

Practical walk-through of the "estimate cloud costs" step. Message: first-pass estimate, not a PhD in cloud pricing, and CloudBank helps you refine.

**Vendor calculators:**
- AWS: calculator.aws
- Google Cloud: cloud.google.com/products/calculator
- Microsoft Azure: azure.microsoft.com/en-us/pricing/calculator
- IBM Cloud: cloud.ibm.com/estimator

**What to include (five common miss lines):**
- Compute — instance type × hours per month; GPU hours dominate for AI workloads; spot/preemptible pricing is much cheaper for interruptible training
- Storage — GB-months of object storage plus block storage attached to instances
- Data egress — data leaving the cloud, often the surprise line item; keeping analysis in the cloud avoids most of this
- Managed AI services — Bedrock, Vertex AI, Azure OpenAI/AI Foundry priced per token or per request
- Managed databases and other services if applicable

**Reassurance line to say out loud:** the CloudBank team will review your estimate and help you refine it. Email a draft to help@cloudbank.org.

**Design:** Vendor calculator screenshot (with date) as a visual anchor. Do not commit specific dollar figures to slide text — cloud pricing shifts.

**Related:** T07 (application flow) precedes.

---

### T09 — Why researchers like it (operational features)
**Time** 45–60s • **Slides** 1 • **Priority** important • **Audiences** all

The operational-quality-of-life pitch. Small features that matter more than they sound.

**Talking points:**
- No indirect costs on cloud resources — a UC San Diego and UW policy that meaningfully changes the math on modest grants
- Automated spend monitoring and balance alerts, built into the portal
- Federated single sign-on with campus credentials
- Regulated data (HIPAA, PII, export-controlled) support with caveats — generally can't live on the CloudBank portal itself but may be usable in your own cloud provider account if NSF award and institutional policies permit. Ask before you provision. Compliance is the PI's responsibility.

**Tunable emphasis:**
- Audiences with sensitive data: expand on regulated data — but confirm current policy with CloudBank first; the language shifts
- Cost-anxious audiences: expand on spend monitoring
- Reproducibility-focused audiences: add a line on image/environment snapshots

**Design:** Icon + label grid, or 4-item vertical list.

**Related:** Complements T02 (pain points) by resolving them.

---

### T10 — Deploying LLMs, agents, and managed AI services
**Time** 90–120s • **Slides** 1 • **Priority** important for AI audiences, skip for others • **Audiences** AI-heavy

The "here's what you actually build on cloud" moment for AI audiences.

**Talking points:**
- Fine-tuning and hosting your own LLMs on GPU instances (spot pricing for training runs, on-demand for serving)
- Managed foundation-model platforms: Amazon Bedrock, Google Vertex AI, Azure AI Foundry — priced per token or per request, no infrastructure to manage
- AI agents built on top of managed platforms — orchestrated tool use, retrieval-augmented generation, multi-step reasoning
- Federated learning across institutions using cloud as coordination substrate
- Not everything is an LLM — vision transformers, sequence models, diffusion models, and classical ML all fit the same infrastructure

**Tunable examples:**
- Text-heavy audiences: fine-tuning on domain corpora, RAG over private documents
- Vision-heavy audiences: transfer learning from ViT/CLIP, satellite imagery segmentation
- Sequence-heavy audiences: time-series transformers, seismic signal processing, biosignal analysis

**Design:** Logo strip of managed platforms plus 2–3 concrete use patterns.

**Related:** Best paired with a matching story from the library (S03, S04 both fit).

---

### T11 — Cost strategies for GPU-heavy workloads
**Time** 60–90s • **Slides** 1 • **Priority** advanced • **Audiences** training-heavy AI, physics, environmental modeling

The "how to not blow your budget" tactical guidance.

**Talking points:**
- Spot / preemptible instances for interruptible workloads — 60–90% cheaper, requires checkpointing
- On-demand for latency-sensitive inference serving
- Regional pricing differences — sometimes moving your data changes the training cost more than the instance choice does
- Data egress traps — keep training data, checkpoints, and analysis in the same region as the compute
- Idle-instance alarms — the #1 cause of budget overrun is forgetting to stop a machine

**Design:** Table or 2×2 matrix (workload type × instance strategy). Optional: a small cost-comparison chart with dated numbers.

**Related:** Extension of T08 (cost estimation) for advanced audiences.

---

### T12 — Storage, containers, and reproducibility patterns
**Time** 60–90s • **Slides** 1 • **Priority** advanced • **Audiences** reproducibility-focused, HPC-adjacent, scaling-focused

The "how cloud makes your science reproducible" angle.

**Talking points:**
- Object storage (S3, GCS, Azure Blob) for versioned datasets and shared inputs
- Containerized environments (Docker, Singularity) so a collaborator gets an identical environment
- Cloud-native analysis-ready data formats (Zarr, COG, Parquet) that unlock parallel access
- Scaling frameworks (SkyPilot, Ray, Dask) that let you write once and run on any cloud
- Version-controlled infrastructure-as-code (Terraform, Pulumi) so the environment itself is reproducible

**Tunable examples:**
- Environmental science: Pangeo, Zarr, Kerchunk
- ML: Docker + SkyPilot + Weights & Biases
- Bioinformatics: Nextflow, Snakemake, containerized pipelines

**Design:** Layer diagram (data / compute / orchestration / observability) or a small workflow illustration.

**Related:** Great pairing with S05 (Pangeo) or S04 (Denolle earthquake).

---

### T13 — Learning and support
**Time** 60–90s • **Slides** 1 • **Priority** essential • **Audiences** all (tune to level)

The support ecosystem. Emphasis shifts significantly by audience technical level.

**Full resource list:**
- CloudBank Classroom — managed JupyterHub for teaching, Python and R capable, no infrastructure burden on instructors
- Cloud 101 Videos — six-part conceptual introduction, 5–10 minutes per part
- Monthly Cloud Clinics — topical sessions with a recorded talk and live Q&A, posted to YouTube
- Monthly Drop-In Office Hours — via Zoom since December 2024, supported by SDSC and UW teams
- Community Forum
- CloudBank Catalog — at-a-glance comparison of tools and services across providers, revisited every 6 months
- Cloud Terminology glossary
- Success Stories library
- Coming soon: AI-assisted search paired with the Learning Resources library

**Tune by audience:**
- Beginner audiences: lead with Cloud 101, Classroom, glossary. Position office hours as the "when you're stuck" backstop.
- Intermediate audiences: lead with Cloud Clinics and Catalog. Downplay Cloud 101.
- Advanced audiences: lead with Catalog, direct help@ channel, and Cloud Clinics for topical deep-dives. Skip Cloud 101 entirely.

**Design:** Grid or 2-column list. Highlight 3–4 items per audience rather than showing all 9.

**Related:** Pays off T02 (pain points) and T14 (bridging the gap).

---

### T14 — Bridging the "we don't know what we don't know" gap
**Time** 45–60s • **Slides** 1 • **Priority** optional • **Audiences** beginner, mixed

A more inspirational slide about how CloudBank's Education, Outreach & Training program closes the knowledge gap that keeps people from starting. Use with caution — advanced audiences read this as patronizing.

**Talking points:**
- Cloud has jargon and choices that can stall a project before it starts
- CloudBank's EOT program — office hours, Cloud Clinics, UW eScience Hackweeks, solution consulting — is designed to close that gap
- "Come in with the research question, leave with the infrastructure literacy"

**When to skip:** any audience that already has containerization / MLOps experience. They know what they don't know.

**Design:** Text-light, one big line. Can be folded into T15 (closing) as a callout to save a slide.

**Related:** Optional bridge between T13 (support) and T15 (closing).

---

### T15 — Thank you / contact / call to action
**Time** 30–45s • **Slides** 1 • **Priority** essential • **Audiences** all

The close. Always include, always short.

**Talking points:**
- Reach out with proposal drafts, billing questions, or "not sure yet what I need" queries — there's no bad time to ask
- CloudBank Help Desk: help@cloudbank.org
- URLs: cloudbank.org · nairrpilot.org · allocations.access-ci.org
- Home institution / affiliation (if presenting locally)

**Optional bonus line for beginner audiences:** the T14 "come in with the research question, leave with the infrastructure literacy" callout can live here.

**Design:** QR codes for cloudbank.org and nairrpilot.org. Contact info large. Slide should read as an invitation, not a signoff.

**Related:** Terminal.

---

### T16 — Cloud vs HPC positioning (when Hyak / Tillicum / other HPC is in the room)
**Time** 45–60s • **Slides** 1 • **Priority** contextual — essential when co-presenting with HPC teams, skip otherwise • **Audiences** HPC-adjacent

The "when to use what" moment that raises the credibility of everything else you say.

**Talking points:**
- Cloud wins for: bursty compute, GPU access without capital cost, managed AI services (Bedrock, Vertex AI), object storage for public datasets, hosting participant-facing infrastructure, reproducible containerized environments
- HPC wins for: tightly-coupled MPI simulations, sustained high-utilization workloads, workloads with hard data-locality or air-gap requirements
- ACCESS routes both — the same portal can allocate HPC time or CloudBank dollars, and researchers can and do use both on the same project

**Tunable framing:**
- UW context: "Hyak is best for X, CloudBank is best for Y, and you can use both"
- Multi-institution context: "your campus HPC is the right first call for tightly-coupled simulation; CloudBank is the right call for AI, sharing, and infrastructure you'd otherwise have to build"

**Design:** Two-column comparison or a small decision tree. Do not present cloud as universally superior — that undermines the whole talk.

**Related:** Inserted after T04 in mixed sessions.

---

### T17 — Numbers so far (traction and legitimacy)
**Time** 30–45s • **Slides** 1 (or a callout on another slide) • **Priority** optional • **Audiences** skeptical, funding-adjacent, decision-maker

The traction pitch. Useful for audiences deciding whether to invest time in the pathway.

**Talking points (verify current numbers before using):**
- CloudBank has supported ~500 research projects per year in phase 2
- The broader NAIRR Pilot has supported 600+ research projects and 6,000+ students across all 50 states
- Five-year program horizon for CloudBank 2.0
- NAIRR is transitioning from pilot to a longer-term operational program

**Design:** Big-number layout — 3–4 statistics with brief context beneath each.

**Related:** Pairs well with T04 or T15 as a credibility booster.

---

### T18 — NAIRR pilot → next phase (what's changing)
**Time** 30–45s • **Slides** 1 (or a callout) • **Priority** optional • **Audiences** AI-focused, policy-adjacent, forward-planning

For audiences who want to know where the whole ecosystem is heading.

**Talking points:**
- NAIRR was set up as a two-year pilot in January 2024
- NSF is transitioning it into a longer-term program; specifics still evolving as of your talk date
- Program details (eligibility, resource mix, application cadence) may shift — check nairrpilot.org close to your talk

**Caveat to say out loud:** "the specifics are still moving — check the site for current status" — sets accurate expectations.

**Design:** Text-light. A timeline visual works if you have specific milestone dates confirmed.

**Related:** Useful pairing with T05 for AI-focused audiences.

---

## Success Stories Library

Each story includes tags so you can quickly filter for a match. Format:
`SXX` — PI, institution • provider • methods • domain • curriculum matches • sources

---

### S01 — SMRF: Cloud-Based Social Media Research Framework
**PI/team:** Hudson Smith, Clemson University
**Cloud provider:** IBM Cloud
**Methods:** managed SQL, object storage, serverless functions (IBM Cloud Functions), IBM Watson NLP
**Domain tags:** political science, NLP, network analysis, social media
**Audience fit:** computational social science, digital humanities, political scientists
**Curriculum matches:** text as data, NLP, digital trace data, social network analysis

**Elevator pitch:** Hudson Smith and colleagues built a reusable framework for collecting and analyzing tweets from Members of the US House of Representatives, using it to study whether polarizing language by politicians teaches other users to do the same. Processes ~2,000 messages/day with plans to scale 10x.

**Teachable moment:** SMRF is a framework, not a one-off study — the infrastructure investment outlasts any single project. Also demonstrates that "cloud" is more than a big VM — this project uses five distinct managed services in coordination.

**Best for:** SICSS, political science audiences, digital humanities.

**Source:** cloudbank.org/training/rroccet21-smrf-cloud-based-social-media-research-framework

---

### S02 — COVID-19 Misinformation and Protest via Social Media
**PI/team:** Michael Alvarez, Caltech
**Cloud provider:** (see source)
**Methods:** long-term streaming data collection, cloud-based preprocessing and archiving pipeline
**Domain tags:** political science, misinformation, social media, streaming data
**Audience fit:** political science, communication studies, computational social science
**Curriculum matches:** digital trace data collection, misinformation, computational social science

**Elevator pitch:** Alvarez's team built a cloud-based system for long-term streaming social-media collection to study COVID-19 misinformation and protest — a scale of data collection that had overwhelmed their local servers.

**Teachable moment:** Names the specific pain point (long-term streaming API collection breaks on LAN servers) that every graduate student has felt. Alvarez is a well-known name for CSS/political-methodology audiences.

**Best for:** SICSS, political scientists, communication researchers.

**Source:** cloudbank.org/training/rroccet21-studying-covid-19-pandemic-misinformation-and-protest-using-social-media-data

---

### S03 — PARTNER: Empathic Conversations in Online Mental Health Support
**PI/team:** Ashish Sharma, UW Allen School
**Cloud provider:** Microsoft Azure
**Methods:** RoBERTa bi-encoder for empathy detection, deep reinforcement learning for post rewriting, multi-GPU hyperparameter grid search
**Domain tags:** NLP, RL, mental health, online communities, AI ethics
**Audience fit:** AI-focused CSS, NLP, ML researchers, mental health / HCI, AI-in-Practice
**Curriculum matches:** RL, NLP, ML bias / AI ethics, studying online communities with AI tools, transformers

**Elevator pitch:** PARTNER, a deep RL agent that rewrites low-empathy peer-support posts into more empathic versions, trained and evaluated on TalkLife data. Used a RoBERTa bi-encoder for empathy detection and RL for the rewriting policy.

**Teachable moment:** Direct quote — the grid search across GPU configurations was "infeasible on a local machine." Cloud-provisioned Azure GPU resources made it tractable. Home team (UW).

**Best for:** SICSS-UW, NLP audiences, AI-focused CSS, AI ethics audiences.

**Source:** cloudbank.org/training/rroccet21-towards-facilitating-empathic-conversations-online-mental-health-support

---

### S04 — Earthquake Detection with Batch Pipelines on Azure
**PI/team:** Marine Denolle, Scott Henderson, Zoe Krauss, Yiyu Ni — UW Earth and Space Sciences + Oceanography
**Cloud provider:** Microsoft Azure (Container Instances, Batch, Files)
**Methods:** PhaseNet CNN, Docker containerization, GitHub Actions CI, parallel batch processing across VM pools
**Domain tags:** earth science, seismology, deep learning, sequence models, cloud batch processing
**Audience fit:** AI in Practice, earth science, hackweeks, reproducibility-focused audiences
**Curriculum matches:** neural networks, sequence models, scaling (SkyPilot-style patterns), reproducibility

**Elevator pitch:** Started as a UW eScience Winter 2022 Incubator project. Team built a cloud-based pipeline for automated earthquake detection using both template matching and PhaseNet (a deep neural network for seismic phase picking). Parallelized one day of data at a time across a VM pool, all containerized and CI-built.

**Teachable moment:** Direct quote — the learning curve to configure Azure resources "proved significant" and "difficult for an individual researcher to navigate." Sets up the CloudBank support pitch beautifully. Home team, home team.

**Best for:** AI in Practice, earth science audiences, hackweeks, reproducibility talks.

**Source:** cloudbank.org/training/building-batch-job-pipelines-cloud-detection-earthquakes

---

### S05 — Pangeo Project (cloud-native environmental science)
**PI/team:** Pangeo community (multi-institution, includes UW/Scott Henderson)
**Cloud provider:** Google Cloud
**Methods:** container orchestration, HTC clusters, Dask, Zarr, cloud-native scientific data formats
**Domain tags:** environmental science, cloud-native scientific computing, geoscience, open source
**Audience fit:** environmental science, geoscience, open-source-focused audiences, reproducibility talks
**Curriculum matches:** scaling, reproducibility, environmental/geospatial

**Elevator pitch:** Open-source community project for cloud-native scientific computing on large environmental datasets. Provides orchestration and analysis infrastructure that spans multiple institutions and cloud providers.

**Teachable moment:** Community-owned rather than lab-owned infrastructure. Demonstrates the "shared reproducible environments" pattern at scale.

**Best for:** environmental science, geoscience, open-source-oriented audiences.

**Source:** cloudbank.org/training/research-use-cases (Pangeo entry)

---

### S06 — Forest Dryness Monitoring with Deep Learning on AWS
**Cloud provider:** AWS
**Methods:** deep learning applied to remote-sensing imagery
**Domain tags:** environmental science, remote sensing, computer vision
**Audience fit:** environmental science, remote sensing, AI in Practice

**Teachable moment:** Applied deep learning to a real environmental problem — good for showing cloud enables applied CV in fields that historically didn't have GPU access.

**Best for:** environmental audiences, applied ML audiences.

**Source:** cloudbank.org/training/research-use-cases (deep learning entry)

---

### S07 — Alzheimer's Detection from Text on GCP
**PI/team:** Oakland University
**Cloud provider:** Google Cloud
**Methods:** BERT, NLP for medical text
**Domain tags:** health, NLP, text mining, medical
**Audience fit:** health data, NLP, digital humanities, medical informatics

**Teachable moment:** NLP + medical application, cross-domain use case.

**Best for:** health informatics, NLP for non-social-media text, text mining audiences.

**Source:** cloudbank.org/training/research-use-cases

---

### S08 — UTOPIA: Oceanic Plankton Image Analysis
**Cloud provider:** (see source)
**Methods:** computer vision, image classification
**Domain tags:** marine biology, computer vision, image classification
**Audience fit:** biology, environmental, applied CV

**Teachable moment:** Applied computer vision for marine biology — accessible domain, clear scientific value.

**Best for:** biology, environmental audiences, applied CV.

**Source:** cloudbank.org/training/research-use-cases

---

### S09 — Wildfire Modeling with TPUs
**Cloud provider:** Google Cloud (TPUs)
**Methods:** computer vision, environmental modeling
**Domain tags:** environmental science, computer vision, TPU workloads
**Audience fit:** environmental science, climate, applied ML at scale

**Teachable moment:** Demonstrates specialty hardware (TPUs) accessible through cloud that would be very hard to obtain locally.

**Best for:** environmental science, scaling-focused audiences.

**Source:** cloudbank.org/training/research-use-cases

---

### S10 — Generative Models for High-Energy Physics
**Cloud provider:** (see source)
**Methods:** generative models (GANs, VAEs)
**Domain tags:** physics, generative models, HEP simulation
**Audience fit:** physics, generative AI, HEP

**Teachable moment:** Generative models applied outside NLP/vision, in a domain (HEP) with high computational demands.

**Best for:** physics audiences, generative-model tutorials.

**Source:** cloudbank.org/training/research-use-cases

---

### S11 — ML + Monte Carlo Models of Muscle Dynamics
**Domain tags:** bioengineering, ML + simulation coupling
**Audience fit:** bioengineering, biomechanics, applied ML

**Teachable moment:** Hybrid ML + Monte Carlo simulation — common pattern in scientific ML that shows cloud's flexibility.

**Best for:** bioengineering, applied ML audiences.

**Source:** cloudbank.org/training/research-use-cases

---

### S12 — Emory EKGs with Azure AKS
**Cloud provider:** Microsoft Azure Kubernetes Service
**Methods:** ML for healthcare, Kubernetes for scaling
**Domain tags:** health, ML, Kubernetes, scaling
**Audience fit:** health informatics, scaling-focused audiences, MLOps-adjacent

**Teachable moment:** ML for healthcare at production scale using Kubernetes — good for scaling/reproducibility talks.

**Best for:** health informatics, scaling audiences.

**Source:** cloudbank.org/training/research-use-cases

---

### S13 — BALTO: Baltimore Public Transit Monitoring
**Domain tags:** urban computing, smart cities, civic tech
**Audience fit:** urban studies, civic tech, applied data science

**Teachable moment:** NSF Smart & Connected Communities urban-computing project. Interesting for civic/urban audiences but less clearly AI-focused.

**Best for:** urban studies, smart cities, civic tech.

**Source:** cloudbank.org/training/research-use-cases

---

### Adding new stories
The CloudBank Success Stories page adds new projects periodically. When picking a story:
1. Check cloudbank.org/training/research-use-cases for anything newer than this inventory's date
2. Verify the PI is comfortable being featured (they usually are — the page is public — but a courtesy heads-up is appreciated for high-profile talks)
3. Add the story here with the same tag format so it's available for future decks

---

## Quotes and analogies library

Direct quotes that have proven useful in talks. Cite when using in slides.

**On the local-vs-cloud pain point:**
- "Infeasible on a local machine." — Sharma et al., re: multi-GPU hyperparameter grid search (S03)
- "The learning curve to configure a set of Azure resources… proved significant… difficult for an individual researcher to navigate." — Denolle et al. (S04) — perfect setup for CloudBank support pitch

**Composite pain-point quotes** (from repeated researcher conversations, use as generalized attribution):
- "Setting up your first experiment in the cloud is too time-consuming, and different for each cloud platform."
- "I just don't have enough time to learn all this. Can you give me a jump start?"
- "We need billing help. It's opaque as to what is going on and I don't have the time to wade through this."
- "We don't know what we don't know. What is Flask? Should we containerize?" (use only with beginner audiences)
- "My training run works on my laptop but takes 40 hours. How do I move it to something faster without rewriting everything?" (for AI-fluent audiences)

---

## URLs, contacts, and canonical references

**Primary URLs:**
- cloudbank.org — main site
- nairrpilot.org — NAIRR Pilot
- allocations.access-ci.org — ACCESS allocations
- help@cloudbank.org — direct support

**Documentation deep-links:**
- cloudbank.org/training/access-cloudbank-research — application flow diagram (inspiration for T07)
- cloudbank.org/training/research-use-cases — full success stories library
- cloudbank.org/training — all training resources

**Vendor cost calculators (for T08):**
- calculator.aws (AWS)
- cloud.google.com/products/calculator (Google Cloud)
- azure.microsoft.com/en-us/pricing/calculator (Microsoft Azure)
- cloud.ibm.com/estimator (IBM Cloud)

**NSF references:**
- NSF Award 1925001 (original CloudBank)
- NSF Award 2505560 (CloudBank 2.0)

---

## Maintenance notes

- **Numbers age.** T17 (numbers so far) and T06 (allocation tier amounts) should be verified against current sources before every talk. NAIRR statistics change frequently.
- **Pricing shifts.** Never commit vendor pricing to slide text. Screenshots with dates are acceptable if you must show numbers.
- **Regulated data policy** in T09 changes — confirm current CloudBank policy before presenting to audiences with HIPAA / PII / export-controlled data.
- **NAIRR is in transition** from pilot to permanent. Watch for policy or eligibility changes before each talk.
- **This inventory itself** should be treated as a living document — add new stories, retire out-of-date topics, and update tunable examples as new audiences come up.

---

## Handoff to Claude Code

To generate a specific deck from this inventory, hand Claude Code:

1. This file (`cloudbank-topic-inventory.md`)
2. The venue-specific outline file listing which topic IDs to include, in order, plus which stories and tunable examples to use
3. Your slide-deck plugin (`design-systems/uw-brand/` or `design-systems/cloudbank-brand/`)
4. Any constraints (time budget, audience notes, must-mention items)

Example venue outline:
```markdown
# Talk: SICSS-UW 2026 — 15 min
Topics: T01, T02, T04, T05, T06, T07, T08, T09, S03, T13, T15
Story: S03 (Sharma TalkLife) — home team, matches SICSS-UW curriculum
Tunable examples: computational social science flavor throughout
Notes: emphasize NAIRR over ACCESS in T05
```

Claude Code can then assemble the slides.md file per the plugin's convention.