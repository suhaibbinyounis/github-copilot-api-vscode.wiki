# How to Add New Features

This guide focuses on the two most common contribution areas: adding a new API provider and creating a new App for the Apps Hub.

## 1. Adding a New API Provider (e.g., Mistral, Cohere)

If you want to add compatibility for a new AI provider's SDK:

1.  **Define Interfaces**:
    In `src/CopilotApiGateway.ts`, define the TypeScript interfaces for the provider's Request and Response format.
    ```typescript
    export interface MistralChatRequest {
        model: string;
        messages: Array<{ role: string; content: string }>;
        // ...
    }
    ```

2.  **Add Route Handling**:
    Inside the `requestListener` callback in `CopilotApiGateway.ts`, add a condition for the new endpoint URL.
    ```typescript
    if (parsedUrl.pathname.startsWith('/v1/mistral/chat')) {
        await this.handleMistralRequest(req, res, body);
        return;
    }
    ```

3.  **Implement Handler**:
    Write the transformer logic that converts the new provider's format into OpenAI format (which GitHub Copilot understands), sends it to Copilot, and then transforms the response back.

## 2. Creating a New App for Apps Hub

The Apps Hub allows you to build usage-specific workflows (e.g., "SQL Generator", "Regex Fixer").

1.  **Create Implementation**:
    Create a new file in `src/apps/implementations/MyApp.ts`.
    It must implement the `App` interface from `src/apps/types.ts`.

    ```typescript
    import { App, AppContext } from '../types';

    export class MyApp implements App {
        id = 'my-super-app';
        name = 'Super App';
        description = 'Does something amazing.';
        icon = 'rocket'; // VS Code codicon name

        async execute(context: AppContext): Promise<void> {
            // Your logic here
            // Use context.api to make LLM calls
        }
    }
    ```

2.  **Register App**:
    Import your class in `src/apps/registry.ts` and add it to the `REGISTERED_APPS` list.

3.  **Test**:
    Run the extension. Your app should automatically appear in the Apps Hub sidebar.
