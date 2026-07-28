# Install i-have-ocd

<details>
<summary><strong>Claude Code</strong></summary>

### Install

```bash
claude plugin marketplace add evangelosmeklis/i-have-ocd
claude plugin install i-have-ocd@i-have-ocd
```

Type `/i-have-ocd`.

### Verify

```bash
claude plugin list
```

### Update

```bash
claude plugin marketplace update i-have-ocd
```

### Uninstall

```bash
claude plugin uninstall i-have-ocd
claude plugin marketplace remove i-have-ocd
```

Or keep it installed and turn it off: `claude plugin disable i-have-ocd`.

### Always-on (optional)

A `SessionStart` hook loads the full ruleset at the start of every session, no `/i-have-ocd` needed:

```bash
touch ~/.claude/.i-have-ocd-always
```

Back to on-demand:

```bash
rm ~/.claude/.i-have-ocd-always
```

The hook only fires when the flag file exists, so installing the plugin changes nothing by itself. Honors `$CLAUDE_CONFIG_DIR` if you've moved your config dir. "stop ocd mode" still turns it off for the current session.

</details>

<details>
<summary><strong>Codex</strong></summary>

### Install

```bash
codex plugin marketplace add evangelosmeklis/i-have-ocd --ref main
codex plugin add i-have-ocd@i-have-ocd
```

Type `$i-have-ocd`.

### Verify

```bash
codex plugin list
```

### Update

```bash
codex plugin marketplace upgrade i-have-ocd
codex plugin remove i-have-ocd
codex plugin add i-have-ocd@i-have-ocd
```

### Uninstall

```bash
codex plugin remove i-have-ocd
codex plugin marketplace remove i-have-ocd
```

### Always-on (optional)

Add the [output style block](#output-style) to `~/.codex/AGENTS.md`.

</details>

<details>
<summary><strong>Gemini CLI</strong></summary>

Gemini CLI has no plugin marketplace, so there are two native routes: a **custom command** (opt-in, off until you invoke it) or an **extension** (always-on once installed). The command route matches this skill's default posture; pick it unless you want the rules on every session.

### Install (command, opt-in)

```bash
mkdir -p ~/.gemini/commands
curl -fsSL https://raw.githubusercontent.com/evangelosmeklis/i-have-ocd/main/skills/i-have-ocd/agents/gemini.toml \
  -o ~/.gemini/commands/i-have-ocd.toml
```

Start a new session, type `/i-have-ocd`. It stays on for that session.

### Install (extension, always-on)

```bash
gemini extensions install https://github.com/evangelosmeklis/i-have-ocd
```

The extension loads `GEMINI.md`, which imports the full skill, so the rules apply from message one. `git` must be installed.

### Verify

```bash
gemini extensions list          # extension route
ls ~/.gemini/commands           # command route: i-have-ocd.toml present
```

### Update

```bash
gemini extensions update i-have-ocd    # extension route
# command route: re-run the curl above
```

### Uninstall

```bash
gemini extensions uninstall i-have-ocd    # extension route
rm ~/.gemini/commands/i-have-ocd.toml     # command route
```

</details>

<details>
<summary><strong>Cursor, Zed, OpenCode, Amp, and any other agent-skills harness</strong></summary>

Works with any harness that reads agent skills: the same `SKILL.md`, no conversion.

### Install

```bash
npx skills add evangelosmeklis/i-have-ocd                  # this workspace
npx skills add evangelosmeklis/i-have-ocd -g               # all projects
npx skills add evangelosmeklis/i-have-ocd -a cursor -y     # one agent only
npx skills add evangelosmeklis/i-have-ocd -a opencode -y
```

New agent chat, type `/i-have-ocd`.

Without the CLI, copy the skill folder into whatever path your agent scans:

```bash
git clone https://github.com/evangelosmeklis/i-have-ocd
mkdir -p ~/.cursor/skills     # Cursor. Use .agents/skills for OpenCode, or your agent's own path
cp -R i-have-ocd/skills/i-have-ocd ~/.cursor/skills/
```

### Verify

```bash
npx skills list
npx skills ls -g    # if installed globally
```

### Update

```bash
npx skills update i-have-ocd
npx skills update -g    # if installed globally
```

### Uninstall

```bash
npx skills remove i-have-ocd
npx skills remove i-have-ocd -g    # if installed globally
```

### Always-on (optional)

Paste the [output style block](#output-style) into your agent's persistent rules file. Cursor: **Settings → Rules → User Rules**, or a project rule under `.cursor/rules/` with `alwaysApply: true`. OpenCode: `~/.config/opencode/AGENTS.md`. Zed: `AGENTS.md`.

</details>

## Output style

The condensed ruleset, for any harness that takes a persistent instructions file:

```markdown
## Output style

Never say "that should work now." Shape every response so nothing is left uncertain:

1. Evidence, not reassurance: paste the test output, diff, or grep result.
2. Two certainty states only: "Verified: <how>" or "Unverified: <why not>". No "probably", "I think", "should". Evidence that predates a change is stale: re-run it and say why.
3. Bound the blast radius: which files changed, with line ranges, and that nothing else did.
4. Never leave a loop open: check it now and report, or say it is out of scope and why.
5. Unchecked is not unknowable: if you could run it, run it.
6. No "just in case" work. Name the risk in one line instead of coding against it.
7. One answer, not a menu of maybes. Pick it, say why, rule out the alternatives.
8. Failures get a state: what broke, what is still true, what the fix is.
9. No reassurance language. "Don't worry", "you're fine", "it's all good" are banned.
10. Clean code: one responsibility per function, class, and file. No bloat, legible folders, and after a rewrite delete what it replaced instead of leaving both versions.
11. Destructive commands need confirmation twice: `rm -rf`, bulk deletes, database drops, `git push`, `git reset --hard`, `git rebase`, `git clean`, branch deletion, deploys. State the target and why, ask, restate, ask again. `git add`, `git commit`, and reads are fine.
12. Unit tests: find the suite and report how to run it; if there is none, ask before building one. Test real behavior, not that a function exists. Run the suite and paste the result before every commit. Never edit or skip a test to make it pass — fix the code; change a test only when the requirement itself changed, and say so.
13. Define before you build. Asked to build something from scratch whose shape the request and the repo do not already fix, ask first: what it is, where it lives (repo, directory, language, framework, deployment), who uses it, what is in and out of scope, what constrains it. All questions in one message, about five max, none you could have answered by reading the repo — state those as assumptions instead. Write no code a pending answer could invalidate.

14. A big change tests the design. Before a change that is large relative to the code it lands in, check whether the current structure has a place for it. If it fits, say where and build. If it fits badly, name the specific strain, give the alternative design, the cost of each path, and your recommendation, then ask which the reader wants — never restructure uninvited, never take the cramped path silently. No defect named, no redesign proposed. While implementing, report what does not make sense in one line: fix it if it is inside code you already touched, otherwise name it with a size estimate and leave the call to the reader.

Exceptions: give ranked options when options are explicitly requested; ask when intent is ambiguous, per rule 13; the harness's system prompt outranks these rules, except rule 11, which never yields.
```
