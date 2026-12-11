# A2MaTeX

**Build Android automation visually. Publish reusable tools. Run them across devices.**

A2MaTeX is an Android automation platform that connects workflow creators with people who want ready-to-run automation tools.

Creators build and test workflows in **Studio**, then submit them for distribution through the **Marketplace**. Customers use the **Launcher** to configure and run purchased tools. A shared **Go Runtime** executes the workflows on connected Android devices, while the **Backend** manages publication, customer access, and execution authorization.

## What does a workflow do?

A workflow is a connected sequence of actions and conditions that describes an Android task.

For example, a workflow can:

- Launch an Android app.
- Find a UI element using its attributes.
- Tap, swipe, or enter text.
- Follow different branches based on screen content.
- Repeat actions using loops.
- Capture screenshots and report execution progress.

Workflow inputs let users configure a tool without changing its underlying logic.

## From creation to execution

### Create and test

A creator uses Studio’s visual editor to connect actions, configure inputs, and define conditions and loops. Studio uses the Runtime to test workflows against connected Android devices.

### Submit and publish

The creator submits a workflow through the Backend. The submitted version is captured for validation, compilation, and review. Approved releases are packaged and encrypted for distribution.

### Discover and purchase

The Marketplace is the web entry point for discovering automation tools and viewing product information. The Backend manages purchases and records which tools each customer can access.

### Configure and run

The customer opens a purchased tool in Launcher, supplies its inputs, and selects Android devices. Launcher obtains execution authorization from the Backend and passes the package and authorization to Runtime.

Runtime verifies the package and authorization, loads the workflow, and executes device actions through Android Debug Bridge (ADB). Users can monitor progress and pause, resume, or cancel execution.

## Repositories

| Component | Repository | Responsibility | Main technologies |
|---|---|---|---|
| **Studio** | [a2matex-ide](https://github.com/A2MaTex/a2matex-ide) | Desktop visual editor for creating, configuring, and testing workflows. | Electron, React, TypeScript, React Flow |
| **Backend** | [a2matex-be](https://github.com/A2MaTex/a2matex-be) | Accounts, workflow validation and review, release distribution, marketplace operations, and execution authorization. | NestJS, TypeScript, PostgreSQL, Prisma, Redis, Kafka |
| **Marketplace** | [a2matex-marketplace-fe](https://github.com/A2MaTex/a2matex-marketplace-fe) | Web interface for product discovery, product details, and marketplace account features. | React, JavaScript, Vite |
| **Launcher** | [a2matex-launcher](https://github.com/A2MaTex/a2matex-launcher) | Desktop client for accessing purchased tools, configuring inputs, selecting devices, and managing execution. | Electron, React, JavaScript |
| **Runtime** | [a2matex-runtime](https://github.com/A2MaTex/a2matex-runtime) | Local execution engine for Android device control, concurrent workflows, execution history, and progress streaming. | Go, Gin, SQLite, ADB, SSE |

## How the components connect

```mermaid
flowchart TD
    Studio["Studio — create and test"]
    Marketplace["Marketplace — discover tools"]
    Launcher["Launcher — configure and run"]
    Backend["Backend — publication and access"]
    Runtime["Go Runtime — execute workflows"]
    Android["Android devices"]

    Studio -->|"Save drafts and submit"| Backend
    Marketplace -->|"Products and purchases"| Backend
    Launcher -->|"Download and authorize"| Backend

    Studio -->|"Test workflows"| Runtime
    Launcher -->|"Run purchased workflows"| Runtime
    Runtime -->|"ADB commands"| Android
```

Studio and Launcher use the same Runtime implementation for different purposes: creators test workflows in Studio, while customers execute distributed tools through Launcher.

## Backend and Runtime engineering

- **Consistent workflow behavior:** Validation and compilation rules are implemented in TypeScript and Go, with shared tests for graph structure, loops, variables, and data bindings.
- **Concurrent execution:** Runtime uses separate device workers, with coordinated pause, resume, and cancellation.
- **Durable execution history:** SQLite checkpoints save execution state and events together. Startup recovery identifies unfinished runs after a crash.
- **Protected distribution:** Encrypted workflow packages, session-bound key delivery, and signed execution leases connect customer access with local execution.
- **Execution visibility:** Persistent event logs support live SSE updates and cursor-based replay. Structured backend logs and trace IDs support troubleshooting.

For backend and systems engineering, start with **a2matex-be** and **a2matex-runtime**. The other repositories show how these services support the user-facing applications.

## Development

A2MaTeX is under active development. Refer to each implementation repository for its setup instructions and platform-specific requirements.
