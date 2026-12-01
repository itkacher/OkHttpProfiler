## Network debugging (OkHttp Profiler)

This Android app logs its HTTP requests with OkHttp Profiler. To see what the app actually sends and receives
(status, timing, headers, bodies), use the `okhttp-profiler` MCP server from `.mcp.json`. It runs inside
Android Studio while the OkHttp Profiler plugin is installed. If it isn't connected, ask the user to open
Android Studio and approve the server in `/mcp`.
