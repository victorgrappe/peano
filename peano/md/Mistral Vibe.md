---
type: "[[Application]]"
created_by: "[[Mistral AI]]"
---
# Models

- [[Mistral Large 4]]
- [[Mistral Medium 3.5]]
- [[GLM 5.3 (Mistral Hosted)]]
- [[GLM 5.3 Flash (Mistral Hosted)]]
- [[DeepSeek V4.1 Flash (Mistral Hosted)]]

# 2 Modes

## Mistral Vibe Work
## Mistral Vibe Code

### Commands


#### Bash commands
```
vibe "fix the failing tests"   # start with a prompt
vibe -p "summarize README.md"  # one-shot, prints and exits
vibe -c                        # continue your last session in this folder
vibe --resume                  # pick a session from the list
vibe --version                 # check installed version
```

#### Slash Commands

| Command | Action                                                                                                                                                                         |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| /model  | Switch model between:<br>- Mistral Large 4<br>- Mistral Medium 3.5<br>- GLM 5.3 (Mistral Hosted)<br>- GLM 5.3 Flash (Mistral Hosted)<br>- DeepSeek V4.1 Flash (Mistral Hosted) |
| /clear  | Start a new conversation. Optionally pass a prompt to it                                                                                                                       |

#### Shortcuts

| Combination | Action                                                                                                                                                                                                                                                                                              |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [MAJ]+[TAB] | Cycle over:<br>	- ask: Ask for approval before every tool execution<br>	- accept edits: Default — auto-approves file edits, asks for other tools<br>	- smart approve: A classifier auto-runs calls it judges safe, asks for risky ones<br>	- auto approve: Auto-approves all tool calls (YOLO mode) |
|             |                                                                                                                                                                                                                                                                                                     |



### Layout
Here's the standard layout for a repo set up for Mistral Vibe. Everything lives under `.vibe/` at the project root (loaded only once the folder is trusted) plus an `AGENTS.md`:

```
my-repo/
├── AGENTS.md                  # Directory-scoped instructions for the model (repo root)
├── .vibe/
│   ├── config.toml            # Project-specific config, overrides ~/.vibe/config.toml
│   ├── hooks.toml             # Project hooks (lifecycle events)
│   ├── skills/                # Project skills (each a subdir with SKILL.md)
│   ├── agents/                # Custom agents / subagents (*.toml)
│   ├── prompts/               # Custom prompts (*.md)
│   └── plugins/               # Project plugins
└── .agents/
    └── skills/                # Standard Agent Skills directory (also picked up)
```

### Key points
- **`AGENTS.md`**
	- the most important file
	- Vibe loads it at startup from the project root; subdirectory `AGENTS.md` files are injected lazily when files below them are read. 
	- Put 
		- build commands
		- conventions
		- "do/don't" rules here.
- **`.vibe/config.toml`**
	- per-project settings (
		- model, 
		- tool permissions, 
		- enabled tools/skills)
	- Only loaded for **trusted** folders; 
	- Vibe prompts to trust on first open, and the trust decision is stored in `~/.vibe/trusted_folders.toml` (not in the repo).
- **`.vibe/hooks.toml`*
	- hooks like 
		- `pre_tool`, 
		- `post_agent`, 
		- `session_start` (e.g. run lint after each turn).
- **Skills**
	- `.vibe/skills/<name>/SKILL.md` with YAML frontmatter (`name`, `description`)
	- discoverable via the `skill` tool and `/skills`.
- **Secrets** 
	- API keys go in `~/.vibe/.env` (user-level), never in the repo. 
	- Don't commit any `.env` files.
- **Version control**
	- all of the above is meant to be committed so the whole team shares the setup. 
	- Your personal overrides live outside the repo (`~/.vibe/`), so nothing to gitignore beyond your usual rules.

Minimal setup for most repos is just an `AGENTS.md` at the root; 
add `.vibe/` pieces only as needed. 
I notice your `peano` vault has a plugin committed already — want me to check whether it follows this layout, or scaffold an `AGENTS.md`/`.vibe/` structure for it?



# Security


