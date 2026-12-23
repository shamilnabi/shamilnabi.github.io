---
title: "Run Claude in a VS Code DevContainer with OpenRouter"
date: 2026-12-21
tags: [
    "claude",
    "openrouter",
    "dev-container",
]
# slug: "claude-code-vscode-devcontainer-openrouter"
draft: false
---

The [VS Code Dev Containers](https://code.visualstudio.com/docs/devcontainers/containers) extension lets you use a container as a complete, isolated software development environment. 

### 1. Secrets Setup on Debian / Ubuntu

Install [Seahorse](https://debian.org) - a GNOME GUI tool for managing passwords and encryption keys. It integrates with `GNOME Keyring`:

```powershell
sudo apt-get install -y seahorse
```

Install `secret-tool` to read and write secrets from the CLI:

```powershell
sudo apt-get install -y libsecret-tools
```

Store the OpenRouter API key in GNOME Keyring (you will be prompted to enter the key securely):

```powershell
secret-tool store --label="OPENROUTER_API_KEY" openrouter api_key
```

<br/>

### 2. Dev Container Setup

Create a new dev container based on a `Debian Python` image and select the `Node.js` and `Claude Code` features. Once the container starts, add the following settings to `.devcontainer/devcontainer.json` and rebuild the container to apply them. This injects the OpenRouter API key into the container and configures the required environment variables for Claude Code.

```json
{
	"name": "Python 3",
	"image": "mcr.microsoft.com/devcontainers/python:3-3.15-trixie",
	"features": {
		"ghcr.io/devcontainers/features/node:2": {},
		"ghcr.io/devcontainers-extra/features/claude-code:2": {}
	},
	"initializeCommand": "umask 077 && OPENRO_KEY=$(secret-tool lookup openrouter api_key) && printf 'OPENROUTER_API_KEY=%s\\nANTHROPIC_AUTH_TOKEN=%s\\n' \"$OPENRO_KEY\" \"$OPENRO_KEY\" > .devcontainer/.env",
	"runArgs": [
		"--env-file",
		"${localWorkspaceFolder}/.devcontainer/.env"
	],
	"postStartCommand": "rm -f .devcontainer/.env",
	"containerEnv": {
		"ANTHROPIC_BASE_URL": "https://openrouter.ai/api",
		"ANTHROPIC_API_KEY": "",
		"ANTHROPIC_MODEL": "~deepseek/deepseek-flash-latest",
		"CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1",
		"DISABLE_TELEMETRY": "1",
		"DISABLE_ERROR_REPORTING": "1",
		"CLAUDE_CODE_MAX_CONTEXT_TOKENS": "1000000",
		"CLAUDE_CODE_AUTO_COMPACT_WINDOW": "900000"
	},
	"remoteEnv": {
		"ANTHROPIC_DEFAULT_FABLE_MODEL": "${containerEnv:ANTHROPIC_MODEL}",
		"ANTHROPIC_DEFAULT_HAIKU_MODEL": "${containerEnv:ANTHROPIC_MODEL}",
		"ANTHROPIC_DEFAULT_MODEL": "${containerEnv:ANTHROPIC_MODEL}",
		"ANTHROPIC_DEFAULT_OPUS_MODEL": "${containerEnv:ANTHROPIC_MODEL}",
		"ANTHROPIC_DEFAULT_SONNET_MODEL": "${containerEnv:ANTHROPIC_MODEL}"
	}
}
```

<br/>

### 3. Claude Code

Start the Claude Code in CLI:

```powershell
claude
```
