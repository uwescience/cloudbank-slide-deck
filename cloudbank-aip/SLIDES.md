# CloudBank — AI in Practice

A 10-minute workshop opener introducing CloudBank to the AI in Practice Summer Institute.

Target audience: AI in Practice Summer Institute 2026 participants — PhD students, postdocs, and research staff with Python/ML background, building neural networks, fine-tuning foundation models, scaling AI workflows. Many already know Hyak/Tillicum is in the same ecosystem.
Duration: 10 min
Playbook: 10-min brief (T01 → T02 → T04 → T16 → T05 → T06 → S04 → T13 → T15)

### How to render this deck (instructions for the slide generator)

**This document is a design brief, not slide copy.**

**Two-pass workflow.** This deck is built in two passes, and SLIDES.md governs only the first.

- **First pass (this file): content and structure only.** Build the deck to a publishable-looking, intentional state using only typography, layout, color palette, and the amber/teal accents. Use no photographs and no decorative icons in this pass. The deck should look complete on its own — if it had to be presented tomorrow with no images, it should feel finished rather than naked.
- **Second pass (separate VISUALS.md): additive visual elements.** After the first pass is rendered and rehearsed, VISUALS.md specifies photographs, diagrammatic accents, and iconography to *add* to existing slides.
- **Do not anticipate the second pass during the first.** If a slide feels visually sparse, the correct response is stronger typography or layout, not a placeholder.

**General rules:**

- The **Key message** line is the slide's headline — often the only substantial text shown, set in large type.
- **Note to self** lines are for the speaker only. Never render them on the slide.
- **Source** lines render as a small footer citation — never as a content bullet.
- Default to one anchoring element per slide: a phrase, a number, or a small structural composition. When in doubt, less text.
- Maintain visual continuity: consistent type scale, generous whitespace, accent amber from the title slide.

## 01-title
- Overline: University of Washington · eScience Institute
- Title: Commercial Cloud Access Through CloudBank
- Subtitle: For AI-centered research
- Footer: AI in Practice Summer Institute 2026 · NSF Awards 1925001 & 2505560

## 02-why-cloud
Hook for an AI-fluent audience who already has ML intuition. The point: cloud is the substrate that makes the AI work they're doing this week tractable at scale. Frame around five patterns this audience will recognize:
- Moving large training datasets into cloud storage so compute goes to the data, not the other way around
- Running many parallel fine-tuning runs, hyperparameter sweeps, or RL experiments simultaneously
- Building shared, reproducible environments collaborators and reviewers can spin up identically
- Hosting participant-facing infrastructure — survey backends, API gateways, model endpoints — for digital field experiments
- Accessing GPU infrastructure to fine-tune or serve LLMs without owning the hardware, and using managed platforms (Amazon Bedrock, Vertex AI, Azure AI Foundry) to build agentic systems
Key message: The work you're doing this week becomes tractable at scale on cloud.

## 03-researcher-pain-points
Quote panel. The friction is real even for technically capable researchers. For this audience, skip the "what is Flask?" quote — use the AI-fluent variants instead. Pick three:
- "My training run works on my laptop but takes 40 hours. How do I move it to something faster without rewriting everything?"
- "Setting up your first experiment in the cloud is too time-consuming, and different for each cloud platform."
- "I got a $12K bill last month and I still don't understand why."
- "We need billing help. It's opaque as to what is going on and I don't have the time to wade through this."
Quote panel layout — 3 quotes with soft attribution ("researcher, R1 university"). Do not use fake names.

## 04-what-cloudbank-is
Elevator pitch. Text-light. Key points:
- CloudBank has run since 2019, NSF-funded, co-led by SDSC, UC Berkeley, and UW eScience — our home institution
- Managed access to AWS, Google Cloud, IBM Cloud, Microsoft Azure, and NVIDIA DGX Cloud; plus onboarding, training, billing support, and a shared portal
- 2025: $20M NSF award for CloudBank 2.0 — five-year horizon, ~500 projects/year, expanded eligibility to any U.S. researcher or educator at academic, non-profit research, or educational institutions
- CloudBank is also the interface for private-sector cloud contributions to the NAIRR Pilot
Tune for UW: lean on co-lead framing — this is our house.

## 05-two-pathways
T05 — the two doors into CloudBank. For this audience, lead with NAIRR since they're doing AI work.
Design as a two-column layout with both paths converging on a CloudBank portal graphic at the bottom.
- NAIRR Pilot (nairrpilot.org) → Doing AI research or research that uses AI? Free cloud credits on AWS, Azure, Google Cloud; pre-trained models, AI-ready datasets, sandboxes. 12-month projects, results must be open and publishable. This is the right door for this audience.
- ACCESS (allocations.access-ci.org) → Doing broader computational research or also need HPC? ACCESS Credits exchangeable for CloudBank cloud dollars or Hyak/HPC time.
- Either way: same CloudBank portal, same onboarding, same support team.

## 06-allocation-tiers
T06 — how much money is on the table. For this audience: emphasize Explore/Discover as realistic starting points, and flag the NAIRR grand-challenge track.
Table of ACCESS tiers:
| Tier | Range | Average | Best for |
|---|---|---|---|
| Explore | up to $10K | $5K | Pilots, first-time users, coursework |
| Discover | $10K–$37.5K | $18.75K | Modest projects, gateway dev |
| Accelerate | $37.5K–$75K | $56.25K | Larger programs, 3-page justification |
| Maximize | Semi-annual review | Varies | Large-scale, longer-horizon |
Plus: NAIRR allocations are direct resource awards, not credits — can be much larger for AI work, including grand-challenge Azure partnerships up to $3.5M.
Credit mechanics: issued in two halves; second half after a progress report.

## 07-how-to-apply
Title: Application Process: less than 1 week from application to account

Leave space below for a large conceptual graphic to be added via the second pass content-with-visuals.

## 08-story
S04 — the Denolle earthquake detection story. Home team, technically matched to this audience, honest about the learning curve.
- Project: Marine Denolle, Scott Henderson, Zoe Krauss, Yiyu Ni (UW Earth & Space Sciences) — Scott is part of the AI in Practice organizing team
- The work: cloud-based pipeline for automated earthquake detection using PhaseNet (a deep neural network for seismic phase picking) and template matching
- Cloud pattern: Azure Container Instances + Azure Files + Azure Batch — one day of data per VM, parallelized overnight
- Why cloud: "exceed the capabilities of our lab servers, which can get crowded at times"
- The honest quote: "The learning curve to configure a set of Azure resources… proved significant… difficult for an individual researcher to navigate." — the exact friction CloudBank shortens
- Origin: UW eScience Winter 2022 Incubator — the same institute hosting this week
- Day 3 connection: Azure Container Instances + Batch is the same cloud-agnostic pattern the SkyPilot tutorial will teach this week

## 09-learning-and-support
T13 — support resources, tuned for an intermediate audience. Lead with Cloud Clinics and Catalog; de-emphasize Cloud 101.
- Monthly Cloud Clinics — topical sessions with recorded talk and live Q&A, posted to YouTube
- Monthly Drop-In Office Hours — Zoom, since December 2024, supported by SDSC and UW teams
- CloudBank Catalog — at-a-glance comparison of tools and services across providers, revisited every 6 months
- CloudBank Classroom — managed JupyterHub for teaching if you're instructing a course
- Community Forum · Cloud Terminology glossary · Success Stories library
- Coming soon: AI-assisted search paired with the Learning Resources library
- Direct help: help@cloudbank.org

## 10-thank-you
T15 — the close. Short. An invitation, not a signoff.
- Reach out with proposal drafts, billing questions, or "not sure yet what I need" — no bad time to ask
- CloudBank Help Desk: help@cloudbank.org
- cloudbank.org · nairrpilot.org · allocations.access-ci.org
- QR codes for cloudbank.org and nairrpilot.org
- Home: UW eScience Institute
