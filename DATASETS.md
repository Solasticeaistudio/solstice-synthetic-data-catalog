# Dataset Families

## Public Samples

### SaaS Growth Pack

Dashboard-ready synthetic SaaS metrics across companies, growth metrics,
customer segments, channel performance, metric definitions, and dashboard
suggestions.

- Status: public sample
- Best for: BI demos, dashboard templates, analytics onboarding, SaaS metric QA
- Public repo: `solstice-dataforge-samples`
- External releases: Hugging Face and Kaggle mirrors

### Frontier Robotics Sample

Robotics task execution sample with instructions, episodes, metrics, reasoning
traces, and visual exports.

- Status: public sample
- Best for: robotics task analytics, agent reasoning demos, operational metrics
- Public repo: `solstice-dataforge-samples`

### Synthetic Enterprise Operations Sample

Linked enterprise operations data across teams, services, accounts, support,
projects, incidents, collaboration, and engineering execution.

- Status: public sample
- Best for: RAG, enterprise search, workflow automation, agent evaluation
- Public repo: `synthetic-enterprise-ops-sample`

## Dataset Cards Only

### Behavioral Health Operations

Synthetic behavioral health quality and patient-flow data for referral intake,
admissions, safety events, de-escalation, discharge planning, and follow-up.

- Status: card only
- Reason: healthcare-like domains require extra care even when synthetic
- Card: `dataset-cards/behavioral-health-operations.md`

### Residential Energy Simulation

Synthetic residential solar, battery, utility tariff, VPP dispatch, outage
resilience, and subscriber economics data.

- Status: card only
- Reason: useful commercial pack, but raw data should be released with tighter
  package review
- Card: `dataset-cards/residential-energy-simulation.md`

### Frontier Multiverse Decision Intelligence

Synthetic decision-intelligence corpus for critical AI infrastructure and data
center resilience events.

- Status: card only
- Reason: advanced reasoning/runtime metadata should be introduced through a
  carefully scoped card and sample before larger release
- Card: `dataset-cards/frontier-multiverse-decision-intelligence.md`

### SIMA Coding Agent Tasks

Synthetic software-development tasks for coding-agent evaluation.

- Status: card only
- Reason: task data can accidentally expose prompt strategy or evaluation method
  if published too broadly
- Card: `dataset-cards/sima-coding-agent-tasks.md`

## Private Commercial Packs

Some larger families are kept private until they have been packaged, reviewed,
and positioned correctly:

- large cyber decision datasets
- full healthcare-like sample packs
- large energy and infrastructure packs
- private generated archives
- experimental runtime traces
- customer-specific demos
