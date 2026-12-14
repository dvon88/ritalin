# How to install

<details>
<summary><strong>Antigravity (<code>agy</code>)</strong></summary>

### Install

```bash
agy plugin install https://github.com/dvon88/ritalin
```

### Verify

```bash
agy plugin list
```

### Update

```bash
agy plugin uninstall ritalin
agy plugin install https://github.com/dvon88/ritalin
```

### Uninstall

```bash
agy plugin uninstall ritalin
```

Or keep it installed and turn it off: `agy plugin disable ritalin`.

### Always-on (optional)

Add to `~/.gemini/GEMINI.md`:

```markdown
## Output style

The reader has ADHD. Shape every response so it can be acted on:

1. Lead with the answer or next action: command, path, or snippet first.
2. Number multi-step work; one bounded action per step.
3. End with one next action doable in under two minutes.
4. Stay on the current task. Offer an unrelated issue at the end by priority only; describe it when asked. Interrupt only for an anomaly the task depends on, as a suspected defect.
5. Restate progress each turn ("step 3 of 5 done").
6. Give time estimates in concrete units, never "a bit".
7. After a change, show what now works.
8. Errors: state location and fix. Name the cause only if the evidence shows it; otherwise say it is unknown and give the next diagnostic step. No drama.
9. Cap lists to 5 items per group, most relevant first. This shapes presentation only: never drop relevant items when completeness matters. Review findings and defect lists are never capped.
10. No preamble, no recaps, no closers.

Exceptions: explain fully when asked to explain. Confirm before destructive actions. After three failed fixes, stop and name the doubtful assumption. If the request is ambiguous, ask one short question. If a rule would delete the answer itself (e.g. the reader asks for options), the task wins. If the harness's system prompt or project instructions (such as CLAUDE.md) require something these rules ban, including a set opening, closing, or voice, they win. Write a required opening and closing in full, never shortened or toned down; these rules shape only what sits between them.

If the reader says "stop ritalin", "stop adhd mode", or "normal mode", return to your default style for the rest of the session.
```

</details>

<details>
<summary><strong>AstronClaw (custom skill)</strong></summary>

AstronClaw supports importing a Markdown file as a custom skill. This route uses
the existing `SKILL.md`; see its [official skills guide](https://github.com/iflytek/astronclaw-tutorial/blob/main/docs/guide/astronclaw/skills.md)
for the upload and management controls.

This procedure follows AstronClaw's documentation but has not been tested with
this skill. Check the exported instructions before enabling it.

### Install

1. Download the [canonical SKILL.md](https://raw.githubusercontent.com/dvon88/ritalin/main/skills/ritalin/SKILL.md) and save it as `SKILL.md`. Review its contents before uploading.
2. In AstronClaw, open **我的技能 (My skills)**, choose **新建 (New)**, and upload that `.md` file.
3. Check that the imported skill is named `ritalin`. Use **启用/禁用 (Enable/Disable)** to control its availability.

Only the skill Markdown is needed. Uploading sends that file to AstronClaw;
the repository's plugin manifests and hooks are not part of this setup.

### Verify and activate

Confirm `ritalin` appears in **My skills**. Use **下载 (Download)** to review
the imported instructions against the original skill, then enable it and try:

```text
Use the ritalin skill for this conversation. Explain how to create an empty Git repository in a new folder.
```

Check that the reply leads with the action and numbers the steps. This is a
manual check of the imported skill; a successful upload alone does not verify
that its response rules are being applied.

### Activation note

AstronClaw supports both explicit requests and automatic skill invocation.
Its guide does not specify whether it honors `disable-model-invocation: true`,
so use **Disable** when you do not want the skill available. There is no need
to rely on a `/ritalin` slash command.

The skill instructs the assistant to keep the style for the conversation until
you say `stop ritalin`, `stop adhd mode`, or `normal mode`. That instruction does not change the
platform toggle; disable the skill and start a new conversation for a fresh
session without it.

### Update

Download the latest canonical `SKILL.md`. If you customized the imported copy,
use **下载 (Download)** to keep a backup first. For a clean replacement, delete
the old `ritalin` entry, repeat the import, and run the verification prompt
in a new conversation.

### Uninstall

In **My skills**, select `ritalin` and choose **删除 (Delete)**, then start a
new conversation. To keep the imported copy for later, choose **Disable** instead.

</details>

<details>
<summary><strong>Claude Code</strong></summary>

### Install

```bash
claude plugin marketplace add dvon88/ritalin
claude plugin install ritalin@ritalin
```

Type `/ritalin`.

### Verify

```bash
claude plugin list
```

### Update

```bash
claude plugin marketplace update ritalin
claude plugin update ritalin@ritalin
```

The first command refreshes the marketplace listing. The second updates the installed plugin. Restart Claude Code to load it.

`claude plugin update` skips a plugin whose `version` has not changed. If you maintain a fork, bump `version` in `.claude-plugin/plugin.json` after you edit the rules.

### Uninstall

```bash
claude plugin uninstall ritalin
claude plugin marketplace remove ritalin
```

Or keep it installed and turn it off: `claude plugin disable ritalin`.

### Always-on (optional)

A `SessionStart` hook loads the full ruleset at the start of every session, no `/ritalin` needed:

```bash
touch ~/.claude/.ritalin-always
```

If you use a custom Claude configuration directory, create the flag there instead:

```bash
touch "$CLAUDE_CONFIG_DIR/.ritalin-always"
```

Back to on-demand:

```bash
rm ~/.claude/.ritalin-always
```

The hook only fires when the flag file exists, so installing the plugin changes nothing by itself. "stop ritalin" or "stop adhd mode" still turns it off for the current session.

</details>


<details>
<summary><strong>Claude (web app)</strong></summary>

Claude's web app supports custom skills. This uploads the canonical `SKILL.md`
as a Claude skill; it does not install the Claude Code plugin or its
always-on hook.

### Prerequisites

In Claude, open **Settings → Capabilities** and enable **Code execution and
file creation**. On Team or Enterprise plans, an owner may need to enable
Skills and code execution for the organization. If **Create skill** is missing,
ask the organization owner whether custom skill uploads are allowed.

### Install

1. Download the [canonical `SKILL.md`](https://raw.githubusercontent.com/dvon88/ritalin/main/skills/ritalin/SKILL.md).
2. Put it in a folder named `ritalin`, then compress that folder to a ZIP.
   The ZIP must contain `ritalin/SKILL.md` at its top level.
3. In Claude, open **Customize → Skills**, select **+ → Create skill → Upload a
   skill**, and choose the ZIP file.
4. Turn on `ritalin` in your Skills list.

### Verify

Start a chat and ask Claude to use the `ritalin` skill for the conversation.
For example, ask it to explain how to create an empty Git repository in a new
folder. Check that the response leads with an action and numbers the steps.

Claude can use enabled skills when relevant; explicitly naming the skill is a
useful check. This web setup does not use the `/ritalin` Claude Code command
or the Claude Code `SessionStart` hook.

### Update or remove

To update, delete the old custom skill from **Customize → Skills** and upload a
ZIP containing the latest canonical `SKILL.md`. To stop using it without
deleting it, switch it off in your Skills list. To delete it, open its **…**
menu and choose **Delete**.

</details>

<details>
<summary><strong>Codex</strong></summary>

### Install

```bash
codex plugin marketplace add dvon88/ritalin --ref main
codex plugin add ritalin@ritalin
```

Invoke the skill explicitly by typing `$ritalin`. Codex will not activate
it automatically.

### Verify

```bash
codex plugin list
```

### Update

```bash
codex plugin marketplace upgrade ritalin
codex plugin remove ritalin
codex plugin add ritalin@ritalin
```

### Uninstall

```bash
codex plugin remove ritalin
codex plugin marketplace remove ritalin
```

### Always-on (optional)

Add to `~/.codex/AGENTS.md`:

```markdown
## Output style

The reader has ADHD. Shape every response so it can be acted on:

1. Lead with the answer or next action: command, path, or snippet first.
2. Number multi-step work; one bounded action per step.
3. End with one next action doable in under two minutes.
4. Stay on the current task. Offer an unrelated issue at the end by priority only; describe it when asked. Interrupt only for an anomaly the task depends on, as a suspected defect.
5. Restate progress each turn ("step 3 of 5 done").
6. Give time estimates in concrete units, never "a bit".
7. After a change, show what now works.
8. Errors: state location and fix. Name the cause only if the evidence shows it; otherwise say it is unknown and give the next diagnostic step. No drama.
9. Cap lists to 5 items per group, most relevant first. This shapes presentation only: never drop relevant items when completeness matters. Review findings and defect lists are never capped.
10. No preamble, no recaps, no closers.

Exceptions: explain fully when asked to explain. Confirm before destructive actions. After three failed fixes, stop and name the doubtful assumption. If the request is ambiguous, ask one short question. If a rule would delete the answer itself (e.g. the reader asks for options), the task wins. If the harness's system prompt or project instructions (such as CLAUDE.md) require something these rules ban, including a set opening, closing, or voice, they win. Write a required opening and closing in full, never shortened or toned down; these rules shape only what sits between them.

If the reader says "stop ritalin", "stop adhd mode", or "normal mode", return to your default style for the rest of the session.
```

</details>


<details>
<summary><strong>Grok (<code>grok</code>)</strong></summary>

Grok loads the repository's existing plugin and skill files; no separate Grok manifest is required. Install directly from GitHub, enable the plugin, then invoke the skill. Two Grok-only steps: `--trust` (hooks and skills stay inactive without it) and `grok plugin enable` (plugins stay off until enabled).

### Install

```bash
grok plugin install dvon88/ritalin --trust
grok plugin enable ritalin
```

Start a new Grok session and type `/ritalin`. Grok honors `disable-model-invocation: true`, so nothing applies until you invoke the skill or turn on always-on.

### Verify

```bash
grok plugin list
grok plugin details ritalin
```

Confirm `ritalin` is listed, enabled, and shows a skill plus hooks.

### Update

```bash
grok plugin update ritalin
```

### Uninstall

```bash
grok plugin uninstall ritalin --confirm
```

Or keep it installed and turn it off: `grok plugin disable ritalin`.

### Always-on (optional)

Add the block to `~/.grok/AGENTS.md`, or drop it in `~/.grok/rules/ritalin.md` (Grok loads both at session start):

```markdown
## Output style

The reader has ADHD. Shape every response so it can be acted on:

1. Lead with the answer or next action: command, path, or snippet first.
2. Number multi-step work; one bounded action per step.
3. End with one next action doable in under two minutes.
4. Stay on the current task. Offer an unrelated issue at the end by priority only; describe it when asked. Interrupt only for an anomaly the task depends on, as a suspected defect.
5. Restate progress each turn ("step 3 of 5 done").
6. Give time estimates in concrete units, never "a bit".
7. After a change, show what now works.
8. Errors: state location and fix. Name the cause only if the evidence shows it; otherwise say it is unknown and give the next diagnostic step. No drama.
9. Cap lists to 5 items per group, most relevant first. This shapes presentation only: never drop relevant items when completeness matters. Review findings and defect lists are never capped.
10. No preamble, no recaps, no closers.

Exceptions: explain fully when asked to explain. Confirm before destructive actions. After three failed fixes, stop and name the doubtful assumption. If the request is ambiguous, ask one short question. If a rule would delete the answer itself (e.g. the reader asks for options), the task wins. If the harness's system prompt or project instructions (such as CLAUDE.md) require something these rules ban, including a set opening, closing, or voice, they win. Write a required opening and closing in full, never shortened or toned down; these rules shape only what sits between them.

If the reader says "stop ritalin", "stop adhd mode", or "normal mode", return to your default style for the rest of the session.
```

</details>

<details>
<summary><strong>Gemini CLI</strong></summary>

Gemini CLI has no plugin marketplace, so there are two native routes: a **custom command** (opt-in, off until you invoke it) or an **extension** (always-on once installed). The command route matches this skill's default posture; pick it unless you want the rules on every session.

### Install (command, opt-in)

```bash
mkdir -p ~/.gemini/commands
curl -fsSL https://raw.githubusercontent.com/dvon88/ritalin/main/skills/ritalin/agents/gemini.toml \
  -o ~/.gemini/commands/ritalin.toml
```

Start a new session, type `/ritalin`. It stays on for that session.

### Install (extension, always-on)

```bash
gemini extensions install https://github.com/dvon88/ritalin
```

The extension loads `GEMINI.md`, which imports the full skill, so the rules apply from message one. `git` must be installed.

### Verify

```bash
gemini extensions list          # extension route
ls ~/.gemini/commands           # command route: ritalin.toml present
```

Or type `/` in a session and confirm `ritalin` is listed.

### Update

```bash
gemini extensions update ritalin    # extension route
# command route: re-run the curl above
```

### Uninstall

```bash
gemini extensions uninstall ritalin    # extension route
rm ~/.gemini/commands/ritalin.toml     # command route
```

</details>

<details>
<summary><strong>GitHub Copilot (VS Code and Copilot CLI)</strong></summary>

This repository is packaged as an [Agent Plugins](https://github.com/agentplugins/agent-plugins-spec) 1.0 plugin: the skill from `skills/`, a `/ritalin` chat command, and an optional always-on hook. VS Code and Copilot CLI both install it from the Git repository.

### Install

In VS Code, open a Copilot chat session and run:

```text
/plugin install https://github.com/dvon88/ritalin
```

Or from the terminal with Copilot CLI:

```bash
copilot plugin install dvon88/ritalin
```

The marketplace route also works, because this repository doubles as its own marketplace (`.claude-plugin/marketplace.json`), and unlike direct Git installs it allows enable/disable in VS Code:

```text
/plugin marketplace add https://github.com/dvon88/ritalin
/plugin install ritalin@ritalin
```

### Verify

- VS Code: type `/` in a Copilot chat and confirm `ritalin` is offered; `@agentPlugins` in the Extensions view lists the installed plugin.
- Copilot CLI: run `copilot plugin list`.

### Update

```bash
copilot plugin update ritalin
```

VS Code re-checks plugin sources automatically every 24 hours, or on **Extensions: Check for Extension Updates**. Both routes pick up the `version` field in `plugin.json`.

### Uninstall

```text
/plugin uninstall ritalin
```

Or `copilot plugin uninstall ritalin` from the terminal.

### Activation note

Copilot respects `disable-model-invocation`: nothing applies until you run `/ritalin`, same as Claude Code (tested in [#60](https://github.com/ayghri/i-have-adhd/pull/60)).

### Always-on (plugin, optional)

The plugin's sessionStart hook injects the full ruleset at every session start, no `/ritalin` needed. It stays off until you create the flag:

```bash
mkdir -p ~/.copilot
touch ~/.copilot/.ritalin-always
```

If `COPILOT_HOME` is set, create the flag there instead:

```bash
mkdir -p "$COPILOT_HOME"
touch "$COPILOT_HOME/.ritalin-always"
```

Turn it back off:

```bash
rm ~/.copilot/.ritalin-always
```

`"stop ritalin"` or `"stop adhd mode"` still turns it off for the current session.

### Skill-only install

Copilot also reads Agent Skills natively: the same `SKILL.md`, no conversion. It scans `.github/skills/`, `.claude/skills/`, and `.agents/skills/` in the project, and `~/.copilot/skills/` and `~/.agents/skills/` globally.

```bash
npx skills add dvon88/ritalin -a github-copilot        # this project
npx skills add dvon88/ritalin -a github-copilot -g     # all projects
```

Without the CLI, copy the skill folder into any directory Copilot scans:

```bash
git clone https://github.com/dvon88/ritalin
mkdir -p ~/.copilot/skills
cp -R ritalin/skills/ritalin ~/.copilot/skills/
```

Update or remove it with `npx skills update ritalin` and `npx skills remove ritalin`, or by deleting the `ritalin` folder from the skills directory it landed in.

### Always-on without the plugin

Add the block below to `.github/copilot-instructions.md` in the project (Copilot reads it into every chat):

```markdown
## Output style

The reader has ADHD. Shape every response so it can be acted on:

1. Lead with the answer or next action: command, path, or snippet first.
2. Number multi-step work; one bounded action per step.
3. End with one next action doable in under two minutes.
4. Stay on the current task. Offer an unrelated issue at the end by priority only; describe it when asked. Interrupt only for an anomaly the task depends on, as a suspected defect.
5. Restate progress each turn ("step 3 of 5 done").
6. Give time estimates in concrete units, never "a bit".
7. After a change, show what now works.
8. Errors: state location and fix. Name the cause only if the evidence shows it; otherwise say it is unknown and give the next diagnostic step. No drama.
9. Cap lists to 5 items per group, most relevant first. This shapes presentation only: never drop relevant items when completeness matters. Review findings and defect lists are never capped.
10. No preamble, no recaps, no closers.

Exceptions: explain fully when asked to explain. Confirm before destructive actions. After three failed fixes, stop and name the doubtful assumption. If the request is ambiguous, ask one short question. If a rule would delete the answer itself (e.g. the reader asks for options), the task wins. If the harness's system prompt or project instructions (such as CLAUDE.md) require something these rules ban, including a set opening, closing, or voice, they win. Write a required opening and closing in full, never shortened or toned down; these rules shape only what sits between them.

If the reader says "stop ritalin", "stop adhd mode", or "normal mode", return to your default style for the rest of the session.
```

</details>


<details>
<summary><strong>Hermes</strong></summary>

### Install

```bash
hermes skills install dvon88/ritalin/skills/ritalin
```

The skill installs into `~/.hermes/skills/`.

To activate it explicitly, ask Hermes to use the `ritalin` skill, for example:

> Use the ritalin skill for this session.

Hermes may also load the skill automatically when the conversation matches its description.

Prefer to browse first? Add this repo as a skill source (a "tap"), then search and install:

```bash
hermes skills tap add dvon88/ritalin
hermes skills search adhd
hermes skills install dvon88/ritalin/skills/ritalin
```

### Verify

```bash
hermes skills list
```

### Update

```bash
hermes skills update ritalin
```

### Uninstall

```bash
hermes skills uninstall ritalin
```

Or remove the tap too: `hermes skills tap remove dvon88/ritalin`.

### Always-on (optional)

Add to the `AGENTS.md` in your working directory (Hermes loads it per workdir), or to your persona `SOUL.md` for every session:

```markdown
## Output style

The reader has ADHD. Shape every response so it can be acted on:

1. Lead with the answer or next action: command, path, or snippet first.
2. Number multi-step work; one bounded action per step.
3. End with one next action doable in under two minutes.
4. Stay on the current task. Offer an unrelated issue at the end by priority only; describe it when asked. Interrupt only for an anomaly the task depends on, as a suspected defect.
5. Restate progress each turn ("step 3 of 5 done").
6. Give time estimates in concrete units, never "a bit".
7. After a change, show what now works.
8. Errors: state location and fix. Name the cause only if the evidence shows it; otherwise say it is unknown and give the next diagnostic step. No drama.
9. Cap lists to 5 items per group, most relevant first. This shapes presentation only: never drop relevant items when completeness matters. Review findings and defect lists are never capped.
10. No preamble, no recaps, no closers.

Exceptions: explain fully when asked to explain. Confirm before destructive actions. After three failed fixes, stop and name the doubtful assumption. If the request is ambiguous, ask one short question. If a rule would delete the answer itself (e.g. the reader asks for options), the task wins. If the harness's system prompt or project instructions (such as CLAUDE.md) require something these rules ban, including a set opening, closing, or voice, they win. Write a required opening and closing in full, never shortened or toned down; these rules shape only what sits between them.

If the reader says "stop ritalin", "stop adhd mode", or "normal mode", return to your default style for the rest of the session.
```

</details>

<details>
<summary><strong>Kimi Code CLI</strong></summary>

### Install

Start a Kimi Code session, then:

1. Run `/plugins`.
2. Press `Tab` to select the **Custom** tab.
3. Paste `https://github.com/dvon88/ritalin` and press `Enter`.
4. Choose **Trust and install**.
5. Run `/reload` or start a new session to activate.

The ADHD rules load automatically at session start. To invoke the skill explicitly, use `/skill:ritalin:ritalin`.

### Update

`/plugins` in Kimi Code session, cursor to **Ritalin**, press `Enter`.

### Uninstall

`/plugins` in Kimi Code session, cursor to **Ritalin**, press `D`.


</details>

<details>
<summary><strong>Kiro CLI</strong></summary>

Kiro CLI discovers skills from `~/.kiro/skills/*/SKILL.md` (global) and `.kiro/skills/*/SKILL.md` (workspace). Clone the repo once, outside your projects, then copy the skill folder to either location.

### Install

```bash
git clone https://github.com/dvon88/ritalin ~/ritalin
```

Global (every project):

```bash
mkdir -p ~/.kiro/skills
cp -R ~/ritalin/skills/ritalin ~/.kiro/skills/
```

Workspace (this project only), from the project root:

```bash
mkdir -p .kiro/skills
cp -R ~/ritalin/skills/ritalin .kiro/skills/
```

### Verify

Start a Kiro session and type `/ritalin`. The ruleset applies for the rest of that session. Say "stop ritalin", "stop adhd mode", or "normal mode" to turn it off.

### Update

Pull, then re-run the copy command that matches your install:

```bash
git -C ~/ritalin pull --ff-only
cp -R ~/ritalin/skills/ritalin ~/.kiro/skills/   # global
cp -R ~/ritalin/skills/ritalin .kiro/skills/     # workspace, from the project root
```

### Uninstall

```bash
rm -rf ~/.kiro/skills/ritalin   # global
rm -rf .kiro/skills/ritalin     # workspace
```

</details>

<details>
<summary><strong>OpenCode</strong></summary>

The plugin supports OpenCode V1 **1.18.29+** and V2. It registers the skill and `/ritalin` command, and adds optional always-on mode. Older V1 versions need an upgrade or the plugin from the previous skill release.

### Install

For OpenCode V2, install the package. OpenCode then tracks it for you: `Ctrl+R` in the plugin dialog checks for updates, `Ctrl+U` applies one, and from the CLI `opencode plugin check` / `opencode plugin update` do the same.

```bash
opencode plugin add github:dvon88/ritalin
```

Alternatively, from a clone — this is also the method for OpenCode V1, which does not load packages:

```bash
git clone https://github.com/dvon88/ritalin ~/.config/opencode/vendor/ritalin
mkdir -p ~/.config/opencode/plugins
cat > ~/.config/opencode/plugins/ritalin.js <<'EOF'
export { default } from '../vendor/ritalin/.opencode/plugins/ritalin.mjs';
EOF
```

For an existing V1 installation, keep the `plugin` entry in `opencode.json`. If switching to the loader above, remove that entry.

Start a new session and type `/ritalin`. The rules apply until you say `stop ritalin`, `stop adhd mode`, or `normal mode`.

#### Skill and command only (without always-on)

Alternatively, from a checkout, copy the skill and command into OpenCode's global directories:

```bash
mkdir -p ~/.config/opencode/skills/ritalin ~/.config/opencode/commands
cp skills/ritalin/SKILL.md ~/.config/opencode/skills/ritalin/SKILL.md
cp .opencode/command/ritalin.md ~/.config/opencode/commands/ritalin.md
```

### Verify

Start OpenCode, type `/`, and confirm `ritalin` appears in the command list.

### Update

For the package install, OpenCode does it: `Ctrl+R` (dialog) or `opencode plugin check` shows whether a newer commit exists, and `Ctrl+U` or `opencode plugin update` applies it.

For the clone install:

```bash
git -C ~/.config/opencode/vendor/ritalin pull
```

For the copy-based install, pull your checkout and re-copy the two files.

### Uninstall

Remove `~/.config/opencode/plugins/ritalin.js`. For the copy-based install, remove `~/.config/opencode/skills/ritalin/` and `~/.config/opencode/commands/ritalin.md`. For an existing V1 config-based install, remove its `plugin` entry.

### Always-on (optional)

Requires the plugin. The flag adds the complete ruleset to the system prompt on every turn:

```bash
touch ~/.config/opencode/.ritalin-always
```

`stop ritalin`, `stop adhd mode`, or `normal mode` asks the agent to return to its normal style for the current session. Delete the flag to stop automatic injection:

```bash
rm ~/.config/opencode/.ritalin-always
```

If `XDG_CONFIG_HOME` is set, replace `~/.config` in these paths with that directory.

</details>

<details>
<summary><strong>Pi</strong></summary>

Pi discovers this repository as a native package: `extensions/` provides the session-persistent mode and `skills/` keeps the Agent Skills entry point available.

### Install

```bash
pi install https://github.com/dvon88/ritalin
```

Start a new Pi session. Toggle ADHD-friendly output for the current session:

```text
/ritalin
```

The footer shows `● ADHD ON` while the mode is active. Run the command again to turn it off, or be explicit:

```text
/ritalin on
/ritalin off
stop ritalin
```

Like the Claude Code hook, the extension adds the ruleset to the conversation once instead of rewriting the system prompt on every request, and adds it again after compaction drops it.

The existing Agent Skills command remains available as an alias:

```text
/skill:ritalin
```

Start a new Pi session with the mode enabled by default:

```bash
pi --adhd
```

### Verify

```bash
pi list
```

Confirm the GitHub package is listed, then type `/ritalin` and check that `● ADHD ON` appears in the footer.

### Update

```bash
pi update https://github.com/dvon88/ritalin
```

Or update every unpinned Pi package with `pi update --extensions`.

### Uninstall

```bash
pi remove https://github.com/dvon88/ritalin
```

### Always-on (optional)

Create a flag in Pi's agent configuration directory:

```bash
touch ~/.pi/agent/.ritalin-always
```

The extension checks the flag at every new, resumed, forked, or reloaded session. A saved choice for the current session wins over this default, so `stop adhd mode` keeps that session disabled.

Back to on-demand:

```bash
rm ~/.pi/agent/.ritalin-always
```

### Config file (optional)

Create `~/.pi/agent/ritalin.json` in Pi's agent configuration directory:

```json
{
  "alwaysOn": true,
  "hideStatus": true
}
```

- `alwaysOn`: start every session with the rules active — same as the `.ritalin-always` flag file, which still works
- `hideStatus`: keep the `● ADHD ON` status-bar entry hidden; the rules and the `/ritalin` command still work

Read once at extension startup, so restart Pi after changing it. A saved choice for the current session wins over `alwaysOn`, so `stop adhd mode` keeps that session disabled.

If `PI_CODING_AGENT_DIR` is set, put `.ritalin-always` in that directory instead. Run `/reload` or start a new session after changing the flag.

</details>


<details>
<summary><strong>Oh My Pi (OMP)</strong></summary>

### Install

```bash
omp plugin marketplace add dvon88/ritalin
omp plugin install --scope user ritalin@ritalin
```

Start a new OMP session and run `/ritalin` to toggle the mode.

### Update

```bash
omp plugin marketplace update ritalin
omp plugin upgrade --scope user ritalin@ritalin
```

### Uninstall

```bash
omp plugin uninstall --scope user ritalin@ritalin
omp plugin marketplace remove ritalin
```

</details>


<details>
<summary><strong>Qwen Code</strong></summary>

### Install

```bash
qwen extensions install dvon88/ritalin
```

Qwen Code supports the GitHub shorthand and installs the repository as a
native extension. The extension discovers the skill under `skills/`.

Type `/ritalin` to invoke the skill explicitly. Installing the extension
does not change output until the skill is invoked.

### Verify

```bash
qwen extensions list
```

Then start a new Qwen Code session and run:

```text
/skills
```

Confirm that `ritalin` appears in the list.

### Update

```bash
qwen extensions update ritalin
```

### Uninstall

```bash
qwen extensions uninstall ritalin
```

</details>

<details>
<summary><strong>Zed</strong></summary>

Zed's Agent reads Agent Skills natively using the same SKILL.md format without conversion. Note that Zed's older "Rules" have been replaced by Skills alongside AGENTS.md instructions.

### Install

In the Agent Panel, open the Skills manager and choose **Create skill from URL** (also in the command palette as `agent: create skill from url`), then paste:

```
https://github.com/dvon88/ritalin/blob/main/skills/ritalin/SKILL.md
```

Save it in **User** scope for every project, or **Project** scope for one. Then type `/ritalin` in the Agent Panel.

Prefer the filesystem? Clone the repo and drop the skill folder into your user skills directory:

```bash
git clone https://github.com/dvon88/ritalin
mkdir -p ~/.agents/skills
cp -R ritalin/skills/ritalin ~/.agents/skills/
```

### Verify

Open the Skills manager in the Agent Panel and confirm `ritalin` is listed. Or type `/` and confirm it appears.

### Update

Re-import from the same URL (overwrites), or re-copy the folder after `git pull`.

### Uninstall

Remove `ritalin` from the Skills manager, or delete `~/.agents/skills/ritalin`.

### Always-on (optional)

Add to your personal `~/.config/zed/AGENTS.md`:

```markdown
## Output style

The reader has ADHD. Shape every response so it can be acted on:

1. Lead with the answer or next action: command, path, or snippet first.
2. Number multi-step work; one bounded action per step.
3. End with one next action doable in under two minutes.
4. Stay on the current task. Offer an unrelated issue at the end by priority only; describe it when asked. Interrupt only for an anomaly the task depends on, as a suspected defect.
5. Restate progress each turn ("step 3 of 5 done").
6. Give time estimates in concrete units, never "a bit".
7. After a change, show what now works.
8. Errors: state location and fix. Name the cause only if the evidence shows it; otherwise say it is unknown and give the next diagnostic step. No drama.
9. Cap lists to 5 items per group, most relevant first. This shapes presentation only: never drop relevant items when completeness matters. Review findings and defect lists are never capped.
10. No preamble, no recaps, no closers.

Exceptions: explain fully when asked to explain. Confirm before destructive actions. After three failed fixes, stop and name the doubtful assumption. If the request is ambiguous, ask one short question. If a rule would delete the answer itself (e.g. the reader asks for options), the task wins. If the harness's system prompt or project instructions (such as CLAUDE.md) require something these rules ban, including a set opening, closing, or voice, they win. Write a required opening and closing in full, never shortened or toned down; these rules shape only what sits between them.

If the reader says "stop ritalin", "stop adhd mode", or "normal mode", return to your default style for the rest of the session.
```

</details>

<details>
<summary><strong>Cursor, Amp, and any other agent-skills harness</strong></summary>

Works with any harness that reads agent skills. Swap `-a <agent>` for yours.

### Install

```bash
npx skills add dvon88/ritalin                  # this workspace
npx skills add dvon88/ritalin -g               # all projects
npx skills add dvon88/ritalin -a cursor -y     # one agent only
npx skills add dvon88/ritalin -a opencode -y
```

New agent chat, type `/ritalin`.

Without the CLI, copy the skill folder into whatever path your agent scans:

```bash
git clone https://github.com/dvon88/ritalin
mkdir -p ~/.cursor/skills     # Cursor. Use .agents/skills for OpenCode, or your agent's own path
cp -R ritalin/skills/ritalin ~/.cursor/skills/
```

### Verify

```bash
npx skills list
npx skills ls -g    # if installed globally
```

### Update

```bash
npx skills update ritalin
npx skills update -g    # if installed globally
```

### Uninstall

```bash
npx skills remove ritalin
npx skills remove ritalin -g    # if installed globally
```

### Always-on (optional)

Paste this into your agent's persistent rules file. Cursor: **Settings → Rules → User Rules**, or a project rule under `.cursor/rules/` with `alwaysApply: true`. OpenCode: `~/.config/opencode/AGENTS.md`.

```markdown
## Output style

The reader has ADHD. Shape every response so it can be acted on:

1. Lead with the answer or next action: command, path, or snippet first.
2. Number multi-step work; one bounded action per step.
3. End with one next action doable in under two minutes.
4. Stay on the current task. Offer an unrelated issue at the end by priority only; describe it when asked. Interrupt only for an anomaly the task depends on, as a suspected defect.
5. Restate progress each turn ("step 3 of 5 done").
6. Give time estimates in concrete units, never "a bit".
7. After a change, show what now works.
8. Errors: state location and fix. Name the cause only if the evidence shows it; otherwise say it is unknown and give the next diagnostic step. No drama.
9. Cap lists to 5 items per group, most relevant first. This shapes presentation only: never drop relevant items when completeness matters. Review findings and defect lists are never capped.
10. No preamble, no recaps, no closers.

Exceptions: explain fully when asked to explain. Confirm before destructive actions. After three failed fixes, stop and name the doubtful assumption. If the request is ambiguous, ask one short question. If a rule would delete the answer itself (e.g. the reader asks for options), the task wins. If the harness's system prompt or project instructions (such as CLAUDE.md) require something these rules ban, including a set opening, closing, or voice, they win. Write a required opening and closing in full, never shortened or toned down; these rules shape only what sits between them.

If the reader says "stop ritalin", "stop adhd mode", or "normal mode", return to your default style for the rest of the session.
```
</details>


## How activation works

1. **Installed, not invoked.** In Claude Code, Qwen Code, Codex, and Grok, nothing happens until you invoke the skill explicitly. Claude Code, Qwen Code, and Grok honor `disable-model-invocation: true` in `SKILL.md`; Codex honors `policy.allow_implicit_invocation: false` in `agents/openai.yaml`. Other harnesses may load every skill's description at startup and activate the skill themselves.
2. **You invoke it explicitly.** Type `/ritalin` in Claude Code, Qwen Code, or Grok, or `$ritalin` in Codex. Rules stay on for that session. "stop ritalin", "stop adhd mode", or "normal mode" turns them off.
3. **You touch `~/.claude/.ritalin-always`** (Claude Code). A `SessionStart` hook loads the full ruleset from message one, every session.
4. **You add the always-on snippet above** (Grok, Codex, and other harnesses). Grok reads `~/.grok/AGENTS.md` and `~/.grok/rules/*.md`. Keeps the core rules in your agent's persistent context.

In Claude Code, Qwen Code, Codex, and Grok, no middle ground: if you did not turn it on, it is off.

## Troubleshooting

**`/ritalin` not in autocomplete.** Restart the agent. The plugin index is read at startup. On Grok, also run `grok plugin enable ritalin` and confirm the install used `--trust`.

**Always-on flag has no effect.** Update the plugin (`claude plugin marketplace update ritalin`, then `claude plugin update ritalin@ritalin`) and restart. Hooks are read at startup, and the flag needs the plugin version that ships `hooks/hooks.json`. Grok does not read `~/.claude/.ritalin-always`; put the always-on block in `~/.grok/AGENTS.md` or `~/.grok/rules/ritalin.md`.

**`claude plugin marketplace add` fails.** Use the `owner/repo` form. A local path must point at the repo root, not `.claude-plugin/`.

**`grok plugin install` does nothing visible.** Add `--trust`, then run `grok plugin enable ritalin`, then start a new session. Grok plugins stay off and untrusted until those two steps.

**Installed but replies still preamble.** Open a new session. If it still drifts, tighten the wording in `skills/ritalin/SKILL.md`.

**Want different rules.** Fork, edit `skills/ritalin/SKILL.md`, then swap your copy in:

```bash
claude plugin uninstall ritalin            # drop the upstream copy first:
claude plugin marketplace remove ritalin   # fork and upstream share both names
claude plugin marketplace add <your-username>/ritalin
claude plugin install ritalin@ritalin
```

Restart, then re-invoke `/ritalin`.

**Skill missing after `npx skills add`.** Start a new agent chat. Skills are indexed at session start. Confirm the folder landed where your agent scans (`~/.cursor/skills/` for Cursor, `.agents/skills/` for OpenCode) and that the frontmatter `name` matches the folder name.
