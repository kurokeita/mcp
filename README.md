# Containerized MCP servers stack

**This is my small project to setup and run a localized stack of MCP servers.**

## How to run

1. Copy the `.env` file:

   ```sh
   cp .env.example .env
   ```

2. Get the Outline API key and set it into the `.env` file.
3. Run docker compose:

   ```sh
   docker compose up -d
   ```

## How to setup the MCP servers in VSCode

1. Open the `mcp.json` file in VSCode.
2. Insert this block:

    ```json
    "servers": {
      "context7": {
        "type": "http",
        "url": "http://localhost:3090/mcp",
        "headers": {
          "CONTEXT7_API_KEY": "<CONTEXT7_API_KEY>"
        }
      },
      "outline": {
        "url": "http://localhost:3091/mcp",
        "type": "http"
      }
    }
