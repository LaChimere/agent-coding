# Installation and host boundaries

Use the complete engineering package. The commands below reference a local candidate until the
new revision is actually published. They do not update production settings automatically.
[Acceptance](implementation.md) records tested versions and observed support separately from these
integration instructions.

## Antigravity

`plugins/engineering/.antigravity-plugin/plugin.json` exposes the complete engineering package
natively to Antigravity without copying `skills/` or `references/`. Install the published revision
directly from GitHub with the Antigravity CLI (`agy`):

```sh
agy plugin install https://github.com/LaChimere/agent-coding
```

`agy plugin install` detects the repository's `plugins/` directory, copies `plugins/engineering`
(every skill and `references/`) into `~/.gemini/config/plugins/engineering`, and syncs it to
both the Antigravity CLI (`agy plugin list --json`) and the Antigravity App (`GetAllPlugins`).
To test an unpublished local checkout instead, run `agy plugin validate ./plugins/engineering`
and install locally or register the local `plugins/` directory in `~/.gemini/config/plugins.json`
using `config/antigravity/plugins.json` as a template:

```json
{
  "entries": [
    {
      "path": "/absolute/path/to/agent-coding/plugins",
      "include_only": ["engineering"]
    }
  ]
}
```

The optional `config/antigravity` files supply personal standing guidance aligned with
`config/codex/AGENTS.md` and `config/claude/CLAUDE.md` (`AGENTS.md`), plus the `PreToolUse`
Git guard (`hooks.json` and `hooks/git-guard.py`). Copy `AGENTS.md` to `~/.gemini/AGENTS.md`
(works across Antigravity App, CLI, and IDE extensions; `~/.gemini/config/AGENTS.md` is also
supported by App and CLI, so keep only one copy to avoid duplicate loading). Copy `hooks/` into
`~/.gemini/config/`, and merge `hooks.json` into `~/.gemini/config/hooks.json` rather than
replacing existing entries. Copy `hooks/` before merging `hooks.json`: `hooks.json` runs
`./hooks/git-guard.py` relative to its own directory, and a missing script exits nonzero on every
`run_command` call.

The hook needs `python3` 3.9 or later and shares the exact same script as Claude Code
(`config/claude/hooks/git-guard.py`), handling Antigravity's `run_command` payload. For broad
staging, discarding, forced branch deletion and force/deleting pushes it returns
`{"decision": "force_ask", "reason": "..."}` — `"force_ask"` rather than `"ask"` is required
because Antigravity's default sandbox auto-approves sandboxed `run_command` calls under `"ask"`,
bypassing the guard. In non-interactive `agy -p` runs nobody can confirm, so guarded commands are
denied. For non-guarded `run_command` calls it returns `{"decision": "allow"}`, matching
Antigravity's required `PreToolUse` `decision` contract and delegating to the next hook or default
permission policy (distinct from `"auto_approve"`). Like Claude Code, it guards against mistakes
rather than deliberate evasion: commands inside quoted strings (`bash -c '...'`), `eval` or scripts
are not inspected.

No static `agents/reviewer.md` file is maintained for Antigravity: use the built-in `research`
subagent (read-only sandbox with no shell network access; retains command execution inside that
sandbox) or `define_subagent` with `EnableWriteTools: false` (omits file-write and
command-execution tools) for independent read-only review.

## Codex

Register a candidate repository containing the marketplace, then install the package through
Codex's plugin manager:

```sh
codex plugin marketplace add /absolute/path/to/agent-coding
codex plugin add engineering@agent-coding
```

In a fresh session, inspect the installed source/version and discovered skills before invoking
`$engineering:understand-codebase` or another qualified skill. Natural-language tasks can select
skills too. The optional `config/codex` files supply personal standing guidance, worker profiles and a configuration fragment;
merge them deliberately into user settings rather than replacing providers or credentials.
The fragment preserves the owner's selected settings; these are not required defaults for other users. Do not enable capabilities merely to make
a skill appear functional. CLI evidence does not qualify every App, IDE or cloud surface.

## Claude Code

```sh
claude plugin marketplace add LaChimere/agent-coding
claude plugin install engineering@agent-coding --scope user
```

The GitHub source installs the published revision. After pushing a refinement, run
`claude plugin marketplace update agent-coding` and `claude plugin update engineering@agent-coding`.
To verify an unpublished candidate, register the local path in an isolated configuration
directory, not personal settings. Check the installed plugin and a fresh session inventory.
Commands include `/engineering:implement-task` and `/engineering:code-review`.

The optional `config/claude` files supply personal standing guidance aligned with the Codex
`AGENTS.md`, one subagent, `reviewer` (read-only review, inherited model), and one `PreToolUse`
hook. Copy `CLAUDE.md`, `agents/` and `hooks/` into `~/.claude/`, and merge the `hooks` key of
`settings.json` into `~/.claude/settings.json` rather than replacing that file. Copy `hooks/`
first: if the script is missing, `python3` exits with status 2 and every Bash call is blocked.
The hook needs `python3` 3.9 or later. `git-guard.py` returns `ask` for broad staging, discarding,
forced branch deletion and force/deleting pushes, so the owner confirms each one; in `claude -p`
nobody can confirm, so those commands are denied. It guards against mistakes, not evasion:
commands inside quoted strings (`bash -c '...'`), `eval` or scripts are not inspected. Built-in
Explore, Plan and general-purpose subagents cover the Codex worker roles; select a cheaper model
per call where useful. The reviewer lacks Edit/Write, but retains Bash, so its read-only boundary
is partly instructed. The bundled
Claude review command and managed PR review service are different capabilities with different
instruction/loading and execution behavior.

For an Agent SDK handoff, supply the actual working directory and absolute artifact locations in
the task as well as `cwd`. The SDK's minimal default prompt may not communicate the filesystem
context the model needs. Select the Claude Code system preset when that environment is intended,
and validate actual reads rather than treating a completed turn as successful invocation.

## Pi

The engineering root is also a Pi package with an explicit `pi.skills` declaration:

```sh
pi install /absolute/path/to/agent-coding/plugins/engineering
```

Local Pi packages are loaded from the resolved path, not copied. For an acceptance test, register
an isolated candidate copy in a separate `PI_CODING_AGENT_DIR` and verify `pi list` plus the actual
skill inventory. Use `/skill:understand-codebase` or natural-language tasks. Optional `config/pi/AGENTS.md` mirrors
the standing Codex/Claude/Antigravity guidance and method routing alongside Pi's loading,
shadowing, permission and continuation boundaries. Review project package declarations before trust.
Pi process permissions need host/container enforcement; project trust is not a sandbox.
Subagents and planning extensions are optional actual capabilities, not assumed defaults.

`PI_CODING_AGENT_DIR` does not isolate automatic user `.agents/skills` discovery. Check source
paths, not only names; a same-name skill can shadow this package. For an isolated invocation:

```sh
pi --no-skills --skill /absolute/path/to/installed/engineering/skills
```

The complete package must remain present so shared references resolve. This is Pi's explicit
native skill loading mode; it does not alter the user's other packages. Qualification records
must say whether package auto-discovery or this explicit loading mode was exercised.

## Grok Bot

Provide the complete `plugins/engineering` tree to an authorized project folder on the Bot's
computer, preserving `skills/` and `references/` together. Configure the Bot with the reviewed
`config/grok-bot/INSTRUCTIONS.md` (which mirrors the standing Codex/Claude/Antigravity guidance and
method routing alongside Grok Bot's delegation, connector and routine boundaries), pointing it to
that package location. Native skill import,
when available, must be checked for preservation of relative dependencies and discovery of every
skill; no universal Grok plugin installation command is asserted here.

A file-backed workflow must actually read the appropriate SKILL.md and its shared reference and
execute the representative task. A successful file upload alone does not qualify use. Where a
native importer cannot preserve the complete package, keep a complete file-backed package and
state the discovery limitation rather than splitting off broken standalone skills.

The Bot may execute directly or use a real available coding-agent integration. Preserve scope,
authority, actual artifacts and evidence on both sides. Optional routine templates in
`config/grok-bot/routines.md` are inactive. Test once and use shadow mode where appropriate;
creation, activation, external posting and production actions require the relevant authorization.

The owner ran the cold-start bundle in their Bot and supplied the resulting project. Its
[artifact audit](grok-acceptance.md) records file-based loading, local reproduction, verifier
corrections and limits. Native import, routine execution and the revised methods remain unverified;
the maintainer's local corrections are not another Grok run.

## Paseo

Paseo launches agents through providers such as Codex, Claude Code and Antigravity. Select a
profile in the app's model picker or ask a session to use Paseo profiles. An orchestrator reads
`notes` through `list_profiles` before delegating. The [profile file](../../config/paseo/agent-profiles.json)
defines the launch settings and prompts. Engineering skills leave the choice of host to the caller.

### Choose a role

| Role | When to use it | What to supply |
|---|---|---|
| Ordinary Worker | A bounded change, fix, test, investigation or routine review | Scope, relevant files and acceptance criteria |
| Complex Worker | Diagnosis or implementation across components, including a takeover | Expected behavior, affected callers and evidence from earlier attempts |
| Reviewer | An independent assessment of a fixed change or design. Gemini can review GPT work across model families. | The target, criteria and assigned questions in a fresh context, without prior conclusions |
| Critical Reviewer | High-risk correctness or security questions and major architectural decisions | The fixed target, risks and contracts to check |
| Deep Critical Reviewer | A specific critical question left open by an earlier review | The question, prior reasoning, evidence, counterexamples and remaining uncertainty |
| Researcher | One external research question or one part of a larger investigation | The question and a dedicated notes file for primary sources and citations |

If an Ordinary Worker cannot explain a failure, distinguish missing context or tool errors from
a reasoning limit. For a complex takeover, stop the previous writer and pass its diff, failed
checks and ruled-out explanations to the Complex Worker. Give concurrent writers separate
worktrees. For parallel research, split questions across available providers as quota allows
and assign each researcher a separate notes file.

All profiles use auto modes. Codex workers request `workspace-write` and Codex reviewers
request `read-only`. Specify the workspace boundary for Claude workers. Restate read-only
requirements for Claude and Gemini reviewers and the no-delegation rule for every assignment.
These constraints rely on prompts where the host does not enforce them.

### Apply profiles to a host

A write replaces the daemon's entire profile list. The merge below uses the repository entry
for each matching `id`, including its model and prompt, and keeps host-only profiles. Display
names can change while IDs stay stable. Check local model choices before applying, especially when
the host uses different Claude versions. Keep host-only settings out of the tracked file.

Run this preview from the repository root with `jq`. It summarizes names, models and reasoning
effort. Inspect `$merged` for the full prompts, notes and permissions before applying.
To retire the former general Codex reviewer
on an older host, first confirm that `review-codex` is the old profile, then change
`retired='[]'` to `retired='["review-codex"]'` and rerun the preview.

```sh
retired='[]'
current="$(paseo daemon config get daemon.agentProfiles)" &&
merged="$(jq -ce --argjson current "$current" --argjson retired "$retired" '
  ($current.value // []) as $host
  | (map(.id) + $retired) as $managed
  | . + [$host[] | select(.id as $id | ($managed | index($id)) == null)]
' config/paseo/agent-profiles.json)" &&
jq -n --argjson current "$current" --argjson merged "$merged" '
  def summary: map({id, name, model, thinkingOptionId});
  {before: (($current.value // []) | summary), after: ($merged | summary)}'
```

After a successful preview, apply the result in the same shell. If the saved profile list has
changed, rerun the preview. Check the loaded profiles with `list_profiles`.

```sh
latest="$(paseo daemon config get daemon.agentProfiles)" &&
[ "$latest" = "$current" ] &&
paseo daemon config set daemon.agentProfiles "${merged:?Run the preview first}" &&
paseo reload
```

Paseo's Codex agent status repeats the requested model. Claude agents also report the model
their CLI declared at session start. The [acceptance record](implementation.md) covers the
profile checks. Engineering package discovery by agents launched through Paseo remains unverified.

## User-invoked skills

D-014 skills are hidden from model invocation and run when the user names them. The package
carries two forms of the same setting: frontmatter `disable-model-invocation: true` and, for Codex,
`agents/openai.yaml` with `policy.allow_implicit_invocation: false`.

| Host | Setting it reads | Explicit invocation |
|---|---|---|
| Claude Code | Frontmatter | `/engineering:<skill>` |
| Codex | `agents/openai.yaml` | `$engineering:<skill>`; `$<skill>` for repository skills |
| Pi | Frontmatter | `/skill:<skill>` |
| Antigravity | Frontmatter | `/engineering:<skill>` for plugin skills; `/<skill>` for workspace skills |
| Copilot CLI | Frontmatter | `/<skill>` in interactive sessions; `-p` does not expand it |
| Grok Bot | Unverified | Unverified |

The setting works only where the host's own skill loader reads it. A file-backed workflow, such as
the Grok Bot and Copilot instructions in `config/` that tell the agent to read a matching
`SKILL.md`, does not enforce it. The checks behind this table are in
[implementation.md](implementation.md).

On Pi, default discovery loads `~/.agents/skills` before a `--skill` package, and the first name
wins, so a personal skill with the same name as a package skill, such as `teach`, hides the
package's version. Use the isolated `pi --no-skills --skill <package>/skills` invocation to load the
package's versions. Claude Code keeps both names apart (`teach` and `engineering:teach`), and
Antigravity lists a personal and a package skill of the same name side by side.

## Qualification levels

| Level | Required observation |
|---|---|
| Package | Valid metadata and complete installed resources, with content identity |
| Discovery | Actual host inventory identifies the intended skills from that package |
| Invocation | Recorded actions load and use the intended method and shared references |
| Behavior | Outcomes and negative cases pass against actual artifacts and actions |
| Episode | Cold-start, integrated work, recovery or mixed handoff succeeds with evidence |

No level implies the next. Unsupported, missing and unrun observations stay explicit in the
acceptance record. No production installation, routine activation or deployment is necessary to
claim a repository draft exists, and a draft is not a qualification claim.

Distribution checks require the declared host directories and nonempty regular adapter files,
including Pi instructions and Grok Bot instructions/routine templates. They also validate native
package declarations and bundled references. These checks do not prove that a host loads or follows
the guidance. Personal host preferences remain allowed under D-009; they are not portable defaults.

## Primary references

- [Antigravity plugins](https://antigravity.google/docs/plugins)
- [Antigravity hooks](https://antigravity.google/docs/hooks)
- [Antigravity rules](https://antigravity.google/docs/rules)
- [Codex plugins](https://developers.openai.com/plugins/build/plugins)
- [Claude plugin reference](https://code.claude.com/docs/en/plugins-reference)
- [Pi packages](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/packages.md)
- [Pi skills](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/skills.md)
- [Grok skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations)
- [Grok files and results](https://docs.x.ai/grok-bot/files-and-results)

## Copilot

`config/copilot/copilot-instructions.md` mirrors the standing Codex/Claude/Antigravity guidance and
method routing (D-015) and points to the same engineering package through Copilot's actual
supported skill or file loading mechanism, keeping the complete package together so bundled
references resolve. Native installation and behavior have not been qualified for this revision; the
discovery and invocation checks of the D-014 skills are recorded in
[implementation.md](implementation.md).
