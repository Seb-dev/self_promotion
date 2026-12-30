# Sébastien Deschamps

### I build AI systems that hold up in regulated work.

**Agentic AI and ML Architect** · Python, LangGraph and multi-agent platforms · Tallinn, Estonia (remote)

[LinkedIn](https://www.linkedin.com/in/ee-sebastien-deschamps) · [GitHub](https://github.com/Seb-dev)

---

I design agentic AI systems where LLM output is never taken on trust. Agents propose, deterministic checks verify, a person approves, and every run leaves a clear record.

Fifteen years in software delivery, including AML/KYC and sanctions work in banking and FinTech. I build Python-first agentic pipelines for OpenCode, software engineering, web delivery, robotics and 3D CAD, and I care as much about the gates around a model as the model call itself.

## At a glance

| Focus | Proof |
|---|---|
| **Multi-agent platforms** | OpenCode V2.0 pipeline framework and specialist families with deterministic lint and traceability |
| **Python and LangGraph** | Typed stage contracts, uv workspaces, tests and CI gates |
| **AI tools and models** | [Ollama Cloud](https://ollama.com/), [Claude Code](https://www.claude.com/product/claude-code), [Mistral](https://mistral.ai/), [OpenAI ChatGPT](https://chatgpt.com/), [OpenRouter](https://openrouter.ai/), [Nano-GPT](https://nano-gpt.com/) |
| **Web and Hugo** | Hugo-first delivery with accessibility, SEO, performance and security checks |
| **Robotics and 3D CAD** | Phased automation and parametric CAD pipelines with review gates |
| **Regulated delivery** | 15 years in software. Banking automation: 3 to 16 tickets a day, errors down at least 70%. Sanctions screening: 1.5 million customers in 75 seconds |

## How I build

| Principle | What it looks like in the code |
|---|---|
| **Agents propose, code verifies** | LLM stages handle judgement. Deterministic Python computes, checks and records. A model never grades its own work. |
| **Gates fail closed** | A missing upstream artefact stops the run. It never counts as a pass. Every hold writes the reason to disk. |
| **Humans own consequential steps** | Publishing, legal clearance and physical validation wait for a person. No model may write the approval file. |
| **Spend is bounded before the call** | A cost preflight refuses unpriced models and estimates the run before any provider is called. |
| **Every run leaves a record** | Artefacts carry digests and a run ledger. Decisions stay visible and reproducible. |

```mermaid
agentflow TB
  flow intake["Intake and plan"]
    brief["Frame the brief and constraints"]@{ instruction: "Turn the request into requirements and acceptance criteria." }
    plan["Plan the workflow and gates"]@{ instruction: "Define the steps, owners and checks before work starts." }
    brief --> plan
  end

  flow build["Agent stages"]
    draft["Specialist agents produce artefacts"]@{ instruction: "Draft the artefacts with the assigned specialist role." }
    verify["Deterministic checks and tests"]@{ instruction: "Validate artefacts with code, schemas and tests." }
    gate{"Checks pass?"}
    draft --> verify --> gate
    gate -- hold --> draft
  end

  flow review["Review and approval"]
    human["Human reviews open points"]@{ instruction: "Review the evidence and decide any held step." }
    approve{"Approved?"}
    human --> approve
  end

  flow deliver["Delivery"]
    package["Package the deliverable"]@{ instruction: "Export the final artefact with its run record." }
  end

  intake --> build
  gate -- pass --> review
  approve -- yes --> deliver
  approve -- no --> build
```

The loop is simple: plan, let specialist agents produce the work, verify it with deterministic code, and ask a person before anything consequential ships.

## Selected pipelines

### OpenCode: multi-agent pipeline framework

A framework for building and auditing OpenCode V2 pipelines. It turns a brief into testable requirements, designs specialist roles and handoffs, and enforces one owner per task and one verifier per gate. Deterministic lint, requirements-to-evidence traceability and least-privilege permissions carry the work. The same contract covers specialist families for Python, web and Hugo, robotics, 3D CAD, data and content.

```mermaid
agentflow TB
  flow scope["Scope"]
    brief["Turn the brief into testable requirements"]@{ instruction: "Restate the goal, constraints, acceptance criteria and open questions." }
    roles["Map specialist roles and handoffs"]@{ instruction: "Assign one owner per task and one verifier per gate." }
    brief --> roles
  end

  flow design["Design"]
    arch["Design the graph, contracts and permissions"]@{ instruction: "Define stages, artefacts, gates, permissions and failure paths." }
    tests["Write the task DAG and acceptance tests"]@{ instruction: "Turn the design into tasks with observable done criteria." }
    arch --> tests
  end

  flow build["Build"]
    agents["Build agents, skills and commands"]@{ instruction: "Implement each role against its contract with least privilege." }
    docs["Write operator docs and decisions"]@{ instruction: "Record how to run, verify and troubleshoot the pipeline." }
    agents --> docs
  end

  flow assure["Assure"]
    lint["Run structure and traceability checks"]@{ instruction: "Check permissions, coverage and requirements-to-evidence traceability." }
    gate{"All gates pass?"}
    lint --> gate
    fix["Return findings to the owner"]@{ instruction: "Send each finding with evidence and the expected result." }
    gate -- fail --> fix
  end

  flow release["Handover"]
    pack["Publish the pipeline package and evidence"]@{ instruction: "Deliver the validated bundle with its test record and limits." }
  end

  scope --> design
  design --> build
  build --> assure
  fix --> build
  gate -- pass --> release
```

### Python: engineering and LangGraph workflows

A Python engineering pipeline that turns a change request into planned, implemented, tested and reviewed code. It runs on Python 3.13 and uv with ruff lint and format, type checks, import boundaries, tests and CI gates. The same practice covers LangGraph workflows: typed stage contracts, deterministic gates, a provider-neutral LLM router, cost preflight and human approval holds. I also built AI Atelier, a uv workspace monorepo of LangGraph workflows.

```mermaid
agentflow TB
  flow plan["Plan"]
    request["Clarify the change and acceptance criteria"]@{ instruction: "Restate the request, constraints and testable outcomes." }
    design["Design the module boundary and interfaces"]@{ instruction: "Choose the smallest module change with explicit contracts." }
    request --> design
  end

  flow implement["Implement"]
    code["Write the change in typed Python"]@{ instruction: "Implement the module and keep dependencies declared." }
    tests["Add or update tests"]@{ instruction: "Cover the success path and the failure path." }
    code --> tests
  end

  flow verify["Verify"]
    static["Run lint, format and type checks"]@{ instruction: "Run the project toolchain without skipping warnings." }
    suite["Run the test suite in the locked environment"]@{ instruction: "Execute the tests with the frozen dependency set." }
    review["Independent code and security review"]@{ instruction: "Review the diff for correctness, risk and missing evidence." }
    gate{"Ready to merge?"}
    static --> suite --> review --> gate
    rework["Return findings with evidence"]@{ instruction: "Describe each blocking finding and the expected result." }
    gate -- no --> rework
  end

  flow release["Release"]
    package["Update changelog, docs and evidence"]@{ instruction: "Record the change, commands run and test results." }
  end

  plan --> implement
  implement --> verify
  rework --> implement
  gate -- yes --> release
```

### Web and Hugo: site delivery pipeline

A Hugo-first pipeline that takes a brief to a finished website. It covers structure and content model, design system and accessibility rules, templates and assets, deployment configuration, and independent audits for accessibility, SEO, performance, security, links, content and internationalization. A person approves the release.

```mermaid
agentflow TB
  flow discover["Discover and architect"]
    brief["Clarify audience, pages and constraints"]@{ instruction: "Turn the brief into goals, content needs and non-goals." }
    arch["Choose structure, URLs and content model"]@{ instruction: "Define navigation, page types, metadata and redirects." }
    brief --> arch
  end

  flow design["Design and content"]
    system["Set the design system and accessibility rules"]@{ instruction: "Define tokens, components, contrast and motion rules." }
    content["Draft and review the content"]@{ instruction: "Write the pages against the approved content model." }
    system --> content
  end

  flow build["Build"]
    site["Build the Hugo site and templates"]@{ instruction: "Implement layouts, assets, data and shortcodes." }
    deploy["Configure deployment and headers"]@{ instruction: "Set cache, security headers, redirects and contact delivery." }
    site --> deploy
  end

  flow assure["Assure"]
    audit["Run accessibility, SEO, performance and security audits"]@{ instruction: "Measure against the quality bar and record the evidence." }
    gate{"All checks pass?"}
    audit --> gate
    fix["Return the finding to the owner"]@{ instruction: "Attach the failing check and the expected result." }
    gate -- no --> fix
  end

  flow release["Release"]
    publish["Publish the site and handover notes"]@{ instruction: "Record the build, test results, rollback and open points." }
  end

  discover --> design
  design --> build
  build --> assure
  fix --> build
  gate -- yes --> release
```

### Robotics: automation pipeline

A phased pipeline for robotics and mechatronics projects: intake and feasibility, system design, build and commissioning, verification, release and operations. It checks safety, simulation, cost, sovereignty and acceptance criteria at each gate.

```mermaid
agentflow TB
  flow intake["Intake and feasibility"]
    brief["Capture the automation goal and constraints"]@{ instruction: "Define the process, safety limits, budget and acceptance criteria." }
    study["Assess feasibility, risk and sovereignty"]@{ instruction: "Check cycle time, skills, compliance and self-hosted constraints." }
    fit{"Feasible to proceed?"}
    brief --> study --> fit
    stop["Park the idea with findings"]@{ instruction: "Record why the project does not proceed and what would change it." }
    fit -- no --> stop
  end

  flow design["System design"]
    concept["Design the cell, tooling and safety concept"]@{ instruction: "Define mechanical, electrical, control and software interfaces." }
    review["Hold a design review"]@{ instruction: "Check hazards, tolerances, standards and open risks." }
    concept --> review
  end

  flow commission["Build and commission"]
    build["Integrate hardware and control software"]@{ instruction: "Assemble, wire and program within the approved design." }
    test["Run factory and site acceptance tests"]@{ instruction: "Measure cycle time, quality and safety against the criteria." }
    build --> test
  end

  flow verify["Verify"]
    accept["Review acceptance evidence"]@{ instruction: "Compare the test results with the acceptance criteria." }
    gate{"Acceptance criteria met?"}
    rework["Return the deviation to the owner"]@{ instruction: "Record the failed test, cause and required change." }
    accept --> gate
    gate -- no --> rework
  end

  flow operate["Operate"]
    handover["Hand over procedures, training and metrics"]@{ instruction: "Document operation, maintenance, rollback and ownership." }
  end

  fit -- yes --> design
  design --> commission
  commission --> verify
  rework --> commission
  gate -- yes --> operate
```

### 3D CAD: vision-to-parametric CAD pipeline

A pipeline that turns images or a concept into a parametric CAD model: reference and scale, feature extraction, parametric modelling, view reconciliation, mesh and geometry checks, and export to CAD, mesh, drawing and print formats.

```mermaid
agentflow TB
  flow intake["Reference and scale"]
    brief["Collect the concept, images and target size"]@{ instruction: "Confirm the object, scale, units and intended output." }
    views["Normalise views and reference measurements"]@{ instruction: "Align images, check quality and record assumptions." }
    brief --> views
  end

  flow model["Parametric model"]
    spec["Extract features and parameters"]@{ instruction: "Turn geometry into a feature graph and dimensions." }
    cad["Build the parametric CAD model"]@{ instruction: "Create the part tree and keep dimensions editable." }
    reconcile["Check views against the model"]@{ instruction: "Compare silhouettes and proportions and fix contradictions." }
    spec --> cad --> reconcile
  end

  flow verify["Validate"]
    geometry["Run geometry and mesh checks"]@{ instruction: "Check solids, walls, watertightness and printability." }
    gate{"Ready for output?"}
    geometry --> gate
    fix["Return the defect to the model"]@{ instruction: "List the failed check and the parameter to change." }
    gate -- no --> fix
  end

  flow output["Outputs"]
    files["Export CAD, mesh, drawing and print files"]@{ instruction: "Generate the requested formats with a parameter record." }
  end

  intake --> model
  model --> verify
  fix --> model
  gate -- yes --> output
```

## Results in regulated work

- **Automation in FinTech operations:** built a standalone Python system with Flask, uv and APIs to automate operational tickets such as adding 3,000 clients, changing rates per country and recalculating professional loans. Busy-day throughput rose from 3 to 16 tickets. Operational errors fell by at least 70%. Trained a colleague to take over the system and its logic, and onboarded 7 team members with a one-hour demo and pairing session.
- **Sanctions screening proof of concept:** a Python script checked 1.5 million customers across three countries against the European sanctions list in 75 seconds. Adversarial validation injected the same name in Latin, Arabic and Cyrillic. Transliteration flagged both records as positive, with 600 to 700 false positives recorded. Proof of concept, not adopted in production.
- **AML/KYC in banking:** worked as an AML Solution Architect on compliant AML/KYC workflows and automation pipelines. Worked with AML data sources, and on enhanced due diligence, customer due diligence, politically exposed person and relative or close associate reviews.

## Experience

| Dates | Industry and role |
|---|---|
| 2026 to present | **Agentic AI and ML Architect**, self-employed. Personal platforms: OpenCode V2.0 pipeline framework and a Python and LangGraph workflow monorepo. |
| 2024 to 2026 | **AML Solution Architect**, banking |
| 2021 to 2024 | **Application Support Engineer**, FinTech |
| 2018 to 2021 | **Payroll Configuration Consultant**, payroll SaaS |
| 2015 to 2018 | **Project Manager / Developer**, enterprise document archiving, public sector |
| 2011 to 2014 | **Analyste Développeur, Responsable Opération**, legal attestation SaaS |

**Certification:** financial inclusion and risk-based approach for AML, 2024.

## Toolbox

- **Agentic AI:** multi-agent systems, LangGraph, LangChain, LLM workflows, evaluation, human-in-the-loop design, deterministic validation
- **Python and delivery:** Python 3.13, uv, pytest, ruff, ty, import-linter, Flask, FastAPI, REST APIs, SQL, Docker, Linux, Git, CI/CD, TypeScript, Node.js, cloud platforms
- **Web and Hugo:** Hugo, templates, content model, accessibility, SEO, performance, security headers
- **Robotics and 3D CAD:** feasibility, simulation, safety reviews, acceptance tests, parametric CAD, mesh checks, slicing, print preparation
- **Assurance and domain:** gates, audit trails, least privilege, dependency audit, AML/KYC, sanctions screening, EDD, CDD, PEP and RCA review, compliance automation

## Why the repositories are private

Most of this work lives in private repositories. It mixes personal pipeline research, regulated-domain material and unpublished writing. This page is the public tour. I can give a guided walkthrough of the architecture, the tests and one deterministic gate in action. Ask for a technical case study or a live demo.

## Let's talk

I am open to **AI platform and agent infrastructure**, **applied AI and Python**, and **compliance technology / AML** roles in Tallinn or remote.

- LinkedIn: https://www.linkedin.com/in/ee-sebastien-deschamps
- GitHub: https://github.com/Seb-dev
