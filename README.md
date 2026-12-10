# opencode plugin for Oh My Zsh

Zsh plugin for the [opencode](https://opencode.ai) AI coding agent. Compatible with [oh-my-zsh](https://github.com/ohmyzsh/ohmyzsh).

## Prerequisites

- **opencode CLI** — install with `npm install -g opencode-ai`, or follow the [install guide](https://opencode.ai/docs)
- **zsh 5.1+** — any modern zsh works. No oh-my-zsh dependency for standalone use, but `$ZSH_CACHE_DIR` must be set for completions (oh-my-zsh sets this automatically; for standalone shells the plugin falls back to `$HOME/.cache/zsh`)

## Installation

1. Clone this repository into your Oh My Zsh `custom/plugins` directory:

```
git clone https://github.com/emamut/omz-opencode-plugin ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/opencode
```

2. Add `opencode` to the `plugins` array in your `~/.zshrc`:

```
plugins=(... opencode)
```

3. Reload your shell:

```
exec zsh
```

### Standalone (source directly)

Clone the repo and source the plugin file from `.zshrc`:

```bash
git clone https://github.com/emamut/omz-opencode-plugin.git ~/.zsh-opencode-plugin
echo 'source ~/.zsh-opencode-plugin/opencode.plugin.zsh' >> ~/.zshrc
source ~/.zshrc
```

## Quick Start

| If you want to... | Type this |
| --- | --- |
| Launch opencode in this project | `oc` |
| Pick up where you left off | `occ` |
| Ask a quick question, no TUI | `ocr "question"` |
| Attach to a remote server | `oca <url>` |
| Check your usage and costs | `ocst` |
| Upgrade to the latest version | `ocup` |

## Aliases

All aliases use the `oc` prefix. The scheme helps you guess them:

| After `oc` | What it means | Examples |
| --- | --- | --- |
| 1 letter | Flag name | `ocm` = `--model`, `ocp` = `--prompt` |
| 2 letters | Subcommand | `ocr` = run, `ocmo` = models |
| 3+ letters | Subcommand + flag or subcommand | `ocmor` = models `--refresh` |
| Natural | Common verb from other tools | `oclogin` / `oclogout` |

Prefix `oc` runs `opencode` (the TUI). Add `c` for `--continue` to resume where you left off: `occ`, `ocrc`.

### Core TUI
| Alias | Command | Description |
| --- | --- | --- |
| `oc` | `opencode` | Launch TUI |
| `occ` | `opencode --continue` | Continue last session |
| `ocfc` | `opencode --fork --continue` | Fork last session |
| `ocm` | `opencode --model` | Launch with a specific model |
| `ocp` | `opencode --prompt` | Launch with an initial prompt |
| `ocpu` | `opencode --pure` | Launch without plugins |

### Run (non-interactive)
| Alias | Command | Description |
| --- | --- | --- |
| `ocr` | `opencode run` | Run non-interactive |
| `ocrc` | `opencode run --continue` | Continue in run mode |
| `ocrs` | `opencode run --share` | Run and share the session |
| `ocrj` | `opencode run --format json` | Run with JSON output |
| `ocrf` | `opencode run --file` | Run with files attached |
| `ocra` | `opencode run --attach` | Run attached to a server |
| `ocrq` | `opencode run --dangerously-skip-permissions` | Quick run (skip permission asks) |

### Server
| Alias | Command | Description |
| --- | --- | --- |
| `ocs` | `opencode serve` | Start headless server |
| `ocw` | `opencode web` | Start server with web UI |
| `oca` | `opencode attach` | Attach TUI to running server |
| `ocacp` | `opencode acp` | Start ACP server |

### Auth
| Alias | Command | Description |
| --- | --- | --- |
| `ocau` | `opencode auth` | Manage credentials |
| `oclogin` | `opencode auth login` | Log in to a provider |
| `ocaul` | `opencode auth list` | List authenticated providers |
| `oclogout` | `opencode auth logout` | Log out of a provider |

### Models
| Alias | Command | Description |
| --- | --- | --- |
| `ocmo` | `opencode models` | List available models |
| `ocmor` | `opencode models --refresh` | Refresh models cache |
| `ocmov` | `opencode models --verbose` | List models with metadata |

### MCP
| Alias | Command | Description |
| --- | --- | --- |
| `ocmc` | `opencode mcp` | Manage MCP servers |
| `ocmca` | `opencode mcp add` | Add an MCP server |
| `ocmcl` | `opencode mcp list` | List MCP servers |
| `ocmcau` | `opencode mcp auth` | Authenticate with an MCP server |
| `ocmclo` | `opencode mcp logout` | Remove MCP credentials |
| `ocmcd` | `opencode mcp debug` | Debug MCP connection issues |

### Agents
| Alias | Command | Description |
| --- | --- | --- |
| `ocag` | `opencode agent` | Manage agents |
| `ocagl` | `opencode agent list` | List agents |
| `ocagc` | `opencode agent create` | Create a new agent |

### Sessions
| Alias | Command | Description |
| --- | --- | --- |
| `ocse` | `opencode session` | Manage sessions |
| `ocsel` | `opencode session list` | List sessions |
| `ocsed` | `opencode session delete` | Delete a session |

### Stats
| Alias | Command | Description |
| --- | --- | --- |
| `ocst` | `opencode stats` | Show usage statistics |
| `ocstm` | `opencode stats --models` | Show per-model usage breakdown |

### Export/Import
| Alias | Command | Description |
| --- | --- | --- |
| `ocex` | `opencode export` | Export session data as JSON |
| `ocim` | `opencode import` | Import session from JSON/URL |

### GitHub
| Alias | Command | Description |
| --- | --- | --- |
| `ocgh` | `opencode github` | Manage GitHub agent |
| `ocghi` | `opencode github install` | Install GitHub agent |
| `ocghr` | `opencode github run` | Run GitHub agent |
| `ocpr` | `opencode pr` | Fetch PR and run opencode on it |

### Plugins
| Alias | Command | Description |
| --- | --- | --- |
| `ocpl` | `opencode plugin` | Install a plugin |
| `ocplug` | `opencode plug` | Shorthand for `plugin` |
| `ocplg` | `opencode plugin --global` | Install plugin globally |

### Debug/Database
| Alias | Command | Description |
| --- | --- | --- |
| `ocdbg` | `opencode debug` | Debugging and troubleshooting |
| `ocdb` | `opencode db` | Database utilities |
| `ocdbp` | `opencode db path` | Print database file path |
| `ocdbm` | `opencode db migrate` | Migrate JSON data to SQLite |

### Maintenance
| Alias | Command | Description |
| --- | --- | --- |
| `ocup` | `opencode upgrade` | Upgrade opencode |
| `ocun` | `opencode uninstall` | Uninstall opencode |
| `occom` | `opencode completion` | Print shell completion script |

## Examples

```bash
# Start or continue a session in the current project
oc

# Continue where you left off
occ

# Ask a one-shot question without entering the TUI
ocr "What does this function do?"

# List available models from all configured providers
ocmo

# Run with JSON output, useful for scripting
ocrj "Check for security issues" > audit.json

# Start a headless server that other terminals can attach to
ocs --port 4096

# Attach a TUI to that server from another terminal
oca http://localhost:4096

# Show token usage and cost
ocst

# Install a plugin
ocpl opencode-model-scout
```

## Completion

On the first shell startup after enabling this plugin, `opencode completion zsh` runs in the background and caches the output to `$ZSH_CACHE_DIR/completions/_opencode`. After that, tab-completion works for all opencode commands and flags.

If completions are missing or outdated, regenerate them manually:

```bash
opencode completion zsh > "$ZSH_CACHE_DIR/completions/_opencode"
```

## Custom Aliases (OMZ Custom)

You can add your own aliases to `~/.oh-my-zsh/custom/aliases.zsh` (or any file in `$ZSH_CUSTOM`) to extend the plugin.

| Alias | Command | Description |
| --- | --- | --- |
| `git vlone` | `git clone --depth 1` | Shallow clone a repository (faster, less history) |

To enable, create the file if it doesn't exist and add your aliases:

```bash
# ~/.oh-my-zsh/custom/aliases.zsh
alias git-vlone='git clone --depth 1'
```

Then reload: `source ~/.zshrc`

> **Tip:** The `vlone` name comes from "very light clone" — a shallow clone that downloads only the latest commit.

## License

MIT — see [LICENSE](LICENSE)