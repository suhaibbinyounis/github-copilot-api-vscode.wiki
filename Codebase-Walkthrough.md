# Codebase Walkthrough

This document provides a guided tour of the key files and directories in the codebase.

## Directory Structure

```
├── src/
│   ├── apps/                 # Source code for Apps Hub applications
│   │   ├── implementations/  # Individual app logic (e.g., Jira, Playwright)
│   │   ├── registry.ts       # Central registry of available apps
│   │   └── types.ts          # App interfaces and definitions
│   ├── services/             # Shared services
│   │   └── AuditService.ts   # Logging and compliance logic
│   ├── CopilotApiGateway.ts  # MAIN: Core API server implementation
│   ├── CopilotPanel.ts       # UI: Main dashboard webview
│   ├── AppsPanel.ts          # UI: Apps Hub webview
│   ├── McpService.ts         # Model Context Protocol integration
│   └── extension.ts          # Entry point: Activation and wiring
├── media/                    # Icons and static assets
└── package.json              # Extension manifest
```

## Key Files Explained

### `src/CopilotApiGateway.ts`
This is the most critical file. It acts as the orchestration layer.
- **`startServer()`**: Initializes the HTTP server.
- **`handleRequest()`**: The main middleware chain. It handles:
    - `cors()`: Cross-Origin Resource Sharing headers.
    - `auth()`: API Key validation.
    - `security()`: IP allowlisting and payload size checks.
    - `audit()`: Logs the incoming request.
- **`updateRealtimeStats()`**: Calculates metrics like Requests Per Minute (RPM) and latency for the dashboard.

### `src/extension.ts`
The standard VS Code extension entry point.
- Registers standard commands like `startServer`, `stopServer`.
- Instantiates the `CopilotApiGateway` singleton.
- Sets up the Sidebar UI providers (`CopilotPanelProvider`, `AppsPanelProvider`).

### `src/apps/registry.ts`
Defines the catalog of apps available in the Apps Hub.
- If you're adding a new app, you must register it here.
- Maps `appId` to its implementation class.

### `src/services/AuditService.ts`
Handles persistent logging.
- Writes logs to `globalStorageUri`.
- Rotates logs to prevent disk space issues.
- Provides APIs to query logs for the frontend table.
