# Awesome Requirements AI

English | [日本語](README.ja.md)

Curated list of open-source tools for managing **hierarchical requirement trees** at the level of a **whole vehicle** or a **whole company IT system**, for **updating the tree after development is finished** (as-built sync, baselines, traceability), and for doing this work **with AI** (LLMs, agents, MCP).

⭐ badges show live GitHub star counts (via shields.io); release badges show the date of the latest GitHub release (YYYY/MM/DD, as of the last refresh); last-commit badges show live commit activity (via shields.io).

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

- [doorstop-dev/doorstop](https://github.com/doorstop-dev/doorstop) ![GitHub stars](https://img.shields.io/github/stars/doorstop-dev/doorstop?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F07%2F10-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/doorstop-dev/doorstop?style=flat) - Requirements management using version control; parent/child links between documents form the tree.
- [strictdoc-project/strictdoc](https://github.com/strictdoc-project/strictdoc) ![GitHub stars](https://img.shields.io/github/stars/strictdoc-project/strictdoc?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F11-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/strictdoc-project/strictdoc?style=flat) - Technical documentation and requirements management with a web UI for editing hierarchies.
- [florath/rmtoo](https://github.com/florath/rmtoo) ![GitHub stars](https://img.shields.io/github/stars/florath/rmtoo?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F07%2F16-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/florath/rmtoo?style=flat) - Free and open-source requirements management tool (Python); requirements in plain text files, dependency/traceability checks, LaTeX/PDF/HTML output.
- [useblocks/sphinx-needs](https://github.com/useblocks/sphinx-needs) ![GitHub stars](https://img.shields.io/github/stars/useblocks/sphinx-needs?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F07-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/useblocks/sphinx-needs?style=flat) - Needs/requirements in Sphinx; used in ISO 26262 style projects.
- [bmw-software-engineering/trlc](https://github.com/bmw-software-engineering/trlc) ![GitHub stars](https://img.shields.io/github/stars/bmw-software-engineering/trlc?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F13-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/bmw-software-engineering/trlc?style=flat) - "Treat Requirements Like Code" from BMW; checks structure changes statically.
- [duncan-m/auto-story-map](https://github.com/duncan-m/auto-story-map) ![GitHub stars](https://img.shields.io/github/stars/duncan-m/auto-story-map?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F07-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/duncan-m/auto-story-map?style=flat) - User story map (activities, steps and stories, sliced into releases) kept as a schema-validated YAML file in Git (TypeScript); links each story to the PRs, commits and tagged tests behind it, with a CLI and MCP server for AI agents to read, validate and edit the map.

## Requirements Editors / GUI

- [sevendays/doorhole](https://github.com/sevendays/doorhole) ![GitHub stars](https://img.shields.io/github/stars/sevendays/doorhole?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/sevendays/doorhole?style=flat) - Graphical requirements editor for Doorstop.
- [shuart/ephemeris](https://github.com/shuart/ephemeris) ![GitHub stars](https://img.shields.io/github/stars/shuart/ephemeris?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2020%2F04%2F27-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/shuart/ephemeris?style=flat) - Systems engineering and requirements management app (JavaScript).
- [osrmt/osrmt](https://github.com/osrmt/osrmt) ![GitHub stars](https://img.shields.io/github/stars/osrmt/osrmt?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2019%2F07%2F07-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/osrmt/osrmt?style=flat) - Open Source Requirements Management Tool (Java).

## MBSE: Whole Vehicle / System Models

- [dbinfrago/py-capellambse](https://github.com/dbinfrago/py-capellambse) ![GitHub stars](https://img.shields.io/github/stars/dbinfrago/py-capellambse?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F01%2F20-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/dbinfrago/py-capellambse?style=flat) - Headless Python access to Capella models; script bulk updates after development.
- [Systems-Modeling/SysML-v2-Release](https://github.com/Systems-Modeling/SysML-v2-Release) ![GitHub stars](https://img.shields.io/github/stars/Systems-Modeling/SysML-v2-Release?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F09-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Systems-Modeling/SysML-v2-Release?style=flat) - SysML v2 specification releases.
- [Systems-Modeling/SysML-v2-API-Services](https://github.com/Systems-Modeling/SysML-v2-API-Services) ![GitHub stars](https://img.shields.io/github/stars/Systems-Modeling/SysML-v2-API-Services?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F05%2F14-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Systems-Modeling/SysML-v2-API-Services?style=flat) - REST API to read and update SysML v2 models.
- [Open-MBEE/exec-cameo-mdk](https://github.com/Open-MBEE/exec-cameo-mdk) ![GitHub stars](https://img.shields.io/github/stars/Open-MBEE/exec-cameo-mdk?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F10%2F13-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Open-MBEE/exec-cameo-mdk?style=flat) - Cameo plugin for model sync (MMS) and document generation.
- [gaphor/gaphor](https://github.com/gaphor/gaphor) ![GitHub stars](https://img.shields.io/github/stars/gaphor/gaphor?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F26-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/gaphor/gaphor?style=flat) - Simple SysML/UML modeling tool.
- [eclipse-syson/syson](https://github.com/eclipse-syson/syson) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/eclipse-syson/syson?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F06-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/eclipse-syson/syson?style=flat) - Eclipse SysON: open-source, web-based graphical modeler for SysML v2 (Obeo / Eclipse Foundation).
- [Systems-Modeling/SysML-v2-Pilot-Implementation](https://github.com/Systems-Modeling/SysML-v2-Pilot-Implementation) ![GitHub stars](https://img.shields.io/github/stars/Systems-Modeling/SysML-v2-Pilot-Implementation?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F02-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Systems-Modeling/SysML-v2-Pilot-Implementation?style=flat) - Pilot implementation of the SysML v2 textual notation and visualization (Eclipse plugin, Jupyter kernel, PlantUML); released monthly alongside the specification.
- [Open-MBEE/OpenSysML](https://github.com/Open-MBEE/OpenSysML) ![GitHub stars](https://img.shields.io/github/stars/Open-MBEE/OpenSysML?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F26-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Open-MBEE/OpenSysML?style=flat) - Open-source SysML v2 / KerML 1.1 runtime and development kit in Go: CLI, language server, gRPC, Jupyter kernel and an MCP server (sysml-mcp).
- [airbus/apollo-11-sysml-v2](https://github.com/airbus/apollo-11-sysml-v2) ![GitHub stars](https://img.shields.io/github/stars/airbus/apollo-11-sysml-v2?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F17-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/airbus/apollo-11-sysml-v2?style=flat) - SysML v2 model of the whole Apollo 11 mission published by Airbus; a worked example of a complete system model.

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

- [dechernov-stack/reqpilot-sc](https://github.com/dechernov-stack/reqpilot-sc) ![GitHub stars](https://img.shields.io/github/stars/dechernov-stack/reqpilot-sc?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/dechernov-stack/reqpilot-sc?style=flat) - StrictDoc 0.29.0 -> ReqIF 1.0 -> Capella 7.1.0 (Requirements Viewpoint 0.14.0) interoperability pilot; includes v1/v2 ReqIF snapshots and comparison by UID.
- [dechernov-stack/reqpilot-workbench](https://github.com/dechernov-stack/reqpilot-workbench) ![GitHub stars](https://img.shields.io/github/stars/dechernov-stack/reqpilot-workbench?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/dechernov-stack/reqpilot-workbench?style=flat) - Local web workbench over StrictDoc and Capella: requirement CRUD, architecture tree, traceability graph, coverage matrices, impact analysis.

**Known limitations reported by the pilots**

- The real Capella import test was **not executed** in either pilot (no Capella GUI/model on the build machine); only a fixture was used.
- StrictDoc 0.29.0 native ReqIF export wrote literal `\uXXXX` sequences for Cyrillic text; non-ASCII text (e.g. Japanese) may need checking before import. Not verified for Japanese.
- StrictDoc 0.29.0 and capellambse 0.8.0 need incompatible `python-datauri` versions, so the workbench uses two separate virtual environments.

## EA: Whole Company IT

- [finos/waltz](https://github.com/finos/waltz) ![GitHub stars](https://img.shields.io/github/stars/finos/waltz?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F07%2F14-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/finos/waltz?style=flat) - Enterprise information service: applications, data, and organization relationships.
- [vincentmakes/turbo-ea](https://github.com/vincentmakes/turbo-ea) ![GitHub stars](https://img.shields.io/github/stars/vincentmakes/turbo-ea?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F16-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/vincentmakes/turbo-ea?style=flat) - Enterprise architecture management solution.
- [ModelioOpenSource/Modelio](https://github.com/ModelioOpenSource/Modelio) ![GitHub stars](https://img.shields.io/github/stars/ModelioOpenSource/Modelio?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F08%2F26-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/ModelioOpenSource/Modelio?style=flat) - Modeling for ArchiMate, TOGAF, UML, BPMN.
- [tractorjuice/arc-kit](https://github.com/tractorjuice/arc-kit) ![GitHub stars](https://img.shields.io/github/stars/tractorjuice/arc-kit?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F14-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/tractorjuice/arc-kit?style=flat) - Architecture governance with requirements and traceability using AI coding assistants.

## Traceability

- [itsallcode/openfasttrace](https://github.com/itsallcode/openfasttrace) ![GitHub stars](https://img.shields.io/github/stars/itsallcode/openfasttrace?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F27-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/itsallcode/openfasttrace?style=flat) - Requirement tracing suite.
- [goeb/reqflow](https://github.com/goeb/reqflow) ![GitHub stars](https://img.shields.io/github/stars/goeb/reqflow?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2019%2F03%2F11-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/goeb/reqflow?style=flat) - Requirement traceability tool (C++).
- [elisa-tech/BASIL](https://github.com/elisa-tech/BASIL) ![GitHub stars](https://img.shields.io/github/stars/elisa-tech/BASIL?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F05%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/elisa-tech/BASIL?style=flat) - Software quality management with requirement traceability.
- [reqstool/reqstool-client](https://github.com/reqstool/reqstool-client) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/reqstool/reqstool-client?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F29-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/reqstool/reqstool-client?style=flat) - Manages requirements with their software verification cases (tests) and results; includes an MCP server so AI agents can query requirements and traceability status.

## Commercial Tools and Their GitHub Integrations

The tools below are commercial (not open source), so they are not listed as main entries. Only integration repositories found on GitHub are listed. IBM DOORS Next, ReqView and Cradle have no official repository that I could confirm.

- [valispace/ValispacePythonAPI](https://github.com/valispace/ValispacePythonAPI) ![GitHub stars](https://img.shields.io/github/stars/valispace/ValispacePythonAPI?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/valispace/ValispacePythonAPI?style=flat) - Python API for Valispace (requirements and systems engineering).
- [valispace/ValispaceExcelPlugin](https://github.com/valispace/ValispaceExcelPlugin) ![GitHub stars](https://img.shields.io/github/stars/valispace/ValispaceExcelPlugin?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2024%2F10%2F16-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/valispace/ValispaceExcelPlugin?style=flat) - Valispace Excel plugin.
- [Kio-pon/innoslate-mcp](https://github.com/Kio-pon/innoslate-mcp) ![GitHub stars](https://img.shields.io/github/stars/Kio-pon/innoslate-mcp?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Kio-pon/innoslate-mcp?style=flat) - MCP server that lets an AI assistant read and fill an Innoslate project through your own logged-in browser (unofficial, early stage).
- [FrancoisMalan/innoslate-xml-parser](https://github.com/FrancoisMalan/innoslate-xml-parser) ![GitHub stars](https://img.shields.io/github/stars/FrancoisMalan/innoslate-xml-parser?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/FrancoisMalan/innoslate-xml-parser?style=flat) - Parses an Innoslate project's exported XML file into custom CSV files (old, 2019).

## AI for Requirements

Most entries below are young projects with few stars; check maturity before relying on them. Descriptions are taken from each repository's GitHub description.

### Agent skills and spec-driven development

- [Agile-V/agile_v_skills](https://github.com/Agile-V/agile_v_skills) ![GitHub stars](https://img.shields.io/github/stars/Agile-V/agile_v_skills?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F02-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Agile-V/agile_v_skills?style=flat) - Agent Skills for traceable requirements, independent verification, human approval gates, and auditable AI-assisted engineering (Claude Code, Cursor, VS Code, GitHub Copilot).
- [sudokar/openspec-plus](https://github.com/sudokar/openspec-plus) ![GitHub stars](https://img.shields.io/github/stars/sudokar/openspec-plus?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F03-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/sudokar/openspec-plus?style=flat) - Agentic skills that extend OpenSpec spec-driven development: discovery, requirements, design decisions, execution planning.
- [FredAntB/Spec-Driven-Development](https://github.com/FredAntB/Spec-Driven-Development) ![GitHub stars](https://img.shields.io/github/stars/FredAntB/Spec-Driven-Development?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/FredAntB/Spec-Driven-Development?style=flat) - Claude skill that generates requirements.md, design.md and tasks.md before code, plus config files for several AI coding tools.
- [agent-ix/quoin](https://github.com/agent-ix/quoin) ![GitHub stars](https://img.shields.io/github/stars/agent-ix/quoin?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F16-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/agent-ix/quoin?style=flat) - Spec-driven development for Claude Code with validated, ISO/IEC/IEEE 29148-aligned specs.
- [muchengracedriver/awesome-requirements-writer](https://github.com/muchengracedriver/awesome-requirements-writer) ![GitHub stars](https://img.shields.io/github/stars/muchengracedriver/awesome-requirements-writer?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F01-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/muchengracedriver/awesome-requirements-writer?style=flat) - Turns engineering intent into requirements that can be designed, reviewed, verified, and traced; flags missing inputs instead of inventing thresholds.
- [kj648/requirement-clarifier](https://github.com/kj648/requirement-clarifier) ![GitHub stars](https://img.shields.io/github/stars/kj648/requirement-clarifier?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F04-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/kj648/requirement-clarifier?style=flat) - Requirement-engineering workflow that turns ambiguous requirements into verified, traceable specs for AI coding agents.

### LLM-assisted analysis, traceability, and change impact

- [saima-imran/safe-trace-ai](https://github.com/saima-imran/safe-trace-ai) ![GitHub stars](https://img.shields.io/github/stars/saima-imran/safe-trace-ai?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/saima-imran/safe-trace-ai?style=flat) - Research prototype for AI-assisted safety-requirements change-impact analysis, traceability, and verification-evidence review (Ollama, Streamlit).
- [rtmx-ai/rtmx](https://github.com/rtmx-ai/rtmx) ![GitHub stars](https://img.shields.io/github/stars/rtmx-ai/rtmx?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F01-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/rtmx-ai/rtmx?style=flat) - Requirements traceability matrix package for closed-loop product development with agentic AI tools (Go CLI, MCP support).
- [rioffe/speccheck](https://github.com/rioffe/speccheck) ![GitHub stars](https://img.shields.io/github/stars/rioffe/speccheck?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F06-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/rioffe/speccheck?style=flat) - For every ID a SPEC.md declares, finds where code and tests cite it and reports one evidence-backed status per ID; optional downgrade-only LLM judge.
- [ahmedsalem84/Req-RAG-LLM](https://github.com/ahmedsalem84/Req-RAG-LLM) ![GitHub stars](https://img.shields.io/github/stars/ahmedsalem84/Req-RAG-LLM?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/ahmedsalem84/Req-RAG-LLM?style=flat) - RAG-enhanced LLMs with knowledge-graph construction and traceability optimization for requirements engineering.
- [boxdate/ReqPipeline](https://github.com/boxdate/ReqPipeline) ![GitHub stars](https://img.shields.io/github/stars/boxdate/ReqPipeline?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F16-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/boxdate/ReqPipeline?style=flat) - USDM and local-LLM (Ollama) requirements engineering pipeline.

### MCP servers for requirements tools

- [XORwell/jama-cli](https://github.com/XORwell/jama-cli) ![GitHub stars](https://img.shields.io/github/stars/XORwell/jama-cli?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F04%2F21-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/XORwell/jama-cli?style=flat) - Command-line interface for Jama requirements management with MCP server support for AI assistants.
- [arthurfantaci/requirements-advisor](https://github.com/arthurfantaci/requirements-advisor) ![GitHub stars](https://img.shields.io/github/stars/arthurfantaci/requirements-advisor?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/arthurfantaci/requirements-advisor?style=flat) - MCP server providing guidance on requirements management best practices.
- [aminfara/matrix](https://github.com/aminfara/matrix) ![GitHub stars](https://img.shields.io/github/stars/aminfara/matrix?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F02-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/aminfara/matrix?style=flat) - Local, project-scoped requirement-management MCP server for multi-agent, multi-session work.
- [Kio-pon/innoslate-mcp](https://github.com/Kio-pon/innoslate-mcp) ![GitHub stars](https://img.shields.io/github/stars/Kio-pon/innoslate-mcp?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Kio-pon/innoslate-mcp?style=flat) - MCP server for Innoslate (see the commercial tools section above).

### MBSE with LLM agents

- [cosmindxu/mbse-workflow](https://github.com/cosmindxu/mbse-workflow) ![GitHub stars](https://img.shields.io/github/stars/cosmindxu/mbse-workflow?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/cosmindxu/mbse-workflow?style=flat) - LLM-agent workflow that authors layered, SysML-like models and gates every step on Sysprose checks.

### Requirements for AI systems themselves

- [responsibleai/ASSERT](https://github.com/responsibleai/ASSERT) ![GitHub stars](https://img.shields.io/github/stars/responsibleai/ASSERT?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F04-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/responsibleai/ASSERT?style=flat) - Requirement-driven evaluation harness for AI agents and LLM applications: generates behavior-specific test cases from requirements.
- [ybeven/4D-ARE](https://github.com/ybeven/4D-ARE) ![GitHub stars](https://img.shields.io/github/stars/ybeven/4D-ARE?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/ybeven/4D-ARE?style=flat) - Attribution-driven requirements-engineering framework for LLM agents.

### Suggested AI-assisted update loop (not a tool, a workflow idea)

1. After development, collect what changed (diff, as-built model, test results).
2. Let an LLM propose changes to the requirement tree and trace links, with change-impact analysis.
3. A human reviews and approves; the tree stays in Git (`.sdoc` / Doorstop) so every change is a reviewable diff.
4. Re-export (ReqIF) and re-check traceability.

## Related Lists

- [jgsystemsconsulting/awesome-requirements-engineering](https://github.com/jgsystemsconsulting/awesome-requirements-engineering) ![GitHub stars](https://img.shields.io/github/stars/jgsystemsconsulting/awesome-requirements-engineering?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F18-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/jgsystemsconsulting/awesome-requirements-engineering?style=flat) - Requirements engineering resources: standards, methods, interchange formats, tools, books, community.
- [ishandutta2007/Awesome-Engineering-Requirements-Management](https://github.com/ishandutta2007/Awesome-Engineering-Requirements-Management) ![GitHub stars](https://img.shields.io/github/stars/ishandutta2007/Awesome-Engineering-Requirements-Management?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Engineering-Requirements-Management?style=flat) - Open-source engineering requirements management tools.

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

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ai-dev-tools?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ai-dev-tools?style=flat&label=%F0%9F%8D%B4)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-AI-Powered-Executive-Dashboards?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-AI-Powered-Executive-Dashboards?style=flat&label=%F0%9F%8D%B4)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ai-tool-for-mechanical-engineering?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ai-tool-for-mechanical-engineering?style=flat&label=%F0%9F%8D%B4)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-audio-softwares?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-audio-softwares?style=flat&label=%F0%9F%8D%B4)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-automotive-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-automotive-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-automotive-todo-mcp?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-automotive-todo-mcp?style=flat&label=%F0%9F%8D%B4)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-azure-ai-dynamics365-security?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-azure-ai-dynamics365-security?style=flat&label=%F0%9F%8D%B4)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ballroom-dance?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ballroom-dance?style=flat&label=%F0%9F%8D%B4)
- [awesome-cad-cae](https://github.com/shvyac/awesome-cad-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-cad-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-cad-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-cms-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-cms-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-dashboards-visualization?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-dashboards-visualization?style=flat&label=%F0%9F%8D%B4)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ghost-artists?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ghost-artists?style=flat&label=%F0%9F%8D%B4)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hamradio?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-hamradio?style=flat&label=%F0%9F%8D%B4)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hpc?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-hpc?style=flat&label=%F0%9F%8D%B4)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-iso27001-isms-tools?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-iso27001-isms-tools?style=flat&label=%F0%9F%8D%B4)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-local-llm?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-local-llm?style=flat&label=%F0%9F%8D%B4)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-m5stack-arduino?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-m5stack-arduino?style=flat&label=%F0%9F%8D%B4)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-map-gis?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-map-gis?style=flat&label=%F0%9F%8D%B4)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-mcp-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-mcp-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-meshless-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-meshless-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-online-services?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-online-services?style=flat&label=%F0%9F%8D%B4)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-open-source-solvers?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-open-source-solvers?style=flat&label=%F0%9F%8D%B4)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-osint-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-osint-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-physical-ai-kaizen?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-physical-ai-kaizen?style=flat&label=%F0%9F%8D%B4)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-quantum?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-quantum?style=flat&label=%F0%9F%8D%B4)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-redmine-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-redmine-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-requirements-system-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-requirements-system-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-trading-stock?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-trading-stock?style=flat&label=%F0%9F%8D%B4)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-web-app-design?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-web-app-design?style=flat&label=%F0%9F%8D%B4)
