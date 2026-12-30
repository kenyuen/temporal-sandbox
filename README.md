# Temporal Java SDK Sandbox

A practical Java 25 sandbox for learning the [Temporal Java SDK](https://github.com/temporalio/java-sdk). It demonstrates the full Temporal execution model:

- A client starts a Workflow through the Temporal Server.
- A Worker polls a Task Queue and executes Workflow or Activity code.
- The Server records Workflow events and results in durable history.
- A new or replacement Worker can continue the same Workflow without restarting completed work.

The project contains two examples:

| Example | Purpose | Task Queue |
| --- | --- | --- |
| Hello World | Smallest Workflow-to-Activity round trip | `HelloWorldTaskQueue` |
| Durable Order | Multi-step execution with queries and worker replacement | `DurableOrderTaskQueue` |

## Architecture

```mermaid
flowchart LR
    subgraph Clients["Java client processes"]
        HC["InitiateHelloWorld"]
        DC["InitiateDurableOrder"]
        QC["CheckDurableOrderStatus"]
    end

    subgraph Hello["Hello World example"]
        HW["HelloWorldWorker"]
        W1["HelloWorldWorkflowImpl"]
        A1["HelloWorldActivitiesImpl"]
    end

    subgraph Order["Durable order example"]
        OW["DurableOrderWorker<br/>one or more JVM processes"]
        W2["DurableOrderWorkflowImpl"]
        A2["OrderActivitiesImpl"]
    end

    TS["Temporal Server"]
    DB[(Persistent history<br/>and state)]
    UI["Temporal Web UI"]

    HC -->|gRPC: start HelloWorldWorkflow| TS
    DC -->|gRPC: start DurableOrderWorkflow| TS
    QC -->|gRPC: describe / query| TS

    TS -->|Workflow Tasks| HW
    HW --> W1
    W1 -->|Activity Task| TS
    TS -->|Activity Task| HW
    HW --> A1
    A1 -->|result| TS
    TS -->|resume Workflow| HW
    HW -->|result| TS

    TS -->|Workflow and Activity Tasks| OW
    OW --> W2
    W2 -->|validate, reserve, charge,<br/>ship, confirm| TS
    TS -->|dispatch Activity Tasks| OW
    OW --> A2
    A2 -->|completion| TS
    TS -->|continue or replay<br/>after restarts| OW

    TS <-->|durably persist events| DB
    TS --- UI
```

### Execution principles

- **Workflow code is orchestration.** It calls Activities and may use Workflow timers, queries, retries, and signals. It must remain deterministic.
- **Activity code is where side effects belong.** Inventory, payment, shipping, logging, I/O, and external service calls belong in Activities.
- **The Server owns execution state.** Worker JVM memory is transient; Workflow Events and completed Activity results are recorded by Temporal.
- **Workers poll Task Queues.** The Hello World and durability examples use separate queues, as defined in `Shared`.
- **Recovery is replay-based.** A replacement Worker reconstructs a Workflow by replaying recorded events; it does not resume Java objects from the crashed process.

## Project layout

```text
src/main/java/helloworldapp/
├── Shared.java                         Task Queue constants
├── HelloWorldWorkflow.java             Workflow contract
├── HelloWorldWorkflowImpl.java         Greeting orchestration
├── HelloWorldActivities.java           Activity contract
├── HelloWorldActivitiesImpl.java       Greeting implementation
├── HelloWorldWorker.java               Registers and starts the Worker
└── InitiateHelloWorld.java             Starts a synchronous example Workflow

src/main/java/helloworldapp/durability/
├── DurableOrderWorkflow.java           Workflow contract and status query
├── DurableOrderWorkflowImpl.java       Five-step fulfillment orchestration
├── OrderActivities.java                Side-effectful order operations
├── OrderActivitiesImpl.java            Order operation implementations
├── DurableOrderWorker.java             Registers the durability demo
├── InitiateDurableOrder.java           Starts an asynchronous order
└── CheckDurableOrderStatus.java        Queries status or reads the final result

src/test/java/                            Workflow, replay, status, and dependency guards
scripts/demonstrate-durability.sh         Automated live worker-kill demo
```

## Prerequisites

- Java 25 or later
- Maven 3.6.3 or later
- [Temporal CLI](https://docs.temporal.io/cli)
- A local Temporal Server

Verify the tools:

```bash
java -version
mvn -version
temporal -v
```

## Build

```bash
mvn clean install
```

The Maven Enforcer Plugin requires Java 25 and Maven 3.6.3 or later.

## Run the Hello World example

1. Start the local Temporal Server:

   ```bash
   temporal server start-dev --db-filename temporal-sandbox.db
   ```

   The development server typically exposes the Web UI at `http://localhost:8233`.

2. Start the Hello World Worker in a second terminal:

   ```bash
   mvn exec:java -Dexec.mainClass="helloworldapp.HelloWorldWorker"
   ```

3. Start the Workflow in a third terminal:

   ```bash
   mvn exec:java -Dexec.mainClass="helloworldapp.InitiateHelloWorld"
   ```

The client prints a result such as `HelloWorldWorkflowID Hello World!`.

## Run the durable order demo

The live script starts an order, destroys the first Worker process with `kill -9`, starts a new Worker, and verifies that steps already completed are not repeated.

Terminal 1:

```bash
temporal server start-dev --db-filename temporal-sandbox.db
```

Terminal 2:

```bash
./scripts/demonstrate-durability.sh
```

The script:

1. Starts `DurableOrderWorker`.
2. Starts a `DurableOrderWorkflow` execution.
3. Waits until validation and inventory reservation complete.
4. Kills the first Worker process.
5. Starts a completely new Worker process.
6. Continues payment, shipping, and confirmation.
7. Verifies that the first Worker ran only steps 1-2 and the replacement ran only steps 3-5.

You can also run the components manually:

```bash
# Start a durable Worker
mvn exec:java -Dexec.mainClass="helloworldapp.durability.DurableOrderWorker"

# Start an order asynchronously
mvn exec:java \
  -Dexec.mainClass="helloworldapp.durability.InitiateDurableOrder" \
  -Dexec.args="ORDER-001"

# Query or retrieve the order result
mvn exec:java \
  -Dexec.mainClass="helloworldapp.durability.CheckDurableOrderStatus" \
  -Dexec.args="DurableOrder-ORDER-001"
```

The automated replay test provides a server-independent equivalent:

```bash
mvn test -Dtest=DurableOrderWorkflowDestructionTest
```

## Testing

Run the complete test suite:

```bash
mvn test
```

Run an individual test class or method:

```bash
mvn test -Dtest=HelloWorldWorkflowTest
mvn test -Dtest=HelloWorldWorkflowTest#testIntegrationGetGreeting
```

The suite includes:

- Workflow and Activity integration tests through `TestWorkflowExtension`
- A Worker-crash/replay reconstruction test
- Status and result handling tests
- JUnit 6 compatibility checks for Temporal Testing
- Payload, metrics, JSON, and Guava compatibility guards
- Dependency pin guards for known CVEs

## Coverage

`mvn test` attaches JaCoCo and writes:

- HTML: `target/site/jacoco/index.html`
- CSV: `target/site/jacoco/jacoco.csv`

The core Workflow implementations, Activity implementations, and `DurableOrderStatusChecker` are at 95%+ instruction/line coverage and 100% method coverage.

Thin `main()` classes that require a live Temporal Server are excluded from JaCoCo:

- `HelloWorldWorker`
- `InitiateHelloWorld`
- `DurableOrderWorker`
- `InitiateDurableOrder`
- `CheckDurableOrderStatus`

Their surrounding logic is tested directly. Defensive status branches that are unreachable for these workflows are intentionally not forced to 100% coverage.

## Dependency security

The project uses Temporal Java SDK 1.40.0 and overrides selected transitive dependency pins in `pom.xml`:

| Library | Purpose |
| --- | --- |
| Jackson | Payload serialization compatibility |
| Micrometer | Metrics reporter compatibility |
| json-smart | Safe JSON parsing |
| Guava | Collection deserialization robustness |
| Protobuf | JDK 25 compatibility |

Compatibility tests verify that the overridden versions remain safe and compatible with Temporal. `CveOverrideGuardTest` also fails if an upstream Temporal pin becomes high enough that an override is stale or silently downgrades a newer dependency.
