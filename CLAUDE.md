# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Temporal Java SDK sandbox application demonstrating basic workflow and activity patterns. The project uses Java 21, Maven, and Temporal SDK 1.40.0 (set by the `temporal.version` property in `pom.xml`).

## Build and Test Commands

The build requires Maven 3.6.3+ and Java 21+; `maven-enforcer-plugin` fails it early otherwise.

```bash
# Build the project
mvn clean install

# Run tests
mvn test

# Run a single test class
mvn test -Dtest=HelloWorldWorkflowTest

# Run a single test method
mvn test -Dtest=HelloWorldWorkflowTest#testIntegrationGetGreeting
```

## Running the Application

1. Start the Temporal server:
```bash
temporal server start-dev --db-filename temporal-sandbox.db
```

2. Start the worker (listens for workflows on the task queue):
```bash
mvn exec:java -Dexec.mainClass="helloworldapp.HelloWorldWorker"
```

3. Initiate a workflow execution (in a separate terminal):
```bash
mvn exec:java -Dexec.mainClass="helloworldapp.InitiateHelloWorld"
```

## Durability Demo

`helloworldapp.durability` contains a second, multi-step workflow (`DurableOrderWorkflow`) built
specifically to demonstrate Temporal's durability guarantee: a Workflow Execution's progress
lives in the Temporal Server's history, not in any Worker's memory.

- `./scripts/demonstrate-durability.sh` runs a live demo against a real Temporal Server: it
  starts an order, `kill -9`s the Worker process mid-execution, starts a brand new Worker
  process, and shows the order finish without redoing completed steps.
- `DurableOrderWorkflowDestructionTest` is the automated equivalent: it hands a completed
  execution's history to a second Worker that has never seen the order (no Activities
  registered) and asserts that Worker can deterministically reconstruct the whole execution via
  `Worker.replayWorkflowExecution`, using nothing but that history.

## Test Coverage

`mvn test` runs with the `jacoco-maven-plugin` attached (`prepare-agent` + `report`, both bound
to the `test` phase) and writes an HTML/CSV report to `target/site/jacoco/`. Read
`target/site/jacoco/jacoco.csv` for per-class numbers, or the HTML report for line-by-line
detail.

The CLI entry points (`HelloWorldWorker`, `InitiateHelloWorld`, `DurableOrderWorker`,
`InitiateDurableOrder`, `CheckDurableOrderStatus`) are excluded from the report via
`<excludes>` in the `report` execution's `<configuration>` -- each just wires a real
`WorkflowServiceStubs` to a live Temporal Server that a unit test doesn't have, and the logic
they call is unit-tested directly (`DurableOrderStatusChecker` for `CheckDurableOrderStatus`;
the Workflow/Activity implementations for the rest). Everything else -- both Workflow
implementations, both Activity implementations, and `DurableOrderStatusChecker` -- sits at 95%+
instruction/line coverage and 100% method coverage.

The remaining uncovered lines are in `DurableOrderStatusChecker` and are deliberately left that
way rather than forced: the `default` arm of its `WorkflowExecutionStatus` switch only runs for
`UNSPECIFIED` or a continued-as-new execution, neither of which any workflow here produces, and
`failureReason`'s "no failure recorded" fallback only runs if `getResult()` returns normally for
an execution the switch has already established failed/was canceled/timed out/was terminated --
which cannot happen. Don't add a test (or, worse, change production code) just to paint these
green; if a future change makes either path reachable, cover it then.

When adding a Workflow or Activity implementation, add tests for it in the same pass so coverage
doesn't regress -- there's no CI enforcing a threshold, so this is the only check.

## Dependency CVE Overrides

The Temporal SDK pins Jackson, Micrometer and Guava (and `temporal-testing` pins json-smart via
json-path) to versions with known CVEs. `pom.xml` overrides them through `<dependencyManagement>`, using the
`*.override.version` properties; each property's comment lists Temporal's original pin and the CVEs
it fixes. On each upgrade, an override moves to the latest stable release of the library's current
major version, not merely the lowest that fixes the CVEs: the compatibility tests below are what make
tracking upstream safe. Five tests guard them:

- `CveOverrideGuardTest` reads the POM of every jar on the test classpath and fails once any of them
  pins a version at or above an override. That means the override is redundant, or would silently
  downgrade a newer Temporal: remove or raise it as the failure message says. Expect this when
  bumping `temporal.version`. Guava's `-android`/`-jre` suffixes are ignored when comparing.
- `PayloadConverterCompatibilityTest` checks the overridden Jackson still encodes and decodes
  payloads exactly as Jackson 2.15.4 (which wrote existing histories) did. The
  `payload-fixture-on-upstream-jackson` Surefire execution re-runs it on 2.15.4 itself, so
  `mvn test` runs it twice.
- `MicrometerMetricsCompatibilityTest` exercises Temporal's `MicrometerClientStatsReporter` against
  the overridden Micrometer.
- `JsonSmartOverrideTest` reads JSON through json-path on the overridden json-smart, and checks strict
  parsing rejects the deeply nested objects behind CVE-2024-57699 instead of overflowing the stack
  (it fails on 2.5.1).
- `GuavaOverrideTest` deserializes a one-entry `CompactHashMap` stream whose element count is
  inflated to ~2^30, and checks that allocates under 64 MB instead of sizing arrays for the claimed
  count (CVE-2026-102554; it fails on 33.4.8). Temporal itself running on the overridden Guava is
  covered by the Workflow tests.

## Temporal Architecture

This codebase follows the standard Temporal pattern with clear separation between Workflows and Activities:

### Core Components

- **Workflow Interface** (`@WorkflowInterface`): Defines the workflow contract with `@WorkflowMethod` for the entry point
- **Workflow Implementation**: Orchestrates activities using activity stubs created via `Workflow.newActivityStub()`. Workflows are deterministic and must not contain non-deterministic operations.
- **Activity Interface** (`@ActivityInterface`): Defines the activity methods
- **Activity Implementation**: Contains the actual business logic that can have side effects (I/O, database calls, external API calls)

### Key Patterns

1. **Task Queue**: Defined in `Shared.HELLO_WORLD_TASK_QUEUE` - used to route workflows to workers
2. **Activity Stubs**: Created in workflow implementations with `ActivityOptions` (must specify timeouts like `setStartToCloseTimeout`)
3. **Worker Registration**: Workers must register both workflow implementation types and activity implementation instances
4. **Client Execution**: Clients create workflow stubs with `WorkflowOptions` (specifying workflow ID and task queue) to start executions

### Testing Approach

The project uses `temporal-testing` with JUnit 6 (Jupiter, version from the `junit.version` property and
`junit-bom`) and its `TestWorkflowExtension`. temporal-testing itself is built against JUnit 5.9;
`TestWorkflowExtensionCompatibilityTest` checks the extension still works on JUnit 6, including its
failure-only `TestWatcher` path:
- **Integration tests**: Use real activity implementations with `TestWorkflowExtension`
- **Mocked tests**: Use Mockito to mock activities with `mock(ActivityClass.class, withSettings().withoutAnnotations())`

## Code Style Guidelines (from .github/copilot/prompt.md)

- Apply SOLID principles (Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion)
- Use constructor injection over field injection for dependency injection
- Keep code readable with meaningful names, simple design, and appropriate conciseness
- Write Javadocs for public classes and methods
- Use JUnit and Mockito for testing
- Comments should explain *why*, not *what*