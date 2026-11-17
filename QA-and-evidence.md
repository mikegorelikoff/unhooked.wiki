# QA and evidence

The QA workflow connects requirements and tests to recorded evidence for a particular spec version and commit.

1. Use [hx-test-cases](hx-test-cases) to design a test plan from criteria and scenarios.
2. Use [hx-qa](hx-qa) to decide smoke, regression and exploratory scope based on risk.
3. Run automated cases with `hx qa run --repeats 3` and read `hx qa report`. The report ties local test output and exit status to the case and tested revision.
4. Treat mixed pass and fail outcomes as flaky. A quarantined case is excluded from evidence until reviewed and released.
5. Use [hx-verify](hx-verify) to check coverage and final results before [hx-release](hx-release).

Mutation checks use a project adapter in `.agents/custom/mutation.toon`. Generated test candidates use `.agents/custom/test-generator.toon` and a currently surviving mutant. [hx-test-gen](hx-test-gen) evaluates candidates against build, repeat and mutation checks. A passing candidate is evidence for review and normal implementation.

A human reviewer with the QA role and a signing key can record a signed verdict with `hx qa verdict`. Use `hx qa report` to find evidence IDs. New commits, spec versions or case changes can make the evidence stale.

## Test generation adapters

For `hx-test-gen`, configure `.agents/custom/test-generator.toon` with the `unhooked/test-generator@1` schema and `generate`, `build`, `test` and `kill` commands. Choose a criterion without a runnable test and a surviving mutant from current evidence. The generator receives the criterion ID, criterion text and mutant ID as positional arguments and prints the candidate source to stdout. The `build`, `test` and `kill` commands receive the candidate's absolute path and the mutant ID. The last command exits 0 only if the candidate kills that mutant.

Run `hx qa mutate` with the project's mutation adapter before asking for a test against a surviving mutant. For example, using a criterion and mutant ID from your project:

```sh
hx qa generate --criterion AC-DEMO-001-02 --mutant retry-timeout --repeats 3
```

Review generated evidence with `hx qa report`. [hx-test-gen](hx-test-gen)
