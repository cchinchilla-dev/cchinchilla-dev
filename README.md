<h1 align="center">Carlos Chinchilla Corbacho</h1>

<p align="center">
  <sub>SENIOR MACHINE LEARNING ENGINEER · PHD CANDIDATE ON TESTING LLM AGENTS</sub>
</p>

<p align="center">
  <a href="https://cchinchilla.dev">cchinchilla.dev</a> ·
  <a href="https://orcid.org/0009-0001-4495-8179">ORCID</a> ·
  <a href="https://scholar.google.com/citations?user=5lYczd4AAAAJ">Scholar</a> ·
  <a href="https://www.linkedin.com/in/cchinchilla/">LinkedIn</a> ·
  <a href="https://huggingface.co/cchinchilla-dev">Hugging Face</a> ·
  <a href="https://substack.com/@cchinchilla">Substack</a>
</p>

---

<sub>BACKGROUND</sub>

PhD candidate at the University of Salamanca, researching the testing of
LLM-based and multi-agent systems. Senior machine learning engineer in
industry. *Trust, but Trace* covers the engineering side of that work: what
survives between research papers and production systems.

<sub>PROJECTS</sub>

#### Open-source tools

<sub>For evaluating and orchestrating ML systems, and the tooling around the work.</sub>

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/cchinchilla-dev/agentanvil">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchinchilla-dev/agentanvil/main/docs/images/header_dark.svg#svgView(viewBox(20%2C20%2C715%2C160))">
    <img src="https://raw.githubusercontent.com/cchinchilla-dev/agentanvil/main/docs/images/header_light.svg#svgView(viewBox(20%2C20%2C715%2C160))" alt="agentanvil" height="40">
  </picture>
</a>

`v0.1.1`&nbsp; `pip install agentanvil`

Contract-based testing for LLM agents, with deterministic record and replay. Early alpha.

</td>
<td width="50%" valign="top">

<a href="https://github.com/cchinchilla-dev/agentloom">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchinchilla-dev/agentloom/main/docs/images/header_dark.svg#svgView(viewBox(20%2C20%2C727%2C160))">
    <img src="https://raw.githubusercontent.com/cchinchilla-dev/agentloom/main/docs/images/header_light.svg#svgView(viewBox(20%2C20%2C727%2C160))" alt="agentloom" height="40">
  </picture>
</a>

`v0.5.1`&nbsp; `pip install agentloom`

Deterministic LLM workflow orchestration. You define the execution graph; the model only fills in content.

</td>
</tr>
</table>

<table>
<thead><tr><th></th><th><img src="https://raw.githubusercontent.com/cchinchilla-dev/cchinchilla-dev/main/assets/spacer.svg" width="1000" alt="" align="left"></th><th></th></tr></thead>
<tbody>
<tr><td><code>2026</code></td><td width="100%"><b><a href="https://github.com/cchinchilla-dev/swiftbar-devkit">swiftbar-devkit</a></b> — four macOS menu bar tools. No daemon, no telemetry, one config file.</td><td><code>Alpha</code></td></tr>
<tr><td><code>2024</code></td><td width="100%"><b><a href="https://github.com/cchinchilla-dev/vocal-biomarkers-ml">vocal-biomarkers-ml</a></b> — reproducible ML pipeline for respiratory-disease detection from voice.</td><td><code>Archived</code></td></tr>
</tbody>
</table>

<sub>OPEN SOURCE</sub>

#### Contributions

<sub>Patches, primitives, and bug reports across the agent-tooling ecosystem.</sub>

| | | |
|---|---|---|
| `2026` | **[a2aproject/a2a-python](https://github.com/a2aproject/a2a-python)** — standardised async client lifecycle and a JSON canonicalisation fix (RFC 8785) for cryptographic signatures, in its 1.0 release; later, server fixes for leaked task queues and the cluster task store. | `Contributor` |
| `2026` | **[a2aproject/a2a-go](https://github.com/a2aproject/a2a-go)** — REST streaming error alignment with JSON-RPC and gRPC, executable documentation validated by `go test`, service-parameter, artifact-recovery and REST push-config fixes shipped in v2.8.0 and v2.9.0. | `Contributor` |
| `2026` | **[i-am-bee/beeai-framework](https://github.com/i-am-bee/beeai-framework)** — migration of its Python and TypeScript A2A adapters to the A2A SDKs 1.x, with 0.3 clients still supported; per-task cancellation in the A2A server for blocking and streaming clients; agent cloning that keeps the client configuration; an MCP server fix for required prompt arguments. | `Contributor` |
| `2026` | **[open-telemetry/semantic-conventions-conformance](https://github.com/open-telemetry/semantic-conventions-conformance)** — A2A support in the GenAI conformance runner, and the first scenarios for the A2A Python SDK's OpenTelemetry plugin: messages, streaming, task retrieval and errors. | `Contributor` |
| `2026` | **[open-telemetry/opentelemetry-python-genai](https://github.com/open-telemetry/opentelemetry-python-genai)** — token usage on smolagents agent spans in the Python GenAI instrumentations, summed over the steps of each run. | `Contributor` |

<sub>PUBLICATIONS</sub>

#### Peer-reviewed work

<sub>Information and Software Technology, Batteries, IEEE Access, and a Springer chapter. Full record on <a href="https://orcid.org/0009-0001-4495-8179">ORCID</a>.</sub>

| | | |
|---|---|---|
| `2026` | [Production-Oriented Evaluation and Testing of LLM-Based Agents: A Systematic Literature Review](https://doi.org/10.1016/j.infsof.2026.108390)<br><sub>Information and Software Technology</sub> | `Paper` |
| `2025` | [Advanced Machine Learning and Deep Learning Approaches for Estimating the Remaining Life of EV Batteries — A Review](https://doi.org/10.3390/batteries11010017)<br><sub>Batteries</sub> | `Paper` |
| `2024` | [Application of Machine Learning Techniques for the Characterization and Early Diagnosis of Respiratory Diseases such as COVID-19](https://doi.org/10.1109/ACCESS.2024.3487773)<br><sub>IEEE Access</sub> | `Paper` |
| `2024` | [From Waste to Wealth: Circular Economy Approaches for Recycled EV Batteries in Energy Storage](https://doi.org/10.1007/978-3-031-66635-3_32)<br><sub>New Trends in Disruptive Technologies, Tech Ethics, and Artificial Intelligence</sub> | `Chapter` |
| `2024` | [Automated Identification of Cylindrical Cells for Enhanced State of Health Assessment in Lithium-Ion Battery Reuse](https://doi.org/10.3390/batteries10090299)<br><sub>Batteries</sub> | `Paper` |
