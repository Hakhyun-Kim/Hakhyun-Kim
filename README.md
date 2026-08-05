# 👋 Hi, I'm Hakhyun Kim

## 🎮 Senior Software Engineer — Games & Real-Time Technology

🏠 **Portfolio & Blog: [hakhyun-kim.github.io](https://hakhyun-kim.github.io)** — full career timeline, projects, and 15 years of dev writing (한국어 블로그 포함)

Software engineer with **15+ years in games and real-time 3D**, spanning engine development, performance optimization, VR/MR, autonomous-driving simulation, and live service games. I've worked across the full spectrum — from AAA support at **Unity Technologies** and gameplay systems at **NEXON**, to engine middleware at **Havok**, enterprise VR at **Varjo**, and AV sensor simulation at **42dot** — helping studios of every size ship better games.

Recently, I've been exploring **AI-assisted development**, applying LLMs to real-world developer workflows — and since July 2026, I'm in **Wanted PotenUp's AI-agent development track** (full-time).

🧠 **Studying in public** — deep learning (Stanford 40 Actions, MPII pose), retrieval-augmented generation, and simulation & robotics (Isaac Sim, CAD → OpenUSD). Details in [Research & Study](#-research--study) below.

### 💼 Career Highlights

- **Solana Foundation** — Ecosystem Engineer / Games Tech Lead (APAC): technical partner to game studios and startups across APAC — often working directly with founders and CTOs; shipped open-source Unreal/Unity SDKs and designed blockchain infrastructure for games
- **Unity Technologies** — Senior Developer Support Engineer: resolved complex 3D graphics, rendering, and performance issues for studios from indie to AAA; deep work on profiling and deterministic physics with DOTS
- **42dot** — Simulation Engineer: built a high-fidelity UE4 simulator for autonomous-vehicle sensor validation (LiDAR/radar/camera) and contributed to the CARLA open-source simulator ([PR #2916](https://github.com/carla-simulator/carla/pull/2916), merged)
- **Varjo (Finland)** — Unreal VR Developer: enterprise MR on OpenXR, quad-view human-eye-resolution rendering optimization, and the headset hardware test process — automated + manual suites with image-comparison verification
- **Critical Force (Finland)** — Senior Programmer on Critical Ops, a live multiplayer FPS: server-side validation incl. live anti-cheat response, live-ops telemetry, and C++ crash/memory-leak reduction
- **NEXON Korea** — Senior Programmer: C++/UE4 online action game on Unreal dedicated servers — PhysX-based physics systems and Behavior-Tree boss AI; introduced code review and build automation to the team; mentored junior programmers
- **Havok (Trinigy → Intel)** — Korea Technical Team Manager: engineer on Trinigy's Vision Engine (hands-on Direct3D 9/11 rendering backends), then founding member of the Havok Korea office — engine/middleware support across Korea & Asia (Havok Physics/Animation/AI/Vision on PlayStation, Xbox, Wii, Windows)
- **GoldEngine Soft (Shanghai)** — Founding Engineer: engine modules, tooling, and CI/CD from scratch in C++
- Started out as a client programmer on **Ragnarok Online** at Gravity — 1M+ concurrent players across 10+ countries 🗡️

### 🛠️ Skills & Technologies

**Game Development**
- Unity (DOTS, performance profiling) / Unreal Engine (C++, Blueprints)
- C / C++ / C# / Python / TypeScript
- Game engine architecture & tooling
- Graphics programming, physics, and rendering optimization
- VR/MR development (OpenXR)
- Live service games & server-side validation (incl. live anti-cheat response)
- Docker (daily use) · GitHub Actions CI/CD

### 🤖 AI-Assisted Coding Workflows

Lately I've been building complete projects end-to-end with LLM-assisted development — treating AI as a pair programmer across games, web apps, AI-native products (MCP servers, agent tooling), and quant tooling. Recent public repos:

- **[agentic-gamedev-playbook](https://github.com/Hakhyun-Kim/agentic-gamedev-playbook)** — The methodology behind the games below, written down: the AI designs, implements, balance-tests by playing hundreds of simulated runs itself, verifies through a harness it drives, and ships. Generalized from four games across different genres and frameworks — including the awkward fourth one with no death distribution to measure, which is what forced the source-cross-check and clock-injection chapters. Ships three ways from a single source — docs, a **Claude Code skill**, and a zero-dependency **MCP server** — with CI that breaks when the three drift apart
- **[giwa-village](https://github.com/Hakhyun-Kim/giwa-village)** (기와장터) — **[Live demo ▶](https://hakhyun-kim.github.io/giwa-village/)** · **[Dev journal ▶](https://hakhyun-kim.github.io/giwa-village/journal.html)** · On-chain hanok marketplace: connect a wallet, roam the village as an avatar, and open a street stall that persists after you disconnect. Fully serverless — 10 verified Solidity contracts handle stalls with escrow + ERC-1155 coupons, guild co-op dungeons, a weekly boss fight, a campfire "warmth" mechanic, and a user-generated cosmetics workshop, plus a companion read SDK so external apps can query a wallet's on-chain social profile
- **[dungeon100](https://github.com/Hakhyun-Kim/dungeon100)** (백층 던전) — **[Play in browser ▶](https://hakhyun-kim.github.io/dungeon100/)** · 3D roguelike that procedurally generates a fresh dungeon every run on the way down to floor 100 — reward-card build crafting and a math-runner treasure minigame. React + three.js, seeded RNG, zero external assets. Built for the NAN 2026 (NHN Game × AI Hackathon) pre-assignment
- **[defenehero](https://github.com/Hakhyun-Kim/defenehero)** (용사 수학 디펜스) — **[Play in browser ▶](https://hakhyun-kim.github.io/defenehero/)** · 3D tower defense for kids where solving grade 3–6 math problems is how you earn gold, summon rolls, and fusion chances to hold the castle — lose it and star shards carry over into permanent meta upgrades. Zero audio files: ~30 sound effects and four adaptive BGM tracks are all synthesized live in Web Audio by a 16th-note step sequencer
- **[door-runner](https://github.com/Hakhyun-Kim/door-runner)** (두 문 러너) — **[Play in browser ▶](https://hakhyun-kim.github.io/door-runner/)** · 3D endless math runner where you answer by running bodily through the correct door — 240 problems across all six elementary grades. The original of the "two doors" mechanic that dungeon100 absorbed as its treasure minigame
- **[MagicCard](https://github.com/Hakhyun-Kim/MagicCard)** — Kid-friendly animal card battle game (TypeScript + Vite, no game engine) that sneaks in mental-math practice through mana, damage, and combo rules
- **[Quant](https://github.com/Hakhyun-Kim/Quant)** — KOSDAQ equity screener & backtester with zero look-ahead bias, rebalancing simulation, and interactive Plotly dashboards
- **[Omok](https://github.com/Hakhyun-Kim/Omok)** — Touch-optimized 2D/3D Gomoku web app with drag-aim pointer snapping and Three.js rendering — no install, runs straight in the browser
- **[SpotTheDiff](https://github.com/Hakhyun-Kim/SpotTheDiff)** — Spot-the-difference game built in Python

### 🔬 Research & Study

Learning in public, on three tracks — deep learning, retrieval-augmented generation, and where my simulation background meets Physical AI. Every experiment is scripted and reproducible, and the failures get written down too.

- **[deep-learning-study](https://github.com/Hakhyun-Kim/deep-learning-study)** — **[Live dashboard ▶](https://hakhyun-kim.github.io/deep-learning-study/)** · Fine-tuning ResNet18 on Stanford 40 Actions — reached the 80% goal: final **80.71%** test accuracy via a two-view ensemble (person crop + full image with TTA), up from a 69.4% baseline. Every run logs to a dashboard the repo publishes itself
- **[pose-estimation-study](https://github.com/Hakhyun-Kim/pose-estimation-study)** — Simple Baselines (ECCV 2018) with a ResNet18 backbone on MPII, targeting PCKh@0.5 of 85%
- **[AINewsCurator](https://github.com/Hakhyun-Kim/AINewsCurator)** — **[Live demo ▶](https://hakhyun-kim.github.io/AINewsCurator/)** · Economy/business news from the last 24 hours (politics and sports filtered out) with an **ask-the-news** mode that cites every source. Fully **keyless RAG** — on-device embeddings and a local WebGPU model run the whole retrieval loop in the browser: no server, no API key
- **[mart-wine-rag](https://github.com/Hakhyun-Kim/mart-wine-rag)** — Bilingual (KR/EN) **RAG** grounded in a curated catalog of Korean mart shelves — multilingual E5 embeddings, local/Pinecone vector index, Streamlit chat that shows which rows backed each answer. The point of the exercise is the retrieval eval it ships with: **Recall@5 and MRR**, so quality is a number rather than a vibe
- **[isaac-sim-test](https://github.com/Hakhyun-Kim/isaac-sim-test)** — Seven headless **NVIDIA Isaac Sim** experiments: rigid-body physics, Replicator RGB capture, a 9-DOF Franka articulation, pixel-aligned depth + semantic segmentation, domain randomization, RTX LiDAR point clouds, and a sim-ready OpenUSD scene authored file-first. Run on a 4 GB laptop GPU — half the minimum spec, and finding out what breaks is part of the experiment
- **[step-to-usd](https://github.com/Hakhyun-Kim/step-to-usd)** — **STEP (CAD B-rep) → simulation-ready OpenUSD**: OpenCASCADE tessellation with tolerance control, separate asset/scene layers with instanceable references, PBR material and colliders. Mass properties come from the B-rep rather than the mesh, so physics doesn't shift when visual LOD does — validated by re-reading the authored files from disk

### 🎤 Talks & Writing

- Speaker at **KGC 2013** (Korea Games Conference) · lecture series at **Konkuk University** on game programming fundamentals & middleware
- Developer workshops across Korea and Asia at Havok, Unity, and Solana Foundation
- **Blog since 2010** — 60+ posts (한국어) at [hakhyun-kim.github.io/blog](https://hakhyun-kim.github.io/blog/) · SlideShare decks with **40K+ combined views**
- Korean translation of the Solana developer docs (**SolanaKorean**)

### 📫 Get In Touch

- 🏠 Website: [hakhyun-kim.github.io](https://hakhyun-kim.github.io) · [Blog (한국어)](https://hakhyun-kim.github.io/blog/)
- 📧 Email: [hakhyun.2023@gmail.com](mailto:hakhyun.2023@gmail.com)
- 💼 LinkedIn: [hakhyunkim](https://www.linkedin.com/in/hakhyunkim/)
- 📍 Seoul, Korea

---

*Building great games — and great tools for the people who make them.* 🎮✨

<!---
Hakhyun-Kim/Hakhyun-Kim is a ✨ special ✨ repository because its `README.md` (this file) appears on your GitHub profile.
You can click the Preview link to take a look at your changes.
--->
