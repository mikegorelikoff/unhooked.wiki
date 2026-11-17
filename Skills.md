# Skills

This catalogue covers the 40 skills in the full pack of the public preview. Each page shows when to choose it, an example, how to start it, its inputs, outputs and step checks.

[Workflow map](Workflow-map) · [Install the pack](Install-and-connect-agents)

## Discovery and planning

| Skill | Job |
| --- | --- |
| [`hx-idea`](hx-idea) | Turns a one-sentence idea into a checked idea card (idea.toon) after at most five questions, with the author and id set by hx |
| [`hx-opportunity`](hx-opportunity) | Explores a captured idea into an opportunity solution tree (opportunities, solutions, experiments) and jobs to be done, each opportunity with evidence or a hypothesis mark, and writes opportunities.toon |
| [`hx-discover`](hx-discover) | Turns raw requirements into at least two solution options with trade-offs and a prioritised list of stakeholder questions, before any spec is written |
| [`hx-prfaq`](hx-prfaq) | Writes the product vision as an Amazon-style PRFAQ: all eight press-release fields, at least three external and three internal FAQ entries, and non-goals, then renders prfaq |
| [`hx-goals`](hx-goals) | Sets the product goal and OKR objectives and records measurable key results, each with a metric, numeric baseline and target, unit and deadline, in goals.toon |
| [`hx-impact-map`](hx-impact-map) | Builds initiatives with impact mapping (goal, actor, impact, deliverable), each tied to a key result, with a bet size, in initiatives.toon |
| [`hx-story-map`](hx-story-map) | Builds the story map: the user activities left to right, epics under initiatives, features under epics, and the release lines R0 walking skeleton, R1 MVP and R2 later, so that R0 covers every activity |
| [`hx-decompose`](hx-decompose) | Decomposes features into stories worded in the project's configured requirements and criteria standards, with acceptance criteria, estimate, layers and release line, and checks INVEST, vertical slicing and size |
| [`hx-split`](hx-split) | Splits one oversized or horizontal story into thin vertical slices with SPIDR (Spike, Paths, Interfaces, Data, Rules), proposed by hx and recorded as new stories |
| [`hx-estimate`](hx-estimate) | Proposes a story-point estimate (1, 2, 3, 5, 8, 13, 21) for each story with a rationale based on comparable stories, and records the estimate the person confirms |
| [`hx-prioritize`](hx-prioritize) | Prioritises the stories with WSJF, RICE, MoSCoW or Kano: the agent proposes inputs, hx computes the scores and ranks backlog.toon, and a rank that does not follow the scores fails the check |
| [`hx-sprint-plan`](hx-sprint-plan) | Plans a sprint: hx checks the Definition of Ready of every story, builds sprints/S-NN.toon with a Sprint Goal from the capacity of people and agents and the velocity in telemetry, records verification evidence, checks the Definition of Done and closes the sprint |

## Specification and design

| Skill | Job |
| --- | --- |
| [`hx-constitution`](hx-constitution) | Writes the project's immutable principles, gets them approved by a second person, and checks any plan or spec against them |
| [`hx-spec`](hx-spec) | Turns a ticket or feature request into a checked spec artifact: requirements, acceptance criteria, scenarios, no blocking questions, submitted for review |
| [`hx-spec-review`](hx-spec-review) | Reviews a spec artifact for planning gaps: missing actors, missing business rules, untestable or vague criteria, unclear scope and ambiguity that would block design |
| [`hx-architecture`](hx-architecture) | Records architecture decisions (ADRs) and components in the spec artifact, each linked to the requirements that drive it, after comparing real options |
| [`hx-ux`](hx-ux) | Describes the user flows and the states of every screen (empty, loading, error, partial, success) for a spec, including accessibility notes |
| [`hx-blind-cases`](hx-blind-cases) | Hunts for what the spec forgot: omitted actors, failure and recovery dimensions, and operational concerns |
| [`hx-edge-cases`](hx-edge-cases) | Hunts boundary values, timing, ordering and partial failures around behaviour the spec already specifies |

## Build and review

| Skill | Job |
| --- | --- |
| [`hx-branch`](hx-branch) | Creates the working branch for one ticket in every repository the ticket touches, from the right base, and checks that each branch matches the ticket and the spec |
| [`hx-implement`](hx-implement) | Implements an approved spec task by task, with tests, only while the scope approval is current |
| [`hx-quality-gate`](hx-quality-gate) | Reviews a finished diff against the repository's own patterns, records typed findings, fixes only safe local ones and writes a report |
| [`hx-code-review`](hx-code-review) | Reviews a diff against the spec, the tests and the contracts: does the change do what the requirements say, is each requirement covered by a test, and are contracts untouched or versioned |
| [`hx-bug-hunt`](hx-bug-hunt) | Finds concrete defects in code and tests where the source and a test or a run can prove them, and records them as typed findings |
| [`hx-security`](hx-security) | Reviews a diff or a spec for security problems: injection, authentication and authorization gaps, secret exposure, unsafe input handling and risky dependencies, and records threats and findings |
| [`hx-simplify`](hx-simplify) | Simplifies and cleans code without changing behaviour: removes dead code and duplication, flattens nesting, clarifies names, with the checks green before and after |
| [`hx-verify`](hx-verify) | Verifies a finished implementation against its spec: the checks pass and every MUST requirement is traced to a criterion and test |
| [`hx-commit`](hx-commit) | Writes a Conventional Commit citing the ticket and REQ ids and creates it only after its own approval |

## QA and release

| Skill | Job |
| --- | --- |
| [`hx-test-cases`](hx-test-cases) | Derives test cases from the spec's criteria and scenarios before code, each with a level and a command, and records them in the artifact's test plan |
| [`hx-qa`](hx-qa) | Builds a risk-based QA plan with smoke, regression and exploratory scopes and the evidence each needs |
| [`hx-test-gen`](hx-test-gen) | Generates a test for an uncovered criterion and filters it with real build, repeat and mutation checks |
| [`hx-release`](hx-release) | Judges release readiness for a ticket across all affected repositories: commits cite the ticket, approvals are current, the quality report passes, integrity holds, CI is green, repositories are ready in the right order, and the pull request bodies are ready |
| [`hx-retro`](hx-retro) | Runs a retrospective from evidence: telemetry, findings, approvals and git history show what went well and what hurt, the team adds context, and at most three owned actions are written down |

## Routing and operations

| Skill | Job |
| --- | --- |
| [`hx-flow`](hx-flow) | Routes a request to the single hx skill that handles it and starts that skill |
| [`hx-orchestrate`](hx-orchestrate) | Leads one ticket through every phase in order, starting exactly one skill per phase and stopping at each approval |
| [`hx-doctor`](hx-doctor) | Checks the health of the hx install, links, AGENTS.md block, configs, skills and record integrity, and applies only the fixes hx itself prints |
| [`hx-coach`](hx-coach) | Reads local telemetry and shows where work gets stuck: steps that are redone, gates that fail often, budgets that are exceeded, halts that wait long |
| [`hx-skill-eval`](hx-skill-eval) | Measures how well a skill works: runs the contract check, scores how reliably its trigger phrases route to it (precision and recall) and, when a runner is configured, compares pass rates with and without the skill |
| [`hx-improve`](hx-improve) | Ranks workflow failure signals and proposes small measured edits to skills and flows |
| [`hx-tour`](hx-tour) | A three-step walkthrough of hx for new users: start, done, resume |
