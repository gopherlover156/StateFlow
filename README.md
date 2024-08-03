# StateFlow

A comprehensive framework designed for managing complex application state, intricate workflow approvals, dependency graphs, and interactive terminal services. StateFlow provides a unified foundation for building sophisticated, reactive applications that manage internal logic, external dependencies, and user interactions seamlessly.

## ✨ Features

*   **Advanced State Management:** Centralized systems for managing application state, project state, and semantic schemes.
*   **Dependency Graphing:** Tools to define, track, and calculate complex dependency relationships between modules and packages.
*   **Workflow Approvals:** Dedicated functionality for managing complex approval gates and workflow processes.
*   **Interactive Terminal Services:** APIs for spawning interactive terminal services and managing menu services for enhanced command-line interaction.
*   **Dependency Resolution:** Core logic for calculating package dependencies and resolving skill repositories.
*   **System Architecture:** Infrastructure setup using Terraform configuration for scalable deployment.
*   **Component & UI Integration:** Support for building interactive user interfaces with dedicated components.

## 🚀 Getting Started

### Prerequisites

*   Node.js Environment
*   Terraform

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/gopherlover156/StateFlow.git
    cd StateFlow
    ```

2.  Initialize the Terraform environment:
    ```bash
    # Setup environment variables and modules
    terraform init
    ```

3.  Configure the infrastructure:
    ```bash
    # Review and plan infrastructure changes
    terraform plan
    
    # Apply the infrastructure configuration
    terraform apply
    ```

## ⚙️ Architecture Overview

StateFlow is structured around core services and utility modules:

### Core State Management
The framework is built upon core services that manage the application's state and logic:
*   **`project_state_manager.ts`**: Handles the state management for project data.
*   **`dependency_graph.ts`**: Manages the dependency relationships across the application.
*   **`event_loader.ts`**: Manages the loading and processing of events within the system.
*   **`semantic_schemes.ts`**: Defines the underlying data structures and rules for state representation.

### Service Layer (API & Interaction)
Services are exposed for external interaction, focusing on command-line and menu based interfaces:
*   **Terminal Services:** The `terminal_service.ts` and related modules provide interactive terminal functionality.
*   **Menu Services:** The `menu_service.ts` facilitates user menu interactions.
*   **API Routing:** Context handling for API routing and plugin discovery.

### Workflow & Dependency Management
Dedicated modules handle complex business logic:
*   **`approval_flow.ts`**: Manages multi-step workflow approvals.
*   **`calculate_package_deps.ts`**: Resolves complex package dependencies.
*   **`skill_repository_port.ts`**: Interfaces with skill repositories for dependency resolution.

### Utilities and Frontend
Utilities provide cross-cutting concerns and enhance user experience:
*   **`utils/`**: Includes utilities for internationalization (`i18n_utils.ts`), prompt registration (`prompt_registration.ts`), rules rendering (`rules_renderer.ts`), and resource handling.
*   **UI Components:** Components like `hover-card.tsx` and `nav_component.tsx` provide structured UI elements.

## 📚 Development

Contributions are welcome. Please refer to the provided tests to ensure the integrity of the core state management and service logic.