# The Periodic Table of Gemini (`gemini_info`)

**English** | [简体中文](./README.zh-CN.md)

An interactive, zero-build static web guide that maps **Google's Gemini 4 element-named models** onto the complete 118-element Periodic Table—helping developers and users distinguish the true capability hierarchy, thinking budgets, and ideal workloads of each model.

---

## Why This Exists

Google names the **Gemini 4** lineup after chemical elements instead of sequential version numbers. Because atomic numbers do **not** correspond linearly to model size or reasoning power, it is easy to misinterpret the tiers.

### True Capability Hierarchy (Heaviest Reasoning → Fastest Executor)

| Rank | Element & Atomic # | Model Name | Capability Tier | Classic Equivalent | Supported Thinking Budgets | Primary Role |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **#1** | **C** (`#6`) | **Gemini 4 Carbon** | Frontier Flagship / Heavy Planner | Ultra / Pro-Heavy | `low`, `medium`, `high` | Long-horizon reasoning, `/swarm` multi-agent orchestration, deep architecture |
| **#2** | **Ne** (`#10`) | **Gemini 4 Neon** | Pareto Production Model | Pro (Balanced Production) | `low`, `medium`, `high` | Concise, steerable production software engineering & analytical workflows |
| **#3** | **He** (`#2`) | **Gemini Helium** | High-Efficiency Fast Agentic Executor | Next-Gen Flash Successor | `minimal`, `low`, `medium`, `high`, `xhigh` | Direct successor to Hydrogen at the same `$1.50/$7.50` pricing; >40% fewer output tokens, parallel subagents & fast coding loops |
| **#4** | **H** (`#1`) | **Gemini 4 Hydrogen** | Fast Agentic Executor *(Succeeded by Helium)* | Flash / Flash-Lite Successor (Gen 1) | `low`, `medium`, `high`, `xhigh` | First-wave fast executor (still active on API for existing integrations; Helium `#2` recommended for new workloads) |
| **Specialized (Cyber)** | **Ti** (`#22`) | **Gemini Titanium** | Specialized Frontier / Cybersecurity *(Restricted · Fairwind Beacon)* | Specialized Cyber Frontier | `deep`, `governed` | Zero-day vulnerability discovery, automated patching, malware reverse engineering & AI red teaming |
| **Retired (Former #2)** | **Ar** (`#18`) | ~~**Gemini 4 Argon**~~ | Efficient Frontier Reasoning *(Retired)* | Pro (High-Reasoning) | `medium`, `high` | *Retired / Delisted* — previously daily system architecture & low-hallucination analysis |

---

## Key Features

- **Full 118-Element Interactive Periodic Table**: Active Gemini models (**H #1**, **He #2**, **C #6**, **Ne #10**, and specialized **Ti #22**) glow with tier-coded neon borders; retired models (**Ar #18**) appear dimmed with dashed borders and a `Retired` badge; the remaining 112 unclaimed elements appear dimmed with informative status tooltips.
- **Workload Spotlight Filters**: One-click filters (*Deep Planning & Swarm*, *Production Engineering*, *Fast Agentic Loops*, *Cyber Defense & Red Teaming*, *Planner + Executor Duo*, and *Architecture & Analysis · Retired*) pulse matching elements directly on the table.
- **True Capability Hierarchy Strip**: Visual rank cards ordered by actual reasoning weight (`Carbon #6 > Neon #10 > Helium #2 > Hydrogen #1`, specialized cyber frontier `Titanium #22`, plus retired `Argon #18` archived for reference).
- **Slide-Over Model Inspector Drawer**: Inspect 5-axis capability bars, thinking budget tags, 1M-token context specs, chemistry-to-AI naming rationale, and multi-agent pairing tips.
- **Reaction Chamber (Side-by-Side Comparator)**: Compare any combination of Gemini element models head-to-head.
- **Bilingual (`EN / 中文`) Toggle & Self-Hosted Fonts**: Instant English/Chinese switching with self-hosted variable WOFF2 Latin fonts (`Inter` and `JetBrains Mono`) paired with native CJK system fallbacks for zero external network blocking.

---

## Project Structure

```text
gemini_info/
├── index.html                        # Main layout, periodic grid container, drawer & compare modal
├── styles.css                        # DeepMind Quantum Lab dark theme & self-hosted @font-face rules
├── data.js                           # All 118 periodic elements + bilingual Gemini 4 model catalog
├── app.js                            # Interactive table rendering, spotlight filters, drawer & comparator
└── fonts/
    ├── inter-latin-var.woff2         # Self-hosted Inter variable Latin subset
    └── jetbrains-mono-latin-var.woff2# Self-hosted JetBrains Mono variable Latin subset
```

---

## Running Locally

No build step is required. Open `index.html` directly in a browser, or serve the folder with any static HTTP server:

```bash
python3 -m http.server 8123
```

Then visit `http://localhost:8123`.

---

## Adding Future Element-Named Gemini Models

To light up a newly released element model on the periodic table (for example, Oxygen `#8`), add an entry keyed by its atomic number to `window.GEMINI_MODELS` (and `window.CAPABILITY_ORDER`) in [`data.js`](./data.js). The periodic table, spotlight filters, drawer, and comparison modal will automatically activate that tile.
