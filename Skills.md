# Skills

This catalogue covers all **40 skills** in the full preview pack. **Basic** includes the nine rows marked Basic + Full. Use the full pack or select individual skills in a custom pack to get the remaining tools. Each page documents its inputs, outputs, steps and gates.

[Discovery and planning](#discovery-and-planning) · [Specification and design](#specification-and-design) · [Build and review](#build-and-review) · [QA and release](#qa-and-release) · [Routing and operations](#routing-and-operations)

[Workflow map](Workflow-map) · [Install the pack](Install-and-connect-agents) · [CLI quick reference](CLI-quick-reference)

## Discovery and planning

| Skill | Job | Pack |
| --- | --- | --- |
| [`hx-idea`](hx-idea) | Turns a one-sentence idea into a checked idea card (idea.toon) after at most five questions, with the author and id set by hx | Basic + Full |
| [`hx-opportunity`](hx-opportunity) | Explores a captured idea into an opportunity solution tree (opportunities, solutions, experiments) and jobs to be done, each opportunity with evidence or a hypothesis mark, and writes opportunities.toon | Basic + Full |
| [`hx-discover`](hx-discover) | Turns raw requirements into at least two solution options with trade-offs and a prioritised list of stakeholder questions, before any spec is written | Full |
| [`hx-prfaq`](hx-prfaq) | Writes the product vision as an Amazon-style PRFAQ: all eight press-release fields, at least three external and three internal FAQ entries, and non-goals, then renders prfaq | Full |
| [`hx-goals`](hx-goals) | Sets the product goal and OKR objectives and records measurable key results, each with a metric, numeric baseline and target, unit and deadline, in goals.toon | Full |
| [`hx-impact-map`](hx-impact-map) | Builds initiatives with impact mapping (goal, actor, impact, deliverable), each tied to a key result, with a bet size, in initiatives.toon | Full |
| [`hx-story-map`](hx-story-map) | Builds the story map: the user activities left to right, epics under initiatives, features under epics, and the release lines R0 walking skeleton, R1 MVP and R2 later, so that R0 covers every activity | Full |
| [`hx-decompose`](hx-decompose) | Decomposes features into stories worded in the project's configured requirements and criteria standards, with acceptance criteria, estimate, layers and release line, and checks INVEST, vertical slicing and size | Full |
| [`hx-split`](hx-split) | Splits one oversized or horizontal story into thin vertical slices with SPIDR (Spike, Paths, Interfaces, Data, Rules), proposed by hx and recorded as new stories | Full |
| [`hx-estimate`](hx-estimate) | Proposes a story-point estimate (1, 2, 3, 5, 8, 13, 21) for each story with a rationale based on comparable stories, and records the estimate the person confirms | Full |
| [`hx-prioritize`](hx-prioritize) | Prioritises the stories with WSJF, RICE, MoSCoW or Kano: the agent proposes inputs, hx computes the scores and ranks backlog.toon, and a rank that does not follow the scores fails the check | Full |
| [`hx-sprint-plan`](hx-sprint-plan) | Plans a sprint: hx checks the Definition of Ready of every story, builds sprints/S-NN.toon with a Sprint Goal from the capacity of people and agents and the velocity in telemetry, records verification evidence, checks the Definition of Done and closes the sprint | Full |

## Specification and design

| Skill | Job | Pack |
| --- | --- | --- |
| [`hx-constitution`](hx-constitution) | Writes the project's immutable principles, gets them approved by a second person, and checks any plan or spec against them | Full |
| [`hx-spec`](hx-spec) | Turns a ticket or feature request into a checked spec artifact: requirements, acceptance criteria, scenarios, no blocking questions, submitted for review | Basic + Full |
| [`hx-spec-review`](hx-spec-review) | Reviews a spec artifact for planning gaps: missing actors, missing business rules, untestable or vague criteria, unclear scope and ambiguity that would block design | Full |
| [`hx-architecture`](hx-architecture) | Records architecture decisions (ADRs) and components in the spec artifact, each linked to the requirements that drive it, after comparing real options | Full |
| [`hx-ux`](hx-ux) | Describes the user flows and the states of every screen (empty, loading, error, partial, success) for a spec, including accessibility notes | Full |
| [`hx-blind-cases`](hx-blind-cases) | Hunts for what the spec forgot: omitted actors, failure and recovery dimensions, and operational concerns | Full |
| [`hx-edge-cases`](hx-edge-cases) | Hunts boundary values, timing, ordering and partial failures around behaviour the spec already specifies | Full |

## Build and review

| Skill | Job | Pack |
| --- | --- | --- |
| [`hx-branch`](hx-branch) | Creates the working branch for one ticket in every repository the ticket touches, from the right base, and checks that each branch matches the ticket and the spec | Full |
| [`hx-implement`](hx-implement) | Implements an approved spec task by task, with tests, only while the scope approval is current | Basic + Full |
| [`hx-quality-gate`](hx-quality-gate) | Reviews a finished diff against the repository's own patterns, records typed findings, fixes only safe local ones and writes a report | Basic + Full |
| [`hx-code-review`](hx-code-review) | Reviews a diff against the spec, the tests and the contracts: does the change do what the requirements say, is each requirement covered by a test, and are contracts untouched or versioned | Full |
| [`hx-bug-hunt`](hx-bug-hunt) | Finds concrete defects in code and tests where the source and a test or a run can prove them, and records them as typed findings | Full |
| [`hx-security`](hx-security) | Reviews a diff or a spec for security problems: injection, authentication and authorization gaps, secret exposure, unsafe input handling and risky dependencies, and records threats and findings | Full |
| [`hx-simplify`](hx-simplify) | Simplifies and cleans code without changing behaviour: removes dead code and duplication, flattens nesting, clarifies names, with the checks green before and after | Full |
| [`hx-verify`](hx-verify) | Verifies a finished implementation against its spec: the checks pass and every MUST requirement is traced to a criterion and test | Basic + Full |
| [`hx-commit`](hx-commit) | Writes a Conventional Commit citing the ticket and REQ ids and creates it only after its own approval | Basic + Full |

## QA and release

| Skill | Job | Pack |
| --- | --- | --- |
| [`hx-test-cases`](hx-test-cases) | Derives test cases from the spec's criteria and scenarios before code, each with a level and a command, and records them in the artifact's test plan | Full |
| [`hx-qa`](hx-qa) | Builds a risk-based QA plan with smoke, regression and exploratory scopes and the evidence each needs | Full |
| [`hx-test-gen`](hx-test-gen) | Generates a test for an uncovered criterion and filters it with real build, repeat and mutation checks | Full |
| [`hx-release`](hx-release) | Judges release readiness for a ticket across all affected repositories: commits cite the ticket, approvals are current, the quality report passes, integrity holds, CI is green, repositories are ready in the right order, and the pull request bodies are ready | Full |
| [`hx-retro`](hx-retro) | Runs a retrospective from evidence: telemetry, findings, approvals and git history show what went well and what hurt, the team adds context, and at most three owned actions are written down | Full |

## Routing and operations

| Skill | Job | Pack |
| --- | --- | --- |
| [`hx-flow`](hx-flow) | Routes a request to the single hx skill that handles it and starts that skill | Basic + Full |
| [`hx-orchestrate`](hx-orchestrate) | Leads one ticket through every phase in order, starting exactly one skill per phase and stopping at each approval | Full |
| [`hx-doctor`](hx-doctor) | Checks the health of the hx install, links, AGENTS.md block, configs, skills and record integrity, and applies only the fixes hx itself prints | Full |
| [`hx-coach`](hx-coach) | Reads local telemetry and shows where work gets stuck: steps that are redone, gates that fail often, budgets that are exceeded, halts that wait long | Full |
| [`hx-skill-eval`](hx-skill-eval) | Measures how well a skill works: runs the contract check, scores how reliably its trigger phrases route to it (precision and recall) and, when a runner is configured, compares pass rates with and without the skill | Full |
| [`hx-improve`](hx-improve) | Ranks workflow failure signals and proposes small measured edits to skills and flows | Full |
| [`hx-tour`](hx-tour) | A three-step walkthrough of hx for new users: start, done, resume | Basic + Full |
