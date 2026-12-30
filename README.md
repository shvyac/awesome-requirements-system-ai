# Awesome Requirements AI

English | [日本語](README.ja.md)

Curated list of open-source tools for managing **hierarchical requirement trees** at the level of a **whole vehicle** or a **whole company IT system**, for **updating the tree after development is finished** (as-built sync, baselines, traceability), and for doing this work **with AI** (LLMs, agents, MCP).

Badges show GitHub stats — ⭐ stars, latest release date (YYYY/MM/DD) and last commit — refreshed daily by [shvyac/b](https://github.com/shvyac/b).

## Contents

- [Requirements as Code (text + Git)](#requirements-as-code-text--git)
- [Requirements Editors / GUI](#requirements-editors--gui)
- [MBSE: Whole Vehicle / System Models](#mbse-whole-vehicle--system-models)
- [Capella x StrictDoc Connection](#capella-x-strictdoc-connection)
- [EA: Whole Company IT](#ea-whole-company-it)
- [Traceability](#traceability)
- [Commercial Tools and Their GitHub Integrations](#commercial-tools-and-their-github-integrations)
- [AI for Requirements](#ai-for-requirements)
- [Related Lists](#related-lists)
- [Suggested Combinations](#suggested-combinations)
- [shvyac's awesome lists](#shvyacs-awesome-lists)

## Requirements as Code (text + Git)

- [doorstop-dev/doorstop](https://github.com/doorstop-dev/doorstop) ![](https://shvyac.github.io/b/doorstop-dev/doorstop.svg) - Requirements management using version control; parent/child links between documents form the tree.
- [strictdoc-project/strictdoc](https://github.com/strictdoc-project/strictdoc) ![](https://shvyac.github.io/b/strictdoc-project/strictdoc.svg) - Technical documentation and requirements management with a web UI for editing hierarchies.
- [florath/rmtoo](https://github.com/florath/rmtoo) ![](https://shvyac.github.io/b/florath/rmtoo.svg) - Free and open-source requirements management tool (Python); requirements in plain text files, dependency/traceability checks, LaTeX/PDF/HTML output.
- [useblocks/sphinx-needs](https://github.com/useblocks/sphinx-needs) ![](https://shvyac.github.io/b/useblocks/sphinx-needs.svg) - Needs/requirements in Sphinx; used in ISO 26262 style projects.
- [bmw-software-engineering/trlc](https://github.com/bmw-software-engineering/trlc) ![](https://shvyac.github.io/b/bmw-software-engineering/trlc.svg) - "Treat Requirements Like Code" from BMW; checks structure changes statically.
- [duncan-m/auto-story-map](https://github.com/duncan-m/auto-story-map) ![](https://shvyac.github.io/b/duncan-m/auto-story-map.svg) - User story map (activities, steps and stories, sliced into releases) kept as a schema-validated YAML file in Git (TypeScript); links each story to the PRs, commits and tagged tests behind it, with a CLI and MCP server for AI agents to read, validate and edit the map.

## Requirements Editors / GUI

- [sevendays/doorhole](https://github.com/sevendays/doorhole) ![](https://shvyac.github.io/b/sevendays/doorhole.svg) - Graphical requirements editor for Doorstop.
- [shuart/ephemeris](https://github.com/shuart/ephemeris) ![](https://shvyac.github.io/b/shuart/ephemeris.svg) - Systems engineering and requirements management app (JavaScript).
- [osrmt/osrmt](https://github.com/osrmt/osrmt) ![](https://shvyac.github.io/b/osrmt/osrmt.svg) - Open Source Requirements Management Tool (Java).

## MBSE: Whole Vehicle / System Models

- [dbinfrago/py-capellambse](https://github.com/dbinfrago/py-capellambse) ![](https://shvyac.github.io/b/dbinfrago/py-capellambse.svg) - Headless Python access to Capella models; script bulk updates after development.
- [Systems-Modeling/SysML-v2-Release](https://github.com/Systems-Modeling/SysML-v2-Release) ![](https://shvyac.github.io/b/Systems-Modeling/SysML-v2-Release.svg) - SysML v2 specification releases.
- [Systems-Modeling/SysML-v2-API-Services](https://github.com/Systems-Modeling/SysML-v2-API-Services) ![](https://shvyac.github.io/b/Systems-Modeling/SysML-v2-API-Services.svg) - REST API to read and update SysML v2 models.
- [Open-MBEE/exec-cameo-mdk](https://github.com/Open-MBEE/exec-cameo-mdk) ![](https://shvyac.github.io/b/Open-MBEE/exec-cameo-mdk.svg) - Cameo plugin for model sync (MMS) and document generation.
- [gaphor/gaphor](https://github.com/gaphor/gaphor) ![](https://shvyac.github.io/b/gaphor/gaphor.svg) - Simple SysML/UML modeling tool.
- [eclipse-syson/syson](https://github.com/eclipse-syson/syson) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/eclipse-syson/syson.svg) - Eclipse SysON: open-source, web-based graphical modeler for SysML v2 (Obeo / Eclipse Foundation).
- [Systems-Modeling/SysML-v2-Pilot-Implementation](https://github.com/Systems-Modeling/SysML-v2-Pilot-Implementation) ![](https://shvyac.github.io/b/Systems-Modeling/SysML-v2-Pilot-Implementation.svg) - Pilot implementation of the SysML v2 textual notation and visualization (Eclipse plugin, Jupyter kernel, PlantUML); released monthly alongside the specification.
- [Open-MBEE/OpenSysML](https://github.com/Open-MBEE/OpenSysML) ![](https://shvyac.github.io/b/Open-MBEE/OpenSysML.svg) - Open-source SysML v2 / KerML 1.1 runtime and development kit in Go: CLI, language server, gRPC, Jupyter kernel and an MCP server (sysml-mcp).
- [airbus/apollo-11-sysml-v2](https://github.com/airbus/apollo-11-sysml-v2) ![](https://shvyac.github.io/b/airbus/apollo-11-sysml-v2.svg) - SysML v2 model of the whole Apollo 11 mission published by Airbus; a worked example of a complete system model.

## Capella x StrictDoc Connection

How to connect a requirement tree (StrictDoc) with a system architecture model (Eclipse Capella).

**Pattern (as shown by the pilots below)**

```text
StrictDoc (.sdoc, canonical requirements, in Git)
   -> ReqIF 1.0 export (native StrictDoc export)
   -> Eclipse Capella + Requirements Viewpoint (manual ReqIF import / Diff-Merge)

Requirement <-> architecture links: kept outside both tools in trace-links.yaml (by MID and UUID)
Capella model read access: py-capellambse (read-only)
```

- Keep the requirement tree in `.sdoc` as the single source of truth; re-export ReqIF after every change.
- Version the exchange (e.g. `v1` / `v2` Git tags) and compare ReqIF snapshots by `SPEC-OBJECT/@IDENTIFIER` (UID) to see what changed.
- Do not write to Capella files from the requirement side; read the model through py-capellambse.

**Pilot repositories (early stage, 0 stars at time of writing)**

- [dechernov-stack/reqpilot-sc](https://github.com/dechernov-stack/reqpilot-sc) ![](https://shvyac.github.io/b/dechernov-stack/reqpilot-sc.svg) - StrictDoc 0.29.0 -> ReqIF 1.0 -> Capella 7.1.0 (Requirements Viewpoint 0.14.0) interoperability pilot; includes v1/v2 ReqIF snapshots and comparison by UID.
- [dechernov-stack/reqpilot-workbench](https://github.com/dechernov-stack/reqpilot-workbench) ![](https://shvyac.github.io/b/dechernov-stack/reqpilot-workbench.svg) - Local web workbench over StrictDoc and Capella: requirement CRUD, architecture tree, traceability graph, coverage matrices, impact analysis.

**Known limitations reported by the pilots**

- The real Capella import test was **not executed** in either pilot (no Capella GUI/model on the build machine); only a fixture was used.
- StrictDoc 0.29.0 native ReqIF export wrote literal `\uXXXX` sequences for Cyrillic text; non-ASCII text (e.g. Japanese) may need checking before import. Not verified for Japanese.
- StrictDoc 0.29.0 and capellambse 0.8.0 need incompatible `python-datauri` versions, so the workbench uses two separate virtual environments.

## EA: Whole Company IT

- [finos/waltz](https://github.com/finos/waltz) ![](https://shvyac.github.io/b/finos/waltz.svg) - Enterprise information service: applications, data, and organization relationships.
- [vincentmakes/turbo-ea](https://github.com/vincentmakes/turbo-ea) ![](https://shvyac.github.io/b/vincentmakes/turbo-ea.svg) - Enterprise architecture management solution.
- [ModelioOpenSource/Modelio](https://github.com/ModelioOpenSource/Modelio) ![](https://shvyac.github.io/b/ModelioOpenSource/Modelio.svg) - Modeling for ArchiMate, TOGAF, UML, BPMN.
- [tractorjuice/arc-kit](https://github.com/tractorjuice/arc-kit) ![](https://shvyac.github.io/b/tractorjuice/arc-kit.svg) - Architecture governance with requirements and traceability using AI coding assistants.

## Traceability

- [itsallcode/openfasttrace](https://github.com/itsallcode/openfasttrace) ![](https://shvyac.github.io/b/itsallcode/openfasttrace.svg) - Requirement tracing suite.
- [goeb/reqflow](https://github.com/goeb/reqflow) ![](https://shvyac.github.io/b/goeb/reqflow.svg) - Requirement traceability tool (C++).
- [elisa-tech/BASIL](https://github.com/elisa-tech/BASIL) ![](https://shvyac.github.io/b/elisa-tech/BASIL.svg) - Software quality management with requirement traceability.
- [reqstool/reqstool-client](https://github.com/reqstool/reqstool-client) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/reqstool/reqstool-client.svg) - Manages requirements with their software verification cases (tests) and results; includes an MCP server so AI agents can query requirements and traceability status.

## Commercial Tools and Their GitHub Integrations

The tools below are commercial (not open source), so they are not listed as main entries. Only integration repositories found on GitHub are listed. IBM DOORS Next, ReqView and Cradle have no official repository that I could confirm.

- [valispace/ValispacePythonAPI](https://github.com/valispace/ValispacePythonAPI) ![](https://shvyac.github.io/b/valispace/ValispacePythonAPI.svg) - Python API for Valispace (requirements and systems engineering).
- [valispace/ValispaceExcelPlugin](https://github.com/valispace/ValispaceExcelPlugin) ![](https://shvyac.github.io/b/valispace/ValispaceExcelPlugin.svg) - Valispace Excel plugin.
- [Kio-pon/innoslate-mcp](https://github.com/Kio-pon/innoslate-mcp) ![](https://shvyac.github.io/b/Kio-pon/innoslate-mcp.svg) - MCP server that lets an AI assistant read and fill an Innoslate project through your own logged-in browser (unofficial, early stage).
- [FrancoisMalan/innoslate-xml-parser](https://github.com/FrancoisMalan/innoslate-xml-parser) ![](https://shvyac.github.io/b/FrancoisMalan/innoslate-xml-parser.svg) - Parses an Innoslate project's exported XML file into custom CSV files (old, 2019).

## AI for Requirements

Most entries below are young projects with few stars; check maturity before relying on them. Descriptions are taken from each repository's GitHub description.

### Agent skills and spec-driven development

- [Agile-V/agile_v_skills](https://github.com/Agile-V/agile_v_skills) ![](https://shvyac.github.io/b/Agile-V/agile_v_skills.svg) - Agent Skills for traceable requirements, independent verification, human approval gates, and auditable AI-assisted engineering (Claude Code, Cursor, VS Code, GitHub Copilot).
- [sudokar/openspec-plus](https://github.com/sudokar/openspec-plus) ![](https://shvyac.github.io/b/sudokar/openspec-plus.svg) - Agentic skills that extend OpenSpec spec-driven development: discovery, requirements, design decisions, execution planning.
- [FredAntB/Spec-Driven-Development](https://github.com/FredAntB/Spec-Driven-Development) ![](https://shvyac.github.io/b/FredAntB/Spec-Driven-Development.svg) - Claude skill that generates requirements.md, design.md and tasks.md before code, plus config files for several AI coding tools.
- [agent-ix/quoin](https://github.com/agent-ix/quoin) ![](https://shvyac.github.io/b/agent-ix/quoin.svg) - Spec-driven development for Claude Code with validated, ISO/IEC/IEEE 29148-aligned specs.
- [muchengracedriver/awesome-requirements-writer](https://github.com/muchengracedriver/awesome-requirements-writer) ![](https://shvyac.github.io/b/muchengracedriver/awesome-requirements-writer.svg) - Turns engineering intent into requirements that can be designed, reviewed, verified, and traced; flags missing inputs instead of inventing thresholds.
- [kj648/requirement-clarifier](https://github.com/kj648/requirement-clarifier) ![](https://shvyac.github.io/b/kj648/requirement-clarifier.svg) - Requirement-engineering workflow that turns ambiguous requirements into verified, traceable specs for AI coding agents.

### LLM-assisted analysis, traceability, and change impact

- [saima-imran/safe-trace-ai](https://github.com/saima-imran/safe-trace-ai) ![](https://shvyac.github.io/b/saima-imran/safe-trace-ai.svg) - Research prototype for AI-assisted safety-requirements change-impact analysis, traceability, and verification-evidence review (Ollama, Streamlit).
- [rtmx-ai/rtmx](https://github.com/rtmx-ai/rtmx) ![](https://shvyac.github.io/b/rtmx-ai/rtmx.svg) - Requirements traceability matrix package for closed-loop product development with agentic AI tools (Go CLI, MCP support).
- [rioffe/speccheck](https://github.com/rioffe/speccheck) ![](https://shvyac.github.io/b/rioffe/speccheck.svg) - For every ID a SPEC.md declares, finds where code and tests cite it and reports one evidence-backed status per ID; optional downgrade-only LLM judge.
- [ahmedsalem84/Req-RAG-LLM](https://github.com/ahmedsalem84/Req-RAG-LLM) ![](https://shvyac.github.io/b/ahmedsalem84/Req-RAG-LLM.svg) - RAG-enhanced LLMs with knowledge-graph construction and traceability optimization for requirements engineering.
- [boxdate/ReqPipeline](https://github.com/boxdate/ReqPipeline) ![](https://shvyac.github.io/b/boxdate/ReqPipeline.svg) - USDM and local-LLM (Ollama) requirements engineering pipeline.

### MCP servers for requirements tools

- [XORwell/jama-cli](https://github.com/XORwell/jama-cli) ![](https://shvyac.github.io/b/XORwell/jama-cli.svg) - Command-line interface for Jama requirements management with MCP server support for AI assistants.
- [arthurfantaci/requirements-advisor](https://github.com/arthurfantaci/requirements-advisor) ![](https://shvyac.github.io/b/arthurfantaci/requirements-advisor.svg) - MCP server providing guidance on requirements management best practices.
- [aminfara/matrix](https://github.com/aminfara/matrix) ![](https://shvyac.github.io/b/aminfara/matrix.svg) - Local, project-scoped requirement-management MCP server for multi-agent, multi-session work.
- [Kio-pon/innoslate-mcp](https://github.com/Kio-pon/innoslate-mcp) ![](https://shvyac.github.io/b/Kio-pon/innoslate-mcp.svg) - MCP server for Innoslate (see the commercial tools section above).

### MBSE with LLM agents

- [cosmindxu/mbse-workflow](https://github.com/cosmindxu/mbse-workflow) ![](https://shvyac.github.io/b/cosmindxu/mbse-workflow.svg) - LLM-agent workflow that authors layered, SysML-like models and gates every step on Sysprose checks.

### Requirements for AI systems themselves

- [responsibleai/ASSERT](https://github.com/responsibleai/ASSERT) ![](https://shvyac.github.io/b/responsibleai/ASSERT.svg) - Requirement-driven evaluation harness for AI agents and LLM applications: generates behavior-specific test cases from requirements.
- [ybeven/4D-ARE](https://github.com/ybeven/4D-ARE) ![](https://shvyac.github.io/b/ybeven/4D-ARE.svg) - Attribution-driven requirements-engineering framework for LLM agents.

### Suggested AI-assisted update loop (not a tool, a workflow idea)

1. After development, collect what changed (diff, as-built model, test results).
2. Let an LLM propose changes to the requirement tree and trace links, with change-impact analysis.
3. A human reviews and approves; the tree stays in Git (`.sdoc` / Doorstop) so every change is a reviewable diff.
4. Re-export (ReqIF) and re-check traceability.

## Related Lists

- [jgsystemsconsulting/awesome-requirements-engineering](https://github.com/jgsystemsconsulting/awesome-requirements-engineering) ![](https://shvyac.github.io/b/jgsystemsconsulting/awesome-requirements-engineering.svg) - Requirements engineering resources: standards, methods, interchange formats, tools, books, community.
- [ishandutta2007/Awesome-Engineering-Requirements-Management](https://github.com/ishandutta2007/Awesome-Engineering-Requirements-Management) ![](https://shvyac.github.io/b/ishandutta2007/Awesome-Engineering-Requirements-Management.svg) - Open-source engineering requirements management tools.

## Suggested Combinations

| Scope | Top-level model | Requirement tree | After development |
|---|---|---|---|
| Whole vehicle | Capella or SysML v2 | StrictDoc / Doorstop | Script updates via py-capellambse / SysML v2 API; Capella x StrictDoc via ReqIF (see above) |
| Whole company IT | waltz / turbo-ea | StrictDoc | Re-sync baselines in Git, trace with OpenFastTrace |
| Either, with AI | as above | as above | LLM proposes tree changes and impact; human approves in Git (see AI section) |

## Contributing

Pull requests are welcome. Add one entry per line with a short description.

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
