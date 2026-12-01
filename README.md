
# This repository has code of OkHttp Profiler and OkHttp Request Modifier Android Libraries

[OkHttp Profiler Android Library](https://github.com/itkacher/OkHttpProfiler/tree/master?tab=readme-ov-file#okhttp-profiler-android-library "OkHttp Profiler")

[OkHttp Request Modifier Android Library](https://github.com/itkacher/OkHttpProfiler/tree/master?tab=readme-ov-file#okhttp-request-modifier-android-library "OkHttp Request Modifier")

[Claude MCP for the OkHttp Profiler plugin](claude-mcp.md "Claude MCP")

## OkHttp Profiler Android Library

### Video Instructions On [Youtube](https://youtu.be/KI_1-rUMjEI?si=EpXpMZncTNf53wxB&t=458 "YouTube.com")
[![Video Instructions on](https://github.com/itkacher/OkHttpProfiler/blob/master/demo.png?raw=true)](https://youtu.be/KI_1-rUMjEI?si=EpXpMZncTNf53wxB&t=458 "YouTube.com")

The [OkHttp Profiler plugin](https://plugins.jetbrains.com/plugin/11249-okhttp-profiler "OkHttp Profiler") can show requests from the OkHttp library directly in the Android Studio tool window.
It supports the OkHttp v3 (http://square.github.io/okhttp/) and the Retrofit v2 (https://square.github.io/retrofit/)

You can **debug OkHttp request** or response headers, inspect the JSON as a tree, as a plain text etc. And you can easily **create a Java/Kotlin model from the data**.
Just click the right mouse button on a root element of the tree (or any other), choose Java or Kotlin, and select a folder for a new file in the project.

### Installation

1. Install AndroidStudio Plugin plugin:
[OkHttp Profiler plugin](https://plugins.jetbrains.com/plugin/11249-okhttp-profiler "OkHttp Profiler")
2. Add library to app `build.gradle` file (module level):
```kotlin
implementation("io.nerdythings:okhttp-profiler:1.1.1")
```
3. Add interceptors to your OkHttp client:

###### OkHttpClient
```kotlin
    val builder = OkHttpClient.Builder()
    if (BuildConfig.DEBUG) {
        builder.addInterceptor(OkHttpProfilerInterceptor() )
    }    
    val client = builder.build()
```

##### For Retrofit
```kotlin
    val builder = OkHttpClient.Builder()
    if (BuildConfig.DEBUG) {
        builder.addInterceptor( OkHttpProfilerInterceptor() )
    }    
    val client = builder.build()
    val retrofit = Retrofit.Builder()
            .client(client)
            .build()
```

#### Full Readme:

[OkHttp Profiler library](https://github.com/itkacher/OkHttpProfiler/tree/master/okhttp-profiler "OkHttp Profiler Readme")

### Claude MCP

The plugin (1.1.0+, Android Studio 2026.2+) runs a local MCP server that lets [Claude Code](https://claude.com/claude-code)
read the HTTP requests your app makes. Ask *"why does login fail?"* and Claude looks at the actual requests
instead of guessing.

- **Summary first.** Claude gets a short list (id, time, method, status, duration, URL without the query string),
  and reads headers or bodies of a request only when it needs them.
- **On by default, local only.** The server listens on `127.0.0.1:8329` (or the next free port up to 8338).
  Turn it off with a right-click on the **Claude MCP** button in the tool window, or in
  **Settings → Tools → OkHttp Profiler**.
- **Works without the tool window open.** The plugin reads logcat from the moment Android Studio starts
  and keeps the newest 500 requests.
- **Sensitive headers are masked** (`Authorization`, `Cookie`, API keys) unless you turn masking off.

**Connect Claude Code**

- **For the project (automatic, once):** when you open a project that uses this library, the plugin adds the
  `okhttp-profiler` server to the project's `.mcp.json` and a short section to `CLAUDE.md`, then shows a
  notification. Review and commit both files: everyone who opens the project in Claude Code is asked once to
  approve the server. The plugin never changes those files on its own again; to redo it, right-click the
  **Claude MCP** button and choose **Set Up Claude for This Project**.
- **Just for you:**

  ```bash
  claude mcp add --transport http okhttp-profiler http://127.0.0.1:8329/mcp
  ```

Run `/mcp` in Claude Code to check the connection. Example prompts:

- *"Look at the network requests and tell me why login fails."*
- *"Wait for the next `/cart` request, I'll tap Buy in the app. Then check the response matches `CartResponse`."*
- *"Generate a Kotlin data class from the latest `/profile` response."*

Anything Claude reads is sent to the model provider like the rest of your conversation, so don't use it with
production credentials or real user data you can't share. See [claude-mcp.md](claude-mcp.md) for the tools,
privacy notes and troubleshooting.

## OkHttp Request Modifier Android Library

### Video Instructions On [Youtube](https://www.youtube.com/watch?v=TrGYjPizNAQ "YouTube.com")
[![Video Instructions on](https://github.com/itkacher/OkHttpProfiler/blob/master/images/okhttp-request-modifier.jpg?raw=true)](https://www.youtube.com/watch?v=TrGYjPizNAQ "YouTube.com")

Request Modifier is a new Android library designed to provide developers with an easy way to
customize HTTP responses.
By adding this library into your project, you gain the ability to modify response bodies and
response codes dynamically.

| <img src="https://github.com/itkacher/OkHttpProfiler/blob/master/request_modifiers_activity.png?raw=true" width=250> | <img src="https://github.com/itkacher/OkHttpProfiler/blob/master/request_modifiers_add_new_modifier.png?raw=true" width=250> |
|----------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------|

### Installation

1. Add libraries to app `build.gradle` file (module level):
```kotlin
    releaseImplementation("io.nerdythings:okhttp-requests-modifier-no-op:1.0.2")
    debugImplementation("io.nerdythings:okhttp-requests-modifier:1.0.2")
```
2. Add interceptors to your OkHttp client:

##### For OkHttp
```kotlin
    val builder = OkHttpClient.Builder()
    if (BuildConfig.DEBUG) {
        builder.addInterceptor(OkHttpRequestModifierInterceptor(applicationContext))
    }    
    val client = builder.build()
```

##### For Retrofit
```kotlin
    val builder = OkHttpClient.Builder()
    if (BuildConfig.DEBUG) {
        builder.addInterceptor(OkHttpRequestModifierInterceptor(applicationContext))
    }    
    val client = builder.build()
    val retrofit = Retrofit.Builder()
            .client(client)
            .build()
```

3. Call `OkHttpProfilerSettingsActivity` from your code

```kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            Column(
                verticalArrangement = Arrangement.Center,
                horizontalAlignment = Alignment.CenterHorizontally,
                modifier = Modifier.fillMaxSize(),
            ) {
                Button(onClick = ::openSettings) {
                    Text(text = stringResource(id = R.string.open_modifier))
                }
            }
        }
    }

    private fun openSettings() {
        startActivity(OkHttpProfilerSettingsActivity.getIntent(applicationContext))
    }
}
```

#### Full Readme:

[OkHttp Request Modifier library](https://github.com/itkacher/OkHttpProfiler/tree/master/okhttp-requests-modifier "OkHttp Request Modifier")