# 如何在不启动 IDE 的情况下启动 MCP 服务器

您可以在不启动 IDE 的情况下，通过系统的终端（如 PowerShell、命令提示符或 Git Bash）执行 `cline_mcp_settings.json` 文件中配置的启动命令来启动 MCP 服务器。

`cline_mcp_settings.json` 文件通常位于以下路径：

`c:/Users/Administrator/AppData/Roaming/Code - Insiders/User/globalStorage/saoudrizwan.claude-dev/settings/cline_mcp_settings.json`

该文件包含了每个配置的 MCP 服务器的详细信息，包括用于启动它们的命令。

以下是一些示例命令，您可以根据 `cline_mcp_settings.json` 文件中的配置找到确切的命令：

*   **filesystem 服务器:**
    ```bash
    docker run -i --rm --mount type=bind,src=d:\app\mcp\servers,dst=/projects/workspace mcp/filesystem /projects
    ```
*   **memory 服务器:**
    ```bash
    docker run -i -v claude-memory:/app/dist --rm mcp/memory
    ```
*   **git 服务器 (uvx):**
    ```bash
    uvx mcp-server-git
    ```
*   **fetch 服务器 (uvx):**
    ```bash
    uvx mcp-server-fetch
    ```
*   **context7-mcp 服务器 (npx):**
    ```bash
    cmd /c npx -y @upstash/context7-mcp@latest
    ```

您需要打开终端，然后执行对应服务器的启动命令。请注意，某些命令（如 Docker 命令）可能需要在后台运行，或者您可能需要为每个服务器打开一个单独的终端窗口。# 如何在不启动 IDE 的情况下启动 MCP 服务器

您可以在不启动 IDE 的情况下，通过系统的终端（如 PowerShell、命令提示符或 Git Bash）执行 `cline_mcp_settings.json` 文件中配置的启动命令来启动 MCP 服务器。

`cline_mcp_settings.json` 文件通常位于以下路径：

`c:/Users/Administrator/AppData/Roaming/Code - Insiders/User/globalStorage/saoudrizwan.claude-dev/settings/cline_mcp_settings.json`

该文件包含了每个配置的 MCP 服务器的详细信息，包括用于启动它们的命令。

以下是一些示例命令，您可以根据 `cline_mcp_settings.json` 文件中的配置找到确切的命令：

*   **filesystem 服务器:**
    ```bash
    docker run -i --rm --mount type=bind,src=d:\app\mcp\servers,dst=/projects/workspace mcp/filesystem /projects
    ```
*   **memory 服务器:**
    ```bash
    docker run -i -v claude-memory:/app/dist --rm mcp/memory
    ```
*   **git 服务器 (uvx):**
    ```bash
    uvx mcp-server-git
    ```
*   **fetch 服务器 (uvx):**
    ```bash
    uvx mcp-server-fetch
    ```
*   **context7-mcp 服务器 (npx):**
    ```bash
    cmd /c npx -y @upstash/context7-mcp@latest
    ```

您需要打开终端，然后执行对应服务器的启动命令。请注意，某些命令（如 Docker 命令）可能需要在后台运行，或者您可能需要为每个服务器打开一个单独的终端窗口。
