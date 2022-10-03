# workflow-weaver

A front-end and runtime framework for building interactive, visual schedules, user panels, and workflow management systems.

Workflow Weaver provides a comprehensive platform to design, interact with, and manage complex visual workflows and schedules through an intuitive user interface and robust backend runtime services. It empowers developers to create dynamic dashboards, build guided processes, and manage workflow states seamlessly.

## Features

*   **Visual Workflow Management:** Design and visualize complex schedules and workflows directly in the interface.
*   **Interactive User Panels:** Create dynamic, resizeable, and interactive user dashboards for easy monitoring.
*   **Session Summary Display:** Display detailed summaries and status reports for active workflows.
*   **Custom UI Components:** Access specialized components for scheduling, multi-selection inputs, navigation aids, and custom panel designs.
*   **Agentic Systems:** Integrate specialized agents, such as discovery agents and interaction services, to enhance workflow automation.
*   **Data Handling and Export:** Tools for organizing navigation data, exporting process metadata, and managing external data through providers (e.g., email, media querying).
*   **Runtime Feedback:** Provides real-time status updates and alerts necessary for operating and tracking visual schedules.

## Setup and Installation

This framework is designed to be built on modern web technologies, primarily utilizing TypeScript and React components.

### Prerequisites

*   Node.js (LTS recommended)
*   npm or Yarn

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/brzdev870/workflow-weaver.git
    cd workflow-weaver
    ```

2.  Install dependencies:
    ```bash
    npm install
    # or
    yarn install
    ```

3.  (If Infrastructure is needed) Setup your Terraform environment to manage workflow infrastructure according to the defined modules.

### Running the Application

Since this is a front-end/runtime framework, the application requires a typical React build process. You will need to define your primary application entry point and compile your source code.

```bash
npm run build
```

For deploying backend resources related to this framework, use the Terraform scripts found in the root directory.

## Architecture and Components

The codebase is structured into core concerns, split between the runtime logic (`src/`) and core infrastructure definitions (`.tf` files).

### Source Files Overview

*   **Workflow & UI Components:** Files such as `src/schedule_buttons.ts`, `src/ui/drawer.tsx`, `src/resizable_panel.tsx`, `src/upcoming_bills_widget.tsx`, and `src/profile_section.ts` handle the physical display and interaction elements.
*   **Data & Interaction Logic:** Modules like `src/user_interaction_service.ts`, `src/use_endpoints_store.ts`, and `src/notification_model.ts` govern how the user interacts with the system and where data is stored and fetched.
*   **Agents & Utilities:** Services are included for handling complex tasks and data extraction, including interaction with file discovery, API handling (`git_handlers.ts`), and template generation.
*   **Runtime Status & Events:** Components like `src/runtime_status.ts` and data structures related to session summaries ensure continuous monitoring of the workflow state.