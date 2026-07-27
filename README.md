# 👋 Hi, I'm Hakhyun Kim

## 🎮 Senior Software Engineer — Games & Real-Time Technology

🏠 **Portfolio & Blog: [hakhyun-kim.github.io](https://hakhyun-kim.github.io)** — full career timeline, projects, and 15 years of dev writing (한국어 블로그 포함)

Software engineer with **15+ years in games and real-time 3D**, spanning engine development, performance optimization, VR/MR, autonomous-driving simulation, and live service games. I've worked across the full spectrum — from AAA support at **Unity Technologies** and gameplay systems at **NEXON**, to engine middleware at **Havok**, enterprise VR at **Varjo**, and AV sensor simulation at **42dot** — helping studios of every size ship better games.

Recently, I've been exploring **AI-assisted development**, applying LLMs to real-world developer workflows.

🧠 **Studying in public** — deep learning (Stanford 40 Actions, MPII pose), retrieval-augmented generation, and simulation & robotics (Isaac Sim, CAD → OpenUSD). Details in [Research & Study](#-research--study) below.

### 💼 Career Highlights

- **Unity Technologies** — Senior Developer Support Engineer: resolved complex technical issues for indie studios through AAA publishers; deep work on performance profiling and deterministic physics with DOTS
- **Varjo (Finland)** — Unreal VR Developer: built enterprise MR applications on OpenXR and optimized rendering pipelines for low-latency, high-resolution VR
- **42dot** — Simulation Engineer: built a high-fidelity UE4 simulator for autonomous-vehicle sensor validation (LiDAR/radar/camera) and contributed to the CARLA open-source simulator
- **NEXON Korea** — Senior Programmer: developed C++/Unreal Engine 4 gameplay systems with a focus on performance and scalability; mentored junior programmers
- **Havok (Trinigy → Intel)** — Korea Technical Team Manager: led engine/middleware technical support across Korea and Asia; architected .NET ↔ C++ tooling for game engine workflows
- **Solana Foundation** — Games Tech Lead (APAC): served as technical partner to game startups, prototyping integrations and guiding teams from ideation to scale
- Started out as a client programmer on **Ragnarok Online** at Gravity 🗡️

### 🛠️ Skills & Technologies

**Game Development**
- Unity (DOTS, performance profiling) / Unreal Engine 4·5 (C++, Blueprints)
- C++ / C# / Python
- Game engine architecture & tooling
- Graphics programming, physics, and rendering optimization
- VR/MR development (OpenXR)
- Live service games & server-side validation

### 🤖 AI-Assisted Coding Workflows

Lately I've been building complete projects end-to-end with LLM-assisted development — treating AI as a pair programmer across games, web apps, AI-native products (MCP servers, agent tooling), and quant tooling. Recent public repos:

- **[agentic-gamedev-playbook](https://github.com/Hakhyun-Kim/agentic-gamedev-playbook)** — The methodology behind the games below, written down: the AI designs, implements, balance-tests by playing hundreds of simulated runs itself, verifies through a harness it drives, and ships. Generalized from four games across different genres and frameworks — including the awkward fourth one with no death distribution to measure, which is what forced the source-cross-check and clock-injection chapters. Ships three ways from a single source — docs, a **Claude Code skill**, and a zero-dependency **MCP server** — with CI that breaks when the three drift apart
- **[giwa-village](https://github.com/Hakhyun-Kim/giwa-village)** (기와장터) — **[Live demo ▶](https://hakhyun-kim.github.io/giwa-village/)** · **[Dev journal ▶](https://hakhyun-kim.github.io/giwa-village/journal.html)** · On-chain hanok marketplace: connect a wallet, roam the village as an avatar, and open a street stall that persists after you disconnect. Fully serverless — 10 verified Solidity contracts handle stalls with escrow + ERC-1155 coupons, guild co-op dungeons, a weekly boss fight, a campfire "warmth" mechanic, and a user-generated cosmetics workshop, plus a companion read SDK so external apps can query a wallet's on-chain social profile
- **[kimp-devlog](https://github.com/Hakhyun-Kim/kimp-devlog)** — **[Read the posts ▶](https://hakhyun-kim.github.io/kimp-devlog/)** · Engineering devlog for a market-neutral kimchi-premium trading system — architecture, an incremental Rust migration, and a handful of production incident postmortems, written up with the trading logic itself left out
- **[dungeon100](https://github.com/Hakhyun-Kim/dungeon100)** (백층 던전) — **[Play in browser ▶](https://hakhyun-kim.github.io/dungeon100/)** · 3D roguelike that procedurally generates a fresh dungeon every run on the way down to floor 100 — reward-card build crafting and a math-runner treasure minigame. React + three.js, seeded RNG, zero external assets. Built for the NAN 2026 (NHN Game × AI Hackathon) pre-assignment
- **[defenehero](https://github.com/Hakhyun-Kim/defenehero)** (용사 수학 디펜스) — **[Play in browser ▶](https://hakhyun-kim.github.io/defenehero/)** · 3D tower defense for kids where solving grade 3–6 math problems is how you earn gold, summon rolls, and fusion chances to hold the castle — lose it and star shards carry over into permanent meta upgrades. Zero audio files: ~30 sound effects and four adaptive BGM tracks are all synthesized live in Web Audio by a 16th-note step sequencer
- **[door-runner](https://github.com/Hakhyun-Kim/door-runner)** (두 문 러너) — **[Play in browser ▶](https://hakhyun-kim.github.io/door-runner/)** · 3D endless math runner where you answer by running bodily through the correct door — 240 problems across all six elementary grades. The original of the "two doors" mechanic that dungeon100 absorbed as its treasure minigame
- **[MagicCard](https://github.com/Hakhyun-Kim/MagicCard)** — Kid-friendly animal card battle game (TypeScript + Vite, no game engine) that sneaks in mental-math practice through mana, damage, and combo rules
- **[Quant](https://github.com/Hakhyun-Kim/Quant)** — KOSDAQ equity screener & backtester with zero look-ahead bias, rebalancing simulation, and interactive Plotly dashboards
- **[Omok](https://github.com/Hakhyun-Kim/Omok)** — Touch-optimized 2D/3D Gomoku web app with drag-aim pointer snapping and Three.js rendering — no install, runs straight in the browser
- **[SpotTheDiff](https://github.com/Hakhyun-Kim/SpotTheDiff)** — Spot-the-difference game built in Python

### 🔬 Research & Study

Learning in public, on three tracks — deep learning, retrieval-augmented generation, and where my simulation background meets Physical AI. Every experiment is scripted and reproducible, and the failures get written down too.

- **[deep-learning-study](https://github.com/Hakhyun-Kim/deep-learning-study)** — **[Live dashboard ▶](https://hakhyun-kim.github.io/deep-learning-study/)** · Fine-tuning ResNet18 on Stanford 40 Actions, targeting 80% test accuracy. Every run logs to a dashboard the repo publishes itself
- **[pose-estimation-study](https://github.com/Hakhyun-Kim/pose-estimation-study)** — Simple Baselines (ECCV 2018) with a ResNet18 backbone on MPII, targeting PCKh@0.5 of 85%
- **[AINewsCurator](https://github.com/Hakhyun-Kim/AINewsCurator)** — **[Live demo ▶](https://hakhyun-kim.github.io/AINewsCurator/)** · Economy/business news from the last 24 hours (politics and sports filtered out) with an **ask-the-news** mode that cites every source. Fully **keyless RAG** — on-device embeddings and a local WebGPU model run the whole retrieval loop in the browser: no server, no API key
- **[mart-wine-rag](https://github.com/Hakhyun-Kim/mart-wine-rag)** — Bilingual (KR/EN) **RAG** grounded in a curated catalog of Korean mart shelves — multilingual E5 embeddings, local/Pinecone vector index, Streamlit chat that shows which rows backed each answer. The point of the exercise is the retrieval eval it ships with: **Recall@5 and MRR**, so quality is a number rather than a vibe
- **[isaac-sim-test](https://github.com/Hakhyun-Kim/isaac-sim-test)** — Seven headless **NVIDIA Isaac Sim** experiments: rigid-body physics, Replicator RGB capture, a 9-DOF Franka articulation, pixel-aligned depth + semantic segmentation, domain randomization, RTX LiDAR point clouds, and a sim-ready OpenUSD scene authored file-first. Run on a 4 GB laptop GPU — half the minimum spec, and finding out what breaks is part of the experiment
- **[step-to-usd](https://github.com/Hakhyun-Kim/step-to-usd)** — **STEP (CAD B-rep) → simulation-ready OpenUSD**: OpenCASCADE tessellation with tolerance control, separate asset/scene layers with instanceable references, PBR material and colliders. Mass properties come from the B-rep rather than the mesh, so physics doesn't shift when visual LOD does — validated by re-reading the authored files from disk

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
