---
name: quantum-cryptography-syntax
description: Use when Copilot edits or reviews this repository's QDK syntax-only consumer configuration, or explains its Q# validation scope and evidence.
---

# Quantum cryptography syntax consumer

Use this skill in `photon-atom-bot/quantum-cryptography-syntax`, an individual consumer of the owner's reusable `quantum-cryptography-syntax` validator. The README identifies the target as `WINDOWS-AI-QUANTUM-AGENT/ALGORITHMS/cryptography/QuantumCrypto.qs`, pinned at `bf25df1e61db9e29b8a08de8ca78ecb061bc93a9`. It describes an isolated QDK load/compile check for Q# syntax only. The named npm package is `@alexandrepedrosaai/quantum-cryptography-syntax`; do not infer its APIs or invocation from its name.

## Workflow

1. Read the README and inspect only the relevant current consumer configuration before changing it. Treat README statements about planned checks, references, and release readiness as claims to verify against current files, not proof that a check has run or a release is available.
2. Keep changes limited to consuming/configuring the validator and accurately documenting its check. Do not rewrite the upstream cryptography algorithm or invent package commands, options, workflow behavior, or validator guarantees.
3. Preserve the distinction in the README between its pinned upstream source commit and the provisional `@main` reference. Do not silently change a pin, claim the updated suite or its 15 IDs are published, or dispatch Actions without an explicit request. The README says the caller is restricted to `workflow_dispatch`; confirm current configuration before relying on that statement.
4. Verify conservatively: review the diff and static configuration for syntax, paths, references, and unintended changes. Run only a documented, available syntax/load/compile check in an isolated project. If no such check is available or the required suite version is not published, report that limitation rather than substituting an undocumented command.
5. Report the files and exact checks performed, their observed result, and any assumptions or blockers. Label unrun or planned checks as such.

## Boundaries

A successful syntax check establishes neither execution correctness nor cryptographic security, quantum outcomes, Azure Quantum compatibility, QPU readiness, or hardware behavior. Do not execute Q# operations or describe the check as runtime/hardware validation. This repository is a syntax-check consumer, not evidence that the broader modules have passed Actions.

For a request to benchmark or assess performance, first clarify scope; avoid expensive, long-running, or hardware-affecting workloads unless the user explicitly asks for them. Report syntax/static evidence separately from any performance evidence.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
