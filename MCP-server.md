# MCP Server

The MCP server feature is currently available **experimentally**. It can be executed using the built-in JavaScript engine without installing any additional components.

## Setup

1. **Download the `dev`  or `master` branch**

2. **Configure your MCP client (e.g., Claude)**

```json
"mcpServers": {
  "local-tools": {
    "command": "cscript",
    "args": [
      "/nologo",
      "<WelsonJS installation directory>/app.js",
      "mcploader",
      "/quiet"
    ]
  }
}
````

3. **Customize your functions**: You can modify the `mcploader.js` file to add your own custom functions.

4. **Start using MCP**

## Screenshots

<img width="1615" height="922" alt="Image" src="https://github.com/user-attachments/assets/dbed69b3-efb6-4ae7-9614-32f215e4e1b9" />

<img width="1839" height="929" alt="Image" src="https://github.com/user-attachments/assets/251000b2-f7b4-4ca2-acc9-46830851fbf7" />