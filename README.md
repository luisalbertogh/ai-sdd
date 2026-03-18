# devops-ai-sdd

Specification driven development with GenAI for DevOps and Cloud topics.

## :book: Table of contents

- [TLDR](#tldr)
- [Journey overview](#journey-overview)
- [What can you find here](#what-can-you-find-here)
- [How to use the content of this repository](#how-to-use)
- [SDD workflow explained](#sdd-workflow-explained)
- [Conclusions](#conclusions)
- [References](#references)

<a name="tldr"></a>

## :eyes: TLDR

This repository contains **GenAI resources** to implement and use a **SDD workflow using AI agents**. The resources are fine-tuned for **DevOps and Cloud development**, but they can be easily amended to tailor different domains.

The work lies in the usage of **templates, custom prompts, custom agents and skills** to guide the agents to generate specific outputs as **markdown files and source code**. The process is a **sequential flow** that can be used in an **iterative cycle** by jumping backward or forward from one step to another. *Human-in-the-loop* is enforced through **checkpoints**, but automatic hand-off is possible from agent to agent.

> [!NOTE]
> The work is based in the [spec-kit](https://github.com/github/spec-kit) developed by GitHub. Additional information on how to use it can be found [here](https://azure.github.io/Azure-Verified-Modules/experimental/ai-assisted-sol-dev/sdd/).

<a name="journey-overview"></a>

## :rocket: Journey overview

![SDD Workflow](./docs/diagrams/sdd-workflow.svg)

These are the highlights of the process:

1. **[USER]** Start composing the initial `.specify/memory/*.constitution.md` files with your guidelines (i.e. `awsarch.constitution.md`). Normally there will be only one, but multiples are allowed.

   These must be your baselines on how to tackle technical tasks, like naming conventions, usage of tools (MCP servers), organization or project compliance rules, etc. They will be used for any technical activity carried out by the agent.

2. **[AGENT/USER]** The `specify` agent composes and validates the `.specify/memory/spec-questions.md` with the Q&A that will drive the requirements specification.

   The `spec-questions.template.md` contains the template with the Q&A to fill in during the specification. You will be prompted to answer those questions by the agent.

   The `manifest.template.md` is used to start off a new manifest file in `.specify/memory/manifest.md` with the feature properties (folder paths, feature name, etc). They will be used and automatically updates all along the process.

   The `spec.md` is created with the **requirements specifications** based on the provided user answers from the user and supported by the `spec.template.md`.
  
   The `checklist/requirements.md` is created to validate the quality and composition of the requirements specifications.
  
   **[CHECKPOINT]** The user must review the `requirements.md` looking for inconsistencies and validate before moving forward.

   ![Specify](./docs/diagrams/specs.svg)

3. **[AGENT/USER]** The `clarify` step can be used to review if some requirement is still missing from the specification, clear out ambiguities and resolve inconsistencies in the specifications (*for example, it is stated the usage of a relational database but not clear what type*).

   **[CHECKPOINT]** Answer the questions from the agent to clarify any doubt. Review the amendments done to the specification in `spec.md` in case some ambiguity is sorted out.

   ![Clarify](./docs/diagrams/clarify.svg)

4. **[AGENT]** The `plan` step will create the **technical design and implementation overview**, supported with diagrams and additional technical descriptions like data models, API contracts, and research outcome for those points that require any decision-making.

   The `plan.md` file is created form the `plan.template.md` with the overall implementation plan.

   Technical documentation is drafted in `architecture.md`.

   Additional files are dumped to cover other technical considerations (data model, API contracts, etc)

   A `research.md` document is generated in case some technical decission requires informed support.

   A `quickstart.md` is also dumped enumerating the tech stack versions and start-up commands.

   ![Plan](./docs/diagrams/plan.svg)

5. **[AGENT/USER]** The `checklist` action will combine the specification and the plan with the agent criteria and validate that the outlined items are properly addressed. If there is some planned consideration that lacks information on how to tackle it regarding completeness, dimension, audience, risk, etc, it will call it out.

   A checklist is created per domain (*design, iac, etc*) under the `checklist` folder.

   **[CHECKPOINT]** Review the checklists, amend the detected gaps and check the false positives or fixed items boxes.

   ![Checklist](./docs/diagrams/checklist.svg)

6. **[AGENT]** The `tasks` step will generate the list of tasks to cope with the defined implementation plan.

   The `tasks.md` file is composed with the whole list of tasks, split in phases (*initial, foundationl, MVP, use cases, polish, etc*).

   ![Tasks](./docs/diagrams/tasks.svg)

7. **[USER/AGENT]** The `analyze` step is the last validation action. It merges the specification, implementation plan and tasks looking for gaps, ambiguities and unclear statements on how to address the specified requirements. It also looks for discrepancies or duplications.

   The analysis report is spat out to the prompt and also written to a new `analysis_report.md` document for further inspection.

   **[CHECKPOINT]** Review the analysis report and act accordingly. Sort out the ambiguities and discrepancies manually or with the help of the agent, amending the any of the available documents. The main purposes is that **all in the tasks list is ready** to tackle the implementation.

   ![Analyze](./docs/diagrams/analyze.svg)

8. **[AGENT/USER]** The `implement` step will go through the tasks list and automatically implement each task in parallel. It must be a controlled process automated by the agent but driven by the user, where the agent will stop and ask periodically upon completion of the different implementation phases or before running any test.

   The agent will automatically implement all the tasks, but it should stop and ask the user when running tests or to move forward through all the implementation phases.

   ![Implement](./docs/diagrams/implement.svg)

> [!NOTE]
> The process must be seen as an iterative flow. Any step can be repeated as many times as needed. It is possibleto move backward to a previous step and rerun the process from there. Amendments can be done manually or with the help of the AI agent.
>
> But bear in mind that the **GenAI agents have non-deterministic behaviour and the reponse of the same agent and LLM with the same input may vary significantly!!!**

<a name="what-can-you-find-here"></a>

## :mag: What can you find here

> [!NOTE]
> The following resources are intended for usage and they have been tested only with **Copilot in VS Code (v1.108.2)**. They may require additional amendments if transferred to other agents or environments, but the vast majority should be compatible.

This *SDD* stands on top of a set of *custom GenAI agents* supported at the same time by additional resources, like *templates* and other GenAI related customizations (prompts, skills, etc). This section describes the used resources.

- **Agents** - Custom GenAI agents guided by specific prompt techniques and with concrete configurations, ready to interact with the available LLMs and the end users.
- **Prompts** - Custom prompts to trigger the desired agents from the command line.
- **Templates** - Markdown templates to help the agents to compose the requested outputs as part of the *SDD* process.
- **Constitutions** - Our guidelines and compliance rules injected as part of the process and available to the agents within their context.
- **Skills** - [OPTIONAL] Custom skills available to the agents during the whole workflow.
- **Tools** - [OPTIONAL] Available tools and MCP servers ready to be used by the agents upon configuration and provided guidelines.
- **Settings** - VS Code and IDE settings where the agents are used (e.g. Copilot).

The content of the repository includes:

```text
devops-ai-sdd/
├─ .github/
│  ├─ agents/ [CUSTOM AGENTS]
│  │  ├─ speckit.analyze.agent.md
│  │  ├─ speckit.checklist.agent.md
│  │  ├─ speckit.clarify.agent.md
│  │  ├─ speckit.implement.agent.md
│  │  ├─ speckit.plan.agent.md
│  │  ├─ speckit.specify.agent.md
│  │  └─ speckit.tasks.agent.md
│  │
│  └─ prompts/ [CUSTOM PROMPTS]
│     ├─ speckit.analyze.prompt.md
│     ├─ speckit.checklist.prompt.md
│     ├─ speckit.clarify.prompt.md
│     ├─ speckit.implement.prompt.md
│     ├─ speckit.plan.prompt.md
│     ├─ speckit.specify.prompt.md
│     └─ speckit.tasks.prompt.md
│
├─ .specify/
│  ├─ constitutions/ [CONSTITUTION FILES]
│  │  └─ awsarch.constitution.md
│  │
│  └─ templates/ [MARKDOWN TEMPLATES]
│     ├─ architecture-plan.template.md
│     ├─ checklist.template.md
│     ├─ manifest.template.md
│     ├─ plan.template.md
│     ├─ spec-questions.template.md
│     ├─ spec.template.md
│     └─ tasks.template.md
│
└─ .vscode/ [VSCODE SETTINGS]
   └─ settings.json
```

> [!TIP]
> AI skills can be leveraged by setting the appropriate guidelines and rules using the [skills standard](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills) for AI agents. For VS Code, information on how to do it can be found [here](https://code.visualstudio.com/docs/copilot/customization/agent-skills).
>
> [This repository](https://github.com/Cognizant-de-spai/devops-ai-agents-skills) can be used as a reference and to download custom skills for DevOps topics.
>
> The recommended tools are set per custom agent. VS Code built-in tools and MCP servers are used. See [here](https://github.com/Cognizant-de-spai/devops-ai-agents-skills/blob/main/mcp/mcp.json) the required configuration to set up the used [MCP servers in VS Code](https://code.visualstudio.com/docs/copilot/customization/mcp-servers).

<a name="how-to-use"></a>

## :wrench: How to use the content of this repository

The content of this repository can be used as a template of new ones. The following steps are needed or recommended before jumping into the SDD workflow:

- Copy the content of this repository to your repository or use it as a template.
- Review or remove the `.github/CODEOWNERS` if not needed. More on [CODEOWNERS here](https://docs.github.com/articles/about-code-owners).
- Copy your *constitution* files or the ones under `.specify/constitution` that you would like to use under `.specify/memory`. Ignore or remove the rest. See more below.
- Review the tools available for each custom agent. Ensure those tools are ready in your environment or amend the agent setup accordingly.
  
   ```markdown
   ---
   description: Perform a non-destructive cross-artifact consistency and quality analysis across spec.md, plan.md, architecture.md and tasks.md after task generation.
   tools: ['execute/getTerminalOutput', 'execute/runInTerminal', 'read/readFile', 'edit/createDirectory', 'edit/createFile', 'edit/editFiles', 'search/fileSearch', 'search/listDirectory', 'search/searchResults', 'search/textSearch', 'web', 'agent']
   ```

- Open the agent console (e.g. Copilot) and check that the suggested actions already show up the prompts. Check that the prompts are available from the command line:

   ![prompts](./docs/pics/prompts.png)

If the previous checks pass, **you are ready to go**. Read the next sections to get a more detailed insight about how the **SDD workflow works**.

<a name="sdd-workflow-explained"></a>

## :gear: SDD workflow explained

> [!WARNING]
> Automatic `Git` operations are intentionally disabled for the whole process. Nevertheless it is recommended to create a new **feature branch** and push new changes as soon as they are present before moving further within the SDD flow.

### 1. Constitution

> [!NOTE]
> Settle our guidelines, conventions and constraints using `constitution` files.
>
> We can have **more than one constitution file**, although normally **we will have only one** with all the necessary guidelines.

| Prompt | Requirement | Manual Step | Agent Step | Next Step | Artifacts |
| ----------- | ----------- | ----------- | ---------- | --------- | --------- |
| N/A | N/A | Yes | No | Specify | Yes |

#### Outline

We start with a `*.constitution.md` file (i.e. `awsarch.constitution.md`), manually prepared and fine-tuned to our needs. Constitution templates can be found from [here](./constitutions/).

The **constitution** must include our **baselines** to proceed with further tasks within the SDD process, that is:

- **Basic guidelines** - DO's and DONT's.
- **Required criteria and quality gates** - What we expect.
- **Tools to use** - If we want to enforce the usage of specific tools, skills, etc.
- **Output formats** - What format do we want to output to be present (documentation, diagrams, etc).
- **Required content specification** - What we expect to be part of the final output (diagrams, technical documents, etc).

#### Context

There is no previous required context for this step.

#### Output

Place the **constitution** file into `.specify/memory/`.

#### Generated Artifacts

- `*.constitution.md` - The constitution markdown file(s).

> **NEXT STEP**
>
> Run the `specify` prompt to create the requirements specification.

### 2. Specify

> [!NOTE]
> Answer questions and create the requirements specification for non-technical users based on the provided responses.

| Requirement | Requirement | Manual Step | Agent Step | Next Step | Artifacts |
| ----------- | ----------- | ----------- | ---------- | ----------- | ------- |
| speckit.specify | The `*.constitution.md` file(s) must be ready | Yes | Yes | Clarify/Plan | Yes |

#### Outline

This step will perform the below actions:

- Help to compose a list of **questions and answers** to route the specification process.
- Create a new **manifest file** with the relevant specification properties.
- Create the **requirements specification** and the requirements checklist.

See in below sections for more insights about the previous steps.

#### Questions and answers

We run the `/speckit.specify` specify prompt without additional input:

![spec-q-a](./docs/pics/spec_q_a.png)

We **manually** enter our answers so the agent can fulfill the questions:

```text
Q1: A serverless application in AWS where the application will be automatically triggered when a new file is uploaded into a S3 bucket. Then the application will load the file, process it and save some metadata information into a NOSQL database. The application will connect to a external service to query additional information. Then a new file will be generated and stored into a separate S3 bucket.

Q2: The application must be automatically triggered when a new file is ready. The application must load the file. It must store some information into a simple NOSQL data storage. It must be able to connect over the Internet to retrieve information from a third party service. The communication will use an API key. It must also be able to write new files into a different S3 location. The application must dump logs to trace its activity.

Q3: The application will be executed no more than a few times per hour. It must be resilience to AZ outages but not to AWS region outages. It must be isolated within a private network. Communications must be kept inside the private network or the AWS network, when possible. Any used secret or credential must be stored in a safe place inside AWS and it must not be present in code or configurations.

Q4: The application must be implemented in Python 3.

Q5: The IP range to use for the private VPC must be of no more than 256 IP addresses. Use a "sample" IP range to showcase the implementation. The subnets would be of equal size.

Q6: The architecture must contain at least: Network assets (VPC, subnets, security groups, etc), storage assets, serverless application, logging and monitoring assets.
```

The agent generates a new `.specify/memory/spec-questions.md` file:

![spec-questions-file](./docs/pics/spec_questions_file.png)

#### Manifest file

To help the agents to catch up with the work done during the whole process and keep the **agent context** up-to-date as much as possible, and also for auditing and traceability purposes, we create a `manifest.md` file under `.specify/memory/manifest.md`.

The file is automatically created by the `specify` agent using a template in `.specify/templates/manifest.template.md`. The goal of the manifest is to save information that can be used in later steps (feature name, creation date, etc). Any agent is suitable for updating the manifest in further actions.

#### Specifications

> [!NOTE]
> The `spec-question.md` file must be ready before this step is triggered.

The `specify` agent is told to load the questions and answers from the previous Markdown file. The agent:

- Loads the `.specify/memory/spec-questions.md` file.
- Creates a new folder structure under `specs/feature-name`.
- Generates two new artifacts inside the previous folder: `spec.md` with the requirement specifications and `checklist/requirements.md` with the item list of requirements to double-check by the end user.

![spec-creation](./docs/pics/spec-creation.png)

#### Iterations

The generated MD files can be reviwed and the process can be iterated to get a new update of the **specification requirements** and **checklist**. We can manually edit the documents or ask the agent to update them accordingly.

> [!TIP]
> The `checklist/requirements.md` will be automatically updated after each iteration. Review it and manually check/uncheck the items based on the latest requirements specification.

Open the checklist under `checklist/requirements.md` and check/uncheck based on the content of the `spec.md` requirements specification.

```markdown
# Specification Quality Checklist: S3 metadata processor

**Purpose**: Validate specification completeness and quality before proceeding to planning

**Created**: 2026-03-09

**Feature**: [spec.md](spec.md)

##### Content quality

- [ ] No implementation details (languages, frameworks, APIs)

  - Reason: FAIL — the spec includes implementation constraints. See: `C-001` and `C-003` in spec.md which state `Implementation language: Python 3.` and `...MUST be delivered as Terraform code`.
- [x] Focused on user value and business needs
- [x] Written for non-technical stakeholders
- [x] All mandatory sections completed
```

The agent can also ask to review the Q&A if in a new session or the context missed:

![q_a_review](./docs/pics/present_q_a_specify.png)

#### Context

The context for this step is enriched with:

- The Q&A document (`spec-questions.md`) created during the process or loaded if present.
- The `manifest.md` created during the process.

#### Output

The **requirements specification** is generated.

#### Generated artifacts

- `spec.md` - The specification markdown file.
- `checklist/requirements.md` - The requirements specification checklist.

> **NEXT STEP**
>
> Optionally, run the `clarify` prompt to validate the requirements specification matching with the checklist and any pending clarification (explicitly noted as pending) or...
> run the `plan` prompt to draft the implementation and architecture plan.

### 3. Clarify (optional)

> [!NOTE]
> Validate that the requirements specification are properly composed and help to clear possible ambiguities or remediate lack of information.

| Prompt | Requirement | Manual Step | Agent Step | Next Step | Artifacts |
| ------ | ----------- | ----------- | ---------- | --------- | --------- |
| speckit.clarify | The `spec.md` file must be present and reviewed. | Yes | Yes | Plan | No |

#### Outline

This step is **optional but recommended**. It will revisit `spec.md` and check for ambiguities or lack of information based on the criteria described within the `clarify` agent. It basically reviews the requirements specification in search for some gap or misunderstanding based on a list of main input fields or areas like `functional scope`, `domain model`, etc.

![clarify-step](./docs/pics/clarify_step.png)

At the end of the process, the `spec.md` is updated with any added clarification:

```markdown
## Clarifications

### Session 2026-03-09

- Q: Which NoSQL data store should be used for Metadata? → A: AWS DynamoDB (serverless key/value or document table).
```

An overall report is printed out with the status of the ambiguity pero category:

![clarification-report](./docs/pics/clarification_report.png)

#### Context

The context for this step is enriched with:

- The `manifest.md` file.
- The `spec.md` file created during the `specify` step.

#### Output

The **requirements specification** in `spec-md` is reviewed and any ambiguity or lack of information clarify with the end user.

#### Generated artifacts

- `spec.md` - The specification markdown file is reviewed and updated with any possible clarification.

> **NEXT STEP**
>
> Run the `plan` prompt to draft the implementation and architecture plan.

### 4. Plan

> [!NOTE]
> Using the constitution and requriements specification, design the solution and compose an implementation plan.

| Prompt | Requirement | Manual Step | Agent Step | Next Step | Artifacts |
| ------ | ----------- | ----------- | ---------- | --------------- | ----------- |
| speckit.plan | The `spec.md` file must be present and reviewed. | No | Yes | Clarify | Yes |

#### Outline

In this step we create the **implementation plan** and **design the technical architecture** for the suggested solution. Technical requirements are defined. The actions carried out within this step are:

- Create a new `plan.md` file with the implementation plan. Additional files (`research.md`, `quickstart.md`, `data-model.md`, `iac.md`, etc) are created upon requirements.
- Create a new `architecture.md` file with the technical architecture and design decisions. This will complement the previous `plan.md` since this will be more extensive and focused on technical documentation. It will include diagrams to support the technical design.
- Diagrams are created in D2 (or any other *Diagram As Code* tool) and corresponding `SVG` images generated and stored in a `diagrams` folder. The diagrams are later linked to the previous architecture document.

![plan-created](./docs/pics/plan_created.png)

#### Context

The context for this step is enriched with:

- The `constitution` files.
- The `manifest.md` file.
- The `spec.md` file created during the `specify` step.

#### Output

The **technical design** is drafted in multiple documents where the solution is explained under a technical perspective.

#### Generated artifacts

- `plan.md` - The implementation plan markdown file with an overview of the technical solution, including technology stack, list of constitution checks and development structure.
- `architecture.md` - The detailed architecture plan, with a more elaborated technical description of the solution, including **diagrams**, cost estimation, component architecture, etc.
- `research.md` - Optionally, document the choice for specific approaches when multiple alternatives are avialble or the initial decision is not clear.
- Additional documents focused on specific areas (i.e. API contracts, data model, IaC, etc) are generated to support the technical description of the solution.

> **NEXT STEP**
>
> Optionally, run the `checklist` prompt ensures that all required criteria from the Constitution, Spec, and Plan are properly addressed or...
> run the `tasks` prompt to break the implementation plan into actionable items to tackle the implementation.

### 5. Checklist (optional)

> [!NOTE]
> Review the requirements specification and implementation plan looking for ambiguities or unclear statements for further clarification.

| Prompt | Requirement | Manual Step | Agent Step | Next Step | Artifacts |
| ------ | ----------- | ----------- | ---------- | --------------- | ----------- |
| speckit.checklist | The `spec.md` and `plan.md` files must be present. | Yes | Yes | Tasks | Yes |

#### Outline

This is an **optional but recommended** step. It ensures that all the criteria included as part of the requirements specification (`spec.md`) and the implementation plan (`plan.md`, `architecture.md`) are properly addressed before generating tasks or implementing it.

It will highlight those technical decisions that are considered of requiring clarification or additional information to be properly covered.

The action would be:

- Run the `checklist` prompt. Ask the answers as requested by the agent. Get the checklists.
- Review the checklist and update them properly (check valid items).
- Amend the implementation plan accordignly to remove the ambiguities and provide the missing information.
- Iterate over the step to get rid of all the unchecked items or until satisfied with the results and move to the `tasks` step.

#### Iteration

After executing the `speckit.checklist` prompt, some questions may arise. The end user will have to answer them to continue:

![checklist-questions](./docs/pics/checklist_questions.png)

Then a new checklist will be dumped into `[FEATURE_DIR]/checklists/`. There may be one list per *domain*:

```markdown
# Design Quality Checklist: s3-file-processor

**Purpose**: Lightweight pre-implementation self-review — validate completeness, clarity, and consistency of design artifacts before coding begins
**Created**: 2026-03-11
**Feature**: [spec.md](../spec.md) · [plan.md](../plan.md) · [architecture.md](../architecture.md) · [data-model.md](../data-model.md)
**Audience**: Author (self-review before raising a PR)
**Scope**: Cross-domain — Architecture & Design, Security, Resilience, Data Model & Contracts, NFRs, Assumptions, Edge Cases

---

## Architecture & Design Completeness

- [ ] CHK001 - Is the output file format (schema, encoding, and naming convention for the generated output file) explicitly defined in the spec or data model? [Completeness, Gap]
- [ ] CHK002 - Is `MAX_FILE_SIZE_BYTES` specified as a concrete default value (not only "configurable via env var")? [Clarity, Spec §data-model.md VR-002]
- [ ] CHK003 - Are Lambda memory size and execution timeout explicitly specified with rationale for the chosen values? [Completeness, Gap]
```

Review the unchecked items and act accrodignly:

- Check the items if already covered or clear.
- Review the documents in the plan and amend it before moving forward to the `tasks` step.

> [!TIP]
> The checklist action can be run as many times as needed to validate and update new *domains* or parts of the implementation plan (security, IaC, etc).

#### Context

The context for this step is enriched with:

- The `manifest.md` file.
- The `spec.md` file created during the `specify` step.
- The `plan.md` file and any other document dumped during the `plan` step.

#### Output

New checklists (one per domain) is generated with the items to review by the end user.

#### Generated artifacts

- `checklist/*.md` - Checklist containing the highlighted points to review by the end user, one per domain usually. These are the ambiguities or technical decision that require clarification or additional information as part of the implementation plan.

> **NEXT STEP**
>
> Run the `tasks` prompt to break the implementation plan into actionable items to tackle the implementation.

### 6. Tasks

> [!NOTE]
> List out all the necessary tasks to implement the proposed technical solution covering the described user stories in the specification. Write them into a new markdown file for further usage in coming steps.

| Prompt | Requirement | Manual Step | Agent Step | Next Step | Artifacts |
| ------ | ----------- | ----------- | ---------- | --------------- | ----------- |
| speckit.tasks | The `spec.md` and `plan.md` files must be present. | No | Yes | Analyze/Implement | Yes |

#### Outline

The agent will load the **specifications** and the **design** condensed in the *plan, architecture and any other document* spitted out in the previous **plan** phase and elaborate a list of tasks to implement the solution. The tasks are split into several phases, gradually covering all the requirements but ensuring that a MVP can be obtained after the initial phases.

The tasks should cope with all the needful to have a final product ready in production, including application source code, infrastructure, tests, etc.

![tasks-list](./docs/pics/tasks_list.png)

```markdown
## Phase 1: Setup (Project Initialization)

**Purpose**: Create the repository skeleton, dependency manifests, and Terraform root stubs so all subsequent tasks have a valid working directory.

- [ ] T001 Create full project directory structure: `src/processor/`, `src/models/`, `src/utils/`, `tests/unit/`, `tests/integration/`, `tests/e2e/`, `tests/fixtures/`, `infra/modules/networking/`, `infra/modules/storage/`, `infra/modules/compute/`, `infra/modules/observability/`, `infra/environments/dev/`, `infra/environments/qa/`, `infra/environments/prod/` — add `__init__.py` to each `src/` and `tests/` Python package directory
- [ ] T002 [P] Create `requirements.txt` at repository root with pinned runtime dependencies: `boto3>=1.34`, `aws-lambda-powertools>=2.30`, `requests>=2.31`
- [ ] T003 [P] Create `requirements-dev.txt` at repository root with development dependencies: `pytest>=8.0`, `moto[s3,sqs,dynamodb,secretsmanager]>=5.0`, `pytest-cov>=5.0`, `ruff>=0.3`
- [ ] T004 [P] Create `ruff.toml` at repository root configuring line length of 100, target Python 3.12, enable `E`, `F`, `I` rule sets, and `src` as the source directory
```

#### Context

The context for this step is enriched with:

- The `manifest.md` file.
- The `spec.md` file created during the `specify` step.
- The `plan.md` file and any other document dumped during the `plan` step.
- The `tasks.md` file with existing tasks if present.

#### Output

A list of tasks to proceed with the implementation of the product (`tasks.md`).

#### Generated artifacts

- `tasks.md` - List of tasks grouped in phases to cover the implementation.

> **NEXT STEP**
>
> Run the `analyze` or `implement` prompts to carry on with the implementation of the solution.

### 7. Analyze (optional)

> [!NOTE]
> Run a final check considering the constitution, specifications, plan and architecture, seeking for ambiguities and missing constraints and spotting inconsistencies and gaps.
>
> It won't update any document but generat a final report for the user to review before jumping to the implementation.

| Prompt | Requirement | Manual Step | Agent Step | Next Step | Artifacts |
| ------ | ----------- | ----------- | ---------- | --------------- | ----------- |
| speckit.analyze | The `spec.md`, `plan.md` and `architecture.md` files must be present. | Yes | Yes | Implement | Yes |

#### Outline

This is a **validation step** that will merge:

- Our constitution guidelines.
- The requirements specification.
- The implementation plan and architect design.
- The implementation tasks.

It will look for contradictions and gaps in the coverage of the mandatory constraints stated as part of the previous documents.

It **won't update any document**, but it will spit out a **report** where the end user can identify those inconsistencies and act accordingly, amending the needed documents (architecture, plan, tasks, etc) before the final implementation step:

![analysis-report-01](./docs/pics/analysis_report_01.png)

![analysis-report-02](./docs/pics/analysis_report_02.png)

![analysis-report-03](./docs/pics/analysis_report_03.png)

> [!TIP]
> Review the report and amend the **architecture and tasks** accordingly before moving forward to the `implementation` step.
>
> We can even ask the agent to roll out recommended remediations:
>
> ![apply-remediations](./docs/pics/fix_analysis_findings.png)

#### Context

The context for this step is enriched with:

- The `*.constitution.md` files.
- The `manifest.md` file.
- The `spec.md` file created during the `specify` step.
- The `plan.md` and `architecture.md` files dumped during the `plan` step.
- The `tasks.md` file with existing tasks if present.

#### Output

A report identifying missing coverage and inconsistency among the requirements, the architecture and the implementation tasks. The report is presented in the comman line and also dumped into a `checklist/analysis_report.md` file for further inspection.

#### Generated artifacts

- `checklist/analysis_report.md` with the generated report.

> **NEXT STEP**
>
> Fix the inconsistencies in the implementation plan/tasks.
>
> Run the `implement` prompts to carry on with the implementation of the solution.

### 8. Implement

> [!NOTE]
> Implement the tasks by executing them automatically in parallel. Do it in phases, enhancing *MVP* first. Option to run tests before proceeding with further implementation. Bolster **Human-in-the-loop** to control implementation process.

| Prompt | Requirement | Manual Step | Agent Step | Next Step | Artifacts |
| ------ | ----------- | ----------- | ---------- | --------------- | ----------- |
| speckit.implement | The `spec.md`, `plan.md`, `architecture.md` and `tasks.md` files must be present. | Yes | Yes | N/A | Yes |

#### Outline

This is the last step of the process. It is an autonomous step but encouraging a *human-in-the-loop* control where the user should confirm or skip certain actions, like running tests or moving forward to further implementation phases. The highlights of this step are:

- The agent will implement the specified tasks as stated in the `tasks.md` file, doing it in parallel where possible. **The number of feasible parallel tasks is enforced in the implementation agent**.
- It is intended to force the agent to **stop and ask** when:
  - A test can be executed.
  - A phase is completed and further implementation phases can be tackled.
- The `quickstart.md` file should list out the used technology stack versions and commands to start off with the released products.
- If you are not happy with the produced output:
  - Amend them yourself.
  - Ask the agent to do the amendments.
  - Update the previous documentation and iterate over the process (task phase, design phase, etc).

> [!CAUTION]
> Do not rely 100% on the generated output. Always review the code before using it in a production-like environment. Even if there are tests and the tests pass well, it is worth to double-check the code and understand what it is doing.
>
> Think that in the near future you may be needing to amend the code yourself without the help of any AI assistance!

#### Context

The context for this step is enriched with:

- The `*.constitution.md` files.
- The `manifest.md` file.
- The `spec.md` file created during the `specify` step.
- The `plan.md`, `architecture.md` and design related files dumped during the `plan` step.
- The `tasks.md` file with existing tasks.

#### Output

The code with the implementaiton must be generated during this step.

#### Generated artifacts

- All the code with the tests and the implementation of the requested requirements must be dumped during this phase, based upon the output of the previous steps (spec, plan, etc).

> **NEXT STEP**
>
> This is the last step. Finish the process or iterate over any of the previous steps and resume the process from there.

<a name="conclusions"></a>

## :page_with_curl: Conclusions

The workflow outstands in the following areas:

- **Validations and analysis** - Thanks to the check and analysis steps, and leveraging the native capacity of the LLMs to summarize and criss-cross information from different sources, it is straight forward to identify gaps and ambiguities, bolstering the whole development process by shift-lefting the detection of mismatches before reaching out the implementation phase.
- **Audit and tracing** - Losing the capacity to understand what the LLM is doing is one of the main pain-points when using GenAI assets. But the process enforce a step-by-step flow that oblige the agent to write down in files the output of every single step. So after each phase, it is simple to review those outputs and validate them before continuing, or use them for further purposes in audits or for tracing the process.
- **Guidelines and customization** - Fine-tuning when using AI agents and LLM models is important since it improves accuracy and reduce hallucinations. The proposed workflow helps with this by streamlining the usage of custom guidelines and rules through the *constitutions*.

As the downside, the development team applying this workflow should assess the backlash and effort due to the below considerations:  

- **Increased complexity** - The workflow is not simple. It is composed of several steps that generate multiple outputs. Understanding how it works is crucial to succeed when using it.
- **Upfront fine-tuning** - The more refined the assets in the workflow are (custom agents, constitutions, skills, etc), the better the results. This requires some fine-tuning and customization in advance to adjust the agents and the custom guidelines. It is possible to use some generic setup, but the results will improve a lot if the used resources are tailored to specific domains.

<a name="references"></a>

## :telescope: References

Some useful links and references used for this work can be found below:

- [spec-kit](https://github.com/github/spec-kit) developed by GitHub.
- Additional information on how to use the [GitHub spec-kit for Azure AVM](https://azure.github.io/Azure-Verified-Modules/experimental/ai-assisted-sol-dev/sdd/).
- [SDD with Claude Code](https://boristane.com/blog/how-i-use-claude-code/).
