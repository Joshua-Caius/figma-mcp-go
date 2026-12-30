# figma-mcp-go

> A **zero-cost, unlimited** Figma MCP server — no API key, no rate limits, just a single Go binary.

Works with Cursor, Claude, GitHub Copilot, and any MCP-compatible AI tool.

---

## Why this exists

Most Figma MCP servers rely on the **Figma REST API**.

That sounds fine… until you hit this:

| Plan | Limit |
|------|-------|
| Starter / View / Collab | **6 tool calls/month** |
| Pro / Org (Dev seat) | 200 tool calls/day |
| Enterprise | 600 tool calls/day |

If you're experimenting with AI tools, you’ll burn through that in minutes.

I didn’t have enough money to pay for higher limits.
So I built something that **doesn’t use the API at all**.

## Setup

- [Windows](#setup-on-windows): step by step, with pictures
- [macOS and Linux](#setup-on-macos-and-linux)

## Setup on Windows

You will build the server, tell your AI tool where it is, and add the plugin to Figma. You only do this once.

**You need:** Windows 10 or 11, the [Figma desktop app](https://www.figma.com/downloads/) (the browser version can't import a local plugin), and an MCP-compatible AI tool. You do not need Node.js or a Figma API key.

> The pictures show what to look for at each step. Steps 1–4 are illustrations, not exact screen captures.

### Step 1: Install Git and Go

Open **PowerShell** from the Start menu and run:

```powershell
winget install --id Git.Git -e
winget install --id GoLang.Go -e
```

No `winget`? Use the installers from [git-scm.com](https://git-scm.com/download/win) and [go.dev](https://go.dev/dl/) (Go 1.23 or newer).

**Close PowerShell and open it again**, then check both tools:

```powershell
git --version
go version
```

![PowerShell showing a version number for both git and go](docs/images/windows/01-check-tools.png)

### Step 2: Download and build the server

Run these one line at a time:

```powershell
git clone https://github.com/Joshua-Caius/figma-mcp-go.git
cd figma-mcp-go
go build -o bin\figma-mcp-go.exe .\cmd\figma-mcp-go
(Resolve-Path .\bin\figma-mcp-go.exe).Path
```

`go build` prints nothing more when it succeeds. The last command prints the full path to the server. **Copy it for step 3.**

![PowerShell commands that clone and build the server, ending with the path to figma-mcp-go.exe](docs/images/windows/02-build.png)

### Step 3: Connect your AI tool

Pick your tool below and replace the example path with yours. In JSON files, **every `\` must be written as `\\`**.

**Claude Code** (run in PowerShell, with single backslashes):

```powershell
claude mcp add --scope user figma-mcp-go -- "C:\Users\you\figma-mcp-go\bin\figma-mcp-go.exe"
```

**Claude Desktop** (Settings → Developer → Edit Config) or **Cursor** (`%USERPROFILE%\.cursor\mcp.json`):

```json
{
  "mcpServers": {
    "figma-mcp-go": {
      "command": "C:\\Users\\you\\figma-mcp-go\\bin\\figma-mcp-go.exe"
    }
  }
}
```

**VS Code / GitHub Copilot** (`.vscode\mcp.json` in your project):

```json
{
  "servers": {
    "figma-mcp-go": {
      "type": "stdio",
      "command": "C:\\Users\\you\\figma-mcp-go\\bin\\figma-mcp-go.exe"
    }
  }
}
```

If the file already lists other servers, add only the `figma-mcp-go` entry. Then **fully quit and reopen your AI tool**. It starts the server for you; you don't need to run the `.exe` yourself.

If Windows Firewall asks about `figma-mcp-go.exe`, choose **Cancel**. Figma connects from the same computer, so other devices don't need access.

### Step 4: Import the Figma plugin

1. Open the Figma desktop app and open any design file.
2. Click the Figma menu, then **Plugins → Development → Import plugin from manifest…**

   ![Figma menu path: Plugins, Development, Import plugin from manifest](docs/images/windows/03-import-plugin.png)

3. Go to the `figma-mcp-go\plugin` folder from step 2, select `manifest.json`, and click **Open**.

   ![The plugin folder with manifest.json selected](docs/images/windows/04-choose-manifest.png)

Keep this folder where it is. Figma loads the plugin from it.

### Step 5: Run the plugin and test it

1. In your design file, choose **Plugins → Development → Figma MCP Go**.
2. Wait for the badge to turn green and say **Connected**. Leave the plugin window open while you work.

   ![The plugin window showing Disconnected in red and Connected in green](docs/images/windows/05-plugin-status.png)

3. Select something in Figma and ask your AI tool: *"What do I have selected in Figma?"*

If it describes your selection, you're done. Next time, open your AI tool and repeat step 5.

### Windows troubleshooting

| Problem | Fix |
|---------|-----|
| `git` or `go` is not recognized | Close and reopen PowerShell. If it still fails, repeat step 1. |
| Plugin says **Disconnected** | Make sure your AI tool is open and lists `figma-mcp-go` as running. Check the path and the `\\` in its config, then restart it. |
| Still disconnected | Another program may be using port 1994. Run `Get-NetTCPConnection -LocalPort 1994 -State Listen \| ForEach-Object { Get-Process -Id $_.OwningProcess }`. It should show `figma-mcp-go`. |
| `go build` says access is denied | The server is still running. Quit your AI tools, then build again. |
| SmartScreen or antivirus warns about the `.exe` | The file isn't code-signed. Continue only if you built it yourself from this repo. |
| A local image won't load | Use a full path such as `C:\Users\you\Pictures\photo.png`, or `~/Pictures/photo.png`. `~\Pictures` does not work. |
| The docs say Cmd+Z | Use **Ctrl+Z** on Windows. |

### Changing the code on Windows

- **Server (`cmd\`, `internal\`):** run `go test ./...`, quit your AI tools, run the `go build` command from step 2, then reopen them.
- **Plugin (`plugin\`):** there is no build step. Save the file, then close and rerun the plugin in Figma.
- **Get updates:** quit your AI tools, run `git pull`, rebuild, then rerun the plugin.

## Setup on macOS and Linux

You need [Go](https://go.dev/dl/) 1.23 or newer, Git, and the Figma desktop app.

1. Build the server and print its full path:

   ```sh
   git clone https://github.com/Joshua-Caius/figma-mcp-go.git
   cd figma-mcp-go
   go build -o bin/figma-mcp-go ./cmd/figma-mcp-go
   echo "$PWD/bin/figma-mcp-go"
   ```

2. Use that path as the `command` in your AI tool's config. The JSON is the same as in [Windows step 3](#step-3-connect-your-ai-tool). Restart the tool.
3. In Figma, choose **Plugins → Development → Import plugin from manifest…** and select `plugin/manifest.json`.
4. Run the plugin and wait for **Connected**.

There is also a [video walkthrough](https://youtu.be/DjqyU0GKv9k) of the original project. Its install steps use the `@vkhanhqui/figma-mcp-go` npm package, which is published separately and may not match this repo.

---

## Available tools

### Document & Selection

| Tool | Description |
|------|-------------|
| `get_document` | Full current page tree |
| `get_metadata` | File name, pages, current page |
| `get_selection` | Currently selected nodes |
| `get_node` | Single node by ID |
| `get_nodes_info` | Multiple nodes by ID |
| `get_design_context` | Depth-limited tree — token-efficient for large files |
| `scan_text_nodes` | All text nodes in a subtree |
| `scan_nodes_by_types` | Nodes matching given type list |

### Styles & Variables

| Tool | Description |
|------|-------------|
| `get_styles` | Paint, text, effect, and grid styles |
| `get_variable_defs` | Variable collections and values |
| `get_local_components` | All components in the file |
| `get_annotations` | Dev-mode annotations |

### Export

| Tool | Description |
|------|-------------|
| `get_screenshot` | Base64 image export of any node |
| `save_screenshots` | Export images to disk (server-side, no API call) |

### Write

Run the plugin in Design mode (Dev Mode is read-only). Every write is one undo step — Cmd+Z (Ctrl+Z on Windows) reverts it.

| Tool | Description |
|------|-------------|
| `create_nodes` | Create frames, rectangles, ellipses, lines, text, components — nested trees in one call |
| `update_nodes` | Change position, size, fills, strokes, text, fonts, auto layout; move nodes between parents |
| `delete_nodes` | Delete nodes by ID |
| `clone_node` | Duplicate a node, optionally into a new parent |
| `create_instance` | Instance a local or library component |
| `set_selection` | Select nodes and scroll the viewport to them |

### Motion (beta)

Uses Figma's beta Motion plugin API, so it needs a Figma version with Motion and the plugin running in Design mode. Keyframes go on the timeline of the node's top-level frame; times are in seconds.

| Tool | Description |
|------|-------------|
| `animate_nodes` | Apply keyframe tracks (opacity, translation, scale, rotation, size, fills, effects…) with easing or springs, apply or remove Motion animation styles, set timeline duration |
| `get_animations` | Read timelines, applied styles, keyframe tracks and the animation styles available in the file |

### Large results

Results over 50KB are split so they fit client limits (Claude Desktop rejects results over 1MB; Claude Code saves results over ~25k tokens to a file instead of showing them). The split is lossless and follows the node tree: each chunk holds complete nodes as readable JSON, and large parents arrive first with `id` / `name` / `type` stubs for their children, which later chunks fill in. The first response includes `resultId`, `totalChunks` and `howToRead`; fetch the rest with `get_result_chunk`. Override the chunk size with `FIGMA_MCP_MAX_RESULT_BYTES`. For big pages, `depth` on `get_node` / `get_nodes_info` trims the tree before falling back to chunks.

---

## Contributing

Issues and PRs are welcome.

## References

- [magic-spells/figma-mcp-bridge](https://github.com/magic-spells/figma-mcp-bridge)
- [grab/cursor-talk-to-figma-mcp](https://github.com/grab/cursor-talk-to-figma-mcp)
- [gethopp/figma-mcp-bridge](https://github.com/gethopp/figma-mcp-bridge)
