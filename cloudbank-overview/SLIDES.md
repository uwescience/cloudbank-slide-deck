# CloudBank Overview

An overview presentation introducing CloudBank — its mission, services, and value proposition.

Target audience: participants of the Computational Sciences Summer Institute https://sicss.io/
Duration: 15 min

### How to render this deck (instructions for the slide generator)

**This document is a design brief, not slide copy.**

**Two-pass workflow.** This deck is built in two passes, and SLIDES.md governs only the first.

- **First pass (this file): content and structure only.** Build the deck to a publishable-looking, intentional state using only typography, layout, color palette, and the gold accent. Use no photographs and no decorative icons in this pass. The deck should look complete on its own — if it had to be presented tomorrow with no images, it should feel finished rather than naked.
- **Second pass (separate VISUALS.md): additive visual elements.** After the first pass is rendered and rehearsed, VISUALS.md specifies photographs, diagrammatic accents, and iconography to *add* to existing slides. The second pass modifies the already-rendered HTML; it does not rebuild slides from scratch.
- **Do not anticipate the second pass during the first.** If a slide feels visually sparse, the correct response is stronger typography or layout, not a placeholder.

**General rules:**

- The **Key message** line is the slide's headline — often the only substantial text shown, set in large type.
- **Note to self** lines are for the speaker only. Never render them on the slide.
- **Source** lines render as a small footer citation — never as a content bullet.
- Default to one anchoring element per slide: a phrase, a number, or a small structural composition. When in doubt, less text.
- Maintain visual continuity: consistent type scale, generous whitespace, and the gold accent from the title slide.

## 01-title
- Overline: University of Washington · eScience Institute
- Title: Commercial Cloud Access Through CloudBank
- Subtitle: For AI-centered computational social science
- Footer: SICSS-UW 2026 · NSF Awards 1925001 & 2505560

## 02-why-cloud
This is the hook slide, retooled for the SICSS-UW audience. The point I want to make is that cloud computing has quietly become the default substrate for the kind of AI-centered social science work SICSS-UW is teaching — not because cloud is magic, but because it lets you do things that a laptop or a shared lab server can't. Frame this around five things this specific audience will recognize as their own work:
- Working with large text corpora and digital trace data without pulling everything down to a laptop — compute goes to the data
- Running many parallel replications of agent-based models, RL experiments, or fine-tuning runs
- Building shared, reproducible environments that collaborators can spin up identically
- Hosting participant-facing infrastructure — dashboards, survey backends, API gateways — for digital field experiments
- Fine-tuning or deploying LLMs on GPU infrastructure that would be impractical to buy, and using managed services (Amazon Bedrock, Vertex AI, Azure AI Foundry) to build agentic systems

## 03-researcher-pain-points
The potential above is real, but adoption has been slow because researchers hit friction around understanding the cloud, deploying it, and paying for it. We have been working with researchers for over a decade and have consistently heard these kinds of challenges:
- "Setting up your first experiment in the cloud is too time-consuming, and different for each cloud platform."
- "I just don't have enough time to learn all this. Can you give me a jump start?"
- "We need billing help. It's opaque as to what is going on and I don't have the time to wade through this."
- "We don't know what we don't know. What is Flask? Should we containerize?"

## 04-what-cloudbank-is
CloudBank is the answer NSF built for that friction. A quick orientation to what it is, and the news from this year:
- CloudBank has run since 2019 as an NSF-funded cloud access entity, jointly led by UC San Diego (SDSC), UC Berkeley, and the University of Washington's eScience Institute — yes, our home institution is one of the three co-leads
- It provides managed access to Amazon Web Services, Google Cloud, IBM Cloud, Microsoft Azure, and NVIDIA DGX Cloud, plus onboarding, training, billing support, and a shared portal
- In 2025, NSF awarded $20M for CloudBank 2.0 — a five-year horizon, roughly 500 projects per year, and expanded eligibility beyond the original CISE-funded researchers to any U.S. researcher or educator at an academic, non-profit research, or educational institution
- CloudBank is now also the interface for private-sector cloud contributions to the NAIRR Pilot — which brings us to the next slide

## 05-two-pathways
This is the key orientation slide. There are two doors to CloudBank, and for this audience, one is more relevant than the other. Design as a two-column layout with both paths converging on a single CloudBank portal graphic at the bottom.
- **Doing AI research or research that uses AI?** → **NAIRR Pilot** (nairrpilot.org). Free cloud credits on AWS, Azure, and Google Cloud, plus pre-trained models, AI-ready datasets, sandboxes, and classroom resources. 12-month projects. Results must be open and publishable. This is the front door for almost every SICSS-UW curriculum topic — RL, NLP, ML bias, AI agents, federated learning, studying online communities with AI tools.
- **Doing other computational research?** → **ACCESS** (allocations.access-ci.org). You receive ACCESS Credits, exchangeable for either HPC time on NSF systems or CloudBank cloud dollars. Good if your work is broader than AI or you also need HPC.
- **Either way**, CloudBank is where your cloud accounts actually live — same portal, same onboarding, same support team.

## 06-allocation-tiers
How much money is actually available? For the ACCESS path, it depends on the tier. Include all four tiers this time and note the credit mechanics.

| Tier | Dollar Range | Average Award | Best For |
|---|---|---|---|
| Explore | Up to $10,000 | $5,000 | Coursework, benchmarks, pilots, first-time users |
| Discover | $10,001–$37,500 | $18,750 | Modest research projects, gateway development |
| Accelerate | $37,501–$75,000 | $56,250 | Larger research programs, with a 3-page justification |
| Maximize | By semi-annual review | Varies | Large-scale, longer-horizon projects |

- ACCESS Credits are issued in two halves — the second half arrives after you submit a progress report
- Postdoctoral researchers are eligible to be PIs; graduate students may lead certain project types under their advisor's guidance
- For this room, most projects will start with Explore or Discover — realistic starting points, not the ceiling
- NAIRR allocations work differently (direct resource awards rather than exchangeable credits) and can be much larger for AI-specific work — including grand-challenge partnerships with Azure at up to $3.5M for select projects

## 07-how-to-apply
Design this as a two-lane flowchart, with the NAIRR lane on top and the ACCESS lane on the bottom, both merging at "CloudBank onboarding" before terminating at "log in to your cloud accounts." Use the graphic at cloudbank.org/training/access-cloudbank-research for structural inspiration.

**NAIRR lane:**
- Estimate cloud costs using vendor calculators (AWS, Google Cloud, Azure)
- Submit a proposal at nairrpilot.org
- Receive resource allocation
- Complete CloudBank onboarding

**ACCESS lane:**
- Estimate cloud costs using vendor calculators
- Request an ACCESS allocation at allocations.access-ci.org
- Exchange ACCESS Credits for CloudBank dollars
- Complete CloudBank onboarding

**Both lanes converge:** CloudBank assigns you to commercial cloud accounts, monitors spend, and issues alerts. You log in through the vendor portals with federated credentials and get to work.

Typical turnaround for Explore/Discover/Accelerate ACCESS requests is about two weeks.

## 08-why-researchers-like-it
A few operational features that matter more than they sound like they might:
- **No indirect costs** on cloud resources — a UC San Diego and UW policy that meaningfully changes the math on modest grants
- **Automated spend monitoring** and balance alerts, built into the portal — no more surprise bills
- **Federated single sign-on** with your campus credentials
- **Regulated data support** exists but with important caveats — sensitive data (HIPAA, PII, export-controlled) generally cannot live on the CloudBank portal itself, though it may be usable in your own cloud provider account if your specific NSF award and institutional policies permit. Ask before you provision: help@cloudbank.org. Compliance is the PI's responsibility.

## 09-story
This is the concrete success story. A UW Earth and Space Sciences team, including Scott Henderson from the AI in Practice organizing team — home turf, home team.
- **The project:** Marine Denolle, Scott Henderson, Zoe Krauss, and Yiyu Ni built a cloud-based pipeline for automated earthquake detection using both template matching and PhaseNet, a deep neural network for seismic phase picking (Zhu & Beroza, 2019)
- **The methods:** neural-network inference on seismic time series, parallelized one day of data at a time across a pool of VMs, all containerized with Docker and built via GitHub Actions
- **The cloud pattern:** Azure Container Instances for the compute, Azure Files for mountable data, Azure Batch to scale across a VM pool — the exact same pattern the SkyPilot tutorial on Day 3 will teach in a cloud-agnostic form
- **Why cloud:** on-demand access to machines that "exceed the capabilities of our lab servers, which can get crowded at times" — a familiar pain point in any lab
- **Origin story:** this began as a UW eScience Winter 2022 Incubator project — the same institute hosting this week
- **The honest quote to read aloud:** the team notes that "the learning curve to configure a set of Azure resources… proved significant… difficult for an individual researcher to navigate." That's exactly the friction CloudBank exists to shorten
- **Artifacts to show:** GitHub repos are public — Denolle-Lab/azure (Terraform) and Denolle-Lab/seismicloud (pipeline)

## 10-learning-and-support
For this audience — many of whom have limited computational-methods experience by SICSS-UW's own description — support matters as much as compute. Combined and promoted from what were originally two slides.
- **CloudBank Classroom** — a managed JupyterHub for teaching, Python and R capable, with no infrastructure burden on instructors
- **Cloud 101 Videos** — a six-part conceptual introduction, 5–10 minutes per part
- **Monthly Cloud Clinics** — topical sessions with a recorded talk and live Q&A, posted to YouTube
- **Monthly Drop-In Office Hours** — via Zoom since December 2024, supported by SDSC and UW teams
- **Community Forum, CloudBank Catalog, Cloud Terminology glossary, Success Stories library** — curated resources for everything from "which cloud service should I use for X" to plain-language definitions
- **Coming soon:** an AI-assisted search tool paired with the Learning Resources library

## 11-closing
Reframed from the original slide 09 — forward-looking rather than restating friction. This is where CloudBank's Education, Outreach & Training program earns its keep.
- Cloud carries a lot of jargon and a lot of choices that can stall a project before it starts. What's a container? Do I need one? Is a virtual machine or a serverless function the right target? How should I structure my storage so the bill makes sense?
- CloudBank's education program — from UW eScience Hackweeks to office hours to solution consulting on real projects — is designed to close that gap
- The pitch, in one line: come in with the research question, leave with the infrastructure literacy

## 12-thank-you
- These slides will be shared. Please reach out — whether you have a proposal draft, a billing question, or aren't sure yet what you need. There is no bad time to ask.
- CloudBank Help Desk: help@cloudbank.org
- Learn more: cloudbank.org · nairrpilot.org · allocations.access-ci.org
- Include QR codes for cloudbank.org and nairrpilot.org
- Home institution: UW eScience Institute

---
