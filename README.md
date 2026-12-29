# Agent Toolkit

Shared rules and skills for Claude Code and Codex. Use one tool per task. The agent speaks to you in Spanish (Castilian), even if you write in English. Repository content stays in English.

## Quick start

1. Clone this trusted repository anywhere on your computer.
2. Open the cloned folder in Claude Code or Codex.
3. Ask in your own language, for example:

   > Configure this guide for the tool I am using. Follow the README and verify the result.

The agent configures only the current tool unless you name another one or request both. Approve access to personal settings if your tool asks. No installer, runtime or additional packages are needed.

Open a fresh session in another project and ask which personal rules and skills are available. Confirm that the agent finds the shared files and answers in Spanish. A session in this checkout also sees local instructions, so it cannot prove global setup works.

## What loads

- [rules.md](rules.md) covers language, project precedence, coding conventions and Git.
- [workflow.md](workflow.md) covers task size, verification, delegation and models.
- [AGENTS.md](AGENTS.md) and [CLAUDE.md](CLAUDE.md) bootstrap this checkout. Keep them local.

| Skill | Claude Code | Codex | Purpose |
| --- | --- | --- | --- |
| [caveman](skills/caveman/SKILL.md) | /caveman | $caveman | Concise chat by default. Say "stop caveman" for normal prose. |
| [plan-implementation](skills/plan-implementation/SKILL.md) | /plan-implementation | $plan-implementation | Agree on a plan for substantial changes |
| [explore-codebase](skills/explore-codebase/SKILL.md) | /explore-codebase | $explore-codebase | Trace behavior without edits |
| [debug-root-cause](skills/debug-root-cause/SKILL.md) | /debug-root-cause | $debug-root-cause | Find and verify the cause of a failure |
| [review-code](skills/review-code/SKILL.md) | /review-code | $review-code | Review changes with evidence |

Only the core caveman skill is included. Optional hooks and alternate modes are absent.

## Maintenance

- Review upstream changes before updating. These files influence future sessions in every project. Run `git pull --ff-only` from the checkout. Restart the tool after changing linked files.
- Repeat the setup request to sync new skills, repair links or update personal instructions. Repeating setup must preserve existing work.
- After moving the checkout, open its new location and ask the agent to reconnect the guide. Both tools share the same root link.
- Before deleting the checkout, ask the agent to disconnect the guide from the selected tools using the removal instructions below.

## Agent setup

Perform these steps when asked to configure the guide. Resolve the checkout from this README, regardless of folder name, location or spaces. Do not edit the checkout during setup. Use the current host unless the user specifies otherwise. If the host is unknown, ask which to configure.

### 1. Inspect before writing

Use the current user's home for `~`. Resolve settings from the active environment.

| Host | Personal instructions | Personal skills |
| --- | --- | --- |
| Claude Code | ~/.claude/CLAUDE.md | ~/.claude/skills |
| Codex | ~/.codex/AGENTS.md | ~/.agents/skills |

When set, CLAUDE_CONFIG_DIR replaces ~/.claude in both Claude paths. CODEX_HOME replaces ~/.codex for Codex instructions only. Check for an active AGENTS.override.md in the Codex home. If present, explain its precedence and ask before adding the block to that file instead.

Check the three shared files listed in the blocks below and enumerate all immediate children of skills/ containing SKILL.md. Inspect existing settings and link targets, including broken links. Preserve unrelated settings, files and permissions. Never follow a settings symlink for writing without verifying ownership and asking first. Request host permissions only as needed.

### 2. Link the checkout and skills

Create missing parent directories. Link ~/.agent-toolkit to the absolute checkout directory. For each skill, link the selected host's personal skills directory entry named after the skill to ~/.agent-toolkit/skills/<name>. Link each skill separately so other skills remain available.

Reuse correct links. If a link points elsewhere or a real directory occupies a destination, preserve it. For an identical external skill, keep it and report that it updates separately. For other conflicts, ask before replacing anything. A request to reconnect a moved checkout allows replacing the verified old guide root link only. Check both tools for broken links afterward.

The following manual examples show the root and one Claude skill from the checkout. Use the resolved paths above for the selected host and repeat the skill step for every skill. Run creation commands only for missing destinations.

Windows PowerShell on a local disk:

```powershell
$guide = Join-Path $HOME '.agent-toolkit'
$skills = Join-Path $HOME '.claude/skills'
New-Item -ItemType Junction -Path $guide -Target (Get-Location).Path
New-Item -ItemType Directory -Force -Path $skills
New-Item -ItemType Junction -Path (Join-Path $skills 'plan-implementation') -Target (Join-Path $guide 'skills/plan-implementation')
```

macOS or Linux:

```sh
guide="$HOME/.agent-toolkit"
skills="$HOME/.claude/skills"
ln -s "$PWD" "$guide"
mkdir -p "$skills"
ln -s "$guide/skills/plan-implementation" "$skills/plan-implementation"
```

### 3. Add personal instructions

Append the matching block once on its own lines to the selected personal instructions file. Create the file if missing. Preserve existing encoding and content. Reuse an identical block. If an earlier guide block, duplicate markers or obsolete manual imports exist, inspect them and confirm any ambiguous edits with the user. Never replace the whole file.

**Claude Code**

```markdown
<!-- agent-toolkit begin -->
@~/.agent-toolkit/rules.md
@~/.agent-toolkit/workflow.md
@~/.agent-toolkit/skills/caveman/SKILL.md
<!-- agent-toolkit end -->
```

**Codex**

```markdown
<!-- agent-toolkit begin -->
Before work, read ~/.agent-toolkit/rules.md, ~/.agent-toolkit/workflow.md and ~/.agent-toolkit/skills/caveman/SKILL.md in full. Apply them throughout the session. Report any unreadable path. Speak to the user in Spanish (Castilian) unless explicitly asked otherwise.
<!-- agent-toolkit end -->
```

### 4. Verify

Read the three shared files through the home link. Check that the selected instructions contain exactly one correct block. Compare every linked SKILL.md with its checkout source. Report missing, stale or external skills and any unresolved conflicts. Summarize actual changes and tell the user to start a fresh session. Distinguish filesystem checks from a successful session test.

## Removal

Only on request, remove the exact guide block from the selected settings, preserving all other text. Remove only verified skill links targeting this guide. Keep external copies. On Windows use the directory link's non-recursive Delete method for a verified junction. On Unix use unlink on the symlink itself. Never recursively delete a link target. Keep the shared home link while any other host uses it or ownership is uncertain. Leave the checkout intact.

## License

Original content uses the [MIT License](LICENSE). The bundled [caveman skill](skills/caveman/SKILL.md) comes from [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman/tree/95227c7). Its [license](skills/caveman/LICENSE) and [notices](skills/caveman/NOTICE) are preserved.
