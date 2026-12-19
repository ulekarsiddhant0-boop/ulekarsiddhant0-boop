[![Siddhant Ulekar · Distributed systems and applied AI · A Raft follower catching up](./assets/raft.svg)](https://github.com/ulekarsiddhant0-boop/raft-sim)

I build systems that I can break, replay and measure. My favorite debugging question is simple. If a server crashes just after it acknowledges a write, can we prove the data survived?

[Codeforces](https://codeforces.com/profile/sidlogn) · [All repositories](https://github.com/ulekarsiddhant0-boop?tab=repositories)

## Competitive programming

[**Codeforces · sidlogn**](https://codeforces.com/profile/sidlogn) &nbsp; / &nbsp; **Expert** &nbsp; / &nbsp; Peak rating **1648**

## Projects worth exploring

### [RaftSim](https://github.com/ulekarsiddhant0-boop/raft-sim) · Go

**Can a cluster recover from a failure without losing a committed write?** I run the same Raft implementation under a virtual clock and across independent TCP processes. When a simulated run fails, I can replay the event sequence, shrink it and check the resulting read/write history for linearizability.

### [Ledger Engine](https://github.com/ulekarsiddhant0-boop/ledger-engine) · Go and PostgreSQL

**What happens when thousands of transfers hit the same account?** I built a double-entry ledger to compare ordered row locks, serializable retries, group commit and account splitting under the same synthetic workloads. [Explore the benchmark matrix](https://github.com/ulekarsiddhant0-boop/ledger-engine/blob/main/benchmarks/matrix.json)

### [InfraPilot AI](https://github.com/ulekarsiddhant0-boop/InfraPilot-AI) · Incident investigation

**Which signal explains an outage?** InfraPilot ranks possible causes, shows the supporting telemetry and checks recovery after a human approves a sandbox action. In an offline evaluation, it ranked the correct cause first in **138 of 144 synthetic incidents**, compared with **72 of 144** for the baseline. [Read the experiment](https://github.com/ulekarsiddhant0-boop/InfraPilot-AI/blob/main/docs/investigation-benchmark.md)

## Open source

- **Apache Beam** · [Java CombineWithContext example and tests](https://github.com/apache/beam/pull/42358) demonstrate how a side input changes which values count toward a sum.
- **Apache Airflow** · Improved [syntax highlighting](https://github.com/apache/airflow-site/pull/1421) and [dark-mode visibility](https://github.com/apache/airflow-site/pull/1367) on the project website.
- **INCF** · Fixed the [Windows environment setup instructions](https://github.com/INCF/knowledge-space-agent/pull/66) for KnowledgeSpace Agent.

<details>
<summary><strong>More projects · simulations, backend systems and AI tools</strong></summary>

| Project | What I built |
| --- | --- |
| [Spatial Partitioning Engine](https://github.com/ulekarsiddhant0-boop/spatial-partitioning-engine) | A C++17 and Raylib simulation comparing quadtree collision checks with all-pairs detection. |
| [Flash Sale Engine](https://github.com/ulekarsiddhant0-boop/flash-sale-engine) | A Redis-backed order queue that handles concurrent attempts to buy limited stock. |
| [PayOps AI](https://github.com/ulekarsiddhant0-boop/payops-ai) | A reconciliation tool that traces discrepancies across payment, settlement and ledger records. |
| [HireLens AI](https://github.com/ulekarsiddhant0-boop/HireLens-AI) | A practice workspace that connects interview feedback to excerpts from the candidate’s answer. |
| [PlantMind AI](https://github.com/ulekarsiddhant0-boop/plantmind-ai) | A search assistant for industrial knowledge built with Streamlit and Gemini. |

</details>
