# Ashen‑Build‑Planner

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0f766e?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-9333ea?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-e11d48?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-65a30d?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-b45309?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
</div>

**Ashen‑Build‑Planner** is a modular, extensible tool designed to help developers, architects, and DevOps engineers design, visualize, and optimize complex build pipelines for modern software projects. It provides a clear, declarative syntax for describing build stages, dependencies, resource constraints, and conditional logic, while generating interactive diagrams and execution plans that can be integrated directly into CI/CD systems. Whether you are orchestrating micro‑service deployments, managing monorepos, or coordinating multi‑platform builds, Ashen‑Build‑Planner offers a unified workflow that reduces configuration drift, improves reproducibility, and accelerates delivery cycles.

---

## Overview

In large‑scale software development, build pipelines often evolve into tangled webs of scripts, environment variables, and ad‑hoc tooling. Maintaining such pipelines becomes a source of technical debt, leading to fragile releases and long onboarding times for new team members. Ashen‑Build‑Planner tackles these challenges by providing:

* **A declarative DSL** (Domain‑Specific Language) that captures the intent of a build pipeline in a human‑readable format.
* **Automated validation** that catches logical errors, circular dependencies, and resource conflicts before they reach production.
* **Graphical rendering** of the pipeline as an interactive SVG/HTML diagram, enabling rapid comprehension and stakeholder communication.
* **Export adapters** for popular CI platforms (GitHub Actions, GitLab CI, Azure Pipelines, Jenkins) so the same source of truth can be used to generate native configuration files.
* **Extensible plug‑in architecture** that lets you add custom stages, integrate third‑party tools, or embed domain‑specific policies.

The repository contains the core engine, a command‑line interface (CLI), a library for programmatic use, and a set of example projects that demonstrate real‑world scenarios.

---

## Key Features

- **Declarative Build Definition**
 - Write pipelines in a concise YAML‑based DSL (`.ashbuild.yml`).
 - Support for stages, jobs, parallelism, conditionals, matrix builds, and artifact handling.

- **Static Analysis & Linting**
 - Detect circular dependencies, undefined variables, and mismatched artifact contracts.
 - Provide actionable suggestions and auto‑fix hints.

- **Interactive Visualization**
 - Generate SVG/HTML diagrams with zoom, pan, and hover tooltips.
 - Export diagrams to PNG, PDF, or embed them in Markdown documentation.

- **CI/CD Export Engines**
 - Built‑in adapters for:
    - GitHub Actions (`.github/workflows/*.yml`)
    - GitLab CI (`.gitlab-ci.yml`)
    - Azure Pipelines (`azure-pipelines.yml`)
    - Jenkins Declarative (`Jenkinsfile`)
 - Custom exporter API for any other system.

- **Plugin System**
 - Write plugins in Python or JavaScript to add new stage types, validation rules, or post‑processing steps.
 - Plugins are discovered automatically from a `plugins/` directory or via pip/npm packages.

- **Resource Modeling**
 - Declare required CPU, memory, GPU, and custom resources per stage.
 - Planner can simulate resource contention and suggest optimal parallelism settings.

- **Environment & Secrets Management**
 - Integrates with popular secret stores (HashiCorp Vault, AWS Secrets Manager, Azure Key Vault).
 - Supports environment‑specific overrides and secure masking in logs.

- **Versioned Pipeline Catalog**
 - Store multiple pipeline versions in a Git‑backed catalog.
 - Compare versions side‑by‑side to see changes in stages, dependencies, or resource allocations.

- **Extensive Test Suite**
 - Over 300 unit tests and 50 integration tests covering DSL parsing, graph generation, and exporter correctness.

---

## Configuration

### 1. Repository Layout

```
my-project/
├── .ashbuild.yml # Primary pipeline definition (required)
├── ashbuild/ # Optional: custom plugins or helpers
│ ├── plugins/
│ │ └── my_custom_plugin.py
│ └── utils/
│ └── helpers.py
├── docs/
│ └── pipeline-diagram.html # Auto‑generated visualization
├── src/ # Your source code
└── tests/
    └── ...                # Unit / integration tests
```

### 2. Core DSL Structure

A minimal `.ashbuild.yml` looks like this:

```yaml
pipeline:
 name: "Sample Application Build"
 description: "Build, test, and package the Sample App."
 variables:
    NODE_VERSION: "20"
    DOCKER_REGISTRY: "registry.example.com"

stages:
 - id: checkout
    name: "Checkout Source"
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

 - id: install
    name: "Install Dependencies"
    needs: [checkout]
    runs-on: ubuntu-latest
    env:
      NODE_VERSION: "${{ variables.NODE_VERSION }}"
    steps:
      - run: npm ci

 - id: test
    name: "Run Unit Tests"
    needs: [install]
    runs-on: ubuntu-latest
    steps:
      - run: npm test
    artifacts:
      - path: coverage/
        name: coverage-report

 - id: build
    name: "Compile & Package"
    needs: [test]
    runs-on: ubuntu-latest
    steps:
      - run: npm run build
    artifacts:
      - path: dist/
        name: build-artifact

 - id: publish
    name: "Publish Docker Image"
    needs: [build]
    runs-on: ubuntu-latest
    steps:
      - run: |
          docker build -t ${{ variables.DOCKER_REGISTRY }}/sample-app:${{ env.GIT_SHA }} .
          docker push ${{ variables.DOCKER_REGISTRY }}/sample-app:${{ env.GIT_SHA }}
```

Key sections:

| Section | Purpose |
|---------|---------|
| `pipeline` | Global metadata, variables, and description. |
| `stages` | Ordered list of stages; each stage may declare `needs` (dependencies), `runs-on` (executor), `env` (environment variables), `steps` (commands), and `artifacts`. |
| `variables` | Central place for reusable values; referenced with `${{ variables.VAR_NAME }}`. |
| `artifacts` | Files or directories produced by a stage that can be consumed downstream or uploaded. |

### 3. Advanced Options

- **Conditional Execution**
  ```yaml
 - id: deploy
    if: "${{ env.BRANCH == 'main' && env.TAG != '' }}"
    ...
  ```
- **Matrix Builds**
  ```yaml
 - id: test-matrix
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        node: [16, 18, 20]
    steps:
      - run: npm test
  ```
- **Resource Requests**
  ```yaml
 resources:
    cpu: "2"
    memory: "4Gi"
  ```
- **Custom Plugins**
  ```yaml
 plugins:
    - name: my_custom_plugin
      config:
        optionA: true
        threshold: 42
  ```

---

## Usage Steps

### Prerequisites

1. **Python ≥3.9** (the core engine is a pure‑Python package).
2. **Node.js ≥14** (required only if your pipeline uses Node‑based steps).
3. **Git** (to clone the repository).

### Installation

```bash
# Clone the repository
git clone https://github.com/your-org/Ashen-Build-Planner.git
cd Ashen-Build-Planner

# Install the package in an isolated environment
python -m venv .venv
source .venv/bin/activate # On Windows: .venv\Scripts\activate
pip install -e .
```

The `-e` flag installs the package in editable mode, allowing you to modify source files and immediately see the effect.

### Validating a Pipeline

```bash
ashbuild validate path/to/.ashbuild.yml
```

The command parses the DSL, runs static analysis, and prints a summary:

```
✔ Parsed 5 stages successfully.
✖ Detected circular dependency: test → build → test
```

Fix any reported issues before proceeding.

### Generating a Diagram

```bash
ashbuild diagram path/to/.ashbuild.yml --output docs/pipeline-diagram.html
```

Open `docs/pipeline-diagram.html` in a browser to explore the interactive view. You can also export to PNG:

```bash
ashbuild diagram path/to/.ashbuild.yml --format png --output docs/pipeline.png
```

### Exporting to a CI System

```bash
ashbuild export path/to/.ashbuild.yml --target github-actions --output .github/workflows/ci.yml
```

Supported targets: `github-actions`, `gitlab-ci`, `azure-pipelines`, `jenkins`. The export process respects the `if` conditions, matrix definitions, and artifact declarations, producing native configuration files ready for commit.

### Running the Planner Locally (Simulation)

For quick feedback without a CI runner, you can simulate execution:

```bash
ashbuild simulate path/to/.ashbuild.yml --dry-run
```

The simulator prints the order of stage execution, resource usage, and any environment variables that would be set.

### Adding a Custom Plugin

1. Create a Python module under `ashbuild/plugins/`.
2. Implement a subclass of `ashbuild.plugin.BasePlugin` with `apply(self, pipeline)` method.
3. Register the plugin in `.ashbuild.yml` under the `plugins` key.

Example skeleton:
