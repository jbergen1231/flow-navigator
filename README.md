# flow-navigator

A comprehensive framework for orchestrating interconnected agents, managing state machines, and tracking complex workflow pathways.

`flow-navigator` is an advanced orchestration framework designed for managing complex operational workflows by defining agents, tracking their progress through deterministic state machines, and visualizing the relationships between these executions in a unified timeline. It provides the necessary components for connecting APIs, managing runtime data, and providing a rich UI for flow management and diagnostics.

## ✨ Features

*   **Workflow Orchestration:** Facilitates the definition and execution of multi-step workflows using robust state machine management.
*   **Agent Connectivity:** Allows the linking and coordination of interconnected agents capable of performing specific tasks.
*   **State Management:** Provides detailed tracking of agent progress and workflow states through runtime stores and tracking mechanisms.
*   **API Integration:** Supports interfaces for invoking external tools and skills via GraphQL and custom tool invocation protocols.
*   **Real-time Communication:** Utilizes WebSocket and SignalR transports for real-time updates and distributed communication of agent status.
*   **User Interface:** Offers comprehensive UI components for visualizing flow pathways, editing context, selecting templates, and viewing detailed live timelines.
*   **Data Persistence:** Manages runtime data, user schema, and message history for persisting complex workflow states.

## 🛠️ Installation

Due to the complexity of the framework spanning core logic, agent components, database stores, and a front-end UI, the setup involves initializing a full environment and dependencies.

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/jbergen1231/flow-navigator.git
    cd flow-navigator
    ```

2.  **Install Dependencies:**
    (You would typically follow a detailed setup script to install dependencies for the backend and frontend)

    ```bash
    # Example step (Actual package.json must be checked)
    npm install
    ```

3.  **Run Application Components:**
    Dependencies are designed to initiate the orchestration service, expose state history, and compile the client-side UI bundle.

## 🚀 Getting Started

This framework focuses on the integration of core engine functionalities (agents, state machines, data stores) connected by a visual orchestration layer.

### Core Workflow Setup

The workflow is defined through the state machine defined in `api_definition.json`, connecting various agents defined in `src/agents_router.ts` and utilizing the core flow service in `src/flow_service.ts`. Agent definitions, communication methods (`hub_websockets`, `signalr_transport`), and persistence layers are configured via `src/db/runtime_store.ts` and `src/db/user_schema.ts`.

### Data Access (API & DB)

*   **API Endpoints:** Core interaction is managed by `src/api/graphql_interrogator.ts` and methods for structured operations like tool invocation (`mcp_tool_invocation.ts`).
*   **Runtime Persistence:** All active state and system metrics are maintained via `src/db/web_message_store.ts` and `src/core/system_metrics.ts`.

### Visualization (UI)

The graphical components allow users to interact directly with the flow:

*   Dashboard elements are constructed using `src/ui/context_builder.ts`.
*   The overall flow visualization is provided by the live timeline component (`src/ui/live_timeline.tsx`).

## 🤝 Contributing

Contributions are welcome to enhance the state machine engine, expand agent capabilities, or improve the visualization features. Please refer to the `CONTRIBUTING.md` file for guidelines.

## 📄 License

This project is licensed under [MIT License](LICENSE).