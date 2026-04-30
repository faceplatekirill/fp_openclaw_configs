# OpenClaw Configuration Guide

This document explains the structure of the two OpenClaw configuration files and the key differences between them.

Both files must be placed in the correct directory and renamed to **`openclaw.json`** to take effect. After replacing the config file, **OpenClaw container is restarting automatically** 

---

## Two Configuration Profiles given here as example:

| File | Use case | Primary model |
|------|----------|---------------|
| `Example_openclaw_Gemini.json` | Cloud inference via Google API | `google/gemini-2.5-flash` |
| `Example_openclaw_Local.json` | Local inference via Ollama | `qwen3:14b` (self-hosted) |

---

## Shared Sections (identical in both files)

### `meta` and `wizard`

```json
"meta": {
  "lastTouchedVersion": "2026.3.8",
  "lastTouchedAt": "2026-03-20T04:49:45.720Z"
}
```

Service metadata — version of OpenClaw that last modified the config, and the timestamp. Not edited manually.

---

### `gateway` — OpenClaw Access

```json
"gateway": {
  "port": 18789,
  "mode": "local",
  "bind": "loopback",
  "auth": {
    "token": "d182a0a279e5391f4cbf3ab80d478ef269e3ccab0a0f5684"
  }
}
```

| Field | Meaning |
|-------|---------|
| `port` | OpenClaw listens on port `18789` → [http://localhost:18789](http://localhost:18789) |
| `mode` / `bind` | Local mode only, bound to loopback (not exposed externally) |
| `auth.token` | Bearer token required to authenticate with the OpenClaw API / UI |


`nodes.denyCommands` lists system-level actions that agents are forbidden from invoking (camera, screen recording, SMS, contacts, etc.).

---

### `plugins` — Faceplate / Ecomet Connector

This is the integration point between OpenClaw and **Faceplate SCADA system**.

```json
"plugins": {
  "allow": ["ecomet-connector"],
  "load": {
    "paths": ["/home/node/.openclaw/workspace/extensions/ecomet-connector"]
  },
  "entries": {
    "ecomet-connector": {
      "enabled": true,
      "config": {
        "hosts": ["192.168.20.199:9002"],
        "protocol": "ws:",
        "login": "User1",
        "password": "1",
        "timeoutMs": 5000
      }
    }
  }
}
```

| Field | Meaning |
|-------|---------|
| `hosts` | Address of the server running Faceplate (`192.168.20.199:9002`) |
| `protocol` | `ws:` — WebSocket connection to Faceplate |
| `login` / `password` | Faceplate user credentials used by OpenClaw to connect to SCADA. Users creation process you can see here: https://github.com/faceplatekirill/fp_demo_project_light#step-1-create-a-user-in-studio|
| `timeoutMs` | Connection timeout — 5 seconds |
| `load.paths` | Path inside the container where the plugin code is located |

> To connect to exact Faceplate instance, update `hosts`, `login`, and `password` here.

---

### `agents.list` — Named Agents

Both files define the same two agents:

#### `main`
The default general-purpose agent. Allowed tools: `skill_run`, `read`.

#### `alarm-analyst`
A specialized agent for SCADA alarm analysis.

```json
{
  "id": "alarm-analyst",
  "model": "google/gemini-2.5-flash",
  "skills": ["scada-alarm-list", "scada-alarm-summary"],
  "workspace": "/home/node/.openclaw/workspace-alarm-analyst"
}
```

| Field | Meaning |
|-------|---------|
| `skills` | The agent uses two SCADA-specific skills: fetching the alarm list and generating alarm summaries |
| `workspace` | Isolated workspace directory for this agent |
| `tools.profile: "minimal"` | Restricted tool access — only what's needed for alarm analysis |
| `tools.deny: ["session_status"]` | Explicitly blocks the `session_status` tool for this agent |

> Note: `alarm-analyst` is pinned to `google/gemini-2.5-flash` in **both** config files, regardless of the primary model. If you're running fully offline, change this to your local model.

---

### `hooks` — Internal System Hooks

```json
"hooks": {
  "internal": {
    "enabled": true,
    "entries": {
      "boot-md": {},
      "bootstrap-extra-files": {},
      "command-logger": {},
      "session-memory": {}
    }
  }
}
```

All four internal hooks are enabled in both configs:

| Hook | Purpose |
|------|---------|
| `boot-md` | Loads markdown files on startup (e.g. workspace `AGENTS.md`) |
| `bootstrap-extra-files` | Copies extra files into the workspace on first boot |
| `command-logger` | Logs all commands executed by agents |
| `session-memory` | Enables persistent memory across sessions |

---

### `agents.defaults` (shared settings)

```json
"compaction": { "mode": "safeguard" },
"maxConcurrent": 4,
"subagents": { "maxConcurrent": 8 },
"sandbox": { "mode": "off" }
```

| Field | Meaning |
|-------|---------|
| `compaction.mode: "safeguard"` | Context window management — compacts conversation history safely |
| `maxConcurrent: 4` | Up to 4 top-level agents can run simultaneously |
| `subagents.maxConcurrent: 8` | Up to 8 sub-agents spawned by those agents |
| `sandbox.mode: "off"` | No sandboxing — agents can interact with the host environment directly |

---

## Key Differences Between the Two Files

### `Example_openclaw_Gemini.json` — Cloud Mode (Google Gemini)

```json
"env": {
  "GOOGLE_API_KEY": "JAzIzaSyDyjntc-g"
},
"agents": {
  "defaults": {
    "model": {
      "primary": "google/gemini-2.5-flash"
    }
  }
}
```

- The primary model is **`google/gemini-2.5-flash`** — a cloud model, requests go to Google's API.
- `tools.profile: "coding"` — broader tool access, suitable for development tasks.
- No `models` section — no custom provider definitions needed (Google is a built-in provider).

---

### `Example_openclaw_Local.json` — Local Mode (Ollama)

```json
"models": {
  "mode": "merge",
  "providers": {
    "custom-192-168-20-122-11434": {
      "baseUrl": "http://192.168.20.122:11434/v1",
      "apiKey": "ollama",
      "api": "openai-completions",
      "models": [
        {
          "id": "qwen3:14b",
          "name": "qwen3:14b (Local)",
          "contextWindow": 32000,
          "maxTokens": 8192,
          "cost": { "input": 0, "output": 0 }
        }
      ]
    }
  }
},
"agents": {
  "defaults": {
    "model": {
      "primary": "custom-192-168-20-122-11434/qwen3:14b"
    }
  }
}
```

| Field | Meaning |
|-------|---------|
| `baseUrl` | Address of the Ollama server on the local network (`192.168.20.122:11434`) |
| `api: "openai-completions"` | Ollama exposes an OpenAI-compatible API — OpenClaw uses the same client |
| `apiKey: "ollama"` | Placeholder key — Ollama doesn't require real authentication |
| `qwen3:14b` | The local model being served — 14B parameter Qwen3 |
| `contextWindow: 32000` | Max context size for this model |
| `cost: 0` | No token billing — it's local |
| `tools.profile: "minimal"` | Narrower tool access — conservative setting for a local model |

The `auth.profiles` block explicitly declares the Google provider in API key mode — it's present here even though the primary model is local, because `alarm-analyst` still uses Gemini.

---

## Summary: What to Change Per Environment

| What you want to change | Where to edit |
|-------------------------|---------------|
| Faceplate server address | `plugins.entries.ecomet-connector.config.hosts` |
| Faceplate login / password | `plugins.entries.ecomet-connector.config.login` / `password` |
| Google API key (Gemini config) | `env.GOOGLE_API_KEY` |
| Ollama server address (Local config) | `models.providers.<id>.baseUrl` |
| Primary model | `agents.defaults.model.primary` |
| Alarm analyst model | `agents.list[alarm-analyst].model` |
