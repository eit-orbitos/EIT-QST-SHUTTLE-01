# EIT-QST-SHUTTLE-01

External qubit-shuttling reproducibility benchmark for K2 and Paper 4, version 0.1. EIT Networks LLC, 6 December 2026.

The independent replay reproduces all eight published fixed-target Bell-state fidelities to the displayed precision. The report documents a covariance-versus-standard-error issue for the shuttling decay and two issues in the Figure 4 analysis code. It also records which results reproduce and the limits of the replay.

- [Computational audit (PDF)](EIT_QST_Shuttle_Audit_v0.1.pdf)
- [Benchmark, source inventory, code, fixtures and replay receipts (ZIP)](EIT_QST_Shuttle_Benchmark_v0.1.zip)
- [SHA-256 checksums](EIT_QST_Shuttle_v0.1.sha256)

Verify the downloaded PDF and ZIP in the same directory as the checksum file. Run `sha256sum -c EIT_QST_Shuttle_v0.1.sha256`. The ZIP contains the replay instructions in `benchmark/README.md`.

Original study: [Ademi, Bassi, Yu et al.](https://doi.org/10.1038/s41565-026-02319-6). Source dataset and scripts: [Bassi, Ademi, Yu et al., version 2](https://doi.org/10.4121/1a4557e5-d9cd-4727-a8ab-ed9df7c790f6.v2). Attribution and source licensing are recorded in the benchmark. This case evaluates the external study. K2 Core and the Paper 4 evaluator were not run.
