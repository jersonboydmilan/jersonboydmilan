<div align="center">

# Jerson Boyd Milan

**AI systems, autonomous agents, and Physical AI — local-first, practical intelligence.**

[![Website](https://img.shields.io/badge/jersonboydmilan.com-000000?style=flat&logo=googlechrome&logoColor=white)](https://www.jersonboydmilan.com)
[![CUDA-Q contributor](https://img.shields.io/badge/NVIDIA_CUDA--Q-contributor-76B900?style=flat&logo=nvidia&logoColor=white)](https://github.com/NVIDIA/cuda-quantum/pulls?q=author%3Ajersonboydmilan+is%3Amerged)
[![Merged upstream](https://img.shields.io/badge/merged_upstream-PRs-8250df?style=flat&logo=github&logoColor=white)](https://github.com/pulls?q=author%3Ajersonboydmilan+is%3Apr+is%3Amerged+-user%3Ajersonboydmilan)

</div>

I build agent systems that can act with real capability **without** handing the agent, or an attacker who compromises it, unrestricted power. Most of my time goes into authority and safety architecture for autonomous agents, and into upstream fixes for the open-source tools I build on.

### Merged upstream

- **NVIDIA CUDA-Q** · [#5459](https://github.com/NVIDIA/cuda-quantum/pull/5459): documented `exp_pauli`, `givens_rotation` and `fermionic_swap`, and fixed a sign error in the `applyExpPauli` doc comment that every simulator backend inherits. Verified numerically against the gate sequences CUDA-Q executes.
- **NVIDIA CUDA-Q** · [#5609](https://github.com/NVIDIA/cuda-quantum/pull/5609): documented how custom operations take `qvector` targets in Python vs C++. Its review led CUDA-Q's architect to state the language's operation-overload rules (later applied in #5652).
- **NVIDIA CDF Simulation** · [#8](https://github.com/NVIDIA/cdf-simulation/pull/8): Surface Evolver tests now skip, instead of erroring, when the solver is registered but its binary is missing. Verified with the repo's own CI runner and skip policy.
- **AgentKit** · [#71](https://github.com/orka-agents/agentkit/pull/71): `x-`/`X-` extension fields in the Agentkitfile, so values can be defined once and reused through YAML anchors.

Filed at the CUDA-Q architect's request: Python bridge bugs [#5646](https://github.com/NVIDIA/cuda-quantum/issues/5646) and [#5647](https://github.com/NVIDIA/cuda-quantum/issues/5647). #5647 is now fixed on `main`; the fix for #5646 is [#5649](https://github.com/NVIDIA/cuda-quantum/pull/5649), in review.

Every CUDA-Q contribution is written up in **[QUANTUM-CUDA](https://github.com/jersonboydmilan/QUANTUM-CUDA)**, with the verification scripts and patches needed to rerun it against the real `cudaq` runtime.

---

### Featured projects

<table>
<tr>
<td colspan="2" valign="top">

**[secondmove](https://github.com/jersonboydmilan/secondmove)**<br>
How much attack budget does a prompt-injection defense really buy once the attacker adapts? A local, reproducible arena: sandboxed tool-using agents, static and adaptive attackers (blackbox and defense-aware), six defenses against an undefended baseline, and a per-episode canary that must actually reach an attacker sink to count. No LLM judge. The first leaderboard (`qwen2.5`, `qwen3:8b`) is about halfway through; results go up once the full run completes.<br>
<sub>Python · Ollama · prompt injection · adaptive attacks</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[Sentinel](https://github.com/jersonboydmilan/Sentinel)**<br>
An authority-attenuating immune architecture for AI agents. Detects and contains compromised agents without giving defenders unrestricted authority.<br>
<sub>Python · agent security</sub>

</td>
<td width="50%" valign="top">

**[Capgate](https://github.com/jersonboydmilan/Capgate)**<br>
A runtime authority boundary for autonomous agents: the agent proposes, the harness authorizes, the executor acts. Deny-by-default policy, non-transitive delegation, tamper-evident audit.<br>
<sub>Python · MCP gateway · isolation</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[Agent-Skills-Compendium](https://github.com/jersonboydmilan/Agent-Skills-Compendium)**<br>
An open registry of fully specified AI agent skills, with taxonomy, canonical schema, composer, governance model, and a fleet runner.<br>
<sub>TypeScript · multi-agent systems</sub>

</td>
<td width="50%" valign="top">

**[QAI Exchange](https://github.com/jersonboydmilan/qai-exchange)**<br>
Open research on verifiable delegated computation across classical, AI and quantum services, expressed as a profile of in-toto/SLSA, IETF RATS and SCITT. Safety properties model-checked in TLA+ against a malicious executor (small bounds); 7 of 7 mutants caught. Phase 0: nothing merged yet, an overlay prototype in [review](https://github.com/jersonboydmilan/qai-exchange/pull/9); independent review wanted.<br>
<sub>TLA+ · CDDL · supply-chain security</sub>

</td>
</tr>
</table>

<sub>Also: <a href="https://github.com/jersonboydmilan/Riemann-Hypothesis-On-the-Number-of-Primes-Less-Than-a-Given-Magnitude-">weil-harness</a>, a validated high-precision implementation of the Weil explicit formula that records four numerical findings which turned out to be artifacts. It makes no claim about the Riemann Hypothesis.</sub>

---

### In review

| Project | Contribution | Status |
| :--- | :--- | :--- |
| **[NVIDIA CUDA-Q](https://github.com/NVIDIA/cuda-quantum)** | Fixed the custom `KrausChannel` example under `cudaq.apply_noise`, which crashes as printed | [![#5608](https://img.shields.io/github/pulls/detail/state/NVIDIA/cuda-quantum/5608?label=%235608)](https://github.com/NVIDIA/cuda-quantum/pull/5608) |
| | Made the Observe examples on "Executing Kernels" runnable on their own | [![#5655](https://img.shields.io/github/pulls/detail/state/NVIDIA/cuda-quantum/5655?label=%235655)](https://github.com/NVIDIA/cuda-quantum/pull/5655) |
| | "Building Kernels" shows the state each example prepares instead of a bare call | [![#5658](https://img.shields.io/github/pulls/detail/state/NVIDIA/cuda-quantum/5658?label=%235658)](https://github.com/NVIDIA/cuda-quantum/pull/5658) |
| | Single-target broadcast for custom operations, plain and adjoint, under rules confirmed by CUDA-Q's architect; verified on the real runtime | [![#5649](https://img.shields.io/github/pulls/detail/state/NVIDIA/cuda-quantum/5649?label=%235649)](https://github.com/NVIDIA/cuda-quantum/pull/5649) |
| **[AgentKit](https://github.com/orka-agents/agentkit)** | Every Agentkitfile validation error names its file and line, with a BuildKit source snippet; all review findings addressed and the latest maintainer review passed | [![#75](https://img.shields.io/github/pulls/detail/state/orka-agents/agentkit/75?label=%2375)](https://github.com/orka-agents/agentkit/pull/75) |
| **[Microsoft Agent Governance Toolkit](https://github.com/microsoft/agent-governance-toolkit)** | A 240-scenario red-team measurement suite, being reworked onto AGT's own detectors; acceptance criteria awaiting maintainer confirmation | [![#4346](https://img.shields.io/github/pulls/detail/state/microsoft/agent-governance-toolkit/4346?label=%234346)](https://github.com/microsoft/agent-governance-toolkit/pull/4346) |
| **[guardrail](https://github.com/FvdHMBAI/guardrail)** | `docker_container_guard`: blocks `docker run`/`create` flags that break container isolation | [![#52](https://img.shields.io/github/pulls/detail/state/FvdHMBAI/guardrail/52?label=%2352)](https://github.com/FvdHMBAI/guardrail/pull/52) |
| **[RepoLens](https://github.com/deswanth12/repolens)** | A `--schema` flag exporting the JSON Schema of the machine-readable report | [![#5](https://img.shields.io/github/pulls/detail/state/deswanth12/repolens/5?label=%235)](https://github.com/deswanth12/repolens/pull/5) |

---

### How I work

- **Verify, don't transcribe.** Every claim in a PR is checked against what the code actually does, using the real runtime, a reproducer, or a numerical check, and the script goes into the repo.
- **Small, reviewable changes.** One concern per PR, history traced through the linked issues, and open questions left to the maintainers instead of settled unilaterally.
- **Honest scope.** What I couldn't verify is stated in the PR, not glossed over.

### Now

- Measuring **prompt-injection defenses under adaptive attack** with [secondmove](https://github.com/jersonboydmilan/secondmove): a canary is the ground truth, not an LLM judge.
- Designing **authority boundaries** for agents: deny-by-default policy, non-transitive delegation, tamper-evident audit.
- Researching **verifiable delegated computation**: evidence a third party can check offline, without trusting the operator.
- Contributing to **NVIDIA CUDA-Q**: docs and Python bridge fixes, each verified against the real runtime.
- Exploring **Physical AI** data pipelines and agent tooling.

`Agent authority & permission boundaries` · `Prompt-injection evaluation` · `Verifiable computation` · `Multi-agent governance` · `Skill composition` · `Physical AI` · `Local-first AI`

---

<div align="center">
<sub><a href="https://www.jersonboydmilan.com">jersonboydmilan.com</a></sub>
</div>
