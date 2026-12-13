# Soar: MCP server and chat panel for After Effects and Premiere Pro

Soar lets Claude Code, Codex, Cursor or Claude Desktop edit the project you have open in Adobe After Effects or Premiere Pro. It docks as a panel with its own chat, and runs a local [MCP](https://modelcontextprotocol.io) server your agent can connect to.

![After Effects 2024 with the Soar panel docked on the right. The panel's agent built the title comp from one chat message.](images/after-effects-panel.png)

*A real capture. The agent built this title comp, with its layers and keyframes, from one chat message.*

**[Download](https://adobe.usesoar.app/?utm_source=github&utm_medium=readme&utm_campaign=mcp_repo)** · [MCP guide](https://adobe.usesoar.app/after-effects-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=mcp_repo) · [Report a problem](../../issues)

> **This repository holds documentation and the issue tracker, not source code.** Soar is a closed-source, paid product: free for 7 days with no card, then $59 once for one app or $99 for both. If you want code you can read and change, see [open-source alternatives](#open-source-alternatives).

## What it does

- **Writes real keyframes.** Animation lands in the timeline and opens in the Graph Editor, shaped by 43 named easing curves.
- **Checks its own work.** The agent can render frames and look at them before it reports back.
- **Is easy to undo.** In After Effects each tool call is one named undo step. Premiere Pro records its own undo step for each change, and the agent can duplicate the sequence first.
- **Knows what you selected.** It reads the open comp or sequence, the playhead and the selected layers or clips.
- **Uses your own plan.** The panel's chat runs Claude Code on your Claude plan or Codex on your ChatGPT plan. Soar adds no model charges.

## Requirements

- After Effects or Premiere Pro 2024 (24.0) or later
- macOS. The Windows code is written but has not been tested.
- Claude Code or Codex for the panel's chat, or any MCP client that runs on the same computer

## Set up

1. [Download the ZXP](https://adobe.usesoar.app/?utm_source=github&utm_medium=readme&utm_campaign=mcp_repo) and install it. The download page has the steps. One package installs both panels.
2. Restart the app and open **Window › Extensions › Soar**.
3. Sign in. This starts the trial.
4. Open **Settings › Connect your own agent** and choose your client. Soar writes the entry for you.

To add the server by hand, use the settings below. Each app runs its own server.

| App | Server name | Address |
| --- | --- | --- |
| After Effects | `soar-after-effects` | `http://127.0.0.1:47411/mcp` |
| Premiere Pro | `soar-premiere` | `http://127.0.0.1:47412/mcp` |

### Claude Code

```bash
claude mcp add --transport http --scope user soar-after-effects http://127.0.0.1:47411/mcp --header "Authorization: Bearer $(cat ~/.soar-adobe/token)"
```

```bash
claude mcp add --transport http --scope user soar-premiere http://127.0.0.1:47412/mcp --header "Authorization: Bearer $(cat ~/.soar-adobe/token)"
```

### Codex

Add this to `~/.codex/config.toml`, and set `SOAR_ADOBE_TOKEN` to the contents of `~/.soar-adobe/token`:

```toml
[mcp_servers.soar-after-effects]
url = "http://127.0.0.1:47411/mcp"
bearer_token_env_var = "SOAR_ADOBE_TOKEN"
```

### Cursor

Add this to `~/.cursor/mcp.json`, with your token from `~/.soar-adobe/token`:

```json
{
  "mcpServers": {
    "soar-after-effects": {
      "url": "http://127.0.0.1:47411/mcp",
      "headers": { "Authorization": "Bearer YOUR_TOKEN" }
    }
  }
}
```

### Claude Desktop

Use the button in **Settings › Connect your own agent**. Claude Desktop starts local servers itself, so Soar registers a small proxy that needs [Node.js](https://nodejs.org).

## Things to ask

- "Animate this logo in with a small overshoot, then hold."
- "Stagger these layers by three frames and ease them out."
- "Grade this comp warmer and drop the highlights."
- "Cut the sequence at every marker and add a cross dissolve."

## Tools

<details>
<summary><b>After Effects: 24 tools</b></summary>

| Area | Tools |
| --- | --- |
| Comps and layers | `create_comp`, `modify_comp`, `create_layer`, `modify_layers`, `precompose`, `add_marker` |
| Properties and keyframes | `get_properties`, `set_properties`, `get_keyframes`, `set_keyframes` |
| Text and fonts | `set_text`, `list_fonts` |
| Effects, presets and color | `list_effects`, `add_effect`, `list_presets`, `apply_preset`, `list_luts`, `color_grade` |
| Checking the result | `render_frames`, `audit_motion`, `measure_layout`, `study_reference` |
| Files | `import_file`, `save_project` |

`list_effects` includes installed third-party plugins, and `add_effect` applies them by name.

</details>

<details>
<summary><b>Premiere Pro: 23 tools</b></summary>

| Area | Tools |
| --- | --- |
| Timeline | `list_clips`, `place_clip`, `edit_clips`, `razor`, `add_tracks`, `set_playhead` |
| Sequences | `create_sequence`, `list_sequence_presets`, `checkpoint_sequence` |
| Clip properties and effects | `get_clip_properties`, `set_clip_properties`, `list_effects`, `add_effect`, `list_transitions`, `add_transition` |
| Motion Graphics templates | `list_mogrts`, `insert_mogrt`, `set_mogrt_text` |
| Markers | `list_markers`, `add_marker` |
| Files | `list_project_items`, `import_file`, `save_project` |

</details>

<details>
<summary><b>Shared by both apps</b></summary>

| Area | Tools |
| --- | --- |
| Reading the project | `get_context`, `capture_frame` |
| Anything else | `run_script` (ExtendScript), `ask_user`, `get_chat` |
| Bringing in media | `download_file`, `download_video`, `search_videos` |
| Motion reference library | `search_references`, `get_reference`, `import_reference`, `search_films`, `get_film`, `reference_frames`, `find_blueprints` |
| Motion craft | `list_curves`, `load_skill` |

Use only media you have the rights to. Library items carry credits, and their rights have not been assessed.

</details>

## Security

- The server listens on `127.0.0.1` and checks the Host header, so other computers cannot reach it and web pages cannot use DNS rebinding to get in.
- Every request needs the bearer token in `~/.soar-adobe/token`, which only your user account can read. Do not paste it into a chat or an issue.
- `run_script` runs ExtendScript, which can change files as well as the project. Keep your agent's approval prompts on for work you do not trust.
- The panel's own chat can run shell commands with network access by default. Turn this off in **Settings › Allow shell commands**.

## If it does not connect

1. Open the Soar panel. The server runs only while the panel is open.
2. Check the port. If the default is taken, After Effects uses one from 47421 to 47430 and Premiere Pro uses one from 47431 to 47440. The current address is in `~/.soar-adobe/aftereffects.json` or `~/.soar-adobe/premiere.json`.
3. If **Settings › Connect your own agent** shows **Update**, press it.
4. Start a new agent session. Many agents read their MCP list only when they start.

Still stuck? [Open an issue](../../issues) or email johnathan@usesoar.app.

## Open-source alternatives

- [Dakkshin/after-effects-mcp](https://github.com/Dakkshin/after-effects-mcp) for After Effects
- [leancoderkavy/premiere-pro-mcp](https://github.com/leancoderkavy/premiere-pro-mcp) for Premiere Pro

Choose one of these if you want to read or change the code. Choose Soar if you want a chat inside the app, one-click setup and a server that starts with the panel.

---

Soar is an independent product and is not affiliated with Adobe. Adobe, After Effects and Premiere Pro are trademarks of Adobe.
