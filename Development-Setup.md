# Development Setup

This guide will help you set up your development environment to contribute to the **GitHub Copilot API Gateway**.

## Prerequisites
- **Node.js**: v18 or higher
- **npm**: v9 or higher
- **VS Code**: 1.95.0 or higher
- **GitHub Copilot**: You must have the official GitHub Copilot extension installed and active.

## Initial Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/suhaibbinyounis/-github-copilot-api-vscode.git
   cd -github-copilot-api-vscode
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

## Running Locally

1. Open the project in VS Code.
2. Press `F5` or navigate to the **Run and Debug** tab and select **"Run Extension"**.
3. A new "Extension Development Host" window will launch.
4. In the new window, look for the **"Start Server"** button in the extension sidebar or run the command `GitHub Copilot: Start API Server`.

## Debugging

- **Breakpoints**: You can set breakpoints in any `.ts` file in the `src/` directory.
- **Hot Reload**: The extension uses `esbuild` for fast compilation. Changes usually require a window reload (`Cmd+R` / `Ctrl+R` in the Extension Host) to take effect.
- **Console Output**: Use `console.log()` for quick debugging. Output appears in the **Debug Console** of the main VS Code window.

## Testing

Run the test suite using the "Extension Tests" configuration in the Debug tab.
```bash
npm test
```
