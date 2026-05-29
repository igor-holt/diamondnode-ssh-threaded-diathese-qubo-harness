# diamondnode-ssh-threaded-diathese-qubo-harness

**Candidate 3 (SSH threading specialist)** of ag-15 Hermes-Openclaw diamondNode G5+ swarm.

## Summary
- Unique focus: Multiple concurrent SSH BatchMode sessions for real-time parallel diathese inference generation, QUBO formulation (from live Yennefer/Cortex + nvidia-smi), high-freq logging, and inference on real GTX 1650 (Q4_K_M, native CUDA build).
- Harness: diathese_to_qubo.py (standalone QUBO from diathese vector) + threaded_diathese_workflow.sh (orchestrates 4+ parallel SSH threads).
- Real run 2026-05-29: 41 high-freq QUBO records (0.4s), 5Hz nvsmi monitor in parallel, inference thread. Full SSH provenance in logs.
- Evidence SHA (key JSONL): ed3cc48e42524ff44692a2e80ccbc1dbe9160c8405b12b4d89076102ce15e98b
- Directly resolves: G6 (real QUBO artifacts), G7 (live eta_thermo from hardware), supports G1/G2.
- Ingested to ag-15/blocker_ledger, run_manifest (new phase), simulation_evidence/real_target_c3_*.

Full scripts + 90KB logs + driver updates in workspace (diamondnode-ops/, ag-15/). Repo contains harness + this evidence for publication hardware testing.

Repro: See threaded script. All real hardware, no fab.

https://github.com/igor-holt/ag-15 (parent)
https://github.com/igor-holt/diamondnode-ssh-threaded-diathese-qubo-harness (this dedicated pub repo)

(Real evidence from active SSH sessions on physical diamondnode GTX 1650.)