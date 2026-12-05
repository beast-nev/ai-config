# AI Config

Shared AI configuration for use across machines.

## Share preferences between Codex, Claude Code, and Pi

Keep all shared preferences in [configs/AGENTS.md](configs/AGENTS.md).
Each tool's global instructions file is a symbolic link to that single file:

| Tool | Link location (default) |
| --- | --- |
| [Codex](https://learn.chatgpt.com/docs/agent-configuration/agents-md) | `~/.codex/AGENTS.md` |
| [Claude Code](https://code.claude.com/docs/en/memory) | `~/.claude/CLAUDE.md` |
| [Pi](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/configuration.md#context-files) | `~/.pi/agent/AGENTS.md` |

Before setup, merge any existing personal instructions into `configs/AGENTS.md`,
then move or back up existing destination files or links. The commands below
create links without replacing existing files. If you use custom config
directories, use those paths instead. Codex uses `CODEX_HOME` when set;
Pi uses `PI_CODING_AGENT_DIR`.

### macOS and Linux

1. Clone this repository somewhere permanent, such as `~/ai-config`.
2. Open Terminal and change to the repository root, for example `cd ~/ai-config`.
3. Run these commands (they work in both zsh and bash).

```bash
mkdir -p ~/.codex ~/.claude ~/.pi/agent
ln -s "$PWD/configs/AGENTS.md" ~/.codex/AGENTS.md
ln -s "$PWD/configs/AGENTS.md" ~/.claude/CLAUDE.md
ln -s "$PWD/configs/AGENTS.md" ~/.pi/agent/AGENTS.md
```

### Windows

Windows calls these **symbolic links** too. Create one with PowerShell's
`New-Item -ItemType SymbolicLink` or Command Prompt's `mklink`.

1. Clone this repository somewhere permanent, such as `%USERPROFILE%\ai-config`.
2. Open PowerShell as Administrator. Windows PowerShell 5.1 needs Administrator
   to create symlinks, even with Developer Mode enabled. To avoid Administrator,
   use the Command Prompt commands below instead.
3. Set `$repo` to this repository's full path, then run these commands.

```powershell
$repo = "$HOME\ai-config"
$source = Join-Path $repo "configs\AGENTS.md"
New-Item -ItemType Directory -Force -Path "$HOME\.codex", "$HOME\.claude", "$HOME\.pi\agent"
New-Item -ItemType SymbolicLink -Path "$HOME\.codex\AGENTS.md" -Target $source
New-Item -ItemType SymbolicLink -Path "$HOME\.claude\CLAUDE.md" -Target $source
New-Item -ItemType SymbolicLink -Path "$HOME\.pi\agent\AGENTS.md" -Target $source
```

Alternatively, in Command Prompt, run these commands from the repository root.
`mklink` works without Administrator when Windows Developer Mode is enabled;
otherwise, run Command Prompt as Administrator.

```cmd
if not exist "%USERPROFILE%\.codex" mkdir "%USERPROFILE%\.codex"
if not exist "%USERPROFILE%\.claude" mkdir "%USERPROFILE%\.claude"
if not exist "%USERPROFILE%\.pi\agent" mkdir "%USERPROFILE%\.pi\agent"
mklink "%USERPROFILE%\.codex\AGENTS.md" "%CD%\configs\AGENTS.md"
mklink "%USERPROFILE%\.claude\CLAUDE.md" "%CD%\configs\AGENTS.md"
mklink "%USERPROFILE%\.pi\agent\AGENTS.md" "%CD%\configs\AGENTS.md"
```

### Edit and verify

1. Edit only `configs/AGENTS.md` for shared preferences; do not create separate copies for each tool.
2. Check the links with `ls -l ~/.codex/AGENTS.md ~/.claude/CLAUDE.md ~/.pi/agent/AGENTS.md` on macOS or Linux, or `Get-Item "$HOME\.codex\AGENTS.md", "$HOME\.claude\CLAUDE.md", "$HOME\.pi\agent\AGENTS.md" | Select-Object FullName, LinkType, Target` in PowerShell. All three must target this repository's `configs/AGENTS.md`.
3. Restart each tool and ask it to summarize the shared preferences.

If Codex does not load the shared file, check for `~/.codex/AGENTS.override.md`,
which takes precedence over `AGENTS.md`. Project-specific instructions can still
add to or override these global preferences.
