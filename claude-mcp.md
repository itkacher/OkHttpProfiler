# Claude MCP for OkHttp Profiler

OkHttp Profiler can run a small [MCP](https://modelcontextprotocol.io) server inside Android Studio.
It lets [Claude Code](https://claude.com/claude-code) (or any other MCP client) see the HTTP requests
your Android app makes, so you can ask things like *"why does login fail?"* and Claude reads the
actual requests instead of guessing.

Requires the OkHttp Profiler plugin **1.1.0+** and **Android Studio 2026.2 (Rabbit 2)** or newer.

## How it works

```
Android app ──(OkHttpProfilerInterceptor)──► logcat ──► Android Studio plugin ──► MCP server ──► Claude
```

1. The Android library logs every OkHttp request to logcat, as it always has.
2. The plugin reads logcat and shows the requests in the **OkHttp Profiler** tool window.
3. The MCP server gives Claude the same requests, **summary first**:
   - Claude gets a short list with each request's id, time, method, status, duration and URL.
   - When Claude needs more, it asks for headers or bodies of one request by its id.

So Claude doesn't receive every body and header by default: only what it asks for.

## Setup

1. **Add the library to your app** (skip if you already use OkHttp Profiler).
   See the [README](README.md#okhttp-profiler-android-library) for the
   `okhttp-profiler` dependency and `OkHttpProfilerInterceptor`.

2. **The MCP server is on by default.** It starts with Android Studio and listens only on `127.0.0.1`.
   To turn it off, right-click the **Claude MCP** button in the OkHttp Profiler tool window and choose
   **Disable MCP Server**, or uncheck **Enable MCP server** in **Settings → Tools → OkHttp Profiler**.
   Right-click the button and choose **Copy "claude mcp add" Command** to get the connect command.

3. **Connect Claude Code.** Either:

   - **For the whole team (recommended):** this happens automatically, once per project: when you open a
     project that uses the OkHttp Profiler library, the plugin sets it up and shows a notification. After that it
     never changes those files on its own again, even if you edit or delete them. To run it again, right-click
     the **Claude MCP** button and choose **Set Up Claude for This Project**. The plugin adds the server to the project's `.mcp.json` and a short
     section to `CLAUDE.md` that tells Claude when to use it (in the Git root, or the project folder). Other servers
     and text in those files are kept, and Undo works. Commit both files: everyone who opens the project in
     Claude Code is asked once to approve the server.
   - **Just for you:**

     ```bash
     claude mcp add --transport http okhttp-profiler http://127.0.0.1:8329/mcp
     ```

   The default port is **8329**. If it's busy, the plugin uses the next free port (8330–8338).
   Hover over the **Claude MCP** button to see the actual address and whether this project is set up.
   If the project's `.mcp.json` points to a different port than the running server, the plugin shows a
   notification with an **Update .mcp.json** button.

4. **Start your app** on an emulator or device. The plugin reads logcat from the moment Android Studio
   starts, so you don't need to open the OkHttp Profiler tool window. If several devices are connected,
   pick one in the tool window.

Run `/mcp` in Claude Code to check that `okhttp-profiler` is connected.

## Tools

### `list_requests`

A short list of captured requests, oldest first. The URL is shown without its query string,
because query strings often contain tokens or personal data.

| Argument | Description |
|---|---|
| `since_time` | Only requests created or updated after this value. Use `latest_time` from the previous result. |
| `url_contains` | Only URLs containing this text (case-insensitive). |
| `method` | Only this HTTP method, e.g. `POST`. |
| `failed_only` | Only status ≥ 400 or network errors. |
| `limit` | Most recent N requests. Default 50, max 500. |

Example output:

```
id        time          method  status  ms   url
kz8f1q2a  12:03:10.412  GET     200     95   https://api.example.com/v1/profile?…
kz8f1q2b  12:03:11.020  POST    401     183  https://api.example.com/v1/login
kz8f1q2c  12:03:12.301  GET     ERR     -    https://cdn.example.com/img.png  (timeout)

shown=3 matching=3 total=3 latest_time=1764500592301
```

Status is the HTTP code, `ERR` for a network error, or `…` while the request is still running.

### `get_request`

Details of one request: full URL, status, timing, device, and the parts Claude asks for.

| Argument | Description |
|---|---|
| `id` | Request id from `list_requests`. |
| `url_contains` | If no `id`: the most recent request whose URL contains this text. |
| `parts` | Any of `request_headers`, `request_body`, `response_headers`, `response_body`. Default: all. |
| `max_body_chars` | Characters per body. Default 4000, max 100000. |
| `body_offset` | Start each body from this character, to read long bodies in pages. |

`Authorization`, `Proxy-Authorization`, `Cookie`, `Set-Cookie`, `X-Api-Key`, `Api-Key` and
`X-Auth-Token` header values are masked by default. You can turn masking off in settings.

### `wait_for_request`

Waits until the next matching request finishes, then returns its summary line.
Useful for *"I'll tap Buy now, tell me what the cart request returns"*.

| Argument | Description |
|---|---|
| `url_contains` | Only URLs containing this text. |
| `method` | Only this HTTP method. |
| `timeout_sec` | Default 30, max 120. |

### When no device is connected yet

The plugin reads logcat of one device from the moment Android Studio starts. If Claude calls a tool while
no device is connected (for example, the emulator is still booting), the plugin waits up to 10 seconds for one.
When a device appears, logcat replays its buffer, so recent requests are usually still loaded, and the
tool result tells Claude that older ones may be missing. If no device appears, the result says so and
Claude asks you to start one.

## Example prompts

- *"Look at the network requests and tell me why login fails."*
- *"Generate a Kotlin data class from the latest `/profile` response and put it next to `ProfileApi.kt`."*
- *"Wait for the next `/cart` request, I'll tap Buy in the app. Then check the response matches `CartResponse`."*
- *"Which requests are slower than 1 second?"*

## Privacy and security

- The server listens only on `127.0.0.1`, so other machines can't connect.
- Requests from web browsers (with an `Origin` header) and with a non-local `Host` header are
  rejected, so web pages can't read your traffic.
- Claude only receives summaries unless it asks for a specific request's details.
- Sensitive headers are masked by default.
- Anything Claude reads is sent to the model provider like the rest of your conversation.
  Don't let Claude read requests that carry production credentials or real user data
  you can't share; you can disable the server in settings.
- Use the interceptor only in debug builds (`if (BuildConfig.DEBUG)`), as the main README shows.

## Troubleshooting

| Problem | Fix |
|---|---|
| Claude can't connect | Check that the server is enabled: hover over the **Claude MCP** button. Use the address shown there. |
| Port is different from 8329 | Another program uses 8329. Re-run `claude mcp add` with the address from the button tooltip, or set a port in settings. |
| "OkHttp Profiler has no device connected" | Start an emulator or connect a device. If several are connected, pick one in the tool window. |
| A request from before is missing | The plugin keeps the newest 500 requests, and only sees requests still in the device's logcat buffer. Repeat the action in the app. |
| No requests | Make sure the app uses `OkHttpProfilerInterceptor` and runs a debug build. |
| Body says "Body Is Too Large. Skipped." | The plugin keeps bodies up to 3,000,000 characters. |

## Settings

**Settings → Tools → OkHttp Profiler**

| Setting | Default |
|---|---|
| Enable MCP server | on |
| Port | 8329 (falls back to the next 9 ports if busy) |
| Mask Authorization, Cookie and API key headers | on |
