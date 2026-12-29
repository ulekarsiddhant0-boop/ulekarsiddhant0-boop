<div align="center">

<!-- Animated SVG Typing Header -->
<a href="https://github.com/ulekarsiddhant0-boop">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=21&duration=2600&pause=1100&color=58A6FF&center=true&vCenter=true&width=820&height=52&lines=Hi%2C+I'm+Siddhant+Ulekar;Systems+Engineer+%7C+Distributed+Systems+%7C+Applied+AI;Codeforces+Expert+(1648)+%7C+CodeChef+4%E2%98%85+(1878);Building+systems+I+can+break%2C+replay%2C+and+measure." alt="Typing SVG" />
</a>

<br />

<!-- Custom animated Raft header SVG already in repo -->
<a href="https://github.com/ulekarsiddhant0-boop/raft-sim">
  <img src="./assets/raft.svg" alt="Siddhant Ulekar · Distributed systems and applied AI · A Raft follower catching up" width="760" />
</a>

<br />

<p>
  <strong>S.Y. B.Tech Computer Engineering @ PCCOE, Pune (Class of 2029)</strong><br />
  <em>"If a server crashes right after acknowledging a write, can we prove the data survived?"</em>
</p>

<!-- Quick Links -->
<p>
  <a href="https://codeforces.com/profile/sidlogn"><img src="https://img.shields.io/badge/Codeforces-Expert%20(1648)-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white" alt="Codeforces" /></a>
  <a href="https://github.com/ulekarsiddhant0-boop?tab=repositories"><img src="https://img.shields.io/badge/CodeChef-4%E2%98%85%20(1878)-5B4638?style=for-the-badge&logo=codechef&logoColor=white" alt="CodeChef" /></a>
  <a href="https://github.com/ulekarsiddhant0-boop?tab=repositories"><img src="https://img.shields.io/badge/GSoC%202027-Apache%20Beam%20%26%20ML4SCI-F59E0B?style=for-the-badge&logo=apache&logoColor=white" alt="GSoC 2027" /></a>
</p>

<img src="https://komarev.com/ghpvc/?username=ulekarsiddhant0-boop&label=Profile%20Views&color=58A6FF&style=flat-square" alt="Profile views" />

</div>

---

## Featured Engineering Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/ulekarsiddhant0-boop/ledger-engine">ledger-engine</a> · <code>Go</code> <code>PostgreSQL 17</code></h3>
      <p>Double-entry financial ledger comparing <strong>ordered row locks</strong>, <strong>SERIALIZABLE retries</strong>, <strong>bounded group commit</strong>, and <strong>hot-account sharding</strong> under identical Zipfian contention — enforced by database triggers, savepoint idempotency, hash-chained audit shards, and an outbox worker.</p>
      <p><code>pgx/v5</code> · <code>50 tests</code> · <code>CI green</code> · <a href="https://github.com/ulekarsiddhant0-boop/ledger-engine/blob/main/benchmarks/matrix.json">Benchmarks</a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/ulekarsiddhant0-boop/raft-sim">raft-sim</a> · <code>Go stdlib</code></h3>
      <p>Zero-dependency, effect-driven Raft key-value store running the exact same state machine under a <strong>deterministic fault simulator</strong> (network partitions, torn writes, lost fsyncs) and across real TCP + CRC32 WAL nodes. Verified by a custom <strong>Wing–Gong–Lowe linearizability checker</strong>, delta-debugging shrinker, <strong>18-mutant campaign</strong>, and local <code>etcd</code> harness.</p>
      <p><code>0 external deps</code> · <code>18/18 mutants killed</code> · <code>3,459 ops/s</code> · <code>CI green</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/ulekarsiddhant0-boop/payops-ai">payops-ai</a> · <code>FastAPI</code> <code>React/TS</code> <code>Go</code></h3>
      <p>Agentic payment operations & reconciliation platform wired to a pinned build of <code>ledger-engine</code>. Features durable recovery intents, transactional <code>SAVEPOINT</code> human-approval workflows, bounded read-only tool execution, and an <strong>81-scenario evaluation harness</strong> (simulated mode: 81/81 root-cause accuracy vs 26/81 baseline; 48.7% fewer tool calls).</p>
      <p><code>146 pytest</code> · <code>Playwright E2E</code> · <code>3-job CI</code></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/ulekarsiddhant0-boop/BeamStreamLab">BeamStreamLab</a> · <code>Java 17</code> <code>Apache Beam</code> <code>Kafka</code></h3>
      <p>Distributed streaming analytics & runner benchmarking lab using <strong>Apache Beam 2.78</strong> and <strong>Kafka 4.0</strong> (KRaft): event-time windowing, watermarks, late-data triggers, keyed <code>ValueState</code> deduplication with event-time expiry timers, dead-letter <code>TupleTag</code> routing, and runner comparisons.</p>
      <p><code>Direct</code> · <code>Flink 1.20</code> · <code>PrismRunner</code> · <code>Kafka 4.0 CI green</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/ulekarsiddhant0-boop/InfraPilot-AI">InfraPilot-AI</a> · <code>Python stdlib</code> <code>PostgreSQL</code></h3>
      <p>Zero-framework incident investigation engine with <strong>MAD residual</strong>, nearest-neighbor novelty, deployment-onset, and transitive caller-graph RCA (138/144 top-1 on synthetic incidents vs 72/144 baseline), hash-chained audit logs, and hardened Stripe test-mode webhooks.</p>
      <p><code>1 dep (psycopg)</code> · <code>pip-audit --strict</code> · <code>CI green</code></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/ulekarsiddhant0-boop/spatial-partitioning-engine">spatial-partitioning-engine</a> · <code>C++17</code></h3>
      <p>2D spatial indexing & collision simulation engine comparing a <strong>flat contiguous-pool Quadtree</strong> (with arena-backed <code>MAX_DEPTH</code> overflow) against brute-force $O(N^2)$, with radius-aware queries, ASan/UBSan unit tests, headless benchmarking, and optional Raylib visualizer.</p>
      <p><code>99.98% fewer checks</code> · <code>2.90× speedup</code> · <code>ASan + UBSan CI green</code></p>
    </td>
  </tr>
</table>

> **Private / In-Progress Flagships:** **`OptForge-AI`** *(C++20 metaheuristics, Optuna HPO, hardened Docker sandbox for competitive optimization)* · **`AdaptiveOS`** *(FastAPI + PostgreSQL 17 forced RLS + OIDC S256 PKCE + Next.js 16 study platform)*.

---

## Open Source Contributions

### Merged Pull Requests
- **Apache Airflow (`apache/airflow-site`)** — [PR #1421](https://github.com/apache/airflow-site/pull/1421): Fix syntax highlighting contrast and namespace colors
- **Apache Airflow (`apache/airflow-site`)** — [PR #1367](https://github.com/apache/airflow-site/pull/1367): Make staging watermark visible in dark mode
- **INCF (`INCF/knowledge-space-agent`)** — [PR #66](https://github.com/INCF/knowledge-space-agent/pull/66): Fix incorrect Windows venv activation path

### Active Open Pull Requests (GSoC 2027 Focus)
- **Apache Beam (`apache/beam`)** — [PR #42358](https://github.com/apache/beam/pull/42358): `[#42109]` Add Java `CombineWithContext` example using side inputs
- **ML4SCI (`ML4SCI/EXXA`)** — [PR #43](https://github.com/ML4SCI/EXXA/pull/43): Prevent nonfinite ALMA synthesized noise from constant planes · [PR #44](https://github.com/ML4SCI/EXXA/pull/44): Allow velocity-axis FITS cubes without rest frequency
- **ML4SCI (`ML4SCI/SYMBA`)** — [PR #29](https://github.com/ML4SCI/SYMBA/pull/29): Prevent shared token lists between independent SymPy tokenization calls
- **ML4SCI (`ML4SCI/GENIE`)** — [PR #44](https://github.com/ML4SCI/GENIE/pull/44): Handle trailing empty jets in graph mass reduction
- **ML4SCI (`ML4SCI/NeuroDyads`)** — [PR #8](https://github.com/ML4SCI/NeuroDyads/pull/8): Validate aperiodic extractor shard arguments before processing

---

## Tech Stack

<div align="center">

**Languages**  
![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![C++](https://img.shields.io/badge/C++17%2F20-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java%2017-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

**Systems, Data & Infrastructure**  
![PostgreSQL](https://img.shields.io/badge/PostgreSQL%2017-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Apache Beam](https://img.shields.io/badge/Apache%20Beam-F59E0B?style=for-the-badge&logo=apache&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

**Backend, Web & Applied AI**  
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React%2019-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white)

</div>

---

## GitHub Activity & Metrics

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=ulekarsiddhant0-boop&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true" alt="GitHub Stats" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ulekarsiddhant0-boop&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="Top Languages" />

<br />

<img src="https://streak-stats.demolab.com?user=ulekarsiddhant0-boop&theme=tokyonight&hide_border=true" alt="GitHub Streak" />

<br />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=ulekarsiddhant0-boop&theme=tokyo-night&hide_border=true&area=true" width="95%" alt="Contribution Activity Graph" />

<br />

<!-- Contribution Snake animation: enable via GitHub Action .github/workflows/snake.yml (instructions below) -->
<!-- Once enabled, uncomment:
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ulekarsiddhant0-boop/ulekarsiddhant0-boop/output/github-contribution-grid-snake-dark.svg" />
  <img alt="github contribution grid snake animation" src="https://raw.githubusercontent.com/ulekarsiddhant0-boop/ulekarsiddhant0-boop/output/github-contribution-grid-snake.svg" />
</picture>
-->

</div>

---

<div align="center">
  <sub>Note: Self-hosted SVG stats cards can occasionally be rate-limited; swap to self-hosted or GitHub Actions-generated SVGs for 100% uptime.</sub>
</div>
