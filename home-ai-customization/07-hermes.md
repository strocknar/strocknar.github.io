---
title: Hermes Agent Integration
description: Install Hermes Agent and configure profile-specific skills, Discord bots, and OpenCode integration
---

[← Model Reference](06-model-reference.md)

---

# 07 — Hermes Agent Integration

Integrate the Hermes Agent web dashboard for unified AI agent management alongside your OpenCode server.

[View Hermes documentation →](https://hermes-agent.nousresearch.com/)

---

## Install on opencode server

Install Hermes on the same host running OpenCode for optimal performance and minimal latency. In this guide, that host is the OpenCode LXC (CT 204); it is not a separate VM.

SSH to the host as `homelab-admin` (configured in [Mobile Agentic Access](05-mobile-agentic-access.md)), then prepare the `opencode` service account:

```bash
ssh homelab-admin@<opencode-lxc-ip>
sudo usermod -s /bin/bash opencode
sudo loginctl enable-linger opencode

# Work as opencode for Hermes installation and configuration
sudo -iu opencode

# Install Hermes
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
```
Run through the config:
- Select "Custom endpoint (enter URL manually)" for the provider
  - Point to `http://<ollama-ip>:11434/v1` (the OpenAI-compatible endpoint)
  - No API key
  - Select one of the available models
  - Auto-detect the context length
- Medium for thinking (if the model supports it; otherwise disable)
- Terminal backend: Local
- Enable any platforms you want (or none and just press Enter), then configure them
  - See the [Discord](#setting-up-discord) section for more instructions
- For "Tools for CLI", select Kanban and possibly the context engine
- Choose "Browser Use"
- I chose "OpenAI (Codex auth) [free]" for the image provider
- Piper for TTS
- Use SearXNG for search
- Most everything else can stay at the defaults

> **Known issue: conversations fill the context window.** Hermes accumulates conversation history without trimming it. On Ollama's default 32K window, an agent conversation in daily use grows to fill the window within just a few responses; from then on every turn gets cut off at the ceiling (`truncated = 1` in the Ollama logs), which Hermes reports as "reasoning consumed the entire budget" or a generic provider error. Set `OLLAMA_CONTEXT_LENGTH=65536` on the Ollama server (see [Inference Backends § Context Length Configuration](04-inference-backends.md)) — and expect to need conversation trimming eventually regardless of window size.

## Configure Compression

Run `hermes config edit` and add or update these sections:

```yaml
model:
  context_length: 65536       # Pins the ceiling so Hermes knows when to trim/compact

compression:
  enabled: true
  # 1. Zero-LLM-call client-side trimming of large old tool outputs
  proactive_prune_tokens: 32000        # Starts clearing stale tool outputs at ~32k tokens
  proactive_prune_min_result_chars: 4000 # Tool outputs larger than ~4k chars get trimmed
  proactive_prune_min_reclaim_tokens: 4096

  # 2. LLM-summarized compaction when conversation still grows past limit
  threshold_tokens: 48000              # Hard token cap (overrides percentage floors)
  tail_mode: lean                      # Keeps a compact recent tail + summary pointers
  protect_first_n: 3                   # Pins system + initial task messages
  protect_last_n: 12                   # Keeps the last 12 messages verbatim
  idle_compact_after_seconds: 1800     # Compacts bloated threads after 30 min idle

auxiliary:
  compression:
    reasoning_effort: low              # Prevents summary calls from thinking too long
```

## Configure the product-owner and worker profiles

Hermes profiles have independent model/provider settings and plugin enablement. Configuring OpenRouter or Superpowers for the default profile does not automatically configure the named profiles. Use the existing OpenRouter setup below as the model/provider reference: `product-owner` uses the same Nemotron model ID, while `implementer`, `researcher`, and `reviewer` use the Ollama server on the Home AI build.

### Set each profile's model

Run the interactive model picker on the Hermes host as `opencode` for each profile. Select OpenRouter and the same exact model ID configured for the default profile for `product-owner`. For the worker profiles, select **Custom endpoint**, enter `http://<ollama_ip_or_dns>:11434/v1`, the installed Ollama model tag, and no API key. Replace every placeholder with the actual endpoint/model values used by your Home AI build.

```bash
hermes -p product-owner model
hermes -p implementer model
hermes -p researcher model
hermes -p reviewer model
```

For example, if the default profile uses `nvidia/nemotron-3-ultra-550b-a55b:free`, select that exact ID for `product-owner`; the `:free` suffix is part of the OpenRouter model ID. Confirm the saved provider/model on each profile without displaying credentials:

```bash
hermes -p product-owner config get model.provider
hermes -p product-owner config get model.default
hermes -p implementer config get model.provider
hermes -p implementer config get model.default
hermes -p researcher config get model.provider
hermes -p researcher config get model.default
hermes -p reviewer config get model.provider
hermes -p reviewer config get model.default
```

The OpenRouter setup later in this section configures the default profile. These profile-specific model-picker steps are still required; changing the default model does not update existing profiles. Use the Ollama endpoint and firewall checks below if a worker cannot reach the server.

### Install Superpowers for all four profiles

Superpowers adds workflows such as brainstorming, writing plans, test-driven development, systematic debugging, and code review. Hermes plugins are installed and enabled per profile. Install it for `product-owner`, `implementer`, `researcher`, and `reviewer` so each role can use the workflows relevant to its task.

First prepare Hermes' managed dependency environment. The `product-owner` profile was installed earlier in this guide; enable it if it is currently disabled. Install and enable Superpowers for the three workers:

```bash
hermes pm install

hermes -p product-owner plugins enable superpowers
hermes -p implementer plugins install obra/superpowers --enable
hermes -p researcher plugins install obra/superpowers --enable
hermes -p reviewer plugins install obra/superpowers --enable
```

If the `product-owner` plugin is not installed, use `hermes -p product-owner plugins install obra/superpowers --enable` instead of `plugins enable`. Likewise, if a worker already has the plugin installed, use `hermes -p <profile> plugins enable superpowers` rather than reinstalling it.

Verify each profile reports Superpowers enabled:

```bash
hermes -p product-owner plugins list
hermes -p implementer plugins list
hermes -p researcher plugins list
hermes -p reviewer plugins list
```

Start fresh conversations after installation so each profile receives the Superpowers bootstrap on its first turn. Superpowers' Hermes integration has no post-compaction hook; if its workflows stop triggering after a long conversation compacts, start a new conversation.

### If a plugin installs but remains disabled

If Hermes reports that it installed the plugin but refused to enable it, first run `hermes pm install`, then retry the enable for the affected profile. For example:

```bash
hermes pm install
hermes -p <profile> plugins enable superpowers
```

This resolved the enablement error on the tested Hermes install. Do not edit or add a `$schema` field to any `plugin.json`: Superpowers' Hermes integration uses its Hermes plugin manifest, and a `plugin.json` may belong to a different agent platform.

## Configure OpenRouter with a local Ollama fallback

This section configures OpenRouter as Hermes's primary inference provider and your Ollama VM as a fallback. Run the Hermes commands on the OpenCode LXC as the `opencode` account (the same account that runs Hermes), not on your workstation. Run Ollama commands on the Ollama VM. This changes Hermes's **agent model**; it does not change the Ollama backend used by other services.

### 1. Check the Ollama endpoint and model

On the Ollama VM, make sure the model is installed. `qwen3:30b` is an example, not a requirement; use a model that fits your available RAM/VRAM.

```bash
ollama pull qwen3:30b
ollama list
```

From the Hermes host, replace `<ollama_ip_or_dns>` with the Ollama VM's private LAN or Tailscale address and check connectivity:

```bash
curl -fsS http://<ollama_ip_or_dns>:11434/api/tags
curl -fsS http://<ollama_ip_or_dns>:11434/v1/models
```

The Ollama service must listen on an address reachable from the Hermes host. Restrict port `11434` to trusted homelab clients in your firewall; do not expose this unauthenticated endpoint to the public internet. For the existing Ollama VM network and context setup, see [Ollama + Open WebUI](../home-ai-guide/09-ollama-open-webui.md) and [Inference Backends](04-inference-backends.md). Hermes's current local-model guide recommends a context window of at least 64K for agent tool use; make sure the server actually serves the configured window, not just that the model supports it.

### 2. Select OpenRouter as the primary model

On the Hermes host, exit any active Hermes chat and run:

```bash
hermes --version
hermes model
```

In the interactive provider/model picker, select **OpenRouter**, authenticate with an API key (or use the offered OpenRouter browser login), then choose or enter this exact model ID:

```text
nvidia/nemotron-3-ultra-550b-a55b:free
```

The `:free` suffix is part of the OpenRouter model ID. Let Hermes prompt for the key; do not put a real key in a command, this Markdown file, or a checked-in config file. Hermes stores API-key credentials in the private `~/.hermes/.env` file and writes the provider/model selection to `~/.hermes/config.yaml`. `hermes config set OPENROUTER_API_KEY ...` also writes to `.env`, but entering a key as a command argument can leave it in shell history, so use the interactive picker instead.

Confirm the saved route without displaying any key:

```bash
hermes config get model.provider
hermes config get model.default
hermes auth status openrouter
```

The main model block should resolve to this shape (Hermes may also write `base_url` and `api_mode`):

```yaml
model:
  provider: openrouter
  default: nvidia/nemotron-3-ultra-550b-a55b:free
```

If the exact model ID is not in the live picker, check OpenRouter's [current model page](https://openrouter.ai/nvidia/nemotron-3-ultra-550b-a55b) and select the free variant only if it is still offered. Model availability and free-provider capacity can change.

### 3. Add the fallback chain

Hermes uses a top-level `fallback_providers` list; it does **not** use `model.fallbacks`. Add entries in the order you want them tried. The optional OpenRouter `openrouter/free` router comes before the local server below. It selects among currently available free models, so the exact model used is not pinned.

Run the interactive manager on the Hermes host:

```bash
hermes fallback add
```

Add `openrouter` with model `openrouter/free`, then run the same command again and choose **Custom endpoint** for Ollama. Enter `http://<ollama_ip_or_dns>:11434/v1`, the exact installed Ollama model name (for example `qwen3:30b`), and no API key. Replace the host placeholder with the same private address tested above. If your installed Hermes version does not offer a custom endpoint in this picker, edit `~/.hermes/config.yaml` with `hermes config edit` and merge this top-level list with the rest of the file:

```yaml
fallback_providers:
  - provider: openrouter
    model: openrouter/free
  - provider: custom
    model: qwen3:30b
    base_url: http://<ollama_ip_or_dns>:11434/v1
```

Do not replace the entire config file with this snippet. Leave `api_key` out for a local Ollama endpoint; Ollama's OpenAI-compatible API ignores the placeholder key Hermes supplies for keyless local servers. If you prefer not to use the extra OpenRouter router, omit its entry and keep only the custom Ollama entry. Check the order and routes without revealing credentials:

```bash
hermes fallback list
hermes fallback check
```

`hermes fallback check --live` is optional and sends a small inference request to each eligible fallback; it can use OpenRouter free quota. The current schema also supports `base_url` on a `provider: custom` fallback entry. Do not copy the obsolete nesting `model: { fallbacks: ... }`, nor put an Ollama API key in the file.

### 4. Validate and test

Run Hermes diagnostics and a short ordinary request:

```bash
hermes config check
hermes doctor
hermes chat --oneshot -q "Reply with exactly: ok"
```

To check **automatic fallback**, first ensure `hermes fallback check --live` reports the Ollama entry ready. Then, if you want an end-to-end test, run a one-off request using a deliberately nonexistent OpenRouter model ID; replace the example suffix with a random string so it cannot collide with a real model:

```bash
hermes chat --oneshot --provider openrouter \
  --model nvidia/nemotron-3-ultra-550b-a55b:free-NOT-A-REAL-MODEL-<random> \
  -q "Reply with exactly: fallback-ok"
```

The OpenRouter lookup should fail, after which Hermes should report a model-fallback notice and answer using the next configured entry. With `openrouter/free` first, a successful answer may come from that entry rather than Ollama; to test Ollama specifically, temporarily remove the `openrouter/free` entry, repeat this one-off test, then restore the entry. This is an optional failure-path test, not a normal way to use the agent. Do not use a paid model ID or leave a deliberately invalid model as the configured default.

### Account limits and the Gemini experiment

OpenRouter's [current rate-limit documentation](https://openrouter.ai/docs/limits) lists free-model request limits of 20 requests/minute and 50/day when an account has purchased less than $10 in credits, and 20/minute and 1,000/day after at least $10 in lifetime credit purchases. It describes a purchase threshold, not a required single $10 deposit or a promise that free models will have capacity. The same documentation currently notes that rounding/top-up fees can make the higher daily ceiling start at $9 purchased; check the live limits and `GET /api/v1/key` for the account-specific free-model counter. A credit purchase adds account credit; it is not spent merely because a `:free` model is selected, but paid models or other paid features can consume the balance. Eligibility, counters, capacity, and policy may change.

The earlier Gemini test recorded `gemini-3.8-flash` returning HTTP 429 while Hermes sent its large prompt/tool context. Treat that as an observed account/test outcome, not proof of a universal 250K input-tokens-per-minute limit. Google's [rate-limit documentation](https://aistudio.google.com/docs/rate-limits) says active limits vary by model, project, and usage tier and should be checked in AI Studio; Hermes can also make additional model calls for auxiliary tasks. This guide does not configure Gemini as a fallback.

### Troubleshooting

| Symptom | Check and action |
|---|---|
| OpenRouter HTTP 401 | A 401 means the key is missing, invalid, disabled, or not being used for the selected provider. Check `hermes auth status openrouter`, make sure `model.provider` is `openrouter`, and use `hermes model` to enter/replace the key through its prompt. Do not paste the key into a diagnostic command or share `.env`. `hermes auth reset openrouter` only clears a provider cooldown; it does not repair or replace a bad key. |
| OpenRouter HTTP 400 or model not found | Copy the full model ID from OpenRouter's live catalog, including provider prefix and `:free` suffix. A short alias or a model ID belonging to another provider may be invalid. Check the reported error for an unsupported request parameter; don't guess at substitutions. |
| HTTP 429 | Determine which service returned it: OpenRouter's free request-per-minute/day limit, an upstream provider's capacity, or another provider such as Gemini's project/model quota. Check response status/headers and `hermes logs errors --since 30m`; honor any `Retry-After`, inspect OpenRouter usage/limits, and let the configured fallback take over. A 429 does not imply the same fixed token limit for every account. |
| `Unknown provider 'custom:ollama'` | Hermes is configured to use a *named* custom endpoint called `ollama`, but `providers.ollama` is missing from `~/.hermes/config.yaml`. Re-run `hermes model` and configure the endpoint, or add the named-provider block shown below. |
| Ollama fallback is not ready | On the Hermes host, re-run the `/api/tags` and `/v1/models` curls using the real host address. On the Ollama VM, confirm the model appears in `ollama list`, the service listens beyond loopback, firewall rules permit the Hermes host, and the server context is large enough. Then run `hermes fallback check` again. |

For a named Ollama endpoint, merge this into `~/.hermes/config.yaml` (keep the rest of the file):

```yaml
providers:
  ollama:
    api: http://<ollama_ip_or_dns>:11434/v1
    default_model: qwen3:30b

model:
  provider: custom:ollama
  default: qwen3:30b
```

Use the exact model tag installed on Ollama. `provider: custom:ollama` requires the matching `providers.ollama` entry; by contrast, the fallback example above uses the generic `provider: custom` and supplies its URL directly on that fallback entry.

Sources: [Hermes provider setup](https://hermes-agent.nousresearch.com/docs/integrations/providers), [Hermes fallback providers](https://hermes-agent.nousresearch.com/docs/user-guide/features/fallback-providers), [Hermes CLI reference](https://hermes-agent.nousresearch.com/docs/reference/cli-commands), [OpenRouter model](https://openrouter.ai/nvidia/nemotron-3-ultra-550b-a55b), [Ollama OpenAI compatibility](https://docs.ollama.com/openai), and [Ollama Qwen3 library](https://ollama.com/library/qwen3:30b).

---

## Web Dashboard

Configure the Hermes dashboard as a systemd service:

```bash
sudo vim /etc/systemd/system/hermes-dashboard.service
```

```ini
[Unit]
Description=Hermes Agent Web Dashboard
After=network.target

[Service]
Type=simple
User=opencode
WorkingDirectory=/home/opencode/.hermes

# NETWORK BIND PARAMETERS
Environment=HOST=0.0.0.0
Environment=PORT=3000

# MANDATORY AUTH CONFIGURATION (Satisfies the 0.0.0.0 gate)
Environment=HERMES_DASHBOARD_BASIC_AUTH_USERNAME=admin
Environment=HERMES_DASHBOARD_BASIC_AUTH_PASSWORD=password
# Secret ensures your web session tokens persist across systemd service restarts
Environment=HERMES_DASHBOARD_BASIC_AUTH_SECRET=generate_any_random_string_here

ExecStart=/home/opencode/.local/bin/hermes dashboard --host 0.0.0.0 --port 3000
Restart=always
RestartSec=5
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=hermes-dashboard

[Install]
WantedBy=multi-user.target
```

### Start the service

```bash
# Reload the systemd manager configuration
sudo systemctl daemon-reload

# Enable the service to launch automatically on boot
sudo systemctl enable hermes-dashboard.service

# Start the dashboard service right now
sudo systemctl start hermes-dashboard.service

# Check logs
sudo journalctl -u hermes-dashboard.service -n 20
```

### Verify

Navigate to `http://<YOUR-HERMES-TAILSCALE-IP>:3000`

For NPM package installation (optional):
- Add to your package.json and run `npm install`

---

## Kanban Dispatcher as a System Service

The Hermes Kanban dispatcher runs inside the gateway by default (`kanban.dispatch_in_gateway: true`). If the gateway restarts (Discord websocket failures, SIGUSR1 reloads, OOM kills), the dispatcher restarts too, which aborts any running kanban workers with:

```
Kanban owner refused: Kanban owner silent for 354s: Gateway starting: deadline
```

Run the dispatcher as a standalone systemd service so it survives gateway restarts, reboots, and crashes independently.

### 1. Disable the in-gateway dispatcher

```bash
hermes config set kanban.dispatch_in_gateway false
```

### 2. Create the systemd service

```bash
sudo vim /etc/systemd/system/hermes-kanban-daemon.service
```

```ini
[Unit]
Description=Hermes Kanban Dispatcher Daemon
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=opencode
Group=opencode
WorkingDirectory=/home/opencode
Environment=PATH=/home/opencode/.local/bin:/usr/local/bin:/usr/bin:/bin
Environment=HOME=/home/opencode
ExecStart=/home/opencode/.local/bin/hermes kanban daemon --interval 30 --max 4 --verbose
Restart=always
RestartSec=10
StandardOutput=journal
StandardError=journal
SyslogIdentifier=hermes-kanban-daemon

# Resource limits
MemoryMax=2G
CPUQuota=200%

# Security
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ReadWritePaths=/home/opencode/.hermes/kanban

[Install]
WantedBy=multi-user.target
```

**Key parameters:**
- `--interval 30` — dispatcher tick every 30 seconds
- `--max 4` — max 4 concurrent worker spawns per tick
- `ReadWritePaths` — allows access to the kanban SQLite DB and logs

### 3. Start and enable the service

```bash
sudo systemctl daemon-reload
sudo systemctl enable hermes-kanban-daemon.service
sudo systemctl start hermes-kanban-daemon.service
```

### 4. Verify

```bash
# Check service status
sudo systemctl status hermes-kanban-daemon.service

# Follow live logs
sudo journalctl -u hermes-kanban-daemon -f

# Test dispatcher (should show zero reclaims/crashes if no stale workers)
hermes kanban dispatch --dry-run
```

### 5. Management commands

| Action | Command |
|--------|---------|
| Status | `sudo systemctl status hermes-kanban-daemon` |
| Logs (live) | `sudo journalctl -u hermes-kanban-daemon -f` |
| Logs (all) | `sudo journalctl -u hermes-kanban-daemon` |
| Restart | `sudo systemctl restart hermes-kanban-daemon` |
| Stop | `sudo systemctl stop hermes-kanban-daemon` |
| Disable auto-start | `sudo systemctl disable hermes-kanban-daemon` |

### 6. Confirm tasks complete through gateway restarts

With the external daemon running, kanban workers no longer fail when the gateway restarts. Create a test task:

```bash
hermes kanban create "Test task" --assignee implementer --body "Verify dispatcher survives gateway restart"
```

Then trigger a gateway restart:

```bash
sudo systemctl restart hermes-gateway  # or whatever your gateway service is named
```

The task will continue running and complete. You'll receive Discord notifications if subscribed.

---

## Attach to OpenCode

Configure Hermes to delegate tasks to OpenCode:

```bash
vim ~/.hermes/config.yaml
```

Scroll down to the `tools` or `mcp_servers:` section. If it doesn't exist, append the OpenCode block to enable delegation:

```yaml
tools:
  opencode:
    enabled: true
    executable_path: "/home/opencode/.opencode/bin/opencode" # Adjust if 'which opencode' outputs differently
    default_workspace: "/opt/repos"       # The baseline path to your code repos
```

---

## Using the Dashboard

1. Open your Hermes Dashboard on your phone: `http://<YOUR-HERMES-TAILSCALE-IP>:3000`
1. Log in using the Basic Auth credentials you established in your systemd file
1. Tap the Menu icon and navigate to the Skills tab
1. Look under the Autonomous AI Agents category for OpenCode CLI
1. Click Enable / Install

Now you can use the Hermes web interface as a unified control panel for both Hermes Agent and OpenCode, managing AI agents from your phone while keeping all capabilities integrated.

---

## Setting up Discord

### How to Create a Free Personal Server

1. Open Discord and look at the left sidebar (where server icons are listed).
2. Click the green "+" plus icon ("Add a Server").
3. Select Create My Own.
4. Choose For me and my friends.
5. Name the server (e.g., Hermes Control Room) and click Create.

Once created, you are automatically the Server Owner. This gives you full administrative privileges to invite the bot using the URL you generated in Step 4 of the Discord guide.

### Create the Bot

To create your initial Discord bot application, you must sign into the [Discord Developer Portal](https://discord.com/developers/applications) and register a new app container.

1. Sign In and Create Application: 
    1. Open the [Discord Developer Portal](https://discord.com/developers/applications) and log in using your personal Discord user credentials
    2. Click the New Application button in the top-right corner
    3. Enter an Application Name like HermesAgent, accept the terms, and click Create.
2. Generate the Bot User Profile: 
    1. Click on the Bot tab in the left sidebar menu
    2. Customize your bot display name or profile image
    3. Toggle Public Bot to ON under authorization options
3. Turn on the required Privileged Gateway Intent:
  1. Scroll down to Privileged Gateway Intents and enable Message Content Intent, then click Save Changes. Server Members Intent is only needed if you use username-based or role-based allowlists; Presence Intent is not required.
4. Copy Your Secret Token: 
    1. Find the Token area near the top of the Bot page
    2. Click Reset Token, and copy the private token string immediately before it becomes hidden forever
6
### Invite the Bot to Your Server

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications) and click on your Hermes application.
2. In the left sidebar, click on Installation.
3. Under Installation Contexts, enable Guild Install. User Install is optional; a normal bot can receive your DMs when you and the bot share a server.
4. Look down at the Default Install Link section. Change the dropdown menu from "None" to Discord Provided Link.
5. Under Guild Install → Scopes, select `bot` and `applications.commands`.
6. Under Permissions, select the following checkmarks:
    - View Channels (Read Messages)
    - Send Messages
    - Read Message History
7. Click the Copy button next to the generated URL at the top of the Installation page.
8. Paste this link into a new browser tab.
9. Select either your server from the dropdown list or install the application to your Account / Profile, click Continue, and then click Authorize.

### Give the product-owner profile its own Discord bot

To DM `product-owner` directly, give that Hermes profile a dedicated Discord bot. This keeps it separate from the default agent. Create a second Discord application and bot by repeating the Developer Portal steps above, then invite that bot to your Hermes server. Keep each bot token private.

Configure the bot for the named Hermes profile on the OpenCode LXC:

```bash
hermes -p product-owner setup gateway
```

Choose Discord, enter the new bot's token in the prompt, and allowlist your own Discord user when the wizard offers it. The wizard configures the bot for `product-owner`; do not copy the default profile's Discord token or allowlist into this profile. Hermes denies Discord messages by default when no access policy is configured.

Check that the profile's bot is connected:

```bash
hermes -p product-owner gateway status
hermes gateway status
```

On a multiplexed Hermes host, the existing default gateway serves unparked named profiles too. Do not install a second gateway service for `product-owner`; configure its bot through the profile-scoped setup command above. Once connected, open a DM with the product-owner bot in Discord. Direct messages do not require an @mention. For gateway behavior and current Discord permissions, see the [Hermes Discord setup guide](https://hermesagent.com/docs/user-guide/messaging/discord) and [multi-profile gateway guide](https://hermesagent.com/docs/user-guide/multi-profile-gateways).

---
[← Model Reference](06-model-reference.md)
